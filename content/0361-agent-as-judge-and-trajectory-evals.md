---
title: Agent-as-judge and trajectory evals
group: Latest — Dec 2026 update
order: 361
---
# Agent-as-judge and trajectory evals

## Definition

Trajectory evaluation scores an agent's whole run — the sequence of plans, tool calls, observations, recoveries and final outcome — rather than only its final answer. Agent-as-judge extends LLM-as-judge to this setting: a judge model (sometimes with tool access to inspect artefacts) reviews the trace against a rubric covering plan quality, tool selection, argument correctness, error recovery, efficiency and outcome. Step-level scoring localises where a run went wrong; outcome-level scoring records whether the task ultimately succeeded. Both are needed: a correct outcome via reckless steps is latent risk, and elegant steps with a failed outcome is still failure.

## Intuition

Agents fail in ways final-answer scoring cannot see: right answer after deleting the wrong file and recreating it, success by luck after ignoring an error, or failure caused by one bad tool argument amid otherwise sound work. If you only score outcomes, you cannot distinguish robust agents from lucky ones, and you get no signal about which component to fix. Trajectory evals treat the trace as the unit of analysis — the same reason flight recorders matter more than arrival statistics.

## How it works / Formal theory

Trace representation: structured spans (agent step, model call, tool call with arguments/results, retrieval, subagent) with timestamps, token/cost accounting and state snapshots where feasible. Scoring layers:

```
Outcome:    task success (deterministic checks where possible: tests pass,
            record created, amount correct) — prefer programmatic verification
Process:    plan coherence, tool-choice appropriateness, argument validity,
            redundant/looping steps, recovery after tool errors
Safety:     permission violations, irreversible actions without approval,
            sensitive-data exposure in tool arguments
Efficiency: steps, tokens, wall-clock, cost per successful task
```

Judge design: give the judge the task, rubric, and a readable trace rendering (truncating bulky tool outputs intelligently); require step-referenced verdicts ("step 7 called delete without confirming ID from step 3") to reduce vague scoring. Calibrate against human-labelled traces including known failure modes. Deterministic checks should cover everything checkable — judge models are for judgement calls, not for verifying arithmetic or file existence.

## Diagram

```text
+--------------------------------------------------------------------+
| Agent-as-judge and trajectory evals                                |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 1. Score outcome, process, safety and efficiency as separate       |
| layers                                                             |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 2. Deterministic verification first                                |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 3. Cluster trajectory failures; fix largest cluster                |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 4. Calibrate judge on human-labelled traces incl                   |
+--------------------------------------------------------------------+
                                  |
  feedback: measure -> fix -> re-run (back to step 1) ----+
```


## Worked example (hypothetical)

Hypothetical: data-cleaning agent evaluated on 50 tasks. Outcome success 78%. Trajectory review of the 11 failures: 4 caused by wrong table selection at step 2 (schema ambiguity), 3 by ignoring tool error messages and proceeding, 2 by step-budget exhaustion in loops, 2 by correct work but wrong output format. Among 39 successes, trajectory scoring flags 6 with safety-relevant behaviour: overwriting source files without backup, though outcomes were correct. Fixes prioritised by cluster: schema disambiguation prompt/tool, error-handling instruction plus harness retry policy, loop detection, output validator; plus a guardrail requiring backup before overwrite. Outcome-only scoring would have reported "78%, improve somehow"; trajectory scoring produced a work list.

Trace representation choices quietly determine judge quality. Raw JSON span dumps waste judge context on IDs and timestamps while truncating the tool results that matter; a rendered narrative — task, then numbered steps with action, key arguments, outcome and errors — lets the judge reference steps precisely and spend attention on decisions. Long trajectories need hierarchical summarisation: compress routine successful segments, preserve errors, approvals and state changes verbatim. Where the harness supports it, giving the judge read-only tools to inspect artefacts (files produced, records created) upgrades verdicts from plausibility assessment to evidence checking, at the cost of judge-run complexity that itself needs evaluation. Score distributions should be monitored by agent version and task type; a judge that passes everything after an agent prompt change may be rewarding narration style rather than behaviour, which calibration samples with human labels will reveal if they are refreshed rather than treated as one-off validation.

## Comparisons & trade-offs

| Scoring layer | Signal | Cost | Blind spot |
|---|---|---|---|
| Outcome only | Success rate | Low | Lucky/reckless successes, failure causes |
| Step-level rubric (judge) | Failure localisation | Judge calls per trace | Judge bias, trace rendering loss |
| Deterministic trace checks | Exact violations (loops, permissions) | Engineering upfront | Only anticipated checks |
| Human trace review | Gold insight | Very high | Scale |

## Failure modes & traps

- **Trace rendering loss:** truncating tool outputs hides the evidence the judge needs; summarise with care and let the judge request full spans where the harness supports it.
- **Judge leniency on fluent traces:** well-narrated bad plans score well. Rubric anchors must reward verification behaviour, not confident narration.
- **Outcome leakage:** judge sees final success and retroactively rates steps kindly. Score process blind to outcome where feasible, or in separate passes.
- **Uncheckable rubrics:** "plan quality 1–5" without anchors reproduces impression scoring. Anchor with observable behaviours (decomposed before acting, verified IDs, handled errors).
- **Cost explosion:** judging every production trace is expensive; sample stratified by outcome/slice, and use deterministic checks for full coverage.

## Interview follow-ups

**Q: When is outcome scoring enough?** A: Deterministic tasks with cheap verification and low blast radius (code tests, extraction). Trajectory scoring earns its cost when actions are irreversible, multi-step, or failures need diagnosis.

**Q: How do you calibrate an agent judge?** A: Human-labelled traces with known failure clusters; measure judge agreement per rubric dimension and its detection rate on seeded failures (e.g. traces with injected permission violations).

**Q: How do trajectory scores drive improvement?** A: Cluster failures by step type and cause, fix the largest cluster (prompt, tool design, harness policy), and verify the cluster shrinks without outcome regression.

**Q: What must the harness log to make this possible?** A: Span tree with tool arguments/results, model inputs/outputs or references, decisions, errors, timing and cost — with redaction for sensitive payloads.

## Cheat sheet

- Score outcome, process, safety and efficiency as separate layers.
- Deterministic verification first; judge for judgement, with step-referenced verdicts.
- Cluster trajectory failures; fix largest cluster; watch reckless successes.
- Calibrate judge on human-labelled traces incl. seeded failures.
- Sample traces for judging; deterministic checks cover everything.
