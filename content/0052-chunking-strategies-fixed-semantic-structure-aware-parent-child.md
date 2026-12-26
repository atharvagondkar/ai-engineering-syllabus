---
title: Chunking strategies (fixed, semantic, structure-aware, parent–child)
group: TRACK B — AI foundations, LLMs, RAG, agents & evals
order: 52
---
# Chunking strategies (fixed, semantic, structure-aware, parent–child)

> B5. Search, RAG and knowledge systems [P0/L2, P1/L3]

## Definition
Chunking splits documents into retrievable units for embedding and context assembly. Strategies include fixed-size windows with overlap, semantic chunking at topic boundaries, structure-aware splitting along headings, sections, tables, and code blocks, and parent–child schemes where small child chunks are matched for retrieval but larger parent context is returned to the model.

## Intuition
Chunking decides the size of the index cards in your library. Cards too large contain five topics, so every search matches everything and the model must find the needle inside the card. Cards too small contain half a sentence whose meaning depends on the previous card. Good chunking makes each card answer one question completely, with enough surrounding context to interpret it.

## How it works / Formal theory
Fixed-size chunking (for example 512 tokens, 10–20% overlap) is simple and predictable but cuts mid-argument and mid-table. Recursive/structure-aware splitting tries separators in order — headings, paragraphs, sentences — keeping semantic units intact under a size cap. Semantic chunking embeds sentences and cuts where similarity between adjacent sentences drops, adapting to topic shifts at extra compute cost. Parent–child indexing embeds small children (128–256 tokens) for precise matching, then returns the parent section (1,000+ tokens) for generation context, decoupling retrieval precision from context completeness. Contextual enrichment prepends document title, section path, or a generated situating sentence to each chunk before embedding.

```
chunk budget: retrieval unit 128-512 tokens; generation context per hit 500-1500 tokens
overlap 10-20% reduces boundary loss at proportional index growth
evaluate: recall@k and answer accuracy across chunk sizes 256/512/1024 on labelled queries
```

Optimal size depends on document type and question type: factoid lookup favours small chunks, procedure or reasoning questions favour larger ones. Tables and code need structure-preserving handling — a table split by rows without its header is unusable.

## Diagram

```text
+------------------------------+
| Document                     |
+------------------------------+
                |
                v
+- [Fixed-size chunks]
+- [Semantic boundaries]
+- [Structure-aware sections]
`- [Parent-child: small-to-large]
```

## Worked example
Hypothetical: policy PDFs chunked at fixed 1,000 tokens give recall@5 of 0.74; the gold clause is diluted by neighbouring topics. Structure-aware chunking by heading with a 600-token cap, plus section-path prefix ("Refunds > Eligibility > Exceptions"), lifts recall@5 to 0.86. Parent–child on top — match 200-token children, return the full section — raises answer accuracy a further 4 points because conditions and exceptions travel with the matched clause. Index size grows about 35%, an acceptable price measured against accuracy.

## Comparisons & trade-offs
| Strategy | Strength | Weakness |
|---|---|---|
| Fixed + overlap | Simple, uniform | Cuts meaning, table damage |
| Recursive/structure-aware | Respects document logic | Needs parsed structure |
| Semantic | Adapts to topic shifts | Compute cost, threshold tuning |
| Parent–child | Precise match, full context | More storage, assembly logic |
| Sentence-window | Fine matching, window return | Many small vectors |
| Whole-document | No boundary loss | Dilution, context cost |

## Failure modes & traps
- Chunk size chosen by habit (512) with no eval across sizes.
- Tables, lists, and code shredded by naive text splitting.
- Overlap so large the index bloats and duplicates dominate top-k.
- Chunks stripped of title/section context, so "the limit is 30 days" is uninterpretable.
- Headers/footers and boilerplate embedded as if content.
- Duplicate chunks from overlapping windows crowding out diverse evidence.
- Chunking tuned for retrieval recall but never checked for answer accuracy.

## Practical playbook
Start structure-aware: parse headings, sections, tables, and lists, then split oversized sections recursively with modest overlap. Attach metadata to every chunk — document ID, title, section path, version, effective date, permissions — because retrieval filters and citations depend on it. Add contextual prefixes where chunks are ambiguous alone. Evaluate chunking as an experiment: hold queries and embedding model fixed, vary strategy and size, and compare recall@k plus end answer quality; expect the optimum to differ by corpus, so re-run when document types change. Inspect failures manually: read the top chunks for missed queries and classify whether the gold text was split, diluted, or absent. Keep chunk IDs stable across re-indexing where possible so citations and feedback labels survive rebuilds.

For mixed corpora, apply per-type policies: contracts by clause, manuals by procedure step, tickets as whole units, code by function. A single global chunker is a compromise that serves every type poorly; a small registry of chunkers keyed by document type is manageable and measurably better.

One more consideration is citation granularity: chunks define the smallest citable unit, so oversized chunks produce citations that point at a page of text rather than the supporting sentence, weakening verifiability. If citations matter, favour chunks aligned to single claims or clauses and store character offsets into the source so the UI can highlight exact spans. This interacts with parent–child design: match and cite the child, show the parent for context. Deciding citation needs early prevents re-chunking the whole corpus later when audit requirements arrive.

## Interview follow-ups
**Q1: How do you pick chunk size?** Experiment on labelled queries across sizes, measuring recall@k and answer accuracy; document and question type decide.
**Q2: Parent–child — why?** Small children match precisely; parents supply complete context including conditions and exceptions.
**Q3: Overlap purpose and cost?** Prevents boundary loss; costs index size and duplicate hits, so keep 10–20% and dedupe at retrieval.
**Q4: Tables in PDFs?** Parse structure, keep header with rows, consider markdown/HTML representation; never fixed-split through a table blindly.
**Q5: Semantic chunking worth it?** When documents lack structure and topic shifts are sharp; otherwise structure-aware is cheaper and predictable.

## Cheat sheet
- Retrieval unit 128–512 tokens; return larger parent for context.
- Structure-aware first; fixed-size as fallback; overlap 10–20%.
- Prefix title/section path; attach version/date/permission metadata.
- Evaluate sizes on labelled queries: recall@k and answer quality.
- Per-document-type chunking policies beat one global rule.
