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

## Deep dive — derivations, edge cases and decision rules

### What traversal buys that similarity cannot, and what it costs

Vector retrieval answers "what text resembles this question"; graph traversal answers "what is connected to this entity, through which typed relationships, within how many hops". The difference is compositional: a two-hop question — which suppliers provide components used in products affected by this recall — requires joining three facts that may never co-occur in one chunk, so no chunk embedding can rank the answer highly because the answer is not a passage, it is a path. Formally, local GraphRAG retrieves a neighbourhood $N_k(e)$ of matched entities $e$ within $k$ hops and conditions generation on its nodes, edges and provenance chunks; global GraphRAG instead precomputes community summaries and map-reduces partial answers over them. Community detection via the Leiden algorithm optimises modularity, roughly

$$Q = \frac{1}{2m}\sum_{ij}\left[A_{ij} - \frac{k_i k_j}{2m}\right]\delta(c_i,c_j),$$

rewarding partitions where entities link densely within communities and sparsely between them, which is why summaries align with topical clusters rather than arbitrary slices. The cost structure is inverted relative to plain RAG: extraction runs an LLM over every chunk at index time, so indexing cost scales with corpus size and re-indexing on document updates must maintain entity identity, while query-time cost for global questions scales with the number of communities summarised.

Extraction quality compounds multiplicatively along paths. If entity extraction precision is 0.95 and relation extraction precision is 0.90, a two-hop path relying on two relations and three entities is fully correct with probability around $0.95^3 \times 0.90^2 \approx 0.69$ under independence — before entity resolution merges or splits nodes wrongly. That arithmetic is why provenance matters: every edge should point back to its source chunk so answers can cite text, and why graph answers need the same groundedness checking as chunk answers, with the graph treated as a retrieval aid rather than a source of truth.

### Sensitivity analysis (hypothetical)

Hypothetically, index 50,000 incident and supplier documents. Plain hybrid RAG answers factoid questions at 0.86 accuracy, multi-hop connection questions at 0.52, and global theme questions at 0.44. Adding graph expansion — retrieve chunks, add one-hop neighbouring entities and their chunks, rerank — lifts multi-hop to 0.68 with factoid unchanged, for about 1.8× index-time cost. Full GraphRAG with community summaries lifts global questions to 0.71 and multi-hop to 0.72, but indexing costs roughly 6× plain chunking due to extraction calls, and a 5% monthly document churn forces continual re-extraction and entity re-resolution. Sensitivity to extraction model choice is high: a cheaper extractor dropping relation precision from 0.90 to 0.82 erases most of the multi-hop gain, because spurious edges create confident wrong paths that reranking cannot distinguish from real ones. The decision therefore hinges on measured question mix: if global and multi-hop questions are under a tenth of traffic, the expensive index serves a rounding error.

### Edge cases and failure analysis

Entity resolution is the failure centre: "Mercury" the element, planet and bank; subsidiaries sharing names with parents; people with identical names in different regions. Over-merging creates super-nodes that connect everything to everything, making traversal meaningless; under-merging fragments one entity into many, breaking paths. Hallucinated relations from extraction are worse than missing ones because they are asserted with graph authority. Temporal validity is usually absent — an edge true in 2023 ("X is CEO of Y") persists after it stops being true, and traversal has no notion of as-of. Permissions cut across the graph awkwardly: an entity node may be visible while some of its edges derive from restricted documents, so traversal must filter edges by provenance ACL, not just nodes. Scale brings hub nodes — a country, a common product — whose neighbourhoods explode combinatorially at two hops, requiring degree caps or typed-edge restrictions.

### Decision rules

- Adopt graph methods only after measuring question mix; require a meaningful share of multi-hop or global questions to justify extraction cost.
- Start with hybrid expansion — vector retrieval plus one-hop graph neighbours — before committing to full community-summary GraphRAG.
- Store provenance from every node and edge to source chunks, enforce ACLs at edge level, and cite chunks, not graph assertions.
- Budget for entity resolution as a first-class component with its own precision/recall measurement; it is not a preprocessing detail.
- Cap traversal by hops, degree and edge types, and timestamp edges so as-of queries can exclude expired relations.
- Re-extract incrementally on document change and version the graph, so stale communities are detectable rather than silent.

### Sources

- Edge et al., "From Local to Global: A Graph RAG Approach to Query-Focused Summarization" — https://arxiv.org/abs/2404.16130
- Microsoft GraphRAG project — https://github.com/microsoft/graphrag

## Cheat sheet
- Graph = entities + typed edges + provenance.
- Local: traverse neighbourhoods. Global: community summaries map-reduce.
- Extraction precision and entity resolution decide quality.
- Justify with question taxonomy and A/B versus vector RAG.
- False merges worse than duplicates for people entities.
