---
name: epi-viz
description: >-
  Design, code, and visually inspect public health and statistical data visualisations and
  editorial research diagrams: epidemic curves (epi-curves), rate-normalised choropleth and
  small-area maps, population age pyramids, funnel plots, survey prevalence plots,
  Kaplan-Meier and cumulative incidence curves with risk tables, forest plots, Love balance
  plots, calibration and decision curves, exposure-response plots (preferring R ggplot2
  when Python and R are both used), plus editorial HTML/SVG schematics (CONSORT/STROBE and
  sampling-flow diagrams, case timelines, causal DAGs, study-design timelines, data-linkage
  and pipeline diagrams). Automatically activate for plotting, charting, mapping,
  diagramming, or fixing figure layout and styling; use epi-graph for building, querying,
  or modelling graph/network data structures.
---

# Epi Viz (Public Health Figures, Maps & Editorial Diagrams)

Run [bootstrap.md](../../references/bootstrap.md), then read [principles.md](../../references/principles.md) (§1, §2, §3, §4), [output-contracts.md](../../references/output-contracts.md) (§1, §4, §5), and the active profile's `## Visualisation & Diagram House Style`, `## Ubiquitous Language`, `## Data Sensitivity & Disclosure`, and `## Study-Specific Rules & Checks` if not already loaded.

## Language & Renderer Selection

- **Match visual to sampling design:** Choose the figure from the sampling scheme in [study-designs.md](../../references/study-designs.md) (e.g. epi-curve or choropleth for surveillance/spatial, wave-specific weighted prevalence with observed denominators for cross-sections, relative-time timeline using permitted material for case reports, or an evidence matrix for qualitative cases). Apply sensitive-mode access and disclosure rules to individual timelines.
- **Charts and statistical figures:** When the analyst or project uses **both Python and R**, default to **R (`ggplot2` + `sf` for maps + `cairo_pdf`/`svglite`)** for charts and publication figures, reading clean Parquet/CSV summary or cohort tables from `outputs/` prepared by Python. Single-language analysts stay in their chosen library (`ggplot2`, `matplotlib`, `seaborn`, `plotnine`, `plotly`).
- **Editorial conceptual diagrams & schematics** (CONSORT/STROBE and sampling-flow diagrams, case timelines, causal DAGs, study-design timelines, data-linkage and pipeline architectures): produce a **self-contained static HTML file with inline SVG** in `outputs/` rather than generic unstyled Mermaid or crude boxes (unless the user explicitly asks for R/Python diagram code). Before drawing any schematic, ask: *would a 3-column table or paragraph communicate the same thing?* If yes, don't draw.

## Phase 1: Public Health & Statistical Figures — Estimand Fidelity & Plotting Traps

State the reader takeaway and exact statistic plotted (Contract §4), guarding against domain-specific plotting errors:
- **Epidemic curves (epi-curves) & surveillance trends:** State date basis explicitly (symptom onset vs specimen vs report date), choose sensible bin width (daily/weekly matching incubation or reporting cadence), mark key public health interventions clearly, and shade recent right-truncated / reporting-delay periods.
- **Choropleth & small-area maps:** Map **rates, age-standardised rates, or smoothed SMRs** — never raw case counts (which merely map population density). Use perceptually uniform sequential or diverging palettes (Viridis/Cividis/ColorBrewer), explicit class breaks, clear missing/suppressed-area styling, and inset/zoom handling for small dense urban areas.
- **Population pyramids & funnel plots:** For age pyramids use symmetric x-axes and explicit sex/age-band labels; for funnel plots comparing regional/institutional rates plot exact 95% and 99.8% control limits against population denominator size and annotate overdispersion where present.
- **Competing risks & survival:** Plot **Aalen-Johansen** cumulative incidence (CIF), never `1 - KM`. Include an aligned **number-at-risk table** with explicit time units and 95% CI ribbons; truncate curves once the at-risk count falls below the study's stability/disclosure threshold.
- **Forest plots:** Use a **log x-axis** for ratios (`OR`/`RR`/`IRR`/`HR`/`SMR`, null = `1.0`) and linear axis for differences (null = `0`), aligned estimate + 95% CI columns, unambiguous directional labels, and **CI truncation arrows** instead of silently clipping wide bounds.
- **Calibration & DCA:** Plot a flexible smoothed calibration curve with 95% CI + 45° reference line (using censoring/competing-risks-adjusted calibration at a fixed horizon for survival models); plot Decision Curve Analysis strictly over the **policy- or decision-relevant threshold range** with treat-all / treat-none baselines.
- **Data-driven numbers & CI parity:** Pull every N, event count, rate, estimate, and CI programmatically from verified `outputs/` tables/models — never hardcode numbers, and ensure plotted CI ribbons/bars use the **same uncertainty method** reported in the accompanying table (e.g. bootstrap vs Wald/Fay–Feuer) or label any difference explicitly. Keep figure scripts in `analysis/` and outputs in `outputs/` (avoid stray `Rplots.pdf` in R by wrapping off-screen grobs in `pdf(NULL)`).

