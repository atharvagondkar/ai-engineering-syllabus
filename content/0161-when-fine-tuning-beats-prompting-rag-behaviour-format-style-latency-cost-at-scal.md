---
title: When fine-tuning beats prompting/RAG (behaviour, format, style, latency/cost at scale — not knowledge injection)
group: TRACK C — AI Engineering (builder track)
order: 161
---
# When fine-tuning beats prompting/RAG (behaviour, format, style, latency/cost at scale — not knowledge injection)

## Definition
Fine-tuning updates model weights on task-specific examples; prompting steers a frozen model with instructions and examples in context; retrieval-augmented generation (RAG) supplies external knowledge at inference time. Fine-tuning wins when the gap is behaviour — output format, style, tone, classification boundaries, tool-call syntax — repeated at scale, where a smaller tuned model can match a larger prompted one at lower latency and cost. It is the wrong tool for injecting facts that change, because weights are a lossy, stale, unauditable database.

## Intuition
Prompting is briefing a smart generalist every morning; RAG is giving them a reference library; fine-tuning is training a specialist until the job is muscle memory. You train specialists for stable, high-volume routines — the same form filled ten thousand times — not for today's prices, which belong in the library where they can be updated and cited. The decision is economic as much as technical: training cost amortised over inference volume.

## How it works / Formal theory
Compare total cost and quality over expected volume N:

```text
prompting cost  ≈ N × (long prompt tokens + output) at large-model prices
fine-tune cost  ≈ data prep + training + evaluation
                + N × (short prompt + output) at small-model prices
break-even N    = fixed_costs / (per-call saving)
```

Fine-tuning also compresses behaviour: few-shot examples that cost 2,000 prompt tokens per call become weights, cutting input tokens and latency. Quality criteria: the behaviour must be learnable from examples (consistent labelling), stable over time (format does not change monthly), and measurable (an eval set exists). Knowledge questions fail all three when facts churn: updating weights per fact change is slow, cannot cite sources, and risks corrupting neighbouring knowledge. Hybrid is common: fine-tune for format and tone, retrieve for facts, prompt for task-specific instructions.

## Diagram

```text
  need: new facts? ----yes----> RAG (update docs, no retrain)
        | no
  need: behaviour/format/style at scale, lower latency/cost?
        | yes                              | no
        v                                  v
  fine-tune (SFT)                    prompting (+ few-shot)
  decision inputs: volume x token saving vs training+eval cost,
                   data availability, drift rate, compliance
```

## Worked example
Hypothetical: classifying support tickets into 40 categories with a strict JSON output. Prompted large model with 30 few-shot examples: 94% accuracy, 2,600 input tokens per call, $0.011 per ticket, 1.8 s latency. A fine-tuned 8B model on 20,000 labelled tickets: 95% accuracy, 180 input tokens, $0.0009 per ticket, 0.35 s. At 500,000 tickets/month the saving is roughly $5,000/month against a one-off data-plus-training cost of about $6,000 — break-even in the second month. Meanwhile the help-centre facts the replies cite stay in RAG, updated daily without retraining.

## Comparisons & trade-offs
| Approach | Best for | Update speed | Cost profile | Failure style |
|---|---|---|---|---|
| Prompting | Prototypes, low volume, evolving tasks | Instant | High per call, no fixed cost | Format drift, instruction forgetting |
| RAG | Changing facts, citations, long-tail knowledge | Minutes (re-index) | Retrieval + longer prompts | Wrong chunks retrieved |
| Fine-tuning | Stable behaviour/format at scale | Days (data, train, eval) | Fixed cost, cheap per call | Stale behaviour, forgetting |
| Hybrid | Most production systems | Mixed | Balanced | More moving parts |

## Failure modes & traps
Fine-tuning to teach facts, then discovering the model confidently states last quarter's policy with no citation and no way to patch one fact. Training on inconsistent labels — the model learns the inconsistency as randomness. No held-out eval, so "it feels better" ships a regression. Forgetting general abilities the product still needs, like refusing disallowed requests. Underestimating data work: labelling, deduplication, and formatting usually cost more than the training run. Overfitting to a format that product then changes. And ignoring the prompted baseline's improvement rate: a new base model may erase the fine-tune's advantage, so re-benchmark periodically.

## Interview follow-ups
**Q: Fine-tune or RAG for company knowledge?** A: RAG — facts change, need citations and access control. Fine-tune the behaviour around the retrieved facts if format matters.
**Q: When does fine-tuning beat a bigger prompted model?** A: High volume, stable behaviour, strict format/latency needs; the break-even arithmetic decides.
**Q: What data do you need?** A: Hundreds to tens of thousands of high-quality, consistently labelled examples matching production distribution, plus a held-out eval set never trained on.
**Q: Risks of fine-tuning?** A: Catastrophic forgetting, stale behaviour, label-noise amplification, and maintenance burden on every base-model upgrade.
**Q: How do you decide with numbers?** A: Baseline the prompted system on accuracy, latency, cost per task; estimate fine-tune fixed costs; compute break-even volume; pilot on a slice.

## Implementation notes
Sequence the work properly: first squeeze prompting (clear instructions, few-shot, structured outputs), then add retrieval if knowledge is the gap, and only fine-tune when measurements show behaviour or unit economics demand it. Many teams fine-tune to fix problems a better prompt or schema-constrained decoding solves free. If you do tune, freeze an evaluation set before training, version datasets like code, and keep the prompted system as a fallback during rollout. Budget for the full lifecycle: data refreshes as behaviour evolves, re-tuning on new base models, and regression suites that must pass before each deployment. Consider parameter-efficient methods first — they cut training cost and forgetting risk. Also check provider terms on training data usage and model ownership, especially with customer data. The strongest interview answer names the specific behaviour, the volume, the break-even, and the eval that proves the tuned model wins; vague claims about "customisation" convince nobody.

## Cheat sheet
- Behaviour/format/style at scale → fine-tune. Changing facts → RAG. Prototypes → prompt.
- Break-even N = fixed costs ÷ per-call saving; do the arithmetic.
- Fine-tuning compresses few-shot tokens into weights: cheaper, faster calls.
- Consistent labels and a frozen held-out eval are prerequisites.
- Hybrid (tuned behaviour + retrieved facts) is the production norm.
