> **Status:** Work in progress — `users` schema is finalized for Epic 1 (`E1`); full ER diagram and remaining migrations in `apps/core` will be added in Epic 2 (`E2`).

## Planned Core Entities

RevGate uses **PostgreSQL 16+** (default local database name: `rev_gate`) with `JSONB` columns for flexible rule inheritance without requiring schema migrations for every new review setting.

- **`global_config`** — Single-row instance guardrails (`SUPER_ADMIN` only): allowed LLM providers/endpoints, token budgets, data-retention defaults, and baseline model limits.
- **`users`** — Authenticated GitHub users, immutable `github_id`, `login`, `avatar_url`, `email`, RBAC `role` (`SUPER_ADMIN`, `TEAM_ADMIN`, `USER`), account `state` (`ACTIVE`, `DISABLED`), and `last_login_at`.
- **`teams` / `config_profiles`** — Shared department rules (e.g., _Backend Java_, _Frontend_) managed by `TEAM_ADMIN`, including `name`, optional `github_team_slug`, and `config` (`JSONB`).
- **`repositories`** — Repositories linked to an optional `team_id` and an optional `override_config` (`JSONB`) for repository-level exceptions (`github_repo_id`, `is_active`).
- **`review_logs` / `telemetry`** — Execution statuses, token consumption, cost estimates, comment counts, and categorized findings.

## Configuration Inheritance

```text
Global Config (Platform)  ──▶  Team / Profile (Department)  ──▶  Repository Override
```

## RBAC Roles & Bootstrapping

| Role | Capabilities |
| :--- | :--- |
| `SUPER_ADMIN` | Full instance access: LLM endpoints/keys, token budgets, `global_config`, teams, user listing, role changes, and changing user account `state` (`ACTIVE` / `DISABLED`) |
| `TEAM_ADMIN` | Manages configuration and active repositories **only** for their assigned team; cannot alter other teams' rules or global limits |
| `USER` | Default role for developers. Read-only access to dashboards, repository status, and telemetry for repositories they can access on GitHub |

- **Initial `SUPER_ADMIN` provisioning:** Set `INITIAL_SUPER_ADMINS` in `.env` (comma-separated GitHub usernames or numeric IDs). Matching accounts receive `SUPER_ADMIN` automatically on first login; all others default to `USER`.
- **Safety rule:** An admin cannot demote or disable themselves if it would leave the instance without an active `SUPER_ADMIN`.