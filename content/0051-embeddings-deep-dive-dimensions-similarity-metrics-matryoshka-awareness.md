---
title: Embeddings deep-dive (dimensions, similarity metrics, Matryoshka awareness)
group: TRACK B — AI foundations, LLMs, RAG, agents & evals
order: 51
---
# Embeddings deep-dive (dimensions, similarity metrics, Matryoshka awareness)

> B5. Search, RAG and knowledge systems [P0/L2, P1/L3]

## Definition
An embedding is a dense vector representation of text (or other media) in which semantic similarity corresponds to geometric closeness. Embedding models map inputs to a fixed number of dimensions — commonly 384 to 3,072 — trained contrastively so related pairs are near and unrelated pairs far. Key design choices are dimensionality, similarity metric, normalisation, and whether the model supports Matryoshka representation learning, where prefixes of the vector remain useful embeddings at lower dimensions.

## Intuition
Think of each text pinned on a map where neighbourhood means meaning: "refund policy" sits near "money-back terms" and far from "office parking". Dimensions are not individually interpretable like latitude; meaning is distributed across all of them. More dimensions give the map more room to separate subtle distinctions, at storage and compute cost — like a higher-resolution image of the same scene.

## How it works / Formal theory
Training uses contrastive objectives: pull positive pairs (query and relevant passage, paraphrases) together, push in-batch negatives apart, often with InfoNCE loss. At retrieval, similarity is usually cosine, equivalent to dot product on L2-normalised vectors; Euclidean distance on normalised vectors ranks identically to cosine, so metric choice matters mainly when vectors are unnormalised or quantised.

```
cos(a,b) = a.b / (|a||b|)        range [-1,1], typical relevant pairs 0.5-0.9 (model-dependent)
storage = chunks x dims x bytes  e.g. 1M x 1536 x 4B = 6.1 GB float32; int8 quantisation ~1.5 GB
search cost per query ~ candidates x dims multiply-adds (ANN indexes avoid full scan)
```

Dimensionality trade-offs: higher dims usually improve recall on hard distinctions with diminishing returns; 768→1,536 may add a point or two, 1,536→3,072 often less. Matryoshka-trained models let you truncate to, say, 256 or 512 dims with graceful degradation, enabling two-stage retrieval: coarse search on truncated vectors, rerank on full vectors. Domain matters more than raw size: a model trained on your language mix and document style beats a larger general model on your eval set. Asymmetric search (short query, long passage) needs models trained for that pairing; symmetric paraphrase models underperform on it.

## Diagram

```text
+-------------------------+
| Text chunk              |
+-------------------------+
             |
             v
+-------------------------+
| Embedding model         |
+-------------------------+
             |
             v
+-------------------------+
| Vector dims chosen      |
+-------------------------+
             |
             v
+-------------------------+
| ANN index               |
+-------------------------+
             |
             v
+-------------------------+
| cosine / dot similarity |
+-------------------------+
             |
             v
+-------------------------+
| Top-k neighbours        |
+-------------------------+
```

## Worked example
Hypothetical: a corpus of 2M chunks embedded at 1,536 dims float32 needs about 12.3 GB before index overhead. Switching to 512-dim Matryoshka truncation with int8 quantisation cuts storage to roughly 1 GB. On a 400-query labelled set, recall@10 moves from 0.912 (full) to 0.898 (truncated+quantised), while a reranker on the top 50 recovers final answer accuracy to within 0.3 points. The team accepts the trade: 12× storage saving and faster search for negligible end quality change, verified rather than assumed.

## Comparisons & trade-offs
| Choice | Gain | Cost/risk |
|---|---|---|
| Higher dimensions | Finer distinctions, recall | Storage, latency, index size |
| Matryoshka truncation | Flexible size/quality dial | Needs MRL-trained model |
| Quantisation int8/binary | 4–32× smaller, faster | Small recall loss, validate |
| Domain-tuned embeddings | Big lift on niche vocabulary | Training data, maintenance |
| Larger general model | Broad robustness | Price per token, re-index cost |
| Sparse learned (SPLADE-style) | Exact-term strength, interpretable | Larger index, different infra |

## Failure modes & traps
- Comparing cosine scores across models; thresholds are model-specific and meaningless elsewhere.
- Changing embedding model without re-embedding the corpus, mixing vector spaces.
- Embedding chunks that are too long, so the vector averages several topics into mush.
- Ignoring language coverage: multilingual quality varies sharply by language pair.
- No normalisation where the index expects it, corrupting ranking.
- Tuning ANN parameters for speed and silently losing recall.
- Assuming embeddings capture negation, numbers, and exact codes well; they often do not, hence hybrid search.

## Practical playbook
Choose embeddings by evaluation on your queries, not leaderboard averages: assemble 300–500 labelled query–document pairs covering exact-term, paraphrase, multilingual, and hard-negative cases, then compare candidate models on recall@k and nDCG at the k you actually use. Test dimension truncation and quantisation on the same set before committing, since savings are only real if quality holds. Version embeddings like code: record model name, version, dimensions, and chunking config with the index build, and keep the previous index until the new one passes recall gates in shadow. Budget re-embedding as a recurring cost — corpus size times price per token — and schedule it when models improve materially, not on every release. Monitor query-side drift: new product names and vocabulary that embeddings handle poorly show up first as low-similarity or zero-result queries in logs.

Also decide chunk-to-vector granularity deliberately: one vector per chunk is standard, but titles, headings, and metadata can be prepended before embedding to anchor topic, a cheap recall win. For very long documents, consider embedding at multiple granularities and fusing results. Whatever you choose, write it down in the index manifest so the next engineer can reproduce the build exactly.

