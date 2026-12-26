---
title: Contextual compression
group: TRACK C — AI Engineering (builder track)
order: 148
---
# Contextual compression

> C5. Production RAG engineering [P1/L3]

## Definition
Contextual compression reduces retrieved chunks to the portions relevant to the query before they enter the prompt, by extracting relevant sentences, summarising chunk content relative to the question, or filtering out irrelevant passages. The aim is higher signal density: less distraction, lower token cost, and room for more sources within the same context budget.

## Intuition
Retrieved chunks are retrieved because part of them matches; the rest is neighbouring text about other matters. Sending whole chunks forces the model to find the relevant sentence inside paragraphs of noise, and irrelevant content actively misleads — a chunk mentioning a different product's price can contaminate the answer. Compression performs the relevance filtering explicitly, so the generator reads evidence rather than haystack.

## How it works / Formal theory
Approaches: extractive compression selects sentences or spans from each chunk scoring highest against the query, using embeddings or a small model; abstractive compression uses an LLM to rewrite each chunk keeping only query-relevant facts; reranker-based filtering drops chunks below a relevance threshold entirely; and structured extraction pulls fields or claims with citations. Compression ratio and quality trade off:
```
compression_ratio = original_tokens / compressed_tokens  (state direction explicitly; some tools report the inverse, compressed/original)
```
with the risk that aggressive compression removes qualifying conditions — “applies only to enterprise plans” — changing meaning. Guardrails: keep surrounding sentences of extracted spans, preserve numbers and negations verbatim, retain chunk IDs for citation, and evaluate answer correctness with and without compression rather than assuming benefit. Compression adds latency and possibly model cost per chunk, so it pays when context is large, chunks are long, or token prices dominate.

## Diagram

```text
+------------------------------+
| Retrieved chunks             |
+------------------------------+
                |
                v
+------------------------------+
| Score relevance to query     |
+------------------------------+
                |
                v
+------------------------------+
| Compress / extract key spans |
+------------------------------+
                |
                v
+------------------------------+
| Smaller context              |
+------------------------------+
                |
                v
+------------------------------+
| Generate answer              |
+------------------------------+
```

## Worked example
Hypothetical: a legal-document assistant retrieves 10 chunks averaging 800 tokens, an 8,000-token prompt. Extractive compression keeps the top sentences per chunk, averaging 220 tokens, cutting prompt size to about 2,200 tokens. Answer correctness on the evaluation set rises from 76% to 81%, because distracting clauses from neighbouring sections are removed, and cost per query falls 60%. Two failures trace to dropped qualifiers, fixed by retaining one sentence of context around each extracted span and never compressing chunks shorter than 300 tokens. Net latency is unchanged: compression time offsets reduced generation prefill.

## Comparisons & trade-offs
| Method | Strength | Weakness | Use when |
|---|---|---|---|
| Extractive sentence selection | Faithful, cheap, citable | Can drop qualifiers/context | Default compression |
| LLM abstractive compression | High density, fluent | Hallucination risk, cost, latency | Long chunks, tolerant use cases |
| Threshold filtering whole chunks | Simple, no distortion | Loses partially relevant chunks | Reranker scores are reliable |
| Smaller chunks at indexing | No runtime compression | Boundary/context loss | Corpus suits fine chunking |
| No compression | Full fidelity | Cost, distraction, context limits | Short chunks, small k |
| Structured claim extraction | Verifiable units | Pipeline complexity | High-stakes factual QA |

## Failure modes & traps
- **Qualifier loss:** extracted sentences stripped of conditions, exceptions, or negations reverse meaning.
- **Citation breakage:** compressed text no longer maps cleanly to source spans; retain chunk and span IDs.
- **Compression model hallucinating** facts not in the chunk, which the generator then cites confidently.
- **Over-compression** removing the second piece of evidence needed for multi-hop answers.
- **Latency surprise:** per-chunk LLM compression serialised before generation doubles response time; parallelise or use extractive methods.
- **Evaluating cost only:** cheaper prompts that quietly reduce correctness are not savings.

## Interview follow-ups
**Q1: Why compress after retrieval?** Chunks contain irrelevant neighbouring text that costs tokens and distracts the model; compression raises evidence density.
**Q2: Extractive or abstractive?** Extractive for fidelity and citations; abstractive only with verification, given hallucination risk.
**Q3: How do you protect qualifiers?** Keep context sentences around spans, preserve negations and numbers, and test with qualifier-heavy questions.
**Q4: When is compression not worth it?** Short chunks, small k, tight latency budgets, or when evaluation shows no correctness or cost benefit.
**Q5: How do you measure success?** Answer correctness, citation accuracy, tokens per query, and latency, compared against uncompressed baseline on the same set.

## Cheat sheet
- Compress to raise evidence density, not just to save tokens.
- Extractive first: faithful, cheap, citable.
- Preserve qualifiers, negations, numbers, and span IDs.
- Parallelise compression; watch added latency.
- Skip compression for already-short chunks.
- Judge by correctness and citations, not compression ratio alone.

## Practical checklist
Baseline answer quality and cost without compression, then introduce it behind a flag with per-query logging of original and compressed sizes. Inspect compressed outputs manually for qualifier loss before trusting aggregate metrics. Tune the keep-ratio per document type, since tables, contracts, and FAQs compress very differently. Re-evaluate whenever chunking or reranking changes, because compression benefits depend on what retrieval delivers.

Compression interacts with citation design: users verifying an answer should see the original chunk with the extracted span highlighted, not only the compressed fragment, so context remains inspectable. It also interacts with caching, because compressed context depends on the query and cannot be shared across different questions the way chunk embeddings can. For repeated similar queries, cache final answers or retrieval results instead. Finally, log compression decisions during evaluation runs; when an answer fails, knowing whether evidence was retrieved but compressed away is essential to assigning the fix to the right stage.
