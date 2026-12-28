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

## Deep dive — derivations, edge cases and decision rules

The autonomy decision is a reliability-and-cost calculation before it is a capability judgement. If a task decomposes into $n$ steps with independent success probabilities $p_i$ and no recovery, end-to-end success is

$$P = \prod_i p_i,$$
 at uniform $p$ this is $p^n$, so the step count an agent chooses for itself is itself a risk variable — a model that plans twelve steps at $p=0.95$ succeeds about $54\%$ of the time, while a workflow forced through eight steps at $p=0.98$ succeeds about $85\%$. Verification changes the algebra: if a checker catches a fraction $d$ of step errors and a retry then succeeds with probability $p$, the effective per-step success becomes $p_{\text{eff}} = p + (1-p)d\,p$, and $P = p_{\text{eff}}^n$. Deterministic validators (schema checks, arithmetic, database constraints) have $d$ near $1$ for the error classes they cover, which is why workflows with hard checks beat agents with model self-critique, whose $d$ is correlated with the original error — the same misunderstanding that produced the mistake often approves it.

Cost must be divided by success, not quoted per attempt: $\text{cost per success} = E[\text{cost per run}]/P$. An agent run costing four times a workflow run but succeeding half as often is eight times as expensive per completed task, before counting human cleanup of its failures. Latency has the same structure with a tail: agent step counts are random variables, so p95 latency is set by the long right tail of trajectories, and any SLA must be evaluated on that distribution rather than the mean. Independence is the fragile assumption throughout: a misunderstood instruction or a poisoned document fails every downstream step together, so measured end-to-end success on a task suite, not multiplied step estimates, is the number to trust — the product formula is for design intuition and for seeing which lever (fewer steps, higher $p$, better $d$) buys the most.

**Second worked example (hypothetical).** A claims-intake task: the workflow version runs 8 steps at $p=0.98$ with deterministic validation, $P \approx 0.85$, cost $\$0.40$ per run, hence about $\$0.47$ per success. The agent version averages 12 steps at $p=0.95$, $P \approx 0.54$, cost $\$1.60$ per run, hence about $\$2.96$ per success — over six times worse. Sensitivity: add a verifier with $d=0.8$ and one retry to the agent, giving $p_{\text{eff}} = 0.95 + 0.05 \times 0.8 \times 0.95 \approx 0.988$ and $P \approx 0.988^{12} \approx 0.86$, matching the workflow — but the verifier and retries raise run cost to, say, $\$2.30$, so cost per success is still about $\$2.67$. The agent only wins if its flexibility converts tasks the workflow cannot attempt at all; on tasks both can attempt, autonomy is a tax. Conversely, if $20\%$ of incoming cases fall outside the workflow's enumerated paths and fail there with certainty, workflow $P$ caps at $0.8 \times 0.85 = 0.68$ overall, and a hybrid — workflow for the enumerated $80\%$, agent with human review for the rest — dominates either pure design.

Edge cases: irreversible actions invert the calculus, because a single wrong step cannot be retried away; autonomy over payments, deletions, or external messages needs approval gates regardless of measured $P$. Tasks with cheap, fast, objective verification (code with tests, queries with result checks) tolerate far more autonomy than tasks whose correctness is judgement, since $d$ is high and retries are safe. Long-horizon tasks suffer context drift that lowers $p$ as steps accumulate, violating the uniform-$p$ assumption in the pessimistic direction. And evaluation itself is an edge case: agents optimised against a fixed task suite learn its paths, so hold out fresh tasks to measure genuine path-finding.

Decision rules: default to a workflow; promote a sub-task to an agent loop only with measured evidence that enumerated paths fail on a material share of real inputs, that errors there are reversible or gated, and that cost per success — not per run — stays within budget at p95 latency. Bound every loop with step, cost, and wall-clock caps enforced in code. Revisit the boundary when models change, but move it only on task-suite measurements, and record the autonomy rationale with the error-cost analysis so the next team inherits the reasoning, not just the architecture.

### Sources

- Anthropic, "Building Effective Agents" — https://www.anthropic.com/research/building-effective-agents
- Yao et al., "ReAct: Synergizing Reasoning and Acting in Language Models" — https://arxiv.org/abs/2210.03629

## Cheat sheet
- Least autonomy that works; workflow first, agent on evidence.
- Reliability multiplies: per-step quality and checks dominate.
- Agents: bound steps, cost, tools; gate irreversible actions.
- Evaluate trajectories and cost per success, not demos.
- Assign autonomy per sub-task, not per product.
