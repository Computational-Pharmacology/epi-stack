# Epi Stack SAP-Driven Orchestration & Swarm Playbook

Loaded on demand by `epi-mode` (or `epi-review`) when an analytical project has a **Statistical Analysis Plan (SAP)** to execute end-to-end, **multiple independent slices**, or **high complexity**. Single-stage, low-complexity tasks run directly in-thread with zero orchestration overhead.

Adapted from `pstack-swarm` and `pstack` orchestration mechanics for general epidemiology, biostatistics, and data science across **Google Antigravity**, **Claude Code**, and **OpenAI Codex**.

---

## 1. When to Act as Orchestrator & Role Split

Switch into orchestrator mode automatically when `orchestration_mode: auto` and any of the following holds:
- **SAP-to-deliverables execution:** The analyst hands over a SAP (or multi-part study brief) covering 2+ stages (e.g. data/cohort/network preprocessing + primary & sensitivity models + tables/figures + independent review).
- **Parallelisable slices:** Work splits cleanly into disjoint deliverables (multiple outcomes, subgroups, sensitivity analyses, parallel tabular + graph pipelines, publication figures, or multi-lens `epi-review` across `spec`, `method`, `data`, `bloat`).
- **High complexity:** Multi-file pipelines, linked data sources, or non-trivial audits where isolating work keeps the main context clean and catches errors independently.

