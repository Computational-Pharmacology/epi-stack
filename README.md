# Epi Stack

A standalone, **agent-agnostic** skill set for **data analysts, epidemiologists, and biostatisticians** — built on the open [Agent Skills](https://agentskills.io) standard (`skills/<name>/SKILL.md`) with shared root manifests for **Claude Code**, **OpenAI Codex**, **Google Antigravity**, **Cursor**, **Windsurf**, and **GitHub Copilot**.

It brings software-engineering discipline, epidemiological rigour, and editorial visual craft to everyday analytical work with minimal context bloat and consistent, auditable outputs (cohort specs, STROBE/RECORD attrition tables, reconciled model numbers, publication figures, and editorial schematics).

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

## Quick Start (3 Steps)

### 1. Works Out of the Box — Optional Study Customisation
Neutral defaults live in `references/default-profile.md`. To configure your study design, data source, coding system, language stack, variable glossary, house visual style, or optional sensitive-data mode, just ask:

> *"Set up epi-stack for my study"*

### 2. Polyglot Convention (Python + R)
- **Single-language analysts** stay in their chosen language (R, Python, SQL, Stata, or SAS).
- **Analysts using both Python and R** default automatically to **Python** (`polars` / `pandas` / `duckdb`) for data wrangling, ETL, and cohort preprocessing (`preprocessing/`), and **R** (`ggplot2` + `cairo_pdf`/`svglite`) for graphs and publication figures (`analysis/`), exchanging clean derived tables (Parquet/CSV) through `outputs/`.

### 3. Just Ask Naturally (How Auto-Triggering Works)
No slash commands required — any Agent-Skills-compatible assistant matches your prompt against each skill's description automatically:
- **Single-stage tasks** (defining a cohort, debugging a join, fitting a model, making a plot/diagram, auditing a script) activate the matching specialist directly.
- **Multi-stage tasks** spanning two or more stages (e.g. *"build the cohort, fit the Cox model, and plot KM curves"*) activate **`epi-mode`** to orchestrate them together.
- Explicit skill names or slash commands (e.g. `/epi-cohort`, `/epi-review`) still work on hosts that support them.

---

## Standard Minimal Project Layout

To keep studies readable and avoid file sprawl, new projects use minimal cohesive scripts organised into **4 dedicated directories** (honouring any existing repository layout if already established):

```text
<your-study>/
├── .agents/epi-profile.md   # Study profile & canonical glossary
├── cohort-spec.md           # Single-source design spec & Decision Log
├── inputs/                  # Read-only raw data extracts & versioned code lists
├── preprocessing/           # Cohort builder, ETL/cleaning & boundary tests (Python when Python+R)
├── analysis/                # Modelling & figure/diagram scripts (R for graphs when Python+R)
└── outputs/                 # Derived cohorts, tables, figures, diagrams & provenance
```

---

## What Each Skill Does

| Skill | Purpose | Example Prompts That Auto-Trigger It |
| --- | --- | --- |
| **`epi-setup`** | Creates, lists, switches, clones, or exports portable study profiles (`design`, `data_source`, `coding_jurisdiction`, `languages` / Python+R split, glossary, visual style, optional sensitive-data mode, and review preferences). | *"Set up epi-stack for my EHR study"*, *"Switch to the my-study profile"*, *"Turn on sensitive data mode"* |
| **`epi-mode`** | Orchestrates end-to-end workflows spanning 2+ distinct stages (e.g. cohort + modelling + figures), keeping your study profile, language split, and verification consistent across stages. | *"Define the new-user cohort, run the survival model, and make the publication figures"*, *"Reproduce the full analysis"* |
| **`epi-cohort`** | Builds or modifies study populations without silent bias. Reads your protocol/SAP first, grills unresolved branches (time zero, delayed entry, washout, code lists, competing exit reasons, exclusion order), writes a spec + Decision Log, tests synthetic boundary cases, and outputs declarative rules + a STROBE/RECORD attrition table. | *"Define a new-user cohort with 365-day washout"*, *"Design a target trial emulation"*, *"Add an age eligibility rule and update the attrition counts"* |
| **`epi-code`** | Writes, refactors, tests, optimises, and debugs R, Python, SQL, Stata, or SAS data-analysis scripts and ETL pipelines (defaulting to Python for wrangling when Python + R are both used). Enforces the 7-Rung Ladder, strict join/date/leading-zero/RNG guards, tiered testing, and 4-phase root-cause debugging. | *"Debug why my left_join duplicated rows"*, *"Refactor this Python/SQL cleaning pipeline"*, *"Write unit tests for my drug-era collapsing function"* |
| **`epi-analysis`** | Plans, implements, interprets, and reconciles statistical and epidemiological analyses (Table 1, regression, mixed models, Cox/Fine-Gray competing risks, propensity scores/IPTW/g-methods, prediction/ML with CV, MI, complex surveys, power/sample size, meta-analysis) with estimand-first specs, treatment-assignment positivity checks, and number reconciliation. | *"Fit a Fine-Gray competing risks model"*, *"Check IPTW covariate balance and ESS"*, *"Build a TRIPOD+AI clinical prediction model"* |
| **`epi-viz`** | Designs, codes, and visually inspects both **statistical figures** (defaulting to R `ggplot2` when Python + R are both used: KM/Aalen-Johansen CIF with risk tables, log-axis forest plots with CI arrows, Love plots, calibration & decision curves) and **editorial HTML/SVG schematics** (CONSORT/STROBE flow diagrams, causal DAGs, study-design timelines, data-linkage diagrams — zero Mermaid slop, strict orthogonal connector rules, ≤2 focal accents, complexity budget). | *"Plot a Kaplan-Meier curve with an aligned risk table"*, *"Make a publication-ready forest plot"*, *"Draw an editorial STROBE flowchart or causal DAG"* |
| **`epi-review`** | Read-only, evidence-only adversarial audit across four configurable lenses: `spec` (code vs spec conformance), `method` (epi/statistical bias & structural positivity), `data` (silent join/date/type/credential/disclosure bugs), and `bloat` (unneeded wrappers/packages/file sprawl). Runs locally or via host sub-agents / multi-model review when supported. | *"Review this cohort script for immortal time bias"*, *"Audit my pipeline for silent data bugs and bloat"*, *"Is this survival analysis script right?"* |

---

## Optional Sensitive Data Mode (Off by Default)

Sensitive Data Mode is **`off` by default** — analysts on public, synthetic, or cleared datasets face zero extra prompts.

Opt in during setup (*"turn on sensitive data mode"*) when working with confidential health, administrative, or institutional records:
- **`sensitive_mode`** controls **what the agent may access** (`off`, `ask-before-access` — asks Yes/No once per chat before touching data, outputs, or folders and reuses the answer for unchanged inputs — or `always-sensitive`).
- **`disclosure_rule`** controls **what outputs may show** (small-cell thresholds, rounding, secondary/complementary suppression, custodian rules).

When active, `references/sensitive-mode.md` loads on demand: user-named source scripts and user-designated aggregate summaries remain permitted, while raw records, schemas/metadata, broad directory listings, real-data execution, and individual-record plot overlays are blocked, closing the loop with a structured **Private Run Handoff**.

> **Important:** Sensitive Data Mode is an instruction-based soft safeguard. It does not enforce OS-level permissions and cannot guarantee zero disclosure risk.

---

## Managing Multiple Studies

Profiles live outside the skill repo in `~/.epi-stack/` and inherit downward (strictest `sensitive_mode` wins across layers; `protected_paths` merges as a union):

1. **Explicit study named in your prompt** → `~/.epi-stack/studies/<slug>.md`
2. **Project-local profile** → `<workspace>/.agents/epi-profile.md` *(start line 1 with `extends: <slug>` to inherit from a saved study and list only overrides + glossary)*
3. **Global user default** → `~/.epi-stack/user-profile.md`
4. **Shipped neutral fallback** → `references/default-profile.md` *(read-only)*

---

## Design Lineage & License

Distilled from the highest-leverage mechanisms of **pstack** (single router, on-demand principles, evidence-only adversarial review, *Explain the Number*), **Superpowers** (Verification Iron Law, spec-then-quality review, 4-phase debugging, tiered TDD), **Ponytail** (7-Rung Decision Ladder, anti-bloat audit, strict safety boundaries), **Matt Pocock's skills** (branch-by-branch grilling, single-source spec + Decision Log, Ubiquitous Language glossary, deep modules), and **Cathryn Lavery's `diagram-design`** (editorial SVG schematics, deletion test, complexity budget, 6 connector rules, focal-accent restraint, render-and-look taste gate, and shared-root multi-host manifests).

Licensed under [MIT](./LICENSE).
