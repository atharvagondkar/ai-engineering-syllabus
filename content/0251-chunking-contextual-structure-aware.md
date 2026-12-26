---
title: Chunking: contextual & structure-aware
group: Latest — Dec 2026 update
order: 251
---
# Chunking: contextual & structure-aware

> L4. RAG & retrieval engineering (2026)

## Definition

Chunking splits parsed documents into retrievable units. The design space: fixed-size splitting with overlap, structure-aware splitting along headings/sections/paragraphs, semantic splitting at topic boundaries, parent–child schemes (small chunks for search, larger parents for context), and contextual chunking — prepending a short situating description to each chunk before embedding, popularised by Anthropic's Contextual Retrieval work. Chunking decides the granularity at which evidence can be found and how much context travels with it.

## Intuition

A chunk is a bet on what a future question will need. Too large, and the embedding averages five topics into mush while the answer drowns in irrelevant text; too small, and the retrieved fragment lacks the subject, conditions, or units that make it true ("the limit is 5" — 5 what, for whom?). Good chunking keeps each unit self-contained enough to be understood alone, because at retrieval time, alone is exactly how it will be read.

## How it works / Formal theory

Fixed-size (e.g. 512 tokens, 10–20% overlap) is the baseline: simple, predictable, but cuts mid-sentence and mid-table. Structure-aware splitting respects document anatomy — split at headings, keep lists and tables intact, carry the heading path as metadata — and usually beats fixed-size on structured corpora. Semantic chunking embeds sentences and cuts where similarity drops; elegant, but threshold-sensitive and costly at scale. Parent–child: index small child chunks (~128–256 tokens) for precise matching, return the parent section (~1,000+ tokens) to the model for context. Contextual chunking: an LLM writes 50–100 tokens situating each chunk within its document ("This chunk from the 2026 fee schedule describes international transfer limits for premium accounts…"), prepended before embedding and BM25 indexing; Anthropic reported large retrieval-failure reductions (roughly halving failures when combined with reranking in their evals — verify current figures).

```
chunk = {text, doc_id, heading_path, page, acl[], contextual_prefix?}
embed_input = contextual_prefix + heading_path + text
size guide: 256-512 tokens typical; tables/code keep intact even if larger
overlap: 10-20% for fixed-size; structure-aware uses heading context instead
```

Evaluation is empirical: build a golden set of questions with known source passages, measure recall@k and answer accuracy per chunking strategy, and watch chunk-size distributions (a strategy producing 40% tiny fragments or giant sections is misbehaving). Chunking interacts with everything downstream — embedding model context limits, reranker input size, prompt budget for k chunks — so tune the system, not the chunker in isolation.

## Diagram

```text
  chunking strategies:
  fixed-size:      [512 tok][512 tok][512 tok]  simple, cuts meaning
  structure-aware: [heading+para][table][list]   respects document
  contextual:      chunk + generated context prefix before embedding
  overlap 10-20% softens boundary loss; chunk size trades recall
  precision vs context cost per retrieved chunk
```

## Worked example

Hypothetical: HR policy corpus, 800 documents. Baseline fixed 512/overlap: recall@5 = 71% on 200 golden questions; failures show fragments like "eligible after 6 months" with no policy subject. Structure-aware split by heading with heading-path metadata: recall@5 = 79%. Adding contextual prefixes (small model, ~$0.40 per 1,000 chunks, one-time) lifts to 86%; parent–child return (child search, section to model) adds answer accuracy 81% → 88% because conditions and exceptions travel with the matched fragment. Cost: index size up ~15% from prefixes, ingestion adds an LLM call per chunk — acceptable for a corpus updated weekly, questionable for a firehose. Decision recorded with eval numbers, not taste.

## Comparisons & trade-offs

| Strategy | Recall profile | Ingestion cost | Failure signature |
|---|---|---|---|
| Fixed-size + overlap | Baseline | Minimal | Mid-thought cuts, subjectless fragments |
| Structure-aware | Better on structured docs | Parser dependency | Heading-less docs degrade to fixed |
| Semantic splitting | Clean topic units | Embedding pass + threshold tuning | Unstable chunk sizes |
| Parent–child | Precise match + rich context | Dual storage | Parent too large floods prompt |
| Contextual prefixes | Strong gains, esp. with BM25+rerank | LLM call per chunk | Prefix errors, cost at scale |
| Proposition/atomic facts | Very precise | Heavy extraction, loses nuance | Fragmented reasoning evidence |
| Late chunking (embed-then-split) | Context-aware embeddings | Model support required | Tooling maturity |

## Failure modes & traps

- Chunking before fixing parsing: beautifully chunked scrambled tables are still scrambled.
- One global chunk size for contracts, tickets, and code alike; content types need different strategies.
- Overlap so large the index doubles and top-k returns near-identical chunks crowding out diversity.
- Metadata left behind: chunk text without heading path, date, or source makes citations and filtering impossible.
- Contextual prefixes generated with the answer leaking in, or hallucinated context that misleads retrieval; sample-audit prefixes.
- Tuning chunk size on intuition instead of recall@k on a golden set with known passages.

## Interview follow-ups

**Q1. How do you choose chunk size?** Empirically: golden questions with known passages, sweep sizes/strategies, measure recall@k and answer accuracy, respecting embedding and prompt budgets. Typical landing zone 256–512 tokens, structure permitting.

**Q2. What is contextual retrieval?** Prepending an LLM-written situating description to each chunk before embedding/BM25, so fragments carry document context. Costs an ingestion-time call per chunk; gains are largest on corpora with many similar, context-dependent passages.

**Q3. Parent–child chunking — why?** Small chunks match precisely; large parents give the model conditions and context. Decouples retrieval granularity from reading granularity.

**Q4. Overlap: how much and why?** 10–20% for fixed-size splitting so boundary-spanning facts survive in at least one chunk. Structure-aware splitting needs less because heading context travels with chunks.

**Q5. Chunking for tables/code vs prose?** Keep tables intact with headers (or row-level chunks with header repetition); split code by function/class with signatures. Prose strategies applied to structured content destroy it.

## Cheat sheet

- Self-contained chunks: subject, conditions, heading path, metadata, ACLs.
- Structure-aware > fixed on structured corpora; parent–child decouples match vs read size.
- Contextual prefixes: +50–100 tokens/chunk, ingestion LLM cost, strong recall gains.
- Tune with recall@k on golden questions, not intuition; watch size distribution.
- Different content types, different strategies; tables/code stay intact.
