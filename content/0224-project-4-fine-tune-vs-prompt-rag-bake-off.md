---
title: Project 4 — Fine-tune vs prompt/RAG bake-off
group: TRACK C — AI Engineering (builder track)
order: 224
---
# Project 4 — Fine-tune vs prompt/RAG bake-off

> Builder project ladder (portfolio evidence, in order)

## Definition

Project 4 is a controlled experiment comparing three ways to adapt a model to a task — prompting (including few-shot), retrieval-augmented generation, and fine-tuning (typically LoRA/QLoRA on an open model, or provider fine-tuning) — on the same task, same held-out evaluation set, with quality, latency, cost and operational effort measured for each. The deliverable is a decision with evidence, not just a fine-tuned model.

## Intuition

Teams argue about fine-tuning from folklore: "just fine-tune it" vs "RAG solves everything". The truth is task-dependent: fine-tuning teaches behaviour, format and style; RAG supplies changing facts; prompting is fastest to iterate. A bake-off replaces folklore with a table of numbers on your task, and demonstrates the experimental discipline employers actually want to see.

## How it works / Formal theory

Design the experiment:

1. **Task selection:** something with measurable output and enough data — e.g. support-reply drafting in a house style, ticket classification+extraction, or domain Q&A over manuals. Define the metric before building: accuracy/F1, exact match, human preference, plus latency and cost per request.
2. **Dataset:** assemble labelled examples; split train/validation/test with no leakage (deduplicate near-identical items across splits). Test set is touched only for final comparison. Aim for 1,000+ training examples if fine-tuning seriously; document data provenance and licensing.
3. **Baselines:** (a) zero/few-shot prompting on a strong model; (b) RAG with retrieved examples/documents; (c) fine-tuned small/mid model (LoRA rank, learning rate, epochs documented; training curves kept). Optionally (d) fine-tune + RAG combined.
4. **Fair comparison:** same test set, same scoring code, multiple runs or confidence intervals where variance matters, error analysis per approach (what kinds of mistakes remain).
5. **Economics:** inference cost/latency per request, training cost, data preparation hours, update cost when facts/style change, serving complexity.
6. **Write-up:** decision memo — winner for this task, conditions that would flip the decision, risks (catastrophic forgetting, stale knowledge, eval leakage), reproducibility instructions.

```
total_cost(option) = setup_hours + training + N_requests x inference_cost
                     + update_frequency x update_cost
choose argmax quality subject to latency/cost constraints
```

Key theory to demonstrate: fine-tuning encodes behaviour into weights (good for format/style/consistent classification, bad for frequently changing facts); RAG keeps facts external and citable (good for freshness/provenance, adds retrieval failure modes); prompting trades per-request token cost for zero training. Hybrids often win: fine-tune for behaviour, retrieve for facts.

## Diagram

```text
  Project 4: fine-tune vs prompt/RAG bake-off
  same golden set --> [prompted base] [RAG] [fine-tuned small]
        --> quality by slice | cost/1k | p95 latency | ops burden
        --> decision memo: winner per slice, hybrid if split
  build: honest eval design first; the bake-off is the deliverable
```

## Worked example

Hypothetical: task is drafting support replies in a strict house style with policy-accurate content, 2,400 labelled examples, 400 held-out test tickets. Results: few-shot prompting on a frontier model scores 78% acceptable drafts (human-rated rubric), $0.045/reply, 2.6s. RAG over policy docs plus few-shot: 84% acceptable, $0.052, 3.1s — policy errors drop sharply. LoRA fine-tune of an 8B open model: 86% acceptable on style/format, $0.004/reply self-hosted, 0.7s — but policy-fact errors remain where policies changed after training data. Fine-tune + RAG: 90% acceptable, $0.009, 1.2s. Decision: ship fine-tune+RAG; retrain quarterly or on style changes; policy updates flow through the index immediately. Break-even: fine-tuning setup (~30 hours + $60 training) pays back versus frontier prompting at roughly 40,000 replies. The memo, ablations and error taxonomy are the portfolio artefact.

Reproducibility separates a bake-off from an anecdote. Pin model versions, seeds, prompts, data splits and scoring code; publish training configuration and cost logs; and make the evaluation runnable by a sceptical reviewer. Sensitivity analysis strengthens conclusions: how results move with training-set size, LoRA rank, retrieval depth or prompt quality shows which factors actually drive the outcome. If the decision is close, that analysis identifies the cheapest lever to pull next. Documenting dead ends — configurations tried and abandoned, with numbers — prevents the next team repeating them and demonstrates experimental honesty.

## Comparisons & trade-offs

| Approach | Teaches | Update path | Cost profile |
|---|---|---|---|
| Prompting/few-shot | Behaviour via context | Edit prompt instantly | High per-request tokens |
| RAG | Facts at query time | Re-index documents | Retrieval infra + tokens |
| Fine-tuning (LoRA) | Behaviour/style/format in weights | Retrain | Upfront training, cheap inference |
| Fine-tune + RAG | Behaviour + fresh facts | Retrain rarely, re-index often | Best quality, most moving parts |
| Distillation | Teacher behaviour into small model | Regenerate + retrain | Cheap inference at scale |

## Failure modes & traps

