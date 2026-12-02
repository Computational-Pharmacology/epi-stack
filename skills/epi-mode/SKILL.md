---
name: epi-mode
description: >-
  Orchestrate SAP-driven, multi-stage, or high-complexity public health, epidemiology,
  biostatistics, data-science, and network-engineering workflows spanning multiple stages
  (study design and sampling, data/network preprocessing, statistical or graph modelling,
  figures/maps/diagrams, independent review) or parallel slices. Anchors every slice on
  one live, user-amendable Statistical Analysis Plan (SAP), grills unresolved domain
  choices without guessing, and delegates disjoint work via pilot-first parallel
  worker-and-verifier orchestration on host-verified medium-tier models. Single-stage
  or simple 1-2 deliverable requests activate the matching specialist directly. Also
  activate for /epi-mode.
---

# Epi Mode (SAP-Centred Orchestrator & Multi-Stage Router)

Single control loop and orchestrator for SAP-driven, multi-stage, or high-complexity analytical projects across public health research, epidemiology, biostatistics, and data analysis. Keep context lean: load only what the matched stages require.

## Step 1: Bootstrap, Anchor on the Live SAP & Grill Open Branches

1. Run [bootstrap.md](../../references/bootstrap.md) once at task start, **before** any study data or directory access (resolves study profile chain, live SAP path, optional Sensitive Data Mode, `polyglot_split`, design, and Advisory / Trivial / Full tier).
2. **Anchor on one live SAP:**
   - Use the analyst's supplied SAP (file or pasted text) and assign a revision ID (`SAP-v1.0`), or compile a lean `sap.md` from their brief before parallel fan-out.
   - For a reconstruction or replication, explicitly distinguish **source-specified methods** from **implementation assumptions**.
   - **On-the-fly SAP augmentation:** Follow [orchestration.md](../../references/orchestration.md) §4 (update `sap.md` or companion `sap-amendments.md` for read-only Word/PDF SAPs, log a new revision ID, compute impacted downstream slices only, re-dispatch fresh workers for affected slices, and re-verify only what changed).
3. **Grill unresolved domain branches without assuming:** Read the SAP and existing repo code first, pre-answer settled items, and **grill open domain, denominator, standard-population, eligibility, or estimand branches one at a time** with a concrete recommended default before coding or fanning out workers.

## Step 2: Frame, Assess Complexity & Route

1. **Batch reads & frame once:** For Full-tier work, batch independent setup reads in one turn ([principles.md](../../references/principles.md), required sections of [output-contracts.md](../../references/output-contracts.md), and only the matching design entry in [study-designs.md](../../references/study-designs.md)). Open with **one Task Framing Header** (`output-contracts.md` §1) carried across stages. Combining stages does not require loading unrelated skills.
2. **Direct execution vs sub-agent orchestration:**
   - **Direct execution:** Simple 1–2 deliverable work (even with a SAP, such as computing regional rates and plotting one chart), or when `orchestration_mode: manual` / single-agent execution is requested.
   - **Orchestrator mode (automatic when `orchestration_mode: auto` on 3+ stage SAPs, multiple parallelisable deliverables, or high complexity):** Load [orchestration.md](../../references/orchestration.md) and run the 4-phase pilot-first loop (`Frame + Grill + Pilot First → Fan Out → Verify, Retry by Cause & Aggregate → Consolidated Report`), delegating disjoint slices to reusable `epi-worker` (`agents/epi-worker.md`) and read-only `epi-verifier` (`agents/epi-verifier.md`) roles on host-verified medium-tier models (passing the resolved absolute `plugin_root` in every kickoff, and pasting agent rules directly on hosts without native `agents/` discovery).
3. **Route each stage or worker slice** (routed specialists skip the bootstrap and Task Framing Header already emitted in this turn):

| Stage | Specialist Skill |
| --- | --- |
| Create, list, switch, clone, or export study profiles | `../epi-setup/SKILL.md` |
| Define study populations, denominators, case reports/series, qualitative cases, case-control sampling, cohorts, cross-sections, target trials, phenotypes, or participant flow | `../epi-cohort/SKILL.md` |
| Write, refactor, test, optimise, or debug R / Python / SQL / Stata / SAS pipelines | `../epi-code/SKILL.md` |
| Design, build, validate, query, or model epidemiological, spatial, contact, facility, or general data-science graphs and graph ML | `../epi-graph/SKILL.md` |
| Plan, summarise, interpret, or reconcile rates, age standardisation, surveillance, equity, prevalence, quasi-experimental (ITS/DiD), or statistical / causal / prediction models | `../epi-analysis/SKILL.md` |
| Design, code, and inspect public health figures, maps, epi-curves, and editorial HTML/SVG diagrams | `../epi-viz/SKILL.md` |
| Read-only adversarial audit of SAP conformance, specs, code, graphs, models, or figures | `../epi-review/SKILL.md` |

## Step 3: Lean Execution, Read/Report Once & Deliver

- **Executable efficiency:** Use one reproducible entry point per stage for fitting, diagnostics, and reconciliation. Emit a compact assertion summary with counts, tolerances, and all unresolved warnings; inspect specific failures before retrying. Never echo whole generated scripts, row listings, or output tables back through the model just to confirm they exist.
- **Report once across contracts:** Carry one framing header, one SAP Amendment & Decision Log, and one Verification Evidence Block across stages; cite an existing table or test result wherever multiple contracts require the same evidence.
- Apply [principles.md](../../references/principles.md) across every stage and slice (Python for wrangling/preprocessing & R for charts and statistical figures when both languages are used, Verification Iron Law, Explain the Number). End Advisory work in plain prose, Trivial edits with `Verified: <cmd/check> -> <result>`, and Full tasks with matched contracts from [output-contracts.md](../../references/output-contracts.md), §5 (**Verification Evidence Block**), §7 (**Orchestration Summary Block**, when sub-agents ran), and §5b (**Private Run Handoff**) whenever Sensitive Mode defers real-data runs.
