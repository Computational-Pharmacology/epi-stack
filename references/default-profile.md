# Study Profile Template (Read-Only Default Fallback)

> Neutral shipped default — never edit this file directly for a study. Ask to "set up epi-stack" (or invoke `epi-setup`) to write your global default to `~/.epi-stack/user-profile.md`, named studies to `~/.epi-stack/studies/<slug>.md`, or project-local overrides to `<workspace>/.agents/epi-profile.md` (which may start with `extends: <slug>` and list only overrides + glossary). Missing or blank fields inherit from the next layer.

## Study Identity & Design

- **Study / Area of Study:** General Epidemiology, Biostatistics & Data Science
- **Statistical Analysis Plan (`sap_path`):** `unset` *(alias: `protocol_sap_path` — path to user-supplied SAP or project `sap.md`; sole reference point for definitions, analyses, outputs, and live user amendments)*
- **Study Design (`design`):** `unset` *(inferred from the SAP/question via [study-designs.md](./study-designs.md) unless pinned; options: `observational-cohort`, `case-report`, `case-series`, `qualitative-case-study`, `case-control`, `nested-case-control`, `case-cohort`, `cross-sectional`, `self-controlled-case-series`, `case-crossover`, `target-trial`, `clinical-prediction`, `descriptive-surveillance`, `environmental-spatial`, `rct-secondary`, `graph-network`, `custom`. Existing profiles may also use `sccs-case-crossover`)*
- **Data Source (`data_source`):** `unset` *(options: `registry`, `survey`, `ehr`, `claims-admin`, `trial`, `surveillance`, `spatial`, `omics`, `linked`, `network-graph`, `custom`; legacy `knowledge-graph` also supported)*
- **Coding Jurisdiction (`coding_jurisdiction`):** `unset` *(optional — e.g. `ICD-10-AM/ACHI/PBS/MBS`, `ICD-10-CM/NDC/RxNorm`, `SNOMED/dm+d`, `none`)*
- **Reporting Guideline (`reporting_guideline`):** `design-specific` *(use [study-designs.md](./study-designs.md) unless the SAP names a guideline, e.g. `STROBE`, `RECORD`, `TARGET`, `TRIPOD+AI`, `CONSORT`, `CARE`, `SRQR`, `STARD`, `PRISMA`)*
- **Spelling Locale (`locale`):** `match repo`

## Data Sensitivity & Disclosure

- **Sensitive Data Mode (`sensitive_mode`):** `off` *(opt-in via `epi-setup`; options: `off` [default], `ask-before-access`, `always-sensitive`)*
- **Protected Directories (`protected_paths`):** `none` *(list directories/mounts containing protected records when `sensitive_mode` is enabled)*
- **Disclosure Rule (`disclosure_rule`):** `threshold: none | rounding: none | secondary_suppression: no | custodian: unset` *(e.g. `threshold: <5 | secondary_suppression: yes` when custodian/sensitive rules apply)*

## Technical Stack & Project Layout