- **Leakage:** test examples (or near-duplicates) in training/few-shot/RAG index, inflating scores.
- **Unfair baselines:** weak prompt vs tuned fine-tune, or frontier model vs tiny fine-tune without cost normalisation.
- **Metric mismatch:** optimising exact match when human acceptability is the product metric.
- **Ignoring update costs:** fine-tune wins on day one, loses when facts change weekly.
- **Catastrophic forgetting:** fine-tuned model loses general abilities needed for edge cases; test beyond the narrow task.
- **No error analysis:** headline scores without knowing which failures remain and whether they matter.

## Interview follow-ups

1. **When does fine-tuning beat RAG?** Stable behaviour/format/style tasks with labelled data and volume justifying training; RAG wins for changing, citable facts.
2. **How did you prevent leakage?** Split before any processing, deduplicate across splits, exclude test items from index/prompts, touch test set once.
3. **What did the economics show?** Per-request cost/latency, setup/training cost, break-even volume, update costs — with the decision that followed.
4. **Why combine fine-tuning with RAG?** Weights carry behaviour, retrieval carries fresh facts; each covers the other's weakness.
5. **What would flip your decision?** Data volume, update frequency, quality threshold, serving constraints — stated explicitly in the memo.

## Deep dive — derivations, edge cases and decision rules

### What each adaptation actually changes, in parameter terms

Prompting changes only the input distribution; the model's weights, and therefore its conditional behaviour given a context, are untouched. That is why prompting is instant to update and why it pays a per-request token tax for instructions and examples. Retrieval changes the input too, but with facts selected per query, converting a memorisation problem into a search problem. Fine-tuning changes weights: gradient updates shift the model's default behaviour so the desired format, style, or classification boundary is produced without being spelled out each time. LoRA constrains that shift to a low-rank subspace, $\Delta W = BA$ with rank $r \ll d$, so trainable parameters per matrix fall from $d^2$ to $2dr$ — at $d = 4096$ and $r = 16$, about 131 thousand instead of 16.8 million, under 1%. The constraint is also regularisation: the model cannot drift as far, which protects general abilities while limiting how much new behaviour can be installed. The economic comparison follows from where costs sit. Prompting and RAG concentrate cost per request; fine-tuning concentrates cost upfront and per update. Break-even volume $N^*$ satisfies:

$$
N^* = \frac{C_{setup} + C_{training} + C_{eval}}{c_{prompt} - c_{finetuned}}
$$

provided the denominator is positive and quality is genuinely comparable — the clause that does all the work. Update frequency enters as a multiplier on the numerator: facts changing monthly punish fine-tuning for knowledge, while style changing yearly barely matters.

### A second bake-off: classifying regulatory documents

Consider a hypothetical task classifying 14 categories of regulatory filings, with 6,000 labelled examples and a 900-document held-out test. Few-shot prompting on a frontier model reaches 88.4% accuracy at \$0.031 per document. RAG over labelled exemplars reaches 89.1% at \$0.036, barely helping because the task is boundary-learning, not fact recall. A LoRA fine-tune of an 8B model reaches 92.7% at \$0.0021 per document self-hosted, after \$85 of training compute and roughly 25 hours of data preparation and evaluation. Sensitivity: at 20,000 documents monthly, fine-tuning saves about $(0.031 - 0.0021) \times 20{,}000 \approx \$578$ monthly against prompting, repaying setup labour valued at \$1,500 in under three months; at 2,000 documents monthly, saving falls to about \$58 monthly and payback stretches past two years, so prompting wins despite worse accuracy. If categories are redefined quarterly, add retraining and re-evaluation each cycle — the fine-tune still wins at high volume, but the margin narrows and versioned label definitions become essential. Note what RAG's weak showing teaches: retrieval helps when answers live in documents, not when the skill is a learned decision boundary.

### Failure modes in experimental design

Leakage is the classic self-deception: near-duplicate documents across splits, test items inside the retrieval index, or few-shot examples drawn from test. Unfair baselines run both directions — a lazy prompt against a tuned model, or a frontier model against a tiny fine-tune with no cost normalisation. Metric mismatch hides product reality when exact match is scored but human acceptability pays. Fine-tunes can suffer catastrophic forgetting on adjacent abilities the test never probes, surfacing only in production edge cases. Small test sets make 1-point gaps meaningless; report intervals, not just winners. Finally, data licensing and provenance constrain whether a fine-tune can ship at all, however good its numbers.

### Decision rules

- If the gap is changing facts with citations required, then choose RAG; if it is stable format, style, or boundaries, then fine-tuning is the candidate.
- If monthly volume is below break-even $N^*$ by a wide margin, then prompt or retrieve and revisit when volume grows.
- If fine-tuning wins quality but loses on update cadence, then hybridise: weights for behaviour, retrieval for facts.
- If test-set differences are within noise, then decide on cost, latency, and operational simplicity, and say so in the memo.
- If labelled data is under roughly 500 quality examples, then invest in prompting and data collection before expecting a fine-tune to generalise.

### Sources

- Hu et al., LoRA: Low-Rank Adaptation of Large Language Models: https://arxiv.org/abs/2106.09685
- Dettmers et al., QLoRA: Efficient Finetuning of Quantized LLMs: https://arxiv.org/abs/2305.14314

## Cheat sheet

- Same task, same held-out test, same scoring for prompt vs RAG vs fine-tune.
- Fine-tuning teaches behaviour; RAG supplies fresh, citable facts; hybrids often win.
- Measure quality, latency, cost/request, setup and update costs; compute break-even.
- Guard against leakage; analyse errors by type.
- Deliverable is a decision memo with conditions that would flip it.
