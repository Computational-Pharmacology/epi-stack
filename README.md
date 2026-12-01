# Epi Stack

A standalone, **agent-agnostic** skill and sub-agent stack for **epidemiologists, data analysts, data scientists, and biostatisticians**. Built on the open [Agent Skills](https://agentskills.io) standard (`skills/<name>/SKILL.md` + reusable `agents/`) with shared root manifests for **Claude Code**, **OpenAI Codex**, **Google Antigravity**, **Cursor**, **Windsurf**, and **GitHub Copilot**.

Give it a **Statistical Analysis Plan (SAP)** (or start from a plain-language brief) and it breaks the project into verifiable slices, delegates execution and independent verification to reusable global sub-agents, and lets you amend the SAP on the fly mid-analysis without losing traceability.

---

## Compatibility & Quick Install

One single-sourced `skills/` and `agents/` tree works across AI coding agents with zero duplication:

| Host / Agent | How to Install |
| --- | --- |
| **Any Agent Skills host (`npx skills`)** | `npx skills add Computational-Pharmacology/epi-stack` |
| **Claude Code** | `claude plugin add https://github.com/Computational-Pharmacology/epi-stack` (uses `.claude-plugin/plugin.json`) |
| **OpenAI Codex** | Clone into your Codex plugins/skills directory (uses `.codex-plugin/plugin.json` -> `./skills/`) |
| **Google Antigravity** | `git clone https://github.com/Computational-Pharmacology/epi-stack.git ~/.gemini/config/plugins/epi-stack` *(PowerShell: `"$HOME\.gemini\config\plugins\epi-stack"`)* (uses root `plugin.json`) |
| **Cursor / Windsurf / Copilot / Project-local** | Clone or copy `skills/`, `agents/`, and `references/` into `.agents/` (or `.cursor/skills/`) inside your workspace |

Update anytime with `git pull`. Personal and study profiles live outside the repo in `~/.epi-stack/` and are never overwritten.

---

## How SAP-Driven Orchestration Works

Any statistical analysis project needs one source of truth. In `epi-stack`, that reference point is your live **Statistical Analysis Plan (`sap.md` or your supplied SAP file)**:

1. **One live SAP for every agent:** Provide an existing SAP (Markdown, Word/PDF, or pasted text) or let `epi-mode` scaffold a lean `sap.md` from your brief. Every downstream slice and sub-agent anchors to an exact SAP revision ID (`SAP-v1.0`, `SAP-v1.1`, ...).
2. **Pilot slice first, then parallel fan-out (`pstack-swarm` pattern):** On multi-stage projects, the orchestrator runs one foundation slice first (typically data cleaning, cohort/sample definition, and boundary tests) through **`epi-worker`** and an independent read-only **`epi-verifier`**. Once that pilot slice passes, it fans out independent modelling, sensitivity, subgroup, and figure lanes in parallel with strict non-overlapping file ownership.
3. **Independent verification & retry discipline:** Every major deliverable is audited against the live SAP by `epi-verifier` (never the author, and on a distinct model family when available). Incomplete reports are dropped and respawned once (retried by cause: smaller scope on context/memory limits, same kickoff on connection drops, different model on tool errors); after two misses, an explicit **Gap** is recorded and never counted as `PASS`.
4. **Live on-the-fly SAP augmentation:** Ask to add a subgroup, change an exclusion rule, add a sensitivity model, or generate a new figure at any point mid-analysis. The orchestrator updates the SAP, appends a versioned row to `## SAP Amendment & Decision Log`, identifies only the impacted downstream slices, re-runs fresh workers for those slices, and re-verifies only what changed.

### Reusable Global Sub-Agents (`agents/`)

| Agent | Role |
| --- | --- |
| **`epi-worker`** (`agents/epi-worker.md`) | General-purpose execution sub-agent for any bounded SAP slice (data wrangling, cohort/sample building, graph engineering, statistical modelling, figures/diagrams). Writes only inside owned paths, never edits the SAP directly, runs fresh verification checks, and returns `PASS` / `ISSUES` / `BLOCKED` with evidence. |
| **`epi-verifier`** (`agents/epi-verifier.md`) | Independent read-only verifier and adversarial reviewer. Never edits project files; audits actual diffs, scripts, tables, and rendered figures directly against the live SAP and `epi-review` lenses. |

### Harness- & Subscription-Aware Worker Models (Medium Tier)

Simple single-stage requests run straight in-thread with zero overhead. When `epi-mode` orchestrates multi-step or complex SAP work ([references/orchestration.md](./references/orchestration.md)), it delegates to medium-tier workers matched to your active host and subscription:
- **Google Antigravity:** Gemini 4 Hydrogen (Medium), latest Claude Sonnet (Medium), and latest Codex Luna (Medium) when entitled, verified live via `swarm` / `invoke_subagent`.
- **Claude Code:** Latest Claude Sonnet (Medium) via native parallel `Agent` sub-agents using `agents/epi-worker.md` and `agents/epi-verifier.md`.
- **OpenAI Codex:** Latest Codex Luna (Medium) via native parallel Codex sub-agents.
- **Other hosts / single-agent mode:** Clean sequential fallback with zero errors.

---

## Supported Study & Analytical Designs

| Study / Design | What the stack helps produce |
| --- | --- |
| **Longitudinal cohort** | Prospective, retrospective, or ambidirectional follow-up with fixed/dynamic entry, inception or prevalent membership, matching, time-varying exposures, landmark analyses, or recurrent events. |
| **Case-control, nested case-control & case-cohort** | Population- or hospital-based controls (unmatched, individually matched, or frequency-matched), risk-set incidence-density sampling, or baseline subcohort + outside incident cases with design-appropriate variance. |
| **Cross-sectional & survey** | Descriptive or analytical point/period prevalence, single or repeated waves, complex survey weights/strata/PSUs, and nonresponse accounting. |
| **Self-controlled designs** | Self-controlled case series (SCCS) and case-crossover with explicit risk/reference intervals or referent windows. |
| **Clinical case report, case series & qualitative case study** | CARE case timelines, JBI-aligned case series with assessed denominators, or SRQR qualitative case matrices. |
| **Target trial emulation, prediction, surveillance, spatial, RCT secondary & graph/network** | 8-row TARGET protocols, TRIPOD+AI leakage-free prediction models, surveillance rates, spatial/environmental models, secondary RCT analyses, and contact/spatial/facility network pipelines. |

See [references/study-designs.md](./references/study-designs.md) for the complete sampling-first catalogue.

---

## Quick Start

### 1. Works Out of the Box, With Optional Study Customisation
Neutral defaults live in `references/default-profile.md` (with `design` and `data_source` unset so nothing forces your project into a single domain). To configure your SAP path, study design, language stack, variable glossary, house visual style, or optional sensitive-data mode, just ask:

> *"Set up epi-stack for my study"*

### 2. Polyglot Convention (Python + R)
- **Single-language analysts** stay in their chosen language (R, Python, SQL, Stata, or SAS).
- **Analysts using both Python and R** default automatically to **Python** (`polars` / `pandas` / `duckdb`) for data wrangling, ETL, preprocessing, and graph pipelines (`preprocessing/`), and **R** (`ggplot2` + `cairo_pdf`/`svglite`) for graphs and publication figures (`analysis/`), exchanging clean Parquet/CSV tables through `outputs/`.

### 3. Just Ask Naturally (Auto-Triggering)
No slash commands required. Any Agent-Skills-compatible assistant matches your prompt against each skill's description automatically:
- **Single-stage tasks** (defining a population, debugging a join, building a network, fitting a model, making a plot/diagram, auditing a script) activate the matching specialist directly.
- **SAP-driven or multi-stage tasks** spanning two or more stages activate **`epi-mode`** to orchestrate them together.
- Explicit slash commands (e.g. `/epi-mode`, `/epi-review`) still work on hosts that support them.

---

## Standard Minimal Project Layout

To keep analyses readable and avoid file sprawl, new projects use minimal cohesive scripts anchored on `sap.md` and **4 dedicated directories** (honouring an existing repository layout if already established):

```text
<your-study>/
├── .agents/epi-profile.md   # Study profile & canonical variable glossary
├── sap.md                   # Live Statistical Analysis Plan & Amendment / Decision Log
├── inputs/                  # Read-only raw data extracts & versioned code lists
├── preprocessing/           # Cohort/sample/network builder, ETL/cleaning & boundary tests
├── analysis/                # Modelling & figure/diagram scripts (R for graphs when Python+R)
└── outputs/                 # Derived datasets, tables, figures, diagrams & provenance
```

---

## What Each Skill Does

| Skill | Purpose | Example Prompts That Auto-Trigger It |
| --- | --- | --- |
| **`epi-setup`** | Creates, lists, switches, clones, or exports portable study profiles (`sap_path`, `design`, `data_source`, optional coding system, `languages` / Python+R split, glossary, visual style, orchestration/review preferences, and optional sensitive-data mode). | *"Set up epi-stack for my survey study"*, *"Switch to the my-study profile"*, *"Turn on sensitive data mode"* |
| **`epi-mode`** | Orchestrates SAP-driven, multi-stage, or high-complexity workflows spanning 2+ distinct stages or parallel slices. Anchors on the live user-amendable SAP and delegates disjoint work via `pstack-swarm` orchestration to `epi-worker` and `epi-verifier` sub-agents on harness-appropriate medium-tier models per [orchestration.md](./references/orchestration.md). | *"Execute this SAP across preprocessing, models, figures, and review"*, *"Amend the SAP to add age-stratified sensitivity models and rerun impacted outputs"* |
| **`epi-cohort`** | Defines study populations, case selection, sampling frames, eligibility, and design-specific participant flow across cohorts, case-control, nested case-control, case-cohort, cross-sectional, self-controlled, target-trial, and case/qualitative designs. | *"Define a retrospective cohort with 365-day lookback"*, *"Design a nested case-control study"*, *"Plan a repeated cross-sectional prevalence study"* |
| **`epi-code`** | Writes, refactors, tests, optimises, and debugs R, Python, SQL, Stata, or SAS pipelines (defaulting to Python for wrangling when Python + R are both used). Enforces design-specific observation keys, the 7-Rung Ladder, strict join/date/leading-zero/RNG guards, tiered testing, and 4-phase root-cause debugging. | *"Debug why my left_join duplicated rows"*, *"Refactor this Python/SQL cleaning pipeline"*, *"Write unit tests for my interval/episode collapsing function"* |
| **`epi-graph`** | Designs, builds, validates, queries, and models epidemiological, spatial, contact-tracing, patient-facility, bipartite, and heterogeneous graphs using Neo4j/Cypher, NetworkX/igraph/rustworkx, network analytics, and leakage-free graph ML / GNN / link prediction. | *"Build a contact-tracing transmission network with temporal splits"*, *"Validate this spatial adjacency graph"*, *"Analyse a bipartite patient-facility referral network"* |
| **`epi-analysis`** | Plans, implements, interprets, and reconciles descriptive summaries, cross-sectional prevalence, matched case-control/case-cohort, regression, mixed models, survival/competing risks, causal inference (IPTW, matching, g-methods, DAGs), clinical prediction/ML with CV, multiple imputation, complex surveys, power, and meta-analysis. | *"Fit a Fine-Gray competing risks model"*, *"Check IPTW covariate balance and ESS"*, *"Analyse this complex probability survey with domain estimation"* |
| **`epi-viz`** | Designs, codes, and visually inspects **statistical figures** (defaulting to R `ggplot2` when Python + R are both used: KM/Aalen-Johansen CIF with risk tables, log-axis forest plots with CI arrows, Love plots, calibration & decision curves, survey prevalence plots) and **editorial HTML/SVG schematics** (CONSORT/STROBE flow diagrams, causal DAGs, case timelines, study-design timelines, data-linkage diagrams). | *"Plot a Kaplan-Meier curve with an aligned risk table"*, *"Make a publication-ready forest plot"*, *"Draw an editorial STROBE flowchart or causal DAG"* |
| **`epi-review`** | Read-only, evidence-only adversarial audit across four configurable lenses: `spec` (SAP & spec conformance), `method` (sampling, denominator, bias & positivity), `data` (silent join/date/type/credential/disclosure bugs), and `bloat` (unneeded wrappers/packages/file sprawl). Runs locally or via parallel `epi-verifier` sub-agents. | *"Review this cohort script for immortal time bias"*, *"Audit my pipeline against the SAP for bugs and bloat"*, *"Is this case-control analysis right?"* |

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
