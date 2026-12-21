# Database & ER Diagram

> **Status:** Work in progress — this page will be populated as the PostgreSQL schema and migrations in `apps/core` are finalized.

## Planned Core Entities

- **`users`** — Authenticated GitHub users, OAuth identifiers, and global/team RBAC roles (`SUPER_ADMIN`, `TEAM_ADMIN`, `USER`).
- **`config_templates`** — Reusable configuration and Markdown context templates with optional team ownership and visibility flags (`is_public`).
- **`repositories`** — Opt-in initialized repositories (`github_repo_id`, `is_active`, JSONB review configuration, and link to an optional template).
- **`review_logs` / `telemetry`** — Execution statuses, token consumption, cost estimates, comment counts, and categorized findings.