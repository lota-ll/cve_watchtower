# Тиждень 1: Скелет, що дихає — Local Dev Environment + Initial CI

> **Чому саме зараз:** Це фундамент пет-проєкту CVE Watchtower. Усі наступні 9 тижнів будуть надбудовою над тим, що зробиш цього тижня. Якщо тут зекономиш — кожен наступний тиждень платитимеш податок.
> **Поточний рівень:** Linux/Bash/Python/Docker/Git → рівень 2 (hands-on)
> **Ціль тижня:** `make up` піднімає 7-сервісний стек, `/health` повертає JSON через HTTPS, перший CI workflow зеленіє у GitHub Actions, є робоча Alembic-міграція.
> **Час:** Теорія ~3 год · Практика ~7 год

> 🏗️ **Capstone зв'язок:** Сам CVE Watchtower і є твоїм Capstone. Цей тиждень створює `services/`, `shared/`, `docker/compose.dev.yaml`, `.github/workflows/ci.yml` — кістяк, на який нашаровуватимеш k8s, ArgoCD, observability у W5-W10.

---

## 📚 Теорія (3 год)

### Концепція 1 — Monorepo vs Polyrepo для multi-service проєкту

**Аналогія:** уяви, що ти будуєш квартиру для родини. Monorepo — це коли всі мешканці живуть в одному будинку, але кожен має свою кімнату; ти можеш швидко передати їжу з кухні в дитячу. Polyrepo — це коли кожен живе у власному котеджі через дорогу; для передачі їжі треба викликати таксі (опубліковану версію бібліотеки).

Для **MVP** з 7 сервісів і одним розробником — monorepo завжди виграє:

- Один `git commit` змінює одночасно SQLAlchemy модель і всі сервіси, що її використовують
- Один pyproject.toml, одна версія залежностей — немає конфліктів "у worker'а stale Pydantic"
- Один CI workflow — простіше підтримувати

**Коли polyrepo має сенс:** коли різні команди володіють різними сервісами, або коли мови сильно відрізняються (Python + Rust + Go). У нас цього немає.

**Як ми це реалізували в scaffold:**

```
cve-watchtower/
├── shared/              ← спільний код (моделі, схеми, конфіг)
├── services/
│   ├── api/             ← FastAPI
│   ├── worker-nvd/      ← Dramatiq worker
│   └── ...              ← 5 інших сервісів
└── pyproject.toml       ← ОДИН для всіх Python-сервісів
```

Кожен сервіс імпортує з `shared`, але **жоден сервіс не імпортує з іншого сервісу** напряму. Якщо `worker-matcher` хоче надіслати повідомлення `worker-notifier` — це робиться через **черги Dramatiq**, не через прямий Python import. Це той самий принцип service boundaries, що й у polyrepo, але без оверхеду розгортання.

### Концепція 2 — Multi-service local development з Docker Compose

**Use case:** ти змінив SQLAlchemy модель у `shared/models.py`. Що має статися?

1. `api` сервіс має побачити зміну (hot-reload)
2. `worker-nvd` теж має побачити (бо він теж читає з БД)
3. Postgres має продовжити працювати, не починаючи з нуля
4. Redis-черги мають не загубити messages

Docker Compose робить це через **volume mounts** і **named volumes**:

```yaml
api:
  volumes:
    - ../shared:/app/shared      # bind mount: твій код на твоєму диску
    - ../services:/app/services  # видно контейнером миттєво
  # Зміна файлу → uvicorn з --reload підхоплює

postgres:
  volumes:
    - pg_data:/var/lib/postgresql/data  # named volume: дані переживають перезапуск
```

**Чому це принципово важливо:** ти зекономиш десятки годин за наступні 4 тижні, бо не передеплоюватимеш контейнер на кожну зміну рядка коду. Локальна швидкість ітерації — це твоя продуктивність як DevOps.

### Концепція 3 — Database migrations: чому Alembic, а не `CREATE TABLE` у коді

**Аналогія:** ORM модель — це **архітектурний план** будинку. Міграція — це **інструкція для будівельника**: "у вівторок зніміть стіну між кімнатами 3 і 4". Перший каже як має бути; другий каже як перейти з поточного стану.

