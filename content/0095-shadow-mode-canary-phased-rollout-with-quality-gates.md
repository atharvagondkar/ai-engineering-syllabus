---
title: Shadow mode, canary, phased rollout with quality gates
group: TRACK B — AI foundations, LLMs, RAG, agents & evals
order: 95
---
# Shadow mode, canary, phased rollout with quality gates

> B7. Evals, quality and observability [P0/L2–L3 — highest leverage]

## Definition

Shadow mode runs a candidate system on live traffic without showing its outputs to users, comparing them against production. Canary release exposes the candidate to a small slice of real users. Phased rollout increases exposure in steps — 1%, 5%, 25%, 100% — with quality gates at each step that must pass before proceeding, and automatic rollback triggers if they fail. Together they form the standard path from offline eval confidence to full production, buying real-world evidence while bounding blast radius.

## Intuition

Offline evals approximate users; rollout stages interrogate reality at increasing stakes. Shadow mode asks "would the new system have answered real requests better" with zero user risk. Canary asks "do real users succeed with it" with small risk. Each phase is an experiment with pre-registered success criteria, not a victory lap — the discipline is deciding the gates and rollback triggers before enthusiasm and sunk cost make stopping politically impossible.

## How it works / Formal theory

Shadow mode duplicates production inputs to the candidate, logs outputs, and scores them — judge comparisons against production answers, gate checks, latency and cost measurement — without user impact. It validates behaviour on the true distribution, including inputs no eval set imagined. Costs are real (double inference) and side effects must be disabled: a shadow agent must never send the email or issue the refund it drafts.

Canary and phased rollout route a controlled fraction of users or requests to the candidate, ideally randomised with consistent assignment per user. Gates combine quality signals (task success, acceptance/edit rates, escalation, judge scores on sampled traffic), safety signals (gate violations, complaints), and operational signals (latency p95, error rate, cost per request). Each phase has a minimum sample size and observation window — including time-of-day and weekly cycles where relevant — before promotion.

```text
phase promotion requires, over window W with n >= n_min:
  primary metric >= baseline - tolerance   (or >= target improvement)
  guardrails within bounds (safety, escalation, latency, cost)
  no sev-1 incidents attributable to candidate
rollback triggers (automatic): gate violation rate > x | error rate > y | cost velocity > z
```

Statistical honesty matters: a 1% canary of a low-traffic feature may need days to detect meaningful differences, and rare harms will not appear at all — which is why offline gate cases and shadow evaluation precede canary rather than being replaced by it. Feature flags decouple deployment from exposure, enabling instant rollback without redeploy.

## Diagram

```text
+------------------------+
| Candidate version      |
+------------------------+
             |
             v
+------------------------+
| Shadow on live inputs  |
+------------------------+
             |
             v
+------------------------+
| Canary small % traffic |
+------------------------+
             |
             v
+------------------------+
| Quality gates pass?    |
+------------------------+
             |
             v
+------------------------+
| Ramp up or roll back   |
+------------------------+
```

## Worked example

Hypothetical: replacing a support assistant's model. Two weeks shadow: candidate answers judged better on 54% of sampled comparisons, gate violations equal, latency +15%, cost −20%. Canary at 2% for three days: resolution rate statistically indistinguishable, escalation +0.4 points (within tolerance), no safety incidents. Phase to 10%, then 50%, each with a 48-hour gate window; at 50%, a slice analysis shows one language's acceptance down 5 points — rollout holds at 50% while a prompt fix is shadow-tested, then completes. Total elapsed: five weeks. The counterfactual big-bang launch would have shipped the language regression to everyone and attributed the complaint spike slowly and ambiguously.

## Comparisons & trade-offs

| Stage | User risk | Evidence quality | Cost / limits |
|---|---|---|---|
| Offline evals | None | Approximated distribution | Misses real-input surprises |
| Shadow mode | None | Real inputs, judged outputs | Double inference; no user reaction data |
| Canary (1–5%) | Small | Real users, small sample | Rare harms invisible; slow for low traffic |
| Phased rollout | Growing, gated | Increasing power per phase | Operational complexity, flag management |
| Big-bang launch | Total | Fast, confounded | Blast radius = everyone; attribution muddy |

## Failure modes & traps

- Shadow side effects: candidate agent actually executing actions. Disable writes; sandbox tools; audit shadow logs for attempted side effects.
- Gates defined after seeing data: thresholds negotiated to fit results. Pre-register promotion and rollback criteria.
- Canary sample too small or too short: declaring victory on noise, missing weekly patterns. Minimum n and window per phase.
- Non-random assignment: canary users are employees or power users; results do not generalise. Randomise, or interpret accordingly.
- Rollback that requires a deploy: if reverting takes an hour of engineering, it is not a trigger, it is a hope. Feature-flag instant rollback, tested.
- Slice blindness at each phase: overall metrics pass while a segment degrades. Gate on key slices, not only totals.

