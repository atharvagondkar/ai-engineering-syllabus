---
title: Supervisor / orchestrator–worker architecture
group: Latest — Dec 2026 update
order: 313
---
# Supervisor / orchestrator–worker architecture

## Definition

A supervisor (orchestrator–worker) architecture places one coordinating agent in charge: it decomposes a task, delegates subtasks to specialist worker agents — often with narrower prompts, tools or models — collects their results, verifies and synthesises the final answer. Workers do not talk to each other or to the user; all communication funnels through the supervisor, which owns the plan, the budget and the final output.

## Intuition

A film director does not operate every camera. She briefs specialists, reviews takes, and decides what makes the cut. The gain is parallelism and specialisation: a research worker, a data worker and a writing worker can run concurrently with fit-for-purpose models. The cost is the funnel: everything workers learn must be compressed into reports the supervisor reads, and every decision waits on the supervisor's next turn. If the supervisor is weak, you have built a committee chaired by the least capable member.

## How it works / Formal theory

The loop: supervisor plans and emits subtask briefs (objective, inputs, output schema, budget); workers execute in isolated contexts, possibly in parallel; supervisor inspects results against criteria, re-delegates gaps, and synthesises. Two quantities govern whether this beats one strong agent. Cost multiplier: total tokens = supervisor planning + Σ worker tokens + synthesis, commonly 2–5× a single-agent run. Context funnel: worker findings of, say, 20k tokens must compress to a 1–2k report, losing detail the supervisor might need — mitigate with structured reports, citations to artifacts, and letting the supervisor request drill-downs.

```text
cost_total = cost_supervisor(plan + review + synthesis) + Σ cost_worker(i)
latency    = plan + max(worker latencies, if parallel) + synthesis
win condition: quality_gain > cost_multiplier penalty
               AND subtasks are parallelisable or need distinct tools/models
```

Worker design matters more than supervisor cleverness: narrow scope, explicit output schema, own tool permissions, and a hard step budget. The supervisor needs verification criteria per subtask, not vibes — otherwise it rubber-stamps fluent worker output.

## Diagram

```text
+--------------------------------------------------------------------+
| Supervisor / orchestrator-worker architecture                      |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 1. Supervisor plans, delegates, verifies, synthesises              |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 2. Expect 2-5x tokens; demand eval-proven quality gain             |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 3. Parallelism + specialisation are the wins                       |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 4. Briefs carry schema, budget and done-criteria                   |
+--------------------------------------------------------------------+
```


## Worked example

Hypothetical: "Assess whether to enter market X" split across three workers — market sizing, competitor scan, regulatory scan — each on a mid-tier model with search tools, supervised by a frontier model. Parallel workers finish in 90 seconds versus a hypothetical 4 minutes serially for one agent doing all three. Token cost is 3.1× the single-agent baseline, but on a 30-question eval the supervised version scores 82% rubric pass versus 71% single-agent, mainly because regulatory details stop being crowded out of one context. The same architecture on simple factual questions scores identically at 3× cost — so routing sends only multi-part research to the supervisor pattern.

A practical sizing rule: start with two or three workers, not eight. Each added worker multiplies supervisor review tokens and the chance of contradictory findings, while parallelism gains flatten once the longest worker dominates latency. Instrument per-worker latency, token spend, rejection rate and how often the supervisor actually uses each worker's findings in synthesis; a worker whose output is routinely ignored or re-done should be merged back into the supervisor or given a sharper brief. Also decide failure policy in advance: if one worker times out, does the supervisor synthesise with a labelled gap, retry once, or abort? Choosing during an incident guarantees the worst option.

## Comparisons & trade-offs

| Pattern | Control | Parallelism | Cost vs single | Failure shape |
| --- | --- | --- | --- | --- |
| Single strong agent | One context | None | 1× | Context overflow, tool confusion |
| Supervisor–worker | Centralised | High | 2–5× | Supervisor bottleneck, funnel loss |
| Swarm/handoffs | Distributed | Low–medium | 1.5–3× | Loops, unclear ownership |
| Deterministic workflow | Code | As designed | ~1× | Rigidity when task varies |
| Hierarchical supervisors | Tree | High | 4–10× | Budget/context dilution down tree |

## Failure modes & traps

- **Supervisor as bottleneck:** serial review of every worker step; delegate outcomes, not micro-steps.
- **Context funnel loss:** worker nuance compressed away; require structured findings with evidence links.
- **Rubber-stamp synthesis:** supervisor merges contradictory worker reports without noticing; add explicit conflict checks.
- **Cost blindness:** no per-worker budgets, so one worker's research spiral eats the task budget.
- **Workers too broad:** "research everything" briefs recreate the single-agent problem three times in parallel.
- **No baseline comparison:** adopting the pattern without evaling one strong agent on the same tasks — often the single agent wins on cost-adjusted quality.

## Interview follow-ups

**Q1. When does supervisor–worker beat one strong agent?** Parallelisable subtasks, distinct tool/permission needs, or context that overflows one window — proven on an eval, not assumed. Otherwise the cost multiplier buys nothing.

**Q2. How do you brief a worker?** Objective, inputs, constraints, output schema, budget, and what "done" means. A brief you could hand a contractor without a meeting.

