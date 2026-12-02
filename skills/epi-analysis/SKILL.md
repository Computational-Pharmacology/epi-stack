---
name: epi-analysis
description: >-
  Plan, implement, interpret, and reconcile public health, epidemiological, and
  biostatistical analyses: descriptive rates and direct/indirect age standardisation
  (ASR, SMR, SIR), outbreak and surveillance analytics, health equity stratification,
  cross-sectional prevalence and complex surveys, matched case-control and case-cohort,
  regression (linear, logistic, Poisson/negative binomial), mixed/repeated-measures,
  survival (Cox) and competing risks (Fine-Gray, cause-specific), quasi-experimental
  policy evaluations (ITS, DiD), causal inference (IPTW, matching, g-methods, DAGs),
  prediction/ML (tidymodels/scikit-learn), multiple imputation, power, and meta-analysis.
  Automatically activate for statistical modelling, standardisation, causal inference,
  prediction, interpreting output, or reconciling numerical results.
---

# Epi Analysis (Estimand-First Public Health & Biostatistical Modelling)

Run [bootstrap.md](../../references/bootstrap.md) once, then batch independent reads of [principles.md](../../references/principles.md) (§1–§4), the matching entry in [study-designs.md](../../references/study-designs.md), and [output-contracts.md](../../references/output-contracts.md) (§1, §3, §5, plus §5b if deferred) if not already loaded this turn. Reuse the active profile's `## Ubiquitous Language` and `## Study-Specific Rules & Checks`.

## Phase 1: Read First, Grill Open Domain Branches & Lock the Estimand (Before Fitting)

Read the SAP/protocol and existing scripts first. **Never assume unresolved domain, denominator, reference-population, exposure, or estimand choices** — grill open branches one at a time with a concrete recommended default before writing modelling code.

Match summary, estimator, denominator, and uncertainty to the sampling design in [study-designs.md](../../references/study-designs.md) (for case narratives/qualitative studies synthesise timeline/evidence and limits; for case series report numerators with assessed denominators; complete only applicable modelling steps):
1. **Task Separation:** Classify explicitly as *descriptive/surveillance*, *associational/causal*, *quasi-experimental policy evaluation*, *prediction*, *sample size/power*, or *meta-analysis*. Never use data-driven prediction variable selection for causal confounding control.
2. **Estimand & Intercurrent Events:** State target population, denominator source, exposure/reference, contrast, summary measure, time horizon, dependence/clustering, missingness plan, and — for intervention/trial questions — the **ICH E9(R1)** intercurrent-event strategy (treatment policy/ITT, hypothetical/PP with IPCW, composite, while-on-treatment, principal stratum).
3. **Formula & Structure Discipline:** Set factor reference levels from `## Ubiquitous Language` (never alphabetical defaults). Model continuous predictors flexibly (splines) over arbitrary dichotomisation unless domain-mandated. Keep grouping/stratifying variables out of within-stratum formulas; distinguish random effects from measured baseline covariate adjustment; preserve ordered categories and repeated-measure structure.
4. **Confounding, Feedback & Leakage:** Justify static causal adjustment via DAG; avoid conditioning on mediators/colliders and avoid the **Table 2 Fallacy** (do not interpret adjustment coefficients as total effects). Under **time-varying treatment–confounder feedback**, standard regression adjustment is biased — use **g-methods** (MSM-IPW, g-formula, SNMM) with person-clustered/bootstrap SEs.
5. **Primary vs. Sensitivity Separation:** Keep prespecified primary models cleanly separated from sensitivity (E-values, weight truncation, alternative washouts/lags, misclassification) and exploratory checks. Never shop cut-offs or estimators for significance; if a source/SAP leaves a consequential choice open, grill it with the analyst or label it and test its impact where feasible.

## Phase 2: Fit & Check Domain Failure Modes