**Strict Role Split (Orchestrator runs the program; reusable agents execute and verify):**
- **Orchestrator (main thread):** Owns the live **SAP**, task decomposition, dependency order, pilot gate, verification triage, and user decisions. Never duplicates worker code edits across parallel slices.
- **`epi-worker` (`agents/epi-worker.md`):** Fresh execution sub-agent spawned per independent slice. Reads the live SAP revision + assigned `epi-*` skill, writes strictly inside its owned paths, never edits the SAP itself, verifies with fresh commands/tests/renders, and reports `PASS`, `ISSUES`, or `BLOCKED`.
- **`epi-verifier` (`agents/epi-verifier.md`):** Independent read-only verifier (never the slice's author; distinct medium-tier model family when entitled). Audits actual diffs, scripts, tables, and rendered figures directly against the live SAP and `epi-review` lenses.

---

## 2. Harness- & Subscription-Aware Worker Models (Medium Tier)

Delegate bounded `epi-worker` and `epi-verifier` tasks to **medium-tier reasoning models** adapted to the active host and the user's entitled subscription (check profile `worker_models` first; default `auto-medium`):

| Host / Harness | Preferred Medium-Tier Worker Pool | Delegation Tooling | Fallback When Unavailable |
| --- | --- | --- | --- |
| **Google Antigravity** | **Gemini 4 Hydrogen (Medium)** (`gemini-4-hydrogen-medium`), **Claude Sonnet (latest, Medium)** (e.g. `claude-sonnet-5-5-medium`), and **Codex Luna (latest, Medium)** when entitled in the live model list — verify live slugs via `swarm(action="models", all=true)` before pinning | `swarm` (`workspace: "share"` for parallel writers; `"inherit"` for read-only verifiers) for explicit model pinning, or `invoke_subagent` (`epi-worker` / `epi-verifier`) for economical fan-out | Closest valid medium-tier slug in that family from the live model list, or parent model (`inherit`) |
| **Claude Code** | **Claude Sonnet (latest, Medium)** (host `sonnet` alias / latest Sonnet at medium effort) | Native parallel `Agent` sub-agents using `agents/epi-worker.md` and `agents/epi-verifier.md` (isolated worktrees for parallel file writers) | Default sub-agent / parent model |
| **OpenAI Codex** | **Codex Luna (latest, Medium)** (latest available Luna / Codex medium-reasoning model in the user's subscription) | Native parallel Codex sub-agents following `agents/epi-worker.md` and `agents/epi-verifier.md` with disjoint writable paths | Nearest available Codex medium-tier model or parent model |
| **Cursor / Windsurf / Other Hosts** | Any entitled model among Gemini Hydrogen (Medium), Claude Sonnet (latest, Medium), or Codex Luna (latest, Medium) supported by the host | Host's native sub-agent / background worker tool | Sequential in-thread execution (state: *"sub-agents unavailable in this host; executed sequentially"*) |

**Model selection rules:**
- **Verify before pinning:** Never pass an unconfirmed model slug. If a host rejects a slug or quota runs out, fall back once to the closest valid medium-tier slug in that family (or the parent model) and note the fallback in one line.
- **Cross-family verification:** When multiple model families are entitled in the current host, run `epi-verifier` on a **different model family** from the `epi-worker` that authored the slice.

---

## 3. Four-Phase Execution Loop (`pstack-swarm` + `orchestrate` Methodology)

### Phase A: Frame, Anchor on SAP & Pilot First
1. **Lock the live SAP:** Resolve `sap_path` (the analyst's supplied SAP document or a lean `sap.md` compiled from their brief before spawning workers) and assign a revision tag (e.g. `SAP-v1.0`). Resolve any blocking ambiguity with the analyst once before fanning out.
2. **State the done predicate & shape:**
   - Name the exact deliverable and acceptance check for the whole run.
   - Choose the shape: **Partition** (disjoint SAP slices), **Pipeline** (Stage 1 outputs feed Stage 2), or **Race / Multi-Lens** (multiple workers on the same target — declare `first pass`, `rank all`, or `best-of` **before** spawning).
3. **Disjoint ownership:** Every writing worker gets its own writable paths (`share`/worktree workspace when parallel writers touch the same repo). **No two workers edit the same file.**
4. **Pilot / foundation unit first:** For multi-wave SAP analyses (3+ slices), run **one foundation slice** (typically data ingest + cohort/sample/network construction + boundary tests) all the way through `epi-worker` → independent `epi-verifier` → `PASS` **before** fanning out parallel modelling, sensitivity, and figure lanes. A flaw in the SAP or kickoff then costs 1 worker instead of N.

### Phase B: Fan Out (Standalone Consolidated Kickoffs)
Spawn all ready independent `epi-worker` agents in **one turn**. Because every worker starts cold and cannot see its siblings, every kickoff MUST stand alone and specify:
1. **SAP anchor:** Exact `sap_path`, revision ID (`SAP-v1.0`), and exact SAP section(s) this slice implements.
2. **Upstream state:** Exact paths and pasted key counts/schemas from any upstream slices it depends on.
3. **Active profile & safeguards:** `design`, `languages` / `polyglot_split` (Python for wrangling/preprocessing, R for graphs when both are used), `Ubiquitous Language` terms, `sensitive_mode`, and `disclosure_rule`. When Sensitive Mode is active, workers inherit every boundary and receive **code or approved aggregates only**.
4. **Scope boundaries:** Exact allowed writable paths, forbidden paths, and forbidden actions (never edit the SAP directly; propose amendments if blocked).
5. **Skill & contract:** Exact `epi-*` `SKILL.md` and `output-contracts.md` section to follow.
6. **Proving evidence & method:** Exact command(s), test fixtures, reconciliation checks, or visual checks that prove done (plus sample count/seed/order for benchmarks or simulations). *If you cannot name the proving evidence, the slice is not scoped yet.*
7. **Terminal report schema:** Require `PASS`, `ISSUES`, or `BLOCKED` with SAP revision, touched files/SHA, exact verification evidence, and **every** proven defect (not only the first).

### Phase C: Verify, Retry by Cause & Aggregate
1. **Wait reactively:** Wait for terminal worker reports via host event notification. Never run polling loops and never message an idle worker just to check status.
2. **Read actual diffs/artifacts — never summaries alone:** Inspect touched files/outputs directly and run an independent `epi-verifier` (not the author) against the current head/files and live SAP revision for major deliverables and before final sign-off.
3. **Drop incomplete reports:** Drop any worker result that omits required evidence, SAP revision/SHA, or verification method, and respawn once.
4. **Retry by cause:**
   - **Context or memory limit** → respawn with a smaller, tighter slice scope.
   - **Dropped connection** → respawn with the same kickoff.
   - **Tool or model error** → respawn on a different entitled medium-tier model (or sequential fallback).
5. **Gap discipline:** After two misses or a worker dropout, proceed with the remaining slices and record an explicit **Gap** (a gap NEVER counts as `PASS`). Replan around it or escalate if it blocks the SAP deliverable.
6. **Escalation discipline:** Ask the analyst **only** for real SAP/analytical decisions or unresolved blockers — never for retry mechanics, model fallbacks, or "should I keep going".
7. **Clean shutdown:** Shut down temporary swarm workers once their files are merged/landed and verified.

### Phase D: Consolidated Report
Deliver one tight in-chat report using Contract §7 (**Orchestration Summary Block**) alongside the matched deliverable contracts: SAP revision, pilot gate status, result table (slice, SAP section, worker/model, verifier/model, verdict, key evidence), issue one-liners, explicit gaps/dropouts, race rule (if used), and user decisions. Never paste raw worker dumps.

---

## 4. Live On-the-Fly SAP Augmentation Protocol

An analyst can amend or extend the SAP at any point mid-analysis (for example: adding a subgroup, changing an eligibility cutoff, adding a sensitivity estimator, or requesting a new figure):

1. **Update the SAP first:** Apply the requested change cleanly to `sap_path` (or `sap.md`) and append a versioned entry (`SAP-v1.1`, `SAP-v1.2`, ...) to `## SAP Amendment & Decision Log` (Contract §2E) recording date, change, rationale, impacted slices, and source `User`.
2. **Compute blast radius:** Identify which downstream slices depend on the amended SAP section. Keep untouched, already-verified slices intact — do not re-run unaffected work.
3. **Targeted re-dispatch & re-verification:** Spawn fresh `epi-worker` agents **only** for impacted slices, passing the new SAP revision ID and exact amendment diff, followed by independent `epi-verifier` sign-off against the updated SAP revision.
4. **Reconcile deltas:** Verify number parity across updated tables and figures (`Explain the Number`) and report the exact delta from the previous SAP revision.
