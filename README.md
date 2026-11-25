# Epi Stack (`epi-stack`)

A standalone, plug-and-play Antigravity skill set for **data analysts, epidemiologists, and biostatisticians**.

It brings software-engineering discipline and epidemiological rigour to day-to-day analytics with minimal context bloat and consistent, auditable outputs (cohort specs, STROBE/RECORD attrition tables, reconciled model numbers, and visually inspected figures).

---

## Quick Start (3 Steps)

### 1. Install
Clone directly into your Antigravity plugins folder:

```bash
# macOS / Linux / Git Bash
git clone https://github.com/Computational-Pharmacology/epi-stack.git ~/.gemini/config/plugins/epi-stack
```

```powershell
# Windows PowerShell
git clone https://github.com/Computational-Pharmacology/epi-stack.git "$HOME\.gemini\config\plugins\epi-stack"
```

Antigravity auto-discovers the plugin on your next turn (if it does not appear, enable it via `/plugin`). Update later with `git -C "$HOME\.gemini\config\plugins\epi-stack" pull` — your personal study profiles live outside the plugin folder and are never overwritten.

### 2. Optional: Customise for Your Study
Works out of the box with neutral defaults (`references/default-profile.md`). To set your study design, data source, coding system, variable glossary, plot style, or optional sensitive-data mode, just ask:

> *"Set up epi-stack for my study"*

---

## Standard Minimal Project Layout

To keep studies readable and avoid file sprawl, `epi-stack` keeps new projects flat with minimal cohesive scripts organised into **4 dedicated directories** (while respecting any existing repository layout):

```text
<your-study>/
├── .agents/epi-profile.md   # Study profile & canonical glossary
├── cohort-spec.md           # Single-source design spec & Decision Log
├── inputs/                  # Read-only raw data extracts & versioned code lists
├── preprocessing/           # Cohort builder, ETL/cleaning & boundary tests
├── analysis/                # Modelling, IPTW/matching & figure scripts
└── outputs/                 # Derived cohorts, tables, figures & provenance
```

### 3. Just Ask Naturally (How Auto-Triggering Works)
You do **not** need to memorise slash commands. Antigravity matches your prompt against each skill's description automatically:
- **Single-stage tasks** (defining a cohort, debugging a join, fitting a model, making a plot, auditing a script) activate the matching specialist directly.
- **Multi-stage tasks** spanning two or more stages (e.g. *"build the cohort, fit the Cox model, and plot KM curves"*) activate **`epi-mode`** to orchestrate them together.
- **Slash commands** (e.g. `/epi-cohort`, `/epi-review`) still work whenever you want to force a specific skill.

---

## What Each Skill Does

