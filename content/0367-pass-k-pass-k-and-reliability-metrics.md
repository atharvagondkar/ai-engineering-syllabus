---
title: Pass@k, Pass^k and reliability metrics
group: Latest — Dec 2026 update
order: 367
---
# Pass@k, Pass^k and reliability metrics

## Definition

Pass@k and Pass^k summarise repeated-run behaviour of stochastic systems, especially agents. **Pass@k** is the probability that at least one of k attempts succeeds — a capability measure, relevant when retries or best-of-k selection are available. **Pass^k** (pass-hat-k, popularised by τ-bench) is the probability that all k attempts succeed — a reliability measure, relevant when the system must work every time for every user. With per-attempt success probability p (independent runs), pass@k = 1 − (1−p)^k and pass^k = p^k; in practice both are estimated from n repeated runs per task. Companion metrics: cost per successful task, steps/tokens per success, and success-rate variance across tasks and slices.

## Intuition

A demo that works once proves capability exists somewhere in the distribution; a product needs the distribution's mass concentrated on success. An agent with p=0.8 per attempt looks impressive in a highlight reel, passes at least once in 4 tries 99.8% of the time, yet fails one in five real users and succeeds four times running only 41% of the time. Pass@k answers "can it ever do this, given retries/selection?" Pass^k answers "can we trust it unattended?" Confusing the two is how impressive benchmarks become disappointing deployments.

## How it works / Formal theory

Estimation: run each task n times (n ≥ k), count successes c. Unbiased estimators from code-generation evaluation (HumanEval) generalise:

```
pass@k  = 1 - C(n-c, k) / C(n, k)     (prob. >=1 success in k draws)
pass^k  = C(c, k) / C(n, k)           (prob. all k draws succeed)
p=0.8: pass@4 = 0.998, pass^4 = 0.410
p=0.95: pass@4 ≈ 1.000, pass^4 = 0.815
```

Independence caveats: runs share the task, prompt and often failure causes, so p^k is optimistic if failures are systematic (same wrong tool choice every time) and pessimistic if retries use feedback. Report per-task success distributions, not only means: a system at 80% average could be uniformly 0.8 or 80% of tasks at 1.0 and 20% at 0.0 — different products, different fixes. Reliability engineering levers: self-verification and retry-with-feedback (converts pass@k into effective reliability if verification is trustworthy), constrained action spaces, deterministic guardrails for critical steps, and escalation to humans on low-confidence runs. Cost per successful task = total spend / successes, including failed attempts and verification.

## Diagram

```text
+--------------------------------------------------------------------+
| Pass@k, Pass^k and reliability metrics                             |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 1. Pass@k = at least one success (capability)                      |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 2. p=0.8 -> pass@40.998 but pass^4=0.41                            |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 3. Report per-task success distribution and slices, not only means |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 4. Verification + retry + escalation converts capability into      |
| reliability - price it via cost per success                        |
+--------------------------------------------------------------------+
```


## Worked example (hypothetical)

Hypothetical: invoice-processing agent, 60 tasks × 8 runs. Mean success p = 0.83. Pass@4 = 0.99, pass^4 = 0.52. Per-task distribution: 41 tasks always succeed, 12 succeed ~half the time (ambiguous vendor names), 7 never succeed (missing tool capability). Launch analysis: unattended automation would mishandle ~17% of invoices — unacceptable for payments. With a verifier that flags low-confidence extractions for human review (flagging 15% of volume, catching 85% of errors), effective error rate falls below 3% at acceptable review cost. Roadmap from the distribution: fix the 7 impossible tasks (capability), disambiguate vendor matching (variance), keep verification until pass^4 on the full suite exceeds the agreed threshold, say 0.9.

Reliability metrics also interact with system design choices that change the meaning of an attempt. Retries with feedback, self-verification, plan revision and human escalation all convert single-attempt success probability into higher effective reliability, at cost and latency. Reporting should therefore separate raw model/agent reliability (pass^k without assistance) from system reliability (with verification and escalation), because conflating them hides where robustness comes from and what it costs. Escalation rate belongs beside success rate: a system that succeeds 99% of the time by escalating 40% of tasks to humans has different economics from one succeeding 95% unattended. For capacity planning, translate reliability into operational load — expected failures per day at forecast volume, review queue size, on-call burden — since a pass^k figure only becomes a launch argument when expressed in the units the organisation must staff and fund.

## Comparisons & trade-offs

| Metric | Question | Favours | Misleads when |
|---|---|---|---|
| Mean success p | Average attempt quality | — | Hides per-task distribution |
| Pass@k | Capability with retries/selection | High-variance systems | No retry/selection exists in product |
| Pass^k | Unattended reliability | Consistent systems | Retries with verification exist |
| Cost per success | Economic viability | Cheap adequate systems | Quality differences unpriced |

## Failure modes & traps

- **Benchmark pass@k, product pass^1:** quoting best-of-k numbers for a single-shot deployment. Match the metric to the actual retry/selection architecture.
- **Correlated failures:** identical systematic errors across runs make p^k arithmetic wrong; inspect whether failures repeat identically.
- **Verifier-free retry:** retrying until "success" without trustworthy verification selects for confident wrong answers.
- **Small-n theatre:** pass^4 estimated from 4 runs per task is extremely noisy; use n comfortably larger than k and report intervals.
- **Slice blindness:** reliability on easy tasks masks unreliability on high-value ones; report pass^k by slice and risk tier.

## Interview follow-ups

**Q: Which metric gates launch?** A: The one matching deployment: pass^1/pass^k for unattended, effective success after verification+retry for assisted systems, pass@k only where selection among attempts is real (e.g. code with tests).

**Q: How do you raise pass^k?** A: Reduce variance sources: constrain action space, add deterministic checks at critical steps, improve tool descriptions, self-verification with escalation, and fix systematic failure clusters rather than sampling more.

**Q: p=0.9 — good enough?** A: Depends on volume and harm: 10% failure on 10k daily tasks is 1,000 failures/day. Convert to expected failures, cost per failure, and review capacity before deciding.

**Q: How many repeats for credible estimates?** A: Enough that confidence intervals on pass^k are narrower than decision-relevant differences; typically n=8–20 per task for agent suites, fewer tasks with more repeats if reliability is the question.

## Cheat sheet

- Pass@k = at least one success (capability); pass^k = all succeed (reliability).
- p=0.8 → pass@4≈0.998 but pass^4=0.41. Demos show the first, users live the second.
- Report per-task success distribution and slices, not only means.
- Verification + retry + escalation converts capability into reliability — price it via cost per success.
- Match metric to deployment architecture; beware correlated failures.
