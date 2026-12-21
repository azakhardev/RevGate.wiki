# Welcome to the RevGate Wiki

**RevGate** is an open-source, self-hosted AI code review platform featuring a centralized web dashboard. It decouples the review control plane from target repositories via a centralized **GitHub App and Webhooks**, providing a **zero-footprint** experience—no `.github/workflows/*.yml` scripts or configuration files need to be committed to your target repositories.

## Quick Links

- **Repository Root:** [README.md](https://github.com/azakhardev/RevGate#readme)
- **Contributing Guide:** [CONTRIBUTING.md](https://github.com/azakhardev/RevGate/blob/main/CONTRIBUTING.md)
- **License:** [MIT License](https://github.com/azakhardev/RevGate/blob/main/LICENSE)
- **Releases & Changelog:** [GitHub Releases](https://github.com/azakhardev/RevGate/releases)
- **Container Images (GHCR):** [GitHub Packages](https://github.com/azakhardev?tab=packages&repo_name=RevGate)
- **CI/CD Builds:** [GitHub Actions](https://github.com/azakhardev/RevGate/actions)
- **Issue Tracker:** [GitHub Issues](https://github.com/azakhardev/RevGate/issues)
  - **Project Overview:** [Github Project](https://github.com/users/azakhardev/projects/6)
- **Design & Wireframes:** *Figma link coming soon*
- **Bachelor's Thesis:** *Link to final thesis document coming soon*

## Wiki Navigation

### Architecture & Design
- **[Architecture Overview](Architecture-Overview)** — High-level system design, component breakdown, and data-flow diagram.
- **[Database & ER Diagram](Database-and-ER-Diagram)** — *(Placeholder)* PostgreSQL schema, JSONB configuration storage, and entity relationships.
- **[Service Communication & Payloads](Service-Communication-and-Payloads)** — *(Placeholder)* Redis queue contracts, webhook payloads, and worker status reporting.

### Product & Research
- **[Planned Features](Planned-Features)** — Roadmap of MVP and post-MVP features, MoSCoW prioritization, and problem statements.
- **[Research Foundations](Research-Foundations)** — Academic literature and empirical findings motivating RevGate's design.

### Operations
- **[Deployment & Configuration](Deployment-and-Configuration)** — Running RevGate locally vs. using pre-built GHCR images with `docker-compose.prod.yml`.