# Epi Stack Orchestration & Parallel Sub-Agent Playbook

Loaded on demand by `epi-mode` (or `epi-review`) when a task has **multiple independent steps/slices** or **high complexity**. Single-stage, low-complexity tasks execute directly in-thread with zero orchestration overhead.

---

## 1. When to Act as Orchestrator

Switch into orchestrator mode automatically when any of the following holds:
- **Multi-stage workflow:** The request spans 2+ distinct stages (e.g. cohort/graph preprocessing + statistical/graph modelling + publication figures + adversarial review).
- **Parallelisable problem breakdown:** Work splits cleanly into independent slices (multiple cohorts/outcomes, parallel graph + tabular pipelines, competing model specifications, or multi-lens `epi-review` across `spec`, `method`, `data`, `bloat`).
- **High complexity:** Large multi-file codebase, multi-source data linkage, or non-trivial debugging/audit where isolating work keeps the main context clean and catches errors independently.

---

## 2. Harness- & Subscription-Aware Worker Models (Medium Tier)

Delegate bounded worker tasks to **medium-tier reasoning models** for strong quality-to-latency balance, strictly adapted to the active host and the user's entitled subscription (check profile `worker_models` first; default `auto-medium`):

| Host / Harness | Preferred Medium-Tier Worker Pool | Delegation Tooling | Fallback When Unavailable |
| --- | --- | --- | --- |
| **Google Antigravity** | **Gemini 4 Hydrogen (Medium)** (`gemini-4-hydrogen-medium`), **Claude Sonnet (latest, Medium)** (e.g. `claude-sonnet-5-5-medium`), and **Codex Luna (latest, Medium)** when entitled in the live model list — verify live slugs via `swarm(action="models", all=true)` before pinning | `swarm` (`workspace: "share"` for parallel file authors; `"inherit"` for readers/verifiers) for explicit model pinning, or `invoke_subagent` (`Model: "inherit"`) for economical fan-out | Closest valid medium-tier slug in that family from the host's live model list, or `invoke_subagent` (`Model: "inherit"`) |
| **Claude Code** | **Claude Sonnet (latest, Medium)** (host `sonnet` alias / latest Sonnet at medium effort) | Native `Agent` / `Task` parallel sub-agents (use isolated worktrees when multiple workers write files) | Default sub-agent / parent model |
| **OpenAI Codex** | **Codex Luna (latest, Medium)** (latest available Luna / Codex medium-reasoning model in the user's subscription) | Native Codex sub-agents / parallel workers with disjoint writable paths | Nearest available Codex medium-tier model or parent model |
| **Cursor / Windsurf / Other Hosts** | Any entitled model among Gemini Hydrogen (Medium), Claude Sonnet (latest, Medium), or Codex Luna (latest, Medium) supported by the host | Host's native sub-agent / background task tool | Sequential in-thread execution (state: *"sub-agents unavailable in this host; executed sequentially"*) |

**Model selection rules:**
- **Verify before pinning:** Never pass an unconfirmed model slug. If a host rejects a slug or quota is exhausted, fall back once to the closest available medium-tier slug in that family (or the parent model) and note the fallback in one line.
- **Role-matched routing (when multiple families are entitled):** Pair slices naturally (e.g. preprocessing/graph ETL worker, statistical/modelling worker, R visualisation/editorial diagram worker, and an independent read-only verifier/reviewer worker — using a distinct model family for verification when available!).

---

## 3. Four-Phase Execution Loop (Adapted from `pstack-swarm`)

### Phase A: Frame & Partition
1. State the overall **done predicate**, active profile chain, `polyglot_split` (Python for wrangling / R for graphs when both are used), and `sensitive_mode` status.
2. Break the problem into **disjoint slices** with strict ownership: **no two workers edit the same file**. For parallel writers, assign separate files or isolated workspaces (`share`/worktree) and merge cleanly afterward.
3. Choose the shape: **Partition** (different slices), **Pipeline** (Stage 1 outputs feed Stage 2), or **Race / Multi-Lens Audit** (independent workers checking the same artifact from different lenses or models).

### Phase B: Fan Out (Standalone Briefs)
Spawn independent workers in parallel in a single turn. Every worker starts cold, so each brief MUST include:
- **Goal & exact owned files/paths** (plus explicit *do not touch* boundaries).
- **Active profile settings** (`design`, `languages`/`polyglot_split`, canonical glossary terms, `sensitive_mode` & `disclosure_rule`). When Sensitive Mode is active, workers inherit all restrictions and receive **code or approved aggregates only**.
- **Required skill & contract:** Name the exact `epi-*` `SKILL.md` and `output-contracts.md` section to follow.
- **Verification & report format:** Require fresh command/test/image verification and a concise terminal report tagged **`PASS`**, **`ISSUES`**, or **`BLOCKED`** with concrete evidence.

### Phase C: Drain, Verify & Aggregate
1. Wait for terminal worker reports (use event-driven wait/completion, never busy-poll).
2. **You own every worker's output:** Read diffs/artifacts yourself and independently confirm verification claims.
3. If a worker returns without required evidence or misses its brief, respawn once with consolidated scope; after a second miss, record an explicit **Gap** (never treat a gap or dropout as `PASS`).
4. Shut down temporary swarm workers cleanly once their work is landed and verified.

### Phase D: Consolidated Report
Deliver one tight, unslopped report in-thread using Contract §7 (**Orchestration Summary Block**) alongside the matched deliverable contracts — never paste raw worker dumps.
