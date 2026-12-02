# Epi Stack Bootstrap (Run Once Per Task)

Shared preflight for `epi-mode` and every standalone `epi-*` skill across any Agent-Skills-compatible host (Claude Code, Codex, Antigravity, Cursor, Windsurf, Copilot). Skip steps already completed in this turn.

## 1. Resolve Study Profile Chain

Resolve layers in priority order (first non-blank field wins; missing/blank fields inherit downward):

1. **Explicit study slug** named in the user prompt → `~/.epi-stack/studies/<slug>.md`
2. **Workspace study profile** (if a workspace is active) → `<workspace>/.agents/epi-profile.md` (if line 1 has `extends: <slug>`, insert `~/.epi-stack/studies/<slug>.md` right after it)
3. **User global default** → `~/.epi-stack/user-profile.md`
4. **Shipped neutral fallback** → [default-profile.md](./default-profile.md) (read-only — never edit this file for a study)

**Safety & disclosure inheritance exceptions:**
- For `sensitive_mode`, the **strictest** value across the chain wins (`always-sensitive` > `ask-before-access` > `off`); a project/extends profile cannot silently downgrade a stricter user default without explicit user confirmation.
- For `protected_paths`, take the **union** of all non-`none` paths across the chain.
- For `disclosure_rule`, apply all applicable custodian constraints across the chain, including when sensitive mode is `off`. A local `none`, `no`, or weaker cutoff does not clear an inherited rule. Combine comparable suppression thresholds using the more protective cutoff (preserving inclusive/exclusive bounds), keep required complementary suppression, and honour applicable rounding and output restrictions. If requirements conflict, hold the affected output until the custodian rule is resolved.

**SAP-first anchor:** Check for a user-supplied Statistical Analysis Plan (SAP) in the prompt, `sap_path` (or legacy `protocol_sap_path`) in the resolved profile, or an existing `sap.md`, `study-spec.md`, `cohort-spec.md`, or `graph-spec.md` in the workspace. When present, the SAP (plus any `sap-amendments.md` sidecar for read-only Word/PDF SAPs) is the sole authoritative reference for design, definitions, analyses, tables, and figures across the main thread and every spawned sub-agent. Any mid-project user augmentation updates the SAP or amendment sidecar first before downstream re-runs.

**Design-first selection:** For design-dependent tasks, use the sampling scheme in the SAP, protocol, or current question and the matching section of [study-designs.md](./study-designs.md). A shipped fallback or inherited general default must not turn an explicitly requested design into a longitudinal cohort. Preserve saved profiles for one-off analyses. Select the design-specific reporting guidance unless the SAP or protocol names a guideline; flag a material mismatch.

Record the resolved chain (e.g. `ws -> my-study -> user -> default`) for the Task Framing Header. Honour `locale` and `polyglot_split` (if both Python and R are configured or present: Python for data wrangling/preprocessing, R for charts and statistical figures).

## 2. Optional Sensitive Data Mode

Check the resolved `sensitive_mode` (default is `off`):

- **`off` (default):** Proceed normally with full data/code/visual verification. If the user states mid-task that the current inputs contain confidential/protected records, activate [sensitive-mode.md](./sensitive-mode.md) immediately for those inputs and offer `epi-setup` afterward to save the setting.
- **`ask-before-access`:** No question needed for conceptual questions, public literature, or code-only edits on user-named scripts with no data/output access. Before touching empirical data, study outputs, or listing a project directory, reuse an explicit Yes/No classification already given in this chat for unchanged inputs; otherwise ask: *"Does this analysis involve sensitive or confidential data? Yes / No."* If **Yes**, read and enforce [sensitive-mode.md](./sensitive-mode.md). If **No**, proceed normally.
- **`always-sensitive`:** Read and enforce [sensitive-mode.md](./sensitive-mode.md) before any data, output, or directory access.

## 3. Scope Tier

- **Advisory tier** (no files edited and no data/code executed — conceptual methodology, method choice, or interpreting pasted output): answer directly in clear prose; skip the Task Framing Header, output contracts, and `Verified:` line.
- **Trivial tier** (≤ 1 file changed, data meaning / estimand / cohort logic unchanged): skip the Task Framing Header and full contracts; end with `Verified: <cmd or check> -> <result>` (plus a one-line `Run:` handoff if Sensitive Mode deferred real-data execution).
- **Full tier** (everything else): apply the matched contracts in [output-contracts.md](./output-contracts.md) and relevant sections of [principles.md](./principles.md).
