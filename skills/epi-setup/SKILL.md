---
name: epi-setup
description: >-
  Configure, switch, clone, or export study profiles for epi-stack for any public health,
  epidemiology, biostatistics, or data-analysis project: Statistical Analysis Plan (SAP)
  path, study design (surveillance, surveys, cohorts, case-control, quasi-experimental
  ITS/DiD, spatial, self-controlled, target trial, prediction, case studies, graph/network),
  data source, optional coding system, language stack (R, Python, or Python+R split),
  variable glossary with reference levels and plot colours, orchestration/review models,
  and optional sensitive-data mode. Automatically activate when the user asks to configure
  epi-stack for a study/project, switch or manage study profiles, define a study glossary,
  or enable/disable sensitive data mode.
---

# Epi Setup (Plug-and-Play Study Customiser)

Create, switch, or update portable study profiles outside the skill repository (`~/.epi-stack/` or `<workspace>/.agents/epi-profile.md`) so updates never overwrite user studies and `references/default-profile.md` stays neutral.

## Step 1: Resolve Mode & Safety Check

First check if the user asked for a study-management action:
- **`list`**: List `~/.epi-stack/user-profile.md`, all `~/.epi-stack/studies/*.md`, and `<workspace>/.agents/epi-profile.md` (if a workspace is active), showing each profile's `design`, `data_source`, `languages`, `sensitive_mode`, and `extends`. Stop after listing.
- **`use <slug>`**: Verify `~/.epi-stack/studies/<slug>.md` exists (if missing, offer `clone` or interactive setup). Write `<workspace>/.agents/epi-profile.md` starting with `extends: <slug>` (preserving any existing workspace glossary/overrides).
- **`clone <slug> <new>`**: Copy `~/.epi-stack/studies/<slug>.md` to `~/.epi-stack/studies/<new>.md` and open for edits.
- **`export`**: Copy the resolved study profile (excluding personal paths/model pins) to `<workspace>/.agents/epi-profile.md` for co-authors.
- **`quick`**: Run the safety check below first (honouring `ask-before-access` if already set). Inspect top-level filenames only (never file contents) to infer language/runner markers (if both Python and R markers are present, set `languages: Python + R` with Python for wrangling/preprocessing and R for charts and statistical figures), and write `<workspace>/.agents/epi-profile.md` with no further setup questions.

**Safety check before listing workspace filenames:** Run [bootstrap.md](../../references/bootstrap.md) §2. If `sensitive_mode` is active (or the user mentions confidential/protected records), do NOT enumerate a mixed or protected project root; inspect only a user-named code-only directory or ask the user for their stack directly.

## Step 2: Two-Round Setup Interview (Interactive Mode)

Use the host's structured question tool (or concise numbered plain-text questions) for discrete choices and brief follow-ups for study specifics. Default `subagent_mode` silently to `economical` unless the user asks to configure multi-model review (if they do, list live models supported by the current host *after* they request it and never write an unverified model slug).

**Round 1 — Scope, Orthogonal Design Knobs & Optional Safeguards:**
1. **Profile destination:**
   - Workspace study profile (`<workspace>/.agents/epi-profile.md` — recommended for a project/paper; optionally `extends: <slug>`)
   - Named reusable study profile (`~/.epi-stack/studies/<slug>.md`)
   - Global user default (`~/.epi-stack/user-profile.md`)
2. **Study Design (`design`):** `observational-cohort`, `case-report`, `case-series`, `qualitative-case-study`, `case-control`, `nested-case-control`, `case-cohort`, `cross-sectional`, `self-controlled-case-series`, `case-crossover`, `target-trial`, `clinical-prediction`, `descriptive-surveillance`, `quasi-experimental`, `environmental-spatial`, `rct-secondary`, `graph-network`, `custom`. Read the matching entry in [study-designs.md](../../references/study-designs.md) for sampling, variants, and reporting. Existing `sccs-case-crossover` profiles remain valid.
3. **Data Source (`data_source`):** `registry` | `survey` | `surveillance` | `census-population` | `spatial` | `ehr` | `claims-admin` | `trial` | `omics` | `linked` | `network-graph` | `custom` *(legacy `knowledge-graph` also supported)*
4. **Optional Sensitive Data Mode (`sensitive_mode`):**
   - `off` *(Recommended default for public, synthetic, or already-cleared data — zero gate prompts)*
   - `ask-before-access` *(Opt-in: asks Yes/No once per chat before touching data, outputs, or folders)*
   - `always-sensitive` *(Opt-in: enforces `references/sensitive-mode.md` automatically on every data task)*

