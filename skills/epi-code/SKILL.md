---
name: epi-code
description: >-
  Write, refactor, test, optimise, and debug data-analysis code and ETL pipelines in R,
  Python, SQL, Stata, or SAS: data cleaning, joins/merges, deduplication, date/timezone
  parsing, recoding, reshaping, interval/episode collapsing, notebooks/Quarto/R Markdown,
  unit tests, slow or memory-heavy scripts, errors, and unexpected row counts. Automatically
  activate for data wrangling, pipeline engineering, or refactoring/debugging analytical or
  data code (not general software unrelated to data analysis).
---

# Epi Code (Lean, Verified Research Engineering)

Run [bootstrap.md](../../references/bootstrap.md), then apply [principles.md](../../references/principles.md) (§1, §2, §3, §4) and [output-contracts.md](../../references/output-contracts.md) (§1, §5) if not already loaded this turn.

## 1. Implementation Discipline (7-Rung Ladder + Data Pitfalls)

Apply the 7-Rung Decision Ladder, Minimal Files & Dedicated Directories (`inputs/`, `preprocessing/`, `analysis/`, `outputs/` for new projects; honour existing repo layouts), and Safety Boundary in `principles.md` §2 & §4. **Polyglot split:** when the analyst or project uses **both Python and R**, default to **Python** (`polars` / `pandas` / `duckdb`) for data wrangling, cleaning, ETL, and cohort/sample preprocessing, saving clean Parquet/CSV tables to `outputs/` so R can generate charts and statistical figures cleanly. Enforce these research-data boundary rules at ingest and transformation:
- **Observation key:** Use the active design spec before deduplicating. A person may legitimately contribute to several matched risk sets, waves, or episodes; preserve valid repeat observations and test duplicate records within the actual unit key.
- **Joins:** Assert cardinality AND unmatched rows explicitly — R `dplyr::left_join(..., relationship = "many-to-one", unmatched = "error")` (when every row must match); Python `pandas.merge(..., validate="m:1")` / `polars.join(..., validate="m:1")`; SQL pre-aggregate or assert `COUNT(*) = COUNT(DISTINCT key)`; Stata `merge m:1` asserts natively; SAS `DATA ... MERGE` logs only a `NOTE` on many-to-many so verify keys explicitly with `PROC SORT NODUPKEY` or `PROC SQL`.
- **Dates & Timezones:** Never rely on `as.Date(POSIXct)` default UTC (causes off-by-one shifts in non-UTC local timezones — pass `tz` explicitly); verify numeric date origins when importing (SAS/Stata `1960-01-01`, R `1970-01-01`, Excel `1899-12-30`).
- **Types, Labels & Leading Zeros:** Read IDs, geographic/postcode/FIPS codes, and clinical/classification codes explicitly as character/string (never let `readr` `guess_max` or Excel/pandas coerce `"038"` or `"0800"` to numeric); explicitly convert `haven` labelled vectors (`as_factor()` / `zap_labels()`) rather than mixing underlying codes and labels.
- **Reproducibility, Environments & RNG:** Use project-relative paths (`here::here()`, `pathlib.Path`). For R, identify the R executable, `.libPaths()`, project launcher, and `renv.lock` before installing anything (`--vanilla` skips `.Rprofile`/`renv`, so activate the intended library explicitly; never mix packages across R versions). Respect Python `uv.lock`/`pyproject.toml`/`conda` envs. Never silence warnings or drop `NA`s without logging the delta, and use parallel-safe RNG (`future.seed = TRUE` / L'Ecuyer / `numpy.random.SeedSequence`) whenever parallelising — `set.seed()` alone does not propagate to workers.

## 2. Tiered Testing (Zero Busywork)

1. **Always (every pipeline):** Runtime invariants for primary-key uniqueness, join row deltas, `NA` deltas, and follow-up/domain bounds. Where helpful for repeated real-data runs, ship a reusable validator (`pointblank` in R, `pandera` in Python).
2. **Red-Green TDD (boundary rules & bug fixes):** Write a focused synthetic fixture (`testthat`, `pytest`, or lightweight assert script) for date windows, episode collapsing, phenotype rules, censoring/exit hierarchy, or regressions; confirm Red before implementing Green and refactoring.
3. **Descriptives & plots:** Rely on numerical parity checks rather than Red-Green boilerplate.

## 3. 4-Phase Systematic Debugging

1. **Reproduce & Isolate:** Build the smallest failing input (synthetic rows when Sensitive Data Mode is active) showing the exact wrong count, warning, or error.
2. **Trace Upstream:** Inspect step-by-step from ingest to failure to locate the *first* point of divergence (join fan-out, UTC date shift, type/label coercion, unsorted group ops, implicit `NA` drop).
3. **Single-Variable Hypothesis:** Test one explicit root-cause hypothesis at a time. If two fixes sharing a premise fail, stop and **attack the premise** (re-verify input schema and semantics).
4. **Fix at Root & Lock In:** Fix the originating layer (never patch downstream totals), add a regression test proving fail-before / pass-after, and re-run affected checks.

## 4. Verify, Refactor Parity & Deliver

- **Refactor parity:** Any refactor must reproduce prior outputs (row counts, ordering, key estimates within numerical tolerance) on a fixture before/after. Never delete tests, loosen thresholds, or suppress warnings to obtain a pass.
- Run only what is needed to prove the change; inspect the diff for omitted requirements or accidental files. End with the Advisory prose, Trivial one-liner (`bootstrap.md` §3), or Full **Verification Evidence Block** (`output-contracts.md` §5, plus §5b **Private Run Handoff** when Sensitive Data Mode defers real-data runs).
