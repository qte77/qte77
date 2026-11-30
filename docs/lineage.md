# Lineage

How the current qte77 system got here — proof of work, not required reading.

[`context-engineering-template-legacy`](https://github.com/qte77/context-engineering-template-legacy) (first commit 2025-07-07) coined the BRD → PRD → FRD pipeline and the "CABIO" vision. The work was carried forward in **RAPID-spec-forge** (Requirements-to-Agent Pipeline & Implementation Driver; formerly CABIO-test) from 2026-02-26, archived 2026-04-26 as [`RAPID-spec-forge-legacy`](https://github.com/qte77/RAPID-spec-forge-legacy). Its parts were then decomposed under qte77 — now the META layer for the estate:

- **Spec methodology** → the spec-forge plugin landing in [claude-code-plugins](https://github.com/qte77/claude-code-plugins) (2026-02-22)
- **Implementation driver** → [ralph-loop-cc-tdd-wt-vibe-kanban-template](https://github.com/qte77/ralph-loop-cc-tdd-wt-vibe-kanban-template) + its offspring [research-ralphy](https://github.com/qte77/research-ralphy) and [learnings-ralphy](https://github.com/qte77/learnings-ralphy) — the autonomous build & self-improve cycle
- **Dev / office cockpit** → [polyforge-orchestrator](https://github.com/qte77/polyforge-orchestrator) (2026-03-17) · [office-forge-orchestrator](https://github.com/qte77/office-forge-orchestrator) (2026-03-27)
- **Doc-search + memory** → a planned doc-search + memory plugin

## Timeline 2025 to 2026

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../assets/images/estate-lineage-dark.svg">
  <img src="../assets/images/estate-lineage-light.svg" alt="Timeline in five lanes from the January 2025 eval repos and the 2025-07-07 CABIO concept to RAPID-spec-forge-legacy, claude-code-plugins and ralph-loop-cc-tdd-wt-vibe-kanban-template, the polyforge-orchestrator, office-forge-orchestrator, doc-pipeline-engine and polyfetch-scrape repos, and the qte77 operating model. Archived repos have dashed outlines.">
</picture>

Dates are repo creation dates from the GitHub API (checked 2026-11-30) unless marked. "Last push" is not an archive date: the API does not expose one.

| Date | Lane | Repo or event | Note |
| --- | --- | --- | --- |
| 2025-01-01 to 2025-01-19 | eval | `LM-Py-REP-Loop-legacy`, `HybridRAG-eval`, `VisAgent-Proto`, `Agents-eval` | The 2025 eval roots, all archived now. `Agents-eval` is the largest. |
| 2025-05-25 | loops | `gha-ai-changelog` | Still active; the earliest CI-automation repo in the line. |
| 2025-07-07 | spec | `context-engineering-template-legacy` | Coined "CABIO" and the BRD, PRD, FRD pipeline. Archived; last push 2025-08-11. |
| 2025-08-12 | eval | `agentic-market-research-to-gtm` | First of the `agentic-*` pipeline repos. |
| 2026-01-18 | loops | `ralph-loop-cc-tdd-wt-vibe-kanban-template` | The implementation driver; it predates RAPID, so it was carried into the line, not born from it (inference from the dates). |
| 2026-02-22 | plugins | `claude-code-plugins` | Home of the spec-forge plugin per the paragraph above. |
| 2026-02-26 | spec | `CABIO-test`, now `RAPID-spec-forge-legacy` | The only repo named CABIO is from 2026, not 2025. Last push 2026-04-26. |
| 2026-03-08 | research | `ai-agents-research` | The research corpus for the estate. |
| 2026-03-17, 2026-03-27 | orchestrators | `polyforge-orchestrator`, `office-forge-orchestrator` | Dev and office cockpits. |
| 2026-04-20, 2026-04-23 | orchestrators | `doc-pipeline-engine`, `polyfetch-scrape` | The document and fetch pipelines. Their link to the two orchestrators is not verified here. |
| 2026-06-30 | steering | `docs/operating-model.md` in this repo | Date of the first commit (git history), not repo creation: this repo dates from 2022-01-17. |
| 2026-07-12 | steering | goal operating loop | First commit of the goals rails in this repo (git history). |
| 2026-08-29, 2026-09-01 | eval | `agentic-grounded-persona-eval`, `agentic-signal-to-concept` | Later `agentic-*` repos. |

There is no repo called "officefetch". The office side is `office-forge-orchestrator`, and the fetch side is `polyfetch-scrape`.
