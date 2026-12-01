---
name: epi-graph
description: >-
  Design, build, validate, query, and model graph and network data structures for
  epidemiology, biostatistics, and data science: contact-tracing and transmission networks,
  spatial and neighbourhood adjacency graphs, patient-facility or referral networks,
  bipartite and heterogeneous graphs, Neo4j/Cypher, NetworkX/igraph/rustworkx, graph
  feature engineering, community detection, centrality, and leakage-free graph machine
  learning / GNNs / link prediction (PyTorch Geometric, DGL). Automatically activate for
  graph engineering, network construction, graph databases, or graph ML; use epi-viz for
  statistical plots or editorial causal DAG/flowchart diagrams.
---

# Epi Graph (Graph Engineering & Network Analysis)

Build, validate, and model epidemiological, spatial, relational, and general data-science graphs without silent topology bugs or data leakage.

Run [bootstrap.md](../../references/bootstrap.md), then read [principles.md](../../references/principles.md) (§1, §2, §3, §4) and [output-contracts.md](../../references/output-contracts.md) (§1, §3b, §5) if not already loaded this turn.

## Language & Layout Selection

- **Polyglot split:** When the analyst or project uses **both Python and R**, default to **Python** (`networkx`, `igraph`, `rustworkx`, `polars`/`duckdb` edge tables, `neo4j`/Cypher, `torch_geometric`) for graph construction, ETL, querying, and graph ML (`preprocessing/` & `analysis/`), writing tidy node/edge/metric Parquet or CSV tables to `outputs/` so **R** (`ggraph`/`ggplot2`) or editorial SVG (`epi-viz`) handles publication figures. Single-language projects stay in their chosen language.
- Keep file count minimal: place graph builders and micro-graph boundary tests in `preprocessing/`, graph analytics/GNN models in `analysis/`, and clean node/edge tables and metrics in `outputs/` (or honour an existing repo's layout).

## Phase 1: Lock Graph Schema & Semantics in the SAP (Before Coding)

Resolve and record in the live SAP (`sap.md` or `graph-spec.md`, Contract §3b + §2E):
1. **Node Types & Canonical IDs:** Exact entity types (e.g. person, household, case, facility, provider, region/postcode, event, feature) and authoritative identifier namespace (e.g. `person_id`, `facility_id`, `region_id`, FIPS/postcode, or standard ontology codes). Never mix identifier versions without an explicit mapping table.
2. **Edge Semantics:** Typed relations, directed vs undirected, self-loop rule (allowed vs forbidden), multi-edge vs collapsed-edge aggregation rule (e.g. sum counts, max weight, earliest timestamp), and edge-weight scale/direction (higher = stronger tie vs shorter distance).
3. **Temporal Validity:** Record `valid_from` / `valid_to` (or contact/event timestamp) on dynamic edges so downstream splits and queries never leak future connections.
4. **Unit & Sampling Frame:** Clarify whether the graph represents a complete population/network or a sampled cohort/surveillance extract, and whether missing edges mean "known absent" or "unobserved".

## Phase 2: Build with Structural Invariants & Micro-Graph Tests

Apply the 7-Rung Decision Ladder (`principles.md` §2 — prefer native `polars`/`duckdb`/SQL edge aggregation and established graph libraries over custom graph loops) and enforce ingest invariants:
- **String IDs only:** Parse all node and edge IDs strictly as strings (preserve leading zeros in geographic/postcode/FIPS, facility, or classification codes).
- **Mandatory runtime assertions:**
  - Zero orphan edges (100% of `src_id` and `dst_id` exist in the node table).
  - Exact node/edge counts reconciled before and after deduplication, filtering, or bipartite projection (`Explain the Number`).
  - Explicit self-loop count, parallel-edge count, connected-component count, isolated-node count, and degree distribution summary (`min`, `median`, `p95`, `max`).
  - Temporal invariant: `valid_from <= valid_to` and zero post-cutoff edges in baseline/training snapshots.
- **Red-Green micro-graph fixture:** For non-trivial builders or projections, build a compact synthetic micro-graph (6–12 nodes) testing orphan-edge rejection, duplicate/multi-edge collapsing, directed vs undirected symmetry, temporal cutoff filtering, and isolated-node retention.

## Phase 3: Network Analytics & Leakage-Free Graph ML

- **Descriptive network metrics & projections:**
  - For bipartite projections (e.g. person–facility → facility–facility, case–location → case–case, user–item → item–item), account for hub degree inflation (use normalised/weighted projections such as Newman/cosine/hypergeometric rather than raw unweighted co-occurrence counts).
  - State component scope (full graph vs giant component) for path-based metrics (betweenness, closeness, diameter) and compare communities/motifs against an appropriate null model (e.g. degree-preserving configuration model) when claiming structure.
- **Graph ML, Node Classification & Link Prediction (Zero Leakage):**
  - Use **temporal splits** (predict future links/events from past snapshots) or **inductive node/entity splits** (e.g. unseen nodes/regions/facilities) matching deployment — never claim a random transductive edge split proves cold-start generalisation.
  - Compute **all** structural features (node embeddings, PageRank, centrality, degrees, common neighbours, scaling) and negative sampling **strictly on the training graph** — never on the full graph containing validation/test edges.
  - **Inverse-edge leakage guard:** For symmetric relations (undirected pairs `(A, B)` and `(B, A)`), assign both directions to the exact same split fold.
  - **Evaluation:** Report both **AUROC** and **AUPRC** (and ranking metrics like Hits@K / MRR where appropriate) under realistic hard/degree-matched negative sampling alongside easy random negatives, stratified by warm-start vs cold-start nodes; fix seeds for sampling, splits, and GNN training.

## Phase 4: Disclosure Control & Delivery

- When Sensitive Data Mode is active or `disclosure_rule` applies: never export raw person-node graphs, ego-networks, or low-degree subgraphs that can re-identify individuals; work on aggregate entity/regional graphs or synthetic fixtures and return Contract §5b (**Private Run Handoff**).
- Deliver Contract §3b, §5 (**Verification Evidence Block**), and reconciled node/edge/metric provenance.
