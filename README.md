# odoo-hackathon-2026

[![CI](https://github.com/sreecharan-desu/odoo-hackathon-2026/actions/workflows/ci.yml/badge.svg)](https://github.com/sreecharan-desu/odoo-hackathon-2026/actions/workflows/ci.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

TransitOps — transport ops for vehicles, drivers, dispatch, maintenance, fuel and expenses, with API-enforced business rules and four role desks. Built in 8 hours at Odoo Hackathon 2026.

**Live:** [transitops-beta.vercel.app](https://transitops-beta.vercel.app)

## Team

| GitHub | Role in this repo (from commit history) |
|---|---|
| [sreecharan-desu](https://github.com/sreecharan-desu) | Role-scoped UI/RBAC, auth login (role from account), Docker/Compose stack, Vercel deploy, live API integration suite, benchmarks and docs |
| [Anand-Velpuri](https://github.com/Anand-Velpuri) | Seed data and realistic vehicle registration generation, PDF fleet reports |
| [BhanuPrakashAlahari](https://github.com/BhanuPrakashAlahari) | Mobile UX, skeleton loaders, trips/fleet/fuel UI polish, login/session fixes |
| [unknownsteve7](https://github.com/unknownsteve7) | Landing page redesign and responsiveness, favicon/branding |

## Run locally

Needs Docker with Compose.

```bash
cp .env.example .env
docker compose up --build
# app http://localhost:8080 · API docs http://localhost:8080/docs
```

Busy ports: set `WEB_PORT`, `POSTGRES_PORT`, or `BACKEND_PORT` before `docker compose up`.

## Stack

Postgres 16 + Alembic · FastAPI + SQLAlchemy · React 19 + TypeScript + Vite · Docker Compose

```
apps/api/   FastAPI
apps/web/   React SPA
docs/       architecture, demo, stack
```

Demo walkthrough: [docs/DEMO.md](docs/DEMO.md) · Architecture: [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) · Optional k8s/skaffold: [k8s/](k8s/), [skaffold.yaml](skaffold.yaml)

## Tests

CI typechecks and builds the web app and verifies the API imports. Live integration suite:

```bash
# with the stack up
python apps/api/scripts/vast_integration_test.py
```

Local API benchmarks (one machine, raw output linked): [benchmarks/results-2026-10-19/](benchmarks/results-2026-10-19/).

## License

MIT — see [LICENSE](LICENSE).
