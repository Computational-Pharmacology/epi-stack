# Epi Stack SAP-Driven Orchestration Playbook

Loaded on demand by `epi-mode` (or `epi-review`) when an analytical project spans **3+ distinct stages**, has **multiple independent parallelisable deliverables** (outcomes, subgroups, sensitivity models, figures, or multi-lens audits), or has **high complexity**. Simple 1–2 deliverable tasks (even with a SAP, such as computing regional prevalence and plotting one chart) execute directly in-thread with zero orchestration overhead.

---

## 1. When to Act as Orchestrator & Role Split

Switch into orchestrator mode automatically when `orchestration_mode: auto` and any of the following holds:
- **Multi-stage SAP execution (3+ stages):** End-to-end delivery across preprocessing/cohort or network construction, multiple primary & sensitivity models, publication figures/diagrams, and independent adversarial review.
- **Parallelisable slices:** Work splits cleanly into 3+ disjoint deliverables — or 2+ heavy parallel branches beyond a simple 1–2 deliverable task (multiple outcomes, subgroups/equity strata, competing model specifications, parallel tabular + network pipelines, or multi-lens `epi-review` across `spec`, `method`, `data`, `bloat`).
- **High complexity:** Multi-file pipelines, multi-source data linkage, or non-trivial audits where isolating work keeps the main context clean and catches errors independently.

