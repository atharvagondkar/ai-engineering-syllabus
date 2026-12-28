---
title: "Advanced RAG eval statistics: G-Eval, ARES and prediction-powered inference"
group: TRACK B — AI foundations, LLMs, RAG, agents & evals
order: 479
---
# Advanced RAG eval statistics: G-Eval, ARES and prediction-powered inference

> B7. Evals, quality and observability [P0/L2–L3 — highest leverage]

## Definition

Advanced RAG evaluation statistics address two weaknesses of naive judge scoring: the verdict itself is a noisy sample from a distribution, and human labels — the only fully trusted signal — are too scarce to score everything. G-Eval improves the verdict by using the judge model's token probabilities over score values, producing a probability-weighted continuous score instead of one sampled integer, guided by chain-of-thought evaluation steps generated from the rubric. ARES combines synthetic training data, lightweight fine-tuned judge models for context relevance, faithfulness, and answer relevance, and prediction-powered inference (PPI) to combine many cheap judge predictions with a small human-labelled set into confidence intervals that remain statistically valid. The shared theme: treat evaluation as statistical estimation with quantified uncertainty, not as reading numbers off a dashboard.

## Intuition

Asking a judge for "a score from 1 to 5" and taking the sampled token throws away everything the model believed about neighbouring scores; a judge torn between 3 and 4 reports whichever won the coin flip. Weighting by probability recovers that information and stabilises comparisons. On the labelling side, the dilemma is that 200 human labels give wide intervals while 20,000 judge scores give narrow intervals around a biased value. Prediction-powered inference resolves it: use the judge's predictions on the large unlabelled set for variance reduction, and the small labelled set to estimate and correct the judge's bias, yielding intervals that are both tight and honest.

## Formal framework

In G-Eval, the rubric is expanded into evaluation steps, the judge reasons, and the score is the expectation under the model's distribution over score tokens $s \in \{1,\dots,5\}$:

$$\text{G-Eval score} = \sum_{s} s \cdot p_\theta(s \mid \text{prompt, answer, steps})$$

This continuous score correlates better with human judgement than sampled integers and reduces run-to-run variance, at the cost of needing log-probability access and a judge whose probabilities are meaningful. For PPI, let $f(X)$ be a judge prediction available on $N$ unlabelled cases and $Y$ the human label on $n \ll N$ labelled cases. The PPI estimator of the mean quality $\mu = E[Y]$ is

$$\hat{\mu}_{\text{PPI}} = \frac{1}{N}\sum_{i=1}^{N} f(X_i) \;+\; \frac{1}{n}\sum_{j=1}^{n} \big(Y_j - f(X_j)\big)$$

The first term is precise but biased; the second estimates the bias (the rectifier) from labelled data. Variance is approximately $\mathrm{Var}(f)/N + \mathrm{Var}(Y-f)/n$, so a judge that correlates strongly with humans makes the residual $Y-f$ small and the interval tight even with modest $n$; a useless judge gracefully degrades to roughly the labelled-only interval rather than producing false confidence. ARES instantiates this with fine-tuned judges trained on synthetic RAG data for the three triad dimensions, then PPI intervals per dimension. Practical companions: context utilisation (share of retrieved context actually used in the answer), claim-level faithfulness, and joint reporting with latency (time to first token, time per output token) and cost, since a statistically better system that is twice as slow may still lose. Sample-size planning inverts the variance formula: choose $n$ so the interval half-width is smaller than the decision margin, rather than labelling until budget runs out.

## Diagram

```text
 G-EVAL                          ARES / PPI
 rubric -> evaluation steps      synthetic data -> fine-tuned judges
        |                                  |
 judge reasons, then               judge scores N unlabelled cases
 p(score) over 1..5                         |
        |                          humans label n << N cases
 score = sum s * p(s)                       |
        |                          rectifier = mean(Y - f) on labelled
 continuous, lower-variance                 |
 verdict                         mu_hat = mean(f) + rectifier
                                   + valid confidence interval
```

