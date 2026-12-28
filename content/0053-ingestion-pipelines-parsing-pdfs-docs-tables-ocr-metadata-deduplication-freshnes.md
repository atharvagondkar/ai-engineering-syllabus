---
title: Ingestion pipelines (parsing PDFs/docs/tables, OCR, metadata, deduplication, freshness/updates, deletions)
group: TRACK B — AI foundations, LLMs, RAG, agents & evals
order: 53
---
# Ingestion pipelines (parsing PDFs/docs/tables, OCR, metadata, deduplication, freshness/updates, deletions)

> B5. Search, RAG and knowledge systems [P0/L2, P1/L3]

## Definition
An ingestion pipeline converts source documents — PDFs, office files, HTML, tables, scans — into clean, chunked, embedded, permission-tagged index entries, and keeps them current through updates and deletions. Stages include extraction/parsing, OCR for scanned material, normalisation, metadata enrichment, deduplication, chunking, embedding, indexing, and freshness management with change detection.

## Intuition
Retrieval quality is capped by what ingestion put in the index. A brilliant search over garbled OCR, duplicated drafts, and last year's policy returns confident wrong answers. Ingestion is the supply chain: unglamorous, and the place where most enterprise RAG quality is actually decided.

## How it works / Formal theory
Parsing must preserve structure: headings, reading order in multi-column PDFs, tables with headers, lists, footnotes, and captions. OCR adds a confidence-scored text layer for scans; low-confidence pages route to better engines or human review. Normalisation removes boilerplate, fixes encoding, and standardises dates and numbers. Metadata enrichment attaches source, owner, version, effective dates, language, and access-control lists — captured at ingest, because retrofitting permissions later is error-prone. Deduplication uses content hashes for exact copies and near-duplicate detection (shingling/MinHash) for drafts differing by a paragraph.

```
freshness SLA: publish -> searchable latency (target minutes-hours, by source criticality)
change detection: hash comparison or source webhooks; deletions propagate as tombstones
quality gates: parse success rate, OCR confidence, empty-chunk rate, metadata completeness
```

Incremental pipelines process only changed documents, keyed by stable IDs and content hashes, with idempotent writes so retries do not duplicate chunks. Deletions must remove chunks from lexical and vector indexes and caches within a stated SLA — a withdrawn policy still retrievable is both a correctness and compliance failure. Dead-letter queues capture parse failures for inspection instead of silent drops.

## Diagram

```text
+--------------------------+
| Sources PDFs/docs        |
+--------------------------+
              |
              v
+--------------------------+
| Parse + OCR + tables     |
+--------------------------+
              |
              v
+--------------------------+
| Metadata + dedupe        |
+--------------------------+
              |
              v
+--------------------------+
| Chunk + embed            |
+--------------------------+
              |
              v
+--------------------------+
| Index, freshness tracked |
+--------------------------+
```

## Worked example
Hypothetical: a bank ingests 40,000 policy and procedure documents. Initial pipeline: naive PDF text extraction scrambles two-column pages, tables lose headers, and three draft versions of each policy are indexed alongside the approved one. Answer accuracy stalls at 68% with frequent citations to drafts. Rebuild: layout-aware parser, table extraction to markdown, version status from the document system as metadata with drafts excluded, near-duplicate clustering, and ACLs copied from source. Accuracy rises to 84% with the same model and prompts. Ingestion, not generation, was the bottleneck.

## Comparisons & trade-offs
| Approach | Strength | Weakness |
|---|---|---|
| Batch full re-ingest | Simple, consistent | Slow, costly at scale |
| Incremental/hash-based | Fast freshness, cheaper | Change-detection complexity |
| Layout-aware parsing | Structure, tables preserved | Cost, tooling maturity varies |
| OCR everything | Uniform text layer | Errors on native PDFs, cost |
| Source-system metadata | Authoritative version/ACL | Integration per source |
| LLM-extracted metadata | Flexible enrichment | Hallucination, cost, audit needs |

## Failure modes & traps
- Drafts and superseded versions indexed as equals to approved documents.
- ACLs not captured at ingest, forcing over-broad retrieval later.
- Silent parse failures: empty or garbled chunks nobody monitors.
- Deletions not propagated; withdrawn content keeps answering questions.
- Duplicate and near-duplicate chunks flooding top-k.
- OCR errors on numbers and names in scanned financial documents.
- No lineage: cannot answer which source version produced a chunk.

## Practical playbook
Instrument the pipeline with per-source dashboards: documents received, parse success, OCR confidence distribution, chunks produced, metadata completeness, freshness lag, and deletion propagation time. Alert on anomalies — a source suddenly producing half its usual chunks signals a format change upstream. Keep raw originals in immutable storage so re-parsing with a better tool does not require re-collecting from sources, and version the pipeline itself so index builds are reproducible. Sample-audit chunks weekly by eye, especially tables and scanned pages, because aggregate metrics hide structural garbage. Contract with source owners on change feeds and deletion events rather than polling guesses; where only polling exists, hash-diff on a schedule matched to the freshness SLA. Test the deletion path end to end regularly with a canary document: publish, verify searchable, delete, verify gone from every index and cache within SLA.

Pipeline observability should extend to cost: embedding spend per source, OCR pages processed, and re-ingestion churn caused by sources that republish unchanged documents with new timestamps. Hash-based change detection usually eliminates most churn; where sources cannot provide stable IDs, content hashing becomes the identity. Also plan backfills as first-class operations with rate limits and progress tracking, because parser upgrades and embedding model changes require reprocessing the entire corpus without downtime — blue-green index builds with alias swaps make this routine rather than heroic.

