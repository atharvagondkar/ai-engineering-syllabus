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

## Deep dive — derivations, edge cases and decision rules

### Where the nDCG discount comes from

nDCG encodes an assumption about user attention: the value of a relevant document decays logarithmically with rank. Discounted cumulative gain sums graded relevance $\text{rel}_i$ at rank $i$ with discount $1/\log_2(i+1)$:

$$
\text{DCG@}k=\sum_{i=1}^{k}\frac{2^{\text{rel}_i}-1}{\log_2(i+1)}, \qquad
\text{nDCG@}k=\frac{\text{DCG@}k}{\text{IDCG@}k},
$$

where IDCG is the DCG of the ideal ordering. The exponential gain $2^{\text{rel}}-1$ makes a grade-3 document worth seven grade-1 documents before discounting, which is a strong value judgement smuggled into the metric: if your grades are really "useful" versus "essential", that ratio may be right; if grades are noisy annotator labels, it amplifies label noise at the top. The log discount implies rank 2 retains $1/\log_2 3\approx0.63$ of rank 1's value and rank 10 retains $1/\log_2 11\approx0.29$ — far more generous than click data usually shows for search, but arguably right for RAG, where the generator reads all $k$ chunks regardless of order. That last point matters: for RAG, recall@k often predicts answer quality better than nDCG, because position mainly affects the generator through lost-in-the-middle effects rather than through a human stopping early. Report both, but weight recall@k at your actual context size when deciding retriever changes.

MRR has the opposite profile: it cares only about the first relevant result, $\text{MRR}=\text{mean}(1/\text{rank}_{\text{first}})$, suiting known-item search and poorly suiting multi-hop questions needing three passages.

### A second quantified example (hypothetical)

Suppose, hypothetically, 250 labelled queries each have exactly 4 relevant chunks, and your retriever returns top-10 with relevant chunks at ranks 1, 3, 7 for a typical query (the fourth missed). Recall@10 is $3/4=0.75$, precision@10 is $0.30$, reciprocal rank is $1.0$. With binary relevance, DCG@10 $=1/\log_2 2+1/\log_2 4+1/\log_2 8=1+0.5+0.333=1.833$; ideal DCG with ranks 1–4 is $1+0.631+0.5+0.431=2.562$, so nDCG@10 $\approx0.716$. Now sensitivity: a reranker that moves ranks 7→2 and 3→4 without finding the missing chunk gives DCG $=1+0.631+0.431=2.062$, nDCG $0.805$ — a headline gain of 9 points — while recall@10 is unchanged at 0.75, so the generator still lacks the fourth fact. If instead retrieval finds the fourth chunk at rank 10, DCG rises only to $1.833+0.289=2.122$ (nDCG $0.828$) but recall hits 1.0. Optimising nDCG alone would prefer the reranker change that leaves answers incomplete; pairing it with recall@k exposes the trade.

### Edge cases and failure modes

Incomplete relevance labels (pooling bias) penalise systems that find relevant chunks outside the original pool — a real risk when comparing a new embedding model against labels built from the old one. Duplicate and near-duplicate chunks inflate recall while wasting context slots. Context precision from LLM judges conflates topical relatedness with actual usefulness for the answer. Faithfulness can be gamed by extractive copying that answers a different question than asked. Small query sets make nDCG differences of 0.01–0.02 pure noise; with 250 queries and per-query standard deviation near 0.3, the standard error is about $0.3/\sqrt{250}\approx0.019$.

### Decision rules

- If the generator consumes all $k$ chunks, then gate retriever changes on recall@k first and use nDCG only as a tie-breaker.
- If nDCG improves but recall@k is flat across two releases, then suspect reranking cosmetics and audit missing-fact failures in answers.
- If labelled queries number under 400, then treat nDCG deltas below 0.03 as undecided and expand labels before shipping on that basis.
- If relevance grades come from a single annotator without agreement checks, then use binary gains ($\text{rel}$ instead of $2^{\text{rel}}-1$) to avoid amplifying label noise.
- If faithfulness rises while answer correctness falls, then check for extractive copying and add a correctness metric before celebrating.

### Sources

- [RAGAS: Automated Evaluation of Retrieval Augmented Generation](https://arxiv.org/abs/2309.15217)
- [BEIR: A Heterogeneous Benchmark for Zero-shot Evaluation of Information Retrieval Models](https://arxiv.org/abs/2104.08663)

## Cheat sheet

- Funnel: recall@k (found?) → MRR/nDCG (ranked?) → context precision (noise?) → faithfulness (used honestly?).
- Evaluate at production k; larger k is diagnostic headroom only.
- Graded relevance labels make nDCG meaningful; pool labels from multiple systems.
- Faithfulness ≠ correctness; pair with gold-answer accuracy.
- Slice metrics; averages conceal failing query types.
