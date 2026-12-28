---
title: RAPTOR and hierarchical summarisation retrieval
group: Latest — Dec 2026 update
order: 350
---
# RAPTOR and hierarchical summarisation retrieval

## Definition

RAPTOR (Recursive Abstractive Processing for Tree-Organized Retrieval; Sarthi et al., 2024) builds a tree over a corpus by recursively clustering text chunks by embedding similarity and summarising each cluster with an LLM, then clustering and summarising the summaries, until a small set of top-level summaries remains. All nodes — original chunks and summaries at every level — are embedded into one index. At query time, retrieval can pull a leaf chunk for a specific fact or a high-level summary node for a thematic question, matching the abstraction level of the question to the abstraction level of the evidence. Hierarchical summarisation retrieval is the general pattern; RAPTOR is its best-known instantiation.

## Intuition

Flat chunk retrieval has a granularity problem: chunks are the right size for facts and the wrong size for "what is this 300-page report arguing overall?" No chunk contains the theme, so similarity search returns fragments. RAPTOR pre-builds the missing abstraction layers. A question about overall argument matches a top-level summary; a question about a specific figure matches a leaf; a question spanning both retrieves a mix. It is the same reason books have chapters and abstracts — navigation at multiple resolutions.

## How it works / Formal theory

Construction: (1) chunk documents (~100-token chunks in the paper); (2) embed chunks, reduce dimensionality (UMAP), cluster with Gaussian mixture models allowing soft assignment — a chunk can belong to multiple clusters, since text often spans themes; (3) summarise each cluster; (4) repeat embedding/clustering/summarising on summaries until cluster count stops shrinking. Retrieval variants: *tree traversal* (start at top level, descend into children of selected nodes) or *collapsed tree* (flatten all nodes into one index, retrieve top-k across levels — simpler and generally stronger in the paper's results). Cost structure:

```
Index cost ≈ sum over levels of (clusters_level × summary tokens)
           ≈ chunking/embedding (cheap) + summarisation LLM calls (dominant)
Query cost ≈ one vector search over chunks + summary nodes (cheap)
```

The paper reported gains on long-document QA (e.g. QuALITY, where RAPTOR with GPT-4 reached ~82% accuracy in their setup) — treat as benchmark-specific. The durable point: summarisation cost is paid once at index time, queries stay as cheap as flat RAG, unlike GraphRAG global search which pays map-reduce per question.

## Diagram

```text
+--------------------------------------------------------------------+
| RAPTOR and hierarchical summarisation retrieval                    |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 1. RAPTOR: chunk -> embed -> soft-cluster (GMM) -> summarise ->    |
| recurse                                                            |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 2. Collapsed-tree retrieval usually beats traversal                |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 3. Pay summarisation once at index                                 |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 4. Provenance summary->leaves is mandatory for citation and error  |
| tracing                                                            |
+--------------------------------------------------------------------+
                                  |
  feedback: measure -> fix -> re-run (back to step 1) ----+
```


## Worked example (hypothetical)

Hypothetical: a 2,000-page regulatory handbook. Chunking at 200 tokens gives ~25,000 chunks. Level-1 clustering into ~1,200 clusters, summarised at ~150 tokens each; level-2 into ~120 clusters; level-3 into ~12 top summaries. Index summarisation processes roughly 25k×200 = 5M tokens at level 1 input, then far less above — a one-off job. Query A: "What is the reporting deadline in section 7.3?" retrieves leaf chunks. Query B: "How does the handbook's approach to liquidity risk evolve across chapters?" retrieves level-2/3 summaries plus a few leaves. Flat RAG answers A well and B with disconnected fragments; RAPTOR's extra index cost buys B. If the handbook updates weekly, re-summarising affected clusters each time becomes the operating cost to budget.

## Comparisons & trade-offs

| Approach | Thematic Qs | Fact Qs | Index cost | Query cost | Freshness |
|---|---|---|---|---|---|
| Flat vector RAG | Weak | Strong | Low | Low | Easy |
| RAPTOR (collapsed) | Strong | Strong | Moderate–high | Low | Rebuild affected branches |
| GraphRAG global | Strong | Moderate | Very high | High per query | Hard |
| Long-context stuffing | Strong if fits | Strong | None | Very high per query | Trivial |

## Failure modes & traps

- **Summary hallucination laundering:** an error introduced in a level-1 summary is summarised again upward and retrieved as authoritative. Keep provenance from summary nodes to child chunks so answers can cite leaves, and spot-check summaries against sources.
- **Cluster incoherence:** embedding clusters group by vocabulary, not necessarily by argument; summaries of incoherent clusters are mush. Inspect cluster samples before scaling.
- **Abstraction mismatch at retrieval:** top-k across all levels can return five summaries and no evidence, or five leaves for a thematic question. Consider per-level quotas or score calibration across levels.
- **Stale branches:** updating a leaf without regenerating ancestor summaries leaves the tree internally contradictory.
- **Overkill on small corpora:** if the corpus fits in context or questions are all pinpoint facts, the tree is pure overhead.

## Interview follow-ups

**Q: RAPTOR vs GraphRAG for thematic questions?** A: RAPTOR summarises embedding clusters and answers with cheap retrieval; GraphRAG summarises graph communities and pays map-reduce per global question but captures entity relationships. Choose by whether themes are topical (RAPTOR) or relational (GraphRAG), and by query volume.

**Q: Collapsed tree or traversal?** A: Collapsed is simpler and lets similarity decide the level; traversal enforces hierarchical coherence but can prune the right branch early. Start collapsed, add level quotas if mix is wrong.

**Q: How do you evaluate summary quality?** A: Faithfulness checks of summaries against child chunks (claim-level), plus end-task QA split by question abstraction level. A tree that helps thematic but hurts factual questions needs retrieval-mix tuning, not removal.

**Q: Update strategy for a changing corpus?** A: Re-cluster incrementally is hard; practical approach is periodic rebuilds with versioned indexes, or branch-level regeneration for changed documents, accepting temporary inconsistency.

## Deep dive — derivations, edge cases and decision rules

RAPTOR builds a tree by clustering leaf chunks, summarising clusters, then clustering summaries recursively. If each summary node covers about $b$ children and there are $N$ leaves, node counts form a geometric series $N+N/b+N/b^2+\cdots\approx N\cdot b/(b-1)$, so total indexed nodes exceed leaves by factor $b/(b-1)$: at $b=5$, about 25% overhead; at $b=2$, double. Depth is about $\log_bN$, so 100,000 leaves with $b=10$ need roughly five levels including leaves, while $b=4$ needs about eight. Summarisation cost is dominated by the first level because total summary input tokens shrink geometrically if summaries are shorter than children. Retrieval can search all levels in one flattened index or traverse top-down; flattened search risks summary nodes crowding out leaf evidence because summaries match broad queries well:

$$N_{\text{total}}\approx N\frac{b}{b-1},\qquad \text{depth}\approx\log_bN,\qquad \text{overhead}=\frac{1}{b-1}$$

Soft clustering, where a chunk belongs to multiple clusters, raises node count and duplicates evidence but reduces boundary losses when a passage spans themes. Summary fidelity bounds upper-level recall: a fact omitted from every summary is invisible to thematic search even though its leaf exists.

**Second hypothetical (labelled, distinct):** an annual-report corpus has 80,000 leaf chunks. With average cluster size $b=8$, expected summary nodes are about $80{,}000/7\approx11{,}400$, total nodes near 91,400, and depth about $\log_8 80{,}000\approx5.4$ levels. If each leaf averages 400 tokens and summaries 150, first-level summarisation reads 32 million tokens; later levels add comparatively little. Sensitivity: halving $b$ to 4 raises overhead from about 14% to 33% and depth to roughly eight levels, improving granularity but multiplying summary calls; raising $b$ to 20 cuts overhead to about 5% while forcing each summary to compress 20 children, increasing omission risk. Rebuilding after 5% document churn is not 5% work if clusters reshuffle globally, so incremental assignment to existing clusters matters.

Edge cases include summaries hallucinating a unifying theme, numeric details averaged away, and contradictory leaves merged into false consensus. Queries needing exact wording should retrieve leaves, while thematic queries need upper nodes; one ranking over both must calibrate scores across levels. Cluster quality depends on embedding geometry, so near-duplicate boilerplate can form huge uninformative clusters.

Decision rules: if questions span detail and corpus-wide themes over a stable corpus, then RAPTOR-style hierarchy earns its build cost. If exact figures dominate, then retrieve leaves and treat summaries as routing aids only. If $b$ below about 4, then check node overhead and summary-call cost before scaling. If churn is high, then assign new chunks to existing clusters and re-summarise only affected paths. If summary-node hits crowd out leaves in evaluation, then cap per-level results or search levels separately and merge.

Cluster assignment quality can be measured before summarising anything: silhouette-style cohesion, cluster size distribution and the fraction of leaves in giant or singleton clusters predict whether summaries will be coherent. Oversized clusters should be split recursively regardless of level, because one summary over hundreds of leaves becomes a generic abstract that matches everything and informs nothing. Retrieval evaluation should stratify by question type — detail, thematic, comparative — since aggregate scores hide the exact trade RAPTOR is meant to win. Citation practice also changes by level: a summary node citation should expand to its source leaves for verification, otherwise users cannot check whether compression distorted a claim. Version summaries with their leaf sets so document updates invalidate precisely the affected ancestors; without lineage, freshness requires full rebuilds and the tree quietly becomes a snapshot of last quarter's corpus.

### Sources
- [RAPTOR: Recursive Abstractive Processing for Tree-Organized Retrieval](https://arxiv.org/abs/2401.18059)
- [From Local to Global: A Graph RAG Approach to Query-Focused Summarization](https://arxiv.org/abs/2404.16130)

## Cheat sheet

- RAPTOR: chunk → embed → soft-cluster (GMM) → summarise → recurse; index all levels together.
- Collapsed-tree retrieval usually beats traversal; watch level mix in top-k.
- Pay summarisation once at index; queries stay flat-RAG cheap.
- Provenance summary→leaves is mandatory for citation and error tracing.
- Best for long documents with mixed fact + theme questions.
