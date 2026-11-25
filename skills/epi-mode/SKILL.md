---
name: epi-mode
description: >-
  Entry router for epidemiology, cohort definition, research coding, statistical data
  science, publication visualisation, and adversarial review workflows. Resolves the active
  study profile, enforces data sensitivity and verification gates, and routes to the right
  specialist skill. Use for /epi-mode or multi-stage epidemiology/data-science tasks.
---

# Epi Mode (Router & Consistency Engine)

Single control loop for `epi-stack`. Keep context lean: load only what the matched route requires.

## Step 1: Bootstrap

Run [bootstrap.md](../../references/bootstrap.md) once at task start (resolves study profile chain, Data Sensitivity Gate, Trivial vs Full tier, and standing personal-skill coexistence).

## Step 2: Frame & Route

1. For Full-tier tasks, read [principles.md](../../references/principles.md) and [output-contracts.md](../../references/output-contracts.md) (if not already loaded this turn) and open with the **Task Framing Header** (`output-contracts.md` §1).
2. Route to the smallest matching specialist skill(s) — read their `SKILL.md` on demand:

| Task | Specialist Skill |
| --- | --- |
| Create, list, switch, clone, or export study profiles | `../epi-setup/SKILL.md` |
| Define or audit cohorts, target trials, phenotypes, attrition | `../epi-cohort/SKILL.md` |
| Write, refactor, test, or debug R / Python / SQL / Stata / SAS pipelines | `../epi-code/SKILL.md` |
| Plan, fit, or reconcile statistical / causal / prediction models | `../epi-analysis/SKILL.md` |
| Design, code, and visually verify publication figures | `../epi-viz/SKILL.md` |
| Read-only adversarial audit of specs, code, models, or figures | `../epi-review/SKILL.md` |

## Step 3: Enforce Core Discipline & Deliver

- Apply [principles.md](../../references/principles.md) across every routed step (spec & Ubiquitous Language first, 7-Rung Decision Ladder + Safety Boundary, Verification Iron Law, Explain the Number).
- End Trivial-tier tasks with `Verified: <cmd/check> -> <result>`.
- End Full-tier tasks with the specialist's contract from [output-contracts.md](../../references/output-contracts.md), the mandatory **Verification Evidence Block** (§5), and **Private Run Handoff** (§5b) whenever sensitive mode defers real-data execution to the researcher.
