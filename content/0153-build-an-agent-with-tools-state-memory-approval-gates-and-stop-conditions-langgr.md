---
title: Build an agent with tools, state, memory, approval gates and stop conditions (LangGraph or equivalent primitives)
group: TRACK C — AI Engineering (builder track)
order: 153
---
# Build an agent with tools, state, memory, approval gates and stop conditions (LangGraph or equivalent primitives)

## Definition
An agent is a control loop in which a language model repeatedly chooses an action — call a tool, ask a clarifying question, or finish — and the surrounding program, not the model, executes that action, records its result in explicit state, and decides whether the loop may continue. LangGraph expresses this as a directed graph: nodes are functions (model call, tool execution, human approval), edges are transitions (fixed or conditional on state), and a typed state object is threaded through every step and checkpointed. Memory is split into working state for the current run, episodic records of past runs, and long-term facts retrieved on demand; conflating them is the most common design error.

## Intuition
Think of the model as a bright but amnesiac contractor and the graph as the project manager with a clipboard. The contractor proposes; the manager checks budget, permissions, and whether the job is done. Every safeguard that matters — step limits, spend caps, approval before irreversible actions — lives in the manager's code, because a prompt instruction like "stop after five tries" is a request the model can forget, whereas a counter in state cannot be talked out of existing.

## How it works / Formal theory
State is a schema, e.g. `messages`, `step_count`, `budget_spent`, `pending_action`, `status`. Each node returns a partial update; reducers merge it (append for messages, overwrite for status, sum for cost). Conditional edges route on state: if the model emitted a tool call, go to the tool node; if `step_count >= max_steps` or cumulative cost exceeds the cap, go to a terminal node that summarises partial progress. Approval gates are interrupt points: the graph pauses, persists state via a checkpointer keyed by `thread_id`, and resumes when a human approves, edits, or rejects the pending action. Stop conditions should be layered:

```text
stop if: task_complete flag set by verifier
      OR step_count >= 25
      OR tokens_spent >= 200_000
      OR same tool+args repeated 3 times (loop detection)
      OR wall_clock > 10 min
      OR human rejects pending action
```

Memory writes deserve the same discipline: store facts with provenance and timestamp, retrieve by embedding similarity plus recency, and never let retrieved memory silently override current instructions — a stale "user prefers email" should not beat an explicit "call me".

## Diagram

```text
        +------------------ state (checkpointed) ------------------+
        | messages | step_count | budget_spent | pending_action   |
        +----^------------------------------------------^----------+
             | partial updates + reducers               | read
  user --> [model node] --tool call--> [approval gate?] --yes--> [tool node]
             ^    |                         | no/edit              |
             |    | finish                  v                      v
             |    +----> [verifier] --> done/continue        tool result
             +------------------------------------------------------+
  stop: steps/tokens/$/time cap, loop detector, human reject (in code)
```

## Worked example
Hypothetical: a support agent resolving refund requests. State caps: 12 steps, $0.50 model spend, refunds above $100 need approval. A typical run: classify intent (1 model call), fetch order (tool), check policy (retrieval), propose refund $140 → interrupt for approval → human approves → issue refund (tool, idempotency key = order id) → confirm to user. That is 3 model calls, ~9k tokens, roughly $0.03 at hypothetical mid-tier pricing. In testing, 4% of runs looped between order lookup and policy check; the repeated-call detector caught them at step 6 instead of burning all 12, halving wasted spend on failures.

## Comparisons & trade-offs
| Approach | Control | Flexibility | Failure surface |
|---|---|---|---|
| Single prompt, no tools | Total | Low; no live data | Hallucinated facts |
| Fixed pipeline (chain) | High, predictable cost | Medium; one path | Breaks on unexpected inputs |
| Graph agent with gates | High where it matters | High within rails | Loops, cost runaway if uncapped |
| Free-form ReAct loop | Low | Highest | Unbounded steps, hard to audit |

## Failure modes & traps
Looping without progress because tool errors are returned as vague text the model retries identically — return structured errors with a `retryable` flag and hint. State bloat: appending full tool outputs (a 50k-token document) to messages until context overflows; store references and summarise. Approval fatigue: gating every action trains humans to click approve blindly, so gate by irreversibility and amount. Memory poisoning: user-supplied text written to long-term memory later retrieved as trusted fact. Finally, no verifier: the model declaring "done" is not evidence; check the refund record exists before closing.

## Interview follow-ups
**Q: Why a graph instead of a while-loop around the model?** A: Checkpointing, interrupts, and conditional routing come free; a hand-rolled loop re-implements them badly. The graph also makes the state machine inspectable and testable node by node.
**Q: How do you bound cost?** A: Counters in state for steps, tokens, and dollars, checked on every edge transition, plus per-tool quotas. Caps trigger a graceful summary, not a crash.
**Q: Short-term vs long-term memory?** A: Working state is exact and ephemeral; long-term memory is retrieved, lossy, and needs provenance, expiry, and conflict rules against current instructions.
**Q: The agent keeps calling the same tool. Fix?** A: Hash tool name plus normalised arguments; after N repeats, force a different action or escalate, and improve the error message it is reacting to.
**Q: Where do approval gates belong?** A: Immediately before irreversible or high-value actions, with the exact payload shown to the approver, not a paraphrase.

## Implementation notes
Build the smallest useful version first: one model node, two or three tools, a step cap, and a checkpointer backed by SQLite or Postgres rather than in-memory storage, because in-memory checkpoints vanish exactly when you need them. Define state with a typed schema and explicit reducers from day one; ad-hoc dictionaries accumulate keys nobody dares delete. Stream intermediate events to the user interface — "checking order status", "waiting for approval" — since a silent agent that thinks for ninety seconds reads as broken even when it is working. Test the graph with a fake model that returns scripted tool calls: this verifies routing, caps, interrupts, and resume logic deterministically, without paying for inference or tolerating nondeterminism in unit tests. Reserve live-model tests for a small evaluation set run on prompt or model changes. Also decide early what happens on approval timeout: auto-reject after, say, 24 hours with a notification is safer than hanging forever, and the pending action should expire rather than execute stale. Finally, version the graph definition itself; a checkpoint created by graph v3 resumed under v4 needs a migration path or a clean failure with the run marked for manual review.

## Cheat sheet
- Model proposes, code disposes: execution, limits, and permissions live outside the prompt.
- State schema + reducers + checkpointer (`thread_id`) = resumable runs.
- Layered stops: completion verifier, steps, tokens, dollars, time, loop detection, human rejection.
- Gate by irreversibility × amount; show exact payloads.
- Idempotency keys on every mutating tool call.
- Memory needs provenance, timestamp, and override rules.
