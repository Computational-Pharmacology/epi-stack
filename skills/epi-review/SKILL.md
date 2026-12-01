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

Run [bootstrap.md](../../references/bootstrap.md), then read [principles.md](../../references/principles.md) (§2, §3, §4), [output-contracts.md](../../references/output-contracts.md) (§1, §6), and the active profile's `## Sub-Agent & Adversarial Review Preferences` and `## Study-Specific Rules & Checks` if not already loaded.

## Phase 1: Frame Scope, Intent & Active Lenses

1. Pin the exact scope (named files, git diff, study spec, analysis script, figure, or diagram). Do not widen a narrow review into a whole-repo audit.
2. Restate analytical and engineering intent in your own words.
3. Read `review_lenses` from the active profile (default: `spec`, `method`, `data`, `bloat`). Run **only** the configured lenses (skip `spec` with a note if no spec file exists).

## Phase 2: Execution Mode

Check `subagent_mode` under `## Sub-Agent & Adversarial Review Preferences` (or explicit user request):
- **Economical Mode (default):**
  - For small scopes (≤ 2 files), run active lenses sequentially in-thread.
  - For larger scopes, fan out 1 read-only worker per active lens using the host's same-model sub-agent tool (e.g. Antigravity `invoke_subagent`, Claude Code `Agent`, Codex/Cursor sub-agents), instructing each worker: *"Read-only against project files; scratch repro scripts allowed only in a temporary folder outside the project; inherit Sensitive Mode `<status>` and receive code/approved aggregates only."* Fall back to sequential execution whenever sub-agents are unavailable.
- **Multi-Model Adversarial Mode** (when configured in profile or user requests a specific second model):
  1. Confirm `review_model` is available in the current host — never pass an unverified model slug.
  2. Spawn read-only reviewer worker(s) on the pinned model using the host's cross-model delegation tool (e.g. Antigravity `swarm` with `workspace: "inherit"`), passing exact file paths, active profile chain, Sensitive Mode status (code/approved aggregates only when active), and active lens briefs.
  3. Wait for all reports, independently verify every reported finding against actual files or scratch repro runs, drop unverified claims, and shut down temporary reviewer workers cleanly before finishing.

## Phase 3: The Four Standardised Lenses

Every finding MUST cite exact `file:line`, concrete trigger/mechanism (or scratch synthetic repro command/output), and real impact. Drop unproven hypotheses and cosmetic style nits.

- **`spec` (Spec Conformance — run first):** For a narrative or qualitative study, trace the claims and selection decisions to permitted sources and record gaps. For coded selection, map each specified `ELIG-xx` rule, time boundary, exit rule, and glossary term to its implementation and relevant test. Report any unmapped or mismatched rule as `Major` (or `Blocker` if it alters the cohort/estimand).
- **`method` (Methodological & Epidemiological Adversary):** Use [study-designs.md](../../references/study-designs.md) to check how observations were selected, what the denominator represents, and whether the estimate or narrative follows from that evidence. Apply only relevant checks below: time-zero/immortal time, delayed entry, prevalent-user/lookback symmetry, treatment-assignment positivity (check whether an unmodelled pathway such as dx-to-index gap deterministically separates arms), competing risks (1-KM vs CIF, Fine-Gray vs cause-specific), post-baseline conditioning vs g-methods, CV/imputation leakage, MI/survey/meta-analysis pitfalls, Table 2 fallacy, grouping-vs-predictor errors, denominator/attrition parity, and every rule in `## Study-Specific Rules & Checks`.
- **`data` (Code & Data-Correctness Adversary):** Audit join cardinality/unmatched rows, off-by-one date bounds, UTC `as.Date(POSIXct)` shifts, date origins, leading-zero coercion, `haven` labels, parallel RNG seeds, swallowed warnings, silent `NA` drops, hardcoded paths, hard-coded credentials/DB passwords/tokens, and disclosure-control leaks (when configured).
- **`bloat` (Anti-Bloat & Consistency Lens):** Flag 7-Rung Ladder violations (`principles.md` §2), unneeded dependencies, excessive file/directory fragmentation or one-caller pass-through wrappers (confirming what any wrapper/validation protects before proposing deletion), duplicated recoding logic that should be a declarative table, dead scripts, stray generated artifacts (e.g. `Rplots.pdf`), and glossary/contract/layout drift.

## Phase 4: Verification Audit & Report

1. Challenge every verification claim in the reviewed work (what actually ran vs merely asserted; outdated checks; uninspected figure/diagram renders).
2. Deliver using Contract §6 (`Blocker` | `Major` | `Minor`), including the **Verification Audit** and explicit **Dropped & Coverage Limits**.
