# Architecture Overview

RevGate separates the **control plane** (configuration, authentication, telemetry, and webhook orchestration) from target repositories using a central **GitHub App**. Target repositories do not require any embedded workflow files or bot scripts.

## Three-Service Monorepo

| Service | Path | Stack | Responsibility |
| :--- | :--- | :--- | :--- |
| **Web Dashboard** | `apps/web` | React, TypeScript, Vite, Tailwind CSS | Centralized UI for OAuth login, opt-in repository management, rule/profile configuration, and telemetry charts. |
| **Core API** | `apps/core` | Java 21, Spring Boot, PostgreSQL | OAuth login & RBAC, GitHub repos proxy, webhook receiver (HMAC SHA-256), 1h JIT token manager, Redis task dispatcher, and telemetry API. |
| **AI Worker** | `apps/worker` | Node.js, TypeScript, Octokit | Asynchronous task consumer with concurrency/rate limiting, context builder, local DLP sanitizer, two-phase LLM inference, and GitHub inline suggestion publisher. |

## Key Architectural Decisions

- **Opt-In Repository Initialization (Two-Endpoint Join):** The dashboard fetches accessible repositories from `GET /api/github/repos` (the intersection of GitHub App installations and the user's GitHub permissions) and joins them client-side with `GET /api/repositories`. Repositories are **not** persisted to PostgreSQL until a user explicitly clicks **Initialize Reviewer**.
- **Short-Lived JIT Tokens:** Instead of storing long-lived repository tokens, `apps/core` issues 1-hour GitHub App installation tokens just in time for webhook-triggered review jobs.
- **Local DLP Sanitization:** Before any code diff or context is sent to an external LLM provider, `apps/worker` runs a local Data Loss Prevention (DLP) filter to mask API keys, passwords, and PII.
- **External Context via Tool Calling / MCP:** Local `.md` files in a repository can act as a lightweight directory pointing to external documentation (Jira, Confluence, Figma, other API specs), fetched on demand by the worker using configured tokens.

## System Data Flow

```mermaid
flowchart TD
    subgraph External ["External Services & Sources"]
        GH["GitHub API & Webhooks"]
        LLM["LLM Provider (OpenAI / Anthropic / Local)"]
        EXT_KB["External Context\n(Jira, Confluence, Figma, APIs)"]
    end

    subgraph WWW ["Web Dashboard (apps/web)"]
        UI_Dash["Dashboard\n(Join: GH repos ∩ DB repos + Live Status)"]
        UI_Config["Configuration & Tokens\n(Profiles, Rules, JSONB, MCP/API keys)"]
        UI_Stats["Statistics & Telemetry"]
    end

    subgraph BE ["Core API - Spring Boot (apps/core)"]
        BE_Auth["OAuth Login & RBAC"]
        BE_GH_Proxy["GitHub Repos Proxy\n(GET /api/github/repos)"]
        BE_Repo_API["Initialized Repos & Config API\n(GET/POST/PUT /api/repositories)"]
        BE_Webhook["Webhook Receiver\n(HMAC SHA-256)"]
        BE_TokenManager["GitHub App Token Manager\n(1h JIT tokens)"]
        BE_Dispatch["Dispatcher (JSON payload)"]
        BE_Logger["Telemetry & Log Manager"]
        BE_DB[("PostgreSQL (JSONB)\nUsers, Profiles, Initialized Repos, Logs")]
    end

    subgraph Broker ["Message Broker"]
        MQ[("Redis Queue")]
    end

    subgraph Runner ["AI Worker - Node.js (apps/worker)"]
        W_Queue["Task Manager\n(Concurrency & Rate Limiter)"]
        W_Context["Context Builder\n(Diff + .md index + JSONB rules)"]
        W_Tools["Tool Calling / MCP Client"]
        W_DLP["DLP Filter\n(Secrets & PII Sanitization)"]
        W_Inference["LLM Inference\n(Two-Phase Noise Filter)"]
        W_Action["Inline Suggestions & PR Summary"]
        W_Reporter["Status & Telemetry Reporter"]
    end

    UI_Dash <--> BE_Auth
    UI_Dash --> BE_GH_Proxy
    UI_Dash <--> BE_Repo_API
    UI_Dash <--> BE_Logger
    UI_Config <--> BE_Repo_API
    UI_Stats <--> BE_Logger

    BE_Auth -. "OAuth" .-> GH
    BE_GH_Proxy -. "App ∩ User" .-> GH
    BE_Auth <--> BE_DB
    BE_Repo_API <--> BE_DB

    GH -- "1. Event (PR / @bot / /cr-pls)" --> BE_Webhook
    BE_Webhook -- "2. Check active repo" --> BE_DB
    BE_Webhook -- "3. Request 1h token" --> BE_TokenManager
    BE_TokenManager -. "JIT Token" .-> GH
    BE_Webhook -- "4. Valid event + Config" --> BE_Dispatch
    BE_Dispatch -- "5. Enqueue JSON job" --> MQ

    MQ -- "6. Dequeue job" --> W_Queue
    W_Queue --> W_Context
    W_Context -. "Diff & local .md" .-> GH
    W_Context --> W_Tools
    W_Tools -. "Fetch external refs" .-> EXT_KB
    W_Context --> W_DLP
    W_DLP --> W_Inference
    W_Inference <--> LLM
    W_Inference --> W_Action
    W_Action -. "Inline Suggestions" .-> GH

    W_Queue -. "Status" .-> W_Reporter
    W_Inference -. "Tokens & Errors" .-> W_Reporter
    W_Action -. "Completed + Metrics" .-> W_Reporter
    W_Reporter --> BE_Logger
    BE_Logger --> BE_DB
```