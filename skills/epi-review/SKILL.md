---
name: epi-review
description: >-
  Run a read-only, evidence-only adversarial audit of study designs, case descriptions,
  sampling frames, cohort definitions, data pipelines, statistical analysis scripts, model
  outputs, figures, or diagrams for spec conformance, epidemiological/statistical bias,
  silent data bugs, disclosure leaks, and code bloat. Automatically activate when the user
  asks to review, audit, critique, or stress-test existing analytical work ("is this right?",
  "find bugs or bias in this script"). Not for building, running analyses, or fixing code;
  use the matching specialist when changes are wanted.
---

# Epi Review (Evidence-Only Adversarial Audit)

Audit specs, study designs, cohorts, pipelines, models, figures, or diagrams with an adversarial, evidence-only posture.

**Read-Only Contract:** Never modify project source files, data, or configs during a review unless the user explicitly asks to apply fixes afterward. Temporary synthetic repro scripts may be written **only** inside a temporary scratch directory outside the project tree.

Run [bootstrap.md](../../references/bootstrap.md), then read [principles.md](../../references/principles.md) (§2, §3, §4), [output-contracts.md](../../references/output-contracts.md) (§1, §6), and the active profile's `## Sub-Agent Orchestration & Adversarial Review Preferences` and `## Study-Specific Rules & Checks` if not already loaded.

## Phase 1: Frame Scope, Intent & Active Lenses

1. Pin the exact scope (named files, git diff, SAP revision, study spec, graph/analysis script, figure, or diagram). Do not widen a narrow review into a whole-repo audit.
2. Restate analytical and engineering intent in your own words.
3. Read `review_lenses` from the active profile (default: `spec`, `method`, `data`, `bloat`). Run **only** the configured lenses (skip `spec` with a note if no SAP or spec file exists).

## Phase 2: Execution Mode

Check `## Sub-Agent Orchestration & Adversarial Review Preferences` (or explicit user request):
- **Small scopes (≤ 2 files):** Run active lenses sequentially in-thread.
- **Larger scopes or Multi-Model Adversarial Mode:** Follow [orchestration.md](../../references/orchestration.md) to fan out read-only `epi-verifier` workers (`agents/epi-verifier.md`, 1 per active lens) using the host's entitled medium-tier worker pool (or `review_model` if explicitly pinned and verified live; prefer a different model family from the author when entitled). Every worker brief must enforce read-only project access (scratch repros only in a temporary folder outside the project), cite the live SAP revision, and inherit `sensitive_mode` (code/approved aggregates only). Independently verify every reported finding against actual files or scratch repro runs, drop unverified claims, and shut down temporary workers before reporting. Fall back to sequential execution whenever sub-agents are unavailable.

## Phase 3: The Four Standardised Lenses

Every finding MUST cite exact `file:line`, concrete trigger/mechanism (or scratch synthetic repro command/output), and real impact. Drop unproven hypotheses and cosmetic style nits.

- **`spec` (SAP & Spec Conformance — run first):** For a narrative or qualitative study, trace the claims and selection decisions to permitted sources and record gaps. For coded selection, analyses, figures, or graph schemas, map each SAP clause (`ELIG-xx`, estimand, denominator/standard population, covariate set, subgroup, node/edge rule, time boundary, exit rule, and glossary term) to its implementation and relevant test. Flag any unapproved silent domain assumption or unmapped/mismatched SAP rule as `Major` (or `Blocker` if it alters the population, graph, or estimand).
- **`method` (Methodological & Epidemiological Adversary):** Use [study-designs.md](../../references/study-designs.md) to check how observations were selected, what the denominator represents, and whether the estimate or narrative follows from that evidence. Apply only relevant checks below: numerator–denominator alignment & age standardisation (direct vs indirect, standard population, CI method), health equity (both absolute & relative inequality), outbreak reporting delay/right truncation, quasi-experimental ITS/DiD assumptions (seasonality, autocorrelation, pre-trends, staggered-adoption TWFE bias), time-zero/immortal time, delayed entry, baseline lookback symmetry, assignment positivity (check whether an unmodelled eligibility threshold or referral pathway deterministically separates groups), competing risks (1-KM vs CIF, Fine-Gray vs cause-specific), post-baseline conditioning vs g-methods, CV/imputation or graph train/test leakage (embeddings/centrality computed on full graph, inverse-edge leakage, unweighted bipartite hub inflation), MI/survey RSE & domain-subsetting/meta-analysis pitfalls, Table 2 fallacy, grouping-vs-predictor errors, denominator/attrition parity, and every rule in `## Study-Specific Rules & Checks`.
- **`data` (Code & Data-Correctness Adversary):** Audit join cardinality/unmatched rows, orphan graph edges, off-by-one date bounds, UTC `as.Date(POSIXct)` shifts, date origins, leading-zero coercion, `haven` labels, parallel RNG seeds, swallowed warnings, silent `NA` drops, hardcoded paths, hard-coded credentials/DB passwords/tokens, and disclosure-control leaks (when configured).
- **`bloat` (Anti-Bloat & Consistency Lens):** Flag 7-Rung Ladder violations (`principles.md` §2), unneeded dependencies, excessive file/directory fragmentation or one-caller pass-through wrappers (confirming what any wrapper/validation protects before proposing deletion), duplicated recoding logic that should be a declarative table, dead scripts, stray generated artifacts (e.g. `Rplots.pdf`), and glossary/contract/layout drift.

## Phase 4: Verification Audit & Report

1. Challenge every verification claim in the reviewed work (what actually ran vs merely asserted; outdated checks; uninspected figure/diagram renders).
2. Deliver using Contract §6 (`Blocker` | `Major` | `Minor`), including the **Verification Audit** and explicit **Dropped & Coverage Limits**.
