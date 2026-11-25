---
name: epi-analysis
description: >-
  Plan, implement, and reconcile epidemiological and statistical data-science analyses
  (descriptive, causal, survival/competing risks, clinical prediction, survey, meta-analysis)
  with estimand-first specs and number reconciliation. Use when invoked via /epi-analysis,
  routed by /epi-mode, or when an epi-profile.md is active; coordinates with
  statistical-analysis if installed.
---

# Epi Analysis (Estimand-First Modelling & Reconciliation)

Run [bootstrap.md](../../references/bootstrap.md), then read [principles.md](../../references/principles.md) (§1, §3, §4) and [output-contracts.md](../../references/output-contracts.md) (§1, §3, §5) if not already loaded this turn.

If a local `statistical-analysis` skill is installed, it remains authoritative on statistical method choices; this skill adds profile integration, structured specs, and output contracts.

## Phase 1: Lock the Estimand & Spec (Before Fitting)

Resolve and document via Contract §3, enforcing the active profile's `## Study-Specific Rules & Checks` and `## Ubiquitous Language` reference levels:
1. **Task Separation:** Classify explicitly as *descriptive*, *causal/associational*, or *clinical prediction*. Never use data-driven prediction variable selection for causal confounding control.
2. **Estimand & Intercurrent Events:** State target population, contrast, summary measure, time horizon, and — for treatment/intervention questions — the **ICH E9(R1)** intercurrent-event strategy (treatment policy / ITT, hypothetical / PP with IPCW, composite, while-on-treatment, principal stratum).
3. **Competing Risks by Estimand:** Choose **cause-specific Cox** (aetiological hazard) vs **Fine-Gray / Aalen-Johansen** (prognosis / cumulative incidence) according to the primary estimand — do NOT present them interchangeably as a mere "sensitivity analysis".
4. **Confounding vs. Time-Varying Feedback vs. Leakage:**
   - *Static causal models:* Justify covariates via DAG; avoid conditioning on mediators/colliders and avoid the **Table 2 Fallacy** (do not interpret confounder coefficients as total causal effects).
   - *Time-varying treatment-confounder feedback:* Standard regression adjustment is biased — use g-methods (MSM-IPW, g-formula, SNMM) and person-clustered/bootstrap SEs when cloning or weighting.
   - *Clinical prediction (TRIPOD+AI):* Perform imputation, scaling, feature selection, and tuning strictly **inside** resampling/CV folds; never label a random split external validation.
5. **Missing Data & Complex Survey Design:**
   - *Multiple imputation:* Pool estimates (and performance metrics) via **Rubin's rules**; set `m ≈ % incomplete`; for survival MI include both event indicator and Nelson-Aalen cumulative hazard; specify impute-then-transform vs passive imputation for splines/interactions; in prediction, impute inside CV folds and use missingness indicators only if deployment-consistent.
   - *Complex surveys:* Specify strata, PSU, weights, and FPC in a survey design object; run subgroup analyses via `subset()` on the design object, **never** by pre-filtering raw rows.
6. **Primary vs. Sensitivity Separation:** Keep prespecified primary models cleanly separated from sensitivity (e.g. E-values, weight truncation, alternative washouts, outcome misclassification) and exploratory checks.

## Phase 2: Fit & Check Epi-Specific Failure Modes

- Explicitly set factor reference levels from `## Ubiquitous Language` (never alphabetical defaults); model continuous predictors flexibly (splines) rather than arbitrary dichotomisation unless clinically mandated.
- Beyond standard model convergence, verify domain traps:
  - *Survival / competing risks:* PH assumption (Schoenfeld / time-varying), zero-length follow-up handling, person-time denominator parity.
  - *IPTW / matching:* Positivity/overlap, extreme weights & effective sample size (ESS), post-adjustment balance (SMD `< 0.10` as a heuristic **plus** variance ratios), weight truncation as sensitivity, robust/bootstrap SEs.
  - *Prediction:* Optimism-corrected discrimination, flexible calibration (intercept, slope, calibration curve; horizon-specific survival calibration accounting for censoring/competing risks), Brier score, and DCA over the clinically relevant threshold range.

## Phase 3: Explain the Number & Deliver

1. Reconcile `N_analytic` and event counts back to `N_cohort` (account for every dropped record).
2. Verify effect scale (log-odds vs OR, log-HR vs HR, marginal vs conditional predictions) and reference direction.
3. Run at least one independent sanity/hand check (e.g. crude 2×2 rate/ratio or synthetic known-effect recovery).
4. Deliver Contract §3, §5 (**Verification Evidence Block**), and — in sensitive mode — §5b (**Private Run Handoff**).
