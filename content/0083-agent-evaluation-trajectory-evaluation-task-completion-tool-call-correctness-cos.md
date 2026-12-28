---
title: Agent evaluation (trajectory evaluation, task completion, tool-call correctness, cost/time per task)
group: TRACK B — AI foundations, LLMs, RAG, agents & evals
order: 83
---
# Agent evaluation (trajectory evaluation, task completion, tool-call correctness, cost/time per task)

> B6. Agents and agentic workflows [P0/L2, P1/L3]

## Definition

Agent evaluation measures whether an agent accomplishes tasks in an environment, and at what cost, risk, and reliability. Unlike single-response evals, the unit of analysis is the trajectory: the sequence of observations, reasoning, tool calls, and state changes from goal to termination. Core metrics are task completion (did the world reach the goal state), tool-call correctness (right tool, right arguments, right time), trajectory quality (efficient, safe path), and cost/time per task — reported together, because any one alone can be gamed.

## Intuition

Grading an agent by its final message is like grading a courier by their cheerful "delivered!" rather than checking the parcel. The environment holds the truth: database rows, files, sent messages, balances. Trajectory evaluation adds the second question — even if it arrived, did it take a safe, sane route, or did it delete three things and luck into success? Both matter: outcomes for users, trajectories for trust and cost.

## How it works / Formal theory

Build a task suite in a sandboxed replica of the environment: seeded state, a goal stated as checkable postconditions, and a verifier that inspects final state programmatically wherever possible. Run each task multiple times — agents are stochastic, so report pass rates, not single runs. A common summary is pass@k (at least one success in k tries, measures capability) versus pass^k (all k succeed, measures reliability); production cares about the latter.

```text
completion_rate = tasks reaching goal state / tasks attempted
tool_precision  = correct tool calls / total tool calls
cost_per_success = total spend (incl. failures) / successful tasks
reliability     = pass^k = all k repeated runs succeed (if runs were independent with pass rate p, this would be p^k; report the empirical rate)
efficiency      = steps vs reference solution; excess steps = waste + risk
```

Trajectory scoring layers on top: step-level labels (useful, redundant, harmful), tool-call argument accuracy, recovery behaviour after errors, and policy violations (called a forbidden tool, skipped approval). LLM judges can score trajectory quality at scale but must be calibrated against human labels and anchored to state checks; deterministic verifiers remain ground truth for outcomes.

Suite design mirrors golden-dataset discipline: representative tasks from real usage, edge cases (missing data, ambiguous goals, tool failures injected deliberately), and adversarial tasks (injected instructions in tool outputs). Injecting faults — tool timeouts, malformed results, changed state mid-task — tests recovery, which happy-path suites never touch. Version the environment and tasks; when the suite changes, scores are not comparable across versions.

## Diagram

```text
+-------------------------------+
| Eval tasks                    |
+-------------------------------+
                |
                v
+-------------------------------+
| Run agent, record trajectory  |
+-------------------------------+
                |
                v
+-------------------------------+
| Score completion + tool calls |
+-------------------------------+
                |
                v
+-------------------------------+
| Cost/time per success         |
+-------------------------------+
                |
                v
+-------------------------------+
| Failure clusters              |
+-------------------------------+
```

## Worked example

Hypothetical: a procurement agent evaluated on 120 tasks, 5 runs each. Completion is 78% per run; pass^5 (all five succeed) is only 44%, revealing variance a single run hides. Tool precision is 93%, but argument errors concentrate in one tool: supplier-id confusion between similarly named vendors. Median cost per task is $0.61, yet cost per success including failures and retries is $0.94. Trajectory review shows successful runs average 14 steps versus a 9-step reference; the excess is redundant re-reads. Fixes follow directly: disambiguate supplier selection with a confirmation step, cache reads, and re-run — hypothetical completion 86%, pass^5 61%, cost per success $0.71. Each metric pointed at a different fix; completion alone would have hidden all three.

## Comparisons & trade-offs

| Evaluation style | Measures | Strength | Blind spot |
|---|---|---|---|
| Final-state verifier | Outcome truth | Objective, automatable | Unsafe path to right answer |
| Trajectory rubric / judge | Path quality, safety | Catches near-misses, waste | Judge bias, calibration cost |
| Tool-call scoring | Step correctness | Pinpoints failing tools | Correct steps, wrong overall plan |
| Human task review | Judgement, nuance | Gold standard | Slow, expensive, inconsistent |
| Online metrics | Real-world value | True distribution | Slow signal, attribution noise |

## Failure modes & traps

- Transcript grading: scoring the agent's narration instead of environment state. Agents narrate success they did not achieve.
- Single-run reporting: one lucky pass presented as reliability. Repeat runs; report pass^k and variance.
- Happy-path suites: no tool failures, no ambiguity, no injection. Production is mostly the other kind.
- Cost measured per call or per attempt: failures and retries are where spend hides. Cost per successful task is the honest unit.
- Suite leakage into training/prompts: tuning until the suite passes while real tasks stagnate. Hold out tasks; refresh from production failures.
- Unsafe success counted as success: goal reached via forbidden action. Policy violations should fail the task regardless of outcome.

## Interview follow-ups

**Q1. How is agent eval different from LLM eval?** The unit is a trajectory in a stateful environment; outcome is verified in world state, path quality and cost matter, and stochasticity demands repeated runs.

**Q2. pass@k or pass^k — which do you report?** pass@k for capability ceilings during development; pass^k for production reliability, since users experience every run, not the best of five.

