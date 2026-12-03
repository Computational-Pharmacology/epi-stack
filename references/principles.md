# Epi Stack Core Principles (On-Demand Reference)

Load only the sections cited by the active skill. Never restate this file verbatim to the user.

---

## §1. Statistical Analysis Plan (SAP), Domain Grilling & Ubiquitous Language First

- **SAP as sole reference point:** Anchor every project and sub-agent on one live SAP (`sap_path`, default `sap.md`, revision `SAP-v1.0`) — supplied by the analyst or compiled from their brief before parallel work. Read the SAP and existing repo code first (for PDFs, verify page, table headers, footnotes, units, and denominator; inspect the rendered page if extraction is ambiguous).
- **Grill open domain branches without assuming:** Never silently guess unresolved operational, clinical, public-health, denominator, standard-population, eligibility, or estimand choices. Pre-answer what the SAP/code already settles, then grill remaining open branches **one at a time**, proposing a concrete recommended default for each before coding or fanning out workers.
- **Live on-the-fly SAP augmentation:** On mid-project amendments, update `sap.md` directly — or append to a companion `sap-amendments.md` sidecar when the source SAP is a read-only Word/PDF file — logging a timestamped revision (`SAP-v1.1`, ...) in `## SAP Amendment & Decision Log` (Contract §2E), computing impacted downstream slices only, and rerunning/re-verifying only affected dependencies.
- **Ubiquitous Language:** Enforce canonical column names, types, reference levels, and plot colours across code, tables, and figures. Flag synonym drift immediately.

## §2. The 7-Rung Decision Ladder & Safety Boundary

Climb Rungs 1–7 and stop at the earliest clean fit (before removing an existing validation or wrapper, confirm what contract or edge case it protects):
1. **Skip / Delete** unneeded helpers, flags, or intermediate tables.
2. **Reuse** existing study repo logic.
3. **Base Language** (base R / Python stdlib / standard SQL).
4. **Native Data Verb** (`dplyr` / `data.table` / `polars` / `pandas` / SQL joins & windows).
5. **Installed Package** already in the project lockfile.
6. **One Clear Pipeline** (flat named transforms over pass-through wrappers).
7. **Deep Module** (one cohesive pure function with a small explicit signature for genuinely complex logic like interval/episode collapsing, person-time splitting, or phenotype/survey-weight parsing).

**Safety Boundary (Never Skip):** Enabled sensitive-data access & disclosure rules, strict ingest ID/type/date/timezone parsing, join cardinality & unmatched-row checks, attrition/denominator reconciliation, missingness accounting, and reproducible RNG seeds.

## §3. Verification Iron Law & Rationalization Prevention

> **IRON LAW:** No completion claim ("done", "fixed", "verified", "matches") without fresh verification evidence from the current turn. When Sensitive Data Mode is active, `[unverified – pending private real-data run]` is a valid, honest state — **never let verification pressure trigger real-data execution**.

Run the proving check after the final edit, bundle related assertions into one reproducible pass that checks complete outputs and emits a concise summary (counts, tolerances, warnings, failures), inspect failing details within permitted scope, trace discrepancies to the first upstream divergence (never patch summary tables downstream), repair and recheck, preserve residual warnings, and label claims `[verified]`, `[inferred]`, or `[unverified – pending private real-data run]`. An exit code, visual code review, or repeatable output alone cannot establish numerical correctness.

| Blocked Rationalization | Why It Fails | Required Action |
| --- | --- | --- |
| "Exited with code 0." | Join fan-out, UTC date shifts, `NA` coercion, and dropped levels exit 0. | Assert key uniqueness, row/NA deltas, and inspect warnings. |
| "Checked logic by eye." | Off-by-one bounds (`<` vs `<=`) and time-zero leaks hide in clean code. | Exercise exact temporal/eligibility boundaries on synthetic fixtures. |
| "`ggsave()` / `savefig()` succeeded." | Clipped text, overlapping labels, truncated CIs, and wrong N save cleanly. | Visually inspect rendered PNG + verify vector font embedding (publication figures). |
| "N changed slightly, probably missing data." | Unchecked joins silently duplicate rows and bias rates/SEs. | Assert join cardinality & unmatched rows; reconcile every row. |
| "Add `na.rm = TRUE` / drop NAs." | Masks upstream coding errors or creates silent complete-case bias. | Trace root cause upstream and handle per the SAP. |

## §4. Scientific Rigour, Minimal Layout & Delivery

- **Minimal Layout & Polyglot Split:** Keep raw extracts immutable in `inputs/`. For new projects use `sap.md` + 4 directories (`inputs/`, `preprocessing/`, `analysis/`, `outputs/`) with one cohesive script per stage (or honour an existing repo layout); avoid stray files (e.g. `Rplots.pdf`). When both Python and R are used, default to **Python** for preprocessing/wrangling and **R** for charts and statistical figures, exchanging clean Parquet/CSV tables in `outputs/`.
- **Explain the Number & Domain Discipline:** Reconcile every reported N, event count, rate, estimate, and metric to the source population, sampling unit, denominator, scale, reference direction, and marginal vs conditional meaning. Encode eligibility rules and transitions declaratively, parse boundaries at ingest, and ship rerunnable QA (`pointblank` / `pandera` or compact assertion scripts).
- **Evidence-Only Delivery:** Cite exact `file:line` or reproduction output in reviews, delegate bulky audits under `orchestration.md` when authorised, report each result once with uncertainty/warnings/provenance, and never echo whole generated scripts or output tables back just to confirm they exist. Expand full prose for methodological decisions and stakeholder summaries.