- **Primary Language(s) (`languages`):** `unset` *(e.g. `R`, `Python`, `Python + R`, `SQL`, `Stata`, `SAS`)*
- **Polyglot Split (`polyglot_split`):** When **both Python and R** are configured or present in the project, use **Python** (`polars` / `pandas` / `duckdb`) for data wrangling, ETL, and cohort/sample preprocessing (`preprocessing/`), and **R** (`ggplot2` + `cairo_pdf`/`svglite`) for statistical graphs and publication figures (`analysis/`), exchanging clean Parquet/CSV tables through `outputs/`. Single-language projects stay in their chosen language.
- **Pipeline / Runner:** Project's existing runner or minimal numbered scripts (`targets`, `Quarto`, `Snakemake`, `dbt`)
- **Environment Lock:** Respect existing `renv.lock`, `uv.lock`, `pyproject.toml`, or `conda` env.
- **Seed Convention:** Explicit integer seed documented per stochastic step; use parallel-safe RNG (`future.seed` / L'Ecuyer / `SeedSequence`) when parallelising.
- **Dedicated Project Directories (`project_layout`):** Keep new projects flat with minimal files, one live SAP (`sap.md`), and 4 dedicated directories (honour an existing repo's layout if already established):
  - `sap.md` — live Statistical Analysis Plan & Amendment / Decision Log (or pointer to the analyst's supplied SAP)
  - `inputs/` — read-only raw extracts & versioned code lists (never overwritten)
  - `preprocessing/` — cohort/sample/network definition, ETL/cleaning & boundary tests
  - `analysis/` — statistical modelling, weighting/matching, figure & diagram scripts
  - `outputs/` — derived datasets, tables, figures, editorial HTML/SVG diagrams & provenance logs

## Ubiquitous Language

> Use only terms observed or required in this design. Add design-specific identifiers such as matched set, subcohort membership, survey wave, or qualitative case. A case narrative or cross-section need not have follow-up or an exit date. Canonical study glossary — single source of truth across study specs, SQL/R/Python/Stata/SAS column names, models, tables, figures, and diagrams. Extend per study in `<workspace>/.agents/epi-profile.md` or `~/.epi-stack/studies/<slug>.md`.

| Canonical Term | Identifier | Type / Units | Allowed Values / Ref Level / Plot Colour | Operational Definition |
| --- | --- | --- | --- | --- |
| Person / Unit ID | `person_id` | string | unique key (add `episode_id`, `set_id`, `wave_id`, or `clone_arm`/`trial_id` if multi-row) | Unique subject identifier. |
| Index Date (Time Zero) | `index_date` | Date (`YYYY-MM-DD`) | non-missing | Date follow-up / prediction / sampling anchor starts per study design. |
| Lookback / Washout | `lookback_days` | integer (days) | pre-index only | Pre-index window for baseline covariates or washout exclusion. |
| Exposure / Strategy | `exposure_group` | factor / enum | set explicit ref level & fixed plot colour/order | Operational exposure, treatment arm, or predictor group. |
| Exit Date & Reason | `exit_date`, `exit_reason` | Date, enum | `{outcome, competing, admin_censor, ltfu, protocol_deviation}` | Earliest end-of-follow-up date and distinct reason (never conflate competing events with censoring). |

## Visualisation & Diagram House Style

- **Target Venue:** Peer-reviewed medical / epidemiology journal (print + digital accessible)
- **Data Plot Palette:** Okabe-Ito (categorical, colorblind-safe) / Viridis or Cividis (continuous) + redundant linetype/shape for greyscale
- **Editorial Schematic Tokens:** Light paper (`#FAFAFA`), neutral ink (`#1F2430`), muted secondary (`#5B6472`), hairline borders (`1px`), and **1–2 focal accent highlights max** (no drop shadows, no neon glow)
- **Typography & Export:** Sans-serif, >= 8 pt at print size; single-column ~85 mm, double-column ~175 mm; 300+ DPI PNG + embedded-font vector PDF/SVG (`cairo_pdf`/`svglite`, matplotlib `fonttype = 42`); self-contained static HTML + inline SVG for conceptual schematics.
- **Defaults:** Direct labels over distant legends; visible uncertainty bands/CIs matching reported tables; aligned risk tables under survival/CIF curves; no dual y-axes unless justified.

## Sub-Agent Orchestration & Adversarial Review Preferences

- **Orchestration Mode (`orchestration_mode`):** `auto` *(options: `auto` = engage `pstack-swarm`-style sub-agent orchestration automatically on SAP-driven, multi-step, or high-complexity tasks per [orchestration.md](./orchestration.md) using reusable `epi-worker` and `epi-verifier` agents; `manual` = run single-threaded unless explicitly requested)*
- **Worker Model Pool (`worker_models`):** `auto-medium` *(resolves harness- and subscription-appropriate medium-tier workers: Gemini 4 Hydrogen Medium, latest Claude Sonnet Medium, and/or latest Codex Luna Medium — verified live per host before pinning; set explicit slugs or `inherit` to override)*
- **Default Sub-Agent Mode (`subagent_mode`):** `economical` *(options: `economical` = harness medium-tier / same-model sub-agents with sequential fallback, or `multi-model` = distinct model families for execution vs verification when supported by the host)*
- **Review Model (`review_model`):** `unset` *(set only to a live model slug verified in the current host during `epi-setup`)*
- **Review Lenses (`review_lenses`):** `spec`, `method`, `data`, `bloat`

## Study-Specific Rules & Checks

> Populated by `epi-setup` from `design`, `data_source`, and `coding_jurisdiction`, plus custom investigator rules. Enforced automatically by `epi-cohort`, `epi-analysis`, `epi-viz`, and `epi-review`.

- None added yet (run `epi-setup` to tailor checks for your study).