**Q3. How does the supervisor verify?** Per-subtask criteria: schema checks, citation resolution, numeric recomputation, and targeted re-delegation when a criterion fails.

**Q4. What model for supervisor vs workers?** Supervisor usually the strongest reasoner (planning/synthesis errors are costliest); workers sized to their subtask, often cheaper models with good tools.

**Q5. How do you cap cost?** Per-worker token/step budgets, a task-level cap the supervisor tracks, and early termination returning partial synthesis with gaps labelled.

## Deep dive — derivations, edge cases and decision rules

### Amdahl, order statistics, and the synthesis funnel

Supervisor latency obeys Amdahl's law with a twist. If planning and synthesis take serial time $T_s$ and worker time $T_w$ parallelises across $k$ workers, ideal latency is $T_s + T_w/k$ only when workers are equal; real latency is $T_s + \max_i T_{w,i}$, and the maximum of $k$ heavy-tailed worker times grows with $k$. For worker times with mean 60 seconds and an exponential tail, $E[\max]$ for $k = 3$ is about $60 \times H_3 \approx 110$ seconds, and for $k = 8$ about $60 \times H_8 \approx 163$ seconds — adding workers past the point where subtasks stop shrinking buys tail latency, not speed. Cost moves the other way: total tokens are supervisor planning plus $\sum_i$ worker tokens plus synthesis reading every report, so cost grows at least linearly in $k$ while latency gains flatten, and the synthesis term grows with report length, punishing verbose workers twice.

$$T(k) = T_{\text{plan}} + \max_i T_{w,i} + T_{\text{synth}}(k), \qquad C(k) = C_{\text{sup}} + \sum_i C_{w,i} + C_{\text{synth}}(k)$$

The funnel is the quality constraint. Workers exploring 20k tokens each must compress findings into reports the supervisor can read; compression ratio $\rho$ trades detail against supervisor context, and errors compound multiplicatively: if decomposition is right with probability $p_d$, each worker succeeds with $p_w$, and synthesis faithfully integrates with $p_s$, end-to-end success is bounded near $p_d \cdot p_w^k \cdot p_s$ when every subtask is essential — at $p_w = 0.95$ and $k = 6$, worker reliability alone caps success at 74%. Redundancy or verification must therefore scale with $k$: spot-checking, duplicate workers on critical subtasks with voting, or supervisor drill-down into artifacts.

### A second quantified example (hypothetical)

Hypothetical: a due-diligence supervisor splits a target company into financials, legal exposure, technology, and market workers. Planning takes 20 seconds, workers average 150 seconds with the slowest at 260, synthesis takes 45 seconds: total about 325 seconds versus a single agent's measured 11 minutes, a $2\times$ latency gain at $3.4\times$ token cost. Rubric pass rate rises from 68% to 84% on a 50-case eval, driven by legal details no longer being crowded out. Sensitivity check: expanding to eight workers by splitting each domain in two cuts mean worker time to 90 seconds but the maximum only falls to about 210, synthesis reading eight reports rises to 70 seconds, and total latency improves merely to ~300 seconds while cost reaches $5.1\times$ and pass rate stalls at 85% — the funnel, not worker capacity, is now binding. If instead the four workers' reports are capped at 800 structured tokens with artifact links, synthesis drops to 30 seconds and pass rate holds, showing report discipline beats worker count. If the task were a single factual lookup, the same machinery would score identically to one agent at $3.4\times$ cost, so a complexity router gates the pattern.

### How supervisor systems degrade

Decomposition failure is upstream of everything: subtasks that overlap waste budget on duplicate findings, subtasks with gaps produce confident syntheses missing a whole dimension, and neither is visible in worker-level metrics. Supervisor sycophancy — accepting worker reports uncritically because they are fluent and structured — turns verification into ceremony; criteria-based checks and occasional adversarial drill-downs keep it real. Contradiction handling decides quality in practice: when two workers disagree, a supervisor that averages or picks the more confident phrasing manufactures error, while one that spawns a targeted verification subtask converts disagreement into information. Budget blow-ups arrive via re-delegation loops, where the supervisor repeatedly finds reports insufficient and respawns workers without a global step or cost cap.

### Decision rules

- If subtasks are essential and $p_w^k$ falls below your success target, then add verification or redundancy before adding workers.
- If $T_{\text{plan}} + T_{\text{synth}}$ already exceeds half of single-agent latency, then parallelism cannot rescue the design; simplify or stay single-agent.
- If worker reports exceed about 1,000 tokens each, then impose structured caps with artifact links; synthesis cost and funnel loss grow with verbosity.
- If two workers contradict on a material claim, then spawn a verification subtask rather than letting synthesis arbitrate by fluency.

### Sources

- [Anthropic — How we built our multi-agent research system](https://www.anthropic.com/engineering/multi-agent-research-system)
- [Anthropic — Building effective agents](https://www.anthropic.com/engineering/building-effective-agents)

## Cheat sheet

- Supervisor plans, delegates, verifies, synthesises; workers stay isolated.
- Expect 2–5× tokens; demand eval-proven quality gain.
- Parallelism + specialisation are the wins; funnel loss is the tax.
- Briefs carry schema, budget and done-criteria.
- Always benchmark against one strong agent before adopting.
