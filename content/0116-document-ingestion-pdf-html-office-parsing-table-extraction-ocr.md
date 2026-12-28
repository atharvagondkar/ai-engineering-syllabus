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

## Deep dive — derivations, edge cases and decision rules

Layout reconstruction is a clustering problem over glyph geometry. A born-digital PDF gives characters with coordinates and font information; an extractor groups characters into words by horizontal gaps, words into lines by vertical overlap, and lines into blocks by spacing and column detection. Each grouping threshold can fail: tight letter-spacing splits words, justified text stretches gaps until one line looks like two columns, and superscripts sit above the baseline where a naive line cluster discards them. Reading order then imposes a sequence on blocks, which is ambiguous for sidebars, pull quotes, and footnotes. This is why two extractors can disagree on the same visually flawless page, and why evaluation must compare structured output against a golden set rather than eyeball one sample.

OCR quality is measured by edit distance. Character error rate counts substitutions, deletions, and insertions against reference characters, so a page with $\mathrm{CER}=0.02$ still contains roughly one wrong character in fifty, concentrated in exactly the tokens that matter: numbers, names, and codes. Word-level confidence from the OCR engine lets a pipeline route only low-confidence pages to a stronger engine or human review. Table extraction has its own metric, cell-level precision and recall, because a table can have every character correct and still be useless if values are assigned to the wrong row.

$$
\mathrm{CER}=\frac{S+D+I}{N_{ref}}, \qquad F_1^{cell}=\frac{2\,P_{cell}R_{cell}}{P_{cell}+R_{cell}}
$$

Hypothetical sensitivity analysis: an archive of $200{,}000$ pages is $70\%$ born-digital, $20\%$ clean scans, and $10\%$ poor scans. Sending everything to OCR at an invented $\$0.004$ per page costs $\$800$ and, worse, replaces perfect embedded text with OCR errors on the born-digital majority. Routing by extractable-text density sends only $60{,}000$ pages to OCR, costing $\$240$. Within those, suppose pages with mean word confidence below $0.85$ are $15\%$ of scanned pages and contain most numeric errors; escalating those $9{,}000$ pages to a vision model at $\$0.03$ adds $\$270$ but targets the error mass. Total spend is lower than blanket OCR and accuracy is higher, because each page is processed by the cheapest method that can handle it. The decision variable is the confidence threshold, tuned on a labelled sample with numeric-field accuracy reported separately.

Edge cases include scanned pages rotated $180$ degrees, handwriting in margins that OCR turns into confident nonsense, encrypted PDFs that extract as empty, and HTML pages whose meaningful content is rendered by scripts after load. Office files hide tracked changes, comments, and embedded spreadsheets that may contain the actual numbers. Watermarks and confidentiality footers repeat on every page and, if retained, make every chunk match queries about confidentiality. Duplicate documents under different names inflate retrieval with near-identical chunks unless content hashing collapses them while preserving the list of source locations.

Decision rules: detect type by content rather than extension, decide OCR page by page using text density and glyph quality, and store provenance for every element: document, page, bounding box, parser version, and confidence. Keep tables both as structured cells and as a readable rendering, repeat header rows when a table crosses pages, and strip repeated headers and footers from body text. Maintain a golden set spanning each document family, report CER, cell $F_1$, and downstream retrieval recall per family, and version extractions so a parser upgrade is a measured migration with rollback. Log every failed document with a reason; silent skips become invisible holes in coverage that users discover as wrong answers.

### Sources
- Tesseract OCR project: https://github.com/tesseract-ocr/tesseract
- Apache Tika: https://tika.apache.org/

## Cheat sheet
- PDF = glyph coordinates; layout must be reconstructed, not assumed.
- Route by content type; OCR only pages that need it.
- Keep tables structured plus a Markdown rendering; repeat headers across page breaks.
- Strip repeated headers/footers; store page, bounding box, parser version, confidence.
- Evaluate with CER, table cell F1, and downstream retrieval recall.
- Hash-deduplicate documents; log every failure, never skip silently.
