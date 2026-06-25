# Тиждень 2: NVD Ingestion — Async Workers + Task Queues + Metrics

> **Чому саме зараз:** Минулого тижня ти зробив **порожній акваріум**. Тепер запускаєш у нього **першу рибу** — реальні дані з NIST NVD. Це перший раз, коли проєкт **робить щось корисне без участі людини**.
> **Поточний рівень:** Python async basics + Docker Compose досвід з W1
> **Ціль тижня:** щодня о 03:00 UTC новий CVE з NVD автоматично потрапляє в Postgres, сирий снепшот у MinIO, є Prometheus метрики ingestion-процесу.
> **Час:** Теорія ~3 год · Практика ~7 год

> 🏗️ **Capstone зв'язок:** `services/worker-nvd/` — перший з 5 worker-сервісів. Патерн, який ти тут опануєш (async actor + retry + idempotent upsert + metrics), повторюватиметься у W3 (OSV, Enrichment), W4 (Matcher, Notifier).

---

## 📚 Теорія (3 год)

### Концепція 1 — Async I/O в Python: коли і навіщо

**Аналогія:** уяви офіціанта в ресторані. **Sync офіціант** приймає замовлення у столика 1, йде на кухню, **стоїть і чекає**, доки готують, повертається з тарілкою — і тільки тоді йде до столика 2. **Async офіціант** приймає замовлення у столика 1, **передає на кухню**, одразу йде до столика 2 приймати замовлення, потім столика 3 — і повертається на кухню, коли йому **повідомляють**, що готово.

Async код виграє лише там, де **процесор простоює, чекаючи на щось зовнішнє**: мережа, диск, БД. Для CPU-bound роботи (обчислення CVSS) async — це чисте ускладнення без виграшу.

У нашому worker'і:
- `httpx.AsyncClient` тягне NVD API — I/O bound, **async виграє**
- `asyncpg` пише в Postgres — I/O bound, **async виграє**
- `_normalise()` парсить JSON у Python — CPU bound, **sync і async однакові**

**Ключове правило:** якщо у функції є `await` — вся функція має бути `async def`, і викликати її треба зі `await`. Змішування sync і async коду — топ-1 причина "Coroutine was never awaited" warnings.

```python
# ❌ ПОМИЛКА: викликаєш async з sync контексту
def my_handler():
    result = httpx_client.get(...)  # це AsyncClient, повертає coroutine

# ✅ ПРАВИЛЬНО: або переходиш на async
async def my_handler():
    result = await httpx_client.get(...)

# ✅ АБО запускаєш через asyncio.run() з top-level
def my_sync_entrypoint():
    result = asyncio.run(_run_async_work())
```

Останній патерн ми використовуємо в Dramatiq actor — бо Dramatiq не підтримує async actors напряму.

### Концепція 2 — Task queues: at-least-once, retries, dead letter

**Use case:** worker впав на пів-шляху ingestion. 100 CVE вже вписані в БД, ще 1900 ні. Що далі?

Три моделі delivery:
- **At-most-once** — повідомлення доставляється максимум один раз; може загубитись. (Fire-and-forget, не для нас)
- **At-least-once** — повідомлення доставляється хоча б один раз; може дублюватись. **Це наш вибір.**
- **Exactly-once** — фантазія; на практиці досягається через at-least-once + ідемпотентність.

Dramatiq дає at-least-once. Наша частина — зробити **upsert ідемпотентним**: повторне виконання дає той самий результат. Подивись на код у scaffold worker:

```python
existing = (await session.execute(
    select(Vulnerability).where(Vulnerability.cve_id == cve_id)
)).scalar_one_or_none()

if existing is None:
    vuln = Vulnerability(**normalised)
    session.add(vuln)
else:
    # update fields
```

Це **ідемпотентно**: запусти двічі — отримаєш той самий стан БД. Якщо worker впаде після третього CVE — наступний запуск **переробить** перші три, але вони залишаться без змін.

**Retry policies у Dramatiq:**

```python
@dramatiq.actor(
    max_retries=3,         # ще 3 спроби після першого падіння
    min_backoff=60_000,    # перша затримка — 1 хв
    max_backoff=900_000,   # максимум — 15 хв (exponential growth)
)
```

Якщо всі 4 спроби впали — message йде у **dead letter queue** (Redis в нашому випадку). Це не означає "загублено" — це означає "людина має подивитись". У W7 додамо алерт на DLQ depth.

### Концепція 3 — NVD API mechanics: cursor-based ingestion

**Як НЕ робити:** "тягни всі CVE кожен день". Це 250k+ записів. NVD заблокує тебе за rate limit.

**Як робити:** **інкрементальна синхронізація через cursor**. NVD API має поле `lastModifiedDate` у кожному CVE. Ти зберігаєш максимальний бачений `lastModifiedDate` як **cursor**. Наступного запуску просиш `lastModStartDate=<cursor>` — отримуєш лише записи, змінені після цього моменту.

