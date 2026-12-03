---
name: epi-cohort
description: >-
  Define public health and epidemiological study populations, population denominators,
  sampling frames, eligibility, case selection, and participant flow. Use for surveillance
  and cross-sectional surveys, cohorts, matched or unmatched case-control, nested
  case-control, case-cohort, self-controlled studies, target trial emulations, clinical
  case reports/series, qualitative case studies, phenotypes, code lists, index dates,
  washout, follow-up, and attrition. Use epi-review for read-only audits.
---

# Epi Cohort (Study Population and Sampling)

Use the matching entry in [study-designs.md](../../references/study-designs.md) to define selection, observation units, evidence or denominator, and a boundary example. For case narratives and qualitative studies, deliver the requested outline or evidence matrix directly. Use the coding and attrition phases only for an actual participant or record-building task.

Run [bootstrap.md](../../references/bootstrap.md), then read [principles.md](../../references/principles.md) (§1, §2, §3, §4) and [output-contracts.md](../../references/output-contracts.md) (§1, §2, §5) if not already loaded this turn.

**Single-rule edit fast path:** When modifying one rule in an existing study spec/builder (e.g. "add a 30-day grace period" or "change minimum age to 18"), update only that spec row, add one Decision Log row (§2E), run one targeted synthetic boundary fixture, and report the flow/attrition delta rather than regenerating the entire spec.

## Phase 1: Read First, Then Grill Unresolved Branches

1. **Read existing evidence first:** Check the live SAP (`sap_path` or legacy `protocol_sap_path` from the active profile) and existing repo scripts/code lists. Pre-answer settled branches and state them for confirmation rather than re-asking.
2. **Grill only open branches, one at a time**, proposing a concrete **recommended default** for each. Use [study-designs.md](../../references/study-designs.md) for all sampling designs. For longitudinal follow-up, also resolve the applicable items below:
   - **Unit, Key & Design Anchor:** Person-level, episode-level, or cloned/sequential trial (`person_id + clone_arm`/`trial_id`)? Calendar period and linkage scope?
   - **Time Zero (`index_date`) & Delayed Entry:** Exact anchor per `design` (TTE: eligibility = assignment = follow-up start, else name design fix such as clone-censor-weight or landmark; prediction: prediction moment; registry/prevalent cohort: left truncation `(start, stop]` and age vs study-time scale; open/dynamic cohort entry/exit).
   - **Lookback & Washout:** Exact inequalities (`[index - 365, index - 1]` vs `<= index`), observation/enrolment completeness proxy (where applicable for administrative or EHR data), and baseline lookback symmetry across compared groups.
   - **Exposure, Code Lists & Data-Source Rules:** Record the versioned code list or exposure definition, grace period, new-user or prevalent-user definition, and switching/discontinuation rules where applicable. When working with medication records, distinguish orders, dispensings, and administrations and state how supply duration was obtained.
   - **Outcome, Competing Risks & Validation:** Ascertainment rule, day-0 event rule (prevalent exclusion vs incident), zero-length follow-up rule (agree event ordering and time resolution before choosing an analysis convention), distinct `exit_reason ∈ {outcome, competing, admin_censor, ltfu, withdrawal}` (or `protocol_deviation` for trial emulations), IPCW plan if censoring for withdrawal/protocol deviation, and outcome validation (PPV / misclassification sensitivity).
   - **Sequential Exclusion Order:** Prespecified exclusion order and reporting counts (`ELIG-01`, `ELIG-02`, ...).
3. **Glossary sync (safe write rule):** If new canonical terms/identifiers were agreed, propose them as a diff. Write **only after user confirmation**, and **only** to `<workspace>/.agents/epi-profile.md` or `~/.epi-stack/studies/<slug>.md` — **never** edit `default-profile.md` or pollute `user-profile.md`. If no study profile exists, offer `epi-setup`.

## Phase 2: Write or Update the SAP / Study Specification

Use the active SAP (`sap_path` / `sap.md`) whenever present so all stages share one source of truth. For a standalone population spec without a full SAP, use `cohort-spec.md` for cohort builders or `study-spec.md` for other designs. Deliver Contract §2A (design-adapted table with `Code Set + Version / Source`), §2B (**Bias Guardrail Checklist**), and §2E (**SAP Amendment & Decision Log**). Also enforce all bullets under the active profile's `## Study-Specific Rules & Checks`.

## Phase 3: Tiered Synthetic Boundary Fixtures

For coded selection, use synthetic fixtures from the matching design entry in [study-designs.md](../../references/study-designs.md). For longitudinal cohorts choose applicable cases from the following:
- Positive eligible controls; day-0 boundary (`exit_date == index_date`); washout boundary (`-365` vs `-366`); immortal-time / post-eligibility exposure; duplicate records & many-to-many join trap; competing event vs outcome tie on same date; delayed entry / left truncation (if applicable); cloned-person multi-arm row (if TTE clone-censor-weight); missing key dates/fields; leading-zero code preservation.
- Follow Red-Green for boundary-encoding rules: confirm failure against the stub/prior code, implement the minimal declarative builder (`principles.md` §2), and confirm all boundary cases pass.

## Phase 4: Build with Invariants & Participant Flow Output

- Place cohort/sample builders and boundary tests in `preprocessing/` (reading raw extracts/code lists from `inputs/` and writing derived datasets/flow tables to `outputs/`, or matching an existing repo's layout). When both Python and R are used in the study, default to **Python** for preprocessing and write clean Parquet/CSV outputs for downstream R charts and statistical figures. Keep file count minimal — prefer one cohesive builder script and one boundary test file.
- Encode criteria as ordered declarative rules (`ELIG-01`, `ELIG-02`, ...), never nested ad-hoc filters.
- Assert at runtime the design-specific key, join cardinality and unmatched rows. Use subtraction for sequential exclusions on the same units. For sampled sets, subcohorts or survey waves use §2C. Check follow-up and temporal leakage where time is part of the design.
- Also enforce `## Study-Specific Rules & Checks` from the active profile.
- Deliver the applicable §2C flow or sampling counts, §2D checks for implemented rules, §2E decisions, §5 verification, and — when Sensitive Data Mode is active — §5b (**Private Run Handoff**).
