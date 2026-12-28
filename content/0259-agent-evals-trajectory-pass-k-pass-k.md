---
title: Agent evals: trajectory, Pass@k & Pass^k
group: Latest — Dec 2026 update
order: 259
---
# Agent evals: trajectory, Pass@k & Pass^k

> L5. Evals, observability & LLMOps (2026)

## Definition

Agent evaluation measures multi-step task performance: end-state success (did the world end up correct), trajectory quality (were the steps sensible, safe, efficient), tool and argument correctness, plan adherence, and reliability across repeated runs — captured by Pass@k (at least one success in k attempts) and Pass^k (success on all k attempts, the consistency metric popularised by tau-bench). Cost and latency per task complete the picture, because an agent that succeeds at 50× the budget has not succeeded commercially.

## Intuition

Single-turn evals ask "was the answer good?" Agent evals ask "did it finish the job, safely, repeatedly, at sane cost?" An agent succeeding 70% of runs sounds decent until you realise a customer-facing workflow failing 30% of the time is a support ticket generator. Pass@k flatters (best-of-k, relevant when a human or verifier picks the winner); Pass^k tells the production truth (every run must work). The gap between them measures variance, and variance is what users experience as unreliability.

## How it works / Formal theory

Task design: environments with checkable end states — database assertions, file diffs, test suites, API state — plus constraints (budget, forbidden actions, approval requirements). Deterministic state checks beat LLM judges wherever possible; judges assess trajectory qualities state cannot capture (reasoning soundness, unnecessary steps, risky detours). Trajectory metrics: steps to completion, tool-call precision/recall vs a reference set, argument error rate, loop/retry counts, policy violations en route even when the end state is right.

```
Pass@k  = 1 - C(n-c, k)/C(n, k)   # c successes in n runs; >=1 success in k tries
Pass^k  = (c/n)^k                  # all k attempts succeed (independence approx.)
example: p=0.7 per run -> Pass@4 = 1-0.3^4 = 0.992 ; Pass^4 = 0.7^4 = 0.24
```

That example is the whole lesson: same agent, 99% by one metric, 24% by the other. Report per-task success rates over repeated runs (5–10 for key tasks), aggregate Pass^k for reliability, and cost/latency distributions (median and p95, since runaway runs hide in means). Environments must reset cleanly between runs and mirror production tools/permissions, or evals measure a sandbox that production never resembles. tau-bench-style domains (retail, airline) pair user simulators with database-state checks; SWE-bench pairs repo tasks with test suites — both patterns generalise: simulated counterparties plus deterministic verification.

Failure taxonomy per run: planning error, tool selection, argument error, environment/tool failure, premature stop, false-green claim, budget exhaustion, policy violation. Pareto the taxonomy; agent improvements come from fixing the dominant class, not from generic model upgrades.

## Diagram

```text
  agent evals:
  task x n runs --> outcome success + trajectory quality
  Pass@k = 1 - C(n-c,k)/C(n,k)   >=1 success in k (best-of-k)
  Pass^k = (c/n)^k               all k succeed (reliability)
  p=0.7: Pass@4 = 0.992 but Pass^4 = 0.24 -- report both,
  plus cost/latency per task and policy violations en route
```

## Worked example

Hypothetical: order-management agent, 60 tasks (modify, cancel, refund with policy constraints), 8 runs each. Headline Pass@1 = 0.71. Pass^4 = 0.31 — one in three customers would hit a failure within four interactions. Trajectory analysis: 22% of failures are policy violations en route (refund issued before identity verification, end state sometimes still "correct"), 18% argument errors on order ids, 15% premature stops claiming completion. Fixes: verification gate in the harness (tool unavailable until identity check passes), order-id validation with lookup-before-act, end-state self-check required before claiming done. Re-eval: Pass@1 = 0.86, Pass^4 = 0.62, policy violations near zero, median cost/task down 12% from fewer retries. The Pass^k framing justified harness work that Pass@1 alone would have deprioritised.

## Comparisons & trade-offs

| Metric | Question answered | Use when | Blind spot |
|---|---|---|---|
| Pass@1 | Typical single-run success | Baseline tracking | Hides variance |
| Pass@k | Best-of-k potential | Verifier/human selects winner | Flatters production reliability |
| Pass^k | Consistency across runs | Customer-facing automation | Needs many runs, costlier evals |
| End-state checks | Job actually done | Always, where checkable | Path safety invisible |
| Trajectory judging | Steps sensible/safe/efficient | Policy, efficiency, debugging | Judge calibration |
| Tool/argument accuracy | Where calls go wrong | ACI and prompt fixes | Good calls, bad plan possible |
| Cost/latency per success | Commercial viability | Release decisions | Cheap failures look efficient |

## Failure modes & traps

- Reporting Pass@k for a production agent with no verifier selecting among attempts; users get Pass^1 variance.
- Judging success from the transcript's claims instead of environment state; false green passes eval.
- Eval environments easier than production: cleaner data, forgiving tools, no permissions. Mirror production constraints.
- Single run per task: noise dressed as measurement. Repeat key tasks and report rates with counts.
- Ignoring trajectory violations when end state is correct; the refund-before-verification that "worked" is a compliance incident.
- Cost-blind evals: success bought with 200 tool calls. Track cost per successful task as a release metric.

## Interview follow-ups

