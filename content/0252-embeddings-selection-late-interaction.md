---
title: Embeddings: selection & late interaction
group: Latest — Dec 2026 update
order: 252
---
# Embeddings: selection & late interaction

> L4. RAG & retrieval engineering (2026)

## Definition

Embeddings map text (or images, audio) into vectors such that semantic similarity becomes geometric proximity, typically cosine similarity. Embedding selection is choosing model, dimensionality, and representation scheme — single-vector dense embeddings, sparse learned representations (SPLADE-style), or late-interaction multi-vector models (ColBERT for text, ColPali for document pages) — against your corpus, languages, latency, and cost. It is a measured decision on your data, not a leaderboard lookup.

## Intuition

A single embedding compresses a chunk's meaning into one point in space; search finds nearby points. Compression loses detail: a chunk about "refund limits for premium accounts in the EU" sits near many refund chunks, and the distinguishing details blur. Late interaction keeps a vector per token and scores by fine-grained matching, preserving detail at the cost of storing and searching many more vectors. The trade-off is fidelity versus index size and query latency, and the right answer depends on corpus scale and how confusable your documents are.

## How it works / Formal theory

Dense retrieval: embed query and chunks with the same model, rank by cosine similarity (or dot product with normalised vectors), usually via an ANN index (HNSW). Key parameters: dimensionality (384–3072; higher is not automatically better, and storage scales linearly — 10M chunks × 1536 dims × 4 bytes ≈ 61 GB before index overhead), max input tokens (chunks longer than the limit truncate silently), language coverage, and domain fit. Matryoshka-trained models allow truncating vectors to fewer dimensions with graceful quality loss, enabling two-stage search: coarse search on truncated vectors, rerank on full.

```
cos(q, d) = (q . d) / (|q| |d|)
storage   = N_chunks * dims * bytes_per_dim   (fp32=4, fp16=2, int8=1)
ColBERT score(q, d) = sum over query tokens i of max over doc tokens j (q_i . d_j)
```

ColBERT's MaxSim keeps token-level vectors (often 128-dim, compressed in storage) — index size grows roughly with total tokens, 10–50× single-vector, in exchange for strong exact-term-plus-semantics matching. ColPali applies the idea to document page images: embed page patches, match query tokens against patches, retrieving pages without OCR/parsing pipelines — attractive for visually complex documents, heavy on storage. Sparse learned models (SPLADE) produce vocabulary-sized sparse vectors that behave like BM25 with semantic expansion, pairing naturally with inverted indexes.

Selection method: build a golden query set with relevance judgements from your corpus, evaluate candidate models on recall@k / nDCG, measure index size, query latency, embedding throughput/cost, and check licence/self-hosting constraints. Public benchmarks (MTEB) shortlist candidates; your corpus decides. Re-embedding the corpus on model change is a migration project — version embeddings, dual-index during transition.

## Diagram

```text
  embeddings selection:
  candidates --> [eval on YOUR queries: recall@k, nDCG, latency,
                  dims/storage cost, language/domain fit]
  late interaction (ColBERT-style): token-level vectors, MaxSim
  scoring -- better precision, much larger index
  re-embed whole corpus on model change: budget the migration
```

## Worked example

Hypothetical: 2M chunks, English + Hindi support content. Candidates: a 1536-dim API model, a 1024-dim open multilingual model, and ColBERT-style late interaction. Golden set 400 queries. Results: API model recall@10 = 0.84, open model 0.82 (better on Hindi subset: 0.79 vs 0.74), late interaction 0.89. Storage: API model 2M × 1536 × 2 bytes (fp16) ≈ 6.1 GB; late interaction ≈ 90 GB with compression and query latency 3× higher. Decision: open multilingual model self-hosted (data residency, Hindi quality, cost), plus a cross-encoder reranker on top-50 closing most of the gap to late interaction (recall@10 effective 0.88 after rerank) at a fraction of index cost. Late interaction deferred until corpus confusability, not size, becomes the bottleneck.

## Comparisons & trade-offs

| Representation | Fidelity | Index size | Query latency | Fits |
|---|---|---|---|---|
| Single-vector dense | Good | 1× | Lowest | Most RAG systems |
| Matryoshka truncated | Slight loss, tunable | 0.25–0.5× | Lower | Large corpora, two-stage search |
| Sparse learned (SPLADE) | Strong lexical+semantic | Inverted-index scale | Low | Exact terms matter |
| Late interaction (ColBERT) | Highest text fidelity | 10–50× | Higher | Confusable corpora, legal/technical |
| ColPali (page images) | Layout-aware, no OCR | Very large | Higher | Visually complex documents |
| BM25 (no embeddings) | Lexical only | Small | Lowest | IDs, codes, exact phrases — pair with dense |

## Failure modes & traps

- Choosing by MTEB rank without evaluating on your corpus, languages, and query style.
- Chunks longer than the embedding model's input limit, silently truncated — the tail of every long chunk is unsearchable.
- Mixing embeddings from different models/versions in one index; vectors are not comparable across models.
- Ignoring storage/latency arithmetic at scale; dimensionality decisions are infrastructure decisions.
- Embedding queries and documents with asymmetric models incorrectly (query/document prefixes or instructions some models require).
- No re-embedding migration plan; model upgrades become flag days with downtime.

