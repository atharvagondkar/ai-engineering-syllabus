---
title: Agent loop design: step budget, stop conditions, error recovery
group: Latest — Dec 2026 update
order: 323
---
# Agent loop design: step budget, stop conditions, error recovery

## Definition

The agent loop — perceive, plan, act, observe, repeat — is where autonomy is bounded. Loop design specifies the step budget (maximum iterations), token/time/money budgets, stop conditions (goal achieved, no progress, budget exhausted, human intervention), and error recovery (how tool failures, malformed outputs and dead ends are handled). A well-designed loop guarantees termination with the best available result; a poorly designed one loops until someone notices the bill.

## Intuition

A Roomba that never decides the room is clean, never notices it is stuck under the sofa, and never returns to charge is not autonomous — it is lost. Good loop design gives the agent a definition of done, a sense of progress, and permission to stop and report partial results. Stopping well is a feature users feel: "I checked 8 of 10 sources; two timed out; here is what I found" beats a spinner followed by a timeout error.

## How it works / Formal theory

Each iteration: assemble context, call the model, execute requested tools, append observations, check stop conditions. Budgets are enforced by the harness, not the prompt: max steps (commonly 10–50 depending on task), token cap, wall-clock cap, spend cap. Stop conditions include explicit completion (model signals done with a final artifact), criteria met (verifier passes), no-progress detection (same tool + same arguments repeated, state hash unchanged over k steps, findings not growing), and budget exhaustion triggering graceful partial-result return.

Error recovery is tiered: transient tool errors retry with backoff (bounded); malformed model output gets a structured repair prompt (bounded); tool misuse gets an error observation the model can learn from within the run; repeated identical failure escalates — change strategy, ask human, or stop with partial results. Every recovery path consumes budget, so recovery cannot become its own infinite loop.

```text
while steps < max_steps and tokens < cap and time < deadline:
    action = model(context)
    if action is final: verify criteria; return artifact
    observation = execute(action)  # errors become observations, not crashes
    if repeated(action, k=3) or state_hash unchanged: no_progress -> stop/escalate
    steps += 1
return partial_result(findings_so_far, gaps_labelled, budget_report)
```

Progress metrics should be task-shaped: sources covered, subtasks completed, criteria passing — not merely steps consumed.

## Diagram

```text
+--------------------------------------------------------------------+
| Agent loop design: step budget, stop conditions, error recovery    |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 1. Bound steps, tokens, time and spend in the harness              |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 2. Stop on done-criteria, no-progress, or budget - with partial    |
| results                                                            |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 3. Tool errors become observations                                 |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 4. Detect repeated actions/state hashes to catch loops early       |
+--------------------------------------------------------------------+
                                  |
  feedback: measure -> fix -> re-run (back to step 1) ----+
```


## Worked example

Hypothetical: a research agent with max 25 steps, 120-second deadline and a ₹60 spend cap. On a well-posed query it finishes in 11 steps. On a query whose key source is down, it retries twice with backoff, tries a mirror, then at step 19 the no-progress detector fires — three searches returned identical result sets — and the loop stops, returning findings from 6 sources with the missing source labelled and spend ₹41. Compare the unbounded version, which in testing ran 140 steps and ₹380 before a human killed it, returning nothing. The bounded loop's partial answer was rated useful by reviewers; the unbounded run's eventual answer never existed.

Loop telemetry closes the design loop: log steps used, stop reason, budget consumption and recovery events per run, then review distributions weekly. A rising share of no-progress stops signals a tool or prompt regression; budgets consistently exhausted at the cap suggest the cap, the task decomposition or the model needs revisiting. Stop-reason histograms are among the cheapest, most honest health metrics an agent system produces.

## Comparisons & trade-offs

| Stop mechanism | Catches | Risk |
| --- | --- | --- |
| Max steps | All loops, eventually | Cutting off near-complete work |
| Token/spend cap | Cost blow-ups | Mid-step truncation |
| Deadline | Latency violations | Slow-but-valuable runs killed |
| No-progress detection | Stuck/looping agents | False positives on legit repetition |
| Criteria/verifier pass | Premature "done" claims | Verifier cost and bias |
| Human interrupt | Judgement calls | Availability, latency |

## Failure modes & traps

- **Budget in the prompt only:** "you have 20 steps" with no harness enforcement; the model loses count by step 30.
- **Errors as crashes:** tool exceptions killing the run instead of becoming observations the model can route around.
- **Retry without limit or backoff:** hammering a down service and burning the step budget on one tool.
- **No partial-result path:** budget exhaustion returning an error instead of findings-so-far with labelled gaps.
- **Done = model says so:** accepting completion claims without criteria checks on consequential tasks.
- **No-progress blindness:** identical tool calls repeating; detect repeated action hashes and unchanged state.

## Interview follow-ups

**Q1. How do you choose step budget?** From task data: distribution of steps in successful runs, set cap at a high percentile plus margin, and revisit as the model or tools change. Budget is a measured parameter, not a guess.

**Q2. What happens when budget exhausts mid-task?** Graceful partial return: findings, gaps, spend report. Design the artifact format so partial results are first-class.

**Q3. How do you detect no progress?** Repeated action hashes, unchanged state/findings over k steps, and criteria pass-rate flatlining; then escalate or stop.

**Q4. How are tool errors handled?** As structured observations with retry guidance; bounded retries with backoff for transient errors, strategy change for persistent ones.

**Q5. Who enforces budgets — model or harness?** Harness, always. The model may be informed of remaining budget to plan, but enforcement cannot depend on its arithmetic or goodwill.

## Cheat sheet

- Bound steps, tokens, time and spend in the harness.
- Stop on done-criteria, no-progress, or budget — with partial results.
- Tool errors become observations; retries bounded with backoff.
- Detect repeated actions/state hashes to catch loops early.
- Set budgets from successful-run distributions, revisit often.
