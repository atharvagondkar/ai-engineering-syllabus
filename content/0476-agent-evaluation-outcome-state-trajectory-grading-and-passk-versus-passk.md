---
title: "Agent evaluation: outcome state, trajectory grading and pass@k versus pass^k"
group: TRACK B — AI foundations, LLMs, RAG, agents & evals
order: 476
---
# Agent evaluation: outcome state, trajectory grading and pass@k versus pass^k

> B7. Evals, quality and observability [P0/L2–L3 — highest leverage]

## Definition

Evaluating an agent differs from evaluating a single model response because the agent acts over multiple steps in an environment: calling tools, reading results, recovering from errors, and changing state. Sound agent evaluation therefore grades three things separately. Outcome grading checks the final environment state — was the refund issued, the ticket updated, the file correctly modified — rather than trusting the agent's own claim of success. Trajectory grading examines the path: tool selection, argument correctness, efficiency, recovery behaviour, and safety or permission conformance along the way. Reliability grading repeats each task across independent trials and summarises consistency with pass@k (succeeds at least once in k tries, a capability measure) versus pass^k (succeeds on all k tries, a dependability measure). Tasks run in a sandbox with resettable state, include adversarial and should-not-act cases, and report cost and latency per successful task, not per attempt.

## Intuition

An agent that says "done" while the database disagrees is the canonical agent failure, so the environment, not the transcript, is the ground truth. Yet outcome alone is not enough: an agent can reach the right state by deleting and recreating records, leaking data through an unnecessary tool call, or burning fifty calls where three suffice — behaviour you must catch before production does. And a single successful demo run proves almost nothing about a stochastic system; users experience the distribution of runs, so evaluation must sample that distribution and price reliability honestly.

## Formal framework

Define a task by initial state $s_0$, goal predicate $G(s)$ over final state, and constraints on the trajectory $\tau = (a_1, o_1, \dots, a_T, o_T)$ of actions and observations. Outcome success is $\mathbb{1}[G(s_T)]$, verified programmatically where possible, by model grader where judgement is required, and by humans for calibration samples. Trajectory scores decompose: tool-selection accuracy, argument validity, redundant-call rate, recovery success after tool errors, and constraint violations (forbidden tools, permission breaches, data exfiltration attempts), each reported separately because they imply different fixes. With per-trial success probability $p$ estimated from repeated runs, and assuming approximate independence across trials:

$$\text{pass@}k = 1-(1-p)^k, \qquad \text{pass}^k = p^k$$

pass@k rises with k and suits capability probing or best-of-k generation with a verifier; pass^k falls with k and suits user-facing dependability, where every interaction must work. Estimate $p$ per task from $n$ trials and aggregate with confidence intervals; tasks are not interchangeable, so also report the distribution — the share of tasks with $p \geq 0.9$, the worst decile, and failure clusters. Efficiency enters as cost per success, $E[\text{cost}]/p$, and latency percentiles over successful trials. Capability suites (stretch tasks, may score low) and regression suites (promised behaviour, must stay green) are kept separate, and two-sided tests verify both that the agent acts when it should and refrains when it should not.

## Diagram

```text
 task spec: initial state s0, goal predicate G, constraints
                        |
                        v
 sandbox (reset per trial) -> agent run -> trajectory tau
                        |                      |
                        v                      v
              final state s_T          step/trajectory grading
              outcome = G(s_T)         tools, args, recovery,
                        |              safety, efficiency
                        +------+-------+
                               |
                    repeat n trials per task
                               |
              pass@k (capability) | pass^k (dependability)
              cost & latency per successful task
                               |
              read failed transcripts weekly; add to suite
```

## Worked example (hypothetical)

