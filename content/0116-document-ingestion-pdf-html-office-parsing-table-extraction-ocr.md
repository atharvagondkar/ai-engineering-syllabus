---
title: Document ingestion (PDF/HTML/Office parsing, table extraction, OCR)
group: TRACK C — AI Engineering (builder track)
order: 116
---
# Document ingestion (PDF/HTML/Office parsing, table extraction, OCR)

> C2. Data engineering for AI [P1/L2–L3]

## Definition
Document ingestion converts files such as PDF, HTML, DOCX, PPTX, and scanned images into structured, searchable content: text blocks with reading order, headings, tables, captions, page numbers, and metadata. It is the first stage of most retrieval-augmented generation systems. Unlike plain text extraction, good ingestion preserves layout semantics — which cell belongs to which row and column, which footnote qualifies which paragraph, and which heading governs a clause.

## Intuition
A PDF is not a document in the human sense; it is a set of drawing instructions that place glyphs at coordinates. Extractors must reconstruct words, lines, columns, and tables from geometry. That is why a visually perfect annual report can extract as interleaved columns and detached numbers. Ingestion quality therefore sets a ceiling on retrieval: if a table row is scrambled at parse time, no embedding model or reranker can recover the original relationship.

## How it works / Formal theory
A typical pipeline detects file type by content, not extension, then routes: HTML through a boilerplate remover and DOM parser; DOCX/PPTX through their XML structure; born-digital PDF through a layout-aware parser; scanned pages through OCR such as Tesseract or a cloud vision service. Layout analysis segments pages into blocks and classifies them as title, paragraph, table, figure, header, or footer. Reading order is inferred from coordinates, handling multi-column pages.

Table extraction uses ruled lines when present, or whitespace alignment and cell-coordinate clustering when borders are absent. Output should keep both a rendered form, such as Markdown, and structured cells with row/column spans. OCR confidence per word lets low-confidence tokens be flagged; character error rate is:
```
CER = (substitutions + deletions + insertions) / reference_characters
```
Headers, footers, page numbers, and watermarks are detected by repetition across pages and removed from body text but retained in metadata. Each extracted element carries provenance: document ID, page, bounding box, parser version, and extraction confidence, enabling citations and reprocessing when parsers improve. Deduplication by content hash avoids indexing the same document uploaded under five names.

## Diagram

```text
+-----------------------+
| PDF/HTML/Office       |
+-----------------------+
            |
            v
+-----------------------+
| Parse layout + tables |
+-----------------------+
            |
            v
+-----------------------+
| OCR where needed      |
+-----------------------+
            |
            v
+-----------------------+
| Clean text + metadata |
+-----------------------+
            |
            v
+-----------------------+
| Chunk-ready documents |
+-----------------------+
```

## Worked example
Hypothetical: a policy library holds 40,000 PDFs averaging 12 pages. A sample audit of 200 documents finds 78% born-digital, 15% scanned, and 7% mixed. Routing only scanned pages to OCR cuts OCR volume from 480,000 pages to about 105,600 pages. Table extraction is validated on 300 known tables: cell-level F1 is 0.93 for ruled tables but 0.71 for borderless ones, so borderless tables also get a page-image crop stored for verification. Retrieval evaluation later shows answers citing fee tables improve from 62% to 84% correct after tables are stored as structured rows instead of flattened text. The numbers are invented for illustration; the audit-then-route method is the point.

## Comparisons & trade-offs
| Approach | Strength | Weakness | Best for |
|---|---|---|---|
| Plain text extraction (e.g. PyPDF) | Fast, free, simple | Loses tables, columns, order | Simple single-column PDFs |
| Layout-aware parser | Headings, tables, reading order | Slower, more tuning | Reports, contracts, manuals |
| OCR | Handles scans and images | Errors on handwriting, cost | Scanned archives |
| Vision-language model parsing | Understands complex layouts | Cost, latency, hallucinated cells | Hard pages, escalation path |
| HTML DOM parsing | Structure already explicit | Boilerplate, scripts, dynamic content | Web pages, help centres |
| Office XML parsing | Styles and tables preserved | Tracked changes, embedded objects | DOCX/PPTX corpora |

## Failure modes & traps
- **Flattened tables:** “Revenue 2023 2024 10 12” loses which value belongs to which year. Preserve cell structure.
- **Header/footer pollution:** repeated confidentiality footers dominate embeddings and match every query. Strip repeated blocks.
- **OCR digit confusion:** 1,000 read as 7,000 in a fee schedule. Validate numeric fields and keep confidence scores.
- **Reading-order errors:** two-column pages interleave sentences, producing fluent nonsense chunks.
- **Password/encrypted or corrupt files:** silently skipping them creates invisible coverage gaps; log and report per-document status.
- **Losing provenance:** without page and bounding box, citations cannot be verified and parser regressions cannot be localised.

## Interview follow-ups
**Q1: How do you decide whether a PDF needs OCR?** Measure extractable text per page and glyph quality; pages with near-zero text or image-only content go to OCR, page by page rather than document by document.
**Q2: How do you evaluate ingestion quality?** Build a golden set with known text, tables, and reading order; report CER for OCR, cell F1 for tables, and downstream retrieval recall, since parse quality only matters through its effect.
**Q3: A table spans three pages. What do you store?** One logical table with repeated header rows recognised, page provenance per row, and chunks that repeat the header so each retrieved fragment is interpretable.
**Q4: When is a vision model worth it?** As an escalation for low-confidence or complex pages, with structured output validated against cell counts; not as the default for millions of simple pages.
**Q5: How do you handle parser upgrades?** Version every extraction, reprocess into a new index, compare golden-set metrics, and swap atomically so rollback is possible.

## Cheat sheet
- PDF = glyph coordinates; layout must be reconstructed, not assumed.
- Route by content type; OCR only pages that need it.
- Keep tables structured plus a Markdown rendering; repeat headers across page breaks.
- Strip repeated headers/footers; store page, bounding box, parser version, confidence.
- Evaluate with CER, table cell F1, and downstream retrieval recall.
- Hash-deduplicate documents; log every failure, never skip silently.
