# CVE Watchtower

> Self-hosted vulnerability monitoring platform. Track your assets (Docker images, SBOMs, CPE identifiers), get prioritized alerts only for CVEs that actually affect you — ranked by EPSS score and CISA KEV inclusion.

[![CI](https://github.com/USER/cve-watchtower/actions/workflows/ci.yml/badge.svg)](https://github.com/USER/cve-watchtower/actions)
[![SBOM](https://img.shields.io/badge/SBOM-CycloneDX-blue)](https://github.com/USER/cve-watchtower/releases)

## Why this exists

Public CVE feeds emit hundreds of advisories per day. Most don't matter for any given organization. CVE Watchtower:

1. Knows your inventory (assets) — via SBOM uploads or image lists
2. Ingests CVEs from multiple sources (NVD, OSV, GHSA)
3. Enriches with **EPSS** (probability of exploitation) and **CISA KEV** (known exploited)
4. Notifies you (Telegram/email/webhook) **only for matches** that meet your priority threshold

## Architecture

```
                    ┌─────────────────────────────────────────────┐
                    │              External Sources               │
                    │  NVD  │  OSV.dev  │  FIRST EPSS  │  CISA KEV │
                    └────┬──────┬────────────┬─────────────┬───────┘
                         │      │            │             │
                    ┌────▼──────▼────────────▼─────────────▼───────┐
                    │       Ingestion Workers (Dramatiq)            │
                    │  worker-nvd · worker-osv · worker-enrichment  │
                    └─────────────────┬─────────────────────────────┘
                                      │
                          ┌───────────▼────────────┐
                          │   PostgreSQL + pgvector │
                          │   Redis  ·  MinIO       │
                          └───────────┬────────────┘
                                      │
                    ┌─────────────────┴─────────────────┐
                    │                                   │
              ┌─────▼──────┐                    ┌──────▼─────────┐
              │  worker-   │                    │   FastAPI       │
              │  matcher   │───── Findings ─────►   (REST API)    │
              └─────┬──────┘                    └──────┬─────────┘
                    │                                   │
              ┌─────▼──────┐                    ┌──────▼─────────┐
              │  worker-   │──► Telegram        │  Next.js 15    │
              │  notifier  │──► Email           │   (Dashboard)  │
              └────────────┘                    └────────────────┘
```

## Tech stack

| Layer | Choice | Why |
|-------|--------|-----|
| Language | Python 3.12, FastAPI | Async, mature ecosystem, fast iteration |
| Async tasks | Dramatiq + Redis | Simpler than Celery, more honest than RQ |
| Scheduler | APScheduler | Lightweight, Redis-locked for HA |
| Database | PostgreSQL 16 + pgvector | JSONB for raw CVE docs, vector for future semantic search |
| Object storage | MinIO (S3-compatible) | Raw feed snapshots, SBOM archives |
| Frontend | Next.js 15 + Tailwind + shadcn/ui | Modern, hireable stack |
| Orchestration | k3s (Oracle Cloud Always Free) | Real Kubernetes, near-zero hosting cost |
| K8s configs | Kustomize | Plain YAML, no template magic |
| GitOps | ArgoCD | UI for demos, wider adoption than Flux |
| Observability | Prometheus + Grafana + Loki + OTel | Industry standard LGTM stack |
| Secrets | Sealed Secrets (Bitnami) | Git-safe, no external service for MVP |
| IaC | OpenTofu + Ansible | Terraform-compatible, LF governance |
| CI/CD | GitHub Actions + GHCR | Native integration, free for public repos |
| Security | gitleaks, Semgrep, Trivy, cosign, syft | Full SLSA-aligned supply chain |

For rationale see [docs/adr/](./docs/adr/).

## Quick start (local development)

Requirements: Docker 24+, Docker Compose v2, `make`, Python 3.12 (only if running services outside compose).

```bash
git clone https://github.com/USER/cve-watchtower.git
cd cve-watchtower

# Copy env template and edit secrets (NVD_API_KEY is recommended, get one at nvd.nist.gov)
cp .env.example .env

# Bring up the full local stack
docker compose -f docker/compose.dev.yaml up -d

# Apply database migrations
docker compose -f docker/compose.dev.yaml run --rm api alembic upgrade head

# Open the API docs
open http://localhost:8000/docs
```

Bringing the stack down:

```bash
docker compose -f docker/compose.dev.yaml down -v
```

## Repository layout

```
cve-watchtower/
├── README.md
├── ROADMAP.md                  ← 10-week MVP plan
├── docs/
│   └── adr/                    ← Architecture Decision Records
├── docker/
│   └── compose.dev.yaml        ← Full local stack
├── services/
│   ├── api/                    ← FastAPI REST API
│   ├── scheduler/              ← APScheduler → Dramatiq dispatcher
│   ├── worker-nvd/             ← NVD feed ingestor
│   ├── worker-osv/             ← OSV.dev ingestor
│   ├── worker-enrichment/      ← EPSS + KEV merger
│   ├── worker-matcher/         ← Asset ↔ CVE matcher
│   └── worker-notifier/        ← Telegram/email dispatcher
├── shared/                     ← Pydantic schemas, SQLAlchemy models
├── frontend/                   ← Next.js 15 dashboard (added in W5)
├── infra/
│   ├── terraform/              ← OpenTofu (added in W9)
│   └── k8s/                    ← Kustomize overlays
└── .github/workflows/          ← CI/CD pipelines
```

## Roadmap

See [ROADMAP.md](./ROADMAP.md) for the 10-week MVP plan.

## Security

This project takes its own medicine. See [SECURITY.md](./SECURITY.md) (added in W8) for:

- Threat model
- Image signing (cosign keyless via GitHub OIDC)
- SBOM generation pipeline (syft, attached to GHCR releases)
- Vulnerability scanning of own images (Trivy in CI)

## License

MIT
