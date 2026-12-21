> **Status:** Work in progress — this page will document the exact JSON contracts between `apps/core`, Redis, and `apps/worker`.

## Planned Sections

1. **GitHub Webhook Events (`POST /api/webhooks/github`)** — HMAC SHA-256 signature verification, PR lifecycle events, and comment triggers (e.g., `/cr-pls`, `@revgate review`).
2. **Redis Queue Job Payload** — Structure sent from `apps/core` dispatcher to `apps/worker` (repository metadata, PR number, commit range, resolved JSONB config, and short-lived JIT token).
3. **Worker Status & Telemetry Callback** — Real-time progress updates (`queued`, `running`, `waiting_llm`, `completed`, `failed`), token usage, and generated comment metrics.
