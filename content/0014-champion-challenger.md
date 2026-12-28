---
title: Champion–challenger
group: TRACK B — AI foundations, LLMs, RAG, agents & evals
order: 14
---
# Champion–challenger

> B1. AI/ML foundations [P0/L2]

## Definition
Champion–challenger is the production discipline where the incumbent model (champion) serves most traffic while a candidate (challenger) is evaluated against it — first in shadow mode (scoring without deciding), then on a small randomised traffic slice, then promoted, iterated, or discarded based on measured outcomes. It generalises A/B testing to models, policies, and thresholds.

## Intuition
Offline wins are hypotheses; production is the experiment. Shadow mode checks engineering (latency, score distribution, agreement rate) with zero user risk. Live slice checks causality: does the challenger actually improve outcomes, or did offline evaluation leak, overfit, or miss feedback effects? Small slices bound downside while evidence accumulates.

## How it works / Formal theory
Design essentials: randomisation unit (user/account/transaction — must avoid contamination; same user seeing both models corrupts measurement), allocation (e.g., 95/5 → 90/10 → 50/50 ramp), primary metric and guardrail metrics defined in advance, minimum detectable effect and sample size:
```
n per arm ≈ 2·(z_{α/2}+z_β)²·σ²/δ²   # δ = smallest effect worth detecting
```
Sequential monitoring needs alpha-spending or always-valid methods; peeking daily at p<0.05 inflates false positives. Switchback designs (alternating time blocks) suit marketplace/network effects where user-level randomisation interferes. Swap-set analysis on shadow scores predicts impact before live exposure: which decisions change, expected cell movements. Promotion criteria combine primary metric win, guardrails intact (latency, fairness segments, alert volume), and operational readiness (monitoring, rollback). Rollback is a config change, rehearsed, not a redeploy.

## Diagram

```text
+------------------------------+
| Champion serves traffic      |
+------------------------------+
                |
                v
+------------------------------+
| Challenger shadow/canary     |
+------------------------------+
                |
                v
+------------------------------+
| Compare primary + guardrails |
+------------------------------+
                |
                v
+------------------------------+
| Promote or roll back         |
+------------------------------+
                |
              `-- fail / no: block, escalate, or roll back
