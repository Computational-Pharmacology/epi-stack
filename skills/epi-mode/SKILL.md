---
name: epi-mode
description: >-
  Orchestrate SAP-driven, multi-stage, or high-complexity epidemiology, biostatistics,
  data-science, and graph-engineering workflows spanning two or more distinct stages
  (study design and sampling, data/network preprocessing, statistical or graph modelling,
  figures/diagrams, independent review) or parallel slices. Anchors every slice on one
  live, user-amendable Statistical Analysis Plan (SAP) and delegates disjoint work via
  pstack-swarm orchestration to reusable epi-worker and epi-verifier sub-agents on
  harness-appropriate medium-tier models (Gemini Hydrogen Medium, latest Claude Sonnet
  Medium, latest Codex Luna Medium). Single-stage requests activate the matching
  specialist skill directly. Also activate for /epi-mode.
---

# Epi Mode (SAP-Centred Orchestrator & Multi-Stage Router)

Single control loop and orchestrator for any SAP-driven, multi-stage, or high-complexity analytical project across epidemiology, biostatistics, and data science. Keep context lean: load only what the matched stages require.

## Step 1: Bootstrap & Anchor on the Live SAP

1. Run [bootstrap.md](../../references/bootstrap.md) once at task start (resolves study profile chain, live SAP path, optional Sensitive Data Mode, `polyglot_split`, and Advisory / Trivial / Full tier).
2. **Establish the SAP as sole reference point:**
   - If the analyst supplies a SAP (file or pasted text), anchor on it (or compile a working `sap.md` referencing it) and assign a revision ID (`SAP-v1.0`).
   - If no SAP exists yet on a multi-stage project, compile a lean `sap.md` from the analyst's brief (resolving open branches once) before fanning out parallel workers.
   - **On-the-fly SAP augmentation:** If the analyst adds or modifies a requirement mid-run, follow [orchestration.md](../../references/orchestration.md) §4 (update SAP + `SAP Amendment & Decision Log` with a new revision ID, compute impacted slices only, re-dispatch fresh workers for affected slices, and re-verify).

## Step 2: Frame, Assess Complexity & Route

1. For Full-tier tasks, read [principles.md](../../references/principles.md) and [output-contracts.md](../../references/output-contracts.md) (if not already loaded this turn) and open with the **Task Framing Header** (`output-contracts.md` §1, naming the active SAP revision).
2. **Decide direct routing vs sub-agent orchestration:**
   - **Direct in-thread routing:** When the task is a clean sequential 2-step flow with small scope, or `orchestration_mode: manual`.
   - **Orchestrator mode (automatic when `orchestration_mode: auto` and the task executes a multi-part SAP, has parallelisable slices, spans 3+ stages, or has high complexity):** Load [orchestration.md](../../references/orchestration.md) and run the 4-phase `pstack-swarm` loop (`Frame + Pilot First → Fan Out → Verify, Retry by Cause & Aggregate → Consolidated Report`). Delegate disjoint slices to reusable `epi-worker` agents (`agents/epi-worker.md`) and audit deliverables via independent read-only `epi-verifier` agents (`agents/epi-verifier.md`) on harness- and subscription-appropriate medium-tier models (**Gemini 4 Hydrogen Medium**, **latest Claude Sonnet Medium**, and/or **latest Codex Luna Medium** verified live per host).
3. Route each stage or worker slice to the matching specialist skill (read `SKILL.md` on demand; routed specialists skip the bootstrap and Task Framing Header already emitted in this turn):

| Stage | Specialist Skill |
| --- | --- |
| Create, list, switch, clone, or export study profiles | `../epi-setup/SKILL.md` |
| Define study populations, case reports/series, qualitative cases, case-control sampling, cohorts, cross-sections, target trials, phenotypes, or participant flow | `../epi-cohort/SKILL.md` |
| Write, refactor, test, optimise, or debug R / Python / SQL / Stata / SAS pipelines | `../epi-code/SKILL.md` |
| Design, build, validate, query, or model epidemiological, spatial, contact, facility, or general data-science graphs and graph ML | `../epi-graph/SKILL.md` |
| Plan, summarise, interpret, or reconcile case evidence, prevalence, associations, or statistical / causal / prediction models | `../epi-analysis/SKILL.md` |
| Design, code, and inspect publication figures and editorial HTML/SVG diagrams | `../epi-viz/SKILL.md` |
| Read-only adversarial audit of specs, SAP conformance, code, graphs, models, or figures | `../epi-review/SKILL.md` |

## Step 3: Enforce Core Discipline & Deliver

- Apply [principles.md](../../references/principles.md) across every routed stage and delegated slice (SAP & Ubiquitous Language first, 7-Rung Decision Ladder + Safety Boundary, Python for wrangling/preprocessing & R for graphs when both languages are used, Verification Iron Law, Explain the Number, concise operational delivery).
- End Advisory-tier answers cleanly in prose, Trivial-tier edits with `Verified: <cmd/check> -> <result>`, and Full-tier tasks with the specialist contracts from [output-contracts.md](../../references/output-contracts.md), the mandatory **Verification Evidence Block** (§5), **Orchestration Summary Block** (§7, when sub-agents ran), and **Private Run Handoff** (§5b) whenever Sensitive Data Mode defers real-data execution.