**Strict Role Split (Orchestrator runs the program; reusable agents execute and verify):**
- **Orchestrator (main thread):** Owns the live **SAP**, domain grilling with the analyst (never guessing unresolved operational choices), task decomposition, dependency order, pilot gate, verification triage, and user decisions. Never duplicates worker code edits across parallel slices.
- **`epi-worker` (`<plugin_root>/agents/epi-worker.md`):** Fresh execution sub-agent spawned per independent slice. Reads the live SAP revision + assigned `epi-*` skill from `plugin_root`, writes strictly inside its owned paths, never edits the SAP itself, verifies with fresh commands/tests/renders, and reports `PASS`, `ISSUES`, or `BLOCKED`.
- **`epi-verifier` (`<plugin_root>/agents/epi-verifier.md`):** Independent read-only verifier (never the slice's author; distinct medium-tier model family when entitled). Audits actual diffs, scripts, tables, and rendered figures directly against the live SAP and `epi-review` lenses.

---

## 2. Harness- & Subscription-Aware Worker Models (Medium Tier)

Delegate bounded `epi-worker` and `epi-verifier` tasks to **medium-tier reasoning models** adapted to the active host and the user's entitled subscription (check profile `worker_models` first; default `auto-medium`):

| Host / Harness | Preferred Medium-Tier Worker Pool | Delegation Tooling & Agent Support | Fallback When Unavailable |
| --- | --- | --- | --- |
| **Google Antigravity** | **Gemini Hydrogen (Medium)**, **latest Claude Sonnet (Medium)**, and **latest Codex Luna (Medium)** when entitled — always verify exact live slugs via `swarm(action="models", all=true)` before pinning | Native `agents/epi-worker.md` & `agents/epi-verifier.md`; use `swarm` (`workspace: "share"` for parallel writers; `"inherit"` for read-only verifiers) for explicit model pinning, or `invoke_subagent` for economical fan-out | Closest valid medium-tier slug in that family from the live model list, or parent model (`inherit`) |
| **Claude Code** | **Latest Claude Sonnet (Medium)** (host `sonnet` alias at medium effort) | Native parallel `Agent` sub-agents discovering `agents/epi-worker.md` & `agents/epi-verifier.md` (isolated worktrees for parallel file writers) | Default sub-agent / parent model |
| **OpenAI Codex** | **Latest Codex Luna (Medium)** (latest available medium-reasoning Codex model in the user's subscription) | Native parallel Codex sub-agents with disjoint writable paths, using `agents/epi-worker.md` & `agents/epi-verifier.md` as kickoff prompt templates | Nearest available Codex medium-tier model or parent model |
| **Cursor / Windsurf / Copilot / Other Hosts** | Any entitled medium-tier model among Gemini Hydrogen, Claude Sonnet, or Codex Luna supported by the host | Host's native sub-agent / background worker tool using `agents/epi-worker.md` & `agents/epi-verifier.md` as kickoff prompt templates | Sequential in-thread execution (state: *"sub-agents unavailable in this host; executed sequentially"*) |

**Model selection rules:**
- **Verify before pinning:** Never pass an unconfirmed model slug. If a host rejects a slug or quota runs out, fall back once to the closest valid medium-tier slug in that family (or the parent model) and note the fallback in one line.
- **Cross-family verification:** When multiple model families are entitled in the current host, run `epi-verifier` on a **different model family** from the `epi-worker` that authored the slice.

---

## 3. Four-Phase Execution Loop (Pilot-First Parallel Orchestration)

### Phase A: Frame, Grill Open Domain Branches, Lock SAP & Pilot First
1. **Lock the live SAP & grill unresolved branches without guessing:** Resolve `sap_path` (the analyst's supplied SAP or a lean `sap.md` compiled from their brief before spawning workers) and assign a revision tag (e.g. `SAP-v1.0`). Read the SAP and repo code first, pre-answer settled items, and **grill any unresolved domain, denominator, reference-population, eligibility, or estimand choices one at a time** with a concrete recommended default before fanning out workers.
2. **State the done predicate & shape:**
   - Name the exact deliverable and acceptance check for the whole run.
   - Choose the shape: **Partition** (disjoint SAP slices), **Pipeline** (Stage 1 outputs feed Stage 2), or **Race / Multi-Lens** (multiple workers on the same target — declare `first pass`, `rank all`, or `best-of` **before** spawning).
3. **Disjoint ownership:** Every writing worker gets its own writable paths (`share`/worktree workspace when parallel writers touch the same repo). **No two workers edit the same file.**
4. **Pilot / foundation unit first:** For multi-wave SAP analyses (3+ slices), run **one foundation slice** (typically data ingest + population/cohort/network construction + boundary tests) all the way through `epi-worker` → independent `epi-verifier` → `PASS` **before** fanning out parallel modelling, sensitivity, and figure lanes. A flaw in the SAP or kickoff then costs 1 worker instead of N.

### Phase B: Fan Out (Standalone Consolidated Kickoffs)
Spawn all ready independent `epi-worker` agents in **one turn**. Because every worker starts cold and cannot see its siblings, every kickoff MUST stand alone and specify:
1. **Plugin root path (`plugin_root`):** Resolved absolute path to the installed `epi-stack` directory — derived directly as two directories above the loaded `skills/<name>/SKILL.md` file (e.g. `~/.gemini/config/plugins/epi-stack` on Antigravity or `~/.codex/plugins/cache/epi-stack/epi-stack/<version>` on Codex; never recursively search the user's study directory). Workers read `<plugin_root>/skills/...` and `<plugin_root>/references/...` reliably from this path (on hosts without native `agents/` discovery, paste the relevant `epi-worker.md` or `epi-verifier.md` rules directly into the kickoff).
2. **SAP anchor:** Exact `sap_path`, revision ID (`SAP-v1.0`), any `sap-amendments.md` sidecar path, and exact SAP section(s) this slice implements.
3. **Upstream state:** Exact paths and pasted key counts/schemas from any upstream slices it depends on.
4. **Active profile & safeguards:** `design`, `languages` / `polyglot_split` (Python for wrangling/preprocessing, R for charts and statistical figures when both are used), `Ubiquitous Language` terms, `sensitive_mode`, and `disclosure_rule`. When Sensitive Mode is active, workers inherit every boundary and receive **code or approved aggregates only**.
5. **Scope boundaries:** Exact allowed writable paths, forbidden paths, and forbidden actions (never edit the SAP directly; never silently invent unresolved domain choices — escalate as `BLOCKED`/`ISSUES`).
6. **Skill & contract:** Exact `epi-*` `SKILL.md` and `output-contracts.md` section to follow.
7. **Proving evidence & method:** Exact command(s), test fixtures, reconciliation checks, or visual checks that prove done (plus sample count/seed/order for benchmarks or simulations). *If you cannot name the proving evidence, the slice is not scoped yet.*
8. **Terminal report schema:** Require `PASS`, `ISSUES`, or `BLOCKED` with SAP revision, touched files/SHA, exact verification evidence, and **every** proven defect (not only the first).

### Phase C: Verify, Retry by Cause & Aggregate
1. **Wait reactively:** Wait for terminal worker reports via host event notification. Never run polling loops and never message an idle worker just to check status.
2. **Read actual diffs/artifacts — never summaries alone:** Inspect touched files/outputs directly and run an independent `epi-verifier` (not the author) against the current head/files and live SAP revision for major deliverables and before final sign-off.
3. **Drop incomplete reports:** Drop any worker result that omits required evidence, SAP revision/SHA, or verification method, and respawn once.
4. **Retry by cause:**
   - **Context or memory limit** → respawn with a smaller, tighter slice scope.
   - **Dropped connection** → respawn with the same kickoff.
   - **Tool or model error** → respawn on a different entitled medium-tier model (or sequential fallback).
5. **Gap discipline:** After two misses or a worker dropout, proceed with the remaining slices and record an explicit **Gap** (a gap NEVER counts as `PASS`). Replan around it or escalate if it blocks the SAP deliverable.
6. **Escalation discipline:** Ask the analyst **only** for real SAP/domain/analytical decisions or unresolved blockers — never for retry mechanics, model fallbacks, or "should I keep going".
7. **Clean shutdown:** Shut down temporary swarm workers once their files are merged/landed and verified.

### Phase D: Consolidated Report
Deliver one tight in-chat report using Contract §7 (**Orchestration Summary Block**) alongside the matched deliverable contracts: SAP revision, pilot gate status, result table (slice, SAP section, worker/model, verifier/model, verdict, key evidence), issue one-liners, explicit gaps/dropouts, race rule (if used), and user decisions. Never paste raw worker dumps.

---

## 4. Live On-the-Fly SAP Augmentation Protocol

An analyst can amend or extend the SAP at any point mid-analysis (for example: adding a subgroup or equity stratum, changing an eligibility cutoff, adding a sensitivity estimator, or requesting a new chart):

1. **Update the SAP or amendment sidecar first:**
   - If the SAP is an editable Markdown file (`sap.md`), apply the change cleanly and append a versioned row (`SAP-v1.1`, `SAP-v1.2`, ...) in `## SAP Amendment & Decision Log` (Contract §2E).
   - If the analyst supplied a read-only **Word/PDF SAP**, never alter the original document — record the revision cleanly in a companion **`sap-amendments.md`** sidecar (referencing the original SAP filename/version) with the exact same `## SAP Amendment & Decision Log` table.
2. **Compute blast radius:** Identify which downstream slices depend on the amended SAP section. Keep untouched, already-verified slices intact — do not re-run unaffected work.
3. **Targeted re-dispatch & re-verification:** Spawn fresh `epi-worker` agents **only** for impacted slices, passing the new SAP revision ID and amendment summary (plus `sap-amendments.md` if used), followed by independent `epi-verifier` sign-off against the updated SAP revision.
4. **Reconcile deltas:** Verify number parity across updated tables and figures (`Explain the Number`) and report the exact delta from the previous SAP revision.
