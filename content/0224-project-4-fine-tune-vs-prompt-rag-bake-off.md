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

## Cheat sheet

- Same task, same held-out test, same scoring for prompt vs RAG vs fine-tune.
- Fine-tuning teaches behaviour; RAG supplies fresh, citable facts; hybrids often win.
- Measure quality, latency, cost/request, setup and update costs; compute break-even.
- Guard against leakage; analyse errors by type.
- Deliverable is a decision memo with conditions that would flip it.
