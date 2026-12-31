---
title: 'Embedding migration runbook in code: dual-write, backfill, reconciliation, alias swap and rollback'
group: Latest — Dec 2026 update
order: 555
---
# Embedding migration runbook in code: dual-write, backfill, reconciliation, alias swap and rollback

> Embeddings / vector stores · AI Engineering

## Definition

An **embedding migration** replaces the embedding model (or the vector store) under a live index without downtime or silent quality loss. The invariant that forces the whole runbook: vectors from different models occupy **different vector spaces**, so query and document vectors must always come from the same model — equal dimension does not imply compatibility, and cosine scores across spaces are meaningless. Every store therefore makes dimension (and usually metric) immutable per index, field, or column, and migration means building a parallel structure, keeping it current while it fills, proving completeness and quality, then flipping reads — query encoder and index together — with a rollback path that stays current until it is retired. This page is the implementation sequence: generation manifest, dual-write via outbox/CDC, resumable backfill with tombstones and version guards, reconciliation by ID and version, per-store cutover primitives, threshold recalibration, semantic-cache flush, and the vendor-to-vendor store migration that is a different problem. Pipeline basics are in embeddings generation pipelines (0118), release mechanics in blue-green/canary/shadow releases (0431), delete/ACL handling in freshness handling (0147).

