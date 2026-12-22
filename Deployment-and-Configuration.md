RevGate supports two primary ways of running the platform: **pre-built GHCR images** (recommended for quick trials and self-hosting) and **local development** (for contributing).

## Option 1: Run Pre-built Images from GHCR (No Local Build)

Pre-built Docker images are published automatically to GitHub Container Registry:
- `ghcr.io/azakhardev/revgate-web:latest`
- `ghcr.io/azakhardev/revgate-core:latest`
- `ghcr.io/azakhardev/revgate-worker:latest`

```bash
# 1. Copy the environment template and configure values
cp .env.example .env

# 2. Pull the latest images and start the entire stack
docker compose -f docker-compose.prod.yml pull
docker compose -f docker-compose.prod.yml up -d

# 3. Check container health
docker compose -f docker-compose.prod.yml ps

# Stop the stack
docker compose -f docker-compose.prod.yml down
```
*(Note: Ensure ports `5432` and `6379` are not already occupied by locally installed PostgreSQL or Redis services.)*
## Option 2: Local Development

Start only the infrastructure containers (`postgres` and `redis`), then run each application natively:

```bash
docker compose up -d postgres redis
```

Follow each service's setup guide:
- [`apps/web/README.md`](https://github.com/azakhardev/RevGate/blob/main/apps/web/README.md) — React + Vite dashboard
- [`apps/core/README.md`](https://github.com/azakhardev/RevGate/blob/main/apps/core/README.md) — Spring Boot Core API (`GET http://localhost:8080/health`)
- [`apps/worker/README.md`](https://github.com/azakhardev/RevGate/blob/main/apps/worker/README.md) — Node.js AI Worker (`GET http://localhost:3001/health`)

## Environment Variables

RevGate supports a **combined approach**: a root `.env` file for Docker Compose orchestration and optional per-app `.env` files (`apps/web/.env`, `apps/core/.env`, `apps/worker/.env`) for isolated local development.

- **Docker Compose (`docker-compose.yml` / `docker-compose.prod.yml`):** Copy `.env.example` to `.env` in the repository root. Docker Compose reads shared infrastructure settings and secrets from the root `.env` (and optionally loads per-app `.env` files via `env_file` with `required: false`).
- **Native local development:** Copy each service's `.env.example` to `.env` inside its directory (`apps/web/`, `apps/core/`, or `apps/worker/`).

| Variable | Scope | Description |
| --- | --- | --- |
| `POSTGRES_DB`, `POSTGRES_USER`, `POSTGRES_PASSWORD`, `POSTGRES_PORT` | Root / `core` | PostgreSQL database credentials and exposed port (default `5432`, DB `rev_gate`) |
| `POSTGRES_HOST` | `core` | Database hostname (`postgres` inside Docker, `localhost` for local dev) |
| `REDIS_HOST`, `REDIS_PORT` | Root / `core` / `worker` | Redis message broker host and port (default `6379`) |
| `CORE_PORT` | Root / `core` | Exposed port for the Spring Boot API (default `8080`) |
| `WORKER_PORT` | Root / `worker` | Exposed port for the Node.js AI worker (default `3001`) |
| `WEB_PORT` | Root / `web` | Exposed port for the React frontend (default `5173`) |
| `VITE_API_URL` | Root / `web` | Base URL of the Core API for the React frontend (default `http://localhost:8080`). Passed as a Docker `build.arg` when building `revgate-web`. |
| `CORS_ALLOWED_ORIGINS` | Root / `core` | Comma-separated list of allowed frontend origins for CORS (default `http://localhost:5173,http://127.0.0.1:5173`) |
| `LOG_LEVEL`, `LOG_LEVEL_APP` | Root / `core` | Root and application/request logging levels (e.g., `INFO` / `DEBUG`) |
| `OPENAI_API_KEY` | Root / `worker` | API key for the LLM provider used during code review inference |

> **Security:** Never place secrets inside `apps/web/.env` (`VITE_*` variables are bundled into client-side JavaScript at build time). All `.env` files are ignored by `.dockerignore` and are never embedded in GHCR images.

> *Full environment variables (including GitHub App credentials, webhook secrets, and OAuth/JWT configuration) will be documented as the final MVP version is released.*