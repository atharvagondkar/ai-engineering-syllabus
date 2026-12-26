---
title: Workflow vs agent (deterministic steps vs model-directed loops) and choosing the least autonomy that works
group: TRACK B — AI foundations, LLMs, RAG, agents & evals
order: 65
---
# Workflow vs agent (deterministic steps vs model-directed loops) and choosing the least autonomy that works

> B6. Agents and agentic workflows [P0/L2, P1/L3]

## Definition
A workflow is a deterministic, code-defined sequence of steps where the model may perform individual steps but control flow is fixed by engineers. An agent is a model-directed loop where the model decides next actions, tool calls, and when to stop, within a harness. Choosing the least autonomy that works means defaulting to workflows and adding model-directed control only where task variability genuinely requires it.

## Intuition
A workflow is a recipe; an agent is a chef told to produce dinner from whatever is in the kitchen. Recipes are predictable, testable, and cheap to run at scale. Chefs handle surprise ingredients. Most business processes are recipes with a few judgement steps, and hiring a chef to follow a recipe adds cost and variance without benefit.

## How it works / Formal theory
Autonomy spectrum: single LLM call → chained calls with fixed routing → workflow with model-chosen branches → agent loop with tools → multi-agent systems. Each step up adds capability for open-ended tasks and multiplies failure modes: compounding errors across steps, loops, runaway cost, and harder evaluation because trajectories vary. Reliability maths is unforgiving: ten steps at 95% each succeed about 60% end to end without checks and recovery.

```
P(success) ≈ product of step success rates (independent approximation)
0.95^10 ≈ 0.60 ; 0.99^10 ≈ 0.90 -> per-step reliability and verification dominate
cost/latency scale with steps; agents add variance in both
```

Decision criteria: task variability (fixed steps versus unknown path), error cost and reversibility, latency/cost budget, evaluability, and regulatory need for deterministic behaviour. Anthropic's guidance to prefer simple composable patterns over frameworks, and to add agentic complexity only when simpler approaches demonstrably fail, reflects production experience across the industry.

## Diagram

```text
+----------------------------+
| Automation choice          |
+----------------------------+
               |
               v
+- [Workflow: fixed steps]
+- [Agent: model-directed loop]
`- [Least autonomy that works]
```

## Worked example
Hypothetical: invoice processing — extract fields, validate against purchase order, route for approval. A team prototypes an agent that plans its own steps; it succeeds 78% of the time, sometimes skipping validation, costing 6× a workflow version. The workflow — fixed extract → validate → route, with model calls inside extraction and exception classification — reaches 96% with deterministic audit trails. The agent is retained only for exception investigation, where paths genuinely vary and a human reviews output. Least autonomy, applied per sub-task, won.

## Comparisons & trade-offs
| Dimension | Workflow | Agent |
|---|---|---|
| Control flow | Code-defined, deterministic | Model-directed, variable |
| Reliability | High, testable per step | Compounding errors, loops |
| Cost/latency | Predictable | Variable, can run away |
| Flexibility | Handles anticipated paths | Handles novel paths |
| Auditability | Exact step trace | Trajectory review needed |
| Best for | Known processes, compliance | Open-ended research, coding, investigation |

## Failure modes & traps
- Agent by default because it demos well, workflow would have shipped reliably.
- No step budget, cost cap, or stop condition on agent loops.
- Deterministic validation replaced by model self-checks.
- Evaluating only final answers, not trajectories, hiding lucky successes.
- Autonomy granted over irreversible actions without approval gates.
- Framework complexity obscuring simple control flow that code would express clearly.

## Practical playbook
Decompose the task and assign autonomy per sub-task: deterministic code for validation, routing, and calculations; model calls for extraction, classification, and drafting; agent loops only where the path cannot be enumerated. Prototype the workflow first and measure where it fails; those failure classes are the evidence for adding autonomy, targeted at the specific sub-task. Where agents are used, bound them: maximum steps, token and cost budgets, tool allowlists, approval gates for writes, and trajectory logging with evaluation. Compare agent versus workflow on the same task set with success rate, cost per success, and latency distribution before committing. Revisit the boundary as models improve — tasks that needed agents may become workflow-reliable, and vice versa — but let measurements, not enthusiasm, move the line.

Document the autonomy decision and its rationale in design reviews, including error cost and reversibility analysis. This record prevents both over-automation of risky processes and under-automation driven by habit.

Organisationally, autonomy choices are risk decisions that should involve product, engineering, and compliance together, with the error-cost analysis written down. A support drafting assistant and a payments agent may use identical models with opposite autonomy envelopes, correctly. Reviewing that envelope quarterly, as reliability data accumulates, lets autonomy expand where evidence supports it and contract where incidents argue otherwise. Autonomy earned through measured reliability is sustainable; autonomy granted by demo is borrowed.

## Interview follow-ups
**Q1: Workflow versus agent?** Code-defined control flow versus model-directed loop; choose least autonomy that meets the task's variability.
**Q2: Why do agents fail on long tasks?** Compounding per-step errors, loops, context drift; 0.95^10 ≈ 0.60 without verification.
**Q3: When is an agent justified?** Open-ended path, many tools, recoverable errors, human review available, measured workflow failure.
**Q4: Bounding an agent?** Step/cost budgets, tool allowlists, approval gates, stop conditions, trajectory evals.
**Q5: Hybrid pattern?** Workflow skeleton with agent sub-tasks for genuinely variable segments.

## Cheat sheet
- Least autonomy that works; workflow first, agent on evidence.
- Reliability multiplies: per-step quality and checks dominate.
- Agents: bound steps, cost, tools; gate irreversible actions.
- Evaluate trajectories and cost per success, not demos.
- Assign autonomy per sub-task, not per product.