## Interview follow-ups
**Q1: Cosine versus dot product?** Identical ranking on L2-normalised vectors; dot product also rewards magnitude, which sometimes encodes confidence or frequency — usually normalise and use cosine.
**Q2: What is Matryoshka embedding?** Training so vector prefixes are valid lower-dim embeddings, letting you truncate for storage/speed with graceful quality loss.
**Q3: More dimensions always better?** Diminishing returns, higher storage and latency; domain fit and chunking often matter more.
**Q4: Embeddings fail on error codes. Fix?** Hybrid lexical+vector retrieval; exact tokens belong to BM25.
**Q5: How do you upgrade embedding models safely?** Shadow index, recall comparison on labelled set, atomic alias swap, keep rollback.

## Deep dive — derivations, edge cases and decision rules

### Why cosine, dot product and Euclidean coincide — and when they stop coinciding

Start from the identity relating squared Euclidean distance to the dot product. For vectors $a$ and $b$, expanding $\|a-b\|^2=(a-b)\cdot(a-b)$ gives $\|a\|^2+\|b\|^2-2a\cdot b$. If both vectors are L2-normalised, so $\|a\|=\|b\|=1$, this collapses to a strictly decreasing function of cosine similarity:

$$\|a-b\|^2 = 2 - 2\cos\theta, \qquad \cos\theta = \frac{a\cdot b}{\|a\|\,\|b\|}$$

Hence on the unit sphere, ranking by smallest Euclidean distance, largest dot product and largest cosine are exactly the same ranking; arguing about which metric to use for normalised embeddings is arguing about notation. The equivalence breaks the moment norms carry information or are distorted. Some models deliberately encode salience or frequency in vector magnitude, so dot product rewards long, term-rich passages while cosine discards that signal. Quantisation breaks it differently: int8 rounding perturbs each coordinate by up to half a quantisation step, and the resulting angular error grows as dimension shrinks, because fewer coordinates average the noise out. Binary quantisation is the extreme case — each coordinate becomes a sign bit, similarity becomes a Hamming-distance computation, and rescoring a shortlist with full-precision vectors is usually what rescues recall.

Matryoshka representation learning changes the training objective rather than the geometry. Instead of optimising only the full $d$-dimensional embedding, the loss is summed over nested prefixes $d_1 < d_2 < \dots < d$, each renormalised, so the first $m$ coordinates alone form a usable embedding for every trained $m$. That ordering forces the model to pack the most discriminative information into early coordinates, which ordinary embeddings do not: truncating a non-Matryoshka vector arbitrarily discards a random slice of the signal and typically degrades far faster. The practical consequence is a two-stage design where a 256-dimensional prefix scans cheaply and the full vector rescoring only the top few hundred candidates restores precision.

### Sensitivity analysis (hypothetical)

Suppose, hypothetically, a 5-million-chunk corpus and three candidate configurations measured on 600 labelled queries. Full 3,072-dimensional float32 vectors occupy $5\times10^6 \times 3072 \times 4 \approx 61$ GB before graph overhead, and reach recall@10 of 0.931. Truncating a Matryoshka model to 768 dimensions in float16 needs about 7.7 GB and scores 0.922. Going to 256-dimensional int8 prefixes needs roughly 1.28 GB and scores 0.894 alone, but rescoring its top 200 with stored full vectors lifts the pipeline to 0.929 at the cost of keeping the large vectors on slower storage. The sensitivity lesson is the shape of the curve: the first 4× compression costs under one recall point, the next 6× costs nearly three, and rescoring buys most of it back only if the coarse stage's recall@200 — not recall@10 — stays high. Optimising the wrong stage's metric would have rejected the cheapest design.

### Edge cases and failure analysis

Anisotropy is the quiet failure: embeddings from some models occupy a narrow cone, so average pairwise cosine between unrelated texts may sit near 0.6 rather than 0, compressing the usable dynamic range and making fixed thresholds such as "accept above 0.8" meaningless across corpora. Hubness follows in high dimensions — a few generic chunks ("please contact support") become nearest neighbours of almost everything and crowd top-$k$ unless deduplication or maximal-marginal-relevance diversification intervenes. Short queries against long passages create asymmetry that symmetric paraphrase training never modelled, so a model topping a similarity benchmark can still fail at retrieval. Numbers, dates and product codes are near-orthogonal in meaning but close in embedding space ("limit 30 days" versus "limit 90 days"), which is precisely where lexical search must complement vectors. Finally, silent model version drift — a provider updating weights behind the same API name — mixes two vector spaces in one index and degrades recall without any error being raised.

### Decision rules

- Normalise at index and query time, then use dot product; reserve unnormalised dot product for models whose documentation says magnitude is meaningful.
- Choose dimension by measuring recall@k at 256/512/1024/full on your own labelled queries; stop where a doubling buys under half a point.
- If storage or latency binds, prefer Matryoshka truncation plus rescoring over switching to a weaker small model, provided coarse recall@200 stays within about a point of full recall@200.
- Never carry a similarity threshold across models, languages or chunk lengths; recalibrate it as a percentile of observed score distributions.
- Pin the exact model version, record it per chunk, and treat any change as a full re-embedding migration with a blue-green index swap.
- Pair embeddings with BM25 whenever queries contain codes, names or numbers, rather than expecting geometry to respect exact tokens.

### Sources

- Kusupati et al., "Matryoshka Representation Learning" — https://arxiv.org/abs/2205.13147
- Muennighoff et al., "MTEB: Massive Text Embedding Benchmark" — https://arxiv.org/abs/2210.07316

## Cheat sheet
- Cosine on normalised vectors; thresholds are model-specific.
- Storage = chunks × dims × bytes; quantisation cuts 4–32×.
- Matryoshka: truncate dims with graceful degradation.
- Domain/language fit beats raw dimension count.
- Never mix vector spaces; re-embed fully on model change.
