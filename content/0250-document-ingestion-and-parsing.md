---
title: Document ingestion and parsing
group: Latest — Dec 2026 update
order: 250
---
# Document ingestion and parsing

> L4. RAG & retrieval engineering (2026)

## Definition

Document ingestion and parsing is the pipeline that turns source material — PDFs, Office files, HTML, wikis, tickets, databases — into clean, structured, metadata-rich text ready for chunking and indexing in a retrieval system. It covers layout-aware parsing, table extraction, OCR for scanned pages, deduplication, metadata and permission capture, and the update/delete lifecycle that keeps the index synchronised with sources. Retrieval quality is capped by ingestion quality: text that parsing mangled or dropped cannot be retrieved, however good the embeddings.

## Intuition

Most RAG failures blamed on the model are ingestion failures in disguise: the table whose columns scrambled, the scanned contract indexed as empty text, the deleted policy still answering questions, the restricted document searchable by everyone. Ingestion is unglamorous data engineering — parsers, schemas, change feeds, reconciliation jobs — and it decides whether the clever parts downstream have anything true to work with.

## How it works / Formal theory

Pipeline stages: (1) Connect and sync — pull from sources via APIs/webhooks/change-data-capture; track source id, version, modified time, ACLs. (2) Parse — layout-aware extraction preserving headings, lists, tables, reading order; tools range from PyMuPDF/pdfplumber and Apache Tika to ML layout parsers (Docling, Unstructured, cloud Document AI / Azure Document Intelligence / AWS Textract). (3) OCR fallback for image-only pages, with confidence scores. (4) Normalise — unicode, whitespace, boilerplate removal (headers/footers/page numbers), language detection. (5) Enrich metadata — title, section path, author, dates, source URL, permissions, document type. (6) Deduplicate — exact hash plus near-duplicate detection (MinHash/simhash) so the same policy in five folders does not flood results. (7) Chunk, embed, index — with document version stamps so updates replace, not accumulate.

```
doc record = {source_id, version, hash, acl[], metadata, chunks[]}
sync rule:  hash changed -> reparse + reindex; source deleted -> tombstone + purge
quality gates: empty-text rate, OCR confidence, table-parse success, language mix
```

Freshness is a design parameter: define per-source SLOs (support articles within 15 minutes, contracts nightly), implement incremental sync rather than full re-crawls, and reconcile counts (source documents vs indexed documents) on a schedule — silent sync breakage is the top cause of "the bot answered from last year's policy". Permission-aware indexing stores ACLs on every chunk and filters at query time by the requester's identity; post-filtering top-k results after retrieval both leaks counts and starves results, so filter inside the search where the store supports it.

Tables deserve special handling: extract as structured rows or markdown with headers repeated, keep table title/caption attached, and consider indexing row-level chunks for lookup-style questions. Figures and charts: caption extraction or vision-model descriptions, indexed as text with page references.

## Diagram

```text
  document ingestion:
  sources (PDF/HTML/office/scans) --> [parse: text, tables, layout]
        --> [clean + metadata: source, date, ACL, version]
        --> [chunk] --> [embed] --> [index]
  failures hide here: bad OCR, lost tables, stale versions indexed
  alongside new; keep raw + parsed for reprocessing
```

## Worked example

Hypothetical: a bank's policy RAG over 12,000 PDFs and wiki pages. Audit finds 9% of PDFs are scanned images indexed as near-empty text, tables in fee schedules parse into scrambled columns, and deleted circulars remain searchable. Fixes: OCR fallback triggered when extracted text < 100 chars/page (recovers the 9%, OCR confidence logged, low-confidence pages flagged); layout parser for tables with header repetition (fee-table questions accuracy 52% → 88% in eval); source-sync with tombstones and nightly reconciliation (source vs index counts, alert on drift > 0.5%); ACLs captured per document and enforced as query filters (a red-team test with a junior-role account retrieves zero restricted chunks). Overall answer accuracy on the golden set rises from 68% to 87% before any model or embedding change.

## Comparisons & trade-offs

| Parsing approach | Strength | Weakness | Fits |
|---|---|---|---|
| Plain text extraction (PyMuPDF) | Fast, free | Tables/columns scramble | Simple born-digital docs |
| Layout-aware ML parsers (Docling/Unstructured) | Structure, tables, reading order | Compute cost, tuning | Mixed enterprise corpora |
| Cloud document AI (Textract etc.) | OCR + forms + tables managed | Per-page cost, data residency | Scanned/forms-heavy |
| Vision-LLM page parsing | Handles complex layouts, charts | Cost/latency per page, variability | High-value complex docs |
| Native source APIs (wiki/Confluence) | Clean structure + ACLs + versions | Per-source integration | Where available — prefer |
| HTML scraping | Universal | Boilerplate, brittle | Public web content |

## Failure modes & traps

- Indexing scanned PDFs as empty text and never noticing; monitor empty/low-text page rates per source.
- Header/footer/page-number boilerplate in every chunk, polluting embeddings and citations.
- No delete propagation: removed or superseded documents keep answering. Tombstones plus reconciliation are mandatory.
- ACLs captured at document level but lost at chunk level, or enforced by post-filtering. Permissions travel with every chunk into query filters.
- Duplicate documents flooding top-k with five copies of one policy, crowding out diverse evidence.
- Re-embedding everything on every sync: cost and downtime. Hash-based change detection, incremental updates.