Без міграцій:
- `Base.metadata.create_all()` при старті — створює таблиці, **якщо їх немає**. Але **не змінює** існуючі. Додав колонку → ніколи її не побачиш.
- Production-БД ніколи не дозволить тобі дропати таблицю і створювати заново — там дані.

**Workflow з Alembic:**

```bash
# 1. Змінив модель у shared/models.py (наприклад, додав колонку)
# 2. Згенерував міграцію (autogenerate порівнює модель з реальною БД)
alembic revision --autogenerate -m "add asset.criticality column"
# 3. Переглянув файл — Alembic не ідеальний, перевір diff
# 4. Застосував
alembic upgrade head
# 5. Закомітив міграцію разом зі зміною моделі — це один атомарний логічний крок
```

**Ключова порада:** ніколи не редагуй застосовану міграцію. Якщо помилився — створи нову, що відкатує і застосовує заново. Це збереже узгодженість між dev/staging/prod.

### Концепція 4 — CI як кодифікований розум команди

CI-workflow — це **виконавчий код процесу review**. Те, що раніше говорили на code review устно ("ти забув видалити TODO", "у тебе немає тесту"), тепер робить машина.

**Чотири рівні зрілості CI:**

| Рівень | Що робить | Хто має |
|--------|-----------|---------|
| 0 | Просто збирає код | Студенти |
| 1 | + lint + tests | Більшість стартапів |
| 2 | + security scan + SBOM | Зрілі команди |
| 3 | + signed artifacts + provenance | Регульовані індустрії |

Ми з W1 одразу починаємо з рівня 1, до W8 дійдемо до рівня 3. Це **навмисно**: рекрутер, дивлячись на твій GitHub, бачитиме матуру CI-конфігурацію.

```
Pipeline stages у нашому CI:

┌──────┐   ┌──────┐   ┌──────────┐   ┌───────┐   ┌────────────┐
│ lint │──►│ test │──►│ security │──►│ build │──►│ sign + SBOM│
└──────┘   └──────┘   └──────────┘   └───────┘   └────────────┘
   ruff      pytest    gitleaks      docker      cosign
   mypy                Semgrep       buildx      syft
                       Trivy
```

Кожен stage — **окремий job** у GitHub Actions. Падіння одного блокує наступні. Це economy of failure: швидкі перевірки (lint) спершу, дорогі (build) — потім.

