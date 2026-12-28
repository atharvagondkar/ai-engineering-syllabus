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

## Deep dive — derivations, edge cases and decision rules

Chunk size trades two error terms against each other, and writing them down prevents purely aesthetic choices. A chunk that is too small fails by omission: the retrieved fragment lacks subject, conditions, or units, so even a correct match produces a wrong or unanswerable prompt. A chunk that is too large fails by dilution: its embedding averages several topics, so similarity to any one query drops, and when it is retrieved it spends prompt budget on irrelevant text that can distract the model. Overlap and contextual prefixes are targeted repairs for the omission term — overlap ensures boundary-spanning facts appear whole in at least one chunk, while a generated prefix restores the document-level subject that splitting removed. Parent–child retrieval decouples the two roles entirely: small children optimise the matching term, large parents optimise the reading term. A compact way to compare strategies on a golden set is

$$\text{score} = \text{recall@}k \times \text{answer accuracy given retrieved} - \lambda \times \text{tokens per query}$$

with $\lambda$ converting prompt cost into accuracy points at your prices, so a strategy that wins recall by flooding the prompt is charged for it.

Test this on a hypothetical engineering-standards corpus: 3,400 documents, about 9 million tokens. Fixed 512-token chunks with 15% overlap produce roughly 20,700 chunks. Structure-aware splitting by heading produces about 14,800 chunks averaging 610 tokens, because sections run longer than 512. Adding 70-token contextual prefixes to the structure-aware chunks raises embedded text by about 12% and costs one small-model call per chunk — at a hypothetical \$0.35 per thousand chunks, about \$5.20 one-time for this corpus, trivial against re-embedding. Suppose recall@5 moves 0.74 → 0.81 → 0.88 across the three strategies, while tokens sent per query at $k = 5$ move 2,560 → 3,050 → 3,400. Sensitivity check: shrink the corpus refresh cycle from monthly to hourly, as with a live incident log. The contextual-prefix cost is no longer one-time; at 14,800 chunks re-prefixed hourly it becomes about \$125 a day plus ingestion latency in the freshness path, and the calculus flips toward structure-aware chunks with heading paths, reserving prefixes for the stable standards library. Chunking strategy is therefore partly a function of update rate, not only of document shape.

Edge cases are content-specific. Tables split across chunks lose header rows, turning numbers into orphans; keep tables intact or repeat headers per row-group. Code split mid-function loses signatures and imports; split on syntactic boundaries with the signature attached. Lists of conditions — eligibility criteria, exclusion clauses — must travel together, because retrieving three of five conditions is worse than retrieving none: the answer looks complete. Heading-less documents (transcripts, tickets, chat logs) make structure-aware splitting degrade to fixed-size, so detect structure quality per document and fall back deliberately. Semantic splitting thresholds tuned on one corpus produce pathological size distributions on another; always inspect the chunk-size histogram, watching for a long tail of tiny fragments or giant sections. Contextual prefixes can hallucinate the very context they add, so sample-audit them, especially where documents are near-identical versions differing in one number.

Decision rules: if recall@k failures show subjectless fragments, then add heading paths or contextual prefixes before changing the embedding model. If failures show the right chunk retrieved but answers still wrong, then the reading term dominates — enlarge parents or return more surrounding context rather than shrinking chunks. If the corpus updates hourly or faster, then avoid per-chunk LLM calls in the ingestion path unless their gain is measured and large. If a content type has native structure (tables, code, clauses), then give it a dedicated splitter; one global size is a bug. If overlap exceeds about 20%, then check whether top-k is returning near-duplicates and crowding out diverse evidence. If a strategy change cannot be expressed as movement in recall, answer accuracy, and tokens per query on a golden set, then it is not yet a decision, only a preference.

### Sources

- Anthropic, Contextual Retrieval: https://www.anthropic.com/news/contextual-retrieval
- Late Chunking: Contextual Chunk Embeddings Using Long-Context Embedding Models: https://arxiv.org/abs/2409.04701

## Cheat sheet

- Self-contained chunks: subject, conditions, heading path, metadata, ACLs.
- Structure-aware > fixed on structured corpora; parent–child decouples match vs read size.
- Contextual prefixes: +50–100 tokens/chunk, ingestion LLM cost, strong recall gains.
- Tune with recall@k on golden questions, not intuition; watch size distribution.
- Different content types, different strategies; tables/code stay intact.
