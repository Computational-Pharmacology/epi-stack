# Epi Stack

A standalone, **agent-agnostic** skill set for **data analysts, epidemiologists, and biostatisticians** — built on the open [Agent Skills](https://agentskills.io) standard (`skills/<name>/SKILL.md`) with shared root manifests for **Claude Code**, **OpenAI Codex**, **Google Antigravity**, **Cursor**, **Windsurf**, and **GitHub Copilot**.

It brings software-engineering discipline, epidemiological rigour across observational study designs, and editorial visual craft to everyday analytical work with minimal context bloat and consistent, auditable outputs.

---

## Compatibility & Quick Install

One single-sourced `skills/` tree works across AI coding agents with zero duplication:

| Host / Agent | How to Install |
| --- | --- |
| **Any Agent Skills host (`npx skills`)** | `npx skills add Computational-Pharmacology/epi-stack` |
| **Claude Code** | `claude plugin add https://github.com/Computational-Pharmacology/epi-stack` (uses `.claude-plugin/plugin.json`) |
| **OpenAI Codex** | Clone into your Codex plugins/skills directory (uses `.codex-plugin/plugin.json` → `./skills/`) |
| **Google Antigravity** | `git clone https://github.com/Computational-Pharmacology/epi-stack.git ~/.gemini/config/plugins/epi-stack` *(PowerShell: `"$HOME\.gemini\config\plugins\epi-stack"`)* (uses root `plugin.json`) |
| **Cursor / Windsurf / Copilot / Project-local** | Clone or copy `skills/` and `references/` into `.agents/` (or `.cursor/skills/`) inside your workspace |

Update anytime with `git pull` — personal and study profiles live outside the repo in `~/.epi-stack/` and are never overwritten.

---

## Supported Observational Designs

| Study | What the stack helps produce |
| --- | --- |
| **Clinical case report or case series** | A CARE case timeline or a series with case selection and the number assessed for each outcome. |
| **Qualitative case study** | A bounded single- or multiple-case study with an evidence matrix and within-case or cross-case interpretation (SRQR). |
| **Longitudinal cohort** | Prospective, retrospective, or ambidirectional follow-up with fixed/dynamic entry, inception or prevalent membership, matching, exposure changes, landmark analyses, or recurrent events. |
| **Case-control** | Population- or hospital-based sampling, unmatched, individually matched, or frequency-matched, with an estimator matched to control selection. |
| **Nested case-control or case-cohort** | Risk sets at event times for incidence-density sampling, or a baseline subcohort plus outside incident cases, with design-specific sampling counts and variance. |
| **Cross-sectional** | Descriptive or analytical point/period prevalence, single or repeated waves, survey weights/design and nonresponse where relevant. |
| **Self-controlled** | Self-controlled case series and case-crossover with risk/reference intervals or referent windows. |

Try *"Plan a cross-sectional study of prescribing prevalence"*, *"Design a nested case-control study in our existing cohort"*, or *"Outline a clinical case series"*. A single longitudinal data source can support several of these designs — choose the workflow that matches the question and sampling scheme. Other profiles cover target-trial emulation, clinical prediction, descriptive surveillance, environmental/spatial studies, and secondary trial analysis. See [references/study-designs.md](./references/study-designs.md).

---

## Quick Start

### 1. Works Out of the Box — Optional Study Customisation
Neutral defaults live in `references/default-profile.md`. To configure your study design, data source, coding system, language stack, variable glossary, house visual style, or optional sensitive-data mode, just ask:

> *"Set up epi-stack for my study"*

### 2. Polyglot Convention (Python + R)
- **Single-language analysts** stay in their chosen language (R, Python, SQL, Stata, or SAS).
- **Analysts using both Python and R** default automatically to **Python** (`polars` / `pandas` / `duckdb`) for data wrangling, ETL, and preprocessing (`preprocessing/`), and **R** (`ggplot2` + `cairo_pdf`/`svglite`) for graphs and publication figures (`analysis/`), exchanging clean Parquet/CSV tables through `outputs/`.

### 3. Complexity-Aware Sub-Agent Orchestration (Antigravity, Claude Code & Codex)
Simple single-stage requests run straight in-thread with zero overhead. When a task spans multiple stages or has high complexity, **`epi-mode`** automatically acts as an orchestrator ([references/orchestration.md](./references/orchestration.md)), breaking the work into disjoint slices (similar to `pstack-swarm`) and delegating to medium-tier workers matched to your active harness and subscription:
- **Google Antigravity:** Gemini 4 Hydrogen (Medium), latest Claude Sonnet (Medium), and latest Codex Luna (Medium) when entitled — verified live via `swarm` / `invoke_subagent`.
- **Claude Code:** Latest Claude Sonnet (Medium) via native parallel `Agent` sub-agents.
- **OpenAI Codex:** Latest Codex Luna (Medium) via native parallel Codex sub-agents.
- **Other hosts / single-agent mode:** Clean sequential fallback with zero errors.

### 4. Just Ask Naturally (How Auto-Triggering Works)
No slash commands required — any Agent-Skills-compatible assistant matches your prompt against each skill's description automatically:
- **Single-stage tasks** (defining a cohort, selecting controls, planning a cross-section, debugging a join, fitting a model, making a plot/diagram, auditing a script) activate the matching specialist directly.
- **Multi-stage tasks** spanning two or more stages (e.g. *"build the cohort, fit the Cox model, and plot KM curves"*) activate **`epi-mode`** to orchestrate them together.
- Explicit skill names or slash commands (e.g. `/epi-cohort`, `/epi-review`) still work on hosts that support them.

---

## Standard Minimal Project Layout

To keep studies readable and avoid file sprawl, new projects use minimal cohesive scripts organised into **4 dedicated directories** (honouring any existing repository layout if already established):

```text
<your-study>/
├── .agents/epi-profile.md   # Study profile & canonical glossary
├── cohort-spec.md           # Or study-spec.md for non-cohort designs, with Decision Log
├── inputs/                  # Read-only raw data extracts & versioned code lists
├── preprocessing/           # Cohort/sample builder, ETL/cleaning & boundary tests (Python when Python+R)
├── analysis/                # Modelling & figure/diagram scripts (R for graphs when Python+R)
└── outputs/                 # Derived datasets, tables, figures, diagrams & provenance
```

---

## What Each Skill Does

| Skill | Purpose | Example Prompts That Auto-Trigger It |
| --- | --- | --- |
| **`epi-setup`** | Creates, lists, switches, clones, or exports portable study profiles (`design` across 17 values, `data_source`, `coding_jurisdiction`, `languages` / Python+R split, glossary, visual style, optional sensitive-data mode, and review preferences). | *"Set up epi-stack for my EHR study"*, *"Switch to the my-study profile"*, *"Turn on sensitive data mode"* |
| **`epi-mode`** | Orchestrates multi-stage or high-complexity workflows spanning 2+ distinct stages or parallel slices. Automatically switches into orchestrator mode on complex tasks, partitioning work across harness-appropriate medium-tier sub-agents (Gemini Hydrogen Medium, latest Claude Sonnet Medium, latest Codex Luna Medium) per [orchestration.md](./references/orchestration.md). | *"Define the new-user cohort, run the survival model, and make the publication figures"*, *"Reproduce the full analysis"* |
| **`epi-cohort`** | Defines study populations, case selection, sampling frames, eligibility, and design-specific participant flow across case reports/series, qualitative cases, cohorts, case-control, nested case-control, case-cohort, cross-sectional, self-controlled, and target-trial designs. | *"Define a new-user cohort with 365-day washout"*, *"Design a nested case-control study"*, *"Plan a repeated cross-sectional prevalence study"* |
| **`epi-code`** | Writes, refactors, tests, optimises, and debugs R, Python, SQL, Stata, or SAS pipelines (defaulting to Python for wrangling when Python + R are both used). Respects design-specific observation keys, the 7-Rung Ladder, strict join/date/leading-zero/RNG guards, tiered testing, and 4-phase root-cause debugging. | *"Debug why my left_join duplicated rows"*, *"Refactor this Python/SQL cleaning pipeline"*, *"Write unit tests for my drug-era collapsing function"* |
| **`epi-graph`** | Designs, builds, validates, queries, and models biomedical knowledge graphs, DDI/pharmacovigilance networks, patient-provider/contact networks, bipartite/heterogeneous graphs, Neo4j/Cypher, NetworkX/igraph, and leakage-free graph ML / GNN / link prediction. | *"Build a drug-drug interaction knowledge graph with temporal splits"*, *"Validate this Neo4j/NetworkX patient-provider network"*, *"Train a leakage-free GNN link predictor"* |
| **`epi-analysis`** | Plans, implements, interprets, and reconciles case narratives/series, qualitative evidence, cross-sectional prevalence, matched case-control/case-cohort, regression, survival/competing risks, IPTW/g-methods, prediction/ML with CV, MI, complex surveys, power, and meta-analysis. | *"Fit a Fine-Gray competing risks model"*, *"Check IPTW covariate balance and ESS"*, *"Analyse this case-cohort subcohort with Prentice weights"* |
| **`epi-viz`** | Designs, codes, and visually inspects both **statistical figures** (defaulting to R `ggplot2` when Python + R are both used: KM/Aalen-Johansen CIF with risk tables, log-axis forest plots with CI arrows, Love plots, calibration & decision curves, survey prevalence plots) and **editorial HTML/SVG schematics** (CONSORT/STROBE flow diagrams, causal DAGs, clinical case timelines, study-design timelines, data-linkage diagrams). | *"Plot a Kaplan-Meier curve with an aligned risk table"*, *"Make a publication-ready forest plot"*, *"Draw an editorial STROBE flowchart or causal DAG"* |
| **`epi-review`** | Read-only, evidence-only adversarial audit across four configurable lenses: `spec` (code/narrative vs spec conformance), `method` (sampling, denominator, bias & structural positivity), `data` (silent join/date/type/credential/disclosure bugs), and `bloat` (unneeded wrappers/packages/file sprawl). Runs locally or via host sub-agents / multi-model review when supported. | *"Review this cohort script for immortal time bias"*, *"Audit my pipeline for silent data bugs and bloat"*, *"Is this case-control analysis right?"* |

---

## Optional Sensitive Data Mode (Off by Default)

Sensitive Data Mode is **`off` by default** — analysts on public, synthetic, or cleared datasets face zero extra prompts.

Opt in during setup (*"turn on sensitive data mode"*) when working with confidential health, administrative, or institutional records:
- **`sensitive_mode`** controls **what the agent may access** (`off`, `ask-before-access` — asks Yes/No once per chat before touching data, outputs, or folders and reuses the answer for unchanged inputs — or `always-sensitive`).
- **`disclosure_rule`** controls **what outputs may show** (small-cell thresholds, rounding, secondary/complementary suppression, custodian rules) and accumulates across profile layers even when `sensitive_mode` is `off`.

When active, `references/sensitive-mode.md` loads on demand: user-named source scripts and user-designated aggregate summaries remain permitted, while raw records, schemas/metadata, broad directory listings, real-data execution, and individual-record plot overlays are blocked, closing the loop with a structured **Private Run Handoff**.

> **Important:** Sensitive Data Mode is an instruction-based soft safeguard. It does not enforce OS-level permissions and cannot guarantee zero disclosure risk.

---

## Managing Multiple Studies

Profiles live outside the skill repo in `~/.epi-stack/` and inherit downward (strictest `sensitive_mode` wins across layers, `protected_paths` merges as a union, and applicable `disclosure_rule` constraints accumulate):

1. **Explicit study named in your prompt** → `~/.epi-stack/studies/<slug>.md`
2. **Project-local profile** → `<workspace>/.agents/epi-profile.md` *(start line 1 with `extends: <slug>` to inherit from a saved study and list only overrides + glossary)*
3. **Global user default** → `~/.epi-stack/user-profile.md`
4. **Shipped neutral fallback** → `references/default-profile.md` *(read-only)*

---

## Design Lineage & License

Distilled from the highest-leverage mechanisms of **pstack** (single router, on-demand principles, evidence-only adversarial review, *Explain the Number*), **Superpowers** (Verification Iron Law, spec-then-quality review, 4-phase debugging, tiered TDD), **Ponytail** (7-Rung Decision Ladder, anti-bloat audit, strict safety boundaries), **Matt Pocock's skills** (branch-by-branch grilling, single-source spec + Decision Log, Ubiquitous Language glossary, deep modules), and **Cathryn Lavery's `diagram-design`** (editorial SVG schematics, deletion test, complexity budget, 6 connector rules, focal-accent restraint, render-and-look taste gate, and shared-root multi-host manifests).

Licensed under [MIT](./LICENSE).
