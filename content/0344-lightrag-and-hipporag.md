---
title: LightRAG and HippoRAG
group: Latest — Dec 2026 update
order: 344
---
# LightRAG and HippoRAG

## Definition

LightRAG (HKUDS, 2024) is a graph-based RAG system that extracts entities and relationships into a knowledge graph, then retrieves at two levels: *low-level* retrieval matches specific entities and their immediate relations for detail questions, while *high-level* retrieval matches abstract themes and relationship keywords for conceptual questions. HippoRAG (Ohio State, NeurIPS 2024) is a neurobiologically inspired design: an LLM extracts schemaless (subject, predicate, object) triples into a knowledge graph, and retrieval runs Personalized PageRank (PPR) seeded from entities recognised in the query, spreading activation across the graph the way hippocampal indexing is hypothesised to support associative memory. HippoRAG 2 (2025) adds passage nodes into the graph and improves factual recall alongside multi-hop reasoning.

## Intuition

Both systems answer the same complaint about plain vector RAG: a question whose answer requires connecting facts in different documents ("which director of the company that acquired X also sits on Y's board?") retrieves passages similar to the question, not the chain of facts. A graph makes the chain explicit. LightRAG's bet is that queries come in two flavours — specific and thematic — and one retrieval mode serves both badly. HippoRAG's bet is that multi-hop retrieval should be a single graph-propagation step rather than iterative LLM-driven hopping: seed the entities you recognise, let PageRank diffuse, and read off the most activated passages.

## How it works / Formal theory

**LightRAG indexing:** chunk documents, LLM-extract entities/relations with descriptions, deduplicate by merging profiles, embed entity and relation descriptions for vector lookup. **Query:** the LLM extracts low-level keywords (specific entities) and high-level keywords (themes) from the question; low-level keywords retrieve matching entities plus their one-hop relations and source chunks, high-level keywords retrieve matching relations and their connected entities. Results are merged, truncated to a token budget, and passed to the generator. Incremental updates insert new entities/relations without rebuilding the graph — a practical advantage over full GraphRAG re-indexing.

**HippoRAG indexing:** open information extraction produces triples; synonymy edges connect near-duplicate entity nodes (embedding similarity above a threshold, 0.8 in the paper). **Query:** named-entity recognition on the question, link mentions to graph nodes, then Personalized PageRank:

```
PPR:  r = (1 - d) · s + d · Aᵀ D⁻¹ r
s = seed distribution over query entities, d ≈ 0.5 in HippoRAG
passage score = sum of PPR mass on entities contained in the passage
```

Top-ranked passages go to the reader LLM. The paper reported large multi-hop gains (up to ~20 points on some benchmarks versus strong iterative-retrieval baselines) with retrieval 10–30× cheaper than iterative LLM hopping, because one PPR run replaces several rounds of LLM calls. Those are benchmark numbers on datasets like MuSiQue and 2WikiMultihopQA; expect smaller deltas on messy enterprise corpora where extraction quality dominates.

## Diagram

```text
+--------------------------------------------------------------------+
| LightRAG and HippoRAG                                              |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 1. LightRAG: low-level (entities) + high-level (themes) keyword    |
| retrieval over an incrementally updatable graph                    |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 2. HippoRAG: schemaless triples + synonymy edges + Personalized    |
| PageRank seeded by query entities                                  |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 3. PPR: r = (1-d)s + dADr; passage score aggregates entity mass    |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 4. Both live or die on extraction quality                          |
+--------------------------------------------------------------------+
```


## Worked example (hypothetical)

Hypothetical toy graph: entities {Maya Chen, Northwind, Helios Labs, Priya Nair, Vertex Fund} with edges Maya→CEO-of→Northwind, Northwind→acquired→Helios Labs, Priya→founded→Helios Labs, Priya→partner-at→Vertex Fund. Question: "Who founded the company Northwind acquired, and where do they work now?" NER seeds {Northwind}. PPR with d=0.5 spreads mass: Helios Labs gets strong activation (one hop), Priya Nair next (two hops via founded), Vertex Fund weaker (three hops). Passages mentioning Priya and Vertex rank above generic Northwind passages, so the reader sees the full chain in one retrieval. In LightRAG terms, "Northwind acquisition" is a low-level keyword hitting the acquired relation, while a question like "what is Northwind's M&A strategy?" would route through high-level keywords to thematic relations instead.

## Comparisons & trade-offs

| System | Retrieval mechanism | Multi-hop | Thematic Qs | Update cost | Main dependency |
|---|---|---|---|---|---|
| Vector RAG | Embedding similarity | Weak | Weak | Low | Chunking quality |
| LightRAG | Dual-level entity/relation vectors | Moderate | Good | Low (incremental) | Extraction + keyword quality |
| HippoRAG | PPR over triple graph | Strong | Weak–moderate | Moderate | Triple extraction, entity linking |
| GraphRAG | Community summaries | Moderate | Strong | High | Summarisation budget |

## Failure modes & traps

- **Extraction recall is the ceiling.** If the triple (Northwind, acquired, Helios) was never extracted, no amount of PageRank finds the chain. Audit extraction on a labelled sample before tuning retrieval.
- **Hub nodes hijack PPR.** Highly connected entities (a country, a common surname) absorb activation and flood results; degree normalisation and seed weighting matter.
- **Synonymy edges cut both ways.** Threshold too low merges distinct entities; too high fragments one entity into islands that PPR cannot cross.
- **LightRAG keyword extraction errors.** If the LLM mislabels a specific entity as a high-level theme, retrieval returns abstractions when the user wanted a fact.
- **Benchmark transfer.** Multi-hop QA datasets have clean entity chains; real corpora have pronouns, tables and implied relations that extraction misses.

## Interview follow-ups

**Q: Why PPR instead of iterative retrieval?** A: One propagation step explores all paths simultaneously at graph-algorithm cost, versus an LLM call per hop with compounding query-rewrite errors. The trade-off is no reasoning about which path matters — PPR is purely structural.

**Q: How do you choose the damping factor?** A: Lower d keeps mass near seeds (precision, shallow hops); higher d diffuses further (recall, more hub contamination). Tune on multi-hop questions with known hop counts; HippoRAG's 0.5 is a starting point, not a law.

**Q: LightRAG vs HippoRAG for a product?** A: LightRAG if questions mix detail and themes and the corpus updates often; HippoRAG if multi-hop factual chaining is the core workload and you can invest in extraction quality.

**Q: How do you debug a wrong answer?** A: Check in order: was the fact extracted, was the query entity linked, did PPR rank the right passage in top-k, did the reader use it. Each stage needs its own logged artefact.

## Cheat sheet

- LightRAG: low-level (entities) + high-level (themes) keyword retrieval over an incrementally updatable graph.
- HippoRAG: schemaless triples + synonymy edges + Personalized PageRank seeded by query entities.
- PPR: `r = (1-d)s + d·AᵀD⁻¹r`; passage score aggregates entity mass.
- Both live or die on extraction quality; measure it separately from retrieval.
- Graph retrieval complements, not replaces, passage-level evidence for citation.
