---
title: Project 2 — Production RAG assistant
group: TRACK C — AI Engineering (builder track)
order: 222
---
# Project 2 — Production RAG assistant

> Builder project ladder (portfolio evidence, in order)

## Definition

Project 2 is building a retrieval-augmented generation assistant over a real document corpus — product docs, policies, manuals — with chunking, hybrid retrieval, reranking, cited answers, access control, evaluation and observability. It demonstrates the most deployed LLM architecture end-to-end, including the parts demos skip: ingestion pipelines, freshness, ACL filtering, hallucination measurement and cost/latency budgets.

## Intuition

Anyone can embed a PDF and chat with it in an afternoon. Production RAG is everything around that: documents change, users have different permissions, questions are ambiguous, retrieval misses, and answers must cite sources so users can trust and verify. The project proves you can build the system around the model, not just call it.

## How it works / Formal theory

Build in layers:

1. **Corpus and ingestion:** collect 500–5,000 documents (public docs or synthetic company corpus); parse structure (headings, tables), chunk structure-aware (300–800 tokens with overlap or parent-child chunks), embed, index with metadata (source, date, ACL groups, version). Incremental updates: re-index changed docs, delete removed ones.
2. **Retrieval:** hybrid search — vector similarity plus BM25 keyword — fused (reciprocal rank fusion), metadata/ACL filtering inside the query, reranker over top 30–50 candidates, context assembly with source markers.
3. **Generation:** prompt requiring answers grounded in retrieved context with inline citations, abstention when context is insufficient ("I don't know" path), conversation history handling with query rewriting for follow-ups.
4. **Evaluation:** labelled question set (100+ questions: point lookup, multi-hop, unanswerable, adversarial); metrics — retrieval recall@k, answer correctness (human/LLM-judged with rubric), citation accuracy, abstention precision/recall, latency and cost per query. Error analysis split: retrieval miss vs generation failure.
5. **Serving and safety:** API/UI with streaming, auth, per-user ACL enforcement, prompt-injection defences for document content, logging with feedback capture (thumbs, corrections), dashboards for quality/cost.

```
query -> rewrite -> hybrid retrieve (ACL-filtered) -> rerank
      -> assemble context -> generate with citations -> verify citations
```

Stretch: semantic cache, query routing (small vs large model), freshness SLA monitoring, feedback-driven eval set growth.

## Diagram

```text
  Project 2: production RAG assistant
  corpus --> [ingest/chunk/embed] --> [vector+keyword index, ACLs]
  query --> [retrieve] --> [rerank] --> [LLM + citations] --> answer
        +--> traces, feedback, retrieval+generation evals, freshness
  build: chunking choices, hybrid search, groundedness checks
```

## Worked example

Hypothetical results narrative: corpus of 2,300 help-centre articles. Baseline naive RAG (fixed 500-token chunks, vector-only): recall@5 74%, answer correctness 68%, citations correct 81% of claims. Improvements in sequence: structure-aware chunking (+4 recall), hybrid BM25 fusion (+5), reranker (+6 recall@5 to 89%, correctness to 79%), citation-verification pass and abstention tuning (unanswerable questions correctly refused 92% vs 61% baseline, with minimal false refusals). ACL tests: 50 cross-tenant probe questions, zero leakage. Latency p50 1.4s, cost $0.006/query. Error analysis shows remaining failures are mostly multi-hop questions needing two articles — motivating query decomposition as next iteration. Each improvement is an ablation with numbers; that is the portfolio story.

Operational details separate a portfolio RAG system from a tutorial. Document ingestion should be idempotent: re-running the pipeline on unchanged sources produces no duplicate chunks, using content hashes to detect changes. Embedding model and chunking strategy are versioned with the index, so a migration can build a parallel index, evaluate it against the same question set, and cut over only if recall and correctness improve. Query logs capture retrieved chunk ids, reranker scores, model version, latency and user feedback, making it possible to replay a bad answer and determine whether retrieval, reranking or generation failed. Cache invalidation ties to document versions: when a policy article changes, cached answers citing it are purged. Finally, the assistant needs an explicit freshness indicator — the corpus snapshot date shown to users or logged per answer — because a correct answer from last quarter's policy is still a wrong answer today. These unglamorous mechanisms are what reviewers probe, and demonstrating them signals production readiness more than any single accuracy number.

## Comparisons & trade-offs

| Choice | Benefit | Cost |
|---|---|---|
| Hybrid retrieval vs vector-only | Exact terms + semantics | Fusion tuning |
| Reranker | Large precision gain | Latency/cost per query |
| Parent-child chunks | Precise retrieval, rich context | Index complexity |
| Long-context loading of top docs | Deeper synthesis | Token cost; attention dilution |
| Strict abstention | Fewer hallucinations | More false refusals |
| Semantic cache | Cost/latency savings | Staleness risk |

## Failure modes & traps

- **Chunking by fixed size through tables/clauses,** destroying the answer's context.
- **Evaluating answers without retrieval metrics,** so fixes target the wrong stage.
- **Citations as decoration:** model cites sources that do not support claims; verify citation-claim alignment.
- **ACL filtering after retrieval** or not at all; cross-tenant leakage.
- **Stale index:** corpus updates never re-indexed; answers cite superseded policy.
- **No unanswerable questions in eval,** so hallucination-under-ignorance goes unmeasured.

## Interview follow-ups

1. **How did you chunk and why?** Structure-aware sizes based on document type, evaluated against alternatives with recall@k.
2. **How do you know if failures are retrieval or generation?** Labelled questions with gold sources; recall@k isolates retrieval, correctness given gold context isolates generation.
3. **How do you enforce permissions?** ACL metadata filtered inside retrieval queries, tested with cross-tenant probes.
4. **How do you handle unanswerable questions?** Abstention training via prompt/examples, threshold on retrieval scores, measured refusal precision/recall.
5. **What did reranking buy you?** Quantified recall/precision and correctness gains vs latency/cost added.

## Cheat sheet

- Ingestion: structure-aware chunking, metadata/ACLs, incremental updates.
- Hybrid retrieval + reranking; ACL filter in-query.
- Cited, grounded answers with abstention path.
- Eval: recall@k, correctness, citation accuracy, refusal quality, cost/query.
- Ablate each improvement with numbers; analyse errors by stage.