## Phase 2A: Publication & Agency Report Style, Consistency & Disclosure Control

- **Exploratory / quick-look plots:** Skip print-size export targets and vector font-embedding checks unless the figure is intended for a manuscript, public health report, or slides.
- **Glossary-locked styling:** Enforce consistent group→colour and group→order mappings from `## Ubiquitous Language` across every figure in the study; pair colorblind-safe palettes (Okabe-Ito / Viridis) with redundant linetype/shape for greyscale print.
- **Publication & report export targets:** Render at exact target print dimensions (`## Visualisation & Diagram House Style`) as 300+ DPI PNG **plus** embedded-font vector PDF/SVG (`cairo_pdf` / `svglite` in R; `matplotlib.rcParams["pdf.fonttype"] = 42` / `"svg.fonttype" = "none"` in Python).
- **Disclosure control:**
  - Apply small-cell suppression **only** when `disclosure_rule` specifies a non-`none` `threshold`, `rounding`, or `custodian` (enforce primary AND secondary/complementary suppression across risk-table rows, map areas, margins, and histograms, and check KM/CIF step sizes/censor ticks).
  - Ban individual-record overlays (no rugs of individual predicted probabilities, no raw jitter/strip/raincloud points) **when Sensitive Data Mode is active** (or when a custodian rule forbids them) — use binned histograms with bin suppression instead.
- Enforce any additional bullets in `## Study-Specific Rules & Checks`.

## Phase 2B: Editorial Schematics & Diagrams (Self-Contained HTML + Inline SVG)

For flowcharts, CONSORT/STROBE and sampling-flow diagrams (populated from verified counts), case timelines, causal DAGs, study-design timelines, and data-linkage architectures:
- **Deletion test & complexity budget:** Every node carries one distinct idea; merge nodes that always travel together; remove lines obvious from layout. Target **≤ 9 nodes, ≤ 12 connectors, and ≤ 2 focal accents** (above budget, split into overview + detail, or zone multi-step STROBE/CONSORT flows clearly by stage).
- **Editorial restraint:** Light paper background, crisp `1px` hairline borders, `rx <= 6` corners, **no drop shadows**, no dark-mode neon glow, monospace strictly for technical IDs/codes/paths, and reserve the accent colour for 1–2 headline elements only.
- **Six mandatory connector rules:**
  1. Orthogonal rounded right-angle elbows (`r=6..8`) — use clean arcs only for causal DAG feedback/confounding paths where orthogonal routing would cross nodes.
  2. Arrow labels sit on opaque paper-coloured masking rects with 6–10px clearance from the stroke — never touching the line and never vertical `writing-mode`.
  3. No overlapping/stacked strokes (offset parallel paths ≥ 12px; hop/bridge unavoidable crossings).
  4. Evenly space multiple connectors attaching to the same box edge.
  5. Never route a connector behind a non-endpoint box.
  6. Draw connectors **before** node boxes so lines sit behind nodes, and keep legends as a clean horizontal strip outside the diagram area (never floating over nodes).
- **Accessible & static-complete SVG:** Embed inline SVG inside a single self-contained `.html` file (`<svg role="img" aria-labelledby="<slug>-title <slug>-desc">` with `<title>` and `<desc>` first). The static, no-JS frame must carry 100% of facts (no hover-only disclosures, since PNG/PDF/print captures only the static frame). Export standalone `.svg` / `.png` / `.pdf` when requested.

## Phase 3: Visual Verification & Taste Gate (`principles.md` §3)

A script exiting 0 (or saving an HTML/PNG/PDF file) is NOT verification.
1. **Standard mode (or synthetic-fixture render when Sensitive Data Mode is active):**
   - Inspect the rendered PNG/preview at 100% scale via the host's image/file viewer (if no renderer is available for HTML schematics, verify SVG `viewBox`/bounds and label geometry statically and report *"not visually inspected"*).
   - Check every item: (a) no clipped titles, axis labels, captions, or risk-table columns; (b) no overlapping text, labels, or connectors; (c) exact **Number Parity** against the source table/model; (d) clear reference lines, units, and greyscale distinguishability. Anything you would have to explain apologetically is a defect — restructure layout/labels before nudging coordinates, then re-inspect.
   - For publication figures, verify vector export too (file non-empty, fonts embedded cleanly — PNG layout can differ from PDF font metrics).
2. **When Sensitive Data Mode is active on real data:**
   - Develop and visually inspect on a synthetic fixture matching real label lengths, category counts, and axis ranges.
   - Do not inspect real-data figure renders unless user-designated as safe aggregate outputs; otherwise hand back the real-data render command via Contract §5b.

Deliver Trivial one-liner (`bootstrap.md` §3) for minor cosmetic tweaks, or Contract §4 + §5 (+ §5b if deferred) for Full-tier figures/diagrams.
