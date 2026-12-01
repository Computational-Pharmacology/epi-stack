# Study Profile Template (Read-Only Default Fallback)

> Neutral shipped default — never edit this file directly for a study. Ask to "set up epi-stack" (or invoke `epi-setup`) to write your global default to `~/.epi-stack/user-profile.md`, named studies to `~/.epi-stack/studies/<slug>.md`, or project-local overrides to `<workspace>/.agents/epi-profile.md` (which may start with `extends: <slug>` and list only overrides + glossary). Missing or blank fields inherit from the next layer.

## Study Identity & Design

- **Study / Area of Study:** General Epidemiology & Clinical Data Science
- **Study Design (`design`):** `observational-cohort` *(options: `observational-cohort`, `target-trial`, `clinical-prediction`, `case-control`, `sccs-case-crossover`, `descriptive-surveillance`, `environmental-spatial`, `rct-secondary`, `custom`)*
- **Data Source (`data_source`):** `ehr` *(options: `ehr`, `claims-admin`, `registry`, `trial`, `survey`, `omics`, `linked`, `custom`)*
- **Coding Jurisdiction (`coding_jurisdiction`):** `unset` *(examples: `ICD-10-AM/ACHI/PBS/MBS`, `ICD-10-CM/NDC/RxNorm`, `SNOMED/dm+d`, `none`)*
- **Reporting Guideline (`reporting_guideline`):** `STROBE` *(free text — examples: `STROBE`, `RECORD`, `RECORD-PE`, `TARGET`, `TRIPOD+AI`, `CONSORT`, `STROBE-ID`, `STARD`, `PRISMA`)*
- **Protocol / SAP Path (`protocol_sap_path`):** `unset`
- **Spelling Locale (`locale`):** `match repo`

## Data Sensitivity & Disclosure

- **Sensitive Data Mode (`sensitive_mode`):** `off` *(opt-in via `epi-setup`; options: `off` [default], `ask-before-access`, `always-sensitive`)*
- **Protected Directories (`protected_paths`):** `none` *(list directories/mounts containing protected records when `sensitive_mode` is enabled)*
- **Disclosure Rule (`disclosure_rule`):** `threshold: none | rounding: none | secondary_suppression: no | custodian: unset` *(e.g. `threshold: <5 | secondary_suppression: yes` when custodian/sensitive rules apply)*

## Technical Stack & Project Layout

- **Primary Language(s) (`languages`):** `unset` *(e.g. `R`, `Python`, `Python + R`, `SQL`, `Stata`, `SAS`)*
- **Polyglot Split (`polyglot_split`):** When **both Python and R** are configured or present in the project, use **Python** (`polars` / `pandas` / `duckdb`) for data wrangling, ETL, and cohort preprocessing (`preprocessing/`), and **R** (`ggplot2` + `cairo_pdf`/`svglite`) for statistical graphs and publication figures (`analysis/`), exchanging clean Parquet/CSV tables through `outputs/`. Single-language projects stay in their chosen language.
- **Pipeline / Runner:** Project's existing runner or minimal numbered scripts (`targets`, `Quarto`, `Snakemake`, `dbt`)
- **Environment Lock:** Respect existing `renv.lock`, `uv.lock`, `pyproject.toml`, or `conda` env.
- **Seed Convention:** Explicit integer seed documented per stochastic step; use parallel-safe RNG (`future.seed` / L'Ecuyer / `SeedSequence`) when parallelising.
- **Dedicated Project Directories (`project_layout`):** Keep new projects flat with minimal files and 4 dedicated directories (honour an existing repo's layout if already established):
  - `inputs/` — read-only raw extracts & versioned code lists (never overwritten)
  - `preprocessing/` — cohort definition, ETL/cleaning & boundary tests
  - `analysis/` — statistical modelling, weighting/matching, figure & diagram scripts
  - `outputs/` — derived cohorts, tables, figures, editorial HTML/SVG diagrams & provenance logs

## Ubiquitous Language

> Canonical study glossary — single source of truth across cohort specs, SQL/R/Python/Stata/SAS column names, models, tables, figures, and diagrams. Extend per study in `<workspace>/.agents/epi-profile.md` or `studies/<slug>.md`.

| Canonical Term | Identifier | Type / Units | Allowed Values / Ref Level / Plot Colour | Operational Definition |
| --- | --- | --- | --- | --- |
| Person / Unit ID | `person_id` | string | unique key (add `episode_id` or `clone_arm`/`trial_id` if multi-row) | Unique subject identifier. |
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

## Sub-Agent & Adversarial Review Preferences

- **Default Sub-Agent Mode (`subagent_mode`):** `economical` *(options: `economical` = same-model sub-agents or sequential fallback, or `multi-model` = cross-model delegation when supported by the host)*
- **Review Model (`review_model`):** `unset` *(set only to a live model slug verified in the current host during `epi-setup`)*
- **Review Lenses (`review_lenses`):** `spec`, `method`, `data`, `bloat`

## Study-Specific Rules & Checks

> Populated by `epi-setup` from `design`, `data_source`, and `coding_jurisdiction`, plus custom investigator rules. Enforced automatically by `epi-cohort`, `epi-analysis`, `epi-viz`, and `epi-review`.

- None added yet (run `epi-setup` to tailor checks for your study).