| Skill | Purpose | Example Prompts That Auto-Trigger It |
| --- | --- | --- |
| **`epi-setup`** | Creates, lists, switches, clones, or exports portable study profiles (`design`, `data_source`, `coding_jurisdiction`, glossary, plot style, optional sensitive-data mode, and review model). | *"Set up epi-stack for my EHR study"*, *"Switch to the my-study profile"*, *"Turn on sensitive data mode"* |
| **`epi-mode`** | Orchestrates end-to-end workflows spanning 2+ distinct stages (e.g. cohort + modelling + figures), keeping your study profile and verification consistent across stages. | *"Define the new-user cohort, run the survival model, and make the publication figures"*, *"Reproduce the full analysis"* |
| **`epi-cohort`** | Builds or modifies study populations without silent bias. Reads your protocol/SAP first, grills unresolved branches (time zero, delayed entry, washout, code lists, competing exit reasons, exclusion order), writes a spec + Decision Log, tests synthetic boundary cases, and outputs declarative rules + a STROBE/RECORD attrition table. | *"Define a new-user cohort with 365-day washout"*, *"Design a target trial emulation"*, *"Add an age eligibility rule and update the attrition counts"* |
| **`epi-code`** | Writes, refactors, tests, optimises, and debugs R, Python, SQL, Stata, or SAS data-analysis scripts and ETL pipelines. Enforces minimal wrappers/dependencies (7-Rung Ladder), strict join/date/leading-zero/RNG guards, tiered testing, and 4-phase root-cause debugging. | *"Debug why my left_join duplicated rows"*, *"Refactor this R/Python/SQL cleaning pipeline"*, *"Write unit tests for my drug-era collapsing function"* |
| **`epi-analysis`** | Plans, implements, interprets, and reconciles statistical and epidemiological analyses (Table 1, regression, mixed models, Cox/Fine-Gray competing risks, propensity scores/IPTW/g-methods, prediction/ML with CV, MI, complex surveys, power/sample size, meta-analysis) with estimand-first specs and number reconciliation. | *"Fit a Fine-Gray competing risks model"*, *"Check IPTW covariate balance and ESS"*, *"Build a TRIPOD+AI clinical prediction model"* |
| **`epi-viz`** | Designs, codes, and inspects data visualisations (KM/Aalen-Johansen CIF curves with risk tables, log-axis forest plots with CI arrows, Love plots, calibration & decision curves, CONSORT/STROBE flow diagrams). Locks study colours/order from your glossary and visually checks rendered outputs for clipping, overlap, and number parity. | *"Plot a Kaplan-Meier curve with an aligned risk table"*, *"Make a publication-ready forest plot"*, *"Draw the CONSORT diagram from my attrition table"* |
| **`epi-review`** | Read-only, evidence-only adversarial audit across four configurable lenses: `spec` (code vs spec conformance), `method` (epi/statistical bias), `data` (silent join/date/type/credential/disclosure bugs), and `bloat` (unneeded wrappers/packages). Runs locally or with a verified second model via Antigravity `swarm`. | *"Review this cohort script for immortal time bias"*, *"Audit my pipeline for silent data bugs and bloat"*, *"Is this survival analysis script right?"* |

---

## Optional Sensitive Data Mode (Off by Default)

Sensitive Data Mode is **`off` by default** — analysts on public, synthetic, or cleared datasets face zero extra prompts.

Opt in during setup (*"turn on sensitive data mode"* or `/epi-setup`) when working with confidential health, administrative, or institutional records:
- **`sensitive_mode`** controls **what the agent may access** (`off`, `ask-before-access` — asks Yes/No once per chat before touching data, outputs, or folders and reuses the answer for unchanged inputs — or `always-sensitive`).
- **`disclosure_rule`** controls **what outputs may show** (small-cell thresholds, rounding, secondary/complementary suppression, custodian rules).

When active, `epi-stack` loads [references/sensitive-mode.md](./references/sensitive-mode.md) on demand:
- **Permitted:** Reading/editing user-named source scripts (no synthetic copy required for code-only edits) and interpreting user-designated aggregate/model summaries.
- **Blocked:** Reading raw records, schemas, or metadata; listing protected directories broadly; executing/sourcing/knitting scripts against protected data; plotting individual-record rugs/jitter/strips.
- **Private Run Handoff:** Hands back the exact local command, expected invariants, and safe aggregate summary lines to paste back for reconciliation.

> **Important:** Sensitive Data Mode is an instruction-based soft safeguard. It does not enforce OS-level permissions and cannot guarantee zero disclosure risk.

---

## Managing Multiple Studies

Profiles live outside the plugin folder (`~/.gemini/config/epi-stack/`) and inherit downward (strictest `sensitive_mode` wins across the chain; `protected_paths` merges as a union):

1. **Explicit study named in your prompt** → `~/.gemini/config/epi-stack/studies/<slug>.md`
2. **Project-local profile** → `<workspace>/.agents/epi-profile.md` *(start line 1 with `extends: <slug>` to inherit from a saved study and list only overrides + study glossary)*
3. **Global user default** → `~/.gemini/config/epi-stack/user-profile.md`
4. **Shipped neutral fallback** → `references/default-profile.md` *(read-only)*

---

## Design Lineage & License

Distilled from the highest-leverage mechanisms of **pstack** (single router, on-demand principles, evidence-only adversarial review, *Explain the Number*), **Superpowers** (Verification Iron Law, spec-then-quality review, 4-phase debugging, tiered TDD), **Ponytail** (7-Rung Decision Ladder, anti-bloat audit, strict safety boundaries), and **Matt Pocock's skills** (branch-by-branch grilling, single-source spec + Decision Log, Ubiquitous Language glossary, deep modules).

Licensed under [MIT](./LICENSE).
