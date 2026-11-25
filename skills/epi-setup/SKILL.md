---
name: epi-setup
description: >-
  Configure and manage portable study profiles for epi-stack (design, data source, coding
  jurisdiction, reporting guideline, glossary, visual style, disclosure rules, and review
  models). Use for /epi-setup, onboarding a new study, or switching between study profiles.
---

# Epi Setup (Plug-and-Play Study Customiser)

Create, switch, or update portable study profiles outside the plugin directory (`~/.gemini/config/epi-stack/` or `<workspace>/.agents/epi-profile.md`) so plugin updates never overwrite user studies and `profiles/default-profile.md` stays neutral.

## Step 1: Resolve Mode & Safety Gate

First check if the user passed a study-management subcommand:
- **`list`**: List `~/.gemini/config/epi-stack/user-profile.md`, all `~/.gemini/config/epi-stack/studies/*.md`, and `<workspace>/.agents/epi-profile.md` (if a workspace is active), showing each profile's `design`, `data_source`, and `extends`. Stop after listing.
- **`use <slug>`**: Write `<workspace>/.agents/epi-profile.md` starting with `extends: <slug>` (preserving any existing workspace glossary/overrides).
- **`clone <slug> <new>`**: Copy `~/.gemini/config/epi-stack/studies/<slug>.md` to `studies/<new>.md` and open for edits.
- **`export`**: Copy the resolved study profile (excluding personal paths/model pins) to `<workspace>/.agents/epi-profile.md` for co-authors.
- **`quick`**: After resolving sensitivity below, infer language/runner markers from user-permitted top-level workspace files and write `<workspace>/.agents/epi-profile.md` with zero extra questions.

**Before listing any workspace directory:** run the Data Sensitivity Gate in [bootstrap.md](../../references/bootstrap.md) §2. In sensitive mode, do NOT enumerate a mixed or protected project root; inspect only a user-named code-only directory or ask the user for their stack directly.

If configuring multi-model adversarial review, call `swarm(action="models", all=true)` to list live entitled Antigravity slugs. Never write an unverified model slug.

## Step 2: Two-Round Setup Interview (Interactive Mode)

Use `ask_question` for discrete choices and brief follow-ups for study specifics.

**Round 1 — Scope, Orthogonal Design Knobs & Governance:**
1. **Profile destination:**
   - Workspace study profile (`<workspace>/.agents/epi-profile.md` — recommended for a project/paper; optionally `extends: <slug>`)
   - Named reusable study profile (`~/.gemini/config/epi-stack/studies/<slug>.md`)
   - Global user default (`~/.gemini/config/epi-stack/user-profile.md`)
2. **Study Design (`design`):** `observational-cohort` | `target-trial` | `clinical-prediction` | `case-control` | `sccs-case-crossover` | `descriptive-surveillance` | `environmental-spatial` | `rct-secondary` | `custom`
3. **Data Source (`data_source`):** `ehr` | `claims-admin` | `registry` | `trial` | `survey` | `omics` | `linked` | `custom`
4. **Sensitivity & Review Mode:**
   - Sensitivity default: `ask-before-access` (Recommended) or `always-sensitive` (`public-non-sensitive` offered **only** for a workspace profile scoped to named public inputs).
   - Sub-agent review mode: `economical` (`invoke_subagent`, `Model: "inherit"`) or `multi-model` (`swarm` with a verified slug from Step 1).

**Round 2 — Jurisdiction, Stack, Glossary & Visual Style:**
- Confirm `coding_jurisdiction`, `reporting_guideline` (free text, e.g. `STROBE`, `RECORD-PE`, `TARGET`, `TRIPOD+AI`, `CONSORT`), `protocol_sap_path`, `disclosure_rule`, `locale`, and language/runner stack.
- Capture key **Ubiquitous Language** entries (identifier, type/units, ref level/plot colour, operational definition) and target journal house style.

## Step 3: Write Profile with Auto-Populated Study-Specific Rules

Copy the exact headings of [default-profile.md](../../profiles/default-profile.md) (for a workspace profile with `extends: <slug>`, include only overridden headings plus the study glossary) and populate `## Study-Specific Rules & Checks` from the selected orthogonal knobs:

| Knob Value | Mandatory Checks Added to `## Study-Specific Rules & Checks` |
| --- | --- |
| `target-trial` | 8-row TARGET/TTE protocol table; clone-censor-weight / IPCW for per-protocol censoring; person-level SE clustering; immortal-time audit. |
| `clinical-prediction` | TRIPOD+AI leakage audit (imputation/scaling/selection inside CV folds); flexible calibration curve + CITL/slope (survival calibration at horizon); DCA over clinical threshold range; never label random split external validation. |
| `case-control` / `sccs-case-crossover` | Risk-set / incidence-density sampling check (or within-person control window & event-dependent exposure assumption for SCCS). |
| `descriptive-surveillance` | Age-standardisation reference population; exact Poisson/binomial CIs; reporting-delay / right-truncation check; test-negative design caveats for VE. |
| `environmental-spatial` | Exposure-lag structure (DLNM); spatial autocorrelation; seasonality/temperature adjustment; ecological fallacy boundary. |
| `rct-secondary` | Randomisation preservation; ICH E9(R1) ITT vs PP estimand; post-randomisation conditioning guard. |
| `ehr` / `claims-admin` / `linked` | Absence of record ≠ absence of disease; EHR registration/activity lookback proxy; dispensing duration estimation (e.g. PRE2DUP/WTD where days-supply absent); admitted episodes vs hospital stays; linkage lag/right truncation. |
| `survey` | Strata/PSU/FPC design-based variance; subsetting via survey design object (never pre-filtering rows). |
| `omics` | Multiple-testing control (FDR/Bonferroni); population stratification / batch-effect checks; MR instrument assumptions if causal. |
| `ICD-10-AM/ACHI/PBS/MBS` | Preserve leading zeros; track ICD-10-AM/ACHI edition & PBS item-code changes; note PBS pre-Apr-2012 under-co-payment & inpatient/private gaps. |

## Step 4: Verify & Hand Back

Read back the written profile to confirm valid headings, no unverified model slugs, and intact `profiles/default-profile.md`. Report the clickable `file://` link, active inheritance chain, sensitivity/disclosure settings, and how to switch studies with `/epi-setup use <slug>`.
