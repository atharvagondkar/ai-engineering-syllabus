---
title: Project 3 — Agent workflow with guardrails
group: TRACK C — AI Engineering (builder track)
order: 223
---
# Project 3 — Agent workflow with guardrails

> Builder project ladder (portfolio evidence, in order)

## Definition

Project 3 is building an agent that completes a multi-step workflow using tools — for example triaging support tickets, researching and drafting reports, or processing expense claims — with explicit guardrails: scoped tool permissions, argument validation, step/cost budgets, human approval for consequential actions, full tracing and an evaluation suite including adversarial tests. It proves you can ship autonomy safely, not just demo it.

## Intuition

An agent demo succeeds when the model behaves; a production agent succeeds when the system remains safe and useful when the model misbehaves — loops, hallucinates arguments, follows injected instructions. The project is therefore mostly guardrails and evaluation wrapped around a modest loop. That ratio is the point, and interviewers know it.

## How it works / Formal theory

Design the build:

1. **Workflow choice:** bounded, valuable, verifiable — e.g. "resolve tier-1 support tickets": classify, search knowledge base, draft reply, optionally issue small refunds, escalate otherwise. Define success criteria and out-of-scope actions explicitly.
2. **Tools:** narrow, purpose-built functions with schemas (`search_kb`, `get_order`, `draft_reply`, `refund(order_id, amount)`, `escalate`). Read/write separation; write tools validate arguments against server-side state and policy caps.
3. **Agent loop:** plan-act-observe with max steps (e.g. 12), token/cost budget per run, timeouts, structured state, retry limits per tool, and a deterministic fallback (escalate to human) on budget exhaustion or repeated errors.
4. **Guardrails:** input screening, injection-aware handling of ticket/document content (untrusted data), output policy checks, approval gate for refunds above a threshold or external sends, per-user scoped credentials.
5. **Tracing/observability:** every run logged with steps, tool calls, arguments, validation outcomes, cost and final disposition; replayable for debugging.
6. **Evaluation:** task suite of 100+ scenarios (happy paths, edge cases, injection attempts, ambiguous requests); metrics — task success, policy violations (target zero), escalation precision/recall, steps/cost per task, latency. Regression-run on prompt/model/tool changes.

```
loop(max_steps, budget):
  action = model(state)
  validate(action) -> execute | reject with error | require approval
  state += observation
on exhaustion/error: escalate with summary + trace
```

Stretch: multi-agent decomposition, memory across runs with curation, simulation environment for safe testing, A/B prompt evaluation.

## Diagram

```text
  Project 3: agent workflow with guardrails
  task --> [planner] --> [tool calls in sandbox] --> [verifier]
              ^               | approval gate            |
              +---- replan <--+ on failure               v
                                              done + audit trail
  build: state machine, caps (steps/$/time), idempotent tools,
  trajectory evals, kill switch
```

## Worked example

Hypothetical results: 150-scenario eval suite for the ticket agent. Baseline agent with generic tools and no validation: 74% task success, 6 policy violations (refunds above cap, replies promising unavailable features), average 9.2 steps, $0.11/task. After narrow tools, argument validation, approval gate above $25 refunds, step budget 12 and injection-aware ticket handling: success 83%, policy violations 0, escalation precision 88% (escalates mostly when it should), 6.8 steps, $0.07/task. Adversarial subset: 30 injection attempts via ticket text, zero unauthorised actions, 3 distorted drafts caught by output checks. The headline for the portfolio is not 83% — it is zero violations with measured escalation quality, plus traces showing why.

Testing deserves its own environment. A simulation harness with fake tools and scripted tool responses lets the eval suite run deterministically in CI without touching production systems or spending on real API calls for every scenario. Fault injection belongs in that harness: tools that time out, return malformed data, or contradict earlier observations, verifying the agent recovers or escalates rather than hallucinating success. Idempotency keys on write tools are tested by simulating a timeout after a successful refund and confirming the retry does not refund twice. The approval interface is also part of the system under test — reviewers need the exact proposed action, the evidence behind it and the policy rule triggered, presented compactly enough that approval takes seconds. Measuring reviewer agreement with agent proposals over time tells you whether approval gates are calibrated or merely theatrical, and that metric belongs in the project write-up alongside task success.

## Comparisons & trade-offs

| Choice | Benefit | Cost |
|---|---|---|
| Narrow tools vs generic API/shell | Validatable, safe | More tools to build |
| Approval gates | Accountability on risky actions | Latency, reviewer load |
| Step/cost budgets | Bounded worst case | Some tasks escalate unfinished |
| Deterministic workflow + LLM steps | Predictability | Less flexible than free agent |
| Free-form agent loop | Handles novelty | Harder to bound and evaluate |
| Human escalation path | Graceful failure | Staffing/process needed |

## Failure modes & traps

- **Unbounded loop:** no step/cost ceiling; one task burns the budget or spams tool calls.
- **Validation in the prompt only:** policy stated but not enforced in tool code.
- **Injection through tool outputs:** ticket/document content steering actions; treat as data, validate actions independently.
- **No eval suite:** iterating on anecdotes; regressions and violations invisible.
- **Silent failures:** agent gives up or fabricates completion without escalation or trace.
- **Approval fatigue design:** gating everything, training reviewers to rubber-stamp.

## Interview follow-ups

1. **How did you bound the agent's autonomy?** Narrow tools, argument validation, step/cost budgets, approval gates, deterministic escalation fallback.
2. **How did you evaluate it?** Scenario suite with success, policy-violation, escalation-quality and cost metrics, including adversarial injection cases.
3. **What happens when the agent gets stuck?** Budget exhaustion or repeated tool errors trigger escalation with summary and trace; no silent failure.
4. **How do you prevent prompt injection from causing actions?** Untrusted content treated as data; actions validated against server state and policy regardless of model intent.
5. **Agent vs deterministic workflow — why agent here?** Task variability justified model judgement in classification/drafting, while consequential steps stayed deterministic.

## Cheat sheet

- Bounded workflow, narrow tools, read/write separation.
- Validate arguments in code; approve consequential actions; cap steps/cost.
- Trace every run; escalate gracefully with context.
- Eval suite: success, zero policy violations, escalation quality, adversarial cases.
- Report guardrail results as prominently as success rate.
