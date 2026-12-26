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

## Cheat sheet

- Shadow (no user impact) → canary (small %) → phased gates to 100%.
- Pre-register promotion criteria and automatic rollback triggers.
- Disable side effects in shadow; sandbox candidate tools.
- Minimum sample + observation window per phase; random assignment.
- Gate on slices and guardrails, not only headline metric.
- Feature-flag rollback: instant, tested, no deploy required.
