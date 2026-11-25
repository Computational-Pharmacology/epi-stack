# Epi Stack (`epi-stack`)

A lean, plug-and-play Antigravity plugin for **epidemiology, defining cohorts, research coding, statistical data science, publication visualisation, and adversarial review**.

It distils the highest-leverage mechanisms from four engineering skill frameworks into 7 focused skills, 3 compact on-demand references, and a neutral study-profile template — with zero always-on rule bloat:

| Source Framework | What `epi-stack` Takes | What `epi-stack` Drops |
| --- | --- | --- |
| **pstack** | Single router (`/epi-mode`), on-demand principles reference, evidence-only adversarial review (`interrogate`), *Explain the Number*, *Model the Domain*, *Prove It Works*, *in-your-own-words* framing, configurable review models. | 30+ startup/PR-stack/Cursor-specific skills and 24 separate principle skill files. |
| **Superpowers** | Verification Iron Law (fresh evidence before any claim), 5-step verification gate, rationalization-prevention table, two-stage spec-then-quality review, 4-phase systematic debugging, tiered Red-Green TDD. | Heavy git-worktree ceremony and mandatory full ceremony on trivial edits. |
| **Ponytail** | 7-Rung Decision Ladder ("best code is code you never wrote"), anti-bloat review lens, strict refusal to cut corners on data boundaries, invariants, or disclosure safety. | Persistent quirky persona / line-count golf. |
| **Matt Pocock's Skills** | Branch-by-branch grilling with recommendations (`grill-me`), single-source-of-truth specs + Decision Log (`to-spec`), Ubiquitous Language glossary, deep cohesive modules, interactive per-study setup. | Ticket-tracker / SaaS PRD boilerplate. |

## Quick Start (Plug-and-Play)

Clone directly into your Antigravity plugins directory (auto-discovered on the next turn):

```bash
git clone https://github.com/Computational-Pharmacology/epi-stack.git ~/.gemini/config/plugins/epi-stack
```

Works out of the box using `profiles/default-profile.md`. To tailor it to your discipline or juggle multiple studies without editing any skill:

1. Run **`/epi-setup`** to create your global defaults (`~/.gemini/config/epi-stack/user-profile.md`), a named study profile (`~/.gemini/config/epi-stack/studies/<slug>.md`), or a project-local profile (`<workspace>/.agents/epi-profile.md`).
2. Start tasks with **`/epi-mode <task>`** or invoke a specialist directly:
   - `/epi-setup` — configure study design, data source, coding jurisdiction, glossary, visual house style, disclosure rules, and review models; supports `list`, `use <slug>`, `clone`, `export`, and `quick`.
   - `/epi-mode` — entry router that resolves your study profile chain, enforces bootstrap gates, and routes cleanly.
   - `/epi-cohort` — grill-first cohort/design specification, Decision Log, boundary fixtures, and STROBE/RECORD attrition table.
   - `/epi-code` — lean R/Python/SQL/Stata/SAS implementation, boundary invariants, tiered TDD, and 4-phase systematic debugging.
   - `/epi-analysis` — estimand-first modelling, causal/prediction/MI/survey checks, primary vs. sensitivity separation, and number reconciliation.
   - `/epi-viz` — publication-grade figures with glossary-consistent styling, disclosure checks, and rendered image + vector verification.
   - `/epi-review` — read-only, evidence-only audit across `spec`, `method`, `data`, and `bloat` lenses (single-model or cross-model via Antigravity `swarm`).

## Multi-Study Profile Resolution

User profiles live outside the plugin directory (`~/.gemini/config/epi-stack/`) so plugin updates never overwrite your studies. See [references/bootstrap.md](./references/bootstrap.md) for the exact lookup order (`explicit slug > workspace .agents/epi-profile.md > user-profile > default-profile`) and `extends:` inheritance rules.
