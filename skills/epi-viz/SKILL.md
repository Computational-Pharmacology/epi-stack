---
name: epi-viz
description: >-
  Design, code, and visually verify publication-grade epidemiological and data-science
  figures (survival/CIF curves, forest plots, calibration & decision curves, Love plots,
  STROBE flowcharts) with disclosure controls and rendered-output checks. Use for /epi-viz
  or publication figure tasks.
---

# Epi Viz (Publication-Grade Figures & Visual Verification)

Run [bootstrap.md](../../references/bootstrap.md), then read [principles.md](../../references/principles.md) (§3, §4), [output-contracts.md](../../references/output-contracts.md) (§1, §4, §5), and the active profile's `## Visualisation House Style`, `## Ubiquitous Language`, `## Data Sensitivity & Disclosure`, and `## Study-Specific Rules & Checks` if not already loaded.

## Phase 1: Estimand Fidelity & Epi Plotting Traps

State the reader takeaway and exact statistic plotted (Contract §4), guarding against domain-specific plotting errors:
- **Competing risks:** Plot **Aalen-Johansen** cumulative incidence (CIF), never `1 - KM`.
- **Survival / CIF curves:** Include aligned **number-at-risk table** with explicit time units and 95% CI ribbons; truncate curves once the at-risk count falls below the study's stability/disclosure threshold.
- **Forest plots:** Use a **log x-axis** for ratios (`OR`/`RR`/`HR`, null = `1.0`) and linear axis for differences (null = `0`), aligned estimate + 95% CI columns, unambiguous left/right "favours" labels, and **CI truncation arrows** instead of silently clipping wide bounds.
- **Calibration & DCA:** Plot a flexible smoothed calibration curve with 95% CI + 45° reference line (using censoring/competing-risks-adjusted calibration at a fixed horizon for survival models); plot Decision Curve Analysis strictly over the **clinically relevant threshold range** with treat-all / treat-none baselines.
- **Attrition flowcharts & annotations:** Generate every N, event count, estimate, and CI programmatically from the verified table/model object — never hardcode numbers.

## Phase 2: House Style, Consistency & Disclosure Control

- **Glossary-locked styling:** Enforce consistent group→colour and group→order mappings from `## Ubiquitous Language` across every figure in the study; pair colorblind-safe palettes (Okabe-Ito / Viridis) with redundant linetype/shape for greyscale print.
- **Export targets:** Render at exact target print dimensions (`## Visualisation House Style`) as 300+ DPI PNG **plus** embedded-font vector PDF/SVG (`cairo_pdf` / `svglite` in R; `matplotlib.rcParams["pdf.fonttype"] = 42` / `"svg.fonttype" = "none"` in Python).
- **Disclosure control (`disclosure_rule` in sensitive/custodian mode):**
  - Never plot individual-record overlays (no rugs of individual predicted probabilities, no raw jitter/strip/raincloud points from protected data — use binned histograms with bin suppression instead).
  - Enforce **primary AND secondary (complementary) suppression** across risk-table rows, margins, and histograms; check that KM/CIF step sizes and censor tick marks cannot reveal individual events (`< threshold`). Apply custodian rounding/perturbation rules if configured.
- Enforce any additional bullets in `## Study-Specific Rules & Checks`.

## Phase 3: Visual Verification Gate (`principles.md` §3)

`ggsave()` / `savefig()` exiting 0 is NOT verification.
1. **Non-sensitive or synthetic-fixture render:**
   - Open the rendered target-size PNG via `read_file` and verify: (a) no clipped titles, axis labels, captions, or risk-table columns; (b) no overlapping text/annotations; (c) exact **Number Parity** against the source table/model; (d) clear null/reference lines, units, and non-colour distinguishability.
   - Verify vector export too (file non-empty, fonts embedded cleanly — PNG layout can differ from PDF font metrics). Fix any defect and re-inspect before declaring done.
2. **Sensitive mode (real data):**
   - Develop and visually inspect on a synthetic fixture matching real label lengths, category counts, and axis ranges.
   - Honour `research-data-safeguard` if installed (do not demand extra confirmation for user-designated aggregate figures that already satisfy disclosure controls; otherwise inspect only synthetic renders and hand the researcher the real-data render command via Contract §5b).

Deliver Trivial one-liner (`bootstrap.md` §3) for minor cosmetic tweaks, or Contract §4 + §5 (+ §5b if deferred) for Full-tier figures.