## Interview follow-ups

**Q1. What does shadow mode prove that offline evals cannot?** Behaviour on the true input distribution — real phrasing, real edge cases — with zero user risk, plus true latency/cost under load.

**Q2. How do you size a canary?** From traffic volume, effect size worth detecting, and risk: enough users and time for the primary metric, accepting rare harms need offline gates instead.

**Q3. What gates each phase?** Pre-registered quality, safety, and operational thresholds with minimum sample and window; automatic rollback triggers for severe breaches.

**Q4. Why not skip straight to 100% after strong offline results?** Offline sets approximate users; distribution surprises, segment regressions, and operational issues appear only live — phased rollout bounds their blast radius.

**Q5. How do you handle a mid-rollout slice regression?** Hold or roll back exposure, fix and shadow-test the correction, then resume phases; the flag makes this a config change, not an incident.

## Deep dive — derivations, edge cases and decision rules

Rollout design is sequential hypothesis testing with asymmetric costs: shipping a regression to everyone is expensive, but so is delaying a genuine improvement while gathering certainty nobody needs. The sample size for comparing a binary success rate between candidate and control, per arm, at two-sided $\alpha=0.05$ and 80% power is

$$n \approx \frac{(1.96+0.84)^2\,[p_1(1-p_1)+p_2(1-p_2)]}{(p_1-p_2)^2}.$$

At a baseline success rate of 80%, detecting a 2-point drop to 78% requires about $7.84(0.160+0.172)/0.0004\approx 6{,}500$ users per arm; detecting a 5-point drop needs only about 1,100 per arm. This arithmetic, run before choosing canary percentages, is what separates a designed rollout from theatre: a 1% canary on a feature with 20,000 daily users yields 200 candidate users a day, so a 2-point regression needs over a month to confirm statistically — during which the honest options are accepting a wider tolerance band, using shadow-mode judge comparisons on far larger samples, or gating on more sensitive leading indicators such as edit rate. Repeated peeking compounds the problem: checking a nominal $p<0.05$ gate daily for two weeks inflates the false-alarm rate several-fold, so either pre-commit to fixed decision windows or use alpha-spending / always-valid sequential tests that price in continuous monitoring.

**Hypothetical sensitivity analysis.** A support assistant serving 100,000 sessions a day shadows a candidate for a week: judge comparison on 20,000 sampled pairs shows the candidate preferred 54% of the time, a standard error near 0.35 points, so the preference is real but says nothing about user behaviour. Canary at 2% gives 2,000 candidate sessions daily; escalation baseline is 18%, and the pre-registered guardrail is escalation no worse than +1.5 points. After two days ($n=4{,}000$ per arm roughly, counting control subsample), the standard error on the escalation difference is about $\sqrt{2(0.18)(0.82)/4000}\approx 0.86$ points, so the guardrail can just barely be adjudicated; a +0.4 observed difference is consistent with both safety and a true +1.2 harm. Promoting to 10% for 48 hours shrinks the error to roughly 0.4 points and makes the same guardrail meaningful. The sensitivity lesson: phase durations should be set by the guardrail metric's variance, not by calendar habit, and rare harms — a 1-in-10,000 safety failure — will never be canary-detectable, which is why offline gate cases and shadow checks carry that risk instead.

Edge cases: shadow traffic doubles inference cost and can distort latency measurements if it shares capacity with production; shadow agents must run with write tools disabled and credentials scoped read-only, verified by attempting a side effect in staging. Consistent assignment matters — randomising per request rather than per user contaminates metrics when users see both versions and learn to game the better one. Novelty and weekday effects mean a canary launched Monday morning compares against a different user mix than the weekend baseline; concurrent control arms, not historical baselines, are the valid comparator. Rollback triggers on cost velocity deserve the same pre-registration as quality: a candidate that loops tool calls can burn budget faster than quality dashboards refresh.

Decision rules: pre-register primary metric, guardrails, minimum $n$ and window per phase, and automatic rollback thresholds before exposure begins; size phases from the power formula so each phase can actually adjudicate its guardrails; hold or roll back on slice regressions even when totals pass, since totals dilute segment harm; require instant flag-based rollback tested in production-like conditions, with a named owner empowered to trigger it without a meeting; and treat shadow disagreement hotspots — intents where candidate and production diverge most — as mandatory human-review queues before canary starts.

### Sources

- Google SRE Workbook, *Canary Releases* — https://sre.google/workbook/canary-releases/
- Argo Project, *Argo Rollouts documentation* — https://argoproj.github.io/argo-rollouts/

## Cheat sheet

- Shadow (no user impact) → canary (small %) → phased gates to 100%.
- Pre-register promotion criteria and automatic rollback triggers.
- Disable side effects in shadow; sandbox candidate tools.
- Minimum sample + observation window per phase; random assignment.
- Gate on slices and guardrails, not only headline metric.
- Feature-flag rollback: instant, tested, no deploy required.
