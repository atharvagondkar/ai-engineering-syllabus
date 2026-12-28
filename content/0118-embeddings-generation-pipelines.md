---
title: Embeddings generation pipelines
group: TRACK C — AI Engineering (builder track)
order: 118
---
# Embeddings generation pipelines

> C2. Data engineering for AI [P1/L2–L3]

## Definition
An embeddings generation pipeline turns chunks of text (or images, audio, code) into dense numeric vectors using an embedding model, then writes those vectors plus metadata into an index. It covers batching, rate-limit handling, retries, caching, versioning, and incremental updates. The pipeline, not just the model choice, determines cost, freshness, and whether the index stays consistent when documents change.

## Intuition
Embedding is a manufacturing step with a unit cost per token and a quality fixed by the model. The engineering questions are industrial: how do you process ten million chunks without paying twice for unchanged text, how do you survive an API outage mid-run, and how do you swap models later when vectors from two models are not comparable? Treating it as a one-off script is how teams end up with an index nobody can rebuild.

## How it works / Formal theory
Inputs are chunk records with stable IDs and content hashes. A cache keyed by `hash(model_id + normalised_text)` skips re-embedding unchanged chunks — in a corpus with 2% daily churn, this avoids 98% of repeat cost. Requests are batched to provider limits, with concurrency controlled by a token bucket to respect rate limits, exponential backoff with jitter on 429/5xx responses, and a dead-letter queue for chunks that repeatedly fail, often due to length.

Vectors are typically normalised to unit length so cosine similarity equals dot product:
```
cos(a, b) = (a · b) / (||a|| ||b||)   ;  if ||a|| = ||b|| = 1, cos = a · b
storage_bytes = num_vectors × dimensions × bytes_per_dimension
```
For example, 5 million vectors at 1,536 dimensions in float32 need about 30.7 GB before index overhead; float16 halves that, int8 quantisation quarters it, each with small recall loss to measure. Model version is part of every record: vectors from different models live in different spaces, so a model change means a new index built in parallel, evaluated, then swapped. Asymmetric models require different prefixes or instructions for queries versus documents; applying the document format to queries silently degrades recall.

## Diagram

```text
+--------------------------+
| Chunks                   |
+--------------------------+
              |
              v
+--------------------------+
| Batch embedding calls    |
+--------------------------+
              |
              v
+--------------------------+
| Vectors + model version  |
+--------------------------+
              |
              v
+--------------------------+
| Write to index           |
+--------------------------+
              |
              v
+--------------------------+
| Re-embed on model change |
+--------------------------+
```

## Worked example
Hypothetical: 2.4 million chunks averaging 420 tokens is about 1.0 billion tokens. At an invented price of $0.02 per million tokens, a full embed costs roughly $20 and, at 3,000 requests/minute with 100 chunks per request, takes about 8 minutes of API time. The real cost driver is re-embedding: a nightly full rebuild would cost $20 × 365 ≈ $7,300 a year and churn the index daily, while hash-based incremental updates touching 1.5% of chunks cost about $0.30 a night. When the team later trials a 3,072-dimension model, storage doubles and query latency rises, so they require a recall@10 gain of at least 3 points on their evaluation set to justify migration.

## Comparisons & trade-offs
| Choice | Strength | Weakness | Use when |
|---|---|---|---|
| Hosted embedding API | No GPU ops, strong models | Per-token cost, data leaves boundary | Most product RAG systems |
| Self-hosted open model | Data control, predictable cost at scale | GPU capacity, upgrades are your job | Regulated data, very high volume |
| Full re-embed nightly | Simple, always consistent | Cost, index churn | Tiny corpora only |
| Hash-incremental updates | Cheap, fast freshness | Cache and deletion logic needed | Default for real corpora |
| Float32 vectors | Maximum fidelity | Largest storage/memory | Small indexes, exact search |
| Quantised (int8/binary) | 4–32× smaller, faster | Recall loss to validate | Large indexes, first-stage retrieval |

## Failure modes & traps
- **Mixing model versions** in one index: similarity scores become meaningless across spaces. Version-tag every vector.
- **Truncation without warning:** chunks longer than the model limit lose their tail; enforce chunk size below the limit and log truncations.
- **Normalisation mismatch:** query vectors not normalised while documents are, skewing dot-product ranking.
- **No dead-letter handling:** one poison chunk blocks a batch forever or vanishes silently, leaving a coverage hole.
- **Embedding boilerplate:** navigation text and footers produce near-identical vectors that pollute results; clean before embedding.
- **Cache keyed only on text:** after a model change, stale vectors are reused. Include model ID and preprocessing version in the key.

