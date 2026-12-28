---
title: Statistical rigour in evals
group: Latest — Dec 2026 update
order: 368
---
# Statistical rigour in evals

## Definition

Statistical rigour in evaluation means treating scores as estimates with uncertainty: reporting confidence intervals, sizing eval sets to detect effects worth caring about (power / minimum detectable effect), using paired comparisons when the same cases are scored under two versions, correcting for multiple comparisons across slices and metrics, and pre-registering decision thresholds so noise is not narrated into progress. It applies equally to offline golden sets, judge-scored samples, and online A/B tests. Without it, teams chase random fluctuations, ship regressions disguised as improvements, and kill good changes that drew an unlucky sample.

## Intuition

An eval score of 84% on 200 cases and 87% on the next run may reflect a real improvement or pure sampling noise — the standard error at p≈0.85, n=200 is about 2.5 points, so a 3-point gap is barely one standard error of the difference. Intuition trained on deterministic software tests ("green means correct") misleads here: LLM evals are measurements of a stochastic system with a finite instrument. Rigour is simply refusing to make decisions the instrument cannot support, and sizing the instrument to the decisions you need.

## How it works / Formal theory

Core tools:

```
SE of proportion:        sqrt(p(1-p)/n)
  n=100, p=0.85 -> SE 3.6 pts;  n=1000 -> 1.1 pts
Sample size per arm to detect delta (two-sided alpha=0.05, power=0.8),
  unpaired proportions near p=0.85, delta=0.03:
  n ≈ 2 * (z_a+z_b)^2 * p(1-p) / delta^2
    = 2 * (1.96+0.84)^2 * 0.1275 / 0.0009 ≈ 2,220 per arm
Paired comparison (same cases, both versions): analyse per-case differences;
  McNemar / paired bootstrap on discordant cases — far fewer cases needed
  because case difficulty cancels.
Multiple comparisons: testing 20 slices at alpha=0.05 expects ~1 false
  "significant" slice; use Bonferroni/FDR or pre-declare primary slices.
Bootstrap CIs: resample cases for score differences, win rates, judge metrics
  without distributional assumptions.
```

Judge noise adds variance beyond case sampling: repeated judging of identical outputs varies, so total uncertainty combines case sampling, system stochasticity and judge stochasticity. Repeated runs per case separate these components. For online experiments, the same logic plus guardrails against peeking (stopping when p dips below 0.05 inflates false positives) and mix-shift confounding. Practical stance: report effect size with interval, decide on pre-registered thresholds, and treat "not significant" as "instrument too small", not "no difference".

## Diagram

```text
+--------------------------------------------------------------------+
| Statistical rigour in evals                                        |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 1. Scores are estimates: always interval, never naked point values |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 2. SE = sqrt(p(1-p)/n); 200 cases at p=0.85 -> 2.5 pts             |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 3. Pair comparisons on identical cases                             |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 4. Pre-declare primary metrics/slices                              |
+--------------------------------------------------------------------+
                                  |
  feedback: measure -> fix -> re-run (back to step 1) ----+
```


## Worked example (hypothetical)

Hypothetical: prompt change scores 85.2% vs 82.9% on 400 golden cases — headline "+2.3 points". Paired analysis: both correct on 318 cases, both wrong on 51, new-only correct 22, old-only correct 9. McNemar on 31 discordant pairs: the 22–9 split gives p≈0.03 — evidence of real improvement, stronger than the unpaired view suggested, because pairing removed case-difficulty noise. Slice check across 12 slices finds one slice down 6 points, but with 12 comparisons and 40 cases in that slice, the interval is ±15 points: flag for more data, do not block. Decision: ship, add cases to the weak slice, monitor online. Contrast the naive readings: "+2.3, ship it" (right answer, wrong reasoning) or "within noise, kill it" (wrong answer).

A related discipline is distinguishing exploratory from confirmatory analysis. Slicing results twenty ways to find where a change helped is legitimate exploration; it generates hypotheses. Confirming those hypotheses requires fresh data or pre-registered tests, otherwise the same noise that suggested the slice will appear to validate it. Teams that label findings honestly make faster real progress than teams that treat every post-hoc slice as a discovery. The same applies to judge-scored metrics with many rubric dimensions: dimension-level movements are diagnostic gold, but gating on the single dimension that moved most, chosen after seeing results, is multiple-comparison error in disguise. Pre-declare gating dimensions; use the rest for diagnosis. Over time, an eval programme's credibility rests on this honesty: stakeholders learn whether reported improvements survive contact with production, and they calibrate trust accordingly.

## Comparisons & trade-offs

| Method | Efficiency | Assumptions | Use when |
|---|---|---|---|
| Unpaired proportion test | Low | Independent samples | Different case sets / online arms |
| Paired (McNemar/bootstrap) | High | Same cases both versions | Offline version comparison |
| Bootstrap CIs | Flexible | Representative sample | Any metric, incl. judge scores |
| Sequential testing | Faster decisions | Pre-set spending function | Online experiments with peeking |

## Failure modes & traps