## Interview follow-ups

**Q1. How do you select an embedding model?** Shortlist from benchmarks, decide on a golden set from your corpus: recall@k/nDCG, language subsets, latency, index size, cost, licence. Re-evaluate when corpus or queries shift.

**Q2. What is late interaction and when is it worth it?** Token-level vectors scored by MaxSim; preserves fine detail single vectors blur. Worth it for highly confusable corpora where reranking cannot close the gap, if you can pay 10–50× index size.

**Q3. Dimensionality trade-offs?** Storage and latency scale with dims; quality saturates. Matryoshka models let you truncate for coarse search and rerank with full vectors.

**Q4. How do you migrate embedding models?** Version the index, embed into the new index in parallel, dual-query or shadow-eval, cut over, retire old. Never mix models in one index.

**Q5. Multilingual corpus — what changes?** Evaluate per-language subsets explicitly; multilingual models vary widely by language pair; consider language-specific indexes or models where quality gaps are large.

## Deep dive — derivations, edge cases and decision rules

Late interaction changes what is being compared. A single-vector model compresses a document into one point, so the score $\cos(q, d)$ must summarise every aspect of the match in one number; two documents about refunds, one for premium EU accounts and one for basic US accounts, land near each other and near both queries. ColBERT instead keeps a vector per token and scores by MaxSim,

$$\text{score}(q, d) = \sum_{i \in q} \max_{j \in d} \; q_i \cdot d_j$$

so each query token — "premium", "EU", "refund" — finds its best counterpart in the document independently, and a document missing the EU aspect is penalised on exactly that term rather than vaguely overall. The cost is structural: storage scales with total tokens, not documents, and scoring touches many more vectors, mitigated by compression and candidate pruning. Matryoshka embeddings attack a different axis: trained so that prefixes of the vector are themselves useful embeddings, they let you search cheaply in, say, 256 dimensions and rerank survivors at full 1,536, trading a small recall loss in stage one for large storage and latency savings.

Put figures on a hypothetical patent corpus of 4 million chunks averaging 180 tokens. A 1,024-dimension fp16 single-vector index needs $4\text{M} \times 1024 \times 2 \approx 8.2$ GB. Late interaction at 128 dimensions per token, compressed to roughly 1 byte per dimension after residual quantisation, needs about $4\text{M} \times 180 \times 128 \approx 92$ GB — eleven times more — before index overhead. Suppose golden-set recall@10 is 0.83 single-vector, 0.87 with a cross-encoder reranking the top 50, and 0.90 for late interaction. Sensitivity check: let chunk length double to 360 tokens because the team switches to section-level chunks. Single-vector storage is unchanged; late-interaction storage doubles toward 184 GB, while its recall edge may shrink because longer chunks give MaxSim more chances for spurious token matches. Conversely, if the corpus were 400,000 chunks instead of 4 million, late interaction needs only about 9 GB and the fidelity gain becomes easy to justify. Scale and chunk length, not leaderboard rank, decide whether token-level fidelity is affordable.

Edge cases in selection are easy to miss in benchmarks. Embedding models with short input limits silently truncate long chunks, making tails unsearchable while dashboards show successful indexing. Asymmetric models require query and document prefixes or instructions; omitting them degrades quality in ways that look like corpus problems. Domain vocabulary — chemical names, legal terms of art, internal codenames — may tokenise into fragments that generic models embed poorly, which only a golden set from your corpus reveals. Multilingual quality varies sharply by language pair and script; aggregate scores hide the language your users actually write in. Quantisation to int8 or binary vectors saves storage but interacts with index type and recall in corpus-specific ways. And every model change implies re-embedding the corpus: at 4 million chunks, migration time and dual-index storage belong in the selection spreadsheet from day one.

Thresholds to apply: if a cross-encoder reranker closes most of the gap to late interaction on your golden set, then buy the reranker first and defer multi-vector storage. If corpus size times average chunk tokens pushes late-interaction storage past roughly ten times the single-vector index, then require a measured recall gain of several points to proceed. If any language subset trails the aggregate by more than about five recall points, then evaluate multilingual or language-specific models explicitly. If chunks exceed the model's input limit for more than a small fraction of the corpus, then fix chunking or choose a long-input model before comparing quality. If dimensionality can be truncated Matryoshka-style with under a point of recall loss, then two-stage search usually beats paying full-dimension costs everywhere. If re-embedding migration cannot run dual-index with shadow evaluation, then postpone the model change until it can.

### Sources

- ColBERT: Efficient and Effective Passage Search via Contextualized Late Interaction over BERT: https://arxiv.org/abs/2004.12832
- MTEB: Massive Text Embedding Benchmark: https://arxiv.org/abs/2210.07316

## Cheat sheet

- Cosine similarity over normalised vectors; storage = chunks × dims × bytes.
- Select on your golden set, not leaderboards; check input-token limits and prefixes.
- Late interaction (ColBERT/ColPali): fidelity at 10–50× index cost.
- Matryoshka truncation + reranking often beats bigger single vectors.
- Version embeddings; migrate with dual indexes, never mix models.
