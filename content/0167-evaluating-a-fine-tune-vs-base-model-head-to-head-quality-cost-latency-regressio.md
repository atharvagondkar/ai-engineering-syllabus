---
title: Evaluating a fine-tune vs base model head-to-head (quality, cost, latency, regression)
group: TRACK C — AI Engineering (builder track)
order: 167
---
# Evaluating a fine-tune vs base model head-to-head (quality, cost, latency, regression)

## Definition
Evaluating a fine-tune against its base model is a controlled comparison on identical inputs measuring task quality, regressions on general capability, cost, and latency — with statistical discipline about sample size and variance. The question is never "is the fine-tune good?" but "is it better than the prompted base, by how much, on which slices, at what price, and what did it break?" A fine-tune that wins its target metric while silently losing refusal behaviour or reasoning is a liability shipped with confidence.

## Intuition
It is a clinical trial for your model: same patients (test inputs), blinded scoring where possible, pre-registered endpoints, and adverse-event monitoring. Teams skip this rigor because the demo feels better — and demos are where cherry-picking lives. The eval set, frozen before training, is the only witness that cannot be flattered.

## How it works / Formal theory
Design: a held-out test set drawn from production distribution, never trained on, sized for the effect you need to detect. To distinguish 90% from 92% accuracy at 95% confidence needs roughly a few thousand examples; a 200-example eval has a margin around ±4 points and cannot certify small wins. Compare paired outputs on identical inputs — paired tests (McNemar, bootstrap on per-example differences) are far more sensitive than comparing independent averages.

```text
report: task metric (paired diff + 95% CI), per-slice metrics,
        general capability suite, refusal/safety probes,
        p50/p95 latency, cost per 1k tasks, output length
decide: ship if task gain significant AND no regression beyond
        pre-set tolerance AND unit economics improve
```

Include the prompted base with best-practice prompting as the comparator — beating a lazy prompt proves nothing. Slice by category, difficulty, language, and customer segment; aggregate wins can hide a broken slice that matters. For generative quality, use calibrated judge models plus human spot-checks, with judge prompts frozen across both systems.

## Diagram

```text
  golden eval set (held out, sliced)
        |                    |
        v                    v
  [base model]        [fine-tuned model]     same prompts, same grader
        |                    |
        +----> quality by slice | cost/1k | p95 latency | regressions
                                  |
                     ship only if: target slices up,
                     guardrail slices not down, unit cost wins
```

## Worked example
Hypothetical: fine-tuned ticket classifier versus prompted base on 3,000 held-out tickets. Accuracy 94.1% versus 91.8%, paired difference +2.3 points, 95% CI [+1.4, +3.2] — a real win. Slices: billing +4, technical +1, one rare category (legal threats, 1.2% of volume) fell from 88% to 79% — flagged for targeted data before rollout. General capability spot-checks within noise; refusal probes unchanged. Latency p95 0.4 s versus 1.9 s; cost per 1k tickets $0.90 versus $11. Decision: ship with a routing rule sending legal-threat tickets to human review until the slice recovers.

## Comparisons & trade-offs
| Eval approach | Detects | Misses | Cost |
|---|---|---|---|
| Aggregate task accuracy | Headline gain | Broken slices, regressions | Low |
| Paired per-example diff + CI | Small real gains | Why it changed | Low–medium |
| Slice analysis | Where it wins/loses | Overall significance alone | Medium |
| Capability + safety suites | Forgetting, refusal drift | Task-specific quality | Medium |
| Human preference judging | Perceived quality | Factual correctness subtleties | High per example |

## Failure modes & traps
Evaluating on training-contaminated data, producing fantasy scores. Comparing against an unprompted or badly prompted base. Tiny eval sets certifying noise as improvement. Judge models favouring the fine-tune's style (length, formatting) over correctness. Ignoring output-length changes that inflate cost or annoy users. Cherry-picking checkpoints on the test set until it becomes training data by selection — use a dev set for selection, test once. No latency/cost measurement under realistic load. And shipping without a rollback trigger defined in advance.

## Interview follow-ups
**Q: How big must the eval set be?** A: Sized to the effect: detecting 2 points near 90% accuracy needs thousands of examples; report confidence intervals, not point scores.
**Q: Why paired comparison?** A: Same inputs remove input-difficulty variance, sharply increasing sensitivity to real differences.
**Q: What regressions do you check?** A: General capability, instruction following, refusal/safety behaviour, calibration, and per-slice task performance.
**Q: Judge model bias — controls?** A: Frozen judge prompts, position swapping, length analysis, human calibration sample, and deterministic metrics where possible.
**Q: Fine-tune wins accuracy but costs more. Ship?** A: Only if quality gain monetises — fewer escalations, higher conversion — quantified per 1k tasks, not asserted.

## Implementation notes
Freeze the eval harness — data, prompts, judge configuration, scoring code — under version control before training begins, and treat changes as new experiments. Automate the comparison into CI so every candidate checkpoint produces the same report; manual evals get skipped under deadline pressure. Pre-register ship criteria: minimum task gain, maximum tolerated regression per slice, latency and cost ceilings. Keep a small set of adversarial and edge cases reviewed by humans each release, because automated metrics miss novel failure shapes. Track eval-set freshness: production distribution drifts, so add recent examples quarterly while keeping a stable core for longitudinal comparison. Record base model version, adapter or checkpoint id, decoding parameters, and data version with every result — an unreproducible eval number is an anecdote. Finally, continue evaluating after deployment with sampled production traffic and shadow comparisons, since offline wins occasionally evaporate under real distribution shift.

## Cheat sheet
- Paired comparison on frozen held-out data; report diffs with CIs.
- Comparator is the best prompted base, not a strawman.
- Slice by category/difficulty; check capability and safety regressions.
- Measure latency and cost per 1k tasks alongside quality.
- Pre-register ship criteria; dev set selects, test set certifies.