## Interview follow-ups
**Q1: Biggest ingestion quality lever?** Usually version/status hygiene and structure-preserving parsing; drafts and scrambled tables poison everything downstream.
**Q2: How do deletions work?** Tombstone events propagate to lexical, vector, and cache layers within SLA; verified by canary tests.
**Q3: Deduplication method?** Exact hashes plus near-duplicate detection via shingling/MinHash; keep the authoritative version, link the rest.
**Q4: OCR strategy?** Native text first; OCR only scanned pages, confidence-gated, with numbers/names validated.
**Q5: Freshness SLA design?** By source criticality: minutes for policy changes, hours for reference material; measure publish-to-searchable lag.

## Deep dive — derivations, edge cases and decision rules

### Identity, change detection and the arithmetic of freshness

An ingestion pipeline is, at heart, a synchronisation problem between a source of truth and an index, and its correctness rests on identity. Each document needs a stable ID that survives edits, plus a content hash $H(\text{bytes})$ that changes exactly when content changes. With those two, incremental ingestion is a set operation: documents whose hash differs from the stored hash are reprocessed, IDs present in the index but absent from the source are deletions, and everything else is skipped. The saving is multiplicative — if a corpus of $N$ documents changes at rate $\lambda$ per day, full re-ingestion costs $O(N)$ embedding spend daily while hash-diffing costs $O(\lambda N)$, and for typical enterprise corpora where $\lambda$ is well under 1%, that is two orders of magnitude.

Freshness can be modelled as a queue. If updates arrive at rate $\lambda$ and the pipeline processes $\mu$ documents per unit time, utilisation $\rho=\lambda/\mu$ must stay comfortably below 1, because mean waiting time in a simple queue grows like $1/(\mu-\lambda)$ and explodes as $\rho \to 1$. A pipeline sized exactly for average load therefore has unbounded lag during the Monday-morning publishing surge; headroom is a freshness feature, not waste. Deletion latency deserves the same treatment as a separate service-level objective, since a withdrawn document remaining searchable is a compliance incident, whereas a new document arriving late is merely an inconvenience — asymmetric costs that argue for prioritising tombstone processing ahead of ordinary updates in the queue.

Near-duplicate detection scales through MinHash: shingle each document into word $n$-grams, hash each shingle under $k$ permutations, keep the minimum hash per permutation, and estimate Jaccard similarity from the fraction of matching minima,

$$\hat{J}(A,B) = \frac{1}{k}\sum_{i=1}^{k} \mathbb{1}\big[\min h_i(A) = \min h_i(B)\big], \qquad \text{Var}(\hat{J}) \approx \frac{J(1-J)}{k}$$

so $k=128$ signatures estimate similarity to within roughly ±0.04 standard error, enough to cluster drafts at a 0.85 threshold without pairwise comparison of the whole corpus.

### Sensitivity analysis (hypothetical)

Hypothetically, a 2-million-document corpus receives 8,000 updates and 300 deletions daily. Full nightly re-embedding at 1,500 tokens average would process 3 billion tokens a night; hash-diffed incremental processing touches about 12 million tokens, a 250× reduction, which converts embedding from the dominant cost into a rounding error and makes a 15-minute freshness SLA feasible. Now vary OCR quality: if 6% of pages are scans and OCR character accuracy drops from 99% to 96% on financial tables, digit errors roughly quadruple, and because numbers are exactly what users query, answer accuracy on the scanned slice can fall several points while corpus-wide metrics barely move — sensitivity is concentrated where measurement is thinnest. Similarly, if metadata completeness for effective-date falls from 99% to 90%, date-filtered queries silently lose a tenth of eligible documents, an error no ranking improvement can compensate.

### Edge cases and failure analysis

Multi-column PDFs and rotated pages scramble reading order; footnotes detach from their anchors; scanned tables lose cell boundaries so values migrate between rows. Encrypted or rights-managed files parse to empty text and, without an empty-chunk alarm, vanish silently. Sources that republish unchanged documents with fresh timestamps defeat timestamp-based change detection and cause re-embedding churn, which is why content hashing, not modification time, must be authoritative. Version sprawl is the semantic version of the same bug: drafts, redlines and the approved final all indexed as peers, with the draft sometimes ranking higher because it is longer. ACL capture fails in a characteristic way too — group names copied as strings break when groups are renamed, whereas stable group IDs survive. Finally, partial failures mid-batch leave an index that is neither the old nor the new state unless writes are idempotent and versioned, so a retried batch must converge to the same chunks rather than appending duplicates.

### Decision rules

- Treat stable ID plus hash over text, metadata and ACLs as the pipeline's contract; anything not hashed will eventually go stale.
- Set separate SLAs for update freshness and deletion propagation, with deletions queue-jumping ordinary work.
- Gate publication on quality metrics per source — parse success, OCR confidence, empty-chunk rate, metadata completeness — and quarantine, never silently drop, failures.
- Keep immutable raw originals so a better parser or embedding model can reprocess history without re-collecting from sources.
- Cluster near-duplicates with MinHash at a measured threshold and index only the authoritative version, keeping others as provenance.
- Run a canary document through publish–search–delete–verify-gone on a schedule; an untested deletion path should be assumed broken.

### Sources

- Apache Tika project (parsing toolkit) — https://tika.apache.org/
- Tesseract OCR engine — https://github.com/tesseract-ocr/tesseract

## Cheat sheet
- Parse structure, OCR selectively, enrich metadata and ACLs at ingest.
- Exclude drafts; dedupe exact and near copies; keep lineage.
- Incremental by hash/webhook; idempotent writes; dead-letter failures.
- Deletions tombstoned everywhere within SLA, canary-tested.
- Monitor parse success, OCR confidence, freshness lag per source.
