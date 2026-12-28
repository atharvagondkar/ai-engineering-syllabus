---
title: Chunking deep: recursive, semantic, parent–child, contextual chunking
group: Latest — Dec 2026 update
order: 339
---
# Chunking deep: recursive, semantic, parent–child, contextual chunking

## Definition

Chunking splits documents into retrievable units; its parameters — size, overlap, boundary rules — bound retrieval quality before any model runs. Recursive chunking splits hierarchically by separators (headings, paragraphs, sentences) to a target size. Semantic chunking cuts where embedding similarity between adjacent sentences drops, following topic shifts. Parent–child (small-to-big) retrieval indexes small child chunks for precise matching but returns larger parent passages for context. Contextual chunking prepends an LLM-written situating summary to each chunk before embedding, so isolated chunks carry their document context.

## Intuition

Cutting a cake for guests versus blending it into smoothies. Chunk too large and every serving contains flavours nobody asked for, diluting relevance; too small and a bite lacks context — "it increased by 4%" with no idea what "it" is. Parent–child is serving a tasting spoon to identify the dish, then bringing the full plate. Contextual chunking labels each slice: "from the Q3 report, section on churn" — so the slice makes sense alone on the table.

## How it works / Formal theory

Size/overlap trade-off: smaller chunks match queries precisely but fragment meaning; larger chunks preserve context but dilute embeddings and waste prompt tokens. Common starting ranges: 256–512 tokens for precise QA, 512–1024 for narrative documents, overlap 10–20% to avoid boundary losses — then measure. Structure-aware splitting respects headings, tables, code blocks and lists; splitting a table mid-row destroys it regardless of token counts.

