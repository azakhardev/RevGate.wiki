RevGate focuses on configurable, low-noise, and privacy-aware AI code reviews. Below is an overview of planned capabilities organized by problem area.
- Check out whole Roadmap and its current state at: [ROADMAP](https://github.com/azakhardev/RevGate/blob/main/ROADMAP.md)

## Core Capabilities (MVP / Must & Should Have)

### 1. Zero-Footprint Management & Access Control
- **Problem solved:** Eliminates fragmented YAML workflow files across dozens of repositories.
- **How it works:** Users sign in via GitHub OAuth and manage only the repositories they already have access to on GitHub. Enabling reviews is a single opt-in toggle (`ON/OFF`) in the dashboard.

### 2. Configurable Review Rules & Noise Control
- **Problem solved:** Generic AI reviewers flood pull requests with trivial stylistic nitpicks, causing developers to ignore them.
- **How it works:** Per-repository JSONB configuration supporting:
  - Strictness levels and communication tone.
  - Dynamic focus areas (e.g., prioritizing bugs, security blockers, and maintainability over formatting).
  - Path exclusions (`.aiignore` patterns) and a configurable **maximum comment limit** per review.
  - Trigger modes: automatic on PR events vs. on-demand via comment command.

### 3. Context Assembly & Knowledge Base
- **Problem solved:** Reviews without architectural or business context produce irrelevant suggestions.
- **How it works:** Combines the PR diff with repository-level Markdown files and dashboard-defined rules. Local `.md` files can reference external resources (Jira, Confluence, Figma, API specs) accessed via Tool Calling / MCP clients.

### 4. Security & Privacy (Local DLP Filter)
- **Problem solved:** Sending raw code diffs to external LLM APIs risks leaking secrets or personal data.
- **How it works:** A local Data Loss Prevention (DLP) filter in `apps/worker` sanitizes API keys, credentials, and PII before inference.

### 5. Telemetry & Evaluation
- **Problem solved:** Teams lack visibility into whether AI reviews are worth the cost.
- **How it works:** Tracks token usage, estimated cost, PR review status, comment categories, and suggestion resolution/acceptance rates.

## Post-MVP / Future Extensions (Could Have)

- **Shadow Mode (Dry Run):** Evaluate the reviewer silently on real PRs and inspect findings in the dashboard before posting comments to GitHub.
- **Template Library & Inheritance:** One-click sharing of review profiles and Markdown context across teams (`Global → Team Template → Repo Override`).
- **Human-First Verification Mode:** Review a PR only after a human reviewer finishes, focusing specifically on blind spots (edge cases, security, error handling).
- **Interactive Q&A Workspace:** Web-based consultation chat over a repository's architecture and rules.
