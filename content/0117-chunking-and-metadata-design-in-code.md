---
title: Chunking and metadata design in code
group: TRACK C — AI Engineering (builder track)
order: 117
---
# Chunking and metadata design in code

> C2. Data engineering for AI [P1/L2–L3]

## Definition
Chunking splits documents into units that are embedded, indexed, retrieved, and finally placed in a model prompt. Metadata design defines the structured fields attached to each chunk — document ID, title, section path, page, dates, access-control labels, language, and version — used for filtering, citation, freshness, and deletion. Together they decide what a retrieval system can find, what it may show, and whether an answer can be traced to its source.

## Intuition
A chunk is a compromise between two opposing needs. Embedding models represent a whole chunk as one vector, so a long chunk covering five topics matches none of them sharply. But a tiny chunk may contain the answer without the condition that makes it true: “the limit is 50,000” is useless without knowing whose limit, in which currency, from when. Chunking is therefore about preserving self-contained meaning at the smallest size that still carries its context.

## How it works / Formal theory
Common strategies: fixed-size splitting by characters or tokens with overlap; recursive splitting that tries paragraph, sentence, then word boundaries; structure-aware splitting on headings; semantic splitting where embedding similarity between adjacent sentences drops; and parent-child indexing, where small child chunks are matched but the larger parent section is returned to the model.

Token budgets drive sizing. If the prompt allows 6,000 tokens of context and you retrieve 8 chunks, each chunk plus its metadata header must average under roughly 700 tokens. Overlap of 10–20% reduces boundary losses but inflates index size and duplicate results. A useful accounting identity:
```
index_vectors = total_tokens / (chunk_tokens - overlap_tokens)
context_cost  = sum over retrieved chunks of (chunk_tokens + header_tokens)
```
Prepending a context header — document title and section path — to each chunk before embedding (“contextual chunking”) often improves recall more than exotic splitters. Metadata should be typed and filterable: dates as dates, not strings; access labels as exact-match fields enforced before ranking, not after. Every chunk needs a stable ID derived from document ID and position or content hash, so updates and deletions are surgical.

## Diagram

```text
+------------------------+
| Parsed document        |
+------------------------+
             |
             v
+------------------------+
| Chunk by structure     |
+------------------------+
             |
             v
+------------------------+
| Attach metadata + ACL  |
+------------------------+
             |
             v
+------------------------+
| Validate sizes/overlap |
+------------------------+
             |
             v
+------------------------+
| Index units            |
+------------------------+
```

## Worked example
Hypothetical: a 900-page operations manual averages 650 tokens per page, about 585,000 tokens. Fixed 500-token chunks with 75-token overlap yield roughly 585,000 / 425 ≈ 1,376 chunks. A structure-aware alternative splits on headings, producing 1,050 chunks averaging 557 tokens, none crossing a section boundary. On a 120-question evaluation set, recall@5 rises from 0.78 to 0.86, and answers citing the wrong procedure version fall because each chunk carries `effective_date` and retrieval filters to the current version. Index size is similar; the gain comes from boundaries aligning with meaning and metadata enabling version filtering.

## Comparisons & trade-offs
| Strategy | Strength | Weakness | Use when |
|---|---|---|---|
| Fixed size + overlap | Simple, predictable | Cuts mid-argument, mid-table | Homogeneous plain text |
| Recursive splitter | Respects paragraphs/sentences | Ignores document structure | General default |
| Heading/structure-aware | Chunks match human sections | Huge or tiny sections need caps | Manuals, policies, docs with headings |
| Semantic splitting | Boundaries at topic shifts | Extra embedding cost, unstable | Long unstructured transcripts |
| Parent-child | Precise match, rich context | More storage, dedup logic | Answers need surrounding context |
| Whole-document | No boundary loss | Vector too diffuse, prompt overflow | Very short documents only |

## Failure modes & traps
- **Splitting tables and lists** across chunks so rows lose their headers; keep tables intact or repeat headers.
- **Metadata as free text:** “2024-ish” cannot be filtered; type and normalise fields at ingestion.
- **Access control after retrieval:** filtering forbidden chunks post-ranking leaks through counts and wastes slots; enforce permissions in the query.
- **Overlap duplicates:** the same passage fills top-k five times; deduplicate by parent or span before prompting.
- **Chunk IDs that change every run:** citations break and incremental updates become full re-indexing.
- **Tuning chunk size by vibes:** without a labelled question set, size debates are unfalsifiable. Measure recall@k per size.

## Interview follow-ups
**Q1: What chunk size do you start with?** Around 400–800 tokens for prose, then tune with recall@k on real questions; code, tables, and FAQs often want smaller or structure-bound units.
**Q2: Why overlap at all?** An answer straddling a boundary is fully present in neither chunk; modest overlap insures against that at some index cost.
**Q3: How do metadata filters interact with vector search?** Apply them as pre-filters in the index so ranking happens only over eligible chunks; post-filtering can return empty or biased results.
**Q4: A chunk is retrieved but the answer needs the previous paragraph. Fix?** Parent-child retrieval or neighbour expansion: match small, return the enclosing section within the token budget.
**Q5: How do you update one corrected page?** Stable chunk IDs plus document version let you delete and re-embed only affected chunks, then verify no stale version remains retrievable.

## Cheat sheet
- Chunk = smallest self-contained meaning; start 400–800 tokens, tune by recall@k.
- Prefer structure-aware boundaries; cap oversized sections, merge tiny ones.
- Prepend title + section path to embedded text.
- Metadata: typed, filterable, includes ACL, version, effective date, page, stable ID.
- Enforce access filters before ranking.
- Deduplicate overlapping spans before building the prompt.

Chunking decisions should be revisited whenever the corpus, embedding model, or question mix changes materially.