**Q3. How do you score tool-call correctness?** Right tool, valid schema, semantically correct arguments, appropriate timing, and no redundant or forbidden calls — precision/recall per tool to find weak spots.

**Q4. How do you test recovery?** Fault injection: timeouts, malformed tool results, mid-task state changes, injected instructions; measure recovery rate and safe-escalation rate.

**Q5. What is cost per task, honestly?** Total spend including failed attempts, retries, judge calls, and human escalation time, divided by successful tasks.

## Deep dive — derivations, edge cases and decision rules

### pass@k, pass^k, and what each estimator actually estimates

Run a task $n$ times and observe $c$ successes. The unbiased estimator of pass@k — the probability that at least one of $k$ fresh trials succeeds — counts the $k$-subsets containing no success: $1-\binom{n-c}{k}/\binom{n}{k}$. The reliability analogue, pass^k, the probability that all $k$ fresh trials succeed, is $\binom{c}{k}/\binom{n}{k}$. Under a per-trial success probability $p$ these converge to $1-(1-p)^k$ and $p^k$ respectively, which exposes their opposite sensitivities: pass@k saturates quickly and rewards variance, while pass^k punishes it. A system with $p=0.8$ has pass@5 of about $0.999$ yet pass^5 of only $0.33$; quoting the first number for a customer-facing agent is a category error, because users experience single trials, not best-of-five. Cost must be normalised the same way: cost per success divides total spend, including failed and retried trials, by successes, so a cheaper-per-trial agent that fails more can be the more expensive system.

Allocation between tasks and trials is a variance problem. With $T$ tasks and $n$ trials each, the variance of the suite mean has a between-task component shrinking as $1/T$ and a within-task Bernoulli component shrinking as $1/(Tn)$. When tasks differ greatly in difficulty, extra trials on the same tasks buy little; when the decision is about reliability on a fixed critical task set, trials are the whole game.

$$
\text{pass@}k=1-\frac{\binom{n-c}{k}}{\binom{n}{k}},\qquad \text{pass}^{\wedge}k=\frac{\binom{c}{k}}{\binom{n}{k}},\qquad \text{cost/success}=\frac{\sum \text{trial cost}}{\text{successes}}
$$

### Second worked example (hypothetical sensitivity analysis)

Hypothetical: two candidate agents are compared on 60 tasks, 4 trials each. Agent A succeeds on 80% of trials spread evenly; agent B also averages 80%, but its failures concentrate: it always fails 12 tasks and always passes 48. Their completion rates tie, yet pass^4 differs sharply — roughly $0.8^4\approx0.41$ for A if trials are independent, versus $48/60=0.80$ for B, because B is deterministic per task. Which is better depends on the deployment: B is preferable if the 12 failing tasks can be routed to humans, while A fails unpredictably everywhere and cannot be fenced. Sensitivity runs the other way for capability claims: raising $p$ from $0.8$ to $0.85$ moves pass^4 from $0.41$ to $0.52$, a visible reliability gain, while pass@4 barely moves from $0.9984$ to $0.9995$ and would report no progress. On cost, if A costs \$0.50 per trial at $p=0.8$ and a leaner configuration costs \$0.35 at $p=0.6$, cost per success is \$0.625 versus \$0.583 — the weaker agent is cheaper per resolved task, until failure handling, escalation labour, or user churn is priced in, at which point the ranking typically flips.

### Edge cases and failure analysis

Final-state verifiers can be gamed by trajectories that reach the goal state through forbidden means — deleting the record that blocked completion, refunding to silence a complaint — so policy-violation checks must run over the trajectory, not only the endpoint. The opposite trap is over-constraining the path: scoring against one reference sequence penalises valid alternative routes and teaches the agent to mimic the reference rather than solve the task, so trajectory rubrics should score properties (no redundant writes, approval obtained, recovery after error) rather than exact step identity. Environment leakage is endemic: seeded databases that never change let the agent memorise ids across trials, inflating $p$; reseeding and entity renaming keep trials honest. Judge-scored trajectory quality inherits judge biases toward fluent, verbose traces, and a judge from the same model family may excuse its own failure style. Fault injection has its own edge: injecting tool failures at unrealistic rates measures a world that does not exist and can dominate the suite, so injected-fault tasks should be a labelled stratum with its own threshold.

### Decision rules and thresholds

Report completion, pass^k at the $k$ matching deployment exposure, cost per success, and policy-violation rate as a bundle; block promotion if any one regresses beyond its tolerance, since each guards a different failure. Size trials from the decision: to distinguish $p=0.80$ from $0.85$ on a task family needs hundreds of trials, so do not litigate two-point deltas from 40 runs. Keep a frozen task core for trend, add fresh tasks for coverage, and version the environment so score changes are attributable. Require trajectory review of a sample of successes, not only failures, because lucky unsafe successes are where verifier blind spots hide. When completion rises but steps and cost rise faster, treat it as a regression until proven otherwise.

### Sources

- Yao et al., [$\tau$-bench: A Benchmark for Tool-Agent-User Interaction](https://arxiv.org/abs/2406.12045) — state-based grading and the pass^k reliability metric.
- Anthropic, [Demystifying evals for AI agents](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents) — tasks, trials, graders, transcripts and outcomes.

## Cheat sheet

- Verify outcomes in environment state, never in narration.
- Report completion, tool precision, trajectory quality, cost/time per success together.
- Repeat runs: pass^k for reliability, pass@k for capability.
- Suite: representative + edge + adversarial + fault-injected tasks.
- Policy violation = failed task, even if goal reached.
- Version tasks/environment; refresh from production failures; hold out a test split.