```
Day 1: cursor=NULL → fetch [last 7 days] → cursor=2026-06-21T03:00:00Z
Day 2: cursor=2026-06-21T03:00:00Z → fetch [delta] → cursor=2026-06-22T03:00:00Z
Day 3: cursor=2026-06-22T03:00:00Z → fetch [delta] → ...
```

У нашій моделі це таблиця `IngestionRun` з полем `cursor`. Worker читає **останній успішний run** і бере його cursor як стартову точку.

**Pagination:** NVD повертає максимум 2000 записів за запит. Поле `totalResults` каже, скільки всього. Параметр `startIndex` гуляє сторінками.

**Rate limits:**
- Без API key: **5 запитів / 30 сек** (це жорстко)
- З API key: **50 запитів / 30 сек**

З ключем ти можеш зробити повне sync за 5-10 хв. Без ключа — за кілька годин. **Завжди йди з ключем.** Ключ безкоштовний, видається за 1 хв.

**Ресурс:** [NVD API 2.0 reference](https://nvd.nist.gov/developers/vulnerabilities) — повний опис параметрів і response schema.

### Концепція 4 — Prometheus metrics: 4 типи і як їх обирати

| Тип | Семантика | Приклад |
|-----|-----------|---------|
| **Counter** | Монотонно зростаюче число (тільки вгору) | `http_requests_total`, `cve_records_ingested_total` |
| **Gauge** | Значення, що може рости і падати | `queue_depth`, `active_connections`, `last_successful_ingestion_unix_timestamp` |
| **Histogram** | Розподіл значень по buckets | `http_request_duration_seconds`, `ingestion_run_duration_seconds` |
| **Summary** | Подібно до histogram, але з quantiles на стороні клієнта | Рідко використовуємо — Prometheus prefер histogram |

**Правило вибору:** "Чи може це число впасти?"
- Ні → Counter
- Так → Gauge
- Це тривалість/розмір → Histogram

**Конвенція іменування:** `<namespace>_<unit>_<suffix>`
- `cve_watchtower_ingestion_records_total` (counter — суфікс `_total`)
- `cve_watchtower_ingestion_run_duration_seconds` (histogram — суфікс `_seconds`)
- `cve_watchtower_last_successful_ingestion_timestamp_seconds` (gauge — Unix timestamp)

**Labels** — дозволяють розрізати метрику по dimension. Не зловживай:

```python
# ✅ ДОБРЕ: 3 джерела × 2 типи події = 6 series
records_total = Counter(
    "cve_watchtower_ingestion_records_total",
    "Total records processed by ingestion",
    ["source", "result"],   # source=nvd|osv|ghsa, result=new|updated
)

# ❌ ПОГАНО: cve_id — це high-cardinality, Prometheus задихнеться
records_total = Counter(..., ["cve_id"])
```

Pravilo: < 10 unique values per label.

**Ресурс:** [Prometheus best practices: Metric and label naming](https://prometheus.io/docs/practices/naming/) — обов'язково прочитати перед написанням метрик.

---

## 🔨 Практика (7 год)

### Задача 1 (15 хв): Отримання NVD API key

> 💡 **Навіщо:** без ключа подальші завдання просто не вийдуть через rate limits.

1. Відкрий https://nvd.nist.gov/developers/request-an-api-key
2. Заповни форму: email, organization (можна особисте ім'я), use case ("Personal vulnerability monitoring project").
3. Через 1-3 хв на email прийде лист з ключем формату `xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx`.
4. Додай у `.env`:

```bash
NVD_API_KEY=xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx
```

5. Перезапусти стек, щоб контейнери підхопили env:

```bash
make down
make up
```

6. Перевір, що ключ всередині контейнера:

```bash
docker compose -f docker/compose.dev.yaml exec worker-nvd printenv NVD_API_KEY
```

✅ **Перевірка:** команда повертає твій ключ, а не порожній рядок.

---

### Задача 2 (1 год): CLI entry point для ручного запуску

> 💡 **Навіщо:** чекати 24 години на cron — не варіант. Тобі потрібен спосіб запустити ingestion вручну для дебагу.

Створи файл `services/worker-nvd/app/__main__.py`:

```python
"""CLI entry point for manual NVD ingestion.

Usage:
    python -m services.worker_nvd.app
    python -m services.worker_nvd.app --days 30
"""

from __future__ import annotations

import argparse
import asyncio
import sys
from datetime import UTC, datetime, timedelta

from services.worker_nvd.app.worker import _run_ingestion
from shared.logging import configure_logging, get_logger

configure_logging(service_name="worker-nvd-cli")
log = get_logger(__name__)


def main() -> int:
    parser = argparse.ArgumentParser(description="Manual NVD ingestion trigger")
    parser.add_argument(
        "--days",
        type=int,
        default=None,
        help="Override: fetch last N days instead of using saved cursor",
    )
    args = parser.parse_args()

    log.info("nvd.cli.started", days=args.days)
    try:
        asyncio.run(_run_ingestion())
    except KeyboardInterrupt:
        log.warning("nvd.cli.interrupted")
        return 130
    except Exception as exc:
        log.exception("nvd.cli.failed", error=str(exc))
        return 1
    log.info("nvd.cli.finished")
    return 0


if __name__ == "__main__":
    sys.exit(main())
```

> Зверни увагу: `services/worker_nvd/...` (з підкресленням) у import, а директорія називається `worker-nvd` (з дефісом). Python не дозволяє дефіси в module names — для імпорту Docker mount створює дзеркало. Якщо у тебе при імпорті помилка — скоріш за все, ти запускаєш не з контейнера. Запускай **завжди через `docker compose exec`**.

Запусти:

```bash
docker compose -f docker/compose.dev.yaml exec worker-nvd \
    python -m services.worker_nvd.app
```

Спостерігай логи. Має статись приблизно так:

```
{"event": "nvd.cli.started", "timestamp": "2026-06-26T07:30:00Z", "level": "info"}
{"event": "nvd.run.started", "run_id": 1, "start": "2026-06-19T..."}
{"event": "nvd.run.finished", "run_id": 1, "fetched": 1247, "new": 1247, "updated": 0}
{"event": "nvd.cli.finished"}
```

Перший запуск тягне 7 днів (дефолт, бо cursor порожній). Це 1000-3000 CVE. Має зайняти 2-5 хв з ключем.

✅ **Перевірка:** команда завершилась без винятку, у логах є `nvd.run.finished` з `fetched > 0`.

---

### Задача 3 (45 хв): Верифікація даних у Postgres і MinIO

> 💡 **Навіщо:** не вір логам безоглядно. Перевір реальні дані в БД.

#### Postgres

```bash
make psql
```

Спробуй такі запити:

```sql
-- Скільки всього CVE завантажено?
SELECT COUNT(*) FROM vulnerabilities;

-- Розподіл по severity
SELECT severity, COUNT(*) FROM vulnerabilities GROUP BY severity ORDER BY COUNT(*) DESC;

-- Топ-5 найновіших
SELECT cve_id, severity, cvss_v3_score, published_at
FROM vulnerabilities
ORDER BY published_at DESC NULLS LAST
LIMIT 5;

-- Сирі source records: чи зв'язок NVD ↔ Vulnerability працює?
SELECT vsr.source, COUNT(*)
FROM vulnerability_source_records vsr
GROUP BY vsr.source;

-- ingestion_runs аудит
SELECT id, source, started_at, finished_at, records_fetched, records_new, error_count
FROM ingestion_runs
ORDER BY id DESC LIMIT 5;
```

Якщо `vulnerabilities` має 0 рядків, а `ingestion_runs` показує `records_fetched > 0` — у тебе bug у `_persist_page()`. Дивись логи.

Подивись JSONB-вміст одного запису:

```sql
SELECT cve_id, jsonb_pretty(affected_products) FROM vulnerabilities LIMIT 1;
```

Має бути великий JSON-документ з конфігураціями.

#### MinIO

Відкрий http://localhost:9001 у браузері (`minioadmin`/`minioadmin`).

1. Зайди в bucket `raw-feeds`
2. Має бути файл `nvd/manifest-20260626T...json`
3. Скачай його — це JSON з метаданими твого ingestion run

#### API

```bash
TOKEN=$(curl -s -X POST http://localhost:8000/auth/login \
  -H "Content-Type: application/json" \
  -d '{"username":"admin","password":"admin"}' | jq -r '.access_token')

# Перші 5 vulns
curl -s "http://localhost:8000/api/v1/vulnerabilities?page_size=5" \
  -H "Authorization: Bearer $TOKEN" | jq '.items[] | {cve_id, severity, cvss_v3_score}'

# Тільки CRITICAL
curl -s "http://localhost:8000/api/v1/vulnerabilities?severity=CRITICAL&page_size=10" \
  -H "Authorization: Bearer $TOKEN" | jq '.total, (.items | length)'
```

✅ **Перевірка:**
- `SELECT COUNT(*) FROM vulnerabilities` > 100
- MinIO має manifest у `raw-feeds/nvd/`
- API повертає реальні CVE з заповненими полями severity/cvss

---

### Задача 4 (1.5 год): Prometheus метрики у worker

> 💡 **Навіщо:** "якщо це не виміряно — це не існує". Метрики тут — фундамент для алертів W7.

Створи файл `services/worker-nvd/app/metrics.py`:

```python
"""Prometheus metrics for NVD ingestion worker."""

from __future__ import annotations

from prometheus_client import Counter, Gauge, Histogram

# Counter — монотонно зростає
records_total = Counter(
    "cve_watchtower_ingestion_records_total",
    "Total CVE records processed by ingestion workers",
    ["source", "result"],  # result: new | updated | skipped
)

errors_total = Counter(
    "cve_watchtower_ingestion_errors_total",
    "Total ingestion errors",
    ["source", "stage"],  # stage: fetch | parse | persist
)

# Histogram — розподіл тривалості
run_duration_seconds = Histogram(
    "cve_watchtower_ingestion_run_duration_seconds",
    "Duration of full ingestion run",
    ["source"],
    buckets=(1, 5, 15, 30, 60, 120, 300, 600, 1800),  # 1s ... 30min
)

http_request_duration_seconds = Histogram(
    "cve_watchtower_ingestion_http_request_duration_seconds",
    "Duration of HTTP requests to external feeds",
    ["source", "endpoint"],
    buckets=(0.1, 0.5, 1, 2, 5, 10, 30, 60),
)

# Gauge — точкове значення
last_successful_run_timestamp = Gauge(
    "cve_watchtower_ingestion_last_successful_run_timestamp_seconds",
    "Unix timestamp of the last successful ingestion run",
    ["source"],
)

active_ingestion_runs = Gauge(
    "cve_watchtower_ingestion_active_runs",
    "Number of currently running ingestion jobs",
    ["source"],
)
```

Тепер модифікуй `services/worker-nvd/app/worker.py`:

```python
# Угорі файлу (поряд з іншими імпортами)
import time
from services.worker_nvd.app.metrics import (
    records_total,
    errors_total,
    run_duration_seconds,
    http_request_duration_seconds,
    last_successful_run_timestamp,
    active_ingestion_runs,
)
```

У `_run_ingestion()`:

```python
async def _run_ingestion() -> None:
    # ... існуючий код до try ...

    active_ingestion_runs.labels(source="nvd").inc()
    start_time = time.monotonic()

    try:
        # ... існуючий код ...
        # Всередині циклу обробки сторінок, після _persist_page:
        records_total.labels(source="nvd", result="new").inc(n_new)
        records_total.labels(source="nvd", result="updated").inc(n_upd)

    except Exception as exc:
        errors_total.labels(source="nvd", stage="run").inc()
        # ... існуючий код ...
        raise
    else:
        # ... існуючий код ...
        last_successful_run_timestamp.labels(source="nvd").set(time.time())
    finally:
        run_duration_seconds.labels(source="nvd").observe(time.monotonic() - start_time)
        active_ingestion_runs.labels(source="nvd").dec()
```

У `_fetch_page()` обгорни HTTP-виклик:

```python
async def _fetch_page(client, start, end, start_index):
    # ... побудова params ...

    with http_request_duration_seconds.labels(source="nvd", endpoint="cves").time():
        async for attempt in AsyncRetrying(...):
            with attempt:
                response = await client.get(...)
                response.raise_for_status()
                return response.json()
```

Тепер треба експозити метрики. Створи окремий HTTP endpoint у worker. Створи `services/worker-nvd/app/metrics_server.py`:

```python
"""Standalone HTTP server exposing /metrics on port 9100.

Workers don't have FastAPI, so we run a minimal aiohttp server alongside
the Dramatiq worker process. Prometheus scrapes this endpoint.
"""

from __future__ import annotations

import asyncio
import threading

from prometheus_client import CONTENT_TYPE_LATEST, generate_latest
from prometheus_client.core import REGISTRY

# Use aiohttp if available, else fallback to prometheus_client built-in
def start_metrics_server(port: int = 9100) -> None:
    from prometheus_client import start_http_server

    def _run() -> None:
        start_http_server(port, registry=REGISTRY)

    thread = threading.Thread(target=_run, daemon=True, name="metrics-server")
    thread.start()
```

У `__main__.py` додай виклик:

```python
from services.worker_nvd.app.metrics_server import start_metrics_server

def main() -> int:
    start_metrics_server(port=9100)
    # ... rest ...
```

Для Dramatiq worker (коли запускається через `dramatiq` command, не CLI) трохи інше. У `services/worker-nvd/app/worker.py` додай після broker setup:

```python
# Start metrics server when this module is imported by `dramatiq` CLI
from services.worker_nvd.app.metrics_server import start_metrics_server
start_metrics_server(port=9100)
```

Прокинь порт у docker-compose. У `docker/compose.dev.yaml` додай у `worker-nvd`:

```yaml
worker-nvd:
  # ... existing ...
  ports:
    - "9100:9100"
```

Перезапусти і перевір:

```bash
make down && make up
docker compose -f docker/compose.dev.yaml exec worker-nvd \
    python -m services.worker_nvd.app

# Подивись метрики
curl -s http://localhost:9100/metrics | grep cve_watchtower
```

Має бути приблизно так:

```
# HELP cve_watchtower_ingestion_records_total Total CVE records processed
# TYPE cve_watchtower_ingestion_records_total counter
cve_watchtower_ingestion_records_total{result="new",source="nvd"} 1247.0
cve_watchtower_ingestion_records_total{result="updated",source="nvd"} 0.0

# HELP cve_watchtower_ingestion_run_duration_seconds Duration of full ingestion run
# TYPE cve_watchtower_ingestion_run_duration_seconds histogram
cve_watchtower_ingestion_run_duration_seconds_bucket{source="nvd",le="60.0"} 1.0
...
```

✅ **Перевірка:** `curl localhost:9100/metrics | grep ingestion_records` повертає Counter з ненульовим значенням.

---

### Задача 5 (1 год): Інтеграція з Scheduler

> 💡 **Навіщо:** перевірити, що автоматичний запуск раз на день працює, не чекаючи 24 годин.

Подивись на `services/scheduler/app/main.py`. Там є функція `_trigger_nvd_ingestion()`, яка викликає `ingest_nvd_delta.send()`.

**Тестування cron-а:** тимчасово зміни розклад. Знайди рядок:

```python
scheduler.add_job(_trigger_nvd_ingestion, CronTrigger(hour=3, minute=0), id="nvd-daily")
```

Заміни на:

```python
# TODO: revert to (hour=3, minute=0) before commit
scheduler.add_job(_trigger_nvd_ingestion, CronTrigger(minute='*/3'), id="nvd-daily")
```

Перезапусти scheduler:

```bash
docker compose -f docker/compose.dev.yaml restart scheduler worker-nvd
make logs
```

Через 3 хв у логах має бути:

```
{"event": "scheduler.dispatch", "actor": "ingest_nvd_delta"}
```

А ще через секунду у worker-nvd:

```
{"event": "nvd.run.started", ...}
```

Це означає, що **повний ланцюг працює**: APScheduler → Dramatiq broker (Redis) → worker actor.

Подивись Redis queue:

```bash
docker compose -f docker/compose.dev.yaml exec redis redis-cli
# Всередині:
KEYS dramatiq:*
LRANGE dramatiq:ingestion 0 -1
LLEN dramatiq:ingestion
```

Цикл побачив? **Поверни розклад назад:**

```python
scheduler.add_job(_trigger_nvd_ingestion, CronTrigger(hour=3, minute=0), id="nvd-daily")
```

Цей крок легко забути. Поставив TODO в коментарі вище — використай grep перед commit:

```bash
git diff | grep "TODO: revert"
```

✅ **Перевірка:** після зміни розкладу — у логах видно автоматичний trigger. Після повернення розкладу — `make logs` показує наступний `next_run_time` на 03:00 UTC.

---

### Задача 6 (1 год): Unit test для _normalise()

> 💡 **Навіщо:** функція `_normalise()` — критичний bottleneck якості. Bug тут означає брак у всіх downstream сервісах. Це **перший справжній test**, не smoke.

Створи `tests/test_nvd_normalise.py`:

```python
"""Tests for NVD CVE document normalization."""

from __future__ import annotations

from datetime import datetime, timezone

import pytest

from services.worker_nvd.app.worker import _normalise, _parse_iso
from shared.models import Severity


# Fixture: real NVD response structure, trimmed
@pytest.fixture
def cve_payload() -> dict:
    return {
        "id": "CVE-2024-12345",
        "published": "2024-08-15T14:30:00.000",
        "lastModified": "2024-08-20T09:15:00.000",
        "descriptions": [
            {"lang": "en", "value": "A critical buffer overflow in libfoo."},
            {"lang": "es", "value": "Desbordamiento de búfer en libfoo."},
        ],
        "metrics": {
            "cvssMetricV31": [
                {
                    "cvssData": {
                        "version": "3.1",
                        "vectorString": "CVSS:3.1/AV:N/AC:L/PR:N/UI:N/S:U/C:H/I:H/A:H",
                        "baseScore": 9.8,
                        "baseSeverity": "CRITICAL",
                    }
                }
            ]
        },
        "configurations": [{"nodes": [{"operator": "OR", "cpeMatch": []}]}],
        "references": [{"url": "https://example.com/advisory"}],
    }


class TestNormalise:
    def test_extracts_cve_id(self, cve_payload: dict) -> None:
        result = _normalise(cve_payload)
        assert result["cve_id"] == "CVE-2024-12345"

    def test_picks_english_description(self, cve_payload: dict) -> None:
        result = _normalise(cve_payload)
        assert result["description"] == "A critical buffer overflow in libfoo."
        assert "Desbordamiento" not in (result["description"] or "")

    def test_extracts_cvss_v3(self, cve_payload: dict) -> None:
        result = _normalise(cve_payload)
        assert result["cvss_v3_score"] == 9.8
        assert result["cvss_v3_vector"].startswith("CVSS:3.1/")
        assert result["severity"] == Severity.CRITICAL

    def test_handles_missing_metrics(self) -> None:
        payload = {"id": "CVE-2024-00001", "descriptions": []}
        result = _normalise(payload)
        assert result["cve_id"] == "CVE-2024-00001"
        assert result["severity"] == Severity.UNKNOWN
        assert result["cvss_v3_score"] is None

    def test_handles_no_english_description(self) -> None:
        payload = {
            "id": "CVE-2024-00002",
            "descriptions": [{"lang": "ja", "value": "脆弱性"}],
        }
        result = _normalise(payload)
        assert result["description"] is None

    def test_falls_back_to_v30_if_no_v31(self) -> None:
        payload = {
            "id": "CVE-2024-00003",
            "descriptions": [],
            "metrics": {
                "cvssMetricV30": [
                    {
                        "cvssData": {
                            "baseScore": 7.5,
                            "baseSeverity": "HIGH",
                            "vectorString": "CVSS:3.0/...",
                        }
                    }
                ]
            },
        }
        result = _normalise(payload)
        assert result["severity"] == Severity.HIGH
        assert result["cvss_v3_score"] == 7.5


class TestParseIso:
    def test_parses_z_suffix(self) -> None:
        assert _parse_iso("2024-08-15T14:30:00.000Z") == datetime(
            2024, 8, 15, 14, 30, 0, tzinfo=timezone.utc
        )

    def test_returns_none_on_empty(self) -> None:
        assert _parse_iso(None) is None
        assert _parse_iso("") is None

    def test_returns_none_on_garbage(self) -> None:
        assert _parse_iso("not a date") is None
```

Запусти:

```bash
pytest tests/test_nvd_normalise.py -v
```

Усі 9 тестів мають пройти. Якщо щось падає — або bug у `_normalise()`, або твій fixture неточно повторює реальну NVD структуру. Скачай реальний приклад через `curl`:

```bash
curl -s "https://services.nvd.nist.gov/rest/json/cves/2.0?cveId=CVE-2021-44228" \
    -H "apiKey: $NVD_API_KEY" | jq '.vulnerabilities[0].cve' > /tmp/real-cve.json
```

І порівняй структуру.

✅ **Перевірка:** `pytest tests/test_nvd_normalise.py -v` — всі тести зелені. `pytest --cov=services.worker_nvd.app.worker --cov-report=term-missing` показує coverage `_normalise()` > 80%.

---

### Задача 7 (45 хв): ADR + Commit + Push

> 💡 **Навіщо:** документувати рішення треба, доки воно свіже. Через тиждень забудеш, чому обрав конкретні rate limits.

Створи `docs/adr/0006-nvd-as-primary-source.md`:

```markdown
# ADR-0006: NVD as primary CVE data source

**Status:** Accepted
**Date:** 2026-06-26
**Deciders:** Lota

## Context

CVE Watchtower must ingest vulnerability data from somewhere. There are multiple
public sources with varying quality, latency, and licensing.

## Decision Drivers

- Coverage: must include all published CVEs, not just curated subset
- Latency: changes should appear within 24-48 hours of NVD publication
- Free of charge for personal/non-commercial use
- Programmatic API, not just RSS or web pages
- Stable schema documented by the publisher

## Considered Options

### Option A — NVD (NIST National Vulnerability Database)
- Authoritative US government source, mirrors all CVE IDs
- API 2.0 (REST/JSON), well documented
- Free API key (50 req / 30 sec)
- Updates within ~6 hours of CVE assignment
- Includes CVSS scoring

### Option B — OSV.dev (Google)
- Excellent for package ecosystems (npm, PyPI, Go, etc.)
- Coverage gaps for OS-level and hardware CVEs
- No CVSS by default
- Better for SBOM-style queries

### Option C — GHSA (GitHub Security Advisories)
- Best for OSS ecosystems, integrated with Dependabot
- Smaller coverage than NVD for traditional CVEs
- Requires GitHub auth (rate limits)

### Option D — Vulners
- Aggregated source with extra enrichment
- Commercial — free tier insufficient for full ingestion

## Decision

**NVD as primary source.** OSV.dev added as secondary in W3 for package-ecosystem
coverage. GHSA deferred to v2.

Reasoning:
1. NVD is the canonical source — every CVE has a NVD record, even if other
   sources also cover it.
2. CVSS scores ship with NVD; we get severity classification for free.
3. The cursor-based incremental API (`lastModStartDate`) is ideal for daily syncs.
4. Free API key is no friction.

## Consequences

### Positive
- Authoritative, complete coverage of CVE space
- CVSS v3.1 scores out of the box
- Stable schema, low chance of breaking changes

### Negative
- NVD lags behind ecosystem advisories by 1-3 days for OSS packages
  (mitigated by adding OSV as secondary source in W3)
- US-government source; if NIST infrastructure has an outage, ingestion stops
- Some CVEs are "awaiting analysis" — CVSS scores arrive later than CVE IDs

## Implementation notes

- Cursor stored in `ingestion_runs.cursor` as ISO datetime
- Incremental queries via `lastModStartDate` + `lastModEndDate`
- Pagination: 2000 records per page, `startIndex` cursor
- Politeness delay: 1 second between requests regardless of rate limit
- Retries: 5 attempts with exponential backoff (tenacity)
- Raw documents preserved in `vulnerability_source_records.raw_document` (JSONB)

## Links

- [NVD API 2.0 documentation](https://nvd.nist.gov/developers/vulnerabilities)
- [OSV.dev schema](https://ossf.github.io/osv-schema/)
- ADR-0007: Priority scoring strategy (next)
```

Закомить:

```bash
git add services/worker-nvd/app/__main__.py
git add services/worker-nvd/app/metrics.py
git add services/worker-nvd/app/metrics_server.py
git add services/worker-nvd/app/worker.py
git add docker/compose.dev.yaml
git add tests/test_nvd_normalise.py
git add docs/adr/0006-nvd-as-primary-source.md

git status   # review one more time

git commit -m "feat(ingestion): NVD daily delta worker with metrics

- Add CLI entry point for manual runs
- Add Prometheus metrics: records counters, run duration histogram
- Wire metrics endpoint on port 9100
- Add unit tests for _normalise() with 80%+ coverage
- ADR-0006 documenting NVD as primary source choice

Refs: ROADMAP.md W2"

git push
```

Дочекайся CI — має бути зеленим. Якщо `mypy` падає на `prometheus_client` — додай у `pyproject.toml` overrides:

```toml
[[tool.mypy.overrides]]
module = ["prometheus_client.*"]
ignore_missing_imports = true
```

✅ **Перевірка:** ADR існує і відкривається. CI на push — зелений. У GitHub commit history останній message має 5+ рядків описової частини, не "fix" / "wip".

---

## ⚠️ Типові помилки та troubleshooting

| Симптом | Причина | Як виправити |
|---------|---------|--------------|
| `nvd.run.failed` з 403 в логах | API key не передається через httpx headers | Перевір, що `settings.nvd_api_key` не пустий: `docker compose exec worker-nvd python -c "from shared.config import settings; print(repr(settings.nvd_api_key))"` |
| `nvd.run.failed` з 429 (Too Many Requests) | Запити йдуть швидше за rate limit | Перевір `NVD_REQUEST_DELAY_SECONDS` у worker.py — має бути ≥ 1.0. Якщо тестуєш паралельно з CLI і з cron — це 2 worker'и одночасно, що подвоює rate. Зупини один |
| `Coroutine was never awaited` warning | Десь є `async def`, що викликана без `await` | Подивись stack trace, додай `await` |
| `_normalise()` повертає `severity=UNKNOWN` для всього | NVD record не має cvssMetricV31 (це нормально для "awaiting analysis" CVE) | Це **не bug**, це data quality. Тести мають це покривати — див. `test_handles_missing_metrics` |
| Метрики порожні в `/metrics` endpoint | `start_metrics_server()` не викликаний | У логах має бути `Started metrics server on port 9100` від prometheus_client. Якщо немає — додай logging до `start_metrics_server()` |
| `make psql` показує 0 vulnerabilities, але worker логи кажуть "fetched: 1247" | Транзакція не закомічена (бо worker впав після SELECT/UPDATE, до COMMIT) | Подивись `error_count` у `ingestion_runs`. Можливо, `_persist_page()` повертає до commit. Перевір що ти не використовуєш `session_scope()` всередині циклу (це робить N окремих транзакцій замість однієї) |
| Test `test_picks_english_description` падає на нормальних даних | NVD може повернути `descriptions` як інший порядок мов | Це не bug тесту — тест шукає `lang == "en"` і не залежить від порядку. Якщо падає — `_normalise()` має bug у filter logic |
| Scheduler trigger спрацював, але worker нічого не зробив | Dramatiq worker не запущений (тільки scheduler) | Перевір `docker compose ps` — `worker-nvd` має бути `Up`. Якщо є, але queue росте: `redis-cli LLEN dramatiq:ingestion` — це сигнал, що worker не consumеs. Перезапусти |
| `_run_ingestion()` працює з CLI, але fail через Dramatiq | Dramatiq запускає actor у новому event loop'і, а ти створюєш ще один через `asyncio.run()` | У scaffold цей патерн правильний (`asyncio.run` всередині sync actor). Якщо ти випадково додав свій `asyncio.get_event_loop()` — приберидало |

### NVD-специфічні нюанси

**Партіонування за датою:** NVD не любить запити з широким `lastModStartDate ... lastModEndDate` діапазоном. Документація рекомендує < 120 днів. Для first-time bootstrap (тягнути CVE за останній рік) — роби це батчами по 30 днів.

**Описи з спецсимволами:** деякі CVE мають у description спецсимволи, які ламають JSONB-серіалізацію. SQLAlchemy + asyncpg обробляє це нормально, але якщо побачиш `'\u0000' codec error` — додай sanitization у `_normalise()`:

```python
def _clean(s: str | None) -> str | None:
    if s is None:
        return None
    return s.replace("\x00", "")  # strip null bytes
```

**Часові пояси:** NVD повертає всі дати в UTC. Не намагайся конвертувати в local time у worker — це джерело bug'ів. Зберігай UTC завжди.

---

## ✅ Чекліст результатів тижня

### Артефакти
- [ ] `services/worker-nvd/app/__main__.py` — CLI entry point
- [ ] `services/worker-nvd/app/metrics.py` — Prometheus метрики
- [ ] `services/worker-nvd/app/metrics_server.py` — HTTP endpoint для scraping
- [ ] 6 нових Prometheus метрик експонуються на порту 9100
- [ ] `tests/test_nvd_normalise.py` — 9+ unit tests, coverage > 80%
- [ ] `docs/adr/0006-nvd-as-primary-source.md` — ADR заповнено
- [ ] `ingestion_runs` має ≥3 успішних записи (1 manual + 1+ через scheduler)
- [ ] `vulnerabilities` має ≥500 рядків
- [ ] MinIO `raw-feeds/nvd/` має ≥3 manifests
- [ ] Зелений CI на push

### Навички
- [ ] Розумієш різницю між sync і async Python — можеш пояснити, **коли** async виграє
- [ ] Розумієш at-least-once delivery — можеш пояснити, **чому upsert має бути ідемпотентним**
- [ ] Знаєш 4 типи Prometheus метрик — можеш на питання "що використати для X?" відповісти конкретно
- [ ] Можеш пояснити, як cursor-based incremental ingestion відрізняється від full reload

### GitHub deliverable
- [ ] 1 великий feature commit + 2-3 fix commits, разом 3-5 commits за тиждень
- [ ] Перший ADR (окрім scaffold'ного) опублікований
- [ ] CI на main залишається зеленим

---

## 🎤 Interview Prep

### Питання, які тобі зададуть

| Питання | Де ти це робив | Ключові слова відповіді |
|---------|----------------|--------------------------|
| "Коли ти використовуєш async в Python?" | Задача 2, Концепція 1 | I/O bound vs CPU bound, event loop, await chain, не змішувати sync/async |
| "Як забезпечуєш ідемпотентність задачі, яка може виконатись двічі?" | Задача 2 + Концепція 2 | upsert замість insert, unique constraint, at-least-once → ідемпотентний consumer |
| "Які 4 типи метрик у Prometheus і коли який обирати?" | Задача 4 + Концепція 4 | Counter (монотонно), Gauge (рухається), Histogram (розподіл), Summary (quantiles на клієнті) |
| "Що таке cardinality в Prometheus і як уникати її проблем?" | Концепція 4 | High-cardinality labels = memory explosion, правило <10 unique values, ніколи не label по user_id/timestamp/uuid |
| "Як ти тестуєш функцію, яка викликає external API?" | Задача 6 | Розділення pure logic (`_normalise`) і I/O (`_fetch_page`), тести на pure частину з фікстурами, integration tests з testcontainers або respx mocks |
| "Як спроєктувати retry для зовнішнього API з rate limits?" | Задача 4 + Концепція 3 | Exponential backoff (не лінійний), jitter для уникнення thundering herd, respect Retry-After header, circuit breaker pattern (W3+) |
| "Як ти впевнений, що cron-задача справді виконалась?" | Задача 5 + метрики | `last_successful_run_timestamp` gauge + Prometheus alert "stale > 36h", окремо лог-запис ingestion_runs, окремо метрика — defense in depth |
| "Що буде, якщо worker впаде посеред ingestion-а?" | Концепція 2 | At-least-once → Dramatiq retry; ідемпотентний upsert → перезапуск не зіпсує дані; cursor рухається тільки на successful run → наступний запуск підбере те ж саме |

### Питання, які задай ТИ (роботодавцю)

- "Які у вас вимоги до ідемпотентності в background workers — at-least-once чи exactly-once?"
- "Як ви моніторите cron-задачі — тільки логи, чи метрики типу 'last successful run' + алерти?"
- "Чи використовуєте ви circuit breaker pattern для external dependencies?"
- "Як у вас організовано retry policy — централізована конвенція чи per-service?"

---

## 📦 Що залишається для W3

Після цього тижня в тебе один live data source. У W3 додаси **другий** (OSV.dev) і **enrichment-шар** (EPSS + KEV). Це той самий патерн, що тут — тому W3 буде ~30% швидшим, бо ти вже знаєш каркас.

Конкретно для W3:
- Скопіювати `worker-nvd` як шаблон → `worker-osv`
- Реалізувати OSV-специфічну логіку запитів (per-package, не per-time-window)
- Дедуплікація між NVD і OSV
- Окремий worker для EPSS + KEV
- Priority scoring formula
- ADR-0007

**Перш ніж переходити — закрий всі чекбокси W1 і W2.** Особливо CI на main має бути зеленим, бо в W3 ще додамо тести і будь-яка регресія з W2 буде ховатись під новим кодом.

---

## Ресурси

- **Ресурс:** [NVD API 2.0 documentation](https://nvd.nist.gov/developers/vulnerabilities) — повний reference на endpoint, parameters, response schema
- **Ресурс:** [Dramatiq User Guide](https://dramatiq.io/guide.html) — глибина по middleware, broker semantics, error handling
- **Ресурс:** [Prometheus client_python README](https://github.com/prometheus/client_python) — приклади всіх 4 типів метрик
- **Ресурс:** [Python asyncio docs](https://docs.python.org/3.12/library/asyncio.html) — особливо розділ "Event Loop"
- **Ресурс:** [Tenacity documentation](https://tenacity.readthedocs.io/) — retry patterns, що використовуються у scaffold

Час на тиждень: ~10 годин. Якщо встиг швидше — почитай про circuit breakers (це знадобиться у W3). Якщо повільніше — Задачі 4-5 можна перенести на половинки в наступний тиждень, але Задачі 1-3 і 7 обов'язкові: без них немає сенсу йти далі.
