---
title: Conversation/state management
group: TRACK C — AI Engineering (builder track)
order: 138
---
# Conversation/state management

> C4. LLM application engineering [P1/L3]

## Definition
Conversation and state management is how an LLM application remembers what has happened across turns: message history, summarised context, user profile and preferences, task state such as slots filled in a booking flow, tool results, and long-term memory retrieved when relevant. Because model APIs are stateless, the application owns state and decides what portion of it enters each prompt within the context window.

## Intuition
The model has no memory; it has a prompt. Everything it appears to remember was placed in front of it by your code. State management is therefore an editorial decision repeated every turn: include too little and the assistant forgets the user's name and goal; include everything and costs balloon, latency grows, and stale or contradictory details mislead the model. Good state design separates verbatim recent history, compressed older context, structured task state, and durable user facts.

## How it works / Formal theory
Short-term state is the recent message list, truncated or windowed by tokens. When history exceeds budget, older turns are summarised into a compact brief, ideally preserving decisions, entities, and open questions, with the summary itself versioned. Structured state — a JSON object of slots, preferences, and workflow stage — is maintained by application code and injected as context, which is more reliable than hoping the model extracts it from prose. Long-term memory stores facts or embeddings in a database and retrieves relevant items per turn, with write policies deciding what is worth storing. Token accounting governs all of it:
```
prompt_tokens = system + state_summary + retrieved_memory + recent_history + tool_results
```
must stay below the context limit with room reserved for output. Concurrency matters: simultaneous messages, retries, and multi-device access need ordering and idempotency so state does not fork. Privacy rules govern retention, user visibility, correction, and deletion of stored memory.

## Diagram

```text
+--------------------------+
| Conversation turns       |
+--------------------------+
              |
              v
+--------------------------+
| State store per session  |
+--------------------------+
              |
              v
+--------------------------+
| Summary + recent history |
+--------------------------+
              |
              v
+--------------------------+
| Prompt assembly          |
+--------------------------+
              |
              v
+--------------------------+
| Reply, state updated     |
+--------------------------+
```

## Worked example
Hypothetical: a travel-planning assistant runs conversations averaging 40 turns. Sending full history costs about 18,000 input tokens by the final turns. The application instead keeps the last 8 turns verbatim, a rolling summary of earlier turns capped at 600 tokens, and a structured trip object — destinations, dates, budget, travellers — updated by tool calls. Average prompt size falls to about 4,500 tokens, cost per conversation drops roughly 70%, and evaluation shows task completion unchanged, because decisions live in the structured object rather than being re-derived from prose each turn. A bug where the summary dropped a visa constraint is fixed by pinning constraints in structured state, never only in summaries.

## Comparisons & trade-offs
| Strategy | Strength | Weakness | Use when |
|---|---|---|---|
| Full history every turn | Perfect recall, simple | Cost/latency growth, context overflow | Short conversations |
| Sliding window | Bounded cost | Forgets early context abruptly | Chat with local coherence needs |
| Rolling summarisation | Compact long memory | Summary errors, dropped details | Long task conversations |
| Structured task state | Reliable, inspectable, editable | Schema design per workflow | Bookings, forms, agents |
| Retrieval over past messages | Scales to very long history | Retrieval misses, complexity | Personal assistants, support |
| Persistent user memory | Personalisation across sessions | Privacy, staleness, consent duties | Opt-in products with controls |

## Failure modes & traps
- **Summary drift:** each summarisation loses or alters details; pin critical facts in structured state.
- **Stale memory:** last year's address or preference asserted as current; timestamp facts and confirm before acting.
- **Cross-user leakage:** state keyed incorrectly or cached prompts shared between users; isolate by authenticated identity and test.
- **Context overflow mid-task:** tool results plus history exceed limits and the API errors; budget tokens with headroom and degrade gracefully.
- **Memory poisoning:** user or injected content stores false facts that later turns trust; validate writes and show users their memory.
- **No deletion path:** retained conversations and memories without retention limits or erasure support.

## Interview follow-ups
**Q1: How do you handle a conversation longer than the context window?** Recent turns verbatim, older turns summarised, critical state structured, and retrieval for specific recall — with token budgeting throughout.
**Q2: Structured state versus prose history?** Structured state for anything the workflow depends on; prose for nuance. Code should not parse its own state out of chat text.
**Q3: What belongs in long-term memory?** Durable, user-approved facts and preferences with timestamps and deletion controls — not every utterance.
**Q4: Two messages arrive simultaneously. State handling?** Serialise per conversation or use versioned state updates with conflict detection; never let turns fork silently.
**Q5: How do you evaluate state management?** Multi-turn task scenarios measuring completion, contradiction rate, and cost per conversation as history grows.

## Cheat sheet
- The model is stateless; your application is the memory.
- Recent verbatim + summary + structured state + retrieved facts.
- Pin constraints and decisions in structured state, not summaries.
- Budget prompt tokens with output headroom every turn.
- Timestamp memories; support correction and deletion.
- Isolate state per user; test for cross-user leakage.

## Practical checklist
Define state schemas and retention periods before building chat features, including what is stored, where, and for how long. Instrument prompt token counts by component so cost growth is visible per conversation. Create long-conversation test scenarios that exceed the context window and verify behaviour at the boundary. Give users a way to view and delete stored memory where the product keeps any; trust and regulation both point the same way.