- **Underpowered evals, overconfident decisions:** 100-case sets used to adjudicate 2-point changes. Compute minimum detectable effect before running; enlarge or pair.
- **Slice fishing:** scanning many slices/metrics and reporting the significant one. Pre-declare primary metrics; correct or label exploratory findings.
- **Peeking at online tests:** stopping at first significance. Use fixed horizons or sequential methods.
- **Ignoring judge variance:** treating judge scores as exact labels understates intervals, especially with sampled judging.
- **Significance without importance:** with huge n, a 0.2-point gain is "significant" and irrelevant. Decide on effect size versus cost, not p-values alone.

## Interview follow-ups

**Q: How many eval cases to detect a 3-point improvement?** A: Unpaired near p=0.85, roughly 2,200 per arm at 80% power; paired on identical cases, often a few hundred, depending on discordance rate. State assumptions, then compute.

**Q: Score dropped 1.5 points after a change — block?** A: Check the paired interval and slice pattern first. If the interval includes zero and no critical slice is implicated, warn and gather more evidence rather than blocking on noise.

**Q: How do you handle many metrics?** A: Pre-declare one primary metric and critical guardrail slices; treat the rest as exploratory with multiple-comparison awareness.

**Q: Judge scores vs human labels statistically?** A: Judge adds measurement error; calibrate agreement, and inflate intervals or audit-sample to account for it. Deterministic checks where possible remove this variance entirely.

## Deep dive — derivations, edge cases and decision rules

Confidence interval width shrinks with the square root of sample size, which makes precision expensive and small effects genuinely hard to certify. For a proportion near $p$, the normal-approximation half-width is $z\sqrt{p(1-p)/n}$; halving the width requires four times as many cases, and moving from a three-point to a one-point half-width requires nine times as many. Pairing changes the variance rather than the arithmetic of hope. When the same cases are scored under two versions, only discordant pairs carry information about the difference in a McNemar view, and positive correlation between versions removes shared case difficulty. The variance of a paired difference can be written through the correlation $\rho$ between outcomes, so highly correlated versions need far fewer cases than independent samples. This is why a modest golden set can detect a prompt improvement while an unpaired online comparison with the same headcount cannot. It is also why reporting two separate intervals and eyeballing overlap is weaker than directly estimating the interval for the difference.

$$w_{1/2}\approx z_{1-\alpha/2}\sqrt{\frac{p(1-p)}{n}},\qquad \mathrm{Var}(\hat p_1-\hat p_2)=\frac{\sigma_1^2+\sigma_2^2-2\rho\sigma_1\sigma_2}{n}$$

Consider a second hypothetical: a summariser improves from $78\%$ to $80\%$ and leadership asks whether the gain is real. With $n=400$ unpaired cases per arm near $p=0.79$, each arm's standard error is about $2.0$ points and the difference has standard error near $2.9$ points, so a two-point gain is well inside noise. If the same 400 documents are paired and version outcomes correlate at $\rho=0.75$, the difference standard error falls to roughly $1.45$ points, making the result suggestive but still not decisive at ninety-five percent confidence. Sensitivity is stark: detecting a two-point effect with eighty percent power needs on the order of several thousand unpaired cases per arm, whereas pairing plus a larger discordant-pair count can bring the requirement into the high hundreds. Budget conversations should therefore start from the effect worth detecting, not from a round sample size.

Edge cases include clustered cases, where fifty questions about one document are not fifty independent observations, and judge scores with ceiling effects that compress variance near the top of a rubric. Multiple slice comparisons manufacture apparent regressions; sequential peeking at dashboards inflates false positives; and nonstationary traffic means an interval estimated last month may not cover this month's population. Bootstrap intervals help with skewed metrics such as cost per success, but resampling must respect clusters and pairing or it will fabricate precision.

Decision rules follow from the arithmetic. If the interval for the difference includes both a worthwhile gain and a worthwhile loss, then collect more paired cases instead of narrating the point estimate. If the minimum detectable effect exceeds the effect that would change the decision, then enlarge or pair the sample before running. If more than ten slices are tested, then apply a multiplicity correction or label slice findings exploratory. If cases are clustered by customer or document, then use cluster bootstrap. If a result is significant but smaller than the pre-registered practical margin, then do not ship on statistical significance alone.

Pre-registration disciplines the analysis before results are known: primary metric, slices, margin and stopping rule written down in advance prevent the quiet selection of whichever comparison looks favourable afterwards. Bayesian intervals can express the probability that an effect exceeds a practical threshold directly, which often matches the shipping decision better than a p-value, but priors must be stated rather than smuggled in. Regression to the mean also haunts eval work, since a slice chosen because it looked worst in one run will usually improve on rerun without any intervention. Comparing against a concurrently measured baseline, rather than last week's number, protects against that illusion and against slow drift in judges, traffic or provider behaviour.

### Sources

- [τ-bench: A Benchmark for Tool-Agent-User Interaction in Real-World Domains](https://arxiv.org/abs/2406.12045)
- [Evaluating Large Language Models Trained on Code](https://arxiv.org/abs/2107.03374)

## Cheat sheet

- Scores are estimates: always interval, never naked point values.
- SE = sqrt(p(1-p)/n); 200 cases at p=0.85 → ±2.5 pts.
- Pair comparisons on identical cases; McNemar/bootstrap on discordance.
- Pre-declare primary metrics/slices; correct for multiple comparisons.
- Power first: size the set to the effect worth detecting.
