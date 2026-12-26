---
title: Planning and task decomposition
group: TRACK B — AI foundations, LLMs, RAG, agents & evals
order: 67
---
# Planning and task decomposition

> B6. Agents and agentic workflows [P0/L2, P1/L3]

## Definition
Planning is generating a sequence of steps to achieve a goal; task decomposition breaks a goal into sub-tasks with dependencies, inputs, and success criteria. In LLM systems, planning ranges from model-generated plans executed step by step, to hierarchical decomposition where sub-tasks are delegated to workflows, tools, or subagents, with replanning when observations invalidate assumptions.

## Intuition
A good plan is a checklist with dependencies: book flights before hotels near the venue, gather data before analysis. Decomposition turns an overwhelming goal into pieces small enough to execute, verify, and retry independently. Bad plans are vague ("research the market") or brittle, collapsing at the first surprise.

## How it works / Formal theory
Approaches: upfront planning (model writes full plan, executor follows), incremental planning (decide next step from current state, ReAct-style), hierarchical task networks (decompose recursively until steps are executable), and search-based planning (tree search over actions with evaluation, as in reasoning models). Effective sub-tasks are independently verifiable, sized to one tool call or one focused model call, and ordered by dependency graph so independent branches can parallelise.

```
plan quality checks: coverage of goal, dependency order, verifiable step outputs,
resource/budget feasibility, contingency for likely failures
replan triggers: step failure, new information, budget overrun, goal change
```

Plans should be explicit artefacts — structured lists with status — rather than buried in model reasoning, so the harness can track progress, resume after interruption, and show users what will happen before irreversible steps.

## Diagram

```text
+-------------------------+
| Goal                    |
+-------------------------+
             |
             v
+-------------------------+
| Decompose into subtasks |
+-------------------------+
             |
             v
+-------------------------+
| Order by dependencies   |
+-------------------------+
             |
             v
+-------------------------+
| Execute + verify each   |
+-------------------------+
             |
             v
+-------------------------+
| Replan on failure       |
+-------------------------+
```

## Worked example
Hypothetical: "Prepare a competitor pricing brief" decomposes into: identify competitor set, collect current pricing pages, extract tiers into a table, normalise currencies and billing periods, compare against own pricing, draft brief with citations. Steps 2–3 parallelise per competitor; step 4 depends on all extractions; a verification step checks table values against sources. When one pricing page is behind a login, replanning substitutes an archived snapshot and flags the caveat. The decomposition made parallelism, verification, and failure handling concrete.

## Comparisons & trade-offs
| Approach | Strength | Weakness |
|---|---|---|
| Upfront plan | Coherent, reviewable, parallel | Brittle to surprises |
| Incremental next-step | Adaptive | Myopic, goal drift |
| Hierarchical decomposition | Scales to complex goals | Decomposition errors compound |
| Search/tree planning | Explores alternatives | Compute cost, evaluator quality |
| Human-authored template | Reliable for known tasks | No flexibility |

## Failure modes & traps
- Plans with unverifiable steps ("analyse thoroughly") that cannot be checked off.
- Decomposition into steps still too large for reliable single execution.
- Dependencies ignored, steps executed in impossible order.
- No replanning: executor follows a plan the world has invalidated.
- Planning theatre: elaborate plans for tasks a single call solves.
- Sub-task success criteria undefined, so completion is declared by vibes.

## Practical playbook
Require plans as structured data with step IDs, dependencies, expected outputs, and status, rendered for user approval when stakes warrant. Cap decomposition depth and step count by budget; more steps multiply failure probability and cost. Build verification into the plan itself — a check step after data collection, a validation step before writes — rather than hoping the executor self-corrects. Define replan triggers and limits: replan on step failure or material new information, at most a set number of times, then escalate. Evaluate planning separately from execution on a task suite: plan coverage and feasibility scored by rubric, execution success given the plan, and end-to-end success. Reuse plan templates for recurring task types, letting the model fill parameters instead of inventing structure each time; templates encode organisational knowledge about how work should be done.

Show progress against the plan in the UI for long tasks; users tolerate latency they can see, and plan visibility lets them intervene early when direction is wrong.

Cost-aware planning deserves explicit attention: a plan's steps have token, tool, and latency costs, and the planner should prefer cheaper sufficient paths — a database query over a research subagent, a template over generation. Expose budget in the planning context and score plans partly on estimated cost per successful completion during evaluation. Without this, agents reliably choose thorough, expensive routes that delight in demos and bankrupt in production at volume.

Plans also serve as the natural unit for human collaboration: a user who can edit the plan before execution corrects direction cheaply, whereas correcting a finished output wastes the whole run. Editable plans, with steps that can be removed, reordered, or annotated, turn agents from slot machines into instruments. Capture those edits as evaluation data; recurring plan corrections reveal systematic planner weaknesses worth fixing in templates or prompts.

## Interview follow-ups
**Q1: Upfront versus incremental planning?** Coherence and parallelism versus adaptivity; hybrids plan upfront and replan on triggers.
**Q2: Good sub-task properties?** Independently verifiable, right-sized, dependency-ordered, clear success criteria.
**Q3: When to replan?** Step failure, invalidating information, budget overrun — with replan limits and escalation.
**Q4: Evaluate planning quality?** Coverage/feasibility rubric, execution success given plan, end-to-end success.
**Q5: Plans as artefacts why?** Tracking, resumption, user approval, audit — impossible if buried in reasoning text.

## Cheat sheet
- Decompose into verifiable, dependency-ordered sub-tasks.
- Plans are structured artefacts with status, not reasoning prose.
- Verification steps belong inside the plan.
- Replan on triggers, with limits and escalation.
- Templates for recurring tasks; model fills parameters.
