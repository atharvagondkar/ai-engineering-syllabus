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

## Deep dive — derivations, edge cases and decision rules

The dilution problem can be derived from mean pooling intuition. If a chunk vector behaves roughly like an average of its passage representations, a chunk covering one relevant topic and four irrelevant ones has its similarity to a focused query shrunk by the irrelevant mass. Real embedding models are not literal averages, and attention can weight salient spans, but the direction holds: topical heterogeneity inside a chunk blurs the match. The opposing force is context starvation. A chunk that states a limit without its unit, population, or effective date may match a query perfectly and still mislead the generator. Optimal chunk size is therefore where marginal recall gained from sharper matching equals marginal loss from missing qualifiers, and that point depends on document genre, which is why a single global size is a starting guess rather than a law.

Overlap and headers change the accounting. With chunk size $s$ and overlap $o$, the stride is $s-o$, so vector count grows by the factor $s/(s-o)$ relative to no overlap; $20\%$ overlap means $25\%$ more vectors. A context header of $h$ tokens prepended to each chunk consumes prompt budget on every retrieval, so $k$ retrieved chunks cost $k(s+h)$ tokens before the question and instructions. Parent-child indexing separates the matching unit from the reading unit: small children maximise match precision, parents restore context, and deduplication by parent prevents the same section filling the prompt several times.

$$
N_{vectors}\approx\frac{T}{s-o}, \qquad \mathrm{prompt\ tokens}\approx k\,(s+h)+\mathrm{question}+\mathrm{instructions}
$$

Hypothetical sensitivity analysis: a corpus holds $40$ million tokens and the prompt budget for retrieved text is $6{,}000$ tokens. At $s=800$, $o=100$, $h=40$, the index holds about $57{,}000$ vectors and $k=7$ chunks fill the budget. At $s=350$, $o=50$, $h=40$, vectors rise to about $133{,}000$ and $k=15$ chunks fit, but each carries less surrounding argument and headers consume $600$ of the $6{,}000$ tokens. If labelled evaluation shows recall@7 of $0.81$ for the larger size and recall@15 of $0.84$ for the smaller, the smaller size wins on recall while costing roughly $2.3\times$ the vectors and more reranking candidates. If instead answers require multi-step procedures, the larger chunks may produce higher answer correctness despite lower recall, because the retrieved unit contains the whole procedure. Measure both stages; optimising recall alone can degrade the final answer.

Edge cases are structural. Tables split across chunks lose headers, code split mid-function loses signatures, and lists split between items lose the governing instruction. Headings that are also questions, such as FAQ pages, want the question kept with its answer. Metadata errors are as damaging as boundary errors: a wrong effective date makes version filtering confidently wrong, and access labels applied after ranking leak through result counts. Semantic splitting can produce wildly variable sizes that break prompt budgeting unless caps and merges are enforced. Near-duplicate chunks from overlapping windows crowd out diverse evidence unless span-level deduplication runs before prompting.

Decision rules: start structure-aware where headings exist, cap oversized sections and merge tiny ones, and fall back to recursive splitting for unstructured text. Prepend title and section path to the embedded text, keep metadata typed and filterable, enforce access control inside the query, and give every chunk a stable identifier derived from document and position or content hash. Tune size, overlap, and $k$ together on a labelled question set, reporting recall and answer correctness, and revisit the choice when the corpus, embedding model, or question mix changes. If chunks must be small for matching but answers need context, adopt parent-child rather than compromising on one size for both jobs.

### Sources
- Anthropic, Introducing Contextual Retrieval: https://www.anthropic.com/engineering/contextual-retrieval
- Günther et al., Late Chunking (arXiv:2409.04701): https://arxiv.org/abs/2409.04701

## Cheat sheet
- Chunk = smallest self-contained meaning; start 400–800 tokens, tune by recall@k.
- Prefer structure-aware boundaries; cap oversized sections, merge tiny ones.
- Prepend title + section path to embedded text.
- Metadata: typed, filterable, includes ACL, version, effective date, page, stable ID.
- Enforce access filters before ranking.
- Deduplicate overlapping spans before building the prompt.

Chunking decisions should be revisited whenever the corpus, embedding model, or question mix changes materially.
