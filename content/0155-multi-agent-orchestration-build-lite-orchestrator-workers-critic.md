---
title: Multi-agent orchestration build-lite (orchestrator + workers + critic)
group: TRACK C — AI Engineering (builder track)
order: 155
---
# Multi-agent orchestration build-lite (orchestrator + workers + critic)

## Definition
Multi-agent orchestration splits a task among specialised model instances coordinated by an orchestrator: workers execute bounded subtasks (research, drafting, code, data extraction) and a critic reviews outputs against explicit criteria before acceptance. "Build-lite" means implementing this with plain functions and message passing in one process — an orchestrator loop, worker prompts with distinct tools, and a critic prompt with a rubric — rather than adopting a heavy framework. The pattern earns its keep only when subtasks are genuinely parallelisable or need conflicting perspectives.

## Intuition
One generalist doing everything in a single context eventually drowns in its own notes. A small team with a lead who assigns work, specialists who return compact deliverables, and a reviewer who did not write the draft mirrors how human teams manage complexity. The catch is identical too: coordination overhead, duplicated work, and meetings about meetings. If a single agent with good tools solves it, the team is theatre.

## How it works / Formal theory
The orchestrator decomposes the goal into subtasks with acceptance criteria, dispatches workers (in parallel where independent), collects structured results, and routes them to the critic. The critic scores against a rubric — factual grounding, completeness, format — and either accepts, requests a targeted revision, or escalates. Bound the loop: maximum rounds (e.g. 3), per-worker token budgets, and a global deadline. Communication is through typed artefacts, not free-form chat:

```text
TaskSpec  {id, objective, inputs, output_schema, budget_tokens}
Result    {id, artefact, evidence_refs[], confidence, open_questions[]}
Critique  {id, verdict: accept|revise|reject, issues[{severity, location, fix}]}
```

Context isolation is the real benefit: each worker sees only its subtask, so a researcher's 40k tokens of sources never pollute the writer's context; only distilled findings cross the boundary. Shared state lives in the orchestrator's store with versioning, so two workers cannot silently overwrite each other's output.

## Diagram

```text
                     +--------------+
        task ------> | orchestrator |  plan, budget, merge
                     +--+----+----+--+
            subtask A   |    |    |   subtask C
              +---------v+ +-v----v-+ +---------+
              | worker A | |worker B| | worker C|  narrow tools each
              +----+-----+ +---+----+ +----+----+
                   +---- drafts --+----+
                                v
                           [ critic ] --revise--> orchestrator
                                | pass
                                v  final answer + audit trail
```

## Worked example
Hypothetical: producing a competitor briefing. Orchestrator spawns three research workers in parallel (pricing, product, hiring signals), each capped at 15k tokens and returning claim-plus-source rows. A writer worker drafts from accepted rows only. The critic checks every claim has a source reference and flags two unsupported statements; one revision round fixes them. Wall-clock: parallel research took ~90 s versus ~4 min sequentially; total tokens were 1.6× a single-agent attempt, but unsupported-claim rate in evaluation fell from 11% to 3% (hypothetical figures).

## Comparisons & trade-offs
| Architecture | Latency | Cost | Quality lever | Risk |
|---|---|---|---|---|
| Single agent | Lowest | Lowest | Prompt + tools | Context dilution |
| Orchestrator + workers | Low if parallel | 1.5–3× tokens | Specialisation, isolation | Decomposition errors |
| + critic loop | +1 round-trip | +30–60% | Catches unsupported claims | Critic rubber-stamps |
| Debate / voting ensemble | High | n× | Variance reduction | Correlated errors persist |

## Failure modes & traps
Orchestrator as bottleneck: it re-reads everything, negating isolation — pass references and summaries. Critic sycophancy: same model, same prompt family, approving fluent nonsense; give the critic the rubric, the evidence, and instructions to find faults, and calibrate it on labelled examples. Infinite revision loops when criteria are vague ("make it better") — criteria must be checkable. Workers duplicating research because decomposition overlapped. Error compounding: a wrong subtask result treated as ground truth downstream; carry confidence and evidence with every artefact. Finally, cost blow-up from unbounded fan-out — cap workers and budgets in code.

## Interview follow-ups
**Q: When is multi-agent worth it?** A: Parallelisable subtasks, context isolation needs, or genuinely different tools/permissions per role. Otherwise a single agent is cheaper and easier to debug.
**Q: How do you stop the critic rubber-stamping?** A: Rubric with checkable criteria, evidence required per claim, adversarial framing, and measured critic precision/recall on labelled cases.
**Q: How do workers communicate?** A: Typed artefacts via orchestrator-owned state; no direct free-form messaging, which is unauditable.
**Q: A worker returns garbage. Then what?** A: Schema validation first, critic second, bounded retry with the critique attached, then escalation with partial results.
**Q: How do you evaluate the system?** A: End-task success and cost per success, plus per-role metrics: decomposition coverage, worker accuracy, critic catch rate.

## Implementation notes
Start with roles as prompt-plus-tool configurations in a single codebase, not separate services; distribution adds failure modes before it adds value. Give each worker a narrow tool set matching its role — the researcher searches, the writer does not — which shrinks both error surface and prompt size. The orchestrator should be the most capable model you can afford, since decomposition quality caps everything downstream, while workers can often be smaller and cheaper models tuned to their subtask. Persist every TaskSpec, Result, and Critique with ids so a failed run can be replayed role by role; when quality drops, you need to know whether decomposition, execution, or criticism degraded. Set a global deadline and degrade gracefully: if the critic round would exceed it, ship the best accepted draft with caveats noted rather than nothing. Measure against the single-agent baseline on the same evaluation set, including cost per successful task; multi-agent systems that cannot beat that baseline on numbers are organisational cosplay. A useful middle ground is a single agent plus a critic pass, which captures much of the quality gain at a fraction of the coordination cost.

## Cheat sheet
- Orchestrator decomposes; workers execute bounded specs; critic checks a rubric.
- Typed artefacts (TaskSpec/Result/Critique), never free-form inter-agent chat.
- Context isolation is the point; summaries cross boundaries, raw dumps do not.
- Cap rounds, fan-out, per-worker and global budgets in code.
- Expect 1.5–3× token cost; demand a measured quality gain for it.
