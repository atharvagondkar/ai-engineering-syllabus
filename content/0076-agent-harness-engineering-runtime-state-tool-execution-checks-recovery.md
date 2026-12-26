---
title: Agent harness engineering (runtime, state, tool execution, checks, recovery)
group: TRACK B — AI foundations, LLMs, RAG, agents & evals
order: 76
---
# Agent harness engineering (runtime, state, tool execution, checks, recovery)

> B6. Agents and agentic workflows [P0/L2, P1/L3]

## Definition
Agent harness engineering builds the runtime around a model that makes it a reliable worker: context assembly, state management, tool execution with validation and sandboxing, checks and guardrails, budgets, observability, and recovery from failures. The model supplies judgement; the harness supplies everything that makes judgement safe, bounded, and measurable in production.

## Intuition
A race engine is not a car. It needs a chassis, brakes, steering, telemetry, and a pit crew. Agent demos showcase the engine; production success depends on the car. Harness engineering is building the car, and it is where most agent reliability is won or lost.

## How it works / Formal theory
Harness components: loop controller (iterations, budgets, termination), context manager (assembly, compression, pinning), state store with checkpointing, tool runtime (schema validation, auth, timeouts, idempotency, sandboxing), policy layer (autonomy envelope, approval gates), verification (output validators, goal checks, trajectory evaluation), and observability (traces, cost/latency attribution, audit logs). Recovery covers tool failures, model errors, process crashes, and partial side effects.

```
reliability ≈ model quality x harness quality; either near zero sinks the product
checks at boundaries: input validation, pre-action policy, post-action verification
recovery: retry idempotent, reconcile side effects, resume from checkpoint, escalate
```

Design principle: deterministic code wherever behaviour must be guaranteed — budgets, permissions, validation, accounting — and model judgement only where flexibility is needed. Every model output is untrusted input to the harness until validated.

## Diagram

```text
+--------------------------+
| Harness runtime          |
+--------------------------+
              |
              v
+--------------------------+
| State + context assembly |
+--------------------------+
              |
              v
+--------------------------+
| Tool execution sandbox   |
+--------------------------+
              |
              v
+--------------------------+
| Checks + recovery        |
+--------------------------+
              |
              v
+--------------------------+
| Trace + checkpoint       |
+--------------------------+
```

## Worked example
Hypothetical: two teams deploy the same model for support-ticket resolution. Team A wires the model directly to tools with a long prompt. Team B builds a harness: scoped tools, approval gate for refunds, step and cost budgets, structured state, trajectory logging, and verification that resolutions match policy. After a quarter, Team A reports 71% resolution with several unauthorised refunds; Team B reports 88% with zero policy violations and full audit trails. Same engine, different car — the harness was the product difference.

## Comparisons & trade-offs
| Harness investment | Pays off in | Cost |
|---|---|---|
| Budgets and loop control | Cost safety, termination | Tasks cut off if miscalibrated |
| Tool validation/sandbox | Security, fewer incidents | Engineering per tool |
| State/checkpointing | Long tasks, recovery | Schema discipline |
| Verification checks | Quality, policy compliance | Latency, false rejections |
| Observability/traces | Debugging, evaluation | Storage, instrumentation |
| Framework adoption | Speed to first version | Opacity, lock-in, debugging friction |

## Failure modes & traps
- Trusting model outputs without validation because demos behaved.
- Budgets and permissions in prompts instead of code.
- No trajectory logging; failures unreproducible and unevaluable.
- Tool execution with broad credentials and no sandboxing.
- Recovery untested until the first production crash.
- Framework abstractions hiding loop behaviour the team must debug.

## Practical playbook
Build the harness incrementally against measured failures: start with loop budgets, tool validation, and trajectory logging; add checkpointing when tasks lengthen, verification when error classes demand it, and approval gates where risk concentrates. Keep the core loop code owned and readable even if frameworks supply components; the team must be able to explain every iteration. Create a task evaluation suite with trajectory scoring and run it on model, prompt, tool, or harness changes. Drill failure modes: kill processes, break tools, inject malicious observations, exhaust budgets, and verify recovery and escalation. Instrument cost and latency per component so optimisation targets the real bottleneck.

Treat harness configuration — budgets, envelopes, tool allowlists, thresholds — as versioned policy with review, separate from prompts. Staff ownership clearly: harness reliability is platform engineering, with SLAs and on-call, not a side project of whoever wrote the prompt.

Harness quality compounds across use cases: a solid runtime built for one agent — budgets, tools, state, traces, verification — becomes the platform for the next five, each inheriting reliability instead of reinventing it. Platform teams should therefore measure harness reuse, time-to-launch for new agents, and incident rates per component, and fund the harness as shared infrastructure. The alternative, every team hand-rolling loops around models, produces inconsistent safety and duplicated debugging. In mature organisations the harness is the asset; models are interchangeable engines evaluated against it.

Load testing the harness with simulated model latency and tool failures reveals queueing and timeout behaviour that unit tests never expose.

Version harness releases and canary them like model changes, because a loop or validation change can shift agent behaviour as surely as a new model version.

## Interview follow-ups
**Q1: What is the agent harness?** Runtime around the model: loop, context, state, tools, policy, verification, observability, recovery.
**Q2: Deterministic versus model judgement boundary?** Code guarantees budgets, permissions, validation; model handles flexible decisions.
**Q3: First harness investments?** Loop budgets, tool validation and scoping, trajectory logging.
**Q4: Recovery design?** Idempotent retries, side-effect reconciliation, checkpoint resume, escalation — drill-tested.
**Q5: Framework or build?** Use components, own the core loop; opacity is the enemy of agent debugging.

## Cheat sheet
- Harness = loop, context, state, tools, policy, checks, recovery.
- Model output is untrusted until validated.
- Code enforces budgets/permissions; model supplies judgement.
- Log trajectories; evaluate on task suites per change.
- Drill failures before production teaches them.
