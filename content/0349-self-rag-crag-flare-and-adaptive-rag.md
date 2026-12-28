---
title: "Self-RAG, CRAG, FLARE and Adaptive-RAG"
group: Latest — Dec 2026 update
order: 349
---
# Self-RAG, CRAG, FLARE and Adaptive-RAG

## Definition

Four 2023–2024 designs that make retrieval conditional and self-correcting instead of always-on. **Self-RAG** (Asai et al., 2023) fine-tunes the model to emit special reflection tokens deciding whether to retrieve, and to critique retrieved passages and its own generations for relevance and support. **CRAG** (Corrective RAG; Yan et al., 2024) grades retrieved documents with a lightweight evaluator; if confidence is low it discards or supplements them with web search, and it decomposes documents into knowledge strips, filtering irrelevant ones. **FLARE** (Jiang et al., 2023) retrieves during generation: when the model's token-level confidence drops below a threshold, it generates a lookahead query and retrieves before continuing. **Adaptive-RAG** (Jeong et al., 2024) trains a classifier to route each query to no retrieval, single-step retrieval, or multi-step retrieval based on predicted complexity.

## Intuition

Always-retrieve RAG wastes money and sometimes hurts: irrelevant passages distract the model on questions it already knows, while one retrieval round is too little for genuinely hard questions. These four designs share one idea — retrieval should be a decision, revisited as evidence arrives — but place the decision differently: inside the model's token stream (Self-RAG), in an external grader after retrieval (CRAG), mid-sentence on uncertainty (FLARE), or upfront by query type (Adaptive-RAG). Knowing which placement fits your constraints (can you fine-tune? can you call web search? is latency tight?) is the interview-relevant judgement.

## How it works / Formal theory

- **Self-RAG:** reflection tokens — Retrieve (yes/no/continue), IsRel (passage relevant), IsSup (generation supported: fully/partially/no), IsUse (overall utility 1–5). At inference, segments are generated per passage and scored by weighted combination of token probabilities, enabling controllable trade-offs (e.g. weight support higher for factual tasks). Requires fine-tuning on critic-labelled data.
- **CRAG:** evaluator scores each retrieved doc; aggregate confidence routes to Correct (use refined strips), Incorrect (discard, web search), or Ambiguous (both). Decomposition-then-recomposition strips irrelevant sentences before generation.
- **FLARE:** generate sentence by sentence; if any token probability < threshold θ (paper uses confidence-based triggering), use the upcoming sentence as a query, retrieve, regenerate that sentence conditioned on results.
- **Adaptive-RAG:** classifier (trained on labels derived from dataset/question types and model success) predicts complexity class; simple → parametric answer, medium → one retrieval, complex → iterative retrieval.

```
CRAG routing:  conf = max evaluator score over docs
  conf > upper  -> use docs (strip-filtered)
  conf < lower  -> web search fallback
  else          -> docs + web
```

## Diagram

```text
+--------------------------------------------------------------------+
| Self-RAG, CRAG, FLARE and Adaptive-RAG                             |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 1. Self-RAG: reflection tokens (Retrieve/IsRel/IsSup/IsUse), fine- |
| tuned, controllable                                                |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 2. CRAG: grade retrieval -> use, web-fallback, or both             |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 3. FLARE: low token confidence mid-generation triggers retrieval   |
| and regeneration                                                   |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 4. Adaptive-RAG: classify complexity -> none / single / multi-step |
| retrieval                                                          |
+--------------------------------------------------------------------+
```


## Worked example (hypothetical)

Hypothetical deployment: internal HR assistant. "How many vacation days do I get?" — Adaptive-RAG routes to single retrieval; CRAG grader scores the policy chunk high, answer proceeds. "What is the capital of France?" in a general chat — routed to no retrieval, saving latency and avoiding distracting passages. "Has the parental-leave policy changed since the merger?" — multi-step route; first retrieval returns pre-merger policy, CRAG confidence is middling, web/intranet search fallback finds the post-merger update, and the answer cites the newer source with its effective date. A FLARE-style variant would instead start drafting, hit low confidence on the effective date, retrieve mid-answer, and correct itself. Same question, four control placements.

## Comparisons & trade-offs

| Design | Decision point | Needs fine-tuning | Fallback source | Best for |
|---|---|---|---|---|
| Self-RAG | In-model tokens | Yes | None built-in | Controllable factuality, single model |
| CRAG | Post-retrieval grader | No (small evaluator) | Web search | Noisy corpora, freshness gaps |
| FLARE | Mid-generation confidence | No | Same retriever | Long-form generation |
| Adaptive-RAG | Pre-retrieval classifier | Classifier only | None | Mixed-complexity traffic, cost control |

## Failure modes & traps

- **Grader miscalibration (CRAG):** an evaluator that scores everything "correct" disables the correction; calibrate thresholds on labelled retrieval outcomes, and monitor fallback rate.
- **Reflection-token drift (Self-RAG):** after further fine-tuning or model swaps, critique tokens may no longer reflect true support; re-validate IsSup accuracy against human labels.
- **Confidence ≠ correctness (FLARE):** models are confidently wrong on memorised falsehoods, so no retrieval triggers exactly where it is needed; combine with entity/date triggers for high-risk claim types.
- **Router label noise (Adaptive-RAG):** complexity labels derived from datasets may not match your traffic; a misrouted complex question gets a parametric hallucination. Log routes and audit errors by class.
- **Web fallback governance:** CRAG's search fallback imports unvetted sources into an enterprise answer; allowlist domains and mark fallback-sourced claims.

