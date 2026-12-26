---
title: Multimodal RAG and ColPali-style page retrieval
group: Latest — Dec 2026 update
order: 353
---
# Multimodal RAG and ColPali-style page retrieval

## Definition

Multimodal RAG retrieves and reasons over non-text evidence — page images, tables, charts, diagrams, scanned forms — instead of only extracted text. ColPali (Faysse et al., 2024) is the reference approach for document pages: a vision-language model (PaliGemma-based) embeds each rendered PDF page as a set of patch-level vectors, queries are embedded as token vectors, and relevance is computed by late interaction (ColBERT-style MaxSim) between query tokens and page patches. There is no OCR, layout parsing or chunking stage; the page image is the index unit, and retrieved page images go directly to a vision-capable generator.

## Intuition

Text extraction destroys exactly the information many documents exist to convey: which cell a number sits in, what a chart's trend looks like, how a form's fields relate spatially, what a diagram connects to what. Pipelines that OCR-then-chunk inherit every parsing error and lose layout semantics. ColPali's bet is that modern vision encoders can index pages holistically and late interaction can localise query terms to page regions, so retrieval quality on visually rich documents beats text pipelines while the engineering pipeline gets shorter — render pages, embed, search.

## How it works / Formal theory

Indexing: render each page to an image; the vision encoder produces a grid of patch embeddings (ColPali: ~1,024 patches per page at 448×448 input, projected to 128-dim vectors). Storage is therefore the catch:

```
vectors/page ≈ 1,024 × 128 dims × 2 bytes (fp16) ≈ 256 KB/page
1M pages → ~256 GB before index overhead
Mitigations: pooling patches, binary/product quantisation, ColQwen-style
             smaller grids, two-stage retrieval (page-level vector -> MaxSim rerank)
```

Query: embed query tokens; score = sum over query tokens of max cosine similarity to any page patch (MaxSim). Generation: pass top page images (with page numbers) to a VLM; cite page and, where patch localisation is exposed, region. Variants: ColPali (PaliGemma), ColQwen2/ColSmol (other backbones), plus hybrid designs where text extraction runs alongside for exact-string search. Benchmarks such as ViDoRe showed ColPali-style retrieval substantially ahead of OCR+text baselines on visually rich document retrieval in the original paper; gains shrink on plain-text documents where OCR is lossless.

## Diagram

```text
+--------------------------------------------------------------------+
| Multimodal RAG and ColPali-style page retrieval                    |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 1. ColPali: page image -> patch vectors                            |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 2. ~256 KB/page fp16 at 1,024x128 - quantise/pool or two-stage     |
| retrieve                                                           |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 3. Wins on tables, charts, diagrams, scans                         |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 4. Separate retrieval recall from VLM reading accuracy in evals    |
+--------------------------------------------------------------------+
                                  |
  feedback: measure -> fix -> re-run (back to step 1) ----+
```


## Worked example (hypothetical)

Hypothetical: 80,000-page archive of scanned inspection reports with tables, stamps and annotated diagrams. Text pipeline: OCR at ~92% character accuracy mangles part numbers and table alignment; chunk retrieval returns text fragments whose numbers cannot be trusted. ColPali-style: render + embed 80k pages → ~20 GB fp16 patch vectors, quantised to ~5 GB. Query "hydraulic pressure readings above 210 bar in March inspections" retrieves pages where "210" region, table structure and date stamp co-occur visually; the VLM reads values off the page image and cites page numbers. Hypothetical eval: page-level recall@5 0.62 (OCR pipeline) → 0.85 (page-image retrieval) on table/diagram questions, roughly equal on plain paragraphs. Costs shift from OCR licences and parsing maintenance to GPU embedding and vector storage.

Operationally, page-image retrieval changes indexing economics rather than removing them. Embedding throughput is GPU-bound: rendering and encoding tens of thousands of pages is a batch job measured in hours, and re-embedding after a model upgrade means redoing the whole archive, so model choice has a longer shadow than in text pipelines where re-embedding is comparatively cheap. Incremental ingestion is easy (new pages append), but deletion and access control must operate at page granularity, and mixed archives need routing so born-digital text documents do not pay image-index costs for no benefit. Teams often run a tiered design: text index for everything, page-image index only for document classes where layout carries meaning — forms, financial statements, engineering drawings, scanned contracts — with query routing by document type or a merged ranking stage. Measuring that routing decision, not just retriever quality in isolation, is where production gains are won or lost.

## Comparisons & trade-offs

| Approach | Tables/charts/diagrams | Exact string search | Index size | Pipeline complexity |
|---|---|---|---|---|
| OCR + text RAG | Poor–moderate | Strong | Small | High (parse/chunk) |
| ColPali-style page retrieval | Strong | Moderate | Large (patch vectors) | Low |
| VLM captioning + text RAG | Moderate (lossy captions) | Moderate | Small | Moderate |
| Hybrid text + page image | Strong | Strong | Large | Highest |

## Failure modes & traps

- **Storage and latency blow-up:** patch-level indexes are 10–100× text indexes; without quantisation/pooling and two-stage retrieval, serving cost dominates. Budget bytes/page before committing.
- **Small text legibility:** rendering resolution caps what the encoder can read; dense footnotes or 6pt table text may need higher-resolution tiling, multiplying vectors.
- **VLM reading errors:** retrieval can be perfect while the generator misreads a digit from the page image. Evaluate retrieval recall and answer accuracy separately; consider OCR cross-checks for numeric answers.
- **Citation granularity:** page-level citation may not satisfy auditors who need cell-level provenance; patch localisation or region cropping helps but adds machinery.
- **Plain-text regression:** replacing a working text pipeline wholesale can hurt exact-match and long-document questions; hybrid routing by document type is safer.

## Interview follow-ups

**Q: Why late interaction instead of one vector per page?** A: A single page vector averages away local details; MaxSim lets each query token match its best patch, preserving term-level localisation — the same reason ColBERT beats single-vector text retrieval on precision-sensitive queries, at storage cost.

**Q: How do you control index size?** A: Patch pooling, quantisation (binary/PQ), lower grid resolution for first-stage retrieval with MaxSim reranking of candidates, and tiering cold pages to cheaper representations.

**Q: When is OCR+text still better?** A: Born-digital text, exact identifier search, tight storage budgets, and downstream needs for structured extracted data. Multimodal retrieval complements extraction; it does not obsolete it.

**Q: How do you evaluate end-to-end?** A: Page recall@k against gold pages, answer accuracy with numeric tolerance, citation correctness (right page/region), split by document type — tables, charts, forms, prose.

## Cheat sheet

- ColPali: page image → patch vectors; query tokens → MaxSim late interaction; no OCR/chunking.
- ~256 KB/page fp16 at 1,024×128 — quantise/pool or two-stage retrieve.
- Wins on tables, charts, diagrams, scans; plain text gains little.
- Separate retrieval recall from VLM reading accuracy in evals.
- Hybrid with text search for exact strings and structured extraction.
