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

## Deep dive — derivations, edge cases and decision rules

Contrastive embedding training is density-ratio estimation in disguise. InfoNCE with one positive $d^+$ and $K-1$ negatives drawn from a noise distribution is minimised when $\exp(\text{sim}(q,d)/\tau)$ is proportional to $p(d\mid q)/p(d)$, so the learned similarity approximates a log density ratio, and the loss lower-bounds mutual information: $I(q;d)\ge\log K-\mathcal{L}_{\text{InfoNCE}}$. Two consequences follow. First, batch size caps the bound ($\log K$), so larger negative pools genuinely change what can be learned, not just optimisation noise. Second, temperature $\tau$ controls concentration: small $\tau$ sharpens penalties on hard negatives and can destabilise training; large $\tau$ makes all pairs nearly equivalent and underfits distinctions. Word2vec's negative sampling has the same structure — each word–context pair becomes a logistic problem $\log\sigma(v_w^\top v_c)+\sum_{neg}\log\sigma(-v_w^\top v_{neg})$ — and its optimum factorises a shifted pointwise mutual information matrix, $v_w^\top v_c\approx\text{PMI}(w,c)-\log k$, explaining why analogy arithmetic partially works: linear offsets approximate log-ratio structure. Geometry matters at serving time: for unit-normalised vectors, $\lVert a-b\rVert^2=2-2\cos(a,b)$, so Euclidean and cosine rankings coincide; without normalisation, dot product conflates direction with magnitude, and magnitude often encodes frequency or confidence rather than relevance. Anisotropy — embeddings occupying a narrow cone so random pairs have cosine near 0.7 rather than 0 — compresses usable dynamic range and makes absolute similarity thresholds meaningless across models:

$$\mathcal{L}_{\text{InfoNCE}}=-\log\frac{\exp(\text{sim}(q,d^+)/\tau)}{\sum_{i=1}^{K}\exp(\text{sim}(q,d_i)/\tau)},\qquad I(q;d)\ge\log K-\mathcal{L}_{\text{InfoNCE}}$$

Hypothetical sensitivity analysis: a retrieval system holds 5 million documents. Hypothetically, 768-dimensional float32 vectors need $5\times10^6\times768\times4\approx15.4$ GB before index overhead; 384 dimensions halve that to 7.7 GB, int8 quantisation quarters the 768-dim footprint to about 3.8 GB, and binary quantisation reaches roughly 0.48 GB with a rescoring stage. If in-domain Recall@10 measures 0.88 at 768 dims, 0.86 at 384, and 0.85 with int8 at 768, the sensitivity question is whether 2–3 points of recall justify 2–4× memory and latency at query volume; often a two-stage design (binary or int8 retrieval of 200 candidates, float rescoring of top 50) recovers most recall at a fraction of cost. Chunk size is equally sensitive: 200-token chunks retrieve precisely but fragment context, 1,000-token chunks dilute the relevant passage in the pooled vector; measure Recall@k across chunk sizes on labelled queries rather than copying a default.

Edge cases: negation and word order ("refund not issued" versus "refund issued") sit close in embedding space because most tokens match. Exact identifiers — error codes, SKUs, account numbers — are poorly represented, which is why hybrid lexical-plus-dense retrieval persists. Hubness in high dimensions makes some vectors nearest neighbours to very many queries, polluting results; normalisation and mutual-proximity corrections mitigate it. Multilingual and code-switched text (Hinglish tickets) can cluster by language rather than meaning unless the encoder was trained for it. Embedding drift after a model upgrade invalidates every stored vector and every tuned similarity threshold simultaneously; there is no partial migration. Finally, similarity is not entailment: a retrieved passage can be topically near yet contradict the query's premise.

Decision rules: (1) Choose dimensionality and quantisation from measured Recall@k versus memory/latency on in-domain labelled queries, not leaderboard rank. (2) Normalise vectors and use cosine unless magnitude is a deliberate, validated signal. (3) Default to hybrid BM25-plus-dense with reciprocal-rank fusion where exact terms matter. (4) Version embedding model, chunking, and index together; re-embed the full corpus on any change and re-tune thresholds. (5) Set similarity cutoffs from score distributions on labelled pairs for your corpus, never from another system's 0.8 rule of thumb.

### Sources
- Mikolov et al., "Efficient Estimation of Word Representations in Vector Space": https://arxiv.org/abs/1301.3781
- Reimers and Gurevych, "Sentence-BERT: Sentence Embeddings using Siamese BERT-Networks": https://arxiv.org/abs/1908.10084

## Cheat sheet
- Embedding = dense vector; proximity ≈ similarity. cos(a,b)=a·b/(||a|| ||b||).
- Storage N×d×bytes; HNSW/IVF ANN + quantisation trade recall for speed/memory.
- One model/version = one space; upgrades require re-embedding everything.
- Hybrid BM25 + embeddings + RRF is the enterprise retrieval default.
- Similarity ≠ relevance; negation and exact IDs are classic misses.