## Interview follow-ups

**Q: Which would you implement first without fine-tuning budget?** A: CRAG-style grading plus fallback, or Adaptive routing — both bolt onto an existing pipeline. Self-RAG needs training data and a fine-tune; FLARE needs token-probability access many APIs do not expose.

**Q: How do you set CRAG thresholds?** A: Label retrieved sets as sufficient/insufficient on real queries, plot evaluator score distributions, pick thresholds trading fallback cost against wrong-answer rate, then monitor drift.

**Q: Do these compose?** A: Yes — Adaptive routing upfront, CRAG grading per retrieval, FLARE-style mid-generation checks for long answers. Each adds latency and a failure surface, so add one at a time with measured benefit.

**Q: How do you prove benefit?** A: Ablation on a fixed question set: accuracy, retrieval calls per question, latency and cost, split by question complexity. Always-retrieve is the baseline to beat on cost-adjusted accuracy.

## Deep dive — derivations, edge cases and decision rules

Adaptive retrieval is a classification problem with asymmetric costs. Let $p$ be probability retrieval is needed; skipping retrieval risks error cost $C_{miss}$, while retrieving costs $C_{ret}$ plus distraction risk when passages are irrelevant. Retrieve when $pC_{miss}>C_{ret}+(1-p)C_{distract}$, giving threshold $p^*=(C_{ret}+C_{distract})/(C_{miss}+C_{distract})$. In high-stakes factual settings $C_{miss}$ dwarfs retrieval cost, so $p^*$ is low and always-retrieve is nearly optimal; in casual chat with expensive search, selective retrieval wins. FLARE's token-confidence trigger has a related calibration issue: token probability is not truth probability, and fluent hallucinations can have high confidence while correct rare names have low confidence. CRAG thresholds trade web fallback cost against evaluator error; if evaluator scores are uncalibrated across domains, fixed upper and lower bounds misroute systematically:

$$p^*=\frac{C_{ret}+C_{distract}}{C_{miss}+C_{distract}},\qquad \text{retrieve iff }P(\text{needed}\mid q)>p^*$$

Self-RAG segment scoring weights relevance, support and utility; changing weights at inference shifts the precision-recall operating point without retraining, but only within what reflection tokens learned to distinguish.

**Second hypothetical (labelled, distinct):** a support bot handles 100,000 queries daily. Always-retrieve costs 1.0 unit per query and succeeds 88%. An adaptive router sends 45% to no retrieval, 40% to single-step and 15% to multi-step at triple cost, averaging $0.45(0)+0.4(1)+0.15(3)=0.85$ units before classifier cost, with success 89% because multi-step helps hard cases. Sensitivity: if router false-negative rate on retrieval-needed queries rises from 3% to 10%, success can fall below always-retrieve despite savings, because those are exactly the queries parametric memory gets wrong. If web fallback in CRAG triggers on 30% rather than 10% of queries, latency and cost dominate any quality gain unless fallback precision is high. Thresholds tuned on English queries may misfire on code-switched traffic where evaluator confidence is lower.

Edge cases include reflection tokens trained on one generator not transferring to another, evaluator grading topical similarity instead of answer-bearing relevance, and lookahead queries in FLARE leaking the hallucinated continuation into search terms. Adaptive classifiers learn dataset artefacts, such as question length, rather than complexity. Web fallback introduces freshness and trust problems that internal retrieval avoided.

Decision rules: if error cost is high and retrieval is cheap, then retrieve by default and use correction only to add evidence. If fine-tuning is available and support-weighted answers matter, then Self-RAG-style reflection is attractive. If internal corpus coverage is patchy but web use is permitted, then CRAG fallback fits. If generation is long-form and facts emerge mid-answer, then FLARE-style triggering fits better than upfront routing. If router accuracy cannot be measured per segment, then do not let it skip retrieval silently.

Calibration data is the shared prerequisite. Evaluators, reflection tokens and complexity classifiers all need labelled examples from the production distribution, refreshed as corpus and traffic shift; thresholds imported from papers encode other people's costs. A practical tuning loop sweeps thresholds offline over logged queries, plotting success against retrieval rate, web-fallback rate and latency, then chooses an operating point on that frontier rather than a single accuracy number. Shadow mode can score routing decisions without acting on them, estimating false-negative rates before users bear them. Beware feedback loops: if the router stops retrieving for a query class, logs stop containing retrieval outcomes for that class, and future training data confirms the router's prejudice. Periodic forced-retrieval exploration on a small traffic slice keeps counterfactual evidence alive, much as bandit systems explore to avoid locking onto early, wrong beliefs about which arm works.

### Sources
- [Self-RAG: Learning to Retrieve, Generate, and Critique through Self-Reflection](https://arxiv.org/abs/2310.11511)
- [Corrective Retrieval Augmented Generation](https://arxiv.org/abs/2401.15884)

## Cheat sheet

- Self-RAG: reflection tokens (Retrieve/IsRel/IsSup/IsUse), fine-tuned, controllable.
- CRAG: grade retrieval → use, web-fallback, or both; strip-filter documents.
- FLARE: low token confidence mid-generation triggers retrieval and regeneration.
- Adaptive-RAG: classify complexity → none / single / multi-step retrieval.
- Shared principle: retrieval is a revisable decision, not a fixed stage.