## Interview follow-ups
**Q1: How do you migrate to a new embedding model?** Build a parallel index, evaluate recall on a labelled set, dual-write during transition, swap reads atomically, keep the old index for rollback.
**Q2: API returns 429s during a bulk load. Response?** Token-bucket rate limiting, backoff with jitter, resumable checkpoints per batch, and idempotent writes so retries do not duplicate vectors.
**Q3: How do you prove the pipeline is complete?** Reconcile counts: chunks in source = vectors indexed + dead-lettered, per document version, with alerts on divergence.
**Q4: Dimensions: 384 vs 3,072?** Higher dimensions can capture finer distinctions but cost storage and latency; decide by measured recall per dollar on your corpus, not leaderboard rank.
**Q5: Multilingual corpus?** Use a multilingual model, keep language metadata for filtering, and evaluate recall per language, since averages hide weak languages.

## Deep dive — derivations, edge cases and decision rules

Throughput in an embedding pipeline is set by the tightest of three limits: provider rate limits in requests and tokens per minute, network and serialisation overhead, and index write capacity. Batching trades latency for efficiency because each request carries fixed overhead; with batch size $B$ and per-request overhead $t_0$, overhead per chunk falls as $t_0/B$, while a failed batch retries $B$ chunks at once. A token bucket formalises politeness: tokens accumulate at the allowed rate, each request spends tokens proportional to its size, and bursts are permitted only up to bucket capacity. Backoff with jitter prevents synchronised retries from recreating the overload that caused the first rejection.

Caching changes the cost equation from corpus size to churn. If a fraction $\delta$ of chunks change per cycle and the cache key includes model identifier, preprocessing version, and normalised text hash, embedding spend per cycle scales with $\delta$ rather than with the whole corpus. Quantisation trades memory for ranking fidelity: storing each dimension in $b$ bytes gives $Ndb$ bytes for $N$ vectors of dimension $d$, and reducing precision perturbs dot products by an amount that matters most when the gap between the $k$-th and $(k{+}1)$-th neighbour is small. That is why quantisation should be validated as recall at the operating $k$, ideally with exact rescoring of a shortlist.

$$
\mathrm{bytes}=N\,d\,b, \qquad \mathrm{cost}_{cycle}\approx \delta \cdot \mathrm{cost}_{full}, \qquad \mathrm{overhead/chunk}=\frac{t_0}{B}
$$

Hypothetical sensitivity analysis: $8$ million chunks at $1{,}024$ dimensions occupy about $32.8$ GB in float32, $16.4$ GB in float16, and $8.2$ GB in int8, before index overhead. Suppose measured recall@10 is $0.960$ in float32, $0.958$ in float16, and $0.941$ in int8, and that int8 with exact rescoring of the top $100$ candidates recovers recall@10 to $0.957$ while adding a few milliseconds. If memory is the binding constraint, int8 plus rescoring dominates float16 on both size and recall; if latency is binding and memory is plentiful, float32 simplicity wins. Meanwhile, if daily churn is $\delta=0.01$, hash-incremental updates cost about $1\%$ of a full re-embed each day, so a nightly full rebuild spends roughly one hundred times more for the same freshness. The sensitivity drivers are churn, neighbour-score gaps, and which resource is actually scarce.

Edge cases begin with silent truncation when a chunk exceeds the model's input limit, especially with multilingual text where token counts per character differ. Asymmetric models expect different instruction prefixes for queries and documents; swapping them degrades recall without raising errors. Normalisation mismatches, where documents are unit-normalised and queries are not, distort dot-product ranking. Poison chunks, such as a single enormous base64 blob, can fail every batch they join unless the pipeline isolates failures down to individual records and dead-letters them with reasons. Deletions are the forgotten direction: a chunk removed from the source must leave the index, or the system keeps answering from retracted content.

Decision rules: key the cache by model, preprocessing version, and text hash; checkpoint per batch so a crashed run resumes instead of restarting; reconcile source chunk counts against indexed plus dead-lettered counts every run. Enforce a maximum chunk length below the model limit and log truncations as defects. Treat a model change as a new index built in parallel, evaluated on labelled queries, and swapped atomically with the old index retained for rollback. Choose dimension and precision by measured recall per gigabyte and per millisecond on your corpus, per language where relevant, rather than by leaderboard position.

### Sources
- OpenAI, Embeddings guide: https://platform.openai.com/docs/guides/embeddings
- Sentence Transformers documentation: https://www.sbert.net/

## Cheat sheet
- Cache key = hash(model + preprocessing version + text); embed only changes.
- Batch, rate-limit with a token bucket, backoff with jitter, dead-letter poison chunks.
- Normalise vectors; cosine then equals dot product.
- Storage = vectors × dimensions × bytes; quantise only with measured recall loss.
- New model = new index, evaluated, swapped atomically.
- Reconcile source chunks vs indexed vectors every run.