## Worked example (hypothetical)

Hypothetical: a team must decide whether a reranker improved faithfulness. Human labelling 300 answers gives mean faithfulness 0.84 with a 95% interval of roughly $\pm 0.04$ — too wide to confirm the hoped-for 0.03 gain. A calibrated judge scores 12,000 production answers at mean 0.87, but its bias is unknown. PPI combines them: on the 300 labelled cases the judge averaged 0.88 against human 0.84, a rectifier of $-0.04$, so $\hat{\mu}_{\text{PPI}} = 0.87 - 0.04 = 0.83$ for the current system. Because judge–human residuals are small (correlation 0.82), the interval tightens to about $\pm 0.015$. Running the same machinery for the reranker variant gives $0.865 \pm 0.015$; the intervals separate enough to ship, a decision neither data source could support alone. G-Eval scoring is used for the judge's faithfulness verdicts throughout, replacing integer scores whose resampling variance had previously swamped 0.02-level differences. The team also reports that time-to-first-token rose 120 ms, priced into the launch decision explicitly.

## Comparisons & trade-offs

| Method | Gain | Requirement / risk |
|---|---|---|
| Sampled integer score | Works with any judge API | High variance, coarse granularity |
| G-Eval weighted score | Continuous, stable, better correlation | Log-prob access; probability quality varies |
| Human labels only | Unbiased | Wide intervals at feasible n |
| Judge scores only | Tight intervals, cheap at scale | Unknown bias, false confidence |
| PPI (ARES-style) | Tight *and* valid intervals | Needs labelled set representative of traffic |
| Fine-tuned small judges | Cheap, consistent, task-specific | Synthetic-data bias; retraining upkeep |

## Failure modes & traps

- **Treating judge means as truth**: narrow intervals around biased estimates drive confident wrong decisions.
- **Unrepresentative labelled set**: PPI validity requires labelled cases drawn from the same distribution as the unlabelled pool.
- **G-Eval without probability access**: approximating with repeated sampling reintroduces variance and cost; check API support first.
- **Rectifier estimated on tuning data**: bias correction fitted where the judge was tuned understates true bias; use fresh labels.
- **Ignoring correlation quality**: a weakly correlated judge adds little; check residual variance before trusting tightened intervals.
- **Statistics without economics**: quality gains reported without latency and cost deltas mislead launch decisions.
- **Multiple-comparison drift**: slicing intervals across dozens of segments without correction manufactures significant-looking differences.

## Interview follow-ups

**Q1. What does G-Eval add over asking for a 1–5 score?** Rubric-derived evaluation steps plus probability-weighted scoring, giving continuous lower-variance verdicts that track humans better.

**Q2. Explain prediction-powered inference simply.** Judge scores everything for precision; a small human-labelled set estimates the judge's bias; add the correction and keep valid intervals.

**Q3. When does PPI fail to help?** When judge–human correlation is weak, residuals stay large and intervals barely tighten; it degrades gracefully rather than lying.

**Q4. How many human labels do you need?** Invert the variance: enough that rectifier uncertainty is below your decision margin, given measured residual variance.

**Q5. What is ARES's recipe?** Synthetic training data, fine-tuned lightweight judges per RAG dimension, and PPI confidence intervals from a small human-labelled set.

## Mastery check

A judge scores 8,000 answers at mean 0.79; on 250 labelled cases humans average 0.74 while the judge averages 0.80. Compute the PPI estimate, explain what determines its interval width, and state two conditions that would invalidate the estimate.

## Sources

- Lokendra Rajput — https://www.linkedin.com/posts/lokendra-rajput-519a371b3_the-rag-evaluation-blueprint-moving-beyond-activity-7503777628831723521-wUig
- Primary: Liu et al., G-Eval; Saad-Falcon et al., ARES; Angelopoulos et al., prediction-powered inference.