**Round 2 — SAP, Languages, Optional Coding System, Safeguard Details, Glossary & Visual Style:**
- Confirm `sap_path` (path to existing Statistical Analysis Plan or default `sap.md`), `languages` (`R`, `Python`, **`Python + R` [Python for wrangling/ETL, R for charts and statistical figures]**, `SQL`, `Stata`, `SAS`), optional `coding_jurisdiction` (`none`, `ICD-10/ICD-11`, `FIPS/SA2/LSOA/postcode`, or clinical coding systems if applicable), `reporting_guideline` (`design-specific` by default, or explicit e.g. `STROBE`, `RECORD`, `TARGET`, `TRIPOD+AI`, `CONSORT`, `CARE`, `SRQR`), and `locale`.
- If `sensitive_mode` is `ask-before-access` or `always-sensitive` (or a custodian rule applies), capture `protected_paths` and `disclosure_rule` (threshold, rounding, secondary suppression, custodian).
- Capture key `## Ubiquitous Language` entries (identifier, type/units, ref level/plot colour, operational definition) and target journal/diagram house style.

## Step 3: Write Profile, Dedicated Directories & Auto-Populated Checks

Copy the exact headings of [default-profile.md](../../references/default-profile.md) (for a workspace profile with `extends: <slug>`, include only overridden headings plus the study glossary). For a new workspace project (when not in sensitive mode on an existing mixed folder), pre-organise the 4 dedicated directories (`inputs/`, `preprocessing/`, `analysis/`, `outputs/`) unless the repo already has an established layout. Populate `## Study-Specific Rules & Checks` with the unit, sampling, timing, denominator or evidence base, checks, and reporting guidance from the selected [study-designs.md](../../references/study-designs.md) entry (recording variants together, e.g. retrospective, open, new-user cohort), plus any applicable rows below:

| Knob Value | Mandatory Checks Added to `## Study-Specific Rules & Checks` |
| --- | --- |
| `target-trial` | 8-row TARGET/TTE protocol table; clone-censor-weight / IPCW for per-protocol censoring; person-level SE clustering; immortal-time audit. |
| `clinical-prediction` | TRIPOD+AI leakage audit (imputation/scaling/selection inside CV folds); flexible calibration curve + CITL/slope (survival calibration at horizon); DCA over clinical threshold range; never label random split external validation. |
| `descriptive-surveillance` / `surveillance` | Align numerators & census/ERP denominators across geography, period, and age/sex strata; direct (WHO/ERP standard, Fay–Feuer CIs) or indirect (SMR/SIR, exact/Byar CIs) age standardisation; reporting-delay / right-truncation check; epi-curve onset vs report date; test-negative caveats for VE. |
| `quasi-experimental` | ITS: pre/post level & slope, seasonality, autocorrelation (Newey–West/ARIMA/GLS), concurrent shocks, control series. DiD: parallel-trends check, cluster-robust SEs, and heterogeneity-robust estimators (Callaway–Sant'Anna / Sun–Abraham) under staggered rollout. |
| `environmental-spatial` / `spatial` | Exposure-lag structure (DLNM); spatial autocorrelation (Moran's I / CAR / BYM2); seasonality/temperature adjustment; leading-zero geographic IDs as strings; ecological fallacy & MAUP boundaries; rate-normalised maps only. |
| `registry` / `census-population` | Verify population coverage, registration completeness, denominator vintage (ERP/census year), and geographic boundary concordance across years. |
| `rct-secondary` / `trial` | Randomisation preservation; ICH E9(R1) ITT vs PP estimand; post-randomisation conditioning guard. |
| `ehr` / `claims-admin` / `linked` | An absent record can reflect incomplete capture. When studying medications identify what each record captures (order, dispensing, administration) and its observation window. Label estimates from prescribing-only EHRs as recorded prescribing. For dispensing data specify supply source and validate any duration assumptions. For linked data retain event types and linkage coverage. Check registration, inpatient capture, and truncation where relevant. |
| `survey` | Identify probability or convenience sampling. For probability samples use supplied weights, strata, and PSUs, with finite-population corrections when appropriate; use survey-domain `subset()` for subgroups and flag high-RSE estimates. |
| `omics` | Multiple-testing control (FDR/Bonferroni); population stratification / batch-effect checks; MR instrument assumptions if causal. |
| `graph-network` / `network-graph` | Canonical string entity IDs; zero orphan edges; explicit multi-edge/self-loop and temporal validity rules; training-graph-only embeddings/features and inverse-edge fold alignment in link prediction; hub-normalised bipartite projections. |
| `ICD-10-AM/ACHI/PBS/MBS` | Preserve leading zeros; track ICD-10-AM/ACHI edition & PBS item-code changes; check under-co-payment capture from 1 April 2012 and inpatient/private coverage for the extract. For PBS supply assumptions check applicable item/schedule metadata and effective dates. Quantity and authorised repeats alone do not define days supplied. |
| `ICD-10-CM/NDC/RxNorm` | Preserve leading zeros in NDC/ICD-9 (`"038"`); guard Oct-2015 ICD-9→10 transition; verify days-supply & negative/zero fills in claims. |
| `SNOMED/dm+d` | Track SNOMED CT release/refset version and inactive concepts; map dm+d VMP/AMP/VTM hierarchy consistently across primary/secondary care. |

## Step 4: Verify & Hand Back

Read back the written profile to confirm valid headings, no unverified model slugs, and intact `references/default-profile.md`. Report the profile path, active inheritance chain, `languages` / polyglot split, `sensitive_mode` status, project directories (if scaffolded), and how to switch studies (`use <slug>`).
