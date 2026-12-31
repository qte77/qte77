<!-- markdownlint-disable MD024 no-duplicate-heading -->

# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

**Types of changes**: `Added`, `Changed`, `Deprecated`, `Removed`, `Fixed`, `Security`

## [Unreleased]

### Added

- `AGENTS.md`, `docs/project-workflows.md`: where to look for a repo's AI policy, what agents do
  when it is silent, unclear or conditional, and the ban now names comments and reviews too (#146)
- `AGENTS.md`: agents never submit AI-written PRs or issues to a repo whose policy bans them;
  only the owner contributes there, by hand (#146)
- `goals.json`, `STATUS.md`: goals G03 to G06 with their nine KR issues (#272 to #280);
  G04-KR1 (#274) is closed as achieved
- `goals.json`, `STATUS.md`, `docs/goals.md`: the first two goals, each with one key result and its
  KR issue (#268, #269)
- `.github/workflows/contact-data.yml`: CI fails when a new commit holds an email address or
  phone number, in its author, message or added lines (`*.svg` skipped)
- `docs/unattended-execution.md`: least-privilege token setup (env-token precedence, Codespace token, fine-grained PAT, CI permissions, per-run GitHub App token); bypass-flag literals removed from `docs/unattended-execution.md` and `AGENT_LEARNINGS.md`.
- `docs/estate-standards.md`: the target state for repo governance and CI across the estate (actions policy, SHA pins, Dependabot, required checks, signed commits, permissions, review and merge), with the two single-maintainer review questions as open owner decisions; linked from `docs/architecture.md` and the README (#222).
- `docs/lineage.md`, `assets/images/estate-lineage-{light,dark}.svg`: dated 2025-2026 lineage table and a theme-aware timeline diagram (`<picture>` with `prefers-color-scheme`), from the 2025 eval roots and the CABIO concept to the operating model.

### Removed

- `CLAUDE.md` (a symlink to `AGENTS.md`): this repo is `AGENTS.md`-only, which Claude Code reads directly from v2.1.277 (#190).
- `AGENT_REQUESTS.md` (it had no active requests): escalation now goes through GitHub Issues. `AGENTS.md` § Escalation says how each run type escalates, and a non-interactive agent never opens issues itself (#218).
- `.github/workflows/blog-post-workflow.yml`: the weekly `schedule` trigger is commented out (five
  scheduled runs in a row failed and there is no post to publish); `workflow_dispatch` stays.
- `.claude/settings.json`: the `ANTHROPIC_DEFAULT_OPUS_MODEL` (`claude-fable-5-1`) and `ANTHROPIC_DEFAULT_SONNET_MODEL`
  (`claude-sonnet-5`) overrides, so `opus` and `sonnet` resolve to the current models in this repo too.
  `CLAUDE_AUTOCOMPACT_PCT_OVERRIDE` stays at 50 in project settings.

### Changed

- `docs/doc-structure.md` § Badges: the CodeQL badge is also allowed where CodeQL default setup is on, through the `github-code-scanning/codeql` path, for repos without their own CodeQL workflow file.
- `docs/doc-structure.md` § Badges: Dependabot joins the CI/status order after CodeQL, and a new rule says when to add the CodeQL and Dependabot badges (on the next README change, no badge-only sweeps), which path each uses, where each applies, and that a status badge does not show open alerts. `docs/templates/README.template.md` gets the Dependabot line.
- `docs/doc-structure.md` § Document hierarchy: the canon is now `AGENTS.md` only, with no `CLAUDE.md` copy, symlink or import, plus the caveats from the Claude Code docs (a `CLAUDE.md` on the path wins, version and Bedrock limits, `InstructionsLoaded`, `--add-dir`). `AGENTS.md`, `CONTRIBUTING.md`, its template and `docs/project-workflows.md` no longer say `CLAUDE.md` loads the instructions (#190).
- `docs/lineage.md` and `assets/images/estate-lineage-{light,dark}.svg` name repos by their full qte77 names (e.g.
  `ralph-loop-cc-tdd-wt-vibe-kanban-template`, `office-forge-orchestrator`, `doc-pipeline-engine`) in the
  diagram label, its description and the alt text, and link the `research-ralphy` and `learnings-ralphy` offspring. The connector from RAPID-spec-forge-legacy to the
  orchestrators card is routed around the wider ralph card instead of crossing it.
- Re-pinned the qte77/.github reusable workflow `lint-actions.yml` from v0.1.2 to the v0.1.3 tag commit: the called workflow is unchanged; the re-pin keeps every caller on one tag
- `.claude/settings.json` sets `CLAUDE_CODE_AUTO_COMPACT_WINDOW` to `200000` instead of `CLAUDE_AUTOCOMPACT_PCT_OVERRIDE` `50`: the percentage applies to the auto-compact window, so with a 200K window set at user level the pair compacted at about 100K ([env vars](https://code.claude.com/docs/en/env-vars)).
- `brand/DESIGN.md` (`data`, `data-dark`): the four chart colours are re-stepped so every pair is at
  least 20 CIEDE2000 apart in each scheme (smallest about 24; it was 10.8 light and 6.8 dark), still
  zero-blue and still clear of every variant accent. Light: positive `#284818`, caution `#a07010`,
  negative `#803028`, alt `#688820`. Dark: positive `#709840`, caution `#d0a838`, negative `#b86038`,
  alt `#d8f880`. Light `data-caution` and `data-alt` are now 3.2:1 and 3.0:1 on `surface`
  (fill and icon use only, as before). Regenerated `brand/ui-kit/eyerest.css`,
  `brand/ui-kit/tailwind/tokens.css` and `brand/vscode-theme/`; `brand/scripts/gui-check.py` and
  `brand/vscode-theme/gallery.html` carry the new values; `tests/test_brand_contrast.py` guards the
  separation with a stdlib CIEDE2000 check. `@qte77/ui-theme` bumped `0.4.0` -> `0.5.0` (colour values change)
- `brand/scripts/gen_ui_kit.py`: the `eyerest.css` header carries `kit version: X.Y.Z` from
  `brand/ui-kit/package.json`, so a repo that commits a copy can tell which kit version it holds
- `brand/ui-kit/BASELINE.md`: item 7 now allows a repo with no build step to commit an unedited copy of
  the generated `eyerest.css` (kit version in its header) and check it against the kit; hand-copied or
  edited token values stay disallowed

- `AGENTS.md` imports only `CONTRIBUTING.md`; `AGENT_REQUESTS.md`, `AGENT_LEARNINGS.md` and `CHANGELOG.md` are plain links now, which cuts about 48 KB (roughly 12k tokens) from every session's context.

- Chart palette (`data:` / `data-dark:` in `brand/DESIGN.md`, regenerated into `eyerest.css`, `tokens.css`, the
  VS Code themes and the gallery): re-stepped so every data colour is at least 18 dE76 from every variant's
  `primary` in both schemes (was 7.1 to 14.3 for 5 pairs), with 3.7:1 or more against `bg` and `surface`. The brand
  colour is unchanged. `tests/test_brand_contrast.py` now enforces 15 dE76 and 3:1. Closes #213.
- Claude Code `.claude/settings.json` adds `BASH_MAX_OUTPUT_LENGTH` `15000` next to the existing
  `CLAUDE_AUTOCOMPACT_PCT_OVERRIDE` `50` ([docs](https://code.claude.com/docs/en/env-vars));
  `.claude/scripts/statusline.sh` is refreshed from claude-code-plugins 60388b9e: it shows context
  used and the autocompact point, and guards non-numeric input
- `.claude/settings.json`: `advisorModel` pinned to the current Fable, `claude-fable-5-2` (was `claude-fable-5-1`); re-pin when a newer Fable ships.

### Added

- `.github/dependabot.yml`: monthly Dependabot version updates for GitHub Actions (one grouped PR)
  with a 7-day cooldown. The `qte77/.github` `lint-md-links.yml` pin is listed in `cooldown.exclude`
  so a new qte77/.github Release does not hold that bump back
- Tests workflow (`.github/workflows/tests.yml`) running `python3 -m unittest discover -s tests` on pull requests
  to `main` and on demand; stock runner Python, no installs; relies on the runner's system PyYAML
  (`test_brand_contrast.py` loads `brand/scripts/gen_vscode_theme.py`, which imports `yaml`).
- CodeQL workflow (`.github/workflows/codeql.yaml`) scanning `javascript-typescript`, `python`, `actions` on every
  push, weekly and on demand; actions pinned to full commit SHAs.
- `AGENT_LEARNINGS.md`: merge pinned to the reviewed head commit; look for an existing checkout
  before cloning.
- `.github/workflows/lint-actions.yml`: adopt the shared `qte77/.github` reusable
  `lint-actions` gate (actionlint + yamllint + zizmor) on push/PR/dispatch to `main`.

### Changed

- `docs/templates/plan.template.md`, `docs/unattended-execution.md`, `docs/plans/001`, `003`, `004`:
  replace written-out operator commands (the token-unset wrapper, the admin merge flag, the no-sign
  commit flag) with neutral wording. Per-machine credential and signing workarounds stay in private
  memory; the template no longer seeds them into new plans. Prohibitions ("never bypass") are kept.

### Security

- `.github/workflows/publish-ui-theme.yml` hardened: a read-only `verify` job runs the
  `gen_ui_kit.py --check` gate, and only the `publish` job (needs `verify`) gets
  `packages: write`; top-level permissions are empty. The `pip install pyyaml` step is gone
  (the runner's system Python ships PyYAML). Checkout is pinned to v7.0.1 and Node to
  24.22.2 via SHA-pinned `actions/setup-node` v7.1.0, and `npm publish` runs with `--ignore-scripts`.
- `.github/workflows/publish-ui-theme.yml`, `.github/workflows/repo-registry.yml`:
  set `persist-credentials: false` on `actions/checkout`, surfaced by the new
  zizmor gate (`artipacked`). `blog-post-workflow.yml` keeps persisted credentials —
  its next step pushes via the default git CLI with no explicit token — owner
  reviewed and approved this as a scoped exception, recorded in
  `.github/zizmor.yml` (`artipacked` ignore, that file only, with a reason comment).
- `.github/workflows/publish-ui-theme.yml`: owner-approved `use-trusted-publishing` exception
  for the npm publish step only (#224), as an inline `# zizmor: ignore[use-trusted-publishing]`
  on that step. It replaces the file-wide ignore in `.github/zizmor.yml` (#231), so a new
  publish step elsewhere in the file is still checked. The step publishes to GitHub Packages
  with the per-run `GITHUB_TOKEN`. npm's trusted-publishing (OIDC) docs cover npmjs.com;
  GitHub's npm-registry docs for GitHub Packages list token authentication only.
- `.github/workflows/blog-post-workflow.yml`: fix the `gautamkrishnar/blog-post-workflow`
  pin's version comment (`v1.9.6` → `1.9.6`) to match the action's actual tag name,
  clearing a zizmor `ref-version-mismatch` warning the new gate also surfaced.

### Added

- `docs/unattended-execution.md`: a **"Cloud offload"** section — moving a long fan-out out of the interactive session, either as a detached local headless `claude -p` run (subscription vs `ANTHROPIC_API_KEY`, Manual-mode default, the workflow concurrency cap and its env var, a free-disk check before each slice) or as a cloud session (VM limits, env vars vs proxy-injected network secrets, the Trusted allowlist incl. GitHub and R2, push/teleport return path, workflow support unconfirmed in the docs); private data only through private stores; canary one slice first. Facts checked against code.claude.com on 2026-11-02
- `brand/DESIGN.md` + `brand/ui-kit/{eyerest.css,tailwind/tokens.css}`: two new color
  variants — **Terracotta** (clay/brick-red) and **Plum** (muted violet/mulberry) — derived
  with standard color-wheel harmony rules (Adobe Color's Analogous and Triad geometry) applied
  around the brand's zero-blue exclusion band, rather than picked by eye. New "Palette
  derivation" section in `DESIGN.md` documents the method for reuse. Both pass WCAG AA on
  every `text`/`text-muted`/`link` pairing in both schemes with no retuning needed (verified
  programmatically). `brand/ui-kit/BASELINE.md` gains D15; `@qte77/ui-theme` bumped
  `0.3.0` → `0.4.0` (additive)
- `brand/vscode-theme/` + `brand/scripts/gen_vscode_theme.py`: a VS Code color theme
  extension, generated from `DESIGN.md` like the web ui-kit — 14 themes (flagship + all 6
  variants, light/dark), UI chrome only (editor/sidebar/statusbar/tabs/panels/git-decorations).
  Syntax highlighting (`tokenColors`) and terminal ANSI colors are a documented follow-up, not
  included — both need new hues designed and AA-checked the same deliberate way, not picked as
  an afterthought. Wired into `brand/Makefile` as `vscode_theme` (folded into the `brand` meta
  target)
- `brand/vscode-theme/gallery.html`: a hand-authored showcase page — every variant's swatches
  plus a live editor-chrome mockup, light and dark, viewable without installing the theme.
  Linked from `brand/vscode-theme/README.md`; a candidate for a durable page on
  `qte77.github.io` (cross-repo, not done from this session)

- `docs/goals.md`: an **Observe** step (7) in the KR loop, after the rollup — the rollup (or a monitor) may open a *draft* issue from a fixed schema only (KR id, metric, observed value, evidence link), never free text copied from alerts, logs, or external pages; a human promotes a draft into a plan Backlog item before it feeds Phase A again, because alert/log text handed to an agent without that human step becomes instructions to the agent (a crafted error message is a prompt injection that can end in a deploy). Also adds a `## Known gaps` section noting three current limitations: a KR's `eval:` and a `/goal` condition are written separately with nothing linking them; a `/goal` session stops at "PR open, checks green" so no single session closes a KR (merge stays an owner gate, by design); and the rollup has no automatic trigger yet
- `docs/unattended-execution.md`: a **"Driving Phase A with `/goal`"** recipe — scope (the plan's `## Backlog`, `## Owner-gates` out of scope by construction), end state (Phase B pre-staged, never merged), transcript evidence (`gh pr view --json state,statusCheckRollup`), constraints, auto-mode / headless invocation, and a copy-paste `/goal` template; links `ai-agents-research`'s `CC-goal-analysis.md` for the general mechanics. The Mechanism section's "Gaps to build" gains the deterministic counterpart: a plan-backlog `Stop` hook. Untested in the estate so far — record the first real run in `AGENT_LEARNINGS.md`.
- `docs/design-tool-workflow.md`: how to work with AI design tools so output ships as code — templates vs artifacts, the two one-way flows, upload order and checker-safe CSS, template-to-site verification, and the proposal that products derive their design systems from their own `DESIGN.md` via the brand generator.
- `docs/design-tool-workflow.md`: how to work with AI design tools so output ships as code — templates vs artifacts, the two one-way flows, upload order and checker-safe CSS, template-to-site verification, and the base-design-system guidance: each product keeps a `DESIGN.md`-style parameter file and a small local generator (the brand generator is single-brand; reuse the pattern, not the script).
- `brand/DESIGN.md` + `brand/ui-kit/{eyerest.css,tailwind/tokens.css,layout.css,fonts.css}`: sync design-token additions from an externally-authored design-system review of the brand — a `link` token family (+ per-variant `green-`/`blublock-`/`dusk-`/`saas-link`) fixing three real primary-as-text contrast failures (default-light 4.4:1, Green-dark 2.6-2.9:1, BluBlock-light 3.3-3.6:1) without moving `primary` itself; the Index Rule motif (`rule-height`/`rule-width-sm`/`rule-width-lg` tokens, `.index-rule`/`.index-rule--sm/--lg` classes) as the brand's one recurring geometric signature; an extended type scale (`eyebrow`/`caption`/`body-small`/`display`/`mono-label`, `.text-*` utility classes); `radius.full` (9999px, removable filter chips only) wired into `--radius-full`; a DESIGN.md `## Accessibility` section documenting the three flagged contrast exceptions (`border`, BluBlock `primary-on`, `data-caution`/`data-alt` light-theme small text)
- `brand/ui-kit/BASELINE.md`: **D14** — records and explains rejecting that same review's second "Brand Mark" (EyeRest-colored) logo lockup proposal; D7 (one GitHub-blue mark everywhere, logo and theme kept separate) stands. The review's own rationale for a two-lockup split (its upload pipeline strips `<style>` from SVGs) doesn't apply to this repo's git-native, `@media`-adaptive SVG delivery
- `docs/agent-reliability.md` + `README.md`: agent-reliability research track record — seven sibling repos measuring agent/site trustworthiness (RDI-AgentBeats-MAS-GraphJudge, RDI-AgentBeats-TestBehaveAlign, agent-readiness-kit, cc-recursive-team-mode, coding-harness-eval, multi-tasking-quality-benchmark, ai-agents-research) linked from `## Refs`, per the doc-structure contract (tail stays Tools + Posts only). Named "reliability" rather than "eval(s)" deliberately — this repo already uses "eval" for the goal-KR eval-gate mechanism (`goals.json`, `kr-eval-gate.yml`), a different thing from measuring other agents'/sites' trustworthiness

- `docs/hackathons.md` + `README.md`: hackathon track record — four recent SF builds (AgentNativeHack-FT-CF-SF, the 0HumanCompanyHack firm/client pair, AWS_EnterpriseHack, ldnmxx-hack) linked from `## Refs`, per the doc-structure contract (tail stays Tools + Posts only)

- `README.md`: `## Refs` gains an "Agent-native surface" link to `qte77.github.io` — this repo's own README can't carry agent-native signals (GitHub strips `<script>`/JSON-LD from rendered READMEs, and `github.com` isn't an origin qte77 controls), so it points to the one that is

- `.claude/rules/unattended-execution.md` + `docs/unattended-execution.md` + `docs/templates/{plan,handoff}.template.md` + `docs/templates/settings.unattended.jsonc`: the **unattended-run kit** — the estate contract for long-running, e2e hands-off unattended sessions, distilled from learnings across prior runs, tasks, and projects. Always-loaded rule (non-blocked Phase A/B/C shape, pre-staged owner-gates, verify-on-live-target, the "unattended tax" footguns) + depth guide (rationale, verification loop, context economy + the **durable-ledger** discipline, mechanism spec pointed downstream per the META -> MECHANISM split) + plan/handoff/settings copyables. `AGENT_LEARNINGS.md` gains one linking entry (footguns live in the rule, not duplicated); `README.md` `## Refs` + `docs/project-workflows.md` link the contract. Arc scaffolding (plans/handoffs/findings/memory) is declared **ephemeral** — mine for durable learnings, then prune. Contract-only; no runnable mechanism embedded. Plan + handoff: `docs/{plans,handoffs}/003-unattended-run-kit.md`
- `docs/lineage.md` + `README.md`: trim the profile README tail to the doc-structure contract — the tail is now **Tools + Posts** only; the **Lineage** provenance moves to `docs/lineage.md`, and it + `PROFILE.md` are linked from `## Refs`. Dogfoods the estate's own README contract (this repo is its reference example)

- `README.md` + `assets/images/governed-loop.svg` + `docs/architecture.md`: re-anchor the profile README to the **governed operating model** positioning — goals steer top-down, evals trace bottom-up, built in the open, *a model to read, critique, and lift* — replacing the generic "orchestration framework" framing. New theme-aware `governed-loop.svg` (GOALS → ENFORCE + TRACE → CODE; steer-down / prove-up) reusing the Primer palette + `@media` scaffold; `## How` gains a "read it / lift it" adoption path; `## Why` re-aims at the multi-repo-sprawl reader + the honesty stance (`STATUS.md`); `## Refs` trimmed to links-only per the doc-structure contract. De-dups the machinery bullets out of `docs/architecture.md` (README now owns them). No SVG theme edits; no #145 changes

- `docs/goals.md` + `.github/ISSUE_TEMPLATE/goal-kr.md` + `scripts/goal_rollup.py` + `STATUS.md`: the **goal operating-loop rails** — the agent-buildable half of the intention→enforced→traced spine (goals themselves stay **human-authored** per the task-tracking authority). A `Goal KR` issue template carrying the pre-committed `eval:` line `kr-eval-gate.yml` enforces; a dependency-free `goal_rollup.py` that reads `goals.json` → per-goal achievement % in `STATUS.md` (the *first consumer* #67 anticipated — kept schema-light, no formal schema); `docs/goals.md` documents the 7-step loop. Dormant-but-ready until the first goal is authored; complements the eval-gate (#144)

- `docs/plans/001-estate-ui-engine-unification.md` + `docs/handoffs/001-estate-ui-engine-unification.md`: committed cross-repo plan + onboarding handoff for the estate UI + workflow-definition unification (shared `@qte77/ui-theme` / `@qte77/a2ui-agui-kit` packages + `qte77/protocols` contract; remaining consumer wave in agenthud/ldnmxx-hack/azure). The plan carries the full code/file/source map so a fresh session resumes without re-exploring. Establishes the `docs/plans` + `docs/handoffs` paired convention in the estate hub for cross-repo coordination

- `brand/ui-kit/tailwind/tokens.css` + `brand/ui-kit/package.json` + `.github/workflows/publish-ui-theme.yml`: publish `brand/ui-kit` as the **`@qte77/ui-theme`** npm package (GitHub Packages) so the Vite/React apps (agenthud-agui-a2ui, ldnmxx-hack) consume the EyeRest theme instead of hand-copying the Tailwind `@theme` block into `src/index.css`. `gen_ui_kit.py` now emits the token block as a Tailwind v4 `@theme` cascade (`--color-*` / `--font-*` / `--radius-*` / `--shadow-card`) from the same `DESIGN.md` source; `--check` covers both generated files. Publish is idempotent (skips if the version is already up) and gated on `gen_ui_kit.py --check`. Executes qte77/agenthud-agui-a2ui#211 / plan 013 Wave 2 (shared-lib extraction)
- `brand/DESIGN.md`: **"Motion & effects"** policy — the brand sanctions subtle *functional* depth (a warm zero-blue elevation shadow `--shadow-card` + a loading shimmer, each `prefers-reduced-motion`-guarded) while discouraging decorative gloss; pills stay banned except filter chips. Adds an `elevation` front-matter block, so `@qte77/ui-theme` ships `--shadow-card` (light/dark). Resolves #148 (adopt the EyeRest elevation token)
- `.github/workflows/kr-eval-gate.yml`: the operating-model **bedrock** — a pre-commitment CI gate. A PR that *closes* a `goal`-labelled KR Issue can't merge unless that Issue carries a non-empty `eval:` line written **before** the work (anti-goalpost-moving; the "missing reviewer"). Dormant until adopted (no goal-labelled closing issues ⇒ passes); single-tenant first, promote to `qte77/.github` reusable only if a 2nd repo needs it. actionlint-clean; injection-safe (context via `env:`, untrusted issue data via `gh`/`jq`, never `${{ }}` in `run:`). See `docs/operating-model.md`; implements #144
- `docs/operating-model.md`: the estate operating-model concept (steer top-down / trace bottom-up, EDD, the goal→spec→code→eval spine, OKR/OKF/SHACL+Cynefin stack) **plus the adversarial distillation that de-risked it** — records the verdict (EDD's bottom-up signal is *self-certified, not objective*; almost everything else falls to incumbents like DataHub/LangSmith/GitHub-native) and the resulting decision: ship a ~50-line eval-before-work CI gate as the *complete* artifact, shelve the ontology/OKF/SHACL/multi-tenant spine until it earns building. A decision record (with kill-conditions), not a build plan. `architecture.md` Roadmap gains a see-also
- `assets/images/icons/`: Tools-row marks for Model Context Protocol, Astral (the uv + ruff toolchain), and Markdown — official CC0 mark paths from [Simple Icons](https://github.com/simple-icons/simple-icons) (like `claude.svg`). `astral-*.svg` ships paired in the Astral brand duotone (neon `#D7FF64` on dark, brand-dark `#261230` on light); `mcp-*` and `markdown-*` (monochrome `#000000`) ship paired light/dark like the other monochrome icons. Wired into the README `## Tools` row; provenance noted in `assets/images/icons/README.md`
- `docs/cto-handbook-mapping.md`: maps Zach Goldberg's *Startup CTO Handbook* onto the qte77 operating model — handbook themes (leadership / OKRs / roadmap / measuring-success → `goals.json` + authority chain; engineering execution → the dev/office loops) with adopt/defer/out-of-scope status and an expansion backlog. A mapping note, not a reproduction; the people-management half (hiring, 1:1s, performance) is explicitly out of scope. Light pointers back to it land in polyforge / office-forge / ai-agents-research, and `docs/architecture.md` Roadmap gains a reciprocal see-also link
- `brand/ui-kit/github-links.html` + `assets/images/icons/github-black.svg` / `github-white.svg`: reusable GitHub repo/issues toolbar snippet that swaps GitHub's permitted black/white Octocat (Bootstrap Icons mark, MIT) by theme — dedupes the inlined mark across paperverse + agenthud, paired light/dark like the other monochrome icons; `assets/images/icons/README.md` documents the MIT-code / GitHub-trademark split (PR #131)
- `docs/doc-structure.md` + `docs/templates/README.template.md`: canonical README + document-hierarchy contract for the qte77 estate — value-first order (Hero → Badges → What → How → Why → Refs → License → `<tail>`), badge spec (License → Version → CI; static badges blue, status badges native — paperverse SSOT), front-door/conciseness rule, theme-aware `assets/images/` screenshot rule, `README`/`CONTRIBUTING`/`AGENTS`/`CLAUDE` split. This repo is the source of truth; the docs-governance skills/rules/plugins derive from it. `lychee.toml` excludes `docs/templates` (placeholder links)
- `docs/architecture.md`: mental model, authority chain, GHA pipeline diagrams, and roadmap — extracted from `README.md` so the profile front door stays concise (dogfoods the doc-structure contract)
- `docs/templates/CONTRIBUTING.template.md`: canonical CONTRIBUTING skeleton (`## Documentation hierarchy` + semi-automatic `## Releasing` + commands/conventions/branches) — the SOT the docs-governance plugin's CONTRIBUTING template derives from
- `CONTRIBUTING.md`: `## Documentation hierarchy` statement (one-audience-per-file map); `docs/doc-structure.md`: `## Releasing` canon note — semi-automatic flow for release-bearing repos (human bump PR → `tag-release` → `publish-release`; reusable workflows hosted in `qte77/.github`)
- `brand/ui-kit/seo.js` + `seo.html`: portable SEO head — meta + Open Graph + Twitter Card + JSON-LD (`BlogPosting`/`WebSite`), framework-free parity with the Jekyll sites; the JSON-LD also feeds GEO/ASO (PR #120)
- `brand/ui-kit/README.md` "Self-hosting (no CDN)": advice to vendor fonts + external JS libs (Chart.js / Fuse.js) into the repo and pin exact versions — privacy, reliability/offline, simpler CSP, supply-chain control, GitHub-Pages portability (PR #119)
- `brand/scripts/gen_ui_kit.py` + `make -C brand ui_kit`: generate `brand/ui-kit/eyerest.css` (color tokens) from `DESIGN.md` so the two never drift (decision D5); `--check` flags staleness (PR #118)
- `brand/DESIGN.md`: machine-readable `data-dark` block (was YAML comments only) so the dark data arc is generatable (PR #118)
- WOFF2 web fonts in `brand/scripts/install_fonts.py` (Inter + JetBrains Mono 400/700 from Fontsource); `fonts.css` prefers WOFF2 with TTF fallback (PR #118)
- `brand/ui-kit/`: no-build EyeRest UI kit — `eyerest.css` / `layout.css` / `fonts.css` (generated from `DESIGN.md`), `theme.js` cycler (`◐/○/●`, `html[data-theme]`, `qte77-theme` key, `themechange` event), `a11y.css` + `theme-toggle.html` (dynamic `aria-label`, `aria-live`, width-sizer, `prefers-reduced-motion`), `anti-fouc.html`, `README.md`, optional `ci-verify.example.yml`; `brand/README.md` lists it (PR #113)
- `brand/scripts/render_og.py`: SVG→cairosvg OG/figure renderer (1200×630, EyeRest palette, glyph-safety lint) (PR #113)
- `brand/scripts/gui-check.py`: optional polyfetch-scrape UI verifier, dual-scope (in-project gate + cross-repo token-drift sweep) (PR #113)
- `brand/ui-kit/BASELINE.md`: consolidated GUI-baseline findings (GitHub-vs-UI branding split, decisions D1–D10, portable gotchas) + actionable roadmap (PR #113)
- `brand/ui-kit/README.md` "Favicon & logo": favicon + site logo resolved to `brand/images/logo-mark.paths.dejavu.svg` (decision D7) (PR #114)
- `brand/ui-kit/DISCOVERABILITY.md`: SEO / GEO / ASO (incl. Agentic Search Optimization) machine-readability scope + roadmap, cross-referenced with `BASELINE.md` (PR #115)
- `brand/fonts/LICENSES/`: canonical, committed font-license texts — the single source of truth a consumer vendors a font *and* its license from. `OFL.txt` (SIL OFL 1.1, stacked copyright headers for Inter, JetBrains Mono, Cascadia, Fira, Source Code Pro, IBM Plex Mono), `DejaVu-LICENSE.txt` (Bitstream Vera + Arev), `UbuntuMono-UFL.txt` (Ubuntu Font Licence 1.0), and a `README.md` font→license manifest; `brand/.gitignore` un-ignores `LICENSES/` while font binaries stay ignored
- `brand/social-previews.toml`: expanded from 1 to 12 repo entries covering the main estate (doc-pipeline-engine, paperverse, polyforge-orchestrator, claude-code-plugins, so101-biolab-automation, pseudonymize-text, i3mega-pipettebot, gha-issue-triage, diagramforge, agentic-job-offer-to-application-kit, ai-agents-research)
- `CONTRIBUTING.md`: minimal workflow doc — scope, commands, Conventional Commits, branch naming, CHANGELOG rule, pre-merge checklist
- `.markdownlint.jsonc`: project policy disabling MD013/MD041/MD060, allowing inline HTML
- `lychee.toml`: link-check config with bot-blocking accept codes and exclusion patterns
- `brand/scripts/upload_social_preview.py`: experimental CLI uploader that targets the undocumented internal endpoint used by the Settings UI; auth via `GH_USER_SESSION` cookie, GitHub provides no public API for this (PR #43)
- `docs/gh-endpoints/`: catalog of GitHub functionality not covered by REST/GraphQL/`gh` CLI; `INDEX.md` lists 7 confirmed gaps with first-party citations, `HOWTO.md` documents the methodology, `social-preview.md` reverse-engineers the upload endpoint (PR #43)
- `brand/images/`: containment subfolder for visual assets — `logo-mark.svg`, `logo-wordmark.svg`, `avatar_dark.png`, `avatar_light.png` (PR #47)
- `brand/.gitignore`: brand-local ignore rules so `brand/` is self-contained (PR #47)
- `brand/Makefile`: `IMAGES`/`FONTS`/`DIST`/`SCRIPTS` path constants; help target expands them at print time (PR #47)
- Tracking issue [#44](https://github.com/qte77/qte77/issues/44): graduate `docs/gh-endpoints/` to a standalone `qte77/gh-endpoints` repo once it has 3+ documented endpoints
- `brand/scripts/render_wordmark.py`: rasterizes `logo-wordmark.paths.<font>.svg` to `wordmark_{dark,light}.<font>.png` (960×320) via resvg (PR #55)
- Root `Makefile`: thin delegator forwarding brand targets to `brand/Makefile` (PR #55)
- `brand/images/wordmark_{dark,light}.dejavu.png`: 960×320 rasters for embedding where SVG can't be used (PR #55)

### Changed

- `docs/unattended-execution.md` + `docs/gpg-signing.md` + `docs/templates/plan.template.md`: added a **"Claude Code cloud sessions"** section to the depth guide — launch mechanics (`claude --cloud`, TTY + subscription billing), what the cloned environment does and doesn't carry, the `/goal` character cap, the authorized-repository push trap (start one canary session before a wave), and the teleport-based salvage recipe for a session that cannot push. The "unattended tax" table's stale skip-signing row is replaced with the real fix for an unsigned Codespace commit: a stray `~/.gitconfig` `user.name` that doesn't match the GitHub profile, a repo-local `commit.gpgsign false`, or `GITHUB_TOKEN` stripped from the shell for the commit step itself (`gpg: ... No secret key`); the credential-workaround row is now limited to `gh` and git network calls, since applying it to a signed commit breaks the Codespaces signer. `gpg-signing.md`'s troubleshooting table and `plan.template.md`'s git-conventions line are reconciled to the same facts instead of repeating the old skip-signing advice. The `/goal` section now says where auto-mode rules are read from (`~/.claude/settings.json`, managed settings or `--settings`, never the repo's `.claude/` settings) and points at the first real `/goal` runs instead of calling the recipe untested
- `brand/ui-kit/{BASELINE.md,DISCOVERABILITY.md}`: stripped the "Actionable items"/"Roadmap"
  checklists down to a pointer at [issue #111](https://github.com/qte77/qte77/issues/111) —
  a static checklist in a decision doc and the live issue had drifted apart (the doc hadn't
  caught up to the SEO head partial shipping or all four GUI-adoption issues closing).
  Remaining open work (promoting `gui-check.py`, the GEO/ASO convention) is now tracked only
  on #111, not duplicated in both places
- `AGENTS.md`: corrected the `contributions.json` Writers cell in the task-tracking authority table — verified 2026-10-23 that `scripts/cc-parallel.sh` never reads or writes that file (it has no `contribute` preset); the file is maintained by hand, not machine-written
- `docs/unattended-execution.md` + `docs/templates/plan.template.md` + `docs/plans/{001,003,004}-*.md`: the estate contract moves from a paired plan + handoff per arc to **one file per arc** (owner decision, 2026-10-19), matching the already-revised rule (`.claude/rules/unattended-execution.md`, PR #193). The plan template gains an opening `## Status` block (shipped / next-in-order / the loop / owner-gates / commands / watch-outs); the depth guide's "Plan + handoff artifacts" section is rewritten as "Plan artifact (one per arc)" and every other handoff reference in it now describes the single plan file; `AGENT_LEARNINGS.md`'s reference line drops the template it no longer cites
- `docs/design-tool-workflow.md`: the guide gains a quick start, what to ask the design tool to build into templates, a template-to-production section (fetch, snapshot and sync, deploy build, security headers, verify), and mobile-first and agent-ready how-tos; it names no hosts or products
- `brand/DESIGN.md`: fixed a stale-docs gap — the SaaS variant (added in a prior PR) was missing from the Overview prose and the Variants table; both now list all four secondary variants (Green, BluBlock, Dusk, SaaS)
- `brand/ui-kit/package.json`: `@qte77/ui-theme` `0.2.0` → `0.3.0` (additive: `--color-link`, `--radius-full`)
- `docs/architecture.md` + `assets/images/authority-chain.svg` + `docs/operating-model.md` + `docs/cto-handbook-mapping.md`: reconcile the **authority-chain tier definitions** (#145) to one canonical model — **`skills` → KERNEL** (the invariant capability package, in `claude-code-plugins`), **GHA → MECHANISM** (alongside the orchestrators), **`goals.json` → META** (human-authored intent, not derived STATE). Resolves three contradictory KERNEL/MECHANISM definitions across prose / SVG / operating-model ascii plus the goals.json META-vs-STATE conflict the coherence audit surfaced. The SVG folds `goals.json` into the META repo box and re-centers STATE to Issues/contributions/ontology (text + geometry only — `@media` themes untouched); the operating-model tier-named loop ascii gets an axis-note distinguishing control-loop from repo-responsibility. Closes #145
- Profile `README.md`: content refresh — removed the stale `docs/cto-handbook-mapping.md` Refs pointer; reconciled the intro with the liminal-flux self-evolving North Star; named `ralph-loop` in `## What` and `## Lineage` plus a Specs → eval → learnings bullet; resolved the dangling doc-search + memory Lineage placeholder; replaced hard-coded `30+ repos` counts with durable estate framing
- `docs/architecture.md`: replaced the remaining `30+ repos` prose (×4) with the same durable "the estate" framing — removes the prose-vs-diagram drift left after the diagram refresh (the SVGs already say "the estate")
- `assets/images/{mental-model,pipeline-layers,authority-chain}.svg`: corrected stale text content only — GitHub-tuned `@media (prefers-color-scheme)` theming left untouched. Reframed drift-prone counts (`13 GHAs`, `30+ repos`, ontology `12 types`) to durable phrasing; replaced repos that no longer exist (`gha-arxiv-stats-action` / `gha-biorxiv-stats-action` → `gha-rxiv-feed-action`, added `gha-sec-feed`); de-referenced the archived `Agents-eval` flagship; `cc-voice` → `cc-senses-plugin`
- `docs/doc-structure.md`: the doc-hierarchy `CLAUDE.md` row now accepts a **symlink** as a valid pointer form (was `@AGENTS.md` import only) — matches how this repo links `CLAUDE.md` → `AGENTS.md`
- Profile `README.md`: restructured to the value-first doc-structure contract (Hero → Badges → What → How → Why → Refs → License → tail); Mental Model / Authority Chain / Roadmap moved to `docs/architecture.md`; Positioning folded into Why; profile tail kept (Tools · Posts · Profile · Lineage), with Lineage carrying the RAPID/CABIO provenance + repo links
- `brand/ui-kit/eyerest.css`: now generated by `gen_ui_kit.py` (token values unchanged; formatting normalized) (PR #118)
- `brand/ui-kit/{layout,fonts}.css`: headers corrected — hand-authored; only `eyerest.css` is generated (PR #118)
- `brand/ui-kit/` docs streamlined to one-owner-per-topic — `README.md` = usage (front door), `BASELINE.md` = rationale/decisions/roadmap, `DISCOVERABILITY.md` = SEO/GEO/ASO; removed the duplicated verify commands + per-file token re-listing from `BASELINE.md`; added a doc map to `README.md` (PR #117)
- Profile `README.md`: wordmark centered horizontally via `<p align="center">`, updated to `brand/images/` paths (PR #47)
- `brand/README.md`, `docs/github-image-theming.md`: live-example paths updated to `brand/images/` (PR #47)
- `brand/scripts/render_avatar.py`: `BRAND` constant + `IMAGES` resolve to subfolder (PR #47)
- Brand artifact naming: font-suffixed (`*.paths.dejavu.svg`, `*_{dark,light}.dejavu.png`) so multiple bake fonts can coexist; `FONT ?= dejavu` parameterizes the pipeline (PR #55)
- Canonical bake font switched to DejaVu Sans Mono Bold (clean `7` glyph, matches Linux fontconfig fallback for the `.text.svg` font-family chain) (PR #55)
- `brand/images/logo-mark.text.svg`: `q7_` composition centered in 80×80 canvas using DejaVu metrics (PR #55)
- `brand/images/logo-wordmark.text.svg`: underscore aligned to visible glyph edges of `t` (left) and last `7` (right) (PR #55)
- `brand/Makefile` / root `Makefile`: `.SILENT` + `.ONESHELL` for cleaner recipes (PR #55)
- `AGENTS.md`: the `## Claude Code Infrastructure` Rules line now explains that the shared estate rules load once at user level from `~/.claude/rules/` (symlinked to the claude-code-plugins SoT), not from this repo (owner decision, 2026-10-19); repointed the resulting dangling `.claude/rules/*.md` links in `docs/cto-handbook-mapping.md`, `docs/plans/003-unattended-run-kit.md`, `docs/project-workflows.md`, `docs/unattended-execution.md`, and `AGENT_LEARNINGS.md` to the SoT

### Removed

- `.github/workflows/repo-registry.yml`: dropped the unused `models: read` permission (the registry run doesn't enable gha-repo-index's AI summaries, and GitHub Models is retired)
- `README.md`: the GitHub Models icon is gone from the tech-stack row; the estate's actions now call Cloudflare Workers AI. The `gh-models-*.svg` assets stay as icon examples
- `.claude/rules/{compound-learning,context-management,core-principles,unattended-execution}.md`: dropped the repo's local copies — they now load once at user level from `~/.claude/rules/`, symlinked into the qte77/claude-code-plugins rules SoT, same change as `ai-agents-research#689`. The local `core-principles.md` and `compound-learning.md` were older than the SoT versions, so sessions now get the current text; `context-management.md` and `unattended-execution.md` were already identical
- `docs/templates/handoff.template.md` and `docs/handoffs/{001,003,004}-*.md`: the handoff template and the three existing per-arc handoffs are removed — each handoff's still-relevant content is folded into the matching plan's new opening `## Status` section (`docs/plans/{001,003,004}-*.md`), per the one-file-per-arc contract

### Fixed

- `scripts/goal_rollup.py`: no extra blank line at the end of `STATUS.md` once goals exist (MD012)
- `.claude/settings.json`: names the plugin marketplace `qte77-claude-code-plugins`, the `name` in
  qte77/claude-code-plugins' `marketplace.json`. The old name `qte77-claude-code-utils` no longer
  resolves on a fresh machine, so its 3 plugins did not install
- `Makefile`, `brand/Makefile`: recipes run with `.SHELLFLAGS := -ec`. Under `.ONESHELL` make checked only a recipe's last command, so a failed earlier step could go unnoticed; now the first failing command stops the recipe. No recipe here relied on the old behaviour (#262).
- `docs/unattended-execution.md`: removed the second copy of the Cloud offload section. #205 and
  #217 both added it on 2026-11-02, so its first 45 lines appeared twice. The first copy and its
  "Cloud sessions: observed mechanics" subsection stay. This fixes markdownlint MD024 (duplicate
  heading).
- Docs drift: the README What bullets link claude-code-plugins (the shared kernel) and
  qte77/.github; the Refs line keeps only the link to the agent-native surface,
  and the reason moves to `brand/ui-kit/DISCOVERABILITY.md`. CONTRIBUTING no longer says "no test
  suite" and lists `python3 -m unittest discover -s tests` in Commands and Pre-merge.
  `docs/architecture.md` no longer calls `contributions.json` machine-derived (it is maintained by
  hand). Private repo names are replaced with generic wording in plan 001, `BASELINE.md` and
  `gui-check.py`.
- README contract (owner, R63): the What section is a diagram plus 7 bullets, and the 12
  devicon files (10 logos) the Tools row hotlinked are now self-hosted under `assets/images/icons/` (devicon
  v2.18.0, MIT, noted in that folder's README, licence text in `LICENSE-devicon`), with a Node.js icon
  added (13 SVG files, 11 logos).
- Brand: state indicators reach 3:1 in every variant (#214). Green dark `primary` is 2.9:1 on its
  background, so its focus ring, cursor, active tab/panel/input-option borders and progress bar now use `link`
  (5.3:1). The rule is computed in the generators (`brand/scripts/contrast.py`), so only the Green dark VS Code
  theme and the Green dark ui-kit blocks change; the ui-kit adds `--focus` / `--color-focus` there, and
  `a11y.css` reads `var(--focus, var(--primary))`. Fills (buttons, badges) keep `primary`
- `.gitignore` lists `.claude/settings.local.json`, which was ignored only by the machine-wide global git ignore; `docs/templates/settings.unattended.jsonc` says why the repo line is needed
- `docs/unattended-execution.md`: the `/goal` headless one-liner had no permission mode set, so every unapproved tool call would be denied — from v2.1.302, a headless `claude -p` run starts in Manual mode in that case ([headless docs](https://code.claude.com/docs/en/headless)). Adds `--permission-mode auto --permission-prompts none`; also notes exit codes don't distinguish goal met / impossible / bounded, so check the PR state the final turn prints instead ([CC-goal-analysis.md](https://github.com/qte77/ai-agents-research/blob/main/docs/cc-native/sessions/CC-goal-analysis.md))
- `brand/scripts/install_fonts.py`, `brand/README.md`, `brand/Makefile`: corrected the inaccurate "all fonts are SIL OFL 1.1" claim — the downloader pulls three license families (OFL 1.1, Ubuntu Font Licence 1.0 for Ubuntu Mono, Bitstream Vera + Arev for the canonical DejaVu bake font); docs now list every downloaded font with its actual license and point to `fonts/LICENSES/`
- `brand/scripts/svg_text_to_paths.py`: honor `letter-spacing` attribute when shaping; previously paths SVGs spaced glyphs further apart than the canonical text SVG (PR #55)

### Security

- `brand/ui-kit/seo.js`: escape `<` `>` `&` (and U+2028/U+2029) in the inline JSON-LD `<script>` block, so a config value containing `</script>` can't break out of the script context — prevents XSS in the generated head HTML (PR #121)

## [0.3.0] - 2026-04-26

### Added

- `brand/`: visual identity surface
  - `brand/palette.toml` — GitHub Primer color tokens (light + dark)
  - `brand/logo-mark.svg` (80×80) — `q7_` mark in JetBrains Mono Bold, `font-feature-settings 'onum' 1`, accent-colored underscore raised via `dy="-5"` for terminal-cursor cue
  - `brand/logo-wordmark.svg` (240×80) — `qte77` wordmark with accent underline starting beneath the `t` glyph
  - Both adaptive via inline `@media (prefers-color-scheme: dark)`
  - `brand/avatar_dark.png` / `brand/avatar_light.png` — 920×920 rasters of the mark for GitHub account avatar (UI-only upload)
- `brand/scripts/install_fonts.py`: downloads Inter + JetBrains Mono (OFL) from Fontsource CDN
- `brand/scripts/svg_text_to_paths.py`: converts SVG `<text>` to `<path>` via uharfbuzz + fontTools so renderer-agnostic raster output is pixel-identical
- `brand/scripts/render_avatar.py`: rasterizes `logo-mark.svg` via `text_to_paths` + resvg into both theme variants
- `brand/scripts/generate_social.py`: Pillow-based 1280×640 social preview generator driven by `brand/social-previews.toml`
- `brand/Makefile`: `setup_brand_fonts`, `brand_paths`, `brand_avatar`, `brand_social`, `brand_clean`, `brand` (full refresh), `help`
- `docs/github-image-theming.md`: first-party-sourced comparison of three theme-aware image techniques (`<picture>`, `#gh-*-mode-only` URL fragments, inline `@media` in SVG)
- Profile `README.md`: wordmark inline at the top
- Workspace governance scaffolding: `AGENTS.md`, `AGENT_LEARNINGS.md`, `AGENT_REQUESTS.md`, `.claude/rules/{core-principles,context-management,compound-learning}.md`, `.claude/scripts/statusline.sh` (PR #42)

### Fixed

- `brand/scripts/svg_text_to_paths.py`: parse SVG with `defusedxml.fromstring` instead of stdlib `ElementTree.fromstring` (Bandit B314)
- `brand/scripts/install_fonts.py`: validate `https://` scheme before `urllib.request.urlopen` (Bandit B310)

### Security

- Hardened SVG XML parsing against billion-laughs / external-entity attacks (defusedxml)
- Hardened font download against non-https URL schemes

## [0.2.0] - 2026-04-24

### Changed

- `README.md`: SVGs and Topics audit — synced visual surface with current repo state (PR #37)
- `assets/images/`: archived legacy diagrams retired during audit; `mental-model.svg` and `pipeline-layers.svg` remain as canonical

## [0.1.0] - 2026 (initial profile state)

### Added

- Profile README with bio, mental-model SVG, pipeline-layers SVG, topics, tools, posts, lineage
- `assets/images/mental-model.svg` and `assets/images/pipeline-layers.svg` with inline `@media (prefers-color-scheme: dark)` for adaptive theming