**Ресурс:** [GitHub Actions: Understanding workflows](https://docs.github.com/en/actions/using-workflows/about-workflows) — повна модель workflow + jobs + steps + matrix builds.

---

## 🔨 Практика (7 год)

### Задача 1 (30 хв): Створення репозиторію + завантаження scaffold

> 💡 **Навіщо:** твій GitHub-репо — це публічне обличчя проєкту. Перший коміт задає тон.

1. Створи репо `cve-watchtower` на GitHub, **public**, без README/gitignore/license (вони вже в scaffold).
2. Розпакуй scaffold локально:

```bash
cd ~/projects   # або де ти тримаєш код
tar -xzf cve-watchtower-scaffold.tar.gz
cd cve-watchtower

git init
git branch -M main
git remote add origin git@github.com:USER/cve-watchtower.git
```

3. Перевір структуру:

```bash
tree -L 2 -I 'node_modules|__pycache__|.venv'
```

Має бути 4 директорії верхнього рівня: `services/`, `shared/`, `infra/`, `docker/`, плюс `docs/`, `tests/`, `alembic/`, `.github/`.

✅ **Перевірка:** `git status` показує всі файли як untracked. `cat README.md | head -20` повертає опис проєкту.

---

### Задача 2 (45 хв): Bootstrap локального Python environment

> 💡 **Навіщо:** треба мати робочий ruff/mypy/pytest **поза Docker** — щоб IDE підказувала типи і ловила помилки до запуску.

```bash
# Створення venv
python3.12 -m venv .venv
source .venv/bin/activate
python --version   # має бути 3.12.x

# Установка проєкту в editable mode + dev-залежностей
pip install --upgrade pip wheel
pip install -e ".[dev]"

# Перевірка
ruff --version
mypy --version
pytest --version
```

Якщо `python3.12` не встановлено в Ubuntu:

```bash
sudo apt update
sudo apt install -y software-properties-common
sudo add-apt-repository -y ppa:deadsnakes/ppa
sudo apt install -y python3.12 python3.12-venv python3.12-dev
```

Налаштування IDE (опційно, але дуже корисно):
- **VS Code:** встанови розширення Python + Ruff. У `.vscode/settings.json`:
```json
{
  "python.defaultInterpreterPath": ".venv/bin/python",
  "python.analysis.typeCheckingMode": "strict",
  "[python]": {
    "editor.formatOnSave": true,
    "editor.defaultFormatter": "charliermarsh.ruff"
  }
}
```

✅ **Перевірка:** `ruff check .` пройшов без помилок. `mypy shared services` пройшов (з кількома warnings — це нормально на старті).

---

### Задача 3 (15 хв): Pre-commit hooks

> 💡 **Навіщо:** ловити помилки до того, як вони з'являться в GitHub. Це твоя особиста "пожежна сигналізація".

```bash
pre-commit install

# Запусти один раз на всю кодову базу
pre-commit run --all-files
```

Перший запуск може показати кілька дрібних виправлень (trailing whitespace) — це нормально, прийми і закомить пізніше.

Спробуй "зламати" pre-commit:

```bash
echo "PRIVATE_KEY=sk_live_1234567890abcdef" > test-secret.txt
git add test-secret.txt
git commit -m "test pre-commit"
# Має заблокувати: gitleaks бачить шаблон секрета

rm test-secret.txt   # прибери після тесту
```

✅ **Перевірка:** `pre-commit run --all-files` повертає `Passed`. Спроба закомітити секрет блокується.

---

### Задача 4 (1.5 год): Запуск повного стеку через Docker Compose

> 💡 **Навіщо:** перший раз побачити, як всі компоненти живуть разом. Це найважливіший момент тижня.

```bash
# Створи .env з шаблону
cp .env.example .env

# Згенеруй JWT-секрет (хоч і dev, але звичка)
echo "API_JWT_SECRET=$(openssl rand -hex 32)" >> .env

# Підняти стек (вперше — буде довго, qcow-pull pgvector image)
make up
```

Дивись логи паралельно у другому терміналі:

```bash
make logs
```

Через ~30 сек має бути приблизно такий статус:

```bash
docker compose -f docker/compose.dev.yaml ps
```

```
NAME                              STATUS              PORTS
cve-watchtower-dev-postgres-1     Up (healthy)        0.0.0.0:5432
cve-watchtower-dev-redis-1        Up (healthy)        0.0.0.0:6379
cve-watchtower-dev-minio-1        Up (healthy)        0.0.0.0:9000-9001
cve-watchtower-dev-api-1          Up                  0.0.0.0:8000
cve-watchtower-dev-scheduler-1    Up
cve-watchtower-dev-worker-nvd-1   Up
cve-watchtower-dev-worker-notifier-1  Up
```

Якщо якийсь сервіс `Restarting` — `docker compose -f docker/compose.dev.yaml logs <service>` покаже причину. Найчастіша помилка цього кроку — пошкоджений `.env` або зайнятий порт. Див. розділ типових помилок.

✅ **Перевірка:**
- `curl http://localhost:8000/health` повертає JSON зі `status: "ok"` (можливо `degraded`, якщо МінIO bucket ще не створено — це нормально)
- http://localhost:9001 відкриває MinIO Console (логін `minioadmin`/`minioadmin`)
- http://localhost:8000/docs показує Swagger UI

---

### Задача 5 (1 год): Initial Alembic migration

> 💡 **Навіщо:** перетворити SQLAlchemy моделі на реальні таблиці в Postgres. Це твій перший hands-on досвід database migrations.

```bash
# Згенеруй першу міграцію (autogenerate з моделей)
make revision m="init schema"
```

У `alembic/versions/` має з'явитися файл типу `a1b2c3d4e5f6_init_schema.py`. **Відкрий його і подивись зміст** — там Python-код, який створює таблиці, індекси, enum'и.

Поширена помилка тут: Alembic генерує **порожню** міграцію (`pass` у функціях `upgrade()`/`downgrade()`). Це означає, що `env.py` не бачить твої моделі. Перевір, що в `alembic/env.py` є рядок:

```python
from shared.models import Base
target_metadata = Base.metadata
```

Якщо файл порожній — видали його і спробуй ще раз після фіксу.

Застосуй міграцію:

```bash
make migrate
```

Перевір через psql:

```bash
make psql
# Всередині psql:
\dt
# Має бути 6+ таблиць: vulnerabilities, vulnerability_source_records,
# assets, sboms, findings, ingestion_runs, alembic_version

\d vulnerabilities   # подивись на схему
\q
```

Закомить міграцію:

```bash
git add alembic/versions/*.py
git status   # переконайся, що нічого зайвого
```

✅ **Перевірка:** `\dt` у psql показує всі очікувані таблиці. `SELECT * FROM alembic_version;` повертає одну версію.

---

### Задача 6 (45 хв): End-to-end перевірка API

> 💡 **Навіщо:** переконатись, що цикл login → create asset → fetch працює до того, як писати тести.

Відкрий http://localhost:8000/docs.

1. Розгорни **POST /auth/login**, натисни "Try it out", вводь:
```json
{ "username": "admin", "password": "admin" }
```
Скопіюй `access_token` з відповіді.

2. Угорі справа натисни **Authorize**, встав токен (без `Bearer ` префікса — Swagger додає сам).

3. Розгорни **POST /api/v1/assets**, спробуй створити:
```json
{
  "name": "nginx web tier",
  "kind": "DOCKER_IMAGE",
  "identifier": "nginx:1.27.0",
  "version": "1.27.0",
  "product": "nginx"
}
```

Очікуваний код 201 і JSON з `id: 1`.

4. **GET /api/v1/assets** — має повернути список з одним елементом.

5. **GET /api/v1/vulnerabilities** — порожньо, це нормально (CVE завантажимо в W2).

Через CLI (для звички з curl):

```bash
# Login
TOKEN=$(curl -s -X POST http://localhost:8000/auth/login \
  -H "Content-Type: application/json" \
  -d '{"username":"admin","password":"admin"}' | jq -r '.access_token')

# Create asset
curl -X POST http://localhost:8000/api/v1/assets \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"name":"redis cache","kind":"DOCKER_IMAGE","identifier":"redis:7-alpine","product":"redis"}'

# List
curl -s http://localhost:8000/api/v1/assets -H "Authorization: Bearer $TOKEN" | jq
```

✅ **Перевірка:** обидва assets є у списку. `make psql` → `SELECT * FROM assets;` показує 2 рядки.

---

### Задача 7 (45 хв): Перший тест

> 💡 **Навіщо:** TDD — це не релігія, але smoke-тест має бути з першого дня. Без тестів CI — це театр.

У scaffold вже є `tests/test_smoke.py`. Запусти:

```bash
pytest -v
```

Має пройти 2 тести. Тепер додай свій:

```python
# tests/test_auth.py
from __future__ import annotations

import pytest
from httpx import ASGITransport, AsyncClient


@pytest.mark.asyncio
async def test_login_with_valid_creds() -> None:
    from services.api.app.main import app

    transport = ASGITransport(app=app)
    async with AsyncClient(transport=transport, base_url="http://test") as client:
        response = await client.post(
            "/auth/login",
            json={"username": "admin", "password": "admin"},
        )
    assert response.status_code == 200
    body = response.json()
    assert "access_token" in body
    assert body["token_type"] == "bearer"


@pytest.mark.asyncio
async def test_protected_route_without_token() -> None:
    from services.api.app.main import app

    transport = ASGITransport(app=app)
    async with AsyncClient(transport=transport, base_url="http://test") as client:
        response = await client.get("/api/v1/assets")
    assert response.status_code == 401
```

```bash
pytest tests/test_auth.py -v
```

Обидва тести мають пройти.

✅ **Перевірка:** `pytest` локально проходить 4 тести (2 smoke + 2 auth). `pytest --cov=services --cov=shared` показує coverage > 20%.

---

### Задача 8 (1 год): Перший push + Green CI

> 💡 **Навіщо:** перший зелений GitHub Actions — це **публічна декларація**, що проєкт існує і працює.

```bash
git add .
git status   # перегляньте, що додається
git commit -m "feat: initial scaffold with working local stack and CI"
git push -u origin main
```

Перейди у GitHub → Actions tab. Має запуститись workflow з jobs:
- `lint` (~2 хв)
- `test` (~3 хв)
- `security-scan` (~4 хв)

**`build` job не запуститься** на першому пуші, бо в scaffold він під `if: github.ref == 'refs/heads/main' && github.event_name == 'push'` і потребує merge з PR. Це нормально.

Найімовірніше, **щось упаде**. Цього очікують. Подивись логи, виправ, запуш фікс:

```bash
git add -p   # перегляньте, що змінюється
git commit -m "fix: <конкретна проблема>"
git push
```

Типові перші падіння:
- `ruff` хоче імпорти в іншому порядку → запусти `make format` локально
- `mypy` ругається на щось у scaffold → подивись на помилку, або виправ типи, або додай `# type: ignore[конкретний-код]` з коментарем чому

Після кожного фіксу — окремий маленький commit. Це **сильний сигнал у git history**: ти не "велика бомба з 1500 LOC", а ітеративний інженер.

Додай GitHub Actions badge у `README.md`:

```markdown
[![CI](https://github.com/USER/cve-watchtower/actions/workflows/ci.yml/badge.svg)](https://github.com/USER/cve-watchtower/actions)
```

(вже є в scaffold-README, треба підставити свій username)

✅ **Перевірка:** на сторінці репо біля назви — зелений чекмарк. У Actions tab останній run — `success` на всіх 3 jobs.

---

## ⚠️ Типові помилки та troubleshooting

### Загальні проблеми

| Симптом | Причина | Як виправити |
|---------|---------|--------------|
| `make up` висне на "Pulling postgres" | Network до Docker Hub повільний | Зачекай 5-10 хв при першому запуску; pgvector image ~400MB |
| `postgres` контейнер restart loop | Конфлікт існуючого Postgres на host'і (порт 5432) | `sudo systemctl stop postgresql` або зміни port mapping у compose: `"5433:5432"` |
| `api` контейнер `unhealthy` | Не може зв'язатись з postgres | Перевір логи: `docker compose logs api`. Найчастіше — змінні env не підхопились. Перезапусти: `make down && make up` |
| `alembic revision` створює порожню міграцію | `env.py` не бачить моделі | Перевір імпорт `from shared.models import Base`. Якщо `ModuleNotFoundError` — перевір `prepend_sys_path = .` у `alembic.ini` |
| `pre-commit` падає на ruff в IDE-згенерованих файлах | IDE додало імпорти, які ruff не любить | `make format` і закомить виправлений варіант |
| GitHub Actions падає на `pip install -e ".[dev]"` | Версія Python в Actions не співпадає | Перевір `env.PYTHON_VERSION` у ci.yml і `requires-python` у pyproject.toml |
| MinIO `/health` повертає `degraded` | Bucket не створено автоматично | Це OK — bucket створюється при першому use в Задачі 5 (NVD ingestion). Або вручну: відкрий http://localhost:9001, створи `raw-feeds` і `sboms` |
| `Connection refused` у тестах | API намагається підключитись до Postgres, який у Docker | Тести через ASGITransport (як у scaffold) не йдуть в БД. Якщо хочеш integration test з БД — використовуй testcontainers (W2+) |

### Платформо-специфічні

**macOS:** Docker Desktop може жерти 8+ GB RAM. Якщо ноут гальмує — у Docker Desktop → Settings → Resources, зменши до 6 GB / 4 CPU.

**Windows + WSL2:** запускай все з WSL terminal, не з PowerShell. `make` має бути встановлений в Ubuntu inside WSL.

**Linux:** якщо `docker` команда вимагає `sudo` — додай користувача в `docker` group: `sudo usermod -aG docker $USER` і **перелогінься**.

### CI-специфічні

**`security-scan` падає на gitleaks з false positive** на тестових даних — створи `.gitleaks.toml`:

```toml
[allowlist]
description = "Test fixtures and example values"
paths = [
    '''tests/.*''',
    '''.env.example'''
]
```

**Trivy scan показує critical CVE у scaffold base image** — `python:3.12-slim` має кілька стабільних issues. У scaffold-CI ми використовуємо `exit-code: "0"` для filesystem scan, щоб не блокувати ранній development. У W8 переходимо на `exit-code: "1"`.

---

## ✅ Чекліст результатів тижня

### Артефакти
- [ ] GitHub-репо `cve-watchtower` створено і має зелений CI badge
- [ ] `make up` піднімає 7 контейнерів, всі `Up` або `Up (healthy)`
- [ ] `make migrate` створює 7+ таблиць у Postgres
- [ ] `/health` повертає `status: ok` через `curl http://localhost:8000/health`
- [ ] Swagger UI на `/docs` показує всі endpoints
- [ ] Через UI можна зареєструватись (login), створити Asset, отримати список
- [ ] `pytest` запускається локально і проходить ≥4 тестів
- [ ] `pre-commit` блокує `git commit` з порушеннями

### Навички
- [ ] Розумієш різницю між **bind mount** і **named volume** у Docker
- [ ] Можеш пояснити, чому ми використовуємо Alembic, а не `Base.metadata.create_all()`
- [ ] Розумієш, що `git push` тригерить GitHub Actions, і як читати логи failed run
- [ ] Можеш зайти у psql контейнер і виконати `SELECT * FROM ...`

### GitHub deliverable
- [ ] README з робочим quickstart і CI badge
- [ ] Перший green CI run
- [ ] Мінімум 5-7 commits з осмисленими messages (не "fix" / "wip")
- [ ] Принаймні 1 PR з виправленням CI (це нормальна історія)

---

## 🎤 Interview Prep

### Питання, які тобі зададуть

| Питання | Де ти це робив | Ключові слова відповіді |
|---------|----------------|--------------------------|
| "Чому monorepo, а не окремий репо на сервіс?" | Задача 1 | shared code, atomic changes, single CI, service boundaries via queues |
| "Як ти керуєш database migrations?" | Задача 5 | Alembic, autogenerate, never edit applied migration, forward-only in prod |
| "Що робить твій CI pipeline?" | Задача 8 | lint stage, test stage, security scan, multi-arch build, image signing in W8 |
| "Чим відрізняється `docker compose` від Kubernetes?" | Задача 4 | local dev orchestration vs production orchestration, declarative vs imperative, no self-healing в Compose |
| "Як ти налагоджуєш проблеми у multi-container setup?" | Задача 4 + troubleshooting | `docker compose logs <service>`, `exec` у контейнер, health checks, перевірка networking між контейнерами |
| "Що таке health check і чим liveness відрізняється від readiness?" | Задача 4 | liveness — "сервіс живий, не падай"; readiness — "сервіс готовий приймати трафік"; в Compose є тільки healthcheck, в k8s ці два різняться |
| "Як ти захищаєш секрети у dev environment?" | Задача 4 | `.env` поза git, `.env.example` як шаблон, pre-commit з gitleaks, у W9 — Sealed Secrets для k8s |

### Питання, які задай ТИ (роботодавцю)

- "Як у вас організовано dev environment — Docker Compose, Tilt, Skaffold, чи щось своє?"
- "Як у вашій команді працює міграційний workflow — feature branches з власними міграціями чи централізована черга?"
- "Який у вас pipeline для нової фічі від PR до prod — скільки stages, скільки часу займає?"
- "Чи використовуєте ви pre-commit hooks команда чи тільки CI?"

---

## 📦 Що залишається для W2

Після цього тижня в тебе є **скелет**. У W2 додаси **дихання**: реальні CVE-дані почнуть текти у Postgres.

Конкретно:
- NVD API key зареєструвати (5 хв)
- Запустити `worker-nvd` (вже в scaffold) на реальних даних
- Додати Prometheus метрики у worker
- ADR-0006 написати

**Не починай W2 раніше**, ніж усі чекбокси W1 закриті. Спокуса велика, але кожен незакритий пункт буде боліти у W3-W4.

---

## Ресурси (за необхідністю)

- **Ресурс:** [Docker Compose specification](https://docs.docker.com/compose/compose-file/) — повна референс на 2026 рік
- **Ресурс:** [Alembic Tutorial](https://alembic.sqlalchemy.org/en/latest/tutorial.html) — офіційний 30-хвилинний tour
- **Ресурс:** [GitHub Actions: Workflow syntax](https://docs.github.com/en/actions/using-workflows/workflow-syntax-for-github-actions) — синтаксис для довідки
- **Ресурс:** [Twelve-Factor App](https://12factor.net/) — фундаментальні принципи cloud-native додатків, прочитати перед W5

Час на тиждень: ~10 годин. Якщо встиг швидше — почитай 12factor (це інвестиція у W5). Якщо повільніше — нічого страшного, перенеси частину Задачі 6/7 на наступний тиждень, але **Задачі 1-5 і 8 закрий обов'язково**.