```

## Worked example
Hypothetical: new fraud model, offline PR-AUC +0.04. Shadow 7 days on full traffic: p99 latency +3 ms, agreement with champion 93%, would-be alert volume +8% (within analyst capacity), score PSI vs offline 0.04. Live 5% slice for 14 days (labels partially mature; use analyst-confirmed fraud + early chargebacks as interim): catch rate +3.1 points (95% CI +1.2 to +5.0), FP rate +0.02 points, approval rate unchanged. Guardrails pass. Ramp 25% → 50% → 100% over two weeks, champion retained as instant rollback for 30 days. Had the team promoted on offline metrics alone, the +8% alert volume might have breached capacity unplanned; shadow mode surfaced it safely.

Statistical rigour details separate credible experiments from theatre. Variance reduction (CUPED — adjusting outcomes using pre-experiment covariates) can cut required sample size substantially when pre-period behaviour correlates with outcomes. Ratio metrics (revenue per user) need delta-method or bootstrap intervals, not naive t-tests on ratios. Multiple guardrail metrics invite multiple-comparison false alarms; prioritise a small set and interpret jointly. Segment analysis should be pre-specified for key slices (new vs existing users, channel, geography) rather than dredged post hoc. Where live experimentation is impossible — credit declines, fraud blocks — shadow swap-sets plus exploration buckets (small randomised approvals/allowances with capped exposure) provide partial counterfactuals. The organisational artefact matters too: an experiment registry recording hypothesis, allocation, metrics, decision, and follow-ups prevents repeated tests and institutional amnesia.

Duration must cover weekly seasonality and label maturity for the primary metric; a three-day test on a product with weekend-heavy usage measures calendar, not model quality. Predefine the analysis date and resist interim promotion pressure.

Challengers also include threshold-only and policy-only changes, not just new models: moving a review threshold is an experiment with capacity consequences, and champion–challenger discipline (shadow swap-set, small slice, guardrails) applies unchanged. Treating policy tweaks as free because no model retrained is how alert queues quietly overflow.

Record the decision and rationale in the experiment registry either way; a discarded challenger with documented evidence is progress, while an undocumented one will be rebuilt and retested next quarter.

## Comparisons & trade-offs
| Stage | Exposure | Learns | Risk |
|---|---|---|---|
| Offline holdout | None | Ranking quality on history | Leakage, stale regime |
| Shadow mode | Scores only | Latency, distributions, swap sets | None to users; compute cost |
| Canary / small slice | 1–5% decisions | Real outcomes, ops load | Bounded user impact |
| A/B 50/50 | Half traffic | Precise causal effect | Larger blast radius |
| Full promotion | 100% | — | Keep rollback warm |

## Failure modes & traps
Randomising by transaction when users repeat across arms; peeking and stopping early on noise; primary metric gamed by threshold shifts that breach capacity guardrails; label delay ignored — declaring victory before outcomes mature; challenger trained on data including the test period (leakage into the experiment); novelty/primacy effects in user-facing changes; promoting without segment analysis, hiding harm to a minority segment inside aggregate win. Also organisational: no pre-registered decision rule, so results get relitigated politically.

## Interview follow-ups
**Q1. Shadow vs canary?** Shadow: no decisions, validates engineering/distributions. Canary: real decisions on small slice, validates outcomes. Sequence both.
**Q2. Sample size for +1 point catch rate?** Power calculation with base rate/variance; if traffic insufficient, extend duration or accept larger MDE — state it explicitly.
**Q3. Labels delayed 45 days; decide sooner?** Interim proxies (analyst confirmations, early signals) with known correlation to final labels; predefine which decisions proxies may support.
**Q4. Interference between arms?** Randomise at user/account level; switchbacks for marketplaces; cluster randomisation where needed.
**Q5. Challenger wins primary, breaches guardrail?** Pre-registered rule decides: usually no promotion; fix guardrail (threshold/capacity) and retest.

## Deep dive — derivations, edge cases and decision rules

### The statistics of promoting a challenger
Champion–challenger is sequential decision-making under uncertainty, and its core quantity is the minimum detectable effect. For a binary outcome with baseline rate $p$, comparing two arms of size $n$ each, the standard error of the difference is roughly $\sqrt{2p(1-p)/n}$, so detecting an absolute lift $\Delta$ at conventional power needs approximately

$$n \approx \frac{16\,p(1-p)}{\Delta^2}\quad\text{per arm.}$$

The quadratic in $1/\Delta$ is brutal: halving the effect you want to detect quadruples the traffic or duration required. Variance reduction is therefore worth more than traffic. CUPED-style covariate adjustment, stratification, and using pre-period behaviour as a control variate can cut required sample by $30$–$50\%$ when pre/post correlation is high. The second statistical trap is peeking: checking a fixed-horizon test daily and stopping when $p<0.05$ inflates the false-positive rate severalfold. Either pre-commit to a sample size and one analysis, use alpha-spending boundaries, or use always-valid sequential methods whose error guarantee holds at every stopping time. Shadow mode, where the challenger scores but does not decide, validates latency, score distribution, and disagreement rate, but it cannot measure outcome lift because outcomes are generated under the champion's decisions — a limitation teams repeatedly forget when shadow agreement looks reassuring.

### Second worked example (hypothetical): sizing a fraud challenger
Hypothetically, a champion declines transactions with a confirmed-fraud catch rate among reviewed alerts of $p=0.20$, and the challenger promises $\Delta=0.01$ absolute improvement. Then $n\approx16\times0.16/0.0001=25{,}600$ reviewed alerts per arm. At $2{,}000$ reviews a day split $90/10$, the challenger arm accumulates $200$ a day and needs $128$ days — far too slow, and the fraud pattern will have moved meanwhile. Options the arithmetic forces onto the table: raise challenger share to $50\%$ for a shorter, riskier test ($26$ days); accept detecting only $\Delta=0.02$ ($6{,}400$ per arm); use a more sensitive surrogate metric such as score-ranked precision at fixed review capacity; or run the challenger on the segment where disagreement with the champion is concentrated, where effect size per observation is largest. There is no free parameter left once $p$, $\Delta$, and traffic are fixed — pretending otherwise produces underpowered tests that "show no significant difference" and get misread as equivalence.

### Edge cases and failure analysis
Interference breaks randomisation: if challenger decisions change shared state — inventory, prices, a fraud ring's behaviour, reviewer queues — the champion arm is contaminated and the comparison is biased. Novelty and primacy effects make early user behaviour unrepresentative, so tests shorter than a full weekly cycle mislead for consumer surfaces. Segment reversal (Simpson's paradox) can hide harm to a small high-value segment inside an aggregate win; guardrail metrics per segment are mandatory where harm concentrates. Multiple challengers tested against one champion inflate false positives unless multiplicity is controlled. Finally, a challenger trained on data generated by the champion inherits its selection bias; promoting it can entrench blind spots that no amount of A/B traffic reveals, because both arms share the same unobserved region.

### Decision rules
Pre-register the primary metric, guardrails, minimum detectable effect, traffic split, and stopping rule before launch. Promote when the confidence interval for lift excludes both zero and the cost of switching, not merely when $p<0.05$. Kill quickly on guardrail breaches using sequential boundaries, but do not kill on a noisy primary metric early. Keep a small long-term holdout on the old champion when cumulative effects matter, and re-run champion-versus-itself sanity tests periodically to verify the randomisation and logging pipeline still produce null results.

### Sources
- Johari, Pekelis & Walsh, "Always Valid Inference: Bringing Sequential Analysis to A/B Testing": https://arxiv.org/abs/1512.04922
- Basu & Berman, "Ranking by Lifts: A Cost-Benefit Approach to Large-Scale A/B Tests": https://arxiv.org/abs/2407.01036

## Cheat sheet
- Sequence: offline → shadow → canary slice → ramp → promote, rollback always ready.
- Randomisation unit must prevent contamination; pre-register metric, guardrails, MDE.
- n ≈ 2(zα/2+zβ)²σ²/δ² per arm; peeking inflates false positives.
- Swap-set analysis predicts operational impact before live exposure.
- Label delay defines earliest honest decision date; proxies only with stated limits.