## Interview follow-ups

**Q1. RAG answers are wrong; where do you look first?** Ingestion audit: parse quality, empty-text rate, table handling, freshness/reconciliation, ACL filtering — before touching models or prompts. Check whether the right text is even in the index.

**Q2. How do you keep the index fresh?** Incremental sync via webhooks/CDC/polling with hash change detection, per-source freshness SLOs, tombstone deletes, and scheduled source-vs-index reconciliation with alerts.

**Q3. How do you handle tables and scanned docs?** Layout-aware parsing with header repetition and row-level chunks for tables; OCR fallback on low-text pages with confidence logging and quality gates.

**Q4. Permission-aware search design?** Capture ACLs at ingestion onto every chunk, filter inside the search by requester identity, test with restricted accounts. Never rely on the model to withhold retrieved text.

**Q5. Deduplication strategy?** Exact content hash for identical files, near-duplicate detection for versions/copies, canonical-source preference in ranking, and version stamps so updates replace rather than accumulate.

## Deep dive — derivations, edge cases and decision rules

Ingestion quality caps retrieval quality through a simple multiplicative chain. For a fact to be answerable, its document must be synced, its page parsed into usable text, its table structure preserved if the fact lives in a table, and its chunk indexed with correct permissions. If those stages succeed with probabilities $s_1, s_2, s_3, s_4$ for a given fact, the ceiling on answer accuracy for that fact is their product:

$$P(\text{answerable}) \le \prod_i s_i$$

No embedding model or reranker can exceed that ceiling, because retrieval cannot return text that never entered the index in recognisable form. This is why ingestion audits precede model work: measuring empty-text rate, table-parse success, sync lag, and ACL correctness estimates each $s_i$, and the smallest factor is where money should go. Near-duplicate detection has its own arithmetic — MinHash signatures estimate Jaccard similarity between document shingle sets, letting you flag probable duplicates at scale without pairwise comparison — but the decision it feeds is canonicalisation: which copy is authoritative, and do the others get suppressed or merely demoted?

Quantify with a hypothetical legal-research corpus of 60,000 contracts averaging 18 pages. An audit samples 400 documents and finds 6% of pages are scanned images yielding near-empty text, table extraction mangles about 25% of fee and liability tables, and 3% of documents in the index were deleted or superseded at source. For a fact inside a scanned exhibit table, the ceiling is roughly $0.94 \times 0.75 \approx 0.71$ before retrieval even starts — and that assumes sync and permissions are perfect. Fixes priced against the ceiling: OCR fallback on low-text pages lifts the first factor to about 0.995; a layout-aware parser lifts table success to about 0.93; together the ceiling rises to roughly 0.925, a 21-point gain available nowhere else in the stack. Sensitivity check: if instead the team spends the same budget on a better embedding model that improves retrieval recall on indexed text from 0.88 to 0.92, end-to-end fact coverage moves from $0.71 \times 0.88 \approx 0.62$ to $0.71 \times 0.92 \approx 0.65$ — three points, because the ingestion ceiling multiplies everything downstream. Order of investment is not a matter of taste; the product formula decides it.

Edge cases lurk in formats and lifecycles. Password-protected or rights-managed PDFs parse as empty and need explicit handling rather than silent indexing. Multi-column layouts read across columns produce grammatically plausible nonsense that embeddings happily index. Footnotes and endnotes detach from the clauses they qualify, so a retrieved chunk states a rule without its exception. Documents updated in place with the same identifier defeat naive change detection unless content hashes are compared. ACLs captured at ingestion go stale when permissions change at source; permission sync needs its own freshness budget, tighter than content sync. Language detection misfires on short or mixed-language documents, routing them to the wrong analyser. Embedded spreadsheets and attachments inside PDFs and emails are invisible to page-level parsers unless explicitly extracted.

Operational thresholds: if empty or low-text pages exceed roughly 1–2% for a source, then OCR fallback and parser investigation come before any retrieval tuning. If table-bearing documents drive a meaningful share of questions, then require layout-aware parsing with header repetition and measure table-question accuracy separately. If source-versus-index count drift exceeds about 0.5%, then alert and reconcile, because silent sync breakage compounds. If permission changes are not reflected within minutes for sensitive corpora, then treat ACL sync as a security bug, not a freshness preference. If near-duplicates exceed a few percent of the corpus, then canonicalise before indexing so top-k is not five copies of one document. If a parser upgrade is proposed, then re-run ingestion quality gates on a sampled audit set and compare ceilings, not just downstream vibes.

### Sources

- Docling Technical Report: https://arxiv.org/abs/2408.09869
- Apache Tika project: https://tika.apache.org/

## Cheat sheet

- Parse layout-aware; OCR fallback on low-text pages; tables keep headers and captions.
- Metadata + ACLs on every chunk; permissions filter inside search.
- Incremental sync, hash change detection, tombstone deletes, reconciliation alerts.
- Dedupe exact + near-duplicate; version-stamp so updates replace.
- Monitor empty-text rate, OCR confidence, freshness lag per source.
