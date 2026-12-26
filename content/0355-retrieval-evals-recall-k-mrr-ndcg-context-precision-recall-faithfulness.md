---
title: "Retrieval evals: recall@k, MRR, nDCG, context precision/recall, faithfulness"
group: Latest — Dec 2026 update
order: 355
---
# Retrieval evals: recall@k, MRR, nDCG, context precision/recall, faithfulness

## Definition

Retrieval evaluation measures whether the right evidence reaches the generator, separately from whether the generator uses it well. Core metrics over a labelled set of queries with known relevant documents/chunks: **recall@k** (fraction of relevant items found in top-k, or fraction of queries with at least one relevant in top-k — state which), **MRR** (mean reciprocal rank of the first relevant result), **nDCG@k** (rank-discounted gain with graded relevance), **context precision** (share of retrieved chunks that are relevant, rank-weighted in RAGAS-style definitions), **context recall** (share of the reference answer's claims attributable to retrieved context), and **faithfulness** (share of generated claims supported by retrieved context). Together they localise failures: retrieval miss, ranking miss, or generation misuse.

## Intuition

End-answer accuracy alone cannot tell you what to fix. If answers are wrong because evidence never arrived, prompt tweaks are theatre; if evidence arrived and the model ignored it, retriever work is wasted. The metric set forms a funnel: recall@k asks "was it in the pile?", MRR/nDCG ask "was it near the top where the model attends?", context precision asks "how much noise came with it?", faithfulness asks "did the model stick to the pile?" Each stage has different owners and different fixes.

## How it works / Formal theory

```
recall@k   = |relevant ∩ top-k| / |relevant|          (per query, averaged)
MRR        = mean over queries of 1 / rank(first relevant)
DCG@k      = Σ_{i=1..k} (2^{rel_i} - 1) / log2(i + 1)
nDCG@k     = DCG@k / ideal DCG@k                       (graded relevance 0..3)
context precision (RAGAS-style) = rank-weighted share of relevant chunks in context
context recall = reference claims supported by context / total reference claims
faithfulness   = generated claims supported by context / total generated claims
```

Requirements: a labelled relevance set (human-judged or carefully derived from gold answers with audit), fixed k matching production context size, and per-slice reporting (query type, document type, tenant) because averages hide the failing slice. Choose k deliberately: recall@5 vs recall@50 answer different questions — the former matches what the generator sees, the latter measures index quality headroom for reranking. Graded relevance (0=irrelevant, 1=related, 2=partially answers, 3=fully answers) makes nDCG meaningful; binary labels reduce it to a rank-weighted hit rate.

## Diagram

```text
+--------------------------------------------------------------------+
| Retrieval evals: recall@k, MRR, nDCG, context precision/recall,    |
| faithfulness                                                       |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 1. Funnel: recall@k (found?) -> MRR/nDCG (ranked?) -> context      |
| precision (noise?) -> faithfulness (used honestly?)                |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 2. Evaluate at production k; larger k is diagnostic headroom only  |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 3. Graded relevance labels make nDCG meaningful                    |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 4. Faithfulness correctness; pair with gold-answer accuracy        |
+--------------------------------------------------------------------+
                                  |
  feedback: measure -> fix -> re-run (back to step 1) ----+
```


## Worked example (hypothetical)

Hypothetical: 200 labelled queries, production top-k=5. Results: recall@5 = 0.78, recall@50 = 0.93, MRR = 0.61, nDCG@5 = 0.66, context precision = 0.44, faithfulness = 0.91. Reading the funnel: the index contains the evidence (recall@50 high) but ranking buries it (recall@5 and MRR much lower) and contexts are noisy (precision 0.44); the generator is mostly faithful to what it gets. Fix priority is reranking/hybrid search, not generation prompts. After adding a cross-encoder reranker, hypothetical recall@5 rises to 0.89 and precision to 0.63; faithfulness dips slightly to 0.89 because better evidence tempts more claims — net answer accuracy is the arbiter. Without the funnel, the team might have spent a sprint on prompt wording.

## Comparisons & trade-offs

| Metric | Question it answers | Needs labels | Blind spot |
|---|---|---|---|
| recall@k | Is evidence retrieved? | Relevant set | Rank within k, noise |
| MRR | How soon does first relevant appear? | First relevant rank | Everything after first hit |
| nDCG@k | Ranking quality with graded relevance | Graded labels | Label quality/cost |
| Context precision | How noisy is the context? | Per-chunk relevance | Whether key evidence present |
| Context recall | Does context cover the answer? | Reference answer claims | Generation behaviour |
| Faithfulness | Does the answer stick to context? | Claim verification | Whether context itself was right |

## Failure modes & traps

- **Label leakage:** deriving relevance from the same retriever being evaluated (e.g. pooling only its top results) inflates scores. Pool from multiple systems and include human-found documents.
- **k mismatch:** reporting recall@20 while production shows the model 5 chunks. Evaluate at production k, plus larger k only as diagnostics.
- **Faithful to wrong context:** faithfulness 1.0 with stale/wrong retrieved docs is still a wrong answer; pair with answer correctness against gold.
- **Judge-based metric drift:** RAGAS-style context precision/faithfulness via LLM judges inherit judge bias; calibrate against human labels and pin judge model/version.
- **Average-only reporting:** a 0.9 mean can hide 0.4 on the highest-value query slice. Slice by intent, language, document type.

## Interview follow-ups

**Q: Recall@5 is 0.95 but answers are still wrong — where do you look?** A: Context precision (noise drowning signal), faithfulness (model ignoring/misreading evidence), chunk quality (answer split across chunks), and whether gold relevance actually contains the answer. The funnel tells you which.

**Q: MRR vs nDCG — when each?** A: MRR when one good result suffices (known-item search); nDCG when multiple graded-relevant results matter and order among them counts (research synthesis). Report both if unsure; they are cheap once labels exist.

**Q: How do you build the labelled set without huge annotation cost?** A: Start from real queries, pool candidates from several retrievers, judge with LLMs plus human audit on a sample, and grow the set from production failures. Fifty well-labelled queries beat five hundred sloppy ones.

**Q: How do these metrics gate releases?** A: Thresholds on recall@k and faithfulness with statistical comparison to the previous version (paired tests), blocking on regressions beyond noise, warning on small deltas.

## Cheat sheet

- Funnel: recall@k (found?) → MRR/nDCG (ranked?) → context precision (noise?) → faithfulness (used honestly?).
- Evaluate at production k; larger k is diagnostic headroom only.
- Graded relevance labels make nDCG meaningful; pool labels from multiple systems.
- Faithfulness ≠ correctness; pair with gold-answer accuracy.
- Slice metrics; averages conceal failing query types.
