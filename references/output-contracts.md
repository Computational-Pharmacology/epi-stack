# Epi Stack Output Contracts

Compact standard structures for Full-tier tasks (Advisory and Trivial tiers follow `bootstrap.md` §3). Omit inapplicable sections silently — only **Bias Guardrail Checklist** and **Verification** require explicit `N/A — <reason>` when skipped.

---

## §1. Task Framing Header

```markdown
- **Goal:** <1–2 sentences restating the objective in your own words>
- **Profile Chain:** `<e.g. ws -> my-study -> user -> default>` (`<design>`, `<data_source>`, `<reporting_guideline>`)
- **Sensitive Mode:** `<Off | Active (sensitive-mode.md) | Pending>`
- **Plan:** <Smallest verifiable sequence of steps>
```

---

## §2. Cohort & Study Design Contract (`epi-cohort`)

### §2A. Design Specification Table

Adapt rows to the profile's `design`:
- **`target-trial` (TARGET / Hernan & Robins 8 rows):** Eligibility criteria | Treatment strategies | Assignment procedure | Time zero (`index_date`) | Follow-up & exit hierarchy | Outcome & competing risks | Causal contrast (ITT / PP + intercurrent-event strategy) | Analysis plan.
- **`observational-cohort`:** Population & eligibility | Time zero (`index_date`) | Lookback / washout | Exposure / comparator | Follow-up, delayed entry & exit hierarchy | Outcome & competing risks | Target estimand.
- **`clinical-prediction`:** Target population & setting | Prediction moment (`index_date`) | Candidate predictor window (strictly ≤ index) | Outcome & prediction horizon | Competing events | Validation strategy (internal / temporal / external).
- **`case-control` / `sccs-case-crossover` / `descriptive-surveillance`:** Source population & risk set | Case definition & date | Control sampling (e.g. incidence-density) or within-person control window | Exposure ascertainment window | Denominator / person-time definition.

Format as: `| Component | Operational Specification | Code Set + Version / Source |`

### §2B. Bias Guardrail Checklist

Mark each `Addressed` / `N/A — <reason>` / `Open Risk`:
1. **Time-Zero & Delayed Entry:** Alignment of eligibility/exposure/follow-up (or prediction/sampling anchor); left truncation `(start, stop]` if prevalent/registry entry.
2. **Prevalent-User & Lookback Symmetry:** Equal lookback availability across groups; EHR activity/enrolment proxy verified.
3. **Post-Baseline & Predictor Leakage:** No future variables in baseline covariates/predictors (note if g-methods handle time-varying feedback).
4. **Unit Key & Join Cardinality:** Exact primary key (`person_id`, `+ episode_id`, or `+ clone_arm`/`trial_id` with person clustering).
5. **Competing Risks & Informative Censoring:** Distinct `exit_reason` (never conflated as censoring); IPCW if per-protocol censoring applied; zero-length follow-up rule set.
6. **Code-List & Outcome Validity:** Versioned code sets, leading-zero preservation, outcome PPV / misclassification sensitivity noted.

### §2C. Sequential Attrition Table (STROBE / RECORD Invariant)

Invariant: `N_after = N_before - N_excluded` (distinguish person counts from episode/clone counts).

| Step | Rule ID | Criterion | N Before | N Excluded | N After | Notes |
| --- | --- | --- | ---: | ---: | ---: | --- |
| 0 | `RAW` | Source extract (unique primary key) | | 0 | | |

### §2D. Synthetic Boundary Test Matrix

One synthetic case per boundary rule (full matrix for new cohort builders; targeted boundary case for a single-rule edit):

| Case ID | Synthetic Trajectory | Expected Disposition | Rule / Boundary Tested |
| --- | --- | --- | --- |
| `T01` | Event on `index_date` (day 0) | Included / Excluded per spec | `<` vs `<=` and zero-length FU rule |

### §2E. Decision Log (SAP Deviation & Design Trail)

| Date | Decision | Rationale | Alternatives Considered | Source (`SAP` / `User` / `Inferred`) |
| --- | --- | --- | --- | --- |

---

## §3. Analysis & Modeling Contract (`epi-analysis`)

- **Estimand & Design:** Task type (descriptive / causal / prediction / meta-analysis), population, contrast, summary measure, time horizon, ICH E9(R1) intercurrent-event strategy (where applicable), dependence/clustering or survey design.
- **Specification & Confounding / Leakage Control:** Formula/estimator, DAG-informed adjustment set (or inside-CV pipeline for prediction), missing-data method (MI pooling/Rubin's rules or justified alternative).
- **Primary vs. Sensitivity Table:** Clear separation of prespecified primary analysis, sensitivity analyses, and exploratory checks.
- **Reconciliation ("Explain the Number"):** `N_analytic` & `events` vs. `N_cohort` (every dropped observation accounted for), scale & reference level verified, diagnostics reported, independent sanity/hand check.
- **Provenance:** Script path, language/package versions, seed(s).

---

## §4. Visualisation & Diagram Contract (`epi-viz`)

- **Objective & Estimand / Message:** Reader takeaway + exact statistic plotted (for data graphs) or visual grammar chosen (for schematics: DAG, CONSORT/STROBE, timeline, data-flow).
- **Tooling, Style & Disclosure:** Language/renderer (R `ggplot2` for graphs when Python+R; self-contained HTML/SVG for editorial schematics), scales/baselines, uncertainty matching reported tables, glossary-locked colours/order (or ≤2 focal accents for schematics), print size & vector/raster export (for publication figures), `disclosure_rule` check (when configured, plus no record-level rugs/strips when Sensitive Mode is active).
- **Number Parity / Geometry Check:** Plotted N, events, estimates, and CIs reconciled against source table/model (or connector/overlap/complexity-budget check for schematics).
- **Visual Inspection Evidence:** Rendered PNG/preview path + vector font-embedding check (for publication figures) + visual taste-gate checklist result (or synthetic-fixture render note when Sensitive Mode is active).

---

## §5. Verification Evidence Block & §5b Private Run Handoff

```markdown
### Verification
- **Command / Check:** `<exact command or visual/static check>`
- **Input Scope:** `<synthetic fixture | dataset | user-designated aggregate | static diff>`
- **Observed Result:** `<exit status, pass/fail counts, warnings, reconciled counts>`
- **Status Tags:** `<claim> [verified]` | `<assumption> [inferred]` | `<real-data check> [unverified – pending private real-data run]`
```

**§5b. Private Run Handoff** *(include whenever Sensitive Data Mode defers real-data execution to the analyst)*:
```markdown
### Private Run Handoff
- **Run:** `<exact command/script to run locally on real data>`
- **Expected Invariants:** `<attrition sum check, key uniqueness, NA/row deltas, convergence, disclosure threshold>`
- **Paste Back Only (Aggregates):** `<exact safe summary lines to return for reconciliation>`
```

---

## §6. Adversarial Review Findings Contract (`epi-review`)

```markdown
### Review Scope & Intent
<Reviewed files/diff, active lenses (`spec` | `method` | `data` | `bloat`), and analytical intent>

### Findings
| ID | Severity | Lens | Location | Evidence / Trigger | Impact | Minimal Remedy |
| --- | --- | --- | --- | --- | --- | --- |
| F1 | Blocker | `method` | `cohort.R:42` | ... | Immortal time bias | ... |

### Verification Audit
- Claimed checks vs. actually observed fresh runs (flag unverified claims).

### Dropped & Coverage Limits
- Count of unverified or cosmetic items dropped, plus explicit coverage limits.
```
