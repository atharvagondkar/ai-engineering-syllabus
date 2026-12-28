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

## Deep dive — derivations, edge cases and decision rules

An agent loop is a sequential decision process under uncertainty, so budgets should be set by marginal value rather than round numbers. Each step costs tokens, latency, and a chance of derailing; each step also has some probability of completing or materially advancing the task. If per-step success probability were constant at $q$, completion within $B$ steps would be $1-(1-q)^B$, but real loops have declining $q$ as easy progress is exhausted and rising risk as context fills with failed attempts. The optimal stop is where expected marginal gain falls below marginal cost, which is why no-progress detection — repeated tool calls, unchanged state, cycling plans — often matters more than the absolute step cap.

$$P(\text{done by }B)=1-\prod_{t=1}^{B}(1-q_t),\qquad \text{continue iff } q_{B+1}V>c_{B+1}+r_{B+1}L$$

Here $V$ is task value, $c$ step cost, $r$ derailment probability, and $L$ its loss. Error recovery fits the same frame: a retry is worthwhile only if the failure was transient; retrying a deterministic error burns budget while adding confusing context. Classifying errors as transient, fixable-by-replan, or terminal is therefore a budget decision, not merely robustness decoration.

**Second hypothetical (distinct from the research-agent example above).** A spreadsheet-cleaning agent gets a 30-step budget. Hypothetical telemetry shows 70% of tasks finish within 12 steps, 88% within 20, and 93% within 30, while the remaining 7% mostly loop on ambiguous column mappings. Average cost is ₹9 per step, so raising the cap from 20 to 30 costs at most ₹90 extra on unfinished tasks and buys 5 points of completion. Sensitivity: if a no-progress detector stops tasks after three steps without a changed cell or new hypothesis, average steps on failures fall from 30 to about 17, saving roughly ₹117 per failed task while sacrificing under 1 point of completion in this hypothetical. If instead step cost rises to ₹60 with a larger model, the same cap extension costs ₹600 for the same 5 points, and early stopping plus human clarification becomes the better buy.

Edge cases: the loop stops on a superficial success signal, such as a tool returning 200 with an error payload; step budget is consumed by clarification questions the user never answers; recovery from a tool error changes strategy so often that no approach gets enough steps to work; the agent edits its own plan to declare completion criteria met; and deadline, token, and step budgets conflict, with whichever binds first producing an unplanned partial result. Parallel tool calls complicate accounting — ten calls in one "step" can spend the budget the cap was meant to bound.

Decision rules: if three consecutive steps produce no state change, new evidence, or plan revision, then stop and report the blocker. If estimated $q_{next}V$ is below step cost for two successive steps, then terminate with partial results. If an error is deterministic (validation, permission, not-found), then replan or escalate; retry only transient errors, at most twice with backoff. If any of step, token, time, or spend budgets reaches 80%, then switch to wrap-up mode that preserves a deliverable. If completion criteria are not machine-checkable, then require an explicit verifier or human sign-off before the loop may declare success.

Loop telemetry should make stopping decisions reviewable. Record per step the action, observation class, state delta, budget consumption, and reason for continuing, then sample terminated runs to classify stops as success, budget exhaustion, no-progress, error, or escalation. If budget exhaustion dominates, either budgets are too small for the task mix or the agent wastes early steps; the step traces distinguish those causes. Progress signals deserve scepticism — an agent can generate activity that looks like progress, such as reformulating searches, without reducing uncertainty. Define progress in task terms: facts established, subgoals closed, artefacts changed, or hypotheses eliminated.

### Sources
- [ReAct: Synergizing Reasoning and Acting in Language Models](https://arxiv.org/abs/2210.03629)
- [Reflexion: Language Agents with Verbal Reinforcement Learning](https://arxiv.org/abs/2303.11366)

## Cheat sheet

- Bound steps, tokens, time and spend in the harness.
- Stop on done-criteria, no-progress, or budget — with partial results.
- Tool errors become observations; retries bounded with backoff.
- Detect repeated actions/state hashes to catch loops early.
- Set budgets from successful-run distributions, revisit often.