> Evidence note: triggered by a seed post (Chandra Sekhar, 2026-12-29, https://lnkd.in/p/djW7Cy4v) claiming a Capgemini interview question — author claim, unverified, handbook promotion flagged. Store primitives below are from primary vendor documentation (Pinecone, Weaviate, Qdrant, pgvector, Milvus, Azure AI Search, Voyage/MongoDB, Cohere, OpenAI) with version gates stated; check your deployed version before relying on any of them. Hypothetical numbers are labelled.

## Intuition

You are rebuilding a library's catalogue in a new classification scheme while the library stays open. New books must be catalogued in both schemes the moment they arrive (dual-write), the existing shelves must be re-catalogued in the background without ever overwriting a fresher entry with a stale one (version guard), withdrawn books must not reappear from the backlog pile (tombstones), and before you move the "catalogue" sign you count every shelf against the accession register (reconciliation) and run test lookups (golden set, shadow traffic). Moving the sign is trivial; everything that makes it safe happens before and after. The two classic disasters are both sign errors: moving the sign before the new catalogue is complete, and handing readers the new scheme's decoder while the sign still points at the old catalogue — the alias swap in the database does not deploy your query encoder.

## How it works / Formal framework

- **Pin a generation manifest and enforce it in code.** Every vector and every request carries one generation: model name and version, dimension, chunking version, prefix/input-type/task-instruction contract, tokenizer and truncation limit, metric, normalisation. Stamp it on stored vectors (model/version/chunker/date) and assert at query time that encoder generation equals index generation; a mismatch must fail loudly, never return neighbours. Contract details are silent killers: Cohere `input_type` (search_document vs search_query), E5/BGE prefixes, and Gemini task instructions are part of the space, and getting them wrong degrades quality with no error.
- **Dual-write through an outbox or CDC, not two hopeful writes.** Naive app-level dual-write is non-atomic: a crash between writes is silent drift. Write once to the source of truth with a transactional outbox (or consume its change log via CDC), then an idempotent consumer applies insert/update/delete/ACL events to both indexes with per-key ordering. Deletes and ACL changes are first-class events — a migration that resurrects deleted documents or leaks across tenants is a privacy incident. Start dual-write **before** backfill, so the change stream covers the whole backfill window.
- **Backfill resumably, with a version guard and tombstones.** Snapshot the corpus at a watermark, re-embed in resumable batches (checkpoint progress, idempotent upserts keyed by document ID + source revision), throttle below live-write and embedding-API rate-limit headroom. Two race rules: backfill must never overwrite a fresher dual-written vector (compare source revision/version before writing), and deletes during backfill must leave **tombstones** so a stale snapshot row cannot resurrect a deleted document. Retain source text and preprocessing config — old vectors cannot be converted back, so without source there is nothing to re-embed.
- **Reconcile by ID + version, not by job exit.** Completeness proof is a set comparison: every live document ID present in the new index at the current source revision, counts and hashes per tenant/source, freshness lag near zero, delete/ACL parity sampled and counted. "The backfill job finished" proves nothing about the races above.
- **Gate on retrieval quality, ANN recall, and recalibrated thresholds.** Golden set from real queries (exact-ID, long-tail, unanswerable, per-language/per-tenant slices): recall@k, MRR, nDCG per slice. ANN parameters do not transfer — IVF centroids and HNSW settings tuned on old vectors must be retuned and ANN recall measured against brute force on the new distribution. Cosine thresholds are properties of (model, preprocessing, corpus, metric): measured best thresholds differ wildly across models (one small synthetic study: 0.635 vs 0.852/0.893), so recalibrate dedup/routing/abstention thresholds, hybrid-fusion weights, and semantic-cache thresholds on labelled pairs; prefer rank-based gates (top-k, margin over k+1, random-pair baseline percentiles) where possible. **Flush or version the semantic cache at cutover** — cached answers keyed in the old space must not serve new-space traffic.
- **Cut over atomically per generation, canary with pinning.** Flip a flag/alias that moves query encoder + index together; pin each user/tenant/request to one generation for its lifetime; log generation on every request so split-brain is detectable. Canary in steps (for example 5% → 50% → 100%) with pre-registered rollback triggers on slice recall, freshness, latency, and errors.
- **Rollback only while the old index is current.** Keep dual-writing to the old index (or keep a replayable change log) through the rollback window; a stale old index is not a rollback target. Decommission on a dated decision after the window, including dropping old columns/vectors where the store and version actually allow it.
- **Exceptions, with verification.** **Shared-space families** (Voyage-4 large/base/lite/nano, documented interchangeable in one space) allow asymmetric retrieval — large model for documents, lite for queries — with no re-index; this is designed compatibility, verify it for your pair. **Matryoshka (MRL)** models truncate safely to supported dimensions (a discrete menu: e.g. Voyage 256/512/1,024/2,048 on supporting models, Cohere Embed v4 256/512/1,024/1,536, OpenAI text-embedding-3 via `dimensions`); manual slicing needs re-normalisation, API-shortened vectors arrive normalised, query and document dimensions must match, and changing stored dimension still needs a new index/column — just no re-embedding if full vectors were retained. Slicing a non-MRL model destroys geometry. Adapter/Procrustes mapping between spaces is an advanced option only behind a hard recall gate with fallback to full re-embedding; calibrated in-place migration (dual-encode a reference sample, standardise scores, interleave) exists for when a second index is unaffordable, and naive score fusion during in-place migration is measurably poor — treat both as specialist paths, not defaults.

$$ \text{backfill time} = \frac{N}{\min(\text{embed throughput}, \text{rate limit}, \text{write headroom})} \qquad \text{storage} = N \times d \times \text{bytes} \times (1 + \text{ANN overhead}) $$

$$ \text{completeness} = \frac{|\{\text{ids in new index at current revision}\}|}{|\{\text{live ids in source}\}|} \;\to\; 1 \quad \text{with delete/ACL parity} $$

## Diagram

```text
Source of truth --outbox/CDC--> idempotent consumer --+--> [Old index] live reads
   (insert/update/delete/ACL, per-key order)          +--> [New index] shadow reads
Snapshot at watermark -> resumable backfill (version guard + tombstones)
   -> reconciliation by ID+version -> golden-set + ANN-recall + threshold gates
   -> alias/flag flip: query encoder + index together, pinned per user
   -> canary 5 -> 50 -> 100, semantic cache flushed/versioned
   -> rollback window (old index still dual-written) -> dated decommission
```

## Per-store primitives (check your deployed version)

| Store | What is fixed | Migration primitive |
|---|---|---|
| Pinecone | Index schema permanent: dimensions, metric, embedding model; integrated-embedding config cannot change on an existing index; at most one dense + one sparse slot, no multi-dense named vectors | New index + backfill + client repoint; no alias primitive documented; namespaces only help at equal dimension |
| Weaviate | Each collection is its own vector space; named vectors each own model/index | (A) Collection alias: instant switch + rollback, vendor-recommended for production. (B) Add named vector (v1.31+): existing objects stay unpopulated and must be backfilled (delete/reinsert or disable the re-vectorization check); older docs say a named vector cannot be deleted, newer recipes drop it — verify version before promising cleanup |
| Qdrant | Dense field size/distance fixed per named vector | Blue-green two collections + alias flip (any version), dual-write then scroll-backfill; or add/remove named vectors in place only on named-vector collections with server 1.18+ |
| pgvector | `vector(n)` dimension is schema; HNSW indexable up to 2,000 dims for `vector`, 4,000 for `halfvec`, 64,000 for bit | Parallel column `embedding_v2 vector(m)`, backfill, `CREATE INDEX CONCURRENTLY`, flag-flip reads, drop old later; 3,072-dim models need a `halfvec` cast index or reduced `dimensions` |
| Milvus | Vector field `dim` mandatory in schema; multiple vector fields supported | Collection alias reassignment (`alterAlias`) switches the app without code change; alias globally unique, one collection per alias |
| Azure AI Search | Vector field dimensions immutable after creation | Separate target index (preferred for production) or a second vector field in the same index, keeping old + new through validation and rollback |

## Vendor-to-vendor vector DB migration (same model, different store)

Moving stores without changing the model is a different problem: vectors carry over as data, no re-embedding, **because the space does not change**. The work is export/import fidelity (vectors, metadata, ACLs, tombstones), ANN index rebuild and parameter retuning in the new store (graph/centroid structures do not transfer), score-semantics parity (metric, normalisation, hybrid fusion), dual-write or CDC during the move, reconciliation by ID + version, and the same alias/flag cutover and rollback discipline. Beware "avoid re-embedding" product pitches that blur this with model migration: copying vectors is legitimate only while the model stays identical; the moment the model changes, the full runbook above applies. Managed migration tooling still needs the completeness and ACL-parity gates — a fast copy of the wrong set is still wrong.

## Worked example

Hypothetical (illustrative numbers only): $N = 15$M chunks moving from a 384-dim open model to a 768-dim model in pgvector. Raw storage: $15\text{M} \times 384 \times 4$ bytes $= 23$ GB old, $46$ GB new (FP32; halve for FP16), before HNSW overhead — and 768 is not assumed better; the golden set decides. Sequence: add `embedding_v2 vector(768)`; start outbox dual-write (new/updated chunks embedded by both models, deletes tombstoned in both); backfill the snapshot in resumable batches — at a throttled 3,000 chunks/s, $15\text{M}/3{,}000 = 5{,}000$ s $\approx$ 83 minutes, during which the version guard stops backfill rows overwriting dual-written updates; `CREATE INDEX CONCURRENTLY` HNSW on the new column; reconcile ID + revision sets per tenant to completeness 1.0 with delete parity; golden-set recall@10 and MRR per slice, ANN-vs-exact recall on the new geometry, thresholds recalibrated (the old dedup threshold is discarded, not copied); shadow reads compare top-k overlap; flag-flip 5% of tenants with encoder + column pinned together, semantic cache version bumped; rollback window two weeks with dual-write to the old column maintained; then drop the old column on the agreed date. Failure drill to rehearse before cutover: kill the backfill mid-batch and resume; delete a document during backfill and prove it stays deleted; flip only the index flag in staging and prove the generation assertion fires instead of serving cross-space neighbours.

## Failure modes

- **Mixed spaces:** new-model queries against old-model documents (same dimension, meaningless neighbours, no error) — prevented by the generation manifest assertion, not by care.
- **Backfill overwrites fresher writes:** no version guard, so the snapshot silently rolls back updates made during the window.
- **Delete resurrection:** no tombstones, deleted/ACL-revoked documents reappear in the new index at cutover.
- **Non-atomic dual-write drift:** crash between two app-level writes; without outbox/CDC and reconciliation the indexes diverge silently.
- **Alias/encoder split-brain:** database alias flipped, app still embedding queries with the old model (or rolling deploy mixes generations per request).
- **Threshold and cache carry-over:** old cosine/fusion/semantic-cache thresholds and cached answers leaking into the new space.
- **ANN settings copied:** IVF centroids/HNSW parameters from the old distribution; exact-search quality fine, approximate recall quietly poor.
- **Version-gate promises:** designing around Qdrant named-vector add/remove pre-1.18, Weaviate add-vector pre-v1.31, or Pinecone multi-dense vectors that do not exist; promising old-vector cleanup your version cannot do.
- **Stale rollback:** old index retained but not dual-written; rollback restores an old corpus and resurrects deletes.

## Decision table

| Situation | Primitive | Watch out |
|---|---|---|
| Model change, any store | Parallel index/field/column + dual-write + backfill + flip | Encoder and index move together, pinned |
| Store supports aliases (Weaviate, Qdrant, Milvus, ES/OS) | Blue-green collections + alias flip | Alias does not deploy the query encoder |
| pgvector | Parallel column + concurrent HNSW + flag flip | 2,000-dim HNSW ceiling; halfvec for 3,072 |
| Shared-space family (documented) | Swap query/document model size, no re-index | Verify vendor compatibility claim for your pair |
| MRL dimension reduction | Slice retained full vectors into new index/column | Supported sizes only; re-normalise manual slices; thresholds move |
| Store change, same model | Copy vectors + metadata/ACL, rebuild ANN, reconcile | Legitimate only because the space is unchanged |
| Cannot afford second index | Calibrated in-place migration (specialist) | Naive fusion loses heavily; measure before committing |

## Sources

- Seed trigger: Chandra Sekhar, 2026-12-29, https://lnkd.in/p/djW7Cy4v — Capgemini attribution author-claimed, unverified; handbook promotion flagged. Template-cluster antecedent (copy-cluster A, promo-flagged): https://www.linkedin.com/posts/v-chandra-sekhar_ai-engineer-interview-question-where-most-activity-7464864159243874304-wpkD
- Primary: Azure AI Search migration best practices — separate index preferred, dimensions immutable, vectorizer change does not regenerate vectors. https://docs.microsoft.com.mcas.ms/en-us/azure/search/vector-search-how-to-migrate-embedding-models
- Primary: Pinecone integrated embedding and index configuration — schema permanent, one dense + one sparse slot. https://docs.pinecone.io/guides/search/integrated-embedding ; https://docs.pinecone.io/guides/indexes/index-configuration
- Primary: Weaviate vectorizer migration, collection aliases, named-vector recipe. https://docs.weaviate.io/weaviate/tutorials/vectorizer-migration ; https://docs.weaviate.io/weaviate/tutorials/collection-aliases ; https://docs.weaviate.io/weaviate/recipes/swap-embedding-model-named-vectors
- Primary: Qdrant embedding model migration tutorial and 1.18 named-vector add/remove. https://qdrant.tech/documentation/tutorials-operations/embedding-model-migration/ ; https://qdrant.tech/blog/qdrant-1.18.x/
- Primary: pgvector — dimension schema, HNSW limits, halfvec. https://github.com/pgvector/pgvector/ ; Milvus alias and schema: https://milvus.io/api-reference/java/v3.0.x/v2/Collections/alterAlias.md ; https://milvus.io/docs/v2.4.x/schema.md
- Primary: Voyage embeddings and flexible dimensions — shared-space Voyage-4, Matryoshka menus. https://docs.voyageai.com/docs/embeddings ; https://docs.voyageai.com/docs/flexible-dimensions-and-quantization ; MongoDB automated embedding (full re-embed on model change): https://www.mongodb.com/docs/vector-search/crud-embeddings/automated-embedding/overview/
- Primary: OpenAI embeddings API dimensions; Cohere Embed v4 Matryoshka + input_type. https://platform.openai.com/docs/api-reference/embeddings ; https://docs.cohere.com/changelog/embed-multimodal-v4
- Secondary, labelled: dual-write/CDC failure modes https://www.aiagentichandbook.com/terms/dual-write/ ; threshold calibration measurements (small synthetic set) https://www.aicassindra.com/blogs/llm/embedding_similarity_threshold_calibration.html ; cross-model score mapping https://arxiv.org/html/2608.05857
- Cross-site companions: PM decision page, https://atharvagondkar.github.io/ai-pm-syllabus/0524-embedding-model-migration-as-a-product-decision-re-embedding-cost-dual-index-rollout-quality-gates-and-rollback.html ; system-design treatment, https://atharvagondkar.github.io/system-design-syllabus/0301-embedding-pipeline-design-and-re-embedding-migrations.html ; interview question (reported-claimed provenance), https://atharvagondkar.github.io/ai-interview-questions/0063-embedding-model-migration.html
