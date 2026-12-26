---
title: Agentic RAG and GraphRAG
group: Latest — Dec 2026 update
order: 254
---
# Agentic RAG and GraphRAG

> L4. RAG & retrieval engineering (2026)

## Definition

Agentic RAG gives the model control over retrieval as a tool-using loop: it decides what to search, reformulates queries, follows up on partial evidence, and stops when it can answer — instead of one fixed retrieve-then-generate pass. GraphRAG builds a knowledge graph from the corpus (entities, relationships, community summaries, as in Microsoft's GraphRAG) and retrieves over graph structure, excelling at global, thematic questions ("what are the main risk themes across these reports?") that chunk retrieval answers poorly.

## Intuition

Single-pass RAG assumes one query retrieves everything needed. Multi-hop questions break that assumption: "Which vendor supplies the component that failed in the March incident, and what is their contract renewal date?" needs the incident report first, then the component, then the vendor, then the contract — each hop's query depends on the previous answer. Agentic RAG loops until evidence suffices. GraphRAG attacks a different gap: questions about the corpus as a whole, where no single chunk contains the answer and top-k similarity returns five similar fragments instead of a synthesis.

## How it works / Formal theory

Agentic loop: plan sub-questions → search (hybrid retrieval as a tool) → assess evidence sufficiency → reformulate/follow up → answer with citations, bounded by step and cost budgets. Variants: query decomposition upfront, iterative refinement (self-RAG style reflection tokens are the research version), and router patterns choosing among retrievers (vector, SQL, graph, web). The sufficiency check is the crux: an explicit "can I answer each sub-question from retrieved evidence?" step, with citations required per claim, prevents both premature answers and endless searching.

GraphRAG pipeline: LLM extracts entities/relationships from chunks into a graph; community detection (Leiden) clusters entities; each community gets an LLM-written summary. Query modes: local search (entity-centred neighbourhood + source chunks) for specific questions, global search (map-reduce over community summaries) for thematic ones. Costs are real: graph construction is an LLM pass over the corpus, updates require re-extraction, and global queries spend tokens across many summaries.

```
agentic:  while not sufficient(evidence) and steps < N:
              q = next_query(plan, evidence); evidence += search(q)
graph:    corpus -> entities/edges -> communities -> summaries
          local query: entity -> neighbourhood -> chunks
          global query: map(summaries) -> reduce -> answer
```

Decision rule: default to strong hybrid retrieval; add agentic looping when questions are multi-hop or underspecified; add graph when questions are global/thematic or relationship traversal is the query ("all subsidiaries of X that share directors with Y"). Measure on question-class slices — agentic and graph layers must beat the baseline on their target slice enough to pay latency and cost multipliers (agentic typically 3–10× tokens of single-pass).

## Diagram

```text
  agentic RAG:        GraphRAG:
  [plan queries]      docs --> [entities+relations graph]
   -> retrieve ->          -> community summaries
   -> judge gaps ->        -> query: local (entity) or
   -> retrieve again          global (theme) traversal
   -> answer               -> answer with provenance
  both trade latency/cost for multi-hop completeness
```

## Worked example

Hypothetical: investigative assistant over 50k news and filing documents. Baseline hybrid RAG: factoid questions 88% accuracy, multi-hop 54%, global/thematic 41%. Agentic loop with decomposition and sufficiency checks: multi-hop 54% → 76%, at 4.2× token cost and 25 s median latency — acceptable for analyst use, routed only when the classifier detects multi-hop intent. GraphRAG global search: thematic 41% → 73%, but index build cost $1,900 in extraction calls and weekly refresh complexity; local search roughly matched hybrid retrieval, so graph is used only for global queries. Router sends factoid → hybrid, multi-hop → agentic, thematic → graph-global. Blended cost stays sane because expensive paths serve the minority of queries that need them.

## Comparisons & trade-offs

| Approach | Question class it wins | Cost/latency | Complexity |
|---|---|---|---|
| Single-pass hybrid RAG | Factoid, single-hop | 1× | Low |
| Agentic RAG loop | Multi-hop, underspecified | 3–10× tokens, slower | Medium: budgets, sufficiency |
| GraphRAG local | Entity/relationship lookup | Index build + query | High: extraction pipeline |
| GraphRAG global | Thematic, corpus-wide synthesis | Map-reduce token spend | High |
| Text-to-SQL / structured tools | Aggregations, exact filters | Low per query | Schema/semantic layer |
| Router over all above | Mixed real traffic | Pays per class | Classifier + eval per slice |

## Failure modes & traps

- Agentic loop without sufficiency criteria or budgets: searches forever, or answers from the first plausible chunk.
- Decomposition errors compounding: wrong sub-question, diligently researched. Verify intermediate findings before building on them.
- Graph extraction noise: hallucinated entities/edges become authoritative-looking structure; sample-audit extraction quality.
- Stale graph: corpus updates but graph/summaries lag, answers cite a world that changed. Budget refresh pipelines or do not build the graph.
- Using GraphRAG global search for factoid questions: expensive, vague answers where a chunk lookup was exact.
- Citation drift in synthesis: claims in the final answer not traceable to retrieved evidence, especially after map-reduce summarisation.

## Interview follow-ups

**Q1. When does agentic RAG beat single-pass?** Multi-hop and underspecified questions where later queries depend on earlier evidence. For factoid traffic it mostly adds cost and latency; route by question class.

**Q2. What problem does GraphRAG solve that vector search does not?** Global/thematic synthesis and relationship traversal across the corpus, via entity graph plus community summaries with map-reduce querying.

**Q3. How do you stop the agentic loop?** Sufficiency check per sub-question with citation requirements, plus step/cost/time budgets in the harness and escalation when evidence stays thin.

**Q4. GraphRAG costs to budget?** LLM extraction over the corpus at build, refresh on updates, global-query token spend, and extraction-quality auditing. Justify against thematic-question volume.

**Q5. How do you evaluate these layers?** Golden sets sliced by question class (factoid/multi-hop/global), accuracy and citation correctness per slice, cost/latency per class; each layer must win its slice.

## Cheat sheet

- Single-pass hybrid = baseline; agentic loop for multi-hop; graph for global/relational.
- Sufficiency checks + budgets bound the agentic loop; citations per claim.
- GraphRAG: entities/edges → communities → summaries; local vs global search modes.
- Route by question class so expensive paths serve minority traffic.
- Extraction noise and graph staleness are the standing costs; audit both.
