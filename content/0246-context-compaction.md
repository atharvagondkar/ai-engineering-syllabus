---
title: Context compaction
group: Latest — Dec 2026 update
order: 246
---
# Context compaction

> L3. Context & memory engineering (2026)

## Definition

Context compaction is reducing a growing conversation or agent transcript into a smaller representation — summaries, extracted facts, state objects, references to stored artifacts — so work can continue within window, cost, and attention limits without losing what future steps need. It is the deliberate counterpart to context rot: instead of letting history accumulate until quality decays or the window overflows, you compress on your terms, at chosen moments, preserving decisions and state while discarding raw bulk.

## Intuition

A long agent run is a project meeting that never ends: hour three, nobody remembers what was decided in hour one, and the transcript is mostly tool logs. Compaction is writing the meeting notes — decisions, open questions, current state, pointers to documents — and clearing the whiteboard. Done well, the agent gets sharper after compaction; done badly (a vague paragraph summary), it forgets the constraint that mattered and repeats finished work.

## How it works / Formal theory

Strategies, often combined: (1) Rolling summarisation — when history exceeds a threshold (e.g. 60–70% of window), summarise older turns into a structured brief, keep recent turns verbatim. (2) Structured state extraction — maintain a typed state object (goal, decisions[], constraints[], artifacts[], open_questions[]) updated incrementally; the transcript can then be dropped aggressively because state carries what matters. (3) Tool-result pruning — replace bulky results with compact stubs ("searched 1,240 records; 12 matched; ids in artifact_7") keeping references for re-fetch. (4) Subagent isolation — delegate exploration to subagents that return summaries, so raw bulk never enters the main context. (5) Retrieval-on-demand — store history externally, retrieve relevant slices when needed instead of carrying all of it.

```
trigger: tokens(history) > 0.65 * window  OR  step boundary (phase change)
compact(history) -> {brief: decisions, state, constraints, artifacts, next_steps}
keep: system prompt, brief, last K turns verbatim, pinned facts
compression_ratio = tokens_before / tokens_after   (target 5-20x on tool logs)
```

KV-cache awareness: prompt caching rewards stable prefixes. Compaction rewrites history, invalidating cache for everything after the edit point — so compact at phase boundaries, keep the system/tools prefix untouched, and place the compacted brief where it becomes the new stable prefix for subsequent calls. Frequent small compactions can cost more in cache misses than they save in tokens; batch them.

Quality control: summaries are model output and can hallucinate or drop constraints. Mitigations — structured templates forcing decisions/constraints/open-items sections, verbatim preservation of numbers, ids, and user-stated constraints (copy, do not paraphrase), and post-compaction sanity checks (can the agent state the goal and constraints correctly?). For coding agents, a progress file in the repo (plan, done, next) survives compaction and even session restarts.

## Diagram

```text
  context compaction:
  history grows --> [summarise old turns: decisions, facts, open
                     items kept; chatter dropped]
        --> [keep recent turns verbatim] --> continue in budget
  risks: summary loses exact ids/numbers -- pin critical facts
  outside the summary; test task success pre/post compaction
```

## Worked example

Hypothetical: a research agent at step 38, transcript 165k tokens of a 200k window, accuracy visibly slipping — it re-searches a source from step 9. Compaction triggers: tool results pruned to stubs with artifact references (saves 90k), older reasoning summarised into a brief with findings table, decisions, and open questions (12k), last 6 turns kept verbatim (9k), system/tools prefix untouched (6k). New context ≈ 27k tokens, a 6× reduction. The agent resumes, cites findings from the brief, re-fetches one artifact by reference when it needs exact wording, and finishes in 9 more steps. Cost per subsequent call drops ~80%, and the re-search loop disappears because the brief lists sources already covered.

## Comparisons & trade-offs

| Strategy | Preserves | Loses | Best for |
|---|---|---|---|
| Rolling summary | Gist, decisions if templated | Exact wording, numbers | Long chats, research |
| Structured state object | Typed facts, constraints | Narrative nuance | Task agents, workflows |
| Tool-result pruning + refs | Recoverability via re-fetch | Immediate detail | Tool-heavy agents |
| Subagent isolation | Main-context cleanliness | Summary fidelity | Exploration, search |
| External memory + retrieval | Everything, on demand | Simplicity; retrieval misses | Very long horizons |
| Truncate oldest turns | Recent context | Early constraints — dangerous | Almost never alone |
| Progress file (repo/docs) | Survives sessions | Needs discipline to update | Coding agents |

## Failure modes & traps

- Summarising away constraints: "never email the client directly" paraphrased into oblivion. Copy constraints, numbers, and ids verbatim into pinned sections.
- Compacting too late: rot already degraded the decisions you are summarising. Trigger at 60–70% of window or at phase boundaries.
- Compacting too often: cache invalidation and summary-of-summary degradation. Batch at natural boundaries.
- Briefs that record conclusions without evidence pointers; later steps cannot verify or cite. Keep artifact references.
- Losing the distinction between user instructions, model inferences, and tool facts in the summary — provenance matters for trust.
- No post-compaction check: the first sign of a bad brief is repeated or contradictory work ten steps later.

## Interview follow-ups

**Q1. When do you trigger compaction?** At a token threshold (60–70% of window), at phase boundaries, or when rot symptoms appear (repeated work, forgotten constraints) — whichever comes first.

**Q2. Summary vs structured state?** State objects preserve typed facts and constraints reliably; prose summaries preserve reasoning gist. Serious agents use both: state for facts, brief for narrative, refs for detail.

**Q3. How does compaction interact with prompt caching?** Rewriting history invalidates cached prefixes after the edit point. Keep system/tools prefix stable, compact in batches, and let the brief become the new stable prefix.

**Q4. How do you verify compaction quality?** Structured templates, verbatim constraints/numbers, artifact references, and a post-compaction probe: the agent restates goal, constraints, and next step; mismatch triggers re-compaction from stored history.

**Q5. Subagents vs compaction — which first?** Subagent isolation prevents bulk entering the main context; compaction cleans what accumulates anyway. Prevention first, compaction as the safety net.

## Cheat sheet

- Trigger at 60–70% window or phase boundaries; target 5–20× on tool-log bulk.
- Brief = decisions, constraints (verbatim), state, artifacts with refs, next steps.
- Prune tool results to stubs; re-fetch detail by reference when needed.
- Batch compaction to protect prompt-cache prefixes.
- Probe after compacting: goal, constraints, next step must survive intact.
