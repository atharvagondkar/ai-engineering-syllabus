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

## Cheat sheet

- Verify outcomes in environment state, never in narration.
- Report completion, tool precision, trajectory quality, cost/time per success together.
- Repeat runs: pass^k for reliability, pass@k for capability.
- Suite: representative + edge + adversarial + fault-injected tasks.
- Policy violation = failed task, even if goal reached.
- Version tasks/environment; refresh from production failures; hold out a test split.
