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

## Deep dive — derivations, edge cases and decision rules

Compaction is a rate–distortion problem: you are encoding a transcript into fewer tokens while minimising distortion on the future decisions that transcript must support. That framing clarifies what to keep. Verbatim preservation is warranted for low-entropy, high-consequence items — identifiers, numbers, user constraints, exact error strings — because paraphrase destroys them and they are cheap to store. Narrative reasoning, by contrast, compresses well into conclusions plus pointers, because future steps rarely need the path, only the destination and the evidence. Tool outputs sit at the extreme: they are bulky, mostly irrelevant after consumption, and re-fetchable, so a stub recording what was queried, what matched, and where the full result lives captures nearly all future value at a tiny fraction of the tokens. A simple accounting makes the trade explicit:

$$\text{value density} = \frac{P(\text{needed again}) \times \text{cost of re-deriving}}{\text{tokens retained}}$$

and compaction keeps items in decreasing density until the token budget $B$ is met, exactly like a cache eviction policy where the working set is future reasoning.

Work through a hypothetical coding agent debugging a payment service. At step 52 its transcript holds 178,000 tokens in a 200,000 window: 118,000 in tool outputs (logs, file dumps, test runs), 38,000 in reasoning and discussion, 14,000 in recent turns, 8,000 in system and tools. Compaction stubs tool outputs down to 6,000 tokens of references, summarises older reasoning into a 7,000-token brief with a decisions table, keeps the last 14,000 verbatim, and leaves the prefix untouched: about 35,000 tokens, a fivefold reduction, with per-call input cost falling roughly 80%. Sensitivity check: suppose the brief is written more aggressively at 3,000 tokens to squeeze further. The extra saving is 4,000 tokens per call — small against 35,000 — but if the shorter brief drops the reason a particular retry policy was rejected, the agent may re-propose it and burn six steps rediscovering the objection, each step re-sending the whole context. One avoided re-derivation loop pays for thousands of tokens of brief. The optimum is therefore not maximum compression; it is compression up to the point where re-derivation risk starts rising, which usually means generous briefs and ruthless tool-output pruning.

Failure modes follow from summarisation being model output. Constraints phrased negatively — never deploy on Fridays, do not email the client — are exactly what paraphrase drops, because they read as absence of content. Numbers mutate: a threshold of 0.85 becomes 0.8, a port changes digit, and later steps fail mysteriously. Summary-of-summary drift compounds across repeated compactions, each pass smoothing away another qualifier, until the brief describes a task nobody asked for. Compacting at a moment of confusion crystallises the confusion into authoritative-looking state. Cache economics punish frequent small compactions: each rewrite invalidates the cached prefix after the edit point, so compacting every few steps can cost more than the tokens saved. And a brief without artifact references forces the agent to either trust conclusions blindly or redo the work to verify them.

Rules with numbers attached: if history passes roughly 60–70% of the window, or a phase boundary arrives, then compact in one batch rather than dribbling edits. If an item is an identifier, number, or user constraint, then copy it verbatim into a pinned section — never paraphrase. If tool outputs exceed half the transcript, then stub them with re-fetch references before summarising any reasoning. If the agent cannot restate goal, constraints, and next step correctly after compaction, then re-compact from stored history with a stricter template instead of continuing. If the same fact has survived two compactions, then promote it to a durable progress file outside the transcript. If subagents can absorb exploration bulk, then delegate first and compact only what still accumulates.

### Sources

- Anthropic, Effective context engineering for AI agents: https://www.anthropic.com/research/effective-context-engineering-for-ai-agents
- MemGPT: Towards LLMs as Operating Systems: https://arxiv.org/abs/2310.08560

## Cheat sheet

- Trigger at 60–70% window or phase boundaries; target 5–20× on tool-log bulk.
- Brief = decisions, constraints (verbatim), state, artifacts with refs, next steps.
- Prune tool results to stubs; re-fetch detail by reference when needed.
- Batch compaction to protect prompt-cache prefixes.
- Probe after compacting: goal, constraints, next step must survive intact.