Verify uncertain package arguments and method defaults in current documentation before asserting them (`finegray`, `WeightIt`, `mice`, `survival`, `survey`, `did`, `dlnm`, `tidymodels`, `statsmodels`). Apply every check relevant to the design:
- **Rates, age standardisation & population denominators:** Verify numerator–denominator alignment (matching geography, calendar period, age/sex strata, and census/ERP source). Specify **direct standardisation** (reference standard population e.g. WHO, Segi, or national ERP; Fay–Feuer gamma CIs) vs **indirect standardisation** (SMR/SIR; exact Poisson or Byar CIs).
- **Health equity & social determinants:** When stratifying by socioeconomic/deprivation or equity dimensions, report **both absolute (rate/risk differences) and relative (rate/risk ratios)** inequality measures; flag unreliable small-subgroup or small-area estimates using survey relative standard error (RSE) or CI-width rules.
- **Outbreak & surveillance analytics:** Account for reporting delay and right truncation near the end of series, state onset vs report date, document serial-interval assumptions when estimating $R_t$, and note case-ascertainment or testing-volume shifts over time.
- **Quasi-experimental policy evaluation (ITS / DiD):** For ITS verify pre/post level and slope terms, seasonality, autocorrelation (Newey–West/ARIMA/GLS), concurrent shocks, and control series. For DiD verify pre-trend plausibility, anticipation, cluster-robust inference at the assignment unit, and staggered-adoption heterogeneity (avoid naive two-way fixed effects when rollout timing varies — use Callaway–Sant'Anna, Sun–Abraham, or stacked DiD).
- **Survival & competing risks:** Verify time zero, risk-set entry, zero-duration records, exit ordering, events and person-time per window, and PH assumptions (Schoenfeld / time-varying). Choose **cause-specific Cox** (aetiological hazard) vs **Fine-Gray / Aalen-Johansen** (prognosis / cumulative incidence) strictly by estimand — **never** treat them as interchangeable sensitivity variants.
- **Self-controlled intervals (SCCS / case-crossover):** Specify episode boundaries, which subjects contribute to each contrast, offsets, overlapping days, repeat events, and the conditioning unit.
- **IPTW & matching:** Audit the actual **exposure/programme assignment mechanism** (e.g. eligibility thresholds, referral pathways, or baseline severity) so dropping an instrumental proxy does not hide a deterministic pathway. Inspect positivity/overlap, extreme weights, ESS, post-adjustment SMDs across all modelled levels (`< 0.10` is a heuristic), variance ratios, and robust/bootstrap SEs. **Explicitly distinguish** excluding propensity-score tails (trimming) from clipping/truncating weights; specify the percentile population, weight-cap population, matched-set restrictions, and any caliper, and report exact counts removed or affected.
- **Prediction (TRIPOD+AI):** Perform preprocessing, imputation, feature selection, and tuning strictly **inside** resampling/CV folds (a random split is internal, never external, validation). Report optimism-corrected discrimination, flexible calibration (intercept, slope, curve; censoring/competing-risks-adjusted at the horizon), Brier score, and DCA over policy- or decision-relevant thresholds.
- **Multiple imputation:** Justify imputation model and `m` for the fraction of missing information; include event indicator and Nelson-Aalen cumulative baseline hazard for survival; specify impute-then-transform vs passive terms; pool estimates and metrics via **Rubin's rules** on a suitable scale; in prediction, impute inside CV folds using deployment-available inputs only.
- **Complex surveys, power & meta-analysis:** For probability surveys use weights, strata, PSUs/replicate weights, and finite-population corrections where appropriate, running subgroups via `subset()` on the design object (**never** pre-filtering raw rows) and flagging high-RSE estimates. For power/sample size document effect source, alpha/power, clustering/attrition, and events-per-parameter (`pmsampsize`). For meta-analysis verify study independence, direction, scale, derived SEs, estimator, interval method, and influential studies — never silently swap the planned estimator.

## Phase 3: Explain the Number, Verify & Deliver

1. Use one reproducible entry point in `analysis/` for fitting, diagnostics, and reconciliation (writing tables/provenance to `outputs/` or honouring existing repo layout), emitting a compact assertion summary and all unresolved warnings.
2. Reconcile contributing units, events, denominators, scale (log-odds vs OR, log-HR vs HR, marginal vs conditional, crude vs standardised), and reference direction back to the source population/sampling stream.
3. Run an independent numerical sanity check (e.g. crude 2×2 rate/ratio, hand standardisation check, or known-effect synthetic recovery) and report the actual comparison.
4. Deliver Advisory prose (`bootstrap.md` §3) for conceptual/interpretation questions, or Contract §3 + §5 (+ §5b if Sensitive Mode defers real-data execution). Evidence can live in the model table, diagnostics, and a compact verification summary — **report each result once** without repeating identical numbers across sections.
