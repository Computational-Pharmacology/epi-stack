# Epi Stack

A plug-and-play, standalone, **agent-agnostic** skill and sub-agent stack for **public health research, epidemiology, biostatistics, and data analysis**. Built on the open [Agent Skills](https://agentskills.io) standard (`skills/<name>/SKILL.md` + reusable `agents/`) with native plugin & marketplace manifests for **Google Antigravity**, **Claude Code**, and **OpenAI Codex**, plus a clean project-local install for **Cursor**, **Windsurf**, and **GitHub Copilot**.

Give it a **Statistical Analysis Plan (SAP)** or a plain-language research question. It reads your existing files first, **grills unresolved domain and methodological choices one at a time without silently guessing**, orchestrates complex multi-stage projects through reusable worker and read-only verifier sub-agents, and lets you amend the SAP on the fly without losing traceability.

---

## Compatibility & Plug-and-Play Install

One single-sourced `skills/`, `references/`, and `agents/` tree works across AI coding agents with zero duplication. Always install the complete repository root (not individual skill folders alone) so every shared reference resolves cleanly:

| Host / Agent | How to Install |
| --- | --- |
| **Google Antigravity** | `git clone https://github.com/Computational-Pharmacology/epi-stack.git ~/.gemini/config/plugins/epi-stack` *(PowerShell: `"$HOME\.gemini\config\plugins\epi-stack"`)* (uses root `plugin.json`) |
| **Claude Code** | Run `/plugin marketplace add Computational-Pharmacology/epi-stack` then `/plugin install epi-stack@epi-stack` (uses `.claude-plugin/marketplace.json` + `.claude-plugin/plugin.json`) |
| **OpenAI Codex** | Run `codex plugin marketplace add Computational-Pharmacology/epi-stack` then `codex plugin add epi-stack@epi-stack` (uses `.agents/plugins/marketplace.json` + `.codex-plugin/plugin.json`) |
| **Cursor / Windsurf / Copilot / Project-local** | Clone the full repository into `.agents/skills/epi-stack` inside your workspace (preserving `skills/`, `references/`, and `agents/` under one root so all relative links resolve; on hosts that do not recurse nested skill directories, reference `@.agents/skills/epi-stack/skills/epi-mode/SKILL.md` directly) |

Update anytime with `git pull` (or your host's plugin update command). Personal and study profiles live outside the repo in `~/.epi-stack/` and are never overwritten.

---

## Core Workflow: Live SAP + Domain Grilling + Pilot-First Orchestration

1. **One live SAP for every stage and agent:** Supply an existing SAP (Markdown, Word, or PDF) or let `epi-mode` compile a lean `sap.md` from your brief. Every downstream slice anchors to an exact revision ID (`SAP-v1.0`, `SAP-v1.1`, ...). For read-only Word or PDF SAPs, live amendments are tracked in a companion `sap-amendments.md` sidecar so original documents remain untouched.
2. **Grill open domain choices without guessing:** Before writing cohort, standardisation, or modelling code, the stack reads your SAP and existing scripts, pre-answers settled decisions, and grills unresolved domain branches one at a time (denominators, reference populations, case definitions, time zero, estimands) with a concrete recommended default for each.
3. **Zero overhead on small tasks, pilot-first orchestration on complex SAPs:** Simple 1–2 deliverable tasks (even with a SAP, such as computing age-standardised regional rates and plotting one chart) execute directly in-thread. On 3+ stage SAPs or projects with multiple parallel deliverables, **`epi-mode`** ([references/orchestration.md](./references/orchestration.md)) runs one foundation pilot slice first through **`epi-worker`** and an independent read-only **`epi-verifier`**, then fans out parallel modelling, sensitivity, subgroup, and figure lanes with disjoint file ownership and retry-by-cause discipline.
4. **Live on-the-fly SAP augmentation:** Amend the SAP at any point mid-analysis (for example, adding an equity stratum, a sensitivity model, or a new figure). The orchestrator logs the revision in `## SAP Amendment & Decision Log`, identifies only impacted downstream slices, re-runs fresh workers for affected slices, and re-verifies only what changed.

### Reusable Global Sub-Agent Roles (`agents/`)

| Agent | Role & Host Support |
| --- | --- |
| **`epi-worker`** (`agents/epi-worker.md`) | Bounded SAP execution sub-agent for data wrangling, population/network construction, statistical modelling, and figures. Writes only inside owned paths, never edits the SAP directly, never guesses unresolved domain rules, and reports `PASS` / `ISSUES` / `BLOCKED` with fresh verification evidence. |
| **`epi-verifier`** (`agents/epi-verifier.md`) | Independent read-only verifier and adversarial reviewer. Never edits project files; audits actual diffs, scripts, tables, and rendered figures directly against the live SAP and `epi-review` lenses. |

`agents/epi-worker.md` and `agents/epi-verifier.md` are natively discovered as sub-agents in **Google Antigravity** and **Claude Code**, and serve as ready-to-use kickoff prompt templates in **OpenAI Codex**, **Cursor**, **Windsurf**, and **GitHub Copilot** (every kickoff includes the resolved `plugin_root` path so workers always find shared references).

### Harness- & Subscription-Aware Worker Models (Medium Tier)

When `epi-mode` orchestrates complex multi-stage SAP work, it delegates to host-verified medium-tier reasoning models matched to your active harness and subscription:
- **Google Antigravity:** Gemini Hydrogen (Medium), latest Claude Sonnet (Medium), and latest Codex Luna (Medium) when entitled, verified dynamically via `swarm` / `invoke_subagent`.
- **Claude Code:** Latest Claude Sonnet (Medium) via native parallel `Agent` sub-agents.
- **OpenAI Codex:** Latest Codex Luna (Medium) via native parallel Codex sub-agents.
- **Other hosts / single-agent mode:** Clean sequential fallback noting that sub-agents were unavailable in the host.

---

## Supported Public Health & Epidemiological Designs

| Study / Design | What the stack helps produce |
| --- | --- |
| **Public health surveillance & outbreaks** | Population/census denominator alignment, direct & indirect age standardisation (ASR, SMR, SIR with exact/gamma CIs), epidemic curves with right-truncation checks, attack rates, $R_t$ assumptions, and test-negative VE caveats. |
| **Cross-sectional & complex surveys** | Descriptive or analytical point/period prevalence, single or repeated waves, probability survey weights/strata/PSUs, domain `subset()` estimation, and RSE reliability flags. |
| **Quasi-experimental policy & programme evaluation** | Interrupted time series (ITS with seasonality, autocorrelation, and control series) and difference-in-differences (DiD with parallel-trend checks and heterogeneity-robust estimators for staggered rollout). |
| **Environmental, ecological & small-area spatial** | Geographic/small-area rate smoothing (Moran's I, CAR/BYM2), distributed lag nonlinear models (DLNM), leading-zero geographic ID preservation, ecological fallacy and MAUP guards. |
| **Longitudinal cohorts & target trials** | Prospective, retrospective, or ambidirectional cohorts, time-varying exposures, competing risks, landmark analyses, and 8-row TARGET trial emulation protocols. |
| **Case-control, nested case-control & case-cohort** | Population- or hospital-based controls (unmatched, individually matched, or frequency-matched), risk-set incidence-density sampling, or baseline subcohort + outside incident cases with design-appropriate variance. |
| **Self-controlled, prediction, case/qualitative & networks** | SCCS and case-crossover, TRIPOD+AI leakage-free prediction, CARE case reports/series, SRQR qualitative case studies, and contact-tracing/spatial/facility network pipelines. |

See [references/study-designs.md](./references/study-designs.md) for the complete 18-design sampling-first catalogue.

---

## Quick Start

### 1. Zero-Config Out of the Box, With Optional Study Customisation
Neutral defaults live in `references/default-profile.md` (with `design` and `data_source` unset so nothing forces your project into a single clinical or domain silo). Just drop your SAP or ask your question directly — or configure reusable study profiles anytime:

> *"Set up epi-stack for my public health study"*

### 2. Polyglot Convention (Python + R)
- **Single-language analysts** stay in their chosen language (R, Python, SQL, Stata, or SAS).
- **Analysts using both Python and R** default automatically to **Python** (`polars` / `pandas` / `duckdb`) for data wrangling, ETL, preprocessing, and network pipelines (`preprocessing/`), and **R** (`ggplot2` + `sf` + `cairo_pdf`/`svglite`) for charts and statistical figures (`analysis/`), exchanging clean Parquet/CSV tables through `outputs/`.

### 3. Just Ask Naturally (Auto-Triggering)
No slash commands required. Any Agent-Skills-compatible assistant matches your prompt against each skill's description automatically:
- **Single-stage or simple 1–2 deliverable tasks** (defining a population, computing age-standardised rates, debugging a join, building a contact network, fitting a model, making a map/chart/diagram, auditing a script) activate the matching specialist directly.
- **Complex SAP-driven or 3+ stage workflows** activate **`epi-mode`** to orchestrate them together.
- Explicit slash commands (e.g. `/epi-mode`, `/epi-review`) still work on hosts that support them.

---

## Standard Minimal Project Layout

To keep analyses readable and avoid file sprawl, new projects use minimal cohesive scripts anchored on `sap.md` and **4 dedicated directories** (honouring an existing repository layout if already established):

```text
<your-study>/
├── .agents/epi-profile.md   # Study profile & canonical variable glossary
├── sap.md                   # Live Statistical Analysis Plan (or sap-amendments.md for PDF/Word SAPs)
├── inputs/                  # Read-only raw data extracts & versioned code lists
├── preprocessing/           # Population/cohort/sample/network builder, ETL/cleaning & boundary tests
├── analysis/                # Standardisation, modelling & figure/map/diagram scripts (R for figures when Python+R)
└── outputs/                 # Derived datasets, tables, figures, diagrams & provenance
```

---

## What Each Skill Does

| Skill | Purpose | Example Prompts That Auto-Trigger It |
| --- | --- | --- |
| **`epi-setup`** | Creates, lists, switches, clones, or exports portable study profiles (`sap_path`, `design`, `data_source`, optional coding system, `languages` / Python+R split, glossary, visual style, orchestration/review preferences, and optional sensitive-data mode). | *"Set up epi-stack for my national survey study"*, *"Switch to the my-study profile"*, *"Turn on sensitive data mode"* |
| **`epi-mode`** | Orchestrates SAP-driven, multi-stage, or high-complexity workflows spanning multiple stages or parallel slices. Grills open domain choices without guessing, anchors on the live user-amendable SAP, and delegates disjoint work via pilot-first parallel orchestration per [orchestration.md](./references/orchestration.md). | *"Execute this SAP across preprocessing, models, figures, and review"*, *"Amend the SAP to add socioeconomic equity strata and rerun impacted outputs"* |
| **`epi-cohort`** | Defines study populations, denominators, case selection, sampling frames, eligibility, and design-specific participant flow across surveillance, surveys, cohorts, case-control, nested case-control, case-cohort, self-controlled, target-trial, and case/qualitative designs. | *"Define a retrospective cohort with 365-day lookback"*, *"Design a nested case-control study"*, *"Plan a repeated cross-sectional prevalence survey"* |
| **`epi-code`** | Writes, refactors, tests, optimises, and debugs R, Python, SQL, Stata, or SAS pipelines (defaulting to Python for wrangling when Python + R are both used). Enforces design-specific observation keys, the 7-Rung Ladder, strict join/date/leading-zero/RNG guards, tiered testing, and 4-phase root-cause debugging. | *"Debug why my left_join duplicated rows"*, *"Refactor this Python/SQL cleaning pipeline"*, *"Write unit tests for my interval/episode collapsing function"* |
| **`epi-graph`** | Designs, builds, validates, queries, and models epidemiological, contact-tracing, transmission, spatial adjacency, patient-facility, bipartite, and heterogeneous graphs using Neo4j/Cypher, NetworkX/igraph/rustworkx, network analytics, and leakage-free graph ML / GNN / link prediction. | *"Build a contact-tracing transmission network with temporal splits"*, *"Validate this spatial adjacency graph"*, *"Analyse a bipartite patient-facility referral network"* |
| **`epi-analysis`** | Plans, implements, interprets, and reconciles rates and direct/indirect age standardisation (ASR, SMR, SIR), surveillance and outbreak analytics, health equity stratification, complex surveys, quasi-experimental policy evaluations (ITS, DiD), case-control/case-cohort, regression, mixed models, survival/competing risks, causal inference (IPTW, matching, g-methods), prediction/ML, MI, power, and meta-analysis. | *"Compute WHO age-standardised rates and absolute/relative equity gaps"*, *"Fit an interrupted time series policy model"*, *"Check IPTW balance, weight clipping vs PS trimming, and ESS"* |
| **`epi-viz`** | Designs, codes, and visually inspects **public health & statistical figures** (defaulting to R `ggplot2` when Python + R are both used: epidemic curves, rate-normalised choropleth maps, population age pyramids, funnel plots, survey prevalence plots, KM/Aalen-Johansen CIF with risk tables, log-axis forest plots, Love plots, calibration & decision curves) and **editorial HTML/SVG schematics** (CONSORT/STROBE flow diagrams, causal DAGs, case timelines, study-design timelines, data-linkage diagrams). | *"Plot an epidemic curve with right-truncation shading"*, *"Make an age-standardised choropleth map"*, *"Draw an editorial STROBE flowchart or causal DAG"* |
| **`epi-review`** | Read-only, evidence-only adversarial audit across four configurable lenses: `spec` (SAP conformance & unapproved silent assumptions), `method` (sampling, denominators, standardisation, bias & positivity), `data` (silent join/date/type/credential/disclosure bugs), and `bloat` (unneeded wrappers/packages/file sprawl). Runs locally or via parallel `epi-verifier` sub-agents. | *"Review this surveillance script for denominator and age-standardisation bugs"*, *"Audit my pipeline against the SAP for bias and bloat"*, *"Is this DiD policy model right?"* |

---

## Optional Sensitive Data Mode (Off by Default)

Sensitive Data Mode is **`off` by default**. Analysts on public, synthetic, or cleared datasets face zero extra prompts.

Opt in during setup (*"turn on sensitive data mode"*) when working with confidential health, administrative, or institutional records:
- **`sensitive_mode`** controls **what the agent may access** (`off`, `ask-before-access`, or `always-sensitive`).
- **`disclosure_rule`** controls **what outputs may show** (small-cell thresholds, rounding, secondary/complementary suppression, custodian rules) and accumulates across profile layers even when `sensitive_mode` is `off`.

When active, `references/sensitive-mode.md` loads on demand: user-named source scripts and user-designated aggregate summaries remain permitted, while raw records, schemas/metadata, broad directory listings, real-data execution, and individual-record plot overlays are blocked, closing the loop with a structured **Private Run Handoff**.

> **Important:** Sensitive Data Mode is an instruction-based soft safeguard. It does not enforce OS-level permissions and cannot guarantee zero disclosure risk.

---

## Managing Multiple Studies

Profiles live outside the skill repo in `~/.epi-stack/` and inherit downward (strictest `sensitive_mode` wins across layers, `protected_paths` merges as a union, and applicable `disclosure_rule` constraints accumulate):

1. **Explicit study named in your prompt** -> `~/.epi-stack/studies/<slug>.md`
2. **Project-local profile** -> `<workspace>/.agents/epi-profile.md` *(start line 1 with `extends: <slug>` to inherit from a saved study and list only overrides + glossary)*
3. **Global user default** -> `~/.epi-stack/user-profile.md`
4. **Shipped neutral fallback** -> `references/default-profile.md` *(read-only)*

---

## Design Lineage & License

Distilled from the highest-leverage mechanisms of **pstack** (`pstack-swarm` parallel framing/drain/gap discipline, orchestrate pilot-first + independent verifier + retry-by-cause, on-demand principles, evidence-only adversarial review, *Explain the Number*), **Superpowers** (Verification Iron Law, spec-then-quality review, 4-phase debugging, tiered TDD), **Ponytail** (7-Rung Decision Ladder, anti-bloat audit, strict safety boundaries), **Matt Pocock's skills** (branch-by-branch grilling, single-source spec + Decision Log, Ubiquitous Language glossary, deep modules), and **Cathryn Lavery's `diagram-design`** (editorial SVG schematics, deletion test, complexity budget, 6 connector rules, focal-accent restraint, render-and-look taste gate, and shared-root multi-host manifests).

Licensed under [MIT](./LICENSE).
