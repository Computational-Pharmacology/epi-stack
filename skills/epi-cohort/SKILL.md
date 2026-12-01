---
name: epi-cohort
description: >-
  Define, specify, build, or modify study populations: cohorts, target trial emulations,
  phenotypes/case definitions, ICD/SNOMED/ATC/PBS/NDC code lists, inclusion/exclusion
  (eligibility) criteria, index date/time zero, washout/lookback, new-user/prevalent-user
  rules, follow-up/censoring/exit rules, and STROBE/RECORD attrition counts. Automatically
  activate when the user creates or changes a cohort, case definition, eligibility criteria,
  or attrition counts; for read-only audits use epi-review.
---

# Epi Cohort (Grill -> Spec -> Boundary Tests -> Build)

Eliminate silent cohort bias before writing SQL, R, Python, Stata, or SAS code.

Run [bootstrap.md](../../references/bootstrap.md), then read [principles.md](../../references/principles.md) (§1, §2, §3, §4) and [output-contracts.md](../../references/output-contracts.md) (§1, §2, §5) if not already loaded this turn.

**Single-rule edit fast path:** When modifying one rule in an existing cohort spec/builder (e.g. "add a 30-day grace period" or "change minimum age to 18"), update only that spec row, add one Decision Log row (§2E), run one targeted synthetic boundary fixture, and report the attrition delta rather than regenerating the entire spec.

## Phase 1: Read First, Then Grill Unresolved Branches

1. **Read existing evidence first:** Check `protocol_sap_path` (from the active profile) and existing repo cohort scripts/code lists. Pre-answer settled branches and state them for confirmation rather than re-asking.
2. **Grill only open branches, one at a time**, proposing a concrete **recommended default** for each. Adapt branches to the active profile's `design` (skip inapplicable branches):
   - **Unit, Key & Design Anchor:** Person-level, episode-level, or cloned/sequential trial (`person_id + clone_arm`/`trial_id`)? Calendar period and linkage scope?
   - **Time Zero (`index_date`) & Delayed Entry:** Exact anchor per `design` (TTE: eligibility = assignment = follow-up start, else name design fix such as clone-censor-weight or landmark; prediction: prediction moment; case-control: case date + incidence-density control sampling; registry/prevalent cohort: left truncation `(start, stop]` and age vs study-time scale; open/dynamic cohort entry/exit).
   - **Lookback & Washout:** Exact inequalities (`[index - 365, index - 1]` vs `<= index`), continuous enrolment/EHR activity proxy, and lookback symmetry across groups (when comparing exposures).
   - **Exposure, Code Lists & Data-Source Rules:** Versioned code list (`code, system, version, valid_from/to, source`), grace period, new-user vs prevalent-user rule, dispensing duration estimation where days-supply is absent, and switching/discontinuation rules.
   - **Outcome, Competing Risks & Validation:** Ascertainment rule, day-0 event rule (prevalent exclusion vs incident), zero-length follow-up rule (`exit_date == index_date`: exclude vs `+0.5` day — Cox/Surv breaks on 0), distinct `exit_reason ∈ {outcome, competing, admin_censor, ltfu, protocol_deviation}`, IPCW plan if censoring for protocol deviation, and outcome validation (PPV / misclassification sensitivity).
   - **Sequential Exclusion Order:** Exact STROBE/RECORD step ordering (`ELIG-01`, `ELIG-02`, ...).
3. **Glossary sync (safe write rule):** If new canonical terms/identifiers were agreed, propose them as a diff. Write **only after user confirmation**, and **only** to `<workspace>/.agents/epi-profile.md` or `~/.epi-stack/studies/<slug>.md` — **never** edit `default-profile.md` or pollute `user-profile.md`. If no study profile exists, offer `epi-setup`.

## Phase 2: Write the Single-Source Cohort Spec

Output (or write to `cohort-spec.md` in a workspace) Contract §2A (design-adapted table with `Code Set + Version / Source`), §2B (**Bias Guardrail Checklist**), and §2E (**Decision Log**). Also enforce all bullets under the active profile's `## Study-Specific Rules & Checks`.

## Phase 3: Tiered Synthetic Boundary Fixtures

Scale fixtures to the scope (one synthetic trajectory per boundary rule — full matrix for a new cohort builder; targeted cases for a single-rule edit):
- Positive eligible controls; day-0 boundary (`exit_date == index_date`); washout boundary (`-365` vs `-366`); immortal-time / post-eligibility exposure; duplicate claims & many-to-many join trap; competing event vs outcome tie on same date; delayed entry / left truncation (if applicable); cloned-person multi-arm row (if TTE clone-censor-weight); missing key dates/fields; leading-zero code preservation.
- Follow Red-Green for boundary-encoding rules: confirm failure against the stub/prior code, implement the minimal declarative builder (`principles.md` §2), and confirm all boundary cases pass.

## Phase 4: Build with Invariants & Attrition Output

- Place cohort builders and boundary tests in `preprocessing/` (reading raw extracts/code lists from `inputs/` and writing derived cohorts/attrition tables to `outputs/`, or matching an existing repo's layout). When both Python and R are used in the study, default to **Python** for cohort preprocessing and write clean Parquet/CSV outputs for downstream R graphing. Keep file count minimal — prefer one cohesive builder script and one boundary test file.
- Encode criteria as ordered declarative rules (`ELIG-01`, `ELIG-02`, ...), never nested ad-hoc filters.
- Assert at runtime (and ship a reusable `pointblank`/`pandera`/assertion check script): primary-key uniqueness (matching unit/clone key), explicit join cardinality + unmatched-row handling, `N_after == N_before - N_excluded`, follow-up positivity per spec, and zero post-baseline leakage.
- Also enforce `## Study-Specific Rules & Checks` from the active profile.
- Deliver Contract §2C (Sequential Attrition Table), §2D (Test Matrix), §2E (Decision Log), §5 (Verification Evidence Block), and — when Sensitive Data Mode is active — §5b (**Private Run Handoff**).
