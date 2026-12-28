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

## Deep dive — derivations, edge cases and decision rules

**Mechanism: full-history replay costs quadratically.** Because the model is stateless, sending the whole conversation each turn means turn $t$ carries every previous exchange. If each exchange adds $a$ tokens and the fixed system prompt is $s$ tokens, prompt size at turn $t$ is $s + a(t-1)$, and cumulative input tokens over $T$ turns are:

$$\sum_{t=1}^{T} \big(s + a(t-1)\big) = Ts + a\frac{T(T-1)}{2}$$

The quadratic term is the argument for state management in one line: conversation length, not turn count alone, drives cost and latency, and the most expensive turns are the last ones, where the user is most invested. Summarisation converts the quadratic into roughly linear growth by capping history at a summary plus a verbatim window, but introduces a new failure process: each rewrite of the summary can drop or distort a fact. If a given fact survives each summarisation with probability $r$, after $k$ rewrites it survives with probability $r^k$ — summarisation is lossy compression applied repeatedly to its own output. Structured state avoids both failure modes for facts the workflow depends on: slots, constraints, and decisions stored as data are neither re-billed as prose every turn nor subject to summariser drift, and code can validate them.

**Second worked example (hypothetical).** A coaching assistant runs 60-turn conversations; each exchange adds 300 tokens and the system prompt is 800. Full replay costs $60 \times 800 + 300 \times \frac{60 \times 59}{2} = 48{,}000 + 531{,}000 = 579{,}000$ input tokens per conversation, with the final prompt at $800 + 300 \times 59 = 18{,}500$ tokens. A capped design — system 800, rolling summary 600, last 10 exchanges verbatim at 3,000 — never exceeds 4,400 tokens per turn, so cumulative cost is at most $60 \times 4{,}400 = 264{,}000$ tokens, a saving of at least 54%. Sensitivity: if exchanges average 600 tokens instead, full replay rises to $48{,}000 + 600 \times 1{,}770 = 1{,}110{,}000$ tokens, while keeping only the last 5 exchanges verbatim holds the same 4,400 cap and the same 264,000 ceiling — the capped design's cost is insensitive to verbosity, the replay design's is not. Summary fidelity: at $r = 0.98$ per rewrite, a constraint mentioned in turn 2 survives 10 rewrites with probability $0.98^{10} \approx 0.82$, so roughly one conversation in five loses it unless it is pinned in structured state.

**Edge cases and failure modes.** Summaries silently drop negations and constraints — "no peanuts" becomes "discussed food preferences" — which is why constraints belong in structured state. Contradictory user statements need recency and explicit correction handling, not two facts coexisting in memory. Long-term memory written without user consent, or never expired, creates privacy and staleness liabilities; a remembered preference from last year can be wrong today. Concurrent messages from two devices fork the history unless turns are serialised or state is versioned. Tool results stored verbatim bloat state and can re-inject stale or malicious content every turn. Deletion requests must reach summaries and embeddings, not only raw messages.

**Decision rules.** Budget prompt tokens explicitly per turn — for example system, summary, structured state, retrieved memory, and recent history each with a cap — and alert when any component grows past its allocation. Keep the last 6–10 exchanges verbatim, summarise older turns, and pin decisions, constraints, and identifiers in structured state that code owns. Trigger summarisation by token count, not turn count. Store long-term facts only with a write policy: durable, user-visible, timestamped, and deletable, with expiry for anything time-sensitive. Evaluate state handling on multi-turn scenarios measuring task completion and contradiction rate at turn 40, not only turn 3, because the quadratic cost and summary drift both appear late.

### Sources
- [OpenAI conversation state guide](https://developers.openai.com/docs/guides/conversation-state?api-mode=chat)
- [LangGraph documentation](https://langchain-ai.github.io/langgraph/)

## Cheat sheet
- The model is stateless; your application is the memory.
- Recent verbatim + summary + structured state + retrieved facts.
- Pin constraints and decisions in structured state, not summaries.
- Budget prompt tokens with output headroom every turn.
- Timestamp memories; support correction and deletion.
- Isolate state per user; test for cross-user leakage.

## Practical checklist
Define state schemas and retention periods before building chat features, including what is stored, where, and for how long. Instrument prompt token counts by component so cost growth is visible per conversation. Create long-conversation test scenarios that exceed the context window and verify behaviour at the boundary. Give users a way to view and delete stored memory where the product keeps any; trust and regulation both point the same way.
