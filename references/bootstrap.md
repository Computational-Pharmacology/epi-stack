# Epi Stack Bootstrap (Run Once Per Task)

Shared preflight for `epi-mode` and every standalone `/epi-*` skill. Skip steps already completed in this turn.

## 1. Resolve Study Profile Chain

Resolve layers in strict priority order (first non-blank heading/field wins; missing or blank fields inherit from the next layer):

1. **Explicit study slug** named in the user prompt → `~/.gemini/config/epi-stack/studies/<slug>.md`
2. **Workspace study profile** (if a workspace is active) → `<workspace>/.agents/epi-profile.md` (if line 1 has `extends: <slug>`, insert `studies/<slug>.md` right after it)
3. **User global default** → `~/.gemini/config/epi-stack/user-profile.md`
4. **Shipped neutral fallback** → `../profiles/default-profile.md` (read-only — never edit this file for a study)

Record the resolved chain (e.g. `ws -> afib-doac -> user -> default`) for the Task Framing Header. Honour `locale` from the active profile when drafting prose.

## 2. Data Sensitivity Gate (Before Any Data, Output, or Directory Inspection)

- **No gate needed** for conceptual methodology, public literature, or purely code-only work on user-named scripts with no data/output access.
- **For any empirical data, workspace directory listing, transformation, modelling, visualisation, or result interpretation:**
  - Reuse an explicit classification already given in this conversation for unchanged inputs; otherwise resolve it now.
  - `public-non-sensitive` is valid **only** in a workspace profile scoped to named inputs (never as a global default).
  - If `always-sensitive`, enter sensitive mode immediately. If `ask-before-access` and unclassified, ask: *"Does this analysis involve sensitive or confidential data? Yes / No."* and await the answer before touching data or listing directories.
  - **In sensitive mode:**
    - If `research-data-safeguard` is installed on the host, load and follow it — **it fully replaces** the built-in boundary below.
    - **Standalone fallback (only when `research-data-safeguard` is not installed):** Never inspect raw record-level files, schemas, or metadata; never execute, source, knit, or render code against protected records; develop on synthetic fixtures and inspect only user-designated aggregate/model summaries; never list protected directories broadly.

## 3. Scope Tier & Standing Skill Coexistence

- **Trivial tier** (≤ 1 file changed, data meaning / estimand / cohort logic unchanged): skip the Task Framing Header and full contracts; end with a single line `Verified: <cmd or check> -> <result>`.
- **Full tier** (everything else): apply the matched contracts in `output-contracts.md` and relevant sections of `principles.md`.
- **Standing personal skills:** Never override `write-like-me` or `manuscript-draft` on scholarly prose or correspondence. If `statistical-analysis` is installed, treat it as authoritative on statistical method choices while `epi-stack` supplies workflow structure, specs, and output contracts.
