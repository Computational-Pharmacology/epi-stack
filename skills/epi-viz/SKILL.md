---
name: epi-viz
description: >-
  Design, code, and visually inspect data visualisations and publication-grade figures in
  ggplot2, matplotlib, seaborn, plotnine, or plotly — including Kaplan-Meier and cumulative
  incidence curves with risk tables, forest plots, Love balance plots, calibration and
  decision curves, exposure-response plots, legends/labels, and CONSORT/STROBE flow
  diagrams, clinical case timelines, survey prevalence plots and sampling-flow diagrams. Automatically activate for plotting,
  charting, or fixing figure layout and styling.
---

# Epi Viz (Publication-Grade Figures & Visual Verification)

Run [bootstrap.md](../../references/bootstrap.md), then read [principles.md](../../references/principles.md) (§2, §3, §4), [output-contracts.md](../../references/output-contracts.md) (§1, §4, §5), and the active profile's `## Visualisation House Style`, `## Ubiquitous Language`, `## Data Sensitivity & Disclosure`, and `## Study-Specific Rules & Checks` if not already loaded.

## Phase 1: Estimand Fidelity & Epi Plotting Traps

Choose the figure from the sampling scheme in [study-designs.md](../../references/study-designs.md). For example, show a relative-time clinical timeline using permitted material, counts of sampled cases and controls, or wave-specific prevalence with uncertainty and observed denominators. Apply sensitive-mode access and disclosure rules to individual timelines. A qualitative case may need an evidence matrix instead of a quantitative plot.

State the reader takeaway and exact statistic plotted (Contract §4), guarding against domain-specific plotting errors:
- **Competing risks:** Plot **Aalen-Johansen** cumulative incidence (CIF), never `1 - KM`.
- **Survival / CIF curves:** Include aligned **number-at-risk table** with explicit time units and 95% CI ribbons; truncate curves once the at-risk count falls below the study's stability/disclosure threshold.
- **Forest plots:** Use a **log x-axis** for ratios (`OR`/`RR`/`HR`, null = `1.0`) and linear axis for differences (null = `0`), aligned estimate + 95% CI columns, unambiguous left/right "favours" labels, and **CI truncation arrows** instead of silently clipping wide bounds.
- **Calibration & DCA:** Plot a flexible smoothed calibration curve with 95% CI + 45° reference line (using censoring/competing-risks-adjusted calibration at a fixed horizon for survival models); plot Decision Curve Analysis strictly over the **clinically relevant threshold range** with treat-all / treat-none baselines.
- **Flowcharts, CIs & annotations:** Generate every N, event count, estimate, and CI programmatically from the verified attrition table/model object (`outputs/`) — never hardcode numbers, and ensure plotted CI ribbons/bars use the **same uncertainty method** reported in the accompanying table (e.g. bootstrap vs Wald/IJ) or label any difference explicitly. Keep figure scripts in `analysis/` and outputs in `outputs/` (avoid stray `Rplots.pdf` by wrapping off-screen grobs in `pdf(NULL)`).

## Phase 2: House Style, Consistency & Disclosure Control

- **Exploratory / quick-look plots:** Skip print-size export targets and vector font-embedding checks unless the figure is intended for a manuscript, report, or slides.
- **Glossary-locked styling:** Enforce consistent group→colour and group→order mappings from `## Ubiquitous Language` across every figure in the study; pair colorblind-safe palettes (Okabe-Ito / Viridis) with redundant linetype/shape for greyscale print.
- **Publication export targets:** Render at exact target print dimensions (`## Visualisation House Style`) as 300+ DPI PNG **plus** embedded-font vector PDF/SVG (`cairo_pdf` / `svglite` in R; `matplotlib.rcParams["pdf.fonttype"] = 42` / `"svg.fonttype" = "none"` in Python).
- **Disclosure control:**
  - Apply small-cell suppression **only** when `disclosure_rule` specifies a non-`none` `threshold`, `rounding`, or `custodian` (enforce primary AND secondary/complementary suppression across risk-table rows, margins, and histograms, and check KM/CIF step sizes/censor ticks).
  - Ban individual-record overlays (no rugs of individual predicted probabilities, no raw jitter/strip/raincloud points) **when Sensitive Data Mode is active** (or when a custodian rule forbids them) — use binned histograms with bin suppression instead.
- Enforce any additional bullets in `## Study-Specific Rules & Checks`.

## Phase 3: Visual Verification Gate (`principles.md` §3)

`ggsave()` / `savefig()` exiting 0 is NOT verification.
1. **Standard mode (or synthetic-fixture render when Sensitive Data Mode is active):**
   - Open the rendered PNG via `read_file` and verify: (a) no clipped titles, axis labels, captions, or risk-table columns; (b) no overlapping text/annotations; (c) exact **Number Parity** against the source table/model; (d) clear null/reference lines, units, and non-colour distinguishability.
   - For publication figures, verify vector export too (file non-empty, fonts embedded cleanly — PNG layout can differ from PDF font metrics). Fix any defect and re-inspect before declaring done.
2. **When Sensitive Data Mode is active on real data:**
   - Develop and visually inspect on a synthetic fixture matching real label lengths, category counts, and axis ranges.
   - Do not inspect real-data figure renders unless user-designated as safe aggregate outputs; otherwise hand back the real-data render command via Contract §5b.

Deliver Trivial one-liner (`bootstrap.md` §3) for minor cosmetic tweaks, or Contract §4 + §5 (+ §5b if deferred) for Full-tier figures.
