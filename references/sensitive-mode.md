# Sensitive Data Mode (Opt-In Reference)

Loaded **only** when `sensitive_mode` is active (`always-sensitive`, `ask-before-access` after "Yes", or when the user reports confidential data mid-task). This is an instruction-based soft safeguard — never claim OS-level enforcement or zero disclosure risk.

## 1. Core Boundary (Records vs. Code & Approved Aggregates)

- **Protected (NEVER access directly or indirectly):**
  - Individual-level records, raw datasets, dataset schemas/column dumps/metadata from protected files, raw console logs, notebook output cells, individual-level predictions or residuals, and fitted model objects that embed records.
  - Broad directory enumeration or recursive search across `protected_paths` (and any aliases, symlinks, copies, or mounted views known to hold the same real data). **Fallback:** if `protected_paths` is `none` or unknown when sensitive mode activates, treat the workspace root and any data folders as protected until the user names code-only directories.
  - Executing, sourcing, rendering, knitting, or testing any script against protected real data (temporary files and outputs can disclose records even if never printed in chat).
- **Permitted (no synthetic copy or per-file ceremony required):**
  - Reading and editing **user-named source scripts** as text (assuming scripts do not hard-code records; stop immediately if embedded records or raw outputs appear — never quote, analyse, or forward them).
  - Inspecting and interpreting **user-designated aggregate or model-level summaries** (summary tables, coefficients, SEs, CIs, diagnostic summaries, aggregate performance metrics) unless the user flags a specific output as sensitive. If a file's contents are unknown, ask before opening — never open a file to classify it.

## 2. Safe Development, Visuals, Surfaces & Delegation

- **Code & cohort testing:** Develop edits directly in named source scripts; run tests and visual checks only against **synthetic fixtures** that cannot touch protected paths. Before running any check, inspect its imports, startup hooks, and input paths.
- **Visualisation & disclosure:** Ban individual-record overlays (no rugs of individual predicted probabilities, no raw jitter/strip/raincloud points). Enforce the profile's `disclosure_rule` (primary + secondary/complementary suppression, rounding/perturbation); if `disclosure_rule` threshold is still `none`, ask the analyst for their custodian's small-cell threshold before finalising tables/figures. Visually inspect synthetic-fixture renders; do not open real-data renders unless user-designated as safe aggregate outputs.
- **Screenshots & live IDE/browser surfaces:** Capture screenshots, console text, or DOM snapshots only after the user confirms the surface is safe (data viewers, variable panes, previews, and sensitive filenames hidden).
- **Error messages & memory:** Accept sanitised error messages (e.g. `"visitdate is character; expected Date"`) without real IDs, values, or raw traces. If identifying values are pasted accidentally, do not quote or store them; ask for a redacted replacement and do not claim prior messages were erased. Never save aggregates or study outputs to long-term memory/notes unless explicitly asked.
- **Sub-agents & reviews:** Every delegated worker inherits sensitive mode and receives **code or approved aggregates only** — never protected paths or raw outputs.

## 3. Closing the Loop (Private Run Handoff)

Whenever real-data execution is deferred to the analyst, end with Contract §5b (**Private Run Handoff**) in [output-contracts.md](./output-contracts.md) (or a short `Run:` line on Trivial-tier edits): exact local command to run, expected invariants to verify privately, and the exact safe aggregate summary lines to paste back for reconciliation. `[unverified – pending private real-data run]` is a valid, honest completion status.