Hypothetical: a customer-operations agent is evaluated on 60 sandbox tasks, 8 trials each. Mean per-trial success is $p = 0.86$, so pass@4 $= 1-0.14^4 \approx 0.9996$ looks superb in a demo deck, while pass^4 $= 0.86^4 \approx 0.55$ tells operations that a customer running four tasks sees at least one failure nearly half the time. Trajectory grading explains the gap: tool selection is 96% correct, but recovery after a tool timeout succeeds only 40% of the time, and 3% of trajectories call a write tool before a required confirmation step — an outcome-invisible safety violation. Cost per attempt averages $0.42, so cost per success is about $0.49, rising to $1.30 on the hardest decile where retry loops dominate. Fixes target timeout recovery and a confirmation guardrail; the regression suite then requires pass^4 $\geq 0.8$ on core tasks before release, a bar the original 86% headline would never have imposed.

## Comparisons & trade-offs

| Grading layer | Catches | Misses | Typical grader |
|---|---|---|---|
| Outcome state | False success claims, incomplete work | Dangerous or wasteful paths | Code checks on state |
| Trajectory | Wrong tools, loops, unsafe steps | Whether goal truly met | Code + model rubric |
| pass@k | Capability ceiling, best-of-k value | User-experienced reliability | Repeated trials |
| pass^k | Dependability across interactions | Rare-but-possible success | Repeated trials |
| Cost per success | Economic viability | Quality differences | Instrumentation |
| Human transcript review | Novel failure modes | Scale | Sampled, weekly |

## Failure modes & traps

- **Grading the agent's self-report**: transcripts claim success the environment contradicts; always verify state.
- **Single-trial demos**: one lucky run hides variance; reliability claims need repeated trials.
- **Outcome-only grading**: right answer via forbidden tool, data leak, or destructive shortcut passes unnoticed.
- **Path overfitting**: rigid trajectory matching penalises valid alternative routes; grade constraints and quality, not one golden path.
- **Unresettable or leaky sandbox**: state bleeding between trials inflates or corrupts success estimates.
- **Only should-act tests**: agents that never refuse look capable; include should-not-act and adversarial tasks.
- **Ignoring cost per success**: a reliable agent that retries expensively may be undeployable.

## Interview follow-ups

**Q1. How do you evaluate an agent versus a single response?** Sandbox tasks with reset, outcome-state verification, trajectory grading, repeated trials for pass@k/pass^k, cost per success.

**Q2. pass@k or pass^k for a consumer product?** pass^k: users need every interaction to work; pass@k suits capability research or verifier-backed best-of-k.

**Q3. Outcome correct, trajectory unsafe. Pass or fail?** Fail the trajectory constraint separately; safety violations gate independently of outcome success.

**Q4. How many trials per task?** Enough to bound $p$ usefully for your gate — tens for core regression tasks, fewer for broad capability scans, with intervals reported.

**Q5. Capability vs regression suites?** Capability probes stretch behaviour and may be red; regression protects promised behaviour and must stay green; never merge the two signals.

Grading infrastructure choices shape what you can claim. Programmatic outcome checks are cheapest and least disputable, so design tasks whose goals are state predicates wherever possible; reserve model graders for trajectory quality and open-ended outcomes, calibrated against human transcript labels; reserve humans for novel failure discovery and grader calibration. Log full trajectories with tool arguments and observations, version the task suite like code, and treat every production incident as a candidate task, so the suite grows exactly where reality has already hurt you.

## Mastery check

An agent succeeds with $p=0.9$ per trial. Compute pass@3 and pass^3, state which you would quote to a product manager launching to consumers, and design the sandbox, outcome checks, and two trajectory constraints for a travel-booking agent.

## Sources

- Amit Shekhar — https://www.linkedin.com/posts/amit-shekhar-iitbhu_ai-aiagents-aiengineering-activity-7535307596119949312-HdCr
- Jean Malaquias — https://www.linkedin.com/posts/jeanmalaquias_aiengineering-aiagents-activity-7537889101598093313-LN3A
- Primary: Anthropic, demystifying evals for AI agents; Yao et al., tau-bench (pass^k); Chen et al., HumanEval (pass@k); OpenAI trace grading.
