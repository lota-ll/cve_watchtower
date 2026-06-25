# CVE Watchtower — Структурований план виконання

> Цей документ — твоя робоча мапа. Відкривай на початку кожного тижня, відмічай виконані кроки.

---

## Частина 1 — Ментальна карта репозиторію

Перш ніж писати код, треба зрозуміти, **де що живе**. У проєкті є три шари, які ти не повинен змішувати:

### Шар 1 — Application code (логіка додатку)

Тут живе **код, який щось робить**: приймає HTTP-запити, тягне CVE з NVD, рахує priority score, шле повідомлення. Цей код не знає, де він буде розгорнутий — на твоєму ноутбуці, в Docker Compose, у k3s, чи на EKS.

| Шлях | Що тут |
|------|--------|
| `shared/` | Спільний код: SQLAlchemy моделі, Pydantic схеми, конфіг, логування, db session |
| `services/api/` | FastAPI застосунок: routes, dependencies, OpenAPI |
| `services/worker-nvd/` | Dramatiq worker для NVD ingestion |
| `services/worker-osv/` | Dramatiq worker для OSV.dev |
| `services/worker-enrichment/` | EPSS + KEV merger |
| `services/worker-matcher/` | Asset ↔ Vulnerability matcher |
| `services/worker-notifier/` | Telegram/email dispatcher |
| `services/scheduler/` | APScheduler trigger service |
| `frontend/` | Next.js 15 dashboard (з'явиться на W5) |
| `tests/` | Pytest tests |
| `alembic/` | Database migrations |

**Правило шару 1:** код повинен працювати локально через `python -m ...` без жодних YAML-маніфестів. Якщо `pytest` залежить від k8s — це неправильно.

### Шар 2 — Build & Packaging (як код перетворюється на артефакт)

Тут описано, **як зробити з вихідників запускний контейнер**. Це міст між Шаром 1 і Шаром 3.

| Шлях | Що тут |
|------|--------|
| `Dockerfile` | Multi-stage збірка для всіх Python-сервісів |
| `pyproject.toml` | Python deps, lint/type-check конфіг |
| `Makefile` | Локальні команди для розробника |
| `.pre-commit-config.yaml` | Хуки, що запускаються перед `git commit` |
| `.github/workflows/ci.yml` | CI: lint → test → security scan → build → sign → push |

### Шар 3 — Infrastructure & Deploy (де і як воно крутиться)

Тут описано **де код запускається в реальному світі**. Жодного бізнес-коду тут немає — лише YAML, HCL, Bash.

| Шлях | Що тут | З якого тижня |
|------|--------|---------------|
| `docker/compose.dev.yaml` | Локальна розробка | W1 |
| `infra/k8s/base/` | Базові Kubernetes маніфести (Kustomize base) | W5 |
| `infra/k8s/overlays/staging/` | Patch'і для staging оточення | W5 |
| `infra/k8s/overlays/prod/` | Patch'і для prod оточення (майбутнє) | W5 |
| `infra/argocd/` | Application манифести для ArgoCD | W6 |
| `infra/monitoring/` | Grafana dashboards, Prometheus rules, Alertmanager config | W7 |
| `infra/terraform/` | OpenTofu модулі для Oracle Cloud + Cloudflare | W9 |
| `infra/ansible/` | Provisioning playbooks для VPS | W9 |

### Шар 4 — Project meta (документація і governance)

| Шлях | Що тут |
|------|--------|
| `README.md` | Огляд + quick start |
| `docs/adr/` | Architecture Decision Records |
| `SECURITY.md` | Threat model, supply chain практики (W8) |
| `RUNBOOK.md` | Як діагностувати і фіксити інциденти (W10) |
| `PLAN.md` | Цей файл |
| `ROADMAP.md` | Короткий 10-тижневий roadmap |

### Правило великого пальця: "Де я пишу — код чи конфіг?"

Постав собі питання: **«якщо я завтра вирішу перенести проєкт з k3s на EKS — що зміниться?»**

- Якщо файл **не зміниться** — це Шар 1 (app code) або Шар 4 (meta).
- Якщо файл **повністю переписується** — це Шар 3 (infra).
- Якщо файл **частково зміниться** (наприклад, base image у Dockerfile) — це Шар 2.

Хороший проєкт мінімізує те, що в Шарі 3. Поганий — змішує бізнес-логіку з URL'ами Kubernetes API.

---

## Частина 2 — Поетапний план виконання

Кожен тиждень має фіксований формат:

- **🎯 Ціль** — однією фразою
- **📦 Артефакти** — що з'явиться нового
- **🧩 Послідовність** — нумеровані кроки з тегами `[APP]`, `[INFRA]`, `[META]`
- **✅ Acceptance** — як зрозуміти, що тиждень закритий
- **📤 Git** — як комітити (приблизна кількість PR)

Тег пояснює, в якому шарі ти працюєш на цьому кроці.

---

## ⚙️ Тиждень 1 — Скелет, що дихає

**🎯 Ціль:** локальний стек з `make up` піднімається, API відповідає `/health`, CI зелений.

### 📦 Артефакти
- Налаштований локальний dev environment (Docker Compose)
- Працююча Alembic-міграція initial schema
- Робочий CI: lint + tests + базовий security scan
- Перший коміт у `main` з working baseline

### 🧩 Послідовність

1. **[META]** Створи новий GitHub-репо `cve-watchtower` (public, бо тоді GHCR і CI безкоштовні).
2. **[META]** Скопіюй scaffold у репо. Зроби `git init && git add . && git commit -m "chore: initial scaffold"`.
3. **[INFRA]** Створи `.env` з `.env.example`. Поки що `NVD_API_KEY` залиш порожнім — додаси наступного тижня.
4. **[APP]** Встанови деп локально: `python -m venv .venv && source .venv/bin/activate && pip install -e ".[dev]"`. Це дає тобі ruff, mypy, pytest для локальної роботи без Docker.
5. **[META]** Налаштуй pre-commit: `pre-commit install`. Спробуй `git commit` з зайвим whitespace — має заблокувати.
6. **[INFRA]** Запусти стек: `make up`. Перевір `docker compose ps` — усі сервіси `healthy`.
7. **[APP]** Згенеруй першу міграцію: `make revision m="init schema"`. Перевір файл, що з'явився у `alembic/versions/`. Якщо там пусто (`pass` у `upgrade`) — у `alembic/env.py` неправильно імпортується `Base.metadata`. Виправ.
8. **[APP]** Застосуй міграцію: `make migrate`. Перевір через `make psql` що таблиці є: `\dt`.
9. **[APP]** Відкрий http://localhost:8000/docs — Swagger має показати всі endpoints. Перевір `/health` — має повернути `status: ok`.
10. **[APP]** Спробуй залогінитись через `/auth/login` (`admin`/`admin` з .env). Скопіюй токен, відкрий `/api/v1/vulnerabilities` з Authorize → має повернути порожній список без помилки.
11. **[APP]** Напиши свій перший тест: розшир `tests/test_smoke.py`, перевір що POST `/api/v1/assets` без авторизації повертає 401.
12. **[META]** Запуш у GitHub. Дочекайся, що CI пройде (зелений чекмарк). Якщо щось падає — фікси у новому PR.
13. **[META]** Додай GitHub Actions badge в `README.md`.

### ✅ Acceptance
- [ ] `make up && make migrate` піднімає стек з нуля
- [ ] `curl http://localhost:8000/health | jq` повертає `status: ok`
- [ ] `pytest` локально проходить
- [ ] CI workflow зелений у GitHub
- [ ] Pre-commit блокує брудний коміт
- [ ] У `docs/adr/` є мінімум 2 ADR (один є в scaffold)

### 📤 Git
- 1 initial commit
- 1-2 PR з фіксами/доповненнями (типу зеленіння CI)

### ⚠️ Типові пастки W1
- **`alembic revision --autogenerate` створює порожню міграцію** — це означає, що Alembic не бачить моделі. Перевір імпорт у `alembic/env.py`: `from shared.models import Base`. Якщо помилка `ModuleNotFoundError` — додай `prepend_sys_path = .` у `alembic.ini` (вже є).
- **Postgres не піднімається** — перевір, чи 5432 порт не зайнятий локальним постгрі. Зміни port mapping у compose або зупини локальний.
- **CI падає на mypy** — у scaffold mypy стоїть з `continue-on-error: true`. Це навмисно, бо строгий mypy на старті блокуватиме PR'и.

---

## 📥 Тиждень 2 — NVD Ingestion

**🎯 Ціль:** щодня о 03:00 UTC автоматично завантажуються нові CVE з NVD у Postgres, сирі снепшоти — у MinIO.

### 📦 Артефакти
- Працюючий `worker-nvd` (вже є в scaffold, треба запустити і налагодити)
- Перші реальні дані в БД (50-500 CVE за тиждень)
- Скрипт для ручного запуску ingestion (без чекання cron)
- Метрики у `/metrics` для ingestion runs

### 🧩 Послідовність

1. **[META]** Зареєструйся на https://nvd.nist.gov/developers/request-an-api-key. Ключ приходить на email за хвилину. Постав у `.env`.
2. **[INFRA]** Перезапусти контейнери: `make down && make up` щоб підхопити ключ.
3. **[APP]** Допиши в `services/worker-nvd/app/worker.py` (вже багато готового) метод, який можна викликати з CLI. Створи `services/worker-nvd/app/__main__.py`:
   ```python
   import asyncio
   from .worker import _run_ingestion
   asyncio.run(_run_ingestion())
   ```
4. **[APP]** Запусти ручне ingestion: `docker compose -f docker/compose.dev.yaml exec worker-nvd python -m services.worker_nvd.app`. Дивись логи — мають бути `nvd.run.started` і `nvd.run.finished`.
5. **[APP]** Перевір БД: `make psql` → `SELECT COUNT(*) FROM vulnerabilities;`. Має бути число > 0.
6. **[APP]** Перевір MinIO: відкрий http://localhost:9001 (логін `minioadmin`/`minioadmin`), знайди bucket `raw-feeds`, переконайся, що manifest з'явився.
7. **[APP]** Запусти через API: відкрий http://localhost:8000/docs, виконай `GET /api/v1/vulnerabilities` — мають бути CVE.
8. **[APP]** Додай Prometheus метрики у worker: лічильники `nvd_records_fetched_total`, `nvd_run_duration_seconds` (histogram). Експорт через `prometheus_client.start_http_server(9100)`.
9. **[APP]** Перевір, що scheduler service бачить job: переглянь логи `make logs`, при старті має бути `scheduler.starting jobs=['nvd-daily', ...]`.
10. **[APP]** Для тесту scheduler — тимчасово зміни cron на `CronTrigger(minute='*/5')` (кожні 5 хв), запусти, переконайся, що Dramatiq actor спрацьовує. **Поверни назад до 03:00 перед commit'ом.**
11. **[APP]** Додай тест: `tests/test_nvd_normalise.py` з фікстурою NVD JSON response, перевір що `_normalise()` правильно витягує severity, EPSS-поля, CVSS vector.
12. **[META]** Напиши ADR-0006: «NVD as primary CVE source — rate limits, cursor strategy, deduplication» (короткий — 1 сторінка).
13. **[META]** Commit + PR з описом "feat(ingestion): NVD daily delta worker".

### ✅ Acceptance
- [ ] Хоч раз успішно завантажилися CVE за останні 7 днів
- [ ] У `ingestion_runs` таблиці є запис з `finished_at IS NOT NULL` і `error_count = 0`
- [ ] MinIO bucket `raw-feeds` містить manifest
- [ ] API `/api/v1/vulnerabilities?min_epss=0.5` повертає реальні дані
- [ ] Тест на `_normalise()` проходить
- [ ] Scheduler service в логах показує наступний `next_run_time`

### 📤 Git
- 2-3 PR: один великий «NVD ingestion готовий», окремі дрібні на ADR і тести

### ⚠️ Типові пастки W2
- **NVD повертає 403 / 429** — це rate limit. Перевір, що ключ підставився (`echo $NVD_API_KEY` всередині контейнера через `docker exec`). Без ключа ліміт настільки жорсткий, що повний завантаження не пройде.
- **Async warning у Dramatiq** — Dramatiq actor — sync. Не намагайся зробити його `async def`. Викликай `asyncio.run()` всередині, як показано в scaffold.
- **JSONB поля порожні в БД** — перевір, що в `_normalise()` ти точно повертаєш `dict`, а не `None`.

---

## 📥 Тиждень 3 — OSV + EPSS + KEV Enrichment

**🎯 Ціль:** є три джерела даних, які щодня збагачують одну й ту саму `Vulnerability`-таблицю; дедуплікація по `cve_id` працює.

### 📦 Артефакти
- `services/worker-osv/app/worker.py` — за патерном NVD
- `services/worker-enrichment/app/worker.py` — EPSS + KEV
- Заповнені поля `epss_score`, `epss_percentile`, `in_cisa_kev`, `kev_due_date`
- Логіка дедуплікації (один CVE з двох джерел = один рядок у `vulnerabilities`)

### 🧩 Послідовність

1. **[APP]** Скопіюй `worker-nvd` як шаблон у `worker-osv`. OSV API простіший: одна точка `https://api.osv.dev/v1/query` приймає purl/cpe і повертає список вразливостей. Менше пагінації, але треба робити запит per-package, не batch.
2. **[APP]** Реалізуй стратегію: тягни OSV не за «дельтою часу», а **per-asset** — для кожного відомого Asset робиш запит. Це обмежує обсяг даних твоїми реальними залежностями.
3. **[APP]** Дедуплікація: при upsert OSV-запису перевіряй, чи `cve_id` уже існує. Якщо так — merge тільки відсутні поля, не перезаписуй усе.
4. **[APP]** `worker-enrichment` тягне два feed'и: EPSS (https://api.first.org/data/v1/epss — JSON з batch підтримкою до 100 CVE per request) і KEV (https://www.cisa.gov/sites/.../known_exploited_vulnerabilities.json — один великий JSON ~1000 записів). Updates існуючих `Vulnerability` записів.
5. **[APP]** Додай у `Vulnerability` модель computed property `priority_score` або зроби окрему таблицю/view. Формула приблизно:
   ```
   priority = (cvss_v3_score or 5.0) * 0.4
            + (epss_score or 0.0) * 100 * 0.4
            + (50.0 if in_cisa_kev else 0) * 0.2
   ```
   Це не наука — це твоя інженерна оцінка. У ADR-0007 поясни вибір.
6. **[INFRA]** Додай в `scheduler/main.py` два нових тригери (вже є заглушки — розкоментуй).
7. **[APP]** Тести: моки httpx-відповідей для OSV, EPSS, KEV. Принаймні happy path + один edge case на кожен.
8. **[META]** ADR-0007: «Priority scoring strategy».
9. **[META]** Commit + PR.

### ✅ Acceptance
- [ ] У `vulnerabilities` рядки мають заповнені `epss_score` і `in_cisa_kev`
- [ ] У `vulnerability_source_records` для одного `cve_id` бувають записи з різних `source` (NVD + OSV)
- [ ] `GET /api/v1/vulnerabilities?in_kev=true` повертає ненульовий список
- [ ] Тести на нормалізацію проходять
- [ ] У логах workers видно `enrichment.epss.batch_updated count=N`

### 📤 Git
- 2-3 PR

---

## 🎯 Тиждень 4 — Matcher + Notifier

**🎯 Ціль:** користувач завантажує SBOM → за годину отримує Telegram-сповіщення з findings.

### 📦 Артефакти
- `services/worker-matcher/app/worker.py`
- Налагоджена end-to-end демо: SBOM-upload → assets → findings → Telegram
- Логіка suppression (якщо finding `SUPPRESSED`, нотифікації повторно не йдуть)

### 🧩 Послідовність

1. **[APP]** Сформулюй стратегію матчінгу. Для MVP — простий пошук по `Asset.product + Asset.version` у `Vulnerability.affected_products` (JSONB). Використовуй PostgreSQL JSONB `@>` операції. Складніший CPE-matching залиш на v2.
2. **[APP]** `worker-matcher` actor: бере всі `OPEN` finding'и старіше за 6 годин + усі нові vulnerabilities з останніх 24 годин, проганяє матчінг, створює нові `Finding`-записи.
3. **[APP]** Після створення finding-batch — `worker-matcher` посилає Dramatiq message в `worker-notifier` зі списком finding IDs. Notifier уже є в scaffold.
4. **[APP]** Дедуплікація notifications: `notified_at IS NOT NULL` означає, що ми вже надсилали. Не надсилай повторно.
5. **[APP]** Suppression UI: PATCH `/api/v1/findings/{id}` зі `status: SUPPRESSED` (вже є endpoint у scaffold) має зупинити повторні нотифікації.
6. **[APP]** Тест end-to-end (testcontainers): upload SBOM → запусти matcher → перевір, що Finding створений → перевір (через mock) що notifier отримав правильний payload.
7. **[META]** Зафіксуй у `README.md` real demo workflow зі скріншотами Telegram-нотифікацій.
8. **[META]** Commit + PR.

### ✅ Acceptance
- [ ] SBOM upload через API працює (передай свій реальний syft-згенерований SBOM)
- [ ] Через `worker-matcher` дзвінок створюються Finding-записи
- [ ] Telegram-канал отримує реальне сповіщення
- [ ] PATCH на SUPPRESSED зупиняє повторні нотифікації
- [ ] E2E тест проходить у CI

### 📤 Git
- 2-3 PR

**🚦 Контрольна точка:** після W4 у тебе **повністю функціональний MVP** з 4 джерелами і нотифікаціями. З цього моменту фокус зміщується з **«що додаток робить»** на **«як ми його деплоїмо і моніторимо»**.

---

## 🚀 Тиждень 5 — Frontend + Перший Deploy на k3s

**🎯 Ціль:** проєкт живе на публічній адресі з HTTPS, є дашборд з findings.

### 📦 Артефакти
- `frontend/` — Next.js 15 з 3-4 сторінками
- `infra/k8s/base/` — Kustomize base для всіх 7+ сервісів
- `infra/k8s/overlays/staging/` — patches для staging
- VPS на Oracle Cloud Always Free з k3s
- Публічний URL з Let's Encrypt TLS

### 🧩 Послідовність

1. **[INFRA]** Створи Oracle Cloud Free Tier акаунт. Дотримуйся: реєстрація просить картку для верифікації, але не списує. Регіон вибирай той, де є вільні ARM ресурси (Always Free часто заповнений, спробуй кілька home regions).
2. **[INFRA]** Через OCI UI створи VM: VM.Standard.A1.Flex, 4 OCPU, 24 GB RAM, Ubuntu 22.04. Налаштуй ingress rules (порти 22, 80, 443, 6443). SSH-ключ обов'язково.
3. **[INFRA]** SSH на VM. Встанови k3s: `curl -sfL https://get.k3s.io | sh -`. Файл `kubeconfig` скопіюй до себе локально в `~/.kube/config-watchtower`.
4. **[INFRA]** Локально: `export KUBECONFIG=~/.kube/config-watchtower && kubectl get nodes` має повернути одну ноду в `Ready`.
5. **[INFRA]** Створи `infra/k8s/base/` з YAML на кожен сервіс: Deployment, Service. Для шаблону подивись готові приклади — їх багато в репо `kustomize/examples`.
6. **[INFRA]** Створи namespace `watchtower-staging`, ConfigMap для config, Secret заглушку (поки звичайний Secret, не Sealed).
7. **[INFRA]** Postgres, Redis, MinIO у k8s — три варіанти: (a) StatefulSet з local-path-provisioner (k3s default) — найпростіше, (b) cloud-managed RDS — потім, (c) bitnami helm charts — компроміс. Для MVP **бери варіант (a)**.
8. **[INFRA]** Налаштуй Traefik (приходить з k3s) як ingress. Створи IngressRoute для API і Frontend.
9. **[INFRA]** Встанови cert-manager: `kubectl apply -f https://github.com/cert-manager/cert-manager/releases/download/v1.16.0/cert-manager.yaml`. Створи ClusterIssuer Let's Encrypt.
10. **[INFRA]** Налаштуй DNS через Cloudflare: `api.watchtower.твій-домен`, `app.watchtower.твій-домен`. Якщо домену немає — купи на Namecheap (~$10/рік) або використай безкоштовний `.dev` через Freenom-аналоги.
11. **[APP]** Створи `frontend/` через `npx create-next-app@latest frontend --typescript --tailwind --app`.
12. **[APP]** Сторінки: `/` (overview з лічильниками), `/findings` (таблиця з фільтрами), `/assets` (список + upload SBOM), `/vulnerabilities` (browse catalog).
13. **[APP]** API client через `openapi-fetch` (тип-безпечно з OpenAPI-схеми, яку експортує FastAPI).
14. **[INFRA]** Frontend Dockerfile + додай у Kustomize base.
15. **[INFRA]** Push images у GHCR (CI вже це робить). Зроби `kubectl apply -k infra/k8s/overlays/staging/`.
16. **[INFRA]** Перевір: `kubectl get pods -n watchtower-staging` — всі `Running`. Відкрий `https://api.watchtower.твій-домен/health` — має повернути JSON через HTTPS.
17. **[META]** ADR-0003 (Orchestration), ADR-0004 (Kustomize).
18. **[META]** Скріншот дашборду додай у README.

### ✅ Acceptance
- [ ] `kubectl get pods -A` все `Running` на VPS
- [ ] HTTPS працює, сертифікат від Let's Encrypt (не self-signed)
- [ ] Frontend відкривається у браузері, бачить дані з API
- [ ] Telegram-нотифікації приходять з production-env

### 📤 Git
- 4-5 PR: великий "frontend MVP", великий "k3s deployment", середні per-feature

### ⚠️ Типові пастки W5
- **Oracle Cloud "Out of capacity"** — намагайся в різні регіони і часи дня. Це найгірший момент проєкту, бо не від тебе залежить. План B: Hetzner CX22 за €4.5/міс.
- **Multi-arch образи** — твоя VM ARM. Збірка тільки amd64 не запуститься. У CI ми збираємо для обох (`linux/amd64,linux/arm64`).
- **cert-manager не видає сертифікат** — типово через DNS, що ще не пропагувався. Перевір `kubectl describe certificate -n watchtower-staging`. Якщо стоїть «pending» більше 10 хв — звір DNS через `dig api.watchtower.твій-домен`.

---

## 🔄 Тиждень 6 — GitOps з ArgoCD

**🎯 Ціль:** ти більше **не виконуєш `kubectl apply` руками**. Pull-request в інфра-репо → ArgoCD деплоїть.

### 📦 Артефакти
- Окремий GitHub репо `cve-watchtower-infra`
- ArgoCD інсталяція в k3s
- Application манифест для кожного сервісу
- CI bot, що bumpить image tag у infra-репо при push в app-репо

### 🧩 Послідовність

1. **[INFRA]** Створи репо `cve-watchtower-infra` (public). Перенеси туди `infra/k8s/`. У app-репо залиш тільки `infra/` як референс або видали.
2. **[INFRA]** Встанови ArgoCD: `kubectl create namespace argocd && kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml`. Це масивно — близько 7 deployment'ів.
3. **[INFRA]** Patch ArgoCD service на LoadBalancer або IngressRoute, доступ через `argocd.watchtower.твій-домен`.
4. **[INFRA]** Логін: `argocd admin initial-password -n argocd`. Зміни пароль.
5. **[INFRA]** Створи Application manifest у `infra/argocd/applications/watchtower-staging.yaml`, що дивиться на `cve-watchtower-infra` репо, гілку `main`, шлях `overlays/staging`, sync policy `automated` з `prune` і `selfHeal`.
6. **[INFRA]** Видали ручний deploy: `kubectl delete -k infra/k8s/overlays/staging`. ArgoCD має автоматично відновити.
7. **[INFRA]** У app-репо CI workflow додай step: після push image, зробити PR у infra-репо з bumpнутим image tag. Простіше за все — через `peter-evans/create-pull-request` action.
8. **[INFRA]** Опційно: налаштуй Renovate bot для автоматичного оновлення тегів.
9. **[META]** ADR-0005 (ArgoCD vs Flux).
10. **[META]** Скриншот ArgoCD UI з усіма Applications зеленими — у README.

### ✅ Acceptance
- [ ] ArgoCD UI відкривається, всі Applications `Healthy + Synced`
- [ ] Push коміту в app-репо → CI білдить → відкривається PR в infra-репо з новим тегом → merge → ArgoCD автоматично деплоїть
- [ ] Симулюй drift: `kubectl edit deployment api -n watchtower-staging`, зміни replicas. Перевір що ArgoCD за хвилину повернув назад (selfHeal).

### 📤 Git
- 3-4 PR: установка ArgoCD, переніс маніфестів, налаштування bumper

---

## 📊 Тиждень 7 — Observability

**🎯 Ціль:** на одному дашборді видно стан системи; коли щось ламається — приходить Telegram-алерт.

### 📦 Артефакти
- Prometheus + Grafana + Loki + OpenTelemetry Collector у k3s (через `kube-prometheus-stack`)
- 3 Grafana dashboards: System, Ingestion Pipeline, Business
- Alertmanager → Telegram через твій Cloudflare Worker
- OpenTelemetry instrumentation у FastAPI і workers

### 🧩 Послідовність

1. **[INFRA]** Установи `kube-prometheus-stack` через Helm: створи `infra/k8s/base/monitoring/` з HelmRelease (або через Helm chart application у ArgoCD).
2. **[INFRA]** Установи Loki + Promtail через `loki-stack` Helm chart.
3. **[INFRA]** Установи OpenTelemetry Collector через `opentelemetry-collector` Helm chart, налаштуй receivers (OTLP) і exporters (Tempo для traces, Loki для logs, Prometheus для metrics).
4. **[APP]** Додай OTel instrumentation в FastAPI (вже є залежність у `pyproject.toml`):
   ```python
   from opentelemetry.instrumentation.fastapi import FastAPIInstrumentor
   FastAPIInstrumentor.instrument_app(app)
   ```
5. **[APP]** Структуровані логи з trace_id — додай у `shared/logging.py` processor, що бере trace_id з OTel context.
6. **[APP]** Кастомні Prometheus метрики у workers (ти почав на W2): `ingestion_records_total`, `matcher_findings_created_total`, `notifier_sent_total`. Експорт через окремий порт + ServiceMonitor у k8s.
7. **[INFRA]** Створи 3 Grafana dashboards як JSON у `infra/monitoring/grafana/dashboards/`:
   - **System** — CPU/RAM/Disk per pod, мережа, помилки контейнерів
   - **Ingestion** — records/min per source, error rate, last successful run age
   - **Business** — кількість CVE додано за 24h, top vendors, EPSS distribution, open findings
8. **[INFRA]** Налаштуй PrometheusRules для алертів: «ingestion не виконувався 36 годин», «pod restart loop», «high memory usage», «certificate expires < 14 days».
9. **[INFRA]** Alertmanager config: route у Telegram через webhook (Cloudflare Worker proxy).
10. **[META]** ADR-0008: «Observability stack — LGTM, why not alternatives».
11. **[META]** README: gif з Grafana dashboard.

### ✅ Acceptance
- [ ] Grafana доступний за `grafana.watchtower.твій-домен`
- [ ] 3 dashboards показують live data
- [ ] Симулюй збій: зупини `worker-nvd` deployment, дочекайся алерт у Telegram
- [ ] У логах є `trace_id`, можна простежити запит від FastAPI → worker

### 📤 Git
- 3-5 PR

---

## 🛡 Тиждень 8 — DevSecOps Deep Dive

**🎯 Ціль:** твій pipeline і кластер — приклад supply chain security. Це твоя зона переваги, тут не економ.

### 📦 Артефакти
- Розширений CI: всі сканери увімкнено як required
- SBOM кожного релізу прикріплений до GHCR
- cosign-signature на кожен образ, з verification у k8s
- OPA Gatekeeper з policy'ями в кластері
- Falco для runtime security
- `SECURITY.md` з повноцінною threat model

### 🧩 Послідовність

1. **[META]** Розшир CI workflow:
   - gitleaks — вже є, залиш
   - Semgrep — додай custom rules у `.semgrep/`
   - Trivy на dependencies, на образи, на k8s маніфести (трим режимів)
   - Checkov для Terraform (з W9 буде релевантно)
   - Bandit для Python — додатково до Semgrep
2. **[META]** Зроби сканери `required` для PR — без зеленого scan'у merge заблокований.
3. **[INFRA]** cosign verification policy: створи `ClusterImagePolicy` через `policy-controller` (sigstore) — k8s буде відмовляти у запуску непідписаних образів.
4. **[INFRA]** OPA Gatekeeper: установи через Helm. Policy:
   - заборона `image: *:latest`
   - обов'язкові `resources.limits.memory`, `resources.requests.cpu`
   - заборона `privileged: true`
   - всі pods повинні мати labels `app.kubernetes.io/name`, `version`
5. **[INFRA]** Falco для runtime security: реагує на підозрілі syscalls. Запиши кілька алертів у Telegram.
6. **[INFRA]** Запусти kube-bench одноразово: `kubectl run kube-bench --rm -i --tty --image=docker.io/aquasec/kube-bench:latest -- run`. Скриншот результатів у README.
7. **[META]** Напиши `SECURITY.md` зі структурою:
   - **Threat model** (STRIDE для основних компонентів)
   - **Supply chain practices** (cosign, SBOM, SLSA)
   - **Secret management** (Sealed Secrets, у v2 — Vault)
   - **Vulnerability handling** (як ти повідомляєш про вразливості і як приймаєш звіти)
   - **Compliance considerations** (як цей сервіс міг би використовуватись у регульованому середовищі — намек на ТЗІ)
8. **[META]** Network policies: deny-all by default, явні egress allow для зовнішніх API.
9. **[META]** ADR-0009: «Supply chain security model».

### ✅ Acceptance
- [ ] CI містить мінімум 5 security scan steps, всі required
- [ ] Спроба `kubectl run nginx --image=nginx:latest` — заблокована OPA
- [ ] `cosign verify` на твоєму production-образі повертає успіх
- [ ] У GHCR releases прикріплені SBOM artifacts
- [ ] `SECURITY.md` повний, з threat model

### 📤 Git
- 5-7 PR (security — це багато дрібних змін)

---

## 🏗 Тиждень 9 — Infrastructure as Code

**🎯 Ціль:** інфраструктура, яку ти підняв руками на W5, тепер описана в коді і відновлюється з нуля за 30 хвилин.

### 📦 Артефакти
- `infra/terraform/modules/oci-k3s-node/` — створення VM + правил мережі
- `infra/terraform/modules/cloudflare-dns/` — DNS-записи
- `infra/terraform/environments/staging/` — environment-specific config
- `infra/ansible/playbooks/k3s-bootstrap.yaml` — установка k3s після створення VM
- Sealed Secrets для всіх env-секретів
- Remote state у Cloudflare R2

### 🧩 Послідовність

1. **[INFRA]** Установи OpenTofu локально: `brew install opentofu` або з GitHub releases.
2. **[INFRA]** Створи Cloudflare R2 bucket для tfstate. Підключи через S3-compatible API у backend config.
3. **[INFRA]** Напиши `modules/oci-k3s-node/`: VM, VCN, subnet, security list, public IP.
4. **[INFRA]** `modules/cloudflare-dns/`: запис A на public IP, опційно proxied=true.
5. **[INFRA]** `environments/staging/main.tf` що використовує обидва модулі.
6. **[INFRA]** Спочатку `tofu plan` — переглянь diff проти існуючої VM (якщо це новий проєкт у Terraform — буде хотіти створити, бо не керує існуючою). Варіанти: (a) `tofu import` існуючої VM, (b) знести існуючу і створити через `tofu apply` (простіше, бо ти все одно тестуєш recovery).
7. **[INFRA]** Ansible playbook: установка k3s, налаштування firewall, копіювання kubeconfig до bastion.
8. **[INFRA]** Helm bootstrap: ArgoCD сам себе встановлює через ApplicationSet, дивлячись у твій інфра-репо. App-of-apps pattern.
9. **[INFRA]** Sealed Secrets: установи controller у kluster (через ArgoCD), згенеруй public key, зашифруй всі секрети у репо: `kubeseal --controller-namespace kube-system < secret.yaml > sealed-secret.yaml`.
10. **[INFRA]** End-to-end recovery test: зроби `tofu destroy` (страшно, але навмисно), потім `tofu apply` + `ansible-playbook k3s-bootstrap.yaml`. ArgoCD має сам відновити все.
11. **[META]** Запиши процес у `RUNBOOK.md` як «Disaster recovery procedure».
12. **[META]** ADR-0010: «OpenTofu vs Terraform vs Pulumi».

### ✅ Acceptance
- [ ] `tofu plan` у чистому стані показує no changes (інфра відповідає коду)
- [ ] Disaster recovery: VM знесена, відтворена з коду, all services back online за <60 хв
- [ ] Жодного секрета у plain text у репо (gitleaks confirms)

### 📤 Git
- 4-6 PR

### ⚠️ Типові пастки W9
- **Terraform хоче destroy & recreate існуючу VM** — це нормально, якщо є state mismatch. Або імпортуй (`tofu import`), або погодься з recreation і використай це як disaster recovery вправу.
- **Cloudflare API rate limit** — обмеж parallelism: `tofu apply -parallelism=2`.

---

## ✨ Тиждень 10 — Polish & Capstone

**🎯 Ціль:** проєкт виглядає як **product**, який можна показати рекрутеру, а не «pet-project, що залишився на півдорозі».

### 📦 Артефакти
- Полірований README з архітектурною діаграмою, gif демо, badges
- Повний RUNBOOK
- 8+ ADR (по одній на кожне велике рішення)
- 2-3 хвилинне відео-демо
- Chaos engineering вправа задокументована
- Метрики проєкту: lines of code, test coverage, deploy frequency

### 🧩 Послідовність

1. **[META]** README рев'ю: 30-секундна цінність на самому верху, далі quickstart, потім architecture, потім features, потім посилання на ADR.
2. **[META]** Архітектурна діаграма: краще намалюй у Excalidraw або draw.io, експорт у SVG і поклади у `docs/architecture/`.
3. **[META]** Chaos test: `kubectl delete pod -n watchtower-staging postgres-0`. Зафіксуй у RUNBOOK: «що очікувано», «що сталося», «час відновлення».
4. **[META]** Запиши demo screencast (OBS): «ось upload SBOM → ось через 5 хв нотифікація → ось дашборд». 2 хв max. Завантаж у YouTube unlisted, лінк у README.
5. **[META]** Перевір всі ADR — у форматі MADR, з консистентним стилем.
6. **[META]** Додай розділ «Lessons learned» — ця річ читається першою на співбесіді.
7. **[META]** Контактуй з людьми у DevOps community (особисто або через коментарі на DOU) — попроси рев'ю repo. Реальний фідбек коштує дорожче за поліровану документацію.
8. **[META]** Опублікуй пост у LinkedIn / Telegram-канал @k_base_by_ll: «10 weeks, 1 project — what I built and why». Це публічна декларація і додатковий мотиватор не покинути.

### ✅ Acceptance
- [ ] README відкривається — за 30 сек ясно, що це і навіщо
- [ ] Архітектурна діаграма є і вона зрозуміла
- [ ] Demo відео існує
- [ ] Усі ADR заповнені
- [ ] Test coverage > 60%
- [ ] Жоден з 7 сервісів не падав за останній тиждень (uptime check через external service як uptimerobot.com)

### 📤 Git
- 5+ PR на полірування

---

## Частина 3 — Швидкий навігатор

**Я застряг і не знаю, що далі робити** → відкрий цей файл, знайди свій поточний тиждень, шукай перший незавершений `[ ]` у Acceptance.

**Я не знаю, де писати код для нової фічі** → правило великого пальця з Частини 1: «якщо я завтра поміняю k3s на EKS — цей файл зміниться?». Якщо ні — `services/` або `shared/`. Якщо так — `infra/`.

**Я хочу пропустити тиждень, бо нудно** → не роби. Замість пропуску — **скороти scope** на 50% (наприклад, у W7 зроби тільки 1 dashboard замість 3). Пропущений тиждень = діра у наративі CV.

**Я хочу зробити більше за тиждень** → не роби. Кожен пет-проєкт, який я бачив, помирав через over-engineering на 3-му тижні. Дотримуйся scope. На вільний час — пиши пост у Telegram-канал з тим, що вже зробив.

**Я хочу відмовитись від проєкту** → дай собі 48 годин, тоді переглянь. Якщо причина «нудно» — змінюй scope, не проєкт. Якщо «не лягає в роботу і життя» — заморозь на 2 тижні, далі продовжуй з W(N).

---

## Частина 4 — Що робити, коли проєкт «закритий»

Не закінчуй на W10. Після нього:

- **v2 ідеї** для подальшого розвитку: multi-tenancy, OIDC замість JWT, Temporal замість Dramatiq, переїзд на EKS на 1 тиждень з кредитами AWS Student, GitHub Security Advisories як 4-те джерело, Backstage portal зверху
- **Контент:** 2-3 пости на технічних спільнотах про конкретні рішення (наприклад, «How I do GitOps on Oracle Cloud Free Tier») — це додає до твого narrative ще один шар
- **Talks:** запропонуй виступ на українському DevOps мітапі. Тема — той самий проєкт, але з акцентом на security

Ключове: **проєкт — це засіб, не ціль**. Ціль — позиція Junior/Middle DevOps. Якщо в процесі W3 тобі прийде offer — проєкт переходить у «public hobby» статус, а ти йдеш у штат.
