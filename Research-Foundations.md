RevGate is developed alongside a bachelor's thesis examining how configurability, context injection, and noise reduction affect the adoption of LLM-assisted code review tools.

## Key Studies & Design Motivation

| Study / Source | Core Focus | How It Shapes RevGate |
| :--- | :--- | :--- |
| **Wessel et al. (2022)** — *Empirical Software Engineering* | Effects of code review bots on pull request activity and developer dynamics in open-source projects. | Highlights the need for transparent bot control, easy pausing/disabling, and configurable behavior to prevent workflow disruption. |
| **Bosu et al. (2015); Turzo & Bosu (2024)** | Characteristics that make code review comments genuinely useful to developers. | Motivates prioritizing actionable bugs, maintainability, and clear rationale over vague or trivial comments. |
| **Chowdhury et al. (2026)** — *MSR '26 (AIDev dataset)* | Empirical analysis of signal-to-noise ratio in code review agents and its correlation with PR abandonment. | Directly motivates RevGate's two-phase noise filtering, strictness thresholds, and max-comment limits. |
| **Alami et al.** — *Interviews & Focus Groups on Accountability* | How code reviews shift individual accountability toward collective team accountability, including AI assistance. | Supports keeping humans in the loop (on-demand triggers, human-first mode) rather than framing AI as a replacement for peer review. |
| **Empirical Study of GitHub AI Code Review Actions** | Categorization of PR-level, file-level, and hunk-level review actions and the limitations of re-reviewing full diffs. | Informs RevGate's hunk-level inline suggestions, contextual prompts, and incremental diff tracking. |

> *Full bibliographic references and thesis links will be added as the final thesis manuscript is published.*
