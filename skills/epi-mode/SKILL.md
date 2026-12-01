---
name: epi-mode
description: >-
  Orchestrate multi-stage, complex, or end-to-end epidemiology, graph-engineering, and
  data-analysis workflows spanning two or more distinct stages (study design and sampling,
  data/graph pipeline, statistical or graph ML modelling, figures/diagrams, review) or
  parallel slices. Automatically acts as an orchestrator on complex multi-step work,
  delegating disjoint sub-tasks to harness-appropriate medium-tier sub-agents (Gemini
  Hydrogen Medium, latest Claude Sonnet Medium, latest Codex Luna Medium) per
  orchestration.md. Writing code to fit one model or draw one figure is a single stage:
  use the matching specialist skill directly. Also activate for /epi-mode.
---

# Epi Mode (Orchestrator & Multi-Stage Router)

Single control loop and orchestrator for multi-stage or high-complexity analytical workflows. Keep context lean: load only what the matched stages require.

## Step 1: Bootstrap

Run [bootstrap.md](../../references/bootstrap.md) once at task start (resolves study profile chain, optional Sensitive Data Mode, `polyglot_split`, and Advisory / Trivial / Full tier).

## Step 2: Frame, Assess Complexity & Route

1. For Full-tier tasks, read [principles.md](../../references/principles.md) and [output-contracts.md](../../references/output-contracts.md) (if not already loaded this turn) and open with the **Task Framing Header** (`output-contracts.md` §1).
2. **Decide direct routing vs sub-agent orchestration:**
   - **Direct in-thread routing:** When the task is a clean sequential 2-step flow with small scope, or `orchestration_mode: manual`.
   - **Orchestrator mode (automatic when `orchestration_mode: auto` and the task has multiple independent slices, 3+ stages, or high complexity):** Load [orchestration.md](../../references/orchestration.md) and act as orchestrator (`Frame → Partition → Fan Out → Drain & Verify → Report`). Break the problem into disjoint, non-overlapping slices and delegate to harness- and subscription-appropriate medium-tier workers (**Gemini 4 Hydrogen Medium**, **latest Claude Sonnet Medium**, and/or **latest Codex Luna Medium** verified live for the active host — falling back cleanly to the nearest entitled model or sequential execution when unavailable).
3. Route each stage or worker slice to the matching specialist skill (read `SKILL.md` on demand; routed specialists skip the bootstrap and Task Framing Header already emitted in this turn):

| Stage | Specialist Skill |
| --- | --- |
| Create, list, switch, clone, or export study profiles | `../epi-setup/SKILL.md` |
| Define study populations, case reports/series, qualitative cases, case-control sampling, cohorts, cross-sections, target trials, phenotypes, or participant flow | `../epi-cohort/SKILL.md` |
| Write, refactor, test, optimise, or debug R / Python / SQL / Stata / SAS pipelines | `../epi-code/SKILL.md` |
| Design, build, validate, query, or model graphs, knowledge graphs, DDI/contact networks, and graph ML | `../epi-graph/SKILL.md` |
| Plan, summarise, interpret, or reconcile case evidence, prevalence, associations, or statistical / causal / prediction models | `../epi-analysis/SKILL.md` |
| Design, code, and inspect figures and editorial HTML/SVG diagrams | `../epi-viz/SKILL.md` |
| Read-only adversarial audit of specs, code, graphs, models, or figures | `../epi-review/SKILL.md` |

## Step 3: Enforce Core Discipline & Deliver

- Apply [principles.md](../../references/principles.md) across every routed stage and delegated slice (spec & Ubiquitous Language first, 7-Rung Decision Ladder + Safety Boundary, Python for wrangling/graph ETL & R for graphs when both languages are used, Verification Iron Law, Explain the Number, concise operational delivery).
- End Advisory-tier answers cleanly in prose, Trivial-tier edits with `Verified: <cmd/check> -> <result>`, and Full-tier tasks with the specialist contracts from [output-contracts.md](../../references/output-contracts.md), the mandatory **Verification Evidence Block** (§5), **Orchestration Summary Block** (§7, when sub-agents ran), and **Private Run Handoff** (§5b) whenever Sensitive Data Mode defers real-data execution.
