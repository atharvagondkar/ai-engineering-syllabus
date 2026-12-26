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

## Cheat sheet
- Parse structure, OCR selectively, enrich metadata and ACLs at ingest.
- Exclude drafts; dedupe exact and near copies; keep lineage.
- Incremental by hash/webhook; idempotent writes; dead-letter failures.
- Deletions tombstoned everywhere within SLA, canary-tested.
- Monitor parse success, OCR confidence, freshness lag per source.
