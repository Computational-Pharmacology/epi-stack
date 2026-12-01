---
name: epi-mode
description: >-
  Orchestrate end-to-end epidemiology or data-analysis workflows spanning two or more
  distinct stages (study design and sampling, data pipeline/ETL, statistical modelling, figures,
  review), e.g. "build the cohort, fit the Cox model and plot KM curves" or "reproduce the
  whole analysis". Writing code to fit one model or draw one figure is a single stage: use
  the matching specialist skill directly. Also activate for /epi-mode.
---

# Epi Mode (End-to-End Router & Consistency Engine)

Single control loop for multi-stage analytical tasks. Keep context lean: load only what the matched stages require.

## Step 1: Bootstrap

Run [bootstrap.md](../../references/bootstrap.md) once at task start (resolves study profile chain, optional Sensitive Data Mode, and Advisory / Trivial / Full tier).

## Step 2: Frame & Route

1. For Full-tier tasks, read [principles.md](../../references/principles.md) and [output-contracts.md](../../references/output-contracts.md) (if not already loaded this turn) and open with the **Task Framing Header** (`output-contracts.md` §1).
2. Route to the smallest matching specialist skill(s) — read their `SKILL.md` on demand. Routed specialists skip the bootstrap and Task Framing Header already emitted in this turn:

| Stage | Specialist Skill |
| --- | --- |
| Create, list, switch, clone, or export study profiles | `../epi-setup/SKILL.md` |
| Define study populations, case reports/series, qualitative cases, case-control sampling, cohorts, cross-sections, target trials, phenotypes, or participant flow | `../epi-cohort/SKILL.md` |
| Write, refactor, test, optimise, or debug R / Python / SQL / Stata / SAS pipelines | `../epi-code/SKILL.md` |
| Plan, summarise, interpret, or reconcile case evidence, prevalence, associations, or statistical / causal / prediction models | `../epi-analysis/SKILL.md` |
| Design, code, and inspect figures and flow diagrams | `../epi-viz/SKILL.md` |
| Read-only adversarial audit of specs, code, models, or figures | `../epi-review/SKILL.md` |

## Step 3: Enforce Core Discipline & Deliver

- Apply [principles.md](../../references/principles.md) across every routed step (spec & Ubiquitous Language first, 7-Rung Decision Ladder + Safety Boundary, Python for wrangling & R for graphs when both languages are used, Verification Iron Law, Explain the Number, concise operational delivery).
- End Advisory-tier answers cleanly in prose, Trivial-tier edits with `Verified: <cmd/check> -> <result>`, and Full-tier tasks with the specialist's contract from [output-contracts.md](../../references/output-contracts.md), the mandatory **Verification Evidence Block** (§5), and **Private Run Handoff** (§5b) whenever Sensitive Data Mode defers real-data execution.
