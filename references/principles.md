# Epi Stack Core Principles (On-Demand Reference)

Load only the sections cited by the active skill. Never restate this file verbatim to the user.

---

## §1. Spec & Ubiquitous Language First

- Resolve ambiguous operational definitions before coding: read `protocol_sap_path` and repo code first, propose a recommended default for each open branch, and ask the user only what remains unresolved.
- When extracting definitions or numbers from a local protocol, SAP, or data-dictionary PDF, verify exact page numbers, table headers, footnotes, units, and population denominators (render pages visually if text extraction garbles a table).
- Compile settled decisions into a single spec (existing protocol/spec, `study-spec.md`, `cohort-spec.md`, or `analysis-spec.md` as applicable) with a **Decision Log** tracking rationale and SAP deviations.
- Enforce the study's `## Ubiquitous Language` table (column names, types, reference levels, plot colours) across SQL, R, Python, Stata, SAS, tables, and figures. Flag synonym drift immediately.

## §2. The 7-Rung Decision Ladder & Safety Boundary

Before adding code, abstractions, or dependencies, climb Rungs 1–7 and stop at the earliest clean fit:
1. **Skip / Delete:** Does this helper, flag, or intermediate table need to exist? *(Before deleting an existing wrapper or validation rule, confirm what contract or edge case it protects.)*
2. **Reuse:** Already implemented in this study repo?
3. **Base Language:** Handled cleanly by base R / Python stdlib / standard SQL?
4. **Native Data Verb:** Covered by native `dplyr`/`data.table`/`polars`/`pandas`/SQL window & join verbs?
5. **Installed Package:** Solved by a dependency already in the project lockfile?
6. **One Clear Pipeline:** Flat, readable sequence of named transforms over pass-through wrappers?
7. **Deep Module:** When logic is genuinely complex (drug-era collapsing, person-time splitting, phenotype parsing), isolate it in one cohesive pure function with a small explicit signature.

**Safety Boundary (Never Be Lazy Here):**
Never skip enabled sensitive-data boundaries, explicit join cardinality & unmatched-row checks, ingest date/type/ID parsing, denominator/attrition reconciliation, missingness accounting, disclosure control, or reproducible RNG seeds.

## §3. Verification Iron Law & Rationalization Prevention

> **IRON LAW:** No completion claim ("done", "fixed", "verified", "matches") without fresh verification evidence from the current turn. When Sensitive Data Mode is active, `[unverified – pending private real-data run]` is a valid, honest completion state — never let verification pressure trigger real-data execution.

**5-Step Verification Gate:** Identify the proving command/check → Run it fresh after the final edit → Read full output, warnings, row deltas, and exit status → Verify against the spec → Report with explicit status tags (`[verified]`, `[inferred]`, `[unverified]`).

| Blocked Rationalization | Why It Fails | Required Action |
| --- | --- | --- |
| "Exited with code 0." | Join fan-out, UTC date shifts, `NA` coercion, and dropped levels exit 0. | Assert key uniqueness, row/NA deltas, and inspect warnings. |
| "Checked logic by eye." | Off-by-one bounds (`<` vs `<=`) and time-zero leaks hide in clean code. | Run a synthetic boundary fixture testing the exact cutoff. |
| "`ggsave()` / `savefig()` succeeded." | Clipped text, overlapping labels, truncated CIs, and wrong N save cleanly. | Visually inspect rendered PNG + verify vector font embedding (for publication figures). |
| "N changed slightly, probably missing data." | Unchecked joins silently duplicate rows and bias rates/SEs. | Assert join cardinality & unmatched rows; reconcile every row. |
| "Add `na.rm = TRUE` / drop NAs." | Masks upstream coding errors or creates silent complete-case bias. | Trace root cause upstream and handle per the analysis spec. |

## §4. Scientific Rigour, Minimal Layout & Conciseness

- **Minimal Files, Polyglot Split & Dedicated Directories:** Keep studies flat and easy to read. For new projects, pre-organise into 4 dedicated directories (`inputs/` read-only raw data & code lists, `preprocessing/` cohort definition, cleaning & boundary tests, `analysis/` modelling, figure & diagram scripts, `outputs/` derived datasets, tables, figures, diagrams & provenance) — or honour an existing repo's established layout. When the user uses **both Python and R**, default to **Python** for data wrangling/ETL and **R** for graphs/figures (exchanging clean Parquet/CSV tables in `outputs/`). Prefer one cohesive script per stage over fragmented wrapper files or deep folder trees; never leave stray artifacts (e.g. `Rplots.pdf`).
- **Raw-Data Immutability:** Never overwrite raw or source extracts in `inputs/`; write derived datasets and outputs strictly to `outputs/`.
- **Explain the Number:** Reconcile every reported N, event count, rate, estimate, and performance metric back to the design-specific evidence, participant flow, or sampling counts and verify scale, reference level, and marginal vs. conditional meaning.
- **Model the Domain:** Encode eligibility rules, code lists, and state transitions in declarative tables/schemas rather than scattered nested conditionals.
- **Boundary Discipline:** Parse dates (explicit timezone), leading-zero codes/IDs, factor reference levels, and keys strictly at ingest; keep downstream transforms pure.
- **Fix Root Causes:** Trace count/estimate discrepancies to the first upstream divergence and repair there; never patch summary tables downstream.
- **Build the Lever:** Ship reusable QA/attrition/validation scripts (e.g., `pointblank` in R, `pandera` in Python) so the analyst can rerun exact invariants reliably.
- **Evidence-Only Review & Context Discipline:** Keep bulky reads/multi-lens audits in sub-agents; surface only evidence-backed findings with exact `file:line` or scratch repro output.
- **Concise Operational Replies:** Lead with the result, drop filler recaps, and keep commands, paths, units, exact measures, caveats, and uncertainty intact. Use full, clear prose for questions, methodological decisions, and stakeholder summaries.