Parent–child decouples matching unit from reading unit: children of ~128–256 tokens indexed, parents of ~1024 returned. Contextual chunking (popularised by Anthropic's contextual retrieval) generates 50–100 token context per chunk with a cheap model, prepended before embedding and BM25 indexing; reported retrieval failure reductions are substantial, at ingestion-time LLM cost per chunk.

```text
recursive: split by [headings > paragraphs > sentences] until size <= target
semantic: cut where cos(embed(s_i), embed(s_{i+1})) < threshold
parent-child: index child (small), return parent (large) on match
contextual: chunk' = LLM_context(doc, chunk) + chunk; embed(chunk')
evaluate: recall@k + answer quality across size/overlap/strategy grid
```

Chunk metadata — document, section path, page, date, ACL — travels with every chunk; retrieval filtering and citations depend on it.

## Diagram

```text
+--------------------------------------------------------------------+
| Chunking deep: recursive, semantic, parent-child, contextual       |
| chunking                                                           |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 1. Start recursive structure-aware, 256-512 tokens, 10-20% overlap |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 2. Parent-child: small match, large read                           |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 3. Contextual chunking: LLM situating prefix, ingestion cost for   |
| recall                                                             |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 4. Never split tables/code by token count alone                    |
+--------------------------------------------------------------------+
```


## Worked example

Hypothetical: 12k policy documents, chunking ablation on 400 labelled queries. Fixed 1024-token chunks: recall@5 68%. Recursive structure-aware 512/overlap 64: 76%. Parent–child (child 192, parent 1024): 81% recall with better faithfulness from fuller context. Contextual chunking on recursive 512: 84% recall, ingestion cost a hypothetical ₹0.35 per chunk with a small model and prompt caching — accepted for the policy corpus, rejected for a fast-changing news corpus where re-chunking cost recurs daily. Semantic chunking: 77%, no better than recursive here, at higher ingestion complexity. The grid, not fashion, decides.

Chunking interacts with access control and freshness: chunks inherit document ACLs, and document updates must invalidate exactly their chunks — no orphaned chunks from superseded versions answering queries. Deterministic chunk IDs derived from document version make incremental updates and deletions tractable instead of full re-ingestion.

## Comparisons & trade-offs

| Strategy | Strength | Weakness | Ingestion cost |
| --- | --- | --- | --- |
| Fixed size + overlap | Simple, predictable | Boundary/context breaks | Minimal |
| Recursive structure-aware | Respects document structure | Depends on clean structure | Low |
| Semantic | Topic-coherent chunks | Threshold tuning, compute | Medium (embeddings) |
| Parent–child | Precise match, full context | Index/storage duplication | Low–medium |
| Contextual | Chunks self-situating, big recall gains | LLM call per chunk | High at ingestion, cheap at query |

## Failure modes & traps

- **Tables/code split blindly:** token-count slicing destroying structured content.
- **Overlap excess:** 50% overlap doubling index size and near-duplicate results crowding top-k.
- **Chunks without metadata:** no section/date/ACL, so filtering and citation impossible.
- **One size for all corpora:** contracts, chats and manuals chunked identically.
- **Contextual chunking stale context:** document updated, chunk contexts describing the old version.
- **Tuning by intuition:** no ablation grid; chunking folklore instead of recall numbers.

## Interview follow-ups

**Q1. How do you choose chunk size?** Ablation grid over size/overlap/strategy measuring recall@k and answer quality on labelled queries from the actual corpus.

**Q2. Parent–child in one line?** Match on small children for precision, read parents for context — decoupling retrieval unit from reading unit.

**Q3. When is contextual chunking worth it?** Stable, high-value corpora where ingestion cost amortises over many queries; less so for volatile corpora re-ingested daily.

**Q4. Semantic vs recursive?** Semantic follows topic shifts but needs threshold tuning; recursive exploits structure cheaply. Measure; structure-aware recursive is the strong default.

**Q5. What metadata must chunks carry?** Source document, section path, date/version, ACL/tenant, chunk position — for filtering, citation and freshness.

## Deep dive — derivations, edge cases and decision rules

Chunk geometry trades boundary loss against dilution, and both sides can be estimated. Suppose an answer-bearing span has length $a$ tokens, chunks have size $c$, and consecutive chunks overlap by $o$, so chunk starts advance by stride $c-o$. A span is captured whole by some chunk when it fits within a window; spans longer than the overlap risk being split across every boundary they cross. Roughly, the probability a randomly placed span of length $a$ survives intact rises with $o$ and falls as $a$ approaches $c$, which is why overlap near 10–20% of $c$ rescues short spans cheaply but cannot save spans nearly as long as the chunk itself. Index size moves the other way: a corpus of $T$ tokens yields about $T/(c-o)$ chunks, so halving chunk size roughly doubles vectors, storage, and near-duplicate crowding in top-$k$:

$$\text{chunks} \approx \frac{T}{c-o}, \qquad \text{context tokens per query} \approx k \cdot c_{\text{returned}}.$$

Parent–child retrieval decouples the two $c$ values: children sized for matching precision, parents sized for reading completeness, so $c_{\text{returned}}$ can be four times the indexed child without diluting the match. Contextual prefixes shift the trade again, spending ingestion compute to make each chunk's embedding represent its situated meaning rather than its isolated wording; the prefix tokens also enter BM25, which is why contextual chunking helps lexical and dense signals simultaneously.

Second, hypothetical example: a clinical-trial protocol corpus of 40 million tokens is chunked at $c=512$ with overlap $o=64$, giving stride 448 and roughly $40{,}000{,}000/448 \approx 89{,}300$ chunks. Eligibility criteria spans run about 120 tokens, comfortably inside the overlap-protected regime, and recall@5 measures 78%. Sensitivity check: shrinking to $c=256$, $o=32$ doubles the index to about 178,600 chunks and lifts recall@5 to 81% on precise criteria questions, but returned context per query at $k=5$ falls from 2,560 to 1,280 tokens and faithfulness on multi-criteria questions drops, because neighbouring criteria now sit in chunks that were not retrieved. Parent–child with 256-token children and 1,024-token parents keeps the 81% matching recall while returning fuller context, at the cost of storing parents and deduplicating siblings that map to the same parent — the sensitivity analysis points to decoupling, not to a single magic size.

Edge cases: tables split across chunks lose header rows, so a retrieved fragment of numbers arrives without column meanings; repeating headers or keeping tables atomic matters more than token targets. Semantic chunking thresholds tuned on one genre misfire on another, producing thousand-token chunks in repetitive boilerplate and confetti in dialogue. Contextual prefixes generated from a document version that later changes leave chunks describing superseded content, and the prefix's authority makes the staleness harder to spot. Overlap near 50% floods top-$k$ with near-identical chunks, simulating recall while starving diversity. Chunks inheriting the wrong ACL from a merged document create confidentiality failures that no retrieval metric will surface.

Decision rules with thresholds:

- If answer spans routinely exceed half the chunk size, then increase chunk size or adopt parent–child rather than raising overlap beyond about 25%.
- If near-duplicates occupy more than two of the top five results, then cut overlap, deduplicate by parent, or diversify before blaming the embedder.
- If the corpus is stable and queried heavily, then contextual chunking's per-chunk ingestion cost amortises; if documents churn daily, then prefer parent–child.
- If tables, code, or lists form a large share of the corpus, then structure-aware atomic units override any token-size target.
- If a chunking change alters more than about 5% of chunk boundaries, then treat it as a re-indexing migration with side-by-side recall validation.

### Sources

- [Anthropic, Introducing Contextual Retrieval](https://www.anthropic.com/news/contextual-retrieval)
- [Late Chunking: Contextual Chunk Embeddings Using Long-Context Embedding Models](https://arxiv.org/abs/2409.04701)

## Cheat sheet

- Start recursive structure-aware, 256–512 tokens, 10–20% overlap; then ablate.
- Parent–child: small match, large read.
- Contextual chunking: LLM situating prefix, ingestion cost for recall.
- Never split tables/code by token count alone.
- Metadata per chunk enables filtering, citation, freshness.

Re-chunking is a migration, not a tweak: changing strategy means re-embedding the corpus and re-validating retrieval, so version chunking configurations and keep the previous index until the new one proves itself on the labelled set. Report chunk-length distributions per corpus; a long tail of tiny fragments usually signals parsing problems upstream. Chunk boundaries should also respect language boundaries in multilingual documents, since mixed-language chunks embed poorly for both languages.