**Q1. Pass@k vs Pass^k — which for production?** Pass^k (all attempts succeed) measures consistency users experience; Pass@k matters only when a verifier or human picks among attempts. Report both, decide on Pass^k.

**Q2. How do you verify agent success?** Deterministic end-state checks (DB, files, tests) wherever possible; calibrated judges for trajectory quality; never the agent's own claim.

**Q3. Why evaluate trajectories if end state is right?** Policy violations, inefficiency, and near-misses en route predict production incidents that end-state checks miss.

**Q4. How many runs per task?** Enough to estimate consistency — 5–10 for key tasks; budget eval cost against decision value, and track trends across versions.

**Q5. Agent evals are expensive. Cost control?** Tiered suites (smoke subset per commit, full suite nightly), cheaper models for user simulation, cached environments, and cost-per-success as a tracked metric.

## Deep dive — derivations, edge cases and decision rules

### Independence is the hidden assumption

Pass@k and Pass^k look like two views of one success probability, but both derivations lean on repeated attempts being independent draws with stable per-run probability $p$. Under that model, the chance of at least one success in $k$ tries is one minus the chance that every attempt fails, while the chance that all $k$ succeed is a simple power. Real agents violate independence in instructive ways: the same ambiguous instruction, broken tool, or poisoned record can doom every retry, while caching or environment state left by attempt one can make attempt two artificially easier.

$$
\mathrm{Pass@}k=1-(1-p)^k, \qquad \mathrm{Pass}^{k}=p^k, \qquad E[\mathrm{attempts\ to\ first\ success}]=\frac{1}{p}
$$

The geometric expectation matters commercially. If each run costs $c$ and retries continue until success, expected spend per resolved task approaches $c/p$ before human escalation, assuming failures are detected reliably. Undetected false success breaks that formula completely, because the loop stops on a wrong state. Trajectory scoring adds path constraints that end-state checks cannot express: an agent may reach the right database state after reading records it had no authorisation to see. Conversely, a cautious agent that asks a clarifying question may be marked incomplete by a rigid harness although that behaviour is preferable with real users. Evaluation design therefore has to state whether clarification, abstention, and partial completion count as success, failure, or a separate outcome class.

### A second, quantified scenario

Take a hypothetical travel-rebooking agent with per-run success $p=0.82$ on a fixed task family. Best-of-six performance is $1-0.18^6\approx0.99997$, which sounds production-ready. Consistency over six consecutive customers is only $0.82^6\approx0.304$, meaning at least one failure is likely within a short sequence. Expected attempts to first success are $1/0.82\approx1.22$; at $0.42$ dollars per attempt, expected model and tool spend is about $0.51$ dollars per eventual success if verification is trustworthy. Sensitivity near the top end is steep. Raising $p$ from $0.82$ to $0.90$ lifts Pass$^6$ from $0.304$ to $0.531$, and reaching $p=0.95$ lifts it further to $0.735$. Those gains dwarf what best-of-k reporting reveals, because Pass@6 was already saturated. If failures are perfectly correlated by task, however, $p^k$ understates consistency for easy tasks and overstates rescue-by-retry for hard ones; per-task success histograms expose that mixture better than one pooled rate.

### Edge cases in environments and scoring

A reset that restores database rows but not caches, queues, feature flags, or third-party sandboxes lets runs contaminate one another. User simulators can be too cooperative, volunteering identifiers that real customers would not know, or too adversarial in ways that measure simulator quirks. Tool latency and rate limits are often removed in evaluation, hiding timeout-driven loops. Rewarding fewer steps can punish necessary verification, while rewarding thoroughness can teach redundant tool calls. Partial credit needs care: refunding the right amount to the wrong account is not 50% success. Long-horizon tasks also suffer compounding argument errors, where an early wrong entity selection makes every later step internally consistent and externally wrong. Finally, deterministic checks can be gamed when the agent learns to edit the checked field without performing the underlying business action.

### Rules for interpreting repeated runs

- If no verifier or human selects among attempts in production, then gate releases on Pass$^k$ for a $k$ matching a realistic customer sequence, not on Pass@k.
- If pooled $p$ rises but the share of tasks with zero successes in eight runs stays flat, then investigate hard-task blockers rather than celebrating the average.
- If policy violations occur in over $1\%$ of trajectories, then block deployment regardless of end-state success until harness constraints prevent the violation.
- If retry cost per verified success, $c/p$, exceeds the human-handling cost, then restrict autonomy to higher-$p$ task slices or add cheaper verification.
- If run outcomes cluster by task rather than varying within task, then report per-task rates and treat independence-based Pass^k as an approximation, not a promise.

### Sources

- [$\tau$-bench: A Benchmark for Tool-Agent-User Interaction in Real-World Domains](https://arxiv.org/abs/2406.12045)
- [SWE-bench: Can Language Models Resolve Real-World GitHub Issues?](https://arxiv.org/abs/2310.06770)

## Cheat sheet

- p=0.7: Pass@4 ≈ 0.99, Pass^4 ≈ 0.24 — report consistency, not best-of.
- Verify end state deterministically; judge trajectories for safety/efficiency.
- Failure taxonomy Pareto drives fixes: planning, tools, arguments, false green, policy.
- Repeat runs, mirror production permissions, track cost/latency per success.
- Policy violations en route count as failures even when the outcome looks right.
