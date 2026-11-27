---
name: epi-analysis
description: >-
  Plan, implement, interpret, and reconcile statistical and epidemiological analyses:
  case narratives or series, qualitative case evidence, cross-sectional prevalence, matched
  case-control and case-cohort analyses, Table 1, rates and standardisation, regression
  (linear, logistic, Poisson/negative binomial), mixed/repeated-measures models, survival
  (Cox) and competing risks (Fine-Gray, cause-specific), causal inference (propensity
  scores, IPTW, matching, g-methods, DAGs), clinical prediction and machine-learning models
  (tidymodels/scikit-learn; discrimination, calibration), multiple imputation, complex
  surveys, sample size/power, and meta-analysis. Automatically activate for statistical
  modelling, causal inference, prediction, interpreting model output, or reconciling
  numerical results.
---

# Epi Analysis (Estimand-First Modelling & Reconciliation)

Run [bootstrap.md](../../references/bootstrap.md), then read [principles.md](../../references/principles.md) (§1, §2, §3, §4) and [output-contracts.md](../../references/output-contracts.md) (§1, §3, §5) if not already loaded this turn.

## Phase 1: Lock the Estimand & Spec (Before Fitting)

Use the applicable entry in [study-designs.md](../../references/study-designs.md) to match the summary, estimator, denominator, and uncertainty to the sampling design. For a clinical narrative or qualitative case study, synthesise the timeline or evidence and its limitations. Use numerators with assessed denominators for a descriptive case series. Complete only applicable modelling steps.

Resolve and document via Contract §3, enforcing the active profile's `## Study-Specific Rules & Checks` and `## Ubiquitous Language` reference levels:
1. **Task Separation:** Classify explicitly as *descriptive*, *causal/associational*, *clinical prediction*, *sample size/power*, or *meta-analysis*. Never use data-driven prediction variable selection for causal confounding control.
2. **Estimand & Intercurrent Events:** State target population, contrast, summary measure, time horizon, and — for treatment/intervention questions — the **ICH E9(R1)** intercurrent-event strategy (treatment policy / ITT, hypothetical / PP with IPCW, composite, while-on-treatment, principal stratum).
3. **Formula & Structure Discipline:**
   - Keep grouping variables distinct from predictors (if fitting separate models by subgroup/intervention, do not also include that variable in the formula); do not add every available covariate or expand model count without a methodological reason.
   - Distinguish a participant random effect from adjustment for measured baseline characteristics; preserve ordered categories and repeated-measure structure.
4. **Competing Risks by Estimand:** Choose **cause-specific Cox** (aetiological hazard) vs **Fine-Gray / Aalen-Johansen** (prognosis / cumulative incidence) according to the primary estimand — do NOT treat them as interchangeable sensitivity variants.
5. **Confounding vs. Time-Varying Feedback vs. Leakage:**
   - *Static causal models:* Justify covariates via DAG; avoid conditioning on mediators/colliders and avoid the **Table 2 Fallacy** (do not interpret confounder coefficients as total causal effects).
   - *Time-varying treatment-confounder feedback:* Standard regression adjustment is biased — use g-methods (MSM-IPW, g-formula, SNMM) and person-clustered/bootstrap SEs when cloning or weighting.
   - *Clinical prediction (TRIPOD+AI):* Perform imputation, scaling, feature selection, and tuning strictly **inside** resampling/CV folds; never label a random split external validation.
6. **Missing Data, Complex Surveys, Power & Meta-Analysis:**
   - *Multiple imputation:* Pool estimates (and performance metrics) via **Rubin's rules**; set `m ≈ % incomplete`; for survival MI include both event indicator and Nelson-Aalen cumulative hazard; specify impute-then-transform vs passive imputation for splines/interactions; in prediction, impute inside CV folds and use missingness indicators only if deployment-consistent.
   - *Complex surveys:* For probability samples specify design weights, strata, PSU or replicate weights, and finite-population corrections where appropriate; run subgroup analyses via `subset()` on the design object, **never** by pre-filtering raw rows.
   - *Sample size / power:* State effect-size source, alpha/power, attrition/clustering inflation, and events-per-parameter (`pmsampsize` for prediction models).
   - *Meta-analysis:* Verify effect scale, SE derivation, study independence, direction, estimator, and interval method; investigate extreme results rather than silently swapping the planned estimator.
7. **Primary vs. Sensitivity Separation:** Keep prespecified primary models cleanly separated from sensitivity (e.g. E-values, weight truncation, alternative washouts, outcome misclassification) and exploratory checks. Never shop cut-offs or estimators for significance.

## Phase 2: Fit & Check Domain Failure Modes

- Check current package/method documentation before asserting function arguments or method defaults (e.g. `finegray`, `WeightIt`, `mice`, `survival`, `tidymodels`, `statsmodels`).
- Explicitly set factor reference levels from `## Ubiquitous Language` (never alphabetical defaults); model continuous predictors flexibly (splines) rather than arbitrary dichotomisation unless clinically mandated.
- Beyond standard convergence checks, verify domain traps:
  - *Survival / competing risks:* PH assumption (Schoenfeld / time-varying), zero-length follow-up handling, person-time denominator parity.
  - *IPTW / matching:* Audit the **actual treatment-assignment mechanism** (e.g., diagnosis-to-index gap, line of therapy, or clinical severity) so dropping an instrumental proxy does not hide a deterministic pathway; verify positivity/overlap, extreme weights & effective sample size (ESS), post-adjustment balance across all modelled levels (SMD `< 0.10` as a heuristic **plus** variance ratios), weight truncation as sensitivity, and robust/bootstrap SEs.
  - *Prediction:* Optimism-corrected discrimination, flexible calibration (intercept, slope, calibration curve; horizon-specific survival calibration accounting for censoring/competing risks), Brier score, and DCA over the clinically relevant threshold range.

## Phase 3: Explain the Number & Deliver

1. Reconcile analysis units to their source: cohort participants/events, cases and sampled controls/sets, subcohort and additional cases, respondents by wave, or cases and evidence sources. State who contributed to each estimate.
2. Verify effect scale (log-odds vs OR, log-HR vs HR, marginal vs conditional predictions, observed vs adjusted rates) and reference direction.
3. Run at least one independent sanity/hand check (e.g. crude 2×2 rate/ratio or synthetic known-effect recovery).
4. Keep modelling scripts concise in `analysis/` and write tables/provenance to `outputs/` (or honour an existing repo's layout). Deliver Advisory prose (`bootstrap.md` §3) for conceptual/interpretation questions, or Contract §3 + §5 (**Verification Evidence Block**, plus §5b **Private Run Handoff** when Sensitive Data Mode is active).
