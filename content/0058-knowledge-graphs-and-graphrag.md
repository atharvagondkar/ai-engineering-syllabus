---
title: Knowledge graphs and GraphRAG
group: TRACK B — AI foundations, LLMs, RAG, agents & evals
order: 58
---
# Knowledge graphs and GraphRAG

> B5. Search, RAG and knowledge systems [P0/L2, P1/L3]

## Definition
A knowledge graph represents entities (people, products, accounts, concepts) as nodes and typed relationships as edges, enabling traversal queries that text search cannot answer directly. GraphRAG combines graph structure with retrieval-augmented generation: extracting entities and relationships from documents, building communities and summaries, and using graph traversal plus text chunks as model context.

## Intuition
Text search finds documents mentioning words; a graph knows that this account owns that subsidiary, which uses this product, which had that incident. Questions about connections, paths, and aggregates over a corpus — "which suppliers are exposed to this component?" — are graph questions. GraphRAG's bet is that precomputing structure beats hoping chunks contain the whole chain.

## How it works / Formal theory
Construction: extract entities and relations from chunks with an LLM or NLP pipeline, resolve duplicates (entity resolution: "IBM", "International Business Machines"), and store nodes/edges with provenance to source chunks. Microsoft's GraphRAG approach additionally detects communities (Leiden clustering) and pre-generates community summaries, enabling global questions ("what are the main themes in these reports?") via map-reduce over summaries, while local questions traverse neighbourhoods of matched entities.

```
local query: match entities -> traverse k hops -> collect nodes/edges/chunks -> answer
global query: community summaries -> partial answers -> reduce to final synthesis
cost driver: extraction LLM calls over every chunk at index time
```

Quality hinges on extraction precision and entity resolution; a graph with duplicated or hallucinated edges produces confident wrong traversals. Hybrid designs keep vector search for text relevance and use the graph for expansion: retrieve chunks, add neighbouring entities and their chunks, then rerank.

## Diagram

```text
+--------------------------------+
| Documents                      |
+--------------------------------+
                 |
                 v
+--------------------------------+
| Extract entities + relations   |
+--------------------------------+
                 |
                 v
+--------------------------------+
| Knowledge graph + chunks       |
+--------------------------------+
                 |
                 v
+--------------------------------+
| Traverse / community summaries |
+--------------------------------+
                 |
                 v
+--------------------------------+
| GraphRAG answer                |
+--------------------------------+
```

## Worked example
Hypothetical: investigating supplier risk across 5,000 procurement documents. Vector RAG answers "which suppliers provide component X" partially, missing second-tier suppliers mentioned only in subcontracts. A graph built from contracts — supplier → supplies → component, supplier → subcontracted → supplier — answers with a two-hop traversal, listing 14 exposed suppliers with provenance to contract clauses. Extraction cost was significant (LLM pass over all chunks) and entity resolution needed a curated alias table for the top 500 suppliers, but the question class was simply unanswerable by chunk similarity alone.

## Comparisons & trade-offs
| Approach | Strength | Weakness |
|---|---|---|
| Vector RAG | Simple, cheap, robust | Multi-hop and global questions weak |
| GraphRAG local | Relationship traversal, provenance | Extraction cost, resolution errors |
| GraphRAG global | Corpus-wide themes/summaries | Summary staleness, index cost |
| Curated knowledge graph | Precise, governed | Slow to build, narrow coverage |
| Hybrid graph+vector | Best coverage | Most complexity to operate |

## Failure modes & traps
- Building a graph because it is fashionable, for questions chunk search already answers.
- Hallucinated extraction edges treated as facts; provenance and confidence ignored.
- Entity resolution failures splitting one entity into five nodes.
- Graph stale relative to documents; updates require re-extraction pipelines.
- Global summaries smoothing over contradictions in source material.
- No evaluation comparing graph versus plain RAG on the same questions.

## Practical playbook
Start from question taxonomy: sample real user questions and classify how many need multi-hop traversal, aggregation, or global synthesis versus simple lookup. If that share is small, invest in hybrid search and reranking instead. Where graphs earn their place, scope extraction to high-value entity types and relationships rather than everything, and measure extraction precision/recall on hand-labelled samples before scaling. Keep provenance on every edge so answers can cite the clause that asserted a relationship, and expose confidence so weak edges are flagged. Design update paths: new documents trigger incremental extraction and community refresh, with versioning so answers are reproducible. Evaluate end to end against strong vector RAG baselines on multi-hop and global question sets; publish the comparison internally so the graph's ongoing cost stays justified by measured lift.

Governance matters as much as algorithms: who may assert or correct relationships, how disputes between sources resolve, and which system is authoritative for which entity types. A graph that silently merges a CRM record with a same-named person from chat creates privacy and correctness incidents. Treat entity resolution thresholds conservatively in people-related graphs, preferring duplicate nodes over false merges.

Budget honestly for the graph lifecycle: initial extraction is the visible cost, but entity-resolution review, schema evolution as new relationship types appear, and re-extraction when models improve are recurring. Teams that staff only the build end up with a decaying graph whose answers slowly diverge from source documents. A named graph owner, quality dashboards for orphan nodes and low-confidence edges, and a deprecation path for stale subgraphs keep the asset trustworthy. If that ownership cannot be funded, a simpler retrieval system is the responsible choice.

## Interview follow-ups
**Q1: When does GraphRAG beat vector RAG?** Multi-hop relationship questions and corpus-wide global questions; simple lookup rarely justifies it.
**Q2: Biggest construction risk?** Extraction errors and entity resolution; hallucinated or split entities corrupt traversals.
**Q3: Local versus global search in GraphRAG?** Local traverses entity neighbourhoods; global map-reduces over community summaries.
**Q4: How do you keep the graph fresh?** Incremental extraction on document change, versioned builds, provenance per edge.
**Q5: Cost concern?** LLM extraction over every chunk at index time; scope entity types and measure lift before scaling.

## Cheat sheet
- Graph = entities + typed edges + provenance.
- Local: traverse neighbourhoods. Global: community summaries map-reduce.
- Extraction precision and entity resolution decide quality.
- Justify with question taxonomy and A/B versus vector RAG.
- False merges worse than duplicates for people entities.
