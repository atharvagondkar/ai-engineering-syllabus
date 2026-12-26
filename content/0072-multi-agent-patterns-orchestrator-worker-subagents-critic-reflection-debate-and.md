---
title: Multi-agent patterns (orchestrator–worker, subagents, critic/reflection, debate) and their cost/failure overhead
group: TRACK B — AI foundations, LLMs, RAG, agents & evals
order: 72
---
# Multi-agent patterns (orchestrator–worker, subagents, critic/reflection, debate) and their cost/failure overhead

> B6. Agents and agentic workflows [P0/L2, P1/L3]

## Definition
Multi-agent patterns coordinate several model instances with distinct roles: orchestrator–worker (a lead delegates sub-tasks), subagents (spawned specialists with isolated context), critic/reflection (a reviewer checks and revises output), and debate (agents argue positions before a judge decides). Each pattern trades additional cost, latency, and coordination failure modes for parallelism, specialisation, or error checking.

## Intuition
One analyst doing everything versus a team with a lead, specialists, and a reviewer. Teams help when work parallelises or when a second pair of eyes catches errors; they hurt when coordination overhead, duplicated effort, and telephone-game distortion exceed the benefit. Multi-agent systems obey the same economics, with token bills instead of salaries.

## How it works / Formal theory
Orchestrator–worker: lead decomposes, workers execute in parallel with scoped context, lead synthesises. Subagents isolate context — a research subagent returns a summary, keeping the main context clean — at the cost of information loss in the handoff. Critic/reflection adds a verification pass, valuable when checking is easier than generating (code tests, rubric scoring). Debate can surface counterarguments but often converges on confident consensus rather than truth, and multiplies cost.

```
cost ≈ sum over agents of tokens; latency ≈ critical path through dependency graph
benefit sources: parallelism, context isolation, specialisation, independent checking
failure multiplication: handoff loss, duplicated work, conflicting outputs, synthesis errors
```

Evidence from production systems favours simple patterns: a strong single agent with good tools, plus subagents for context-heavy parallel research, plus deterministic verification where possible. Elaborate agent societies usually underperform their cost.

## Diagram

```text
+------------------------------+
| Orchestrator                 |
+------------------------------+
                |
                v
+------------------------------+
| Worker subagents in parallel |
+------------------------------+
                |
                v
+------------------------------+
| Critic / reflection check    |
+------------------------------+
                |
                v
+------------------------------+
| Synthesis                    |
+------------------------------+
                |
                v
+------------------------------+
| Answer + cost accounted      |
+------------------------------+
```

## Worked example
Hypothetical: a research assistant answering market questions. Single-agent version reads sources sequentially, context fills with raw pages, quality degrades on broad questions. Orchestrator–worker version spawns three subagents researching competitor segments in parallel, each returning a structured summary with citations; the lead synthesises. Latency drops from 4 minutes to 90 seconds and answer completeness rises, at roughly 2.5× token cost. A critic pass checking citation support catches unsupported claims in 12% of drafts. The pattern earns its cost on broad questions; narrow factual questions still route to the single agent.

## Comparisons & trade-offs
| Pattern | Strength | Overhead/risk |
|---|---|---|
| Orchestrator–worker | Parallelism, coverage | Synthesis quality, cost |
| Subagents (context isolation) | Clean main context, focus | Handoff information loss |
| Critic/reflection | Error catching | Extra calls, critic blind spots |
| Debate | Counterarguments surfaced | Cost, false consensus |
| Single strong agent | Simple, cheap, coherent | Context limits, no parallelism |

## Failure modes & traps
- Multi-agent by default; coordination cost exceeds task complexity.
- Workers duplicating research because decomposition was vague.
- Synthesis step mangling or dropping worker findings.
- Critic sharing generator's blind spots, rubber-stamping errors.
- Unbounded spawning: subagents spawning subagents, cost explosion.
- No shared state discipline; agents contradict each other on facts.

## Practical playbook
Start single-agent with strong tools and measure failure classes; add patterns against specific failures — parallelism for latency/coverage, subagents for context isolation, critics for verifiable error classes. Bound the system: maximum agents, depth, total token budget, and per-worker scope with explicit output contracts (structured summaries, citations, confidence). Evaluate end-to-end against the single-agent baseline on success, latency, and cost per success; keep patterns that win on the metric that matters for the use case. Log the full agent tree for debugging, since failures hide in handoffs. Prefer deterministic verification (tests, validators, retrieval checks) over model critics where available; use critics with rubrics and different prompts or models to reduce shared blind spots.

Route by task breadth: narrow questions to single agent, broad research to orchestrated workers. This routing keeps average cost sane while reserving expensive patterns for tasks that benefit.

Human oversight design changes with agent count: reviewing one trajectory is feasible, reviewing a tree of twelve agents is not, so oversight shifts to checkpoints, budgets, and sampled audits. Design approval points at synthesis and before external actions, where a human sees consolidated state rather than raw agent chatter. As patterns mature, invest in trajectory visualisation that collapses worker detail into expandable summaries; without it, debugging and trust both suffer, and teams quietly disable the patterns they cannot inspect.

Cost attribution per pattern and task type should appear in product analytics, so expensive configurations are chosen deliberately rather than inherited from a prototype that never faced volume.

Shared blackboard state, where agents read and write a common structured workspace, reduces handoff loss but introduces contention and stale-read risks that need ownership rules per section.

## Interview follow-ups
**Q1: When do multi-agent patterns pay?** Parallelisable breadth, context isolation, independent verification — measured against single-agent baseline.
**Q2: Orchestrator–worker failure modes?** Vague decomposition, duplicated work, synthesis loss, cost multiplication.
**Q3: Critic/reflection value and limits?** Catches checkable errors; shares blind spots, adds cost; deterministic checks preferred.
**Q4: Debate — evidence?** Surfaces arguments but risks confident consensus; expensive, use selectively.
**Q5: Bounding multi-agent cost?** Agent/depth caps, token budgets, routing by task breadth, output contracts.

## Cheat sheet
- Patterns: orchestrator–worker, subagents, critic, debate.
- Benefits: parallelism, isolation, checking. Costs: tokens, handoffs, synthesis.
- Single strong agent is the baseline to beat.
- Bound agents, depth, budget; structured worker outputs.
- Route by breadth; deterministic verification over critics.
