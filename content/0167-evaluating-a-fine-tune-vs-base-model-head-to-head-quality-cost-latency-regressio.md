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

## Deep dive — derivations, edge cases and decision rules

**Mechanism and derivation.** Paired evaluation is powerful because it removes input-difficulty variance. For binary correctness, only discordant examples — where exactly one model is right — carry information about the difference. If the discordant fraction is $p_d$ and the true accuracy gap is $\delta$, the sample size needed for two-sided $\alpha=0.05$ and 80% power is approximately $n \approx (1.96+0.84)^2 p_d / \delta^2$. Detecting a 2-point gap with $p_d=0.08$ needs $7.84 \times 0.08 / 0.0004 \approx 1{,}568$ examples; if the models disagree more, $p_d=0.15$, the requirement rises to about 2,940, because disagreement is noise the gap must rise above. The same arithmetic governs slices: a slice with 60 examples has a standard error near $\sqrt{0.25/60} \approx 6.5$ points, so slice movements under roughly 13 points are statistically uninterpretable, however alarming they look in a dashboard. Judge-based scores add judge variance and bias on top, widening intervals further.

$$n \approx \frac{(z_{1-\alpha/2}+z_{1-\beta})^2 \, p_d}{\delta^2}, \qquad \mathrm{SE}(\hat{p}) = \sqrt{\frac{\hat{p}(1-\hat{p})}{n}}$$

**Second worked example (hypothetical).** A fine-tuned summariser is compared with the prompted base by pairwise human preference on 600 documents; the fine-tune wins 55%. The standard error is $\sqrt{0.55 \times 0.45/600} \approx 2.0$ points, so the 95% interval is roughly 51% to 59% — a real but modest edge, not the rout the headline suggests. Sensitivity: had the eval used 150 documents, the interval would span about 47% to 63% and could not distinguish the models at all. Cost completes the picture: the fine-tune costs $\$4.10$ per 1k summaries versus $\$19$ for the base, but its outputs average 18% longer, adding downstream reading and token costs. If each avoided escalation is worth $\$3$ and the win-rate edge corresponds to 2 fewer escalations per 100 summaries, quality value is $\$60$ per 1k, swamping the $\$14.90$ cost saving; if escalations do not actually fall, the case rests on cost alone and must be argued that way.

**Edge cases and failure modes.** Checkpoint selection on the test set quietly converts it into training data; with dozens of checkpoints, the best test score is optimistically biased by selection. Judge models reward the fine-tune's house style — headings, bullet points, confident tone — independently of correctness. Aggregate metrics hide slice regressions in exactly the rare, high-stakes categories that motivated the fine-tune. Latency measured on an idle endpoint evaporates under production concurrency, and cost per task shifts if output length changes. Distribution drift between eval collection and deployment makes even honest numbers stale. Safety and refusal regressions are routinely omitted because the task eval looks complete without them.

**Decision rules.** Freeze eval data, prompts, judge configuration, and scoring code before training; select checkpoints on a dev set and touch the test set once per candidate release. Pre-register ship criteria: minimum paired gain with confidence interval excluding zero, maximum tolerated regression per named slice, latency and cost ceilings, and refusal-probe floors. Size the eval from the smallest gap worth shipping using the discordance formula, and refuse to interpret slices under a few hundred examples beyond flagging them for targeted data collection. Report output length beside quality and cost. Define the rollback trigger before launch, in the same document as the ship criteria.

**Reporting note.** Present results as a small table, not a single score: paired task difference with interval, worst named slice and its sample size, capability and refusal deltas, p50 and p95 latency under load, cost per 1k tasks, and mean output length. Decision-makers anchor on the first number they see, so lead with the pre-registered ship criteria and whether each passed. Archive the exact prompts, decoding parameters, checkpoint identifiers, and raw outputs with the report; six months later, when someone asks why this model shipped, reproducible artefacts answer better than recollection. An evaluation that cannot be rerun is an anecdote with decimals.

### Sources
- Liang et al., Holistic Evaluation of Language Models (HELM): https://arxiv.org/abs/2211.09110
- Zheng et al., Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena: https://arxiv.org/abs/2306.05685

## Cheat sheet
- Paired comparison on frozen held-out data; report diffs with CIs.
- Comparator is the best prompted base, not a strawman.
- Slice by category/difficulty; check capability and safety regressions.
- Measure latency and cost per 1k tasks alongside quality.
- Pre-register ship criteria; dev set selects, test set certifies.
