---
title: Embeddings concept
group: TRACK B — AI foundations, LLMs, RAG, agents & evals
order: 10
---
# Embeddings concept

> B1. AI/ML foundations [P0/L2]

## Definition
An embedding is a dense vector representation of an entity — word, sentence, document, user, item, transaction — in a continuous space (typically 128–3072 dimensions) where geometric proximity encodes semantic or behavioural similarity. Embeddings are learned so that items used in similar contexts, or relevant to similar queries, land near each other.

## Intuition
One-hot encoding says every category is equally different from every other: "cat", "dog", "invoice" are mutually orthogonal. Embeddings place cat near dog and far from invoice, and arithmetic can capture relations (king − man + woman ≈ queen in classic word vectors). For engineering, embeddings turn unstructured or high-cardinality inputs into fixed-size numeric features that support similarity search, clustering, classification, and retrieval.

## How it works / Formal theory
Similarity is usually cosine or dot product:
```
cos(a,b) = a·b / (||a||·||b||)     # angle only; dot product also rewards magnitude
```
Training objectives: word2vec skip-gram predicts context words; contrastive learning (CLIP, sentence encoders) pulls positive pairs together and pushes negatives apart, e.g. InfoNCE loss:
```
L = −log exp(sim(q,d+)/τ) / Σ_i exp(sim(q,d_i)/τ)
```
Modern text embeddings come from transformer encoders (mean/CLS pooling, then projection), trained on retrieval/classification pairs. Key engineering parameters: dimensionality (storage = N×d×bytes; 10M docs × 768 dims × 4 B ≈ 30 GB before indexing), normalisation (unit vectors make dot = cosine), quantisation (int8/binary) and ANN indexes (HNSW, IVF) trading recall for latency/memory. Embedding model version defines the space: vectors from different models/versions are incomparable, so re-embedding the corpus is required on model change.

## Diagram

```text
+---------------------+
| Text / item         |
+---------------------+
           |
           v
+---------------------+
| Embedding model     |
+---------------------+
           |
           v
+---------------------+
| Vector (fixed dims) |
+---------------------+
           |
           v
+---------------------+
| Similarity search   |
+---------------------+
           |
           v
+---------------------+
| Nearest neighbours  |
+---------------------+
```

## Worked example
Hypothetical: support-article retrieval, 200,000 articles, queries embedded with a 768-dim model. Exact search per query = 200k×768 multiply-adds ≈ 154M FLOPs — feasible but wasteful at 500 QPS; HNSW index answers in ~5 ms with recall@10 ≈ 0.97 vs exact. Storage float32: 200k×768×4 ≈ 614 MB; int8 quantisation cuts to ~154 MB with small recall loss. Offline evaluation on 2,000 labelled query–article pairs: Recall@5 improves 0.71 (BM25 keyword) → 0.84 (embeddings) → 0.88 (hybrid BM25+embedding, reciprocal-rank fusion). The hybrid wins because embeddings miss exact identifiers (error codes, SKUs) that keyword search nails — a recurring production pattern.

Embedding quality evaluation needs task-shaped benchmarks, not vibes: labelled query–document pairs for retrieval (Recall@k, NDCG@k, MRR), duplicate pairs for dedup (precision at threshold), or downstream classifier lift when embeddings are features. Public benchmarks (MTEB-style) rank models broadly but your corpus vocabulary — product codes, legal phrasing, Hinglish support tickets — can reorder rankings, so a small in-domain eval set is high-leverage. Normalisation and pooling details matter: mean pooling over token vectors with attention mask, instruction prefixes for query vs document ("query:" / "passage:") in asymmetric models, and maximum sequence length truncation that silently drops document tails. For long documents, chunk-then-embed with overlap and store chunk vectors with parent pointers; retrieve chunks, return parents. Also plan index freshness: incremental upserts, deletion handling for removed/permission-revoked documents, and rebuild cadence — stale embeddings of deleted content are both a quality and a compliance problem.

A final distinction: embeddings are representations, not knowledge stores. They encode similarity structure learned during training; they do not contain retrievable facts with provenance. Systems that need citations or exact values must retrieve source documents and quote them, using embeddings only to find candidates — conflating the two is how fluent, ungrounded answers get built.

## Comparisons & trade-offs
| Representation | Captures | Weakness | Typical use |
|---|---|---|---|
| One-hot / TF-IDF | Exact terms, sparse | No synonymy, huge dims | Keyword search, linear models |
| Static word embeddings | Word similarity | One vector per word, no context | Legacy NLP features |
| Contextual/sentence embeddings | Meaning in context | Model/version lock-in, cost | Retrieval, clustering, dedup |
| Entity embeddings (user/item) | Behavioural similarity | Cold start, drift | Recommendation, fraud graphs |
| Multimodal embeddings | Cross-modal similarity | Alignment quality varies | Image/text search |

## Failure modes & traps
Mixing vectors from two embedding models in one index; evaluating retrieval with queries paraphrased from documents (overstates real performance); ignoring chunking — embedding a 40-page PDF as one vector averages away the relevant paragraph; cosine similarity thresholds copied across models (score distributions differ; calibrate per model); embedding sensitive text into a third-party API without data-residency review; assuming nearest neighbours are relevant rather than merely similar (negation: "eligible" vs "not eligible" embed closely). Also drift: user/item embeddings stale within days in fast-moving catalogues.

## Interview follow-ups
**Q1. Cosine vs dot product?** Cosine ignores magnitude (normalised vectors equivalent); dot product lets norm encode confidence/popularity — choose deliberately, normalise if unsure.
**Q2. Dimension choice?** Higher dims: finer distinctions, more storage/latency. Matryoshka models allow truncating dims with graceful degradation; validate Recall@k at chosen size.
**Q3. Why hybrid search?** Embeddings handle paraphrase/semantics; BM25 handles exact terms, codes, rare names. Fusion (RRF) beats either alone in most enterprise corpora.
**Q4. Cold-start entity embeddings?** Fall back to content features/popularity prior; train content tower so new items embed from attributes.
**Q5. Re-embedding cost on model upgrade?** Full corpus re-embed + index rebuild + evaluation; budget it, dual-index during migration, never mix spaces.

## Cheat sheet
- Embedding = dense vector; proximity ≈ similarity. cos(a,b)=a·b/(||a|| ||b||).
- Storage N×d×bytes; HNSW/IVF ANN + quantisation trade recall for speed/memory.
- One model/version = one space; upgrades require re-embedding everything.
- Hybrid BM25 + embeddings + RRF is the enterprise retrieval default.
- Similarity ≠ relevance; negation and exact IDs are classic misses.
