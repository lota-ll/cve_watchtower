# CVE Watchtower — 10-тижневий MVP Roadmap

> Принцип: щотижня є **demoable slice** — щось, що можна показати/запустити, а не просто «накопичений код».

| Тиждень | Тема | Deliverable | Що з'являється в CV |
|--------:|------|-------------|---------------------|
| **1** | Скелет + локальна розробка | `docker compose up` → FastAPI відповідає `/health`, Postgres + Redis + MinIO живі. Базовий CI: ruff + mypy + pytest. | Monorepo з 7 сервісами, pre-commit hooks, GitHub Actions |
| **2** | Модель даних + NVD ingestion | Alembic-міграції. `worker-nvd` тягне incremental NVD feed, кладе в Postgres + сирий JSON у MinIO. APScheduler запускає щодня о 03:00. | SQLAlchemy 2.0 async, Alembic, Dramatiq actors, MinIO як S3-compatible storage |
| **3** | OSV + Enrichment | `worker-osv` (OSV.dev API). `worker-enrichment` мерджить EPSS scores з FIRST.org і CISA KEV. Дедуплікація CVE по `cve_id`. | Multi-source data pipeline, conflict resolution |
| **4** | Matcher + Notifier | Користувач завантажує SBOM (CycloneDX/SPDX JSON) → парсинг → assets у БД. `worker-matcher` за cron-ом матчить assets ↔ vulnerabilities, створює `Finding`-записи. `worker-notifier` шле Telegram через твій Cloudflare Worker proxy. | SBOM parsing (`cyclonedx-python-lib`), event-driven notifications |
| **5** | Frontend MVP + k3s deploy | Next.js 15: список assets, findings, з фільтрами по severity/EPSS. Перший deploy на Oracle Cloud k3s. Kustomize `base/` + `overlays/staging`. Traefik ingress + cert-manager + Let's Encrypt. | Next.js 15, k3s, Kustomize, TLS automation |
| **6** | GitOps з ArgoCD | Окремий `infra` репо. ArgoCD на k3s, watches `infra/main`. CI на push в app-repo: build → push GHCR → bump image tag у `infra` через bot-PR. | ArgoCD, GitOps workflow, image promotion |
| **7** | Observability stack | Prometheus + Grafana + Loki + OTel Collector у k3s. Кастомні метрики з FastAPI/Dramatiq. 3 дашборди: system, ingestion pipeline, business (CVEs/day, top vendors). Alertmanager → Telegram. | LGTM-стек, OpenTelemetry instrumentation |
| **8** | DevSecOps pipeline | CI розширюється: gitleaks, Semgrep, Trivy (deps + image), Checkov (на Terraform з W9), syft (SBOM), cosign keyless signing з GitHub OIDC, SLSA provenance. README/SECURITY.md з threat model. | Supply chain security, image signing, SBOM-as-artifact |
| **9** | IaC + Secrets | OpenTofu модулі: `oci-k3s-node`, `cloudflare-dns`. Remote state у Cloudflare R2. Ansible-роль для k3s bootstrap. Sealed Secrets для всіх env. | Terraform/OpenTofu, Ansible, secrets management |
| **10** | Polish + Capstone демо | README з архітектурною діаграмою, RUNBOOK, 3-5 ADR. GIF/відео демо. Chaos-експеримент: видалити Postgres pod → показати recovery. Запис у README результатів `kube-bench`. | Documentation maturity, ADR, production-readiness |

## Ключовий принцип — кожен тиждень закривати feature branch у `main`

Не накопичувати «велику ітерацію» на 3 тижні. У співбесіді сильніше виглядає **частий commit-graph з осмисленими PR**, ніж 5 monster-комітів.

## Обмеження ресурсів

- Тижні 1-4 — локально (Docker Compose)
- Тиждень 5 — переїзд на Oracle Cloud Always Free (1 ARM VM, k3s single-node)
- Тиждень 6+ — все працює там же, плюс GitHub Actions для CI

Якщо тиждень не «влізає» — переноси частину на наступний, але **не пропускай deliverable**.
