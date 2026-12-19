# code-shepherd

[한국어](README.md) | **English**

Baseline monorepo for a multi-agent platform that combines organizational knowledge management with developer onboarding.

## Structure

```
code-shepherd/
├── backend/
│   ├── _shared/       # Shared package for cross-cutting concerns (config, db, auth, logging, contracts, testing)
│   ├── api-core/      # GitHub OAuth login, user/team management, JWT authentication (port 8000)
│   ├── m1/            # Orchestrator: receives PR webhooks and schedules module calls (port 8001)
│   ├── m0/            # KMS ingestion stub (port 8002)
│   ├── m2/            # Static analysis and security scanning stub (port 8003)
│   ├── m3/            # Test validation and performance analysis stub (port 8004)
│   ├── m4/            # Curriculum and assessment stub (port 8005)
│   └── m5/            # Standalone GraphDB + YouTube module stub (port 8006)
├── frontend/          # React + Vite + TypeScript (port 5173)
├── docker-compose.yml
├── .env.example
└── README.md
```

## Quick Start

### Prerequisites

- Docker + Docker Compose
- Service account key for the Cloud SQL Auth Proxy (`secrets/sa-key.json`)
- A `.env` file (copy `.env.example` and fill in the values)

```bash
cp .env.example .env
# Fill in the actual values in .env
mkdir -p secrets
# Place your key at secrets/sa-key.json
```

### Run the Full Stack

```bash
docker compose up --build
```

### Health Checks

```bash
curl http://localhost:8000/health   # api-core
curl http://localhost:8001/health   # m1
curl http://localhost:8002/health   # m0
curl http://localhost:8003/health   # m2
curl http://localhost:8004/health   # m3
curl http://localhost:8005/health   # m4
curl http://localhost:8006/health   # m5
curl http://localhost:7474          # neo4j browser (compose)
```

### Backend Tests (per Service)

```bash
docker compose run --rm api-core uv run pytest --cov=app --cov-report=term-missing
docker compose run --rm m1 uv run pytest --cov=app --cov-report=term-missing
docker compose run --rm m0 uv run pytest
docker compose run --rm m2 uv run pytest
docker compose run --rm m3 uv run pytest
docker compose run --rm m4 uv run pytest
docker compose run --rm m5 uv run pytest
```

### Frontend Tests

```bash
docker compose run --rm frontend npm run test
```

### Database Migrations

```bash
docker compose run --rm api-core uv run alembic upgrade head
```

## Module Ownership

| Module | Owner | Description |
|------|------|------|
| `_shared` + `api-core` + `m1` + `frontend` foundation | Baseline | The skeleton of this repository |
| `m0` | Team member | KMS ingestion pipeline |
| `m2` | Team member | Static analysis and security scanning |
| `m3` | Team member | Test validation and performance analysis |
| `m4` | Team member | Curriculum, evaluation, and feedback loop |
| `m5` | Team member | Entity/relation extraction into Neo4j and YouTube learning resource recommendations (independent of Module 1) |

## Environment Variables

See `.env.example`. Never hardcode secrets in code or commit them to Git.
