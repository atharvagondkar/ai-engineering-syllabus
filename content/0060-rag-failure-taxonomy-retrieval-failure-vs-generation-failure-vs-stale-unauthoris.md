---
title: RAG failure taxonomy (retrieval failure vs generation failure vs stale/unauthorised content) and debugging method
group: TRACK B — AI foundations, LLMs, RAG, agents & evals
order: 60
---
# RAG failure taxonomy (retrieval failure vs generation failure vs stale/unauthorised content) and debugging method

> B5. Search, RAG and knowledge systems [P0/L2, P1/L3]

## Definition
A RAG failure taxonomy classifies wrong answers by where the pipeline broke: retrieval failure (evidence missing, wrong, or unauthorised), generation failure (evidence present but answer unsupported, misreasoned, or misformatted), and corpus failure (evidence stale, contradictory, or absent from the source). A debugging method applies the taxonomy to sampled failures to find the dominant class before fixing anything.

## Intuition
Treating every wrong answer as "the model hallucinated" is like treating every car breakdown as engine failure. Sometimes there was no fuel (retrieval), sometimes the map was outdated (corpus), sometimes the driver ignored the road signs (generation). Each has a different repair, and applying the wrong one wastes weeks.

## How it works / Formal theory
For each failed answer, inspect the assembled context and label: (1) Was gold evidence in the corpus? If not, corpus gap. (2) Was it retrieved into context? If not, retrieval failure — subclassify as chunking, embedding, ranking, filtering, or query understanding. (3) Was it present but unused or contradicted? Generation failure — distraction, position, reasoning, or instruction conflict. (4) Was retrieved evidence stale or unauthorised? Freshness or permission failure. Quantify class shares on 100–300 labelled failures.

```
diagnose: corpus? -> retrieved? -> used correctly? -> current & authorised?
fix order = largest class first; re-measure after each fix (classes shift)
key metrics: recall@k, evidence-present accuracy, groundedness, abstention correctness
```

Evidence-present accuracy — accuracy conditioned on gold evidence being in context — separates generation quality from retrieval quality in one number. If it is high while overall accuracy is low, retrieval or corpus is the constraint.

## Diagram

```text
+---------------------------+
| Bad RAG answer            |
+---------------------------+
              |
              v
+---------------------------+
| Evidence in corpus?       |
+---------------------------+
              |
              v
+---------------------------+
| Retrieved in top-k?       |
+---------------------------+
              |
              v
+---------------------------+
| Used correctly + current? |
+---------------------------+
              |
              v
+---------------------------+
| Fix that stage, re-eval   |
+---------------------------+
              |
            `-- fail / no: block, escalate, or roll back
```

## Worked example
Hypothetical: a support RAG system at 71% accuracy. Labelling 200 failures: 46% retrieval (gold chunk ranked below cut-off or split by chunking), 22% corpus (answer only in an unindexed system), 18% generation (evidence present, wrong synthesis), 14% stale/unauthorised versions retrieved. Fixes in order: reranker plus chunking change, indexing the missing system, then prompt grounding work. Accuracy reaches 85% in two iterations. Without the taxonomy, the team had planned a model upgrade addressing at most the 18% generation slice.

## Comparisons & trade-offs
| Failure class | Signature | Typical fix |
|---|---|---|
| Corpus gap | Answer nowhere in sources | Index new source, author content |
| Retrieval miss | Gold exists, not in top-k | Chunking, hybrid, rerank, rewrite |
| Generation error | Evidence present, answer wrong | Grounding, prompt, model, verification |
| Stale content | Old version retrieved | Version metadata, freshness filters |
| Unauthorised | Restricted doc in context | ACL enforcement in retrieval |
| Query misunderstanding | Wrong intent retrieved for | Rewrite, clarification, routing |

## Failure modes & traps
- Debugging by anecdote: fixing the last memorable failure instead of the largest class.
- No logging of assembled context, making classification impossible.
- Labelling without gold evidence identification, so classes blur.
- Fixing generation with a bigger model while retrieval recall is 0.6.
- Ignoring abstention failures: answering when evidence is absent.
- Taxonomy applied once, not as a recurring quality ritual.

## Practical playbook
Build failure review into operations: weekly sample of wrong or low-rated answers, labelled by class with the assembled context attached, tracked as a Pareto chart over time. Automate pre-labelling where possible — check gold evidence presence via labelled sets, citation entailment for generation errors, document version dates for staleness — and let humans adjudicate the ambiguous remainder. Tie each class to an owner: corpus to content operations, retrieval to search engineering, generation to prompt/model work, permissions to platform security. Set class-level targets, such as retrieval recall@10 above 0.9 on the labelled set and stale-retrieval rate below 1%, and gate releases on them. After each major fix, re-label a fresh sample; the distribution shifts and yesterday's minor class becomes the bottleneck.

Maintain a regression set drawn from past failures so fixed classes stay fixed across model and prompt changes. Report the taxonomy to stakeholders in business terms — missing content, findability, reasoning, freshness — because resourcing decisions follow the dominant class, and content gaps need content budgets, not engineering sprints.

Share taxonomy results beyond engineering. Product and content teams often control the largest failure classes — missing documentation, contradictory policies, unindexed systems — and cannot prioritise fixes they cannot see. A monthly one-page report with class shares, example failures, and trend lines turns RAG quality into a cross-functional programme instead of a model-tuning hobby. It also protects the engineering team from impossible expectations when the dominant class is corpus coverage that only content investment can cure.

## Interview follow-ups
**Q1: First debugging step for bad RAG answers?** Inspect assembled context on sampled failures and classify: corpus, retrieval, generation, stale/unauthorised.
**Q2: Evidence-present accuracy tells you what?** Generation quality isolated from retrieval; high value plus low overall accuracy indicts retrieval/corpus.
**Q3: Retrieval failure subclasses?** Chunking splits, embedding mismatch, ranking cut-off, filter bugs, query misunderstanding.
**Q4: How many failures to label?** 100–300 gives stable class shares for prioritisation; automate pre-labels, human-adjudicate.
**Q5: Stale versus unauthorised — why separate?** Different owners and fixes: freshness/versioning versus ACL enforcement; unauthorised is a security incident.

## Cheat sheet
- Classes: corpus, retrieval, generation, stale, unauthorised, query.
- Diagnose with assembled context; fix largest class first.
- Evidence-present accuracy isolates generation quality.
- Pareto chart weekly; class owners and targets.
- Past failures become the regression set.
