---
title: GraphRAG and LazyGraphRAG
group: Latest — Dec 2026 update
order: 343
---
# GraphRAG and LazyGraphRAG

## Definition

GraphRAG (Microsoft Research, 2024) is retrieval-augmented generation where the corpus is first converted into a knowledge graph: an LLM extracts entities and relationships from text chunks, entities become nodes, relationships become weighted edges, and a community-detection algorithm (Leiden) partitions the graph into hierarchical communities. Each community gets an LLM-written summary. At query time the system answers either by *local search* — starting from entities mentioned in the question and walking their neighbourhood — or by *global search* — map-reducing over community summaries to answer corpus-wide thematic questions. LazyGraphRAG (2024) keeps the graph extraction but defers community summarisation until query time, using cheap noun-phrase extraction at index time and spending LLM calls only on communities relevant to an actual question.

## Intuition

Vector RAG retrieves passages that resemble the question. That works for "what does clause 4.2 say?" and fails for "what are the main themes across these 10,000 incident reports?" because no single passage resembles the answer. GraphRAG pre-computes the corpus's structure so thematic questions become lookups over summaries of clusters, and multi-hop questions become graph walks. The price is paid at indexing: extraction and summarisation over the whole corpus before the first question arrives. LazyGraphRAG is the observation that most communities are never queried, so summarising all of them upfront is mostly wasted spend.

## How it works / Formal theory

Indexing pipeline: (1) chunk documents (Microsoft's reference implementation defaults to ~1,200-token chunks); (2) LLM extracts entities, relationships and claims per chunk, often with multiple "gleaning" passes to catch missed entities; (3) merge duplicate entities by name/type; (4) run hierarchical Leiden community detection, producing levels from fine-grained clusters up to a handful of top-level communities; (5) summarise each community bottom-up, so parent summaries incorporate child summaries. Query paths:

- **Local search:** extract entities from the question, pull their text units, relationships and community reports into context, ranked by relevance.
- **Global search:** split community reports at a chosen level into batches, generate partial answers with a helpfulness score (0–100) per batch, then reduce the top-scored partials into a final answer.
- **DRIFT / basic search** variants blend local seeds with community context.

Cost model, with `C` chunks, `E` extracted entities and `M` communities:

```
Index cost  ≈ C × (extraction tokens) + M × (summary tokens)
Global query cost ≈ (reports at level L / batch size) LLM calls + 1 reduce call
LazyGraphRAG index cost ≈ noun-phrase extraction (no LLM summaries)
LazyGraphRAG query cost ≈ relevance-ranked community summarisation on demand
```

Microsoft reported LazyGraphRAG indexing at roughly 0.1% of GraphRAG's cost with comparable quality on global questions in their evaluations — treat that as a vendor-reported figure for their benchmarks, not a guarantee for your corpus. The structural point stands regardless: summarisation moves from O(all communities) upfront to O(queried communities) per question, so it wins when query volume is low relative to corpus size and loses its edge when the same communities are hit repeatedly without caching.

## Diagram

```text
+--------------------------------------------------------------------+
| GraphRAG and LazyGraphRAG                                          |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 1. Pipeline: chunk -> extract entities/relations -> merge ->       |
| Leiden communities -> hierarchical summaries                       |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 2. Local search = entity neighbourhood                             |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 3. LazyGraphRAG: cheap index, summarise queried communities on     |
| demand                                                             |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 4. Keep entity->source-chunk provenance or answers become          |
| unverifiable                                                       |
+--------------------------------------------------------------------+
```


## Worked example (hypothetical)

Hypothetical: 40,000 support tickets, ~500 tokens each, 20M tokens total. Chunking at 1,200 tokens gives ~17,000 chunks. Extraction at roughly 1.5× input tokens in combined prompt+output means ~30M tokens of LLM work before any summary exists. If Leiden finds 800 leaf communities rolling up to 60 top-level ones, summarising all levels might add another 5M tokens. A global question ("what failure themes dominate Q3?") map-reduces over 60 top-level reports: perhaps 6 batch calls plus a reduce call, ~80k tokens per question. If the team asks 20 such questions a month, LazyGraphRAG's on-demand summarisation of maybe 30 relevant communities per question is far cheaper than maintaining full summaries; if they ask 2,000, precomputed summaries amortise and lazy re-summarisation (uncached) becomes the expensive option. The decision variable is queries-per-community, not corpus size alone.

## Comparisons & trade-offs

| Approach | Index cost | Global/thematic Qs | Specific fact Qs | Freshness |
|---|---|---|---|---|
| Vector RAG | Low (embeddings) | Poor | Good | Easy incremental |
| GraphRAG | Very high (extraction + summaries) | Strong | Good via local search | Painful; graph rebuilds |
| LazyGraphRAG | Low–moderate | Strong, slower first hit | Good | Easier; summaries on demand |
| Long-context stuffing | None | Good if corpus fits | Good | Trivial, but per-query cost scales with corpus |

## Failure modes & traps

- **Extraction errors compound.** A hallucinated relationship becomes a graph edge, then part of a community summary, then "evidence" in answers. There is no chunk-level citation to check unless you keep provenance links from entities back to source text units.
- **Entity resolution failures.** "Acme Ltd", "Acme" and "ACME Corp" as three nodes fragment the graph and split communities; aggressive merging creates false hubs.
- **Community summaries go stale silently.** New documents change the graph, but old summaries still answer global questions with last quarter's themes.
- **Global search cost surprises.** Map-reduce over hundreds of reports per question is 10–50× a vector RAG query; teams discover this on the invoice.
- **Using it for lookup questions.** If 95% of questions are specific-fact retrieval, you paid graph prices for vector-RAG value.

## Interview follow-ups

**Q: When does GraphRAG beat vector RAG?** A: When questions are corpus-wide (themes, patterns, "how do X and Y relate across documents") or multi-hop over entities, and the corpus is stable enough to amortise indexing. For pinpoint fact lookup, vector or hybrid search is cheaper and fresher.

**Q: How do you keep the graph fresh?** A: Incremental extraction for new chunks, periodic community re-detection, and summary invalidation for communities whose membership changed materially. Track summary version and source-document timestamps; if churn is high, prefer LazyGraphRAG so summaries are generated from current graph state.

**Q: How would you evaluate global search?** A: No gold passages exist, so use comprehensiveness/diversity/empowerment-style rubric judging (as in the GraphRAG paper) plus human spot checks, and compare against a long-context or map-reduce-over-chunks baseline at equal token budget.

**Q: What breaks first at 10× corpus size?** A: Extraction cost and entity merging. Mitigations: smaller/cheaper extraction models, noun-phrase-first lazy indexing, and sampling-based community summarisation.

## Cheat sheet

- Pipeline: chunk → extract entities/relations → merge → Leiden communities → hierarchical summaries.
- Local search = entity neighbourhood; global search = map-reduce over community reports with scored partial answers.
- LazyGraphRAG: cheap index, summarise queried communities on demand; wins at low queries-per-community.
- Keep entity→source-chunk provenance or answers become unverifiable.
- Cost drivers: extraction tokens at index, reports-per-question at query.
