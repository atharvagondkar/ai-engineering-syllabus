---
title: When RAG is wrong (3): live data → tools/APIs
group: TRACK B — AI foundations, LLMs, RAG, agents & evals
order: 63
---
# When RAG is wrong (3): live data → tools/APIs

> B5. Search, RAG and knowledge systems [P0/L2, P1/L3]

## Definition
When the needed information is live, personal, or transactional — account balances, order status, inventory, prices, availability — retrieval over indexed documents is the wrong mechanism. Tools and APIs fetch current state from systems of record at request time, and can also perform actions. RAG answers from copies; tools answer from the source, with freshness, authorisation, and side effects handled by the underlying system.

## Intuition
A printed timetable cannot tell you whether today's train is delayed. Indexing a snapshot of account balances into a vector store would be stale within minutes and a security hazard besides. Some questions are lookups against living systems, and the correct architecture calls those systems rather than searching documents about them.

## How it works / Formal theory
The model is given tool definitions — name, description, parameter schema — and emits structured calls; the runtime executes them with the user's credentials, returns results as context, and the model composes the answer. Routing decides per question: static knowledge to retrieval, live state to tools, actions to tools with confirmation. Hybrid answers combine both: policy from documents, account state from API, merged with clear provenance.

```
staleness tolerance: if acceptable age < index refresh interval -> use API
tool call contract: typed params, auth context, timeout, idempotency key for writes
answer must distinguish: retrieved policy (dated) vs live state (timestamped)
```

Tool results are untrusted input in the security sense: an API response or third-party feed containing instructional text must be treated as data. Authorisation is enforced by the API using end-user identity, never a broad service account that bypasses per-user permissions. Caching live data reintroduces staleness deliberately, with TTLs matched to tolerance — seconds for balances, minutes for inventory, hours for reference rates.

## Diagram

```text
+---------------------------+
| Question needs live state |
+---------------------------+
              |
              v
+---------------------------+
| Tool/API call with auth   |
+---------------------------+
              |
              v
+---------------------------+
| Timestamped result        |
+---------------------------+
              |
              v
+---------------------------+
| Answer cites live value   |
+---------------------------+
```

## Worked example
Hypothetical: a banking assistant initially RAG-indexes nightly account snapshots. Users ask "did my salary arrive?" and get yesterday's answer with confident phrasing; complaints and a compliance finding follow. Redesign: balance and transaction questions route to the core banking API with user-scoped tokens, policy questions stay on retrieval, and answers timestamp live figures ("as of 10:42"). Accuracy on state questions becomes effectively exact, snapshot indexing is deleted, and a whole class of stale-answer incidents disappears. The model did not improve; the mechanism finally matched the data's nature.

## Comparisons & trade-offs
| Dimension | RAG over documents | Tools/APIs |
|---|---|---|
| Freshness | Index refresh bound | Real-time from source |
| Personal data | Risky to index | Fetched per user, authorised |
| Actions | Impossible | Writes with confirmation/idempotency |
| Availability | Index always up | Depends on source systems |
| Citations | Document spans | API response + timestamp |
| Failure mode | Stale/wrong chunk | Tool error, timeout, wrong params |

## Failure modes & traps
- Indexing personal or transactional data into a shared vector store.
- Tool calls executed with over-privileged service credentials.
- Model inventing tool parameters (account numbers, dates) instead of asking or fetching.
- No timeout/fallback when the API is down; assistant hangs or hallucinates state.
- Write actions without confirmation, idempotency, or audit trail.
- Mixing live and retrieved facts without labelling, so users cannot judge freshness.
- Tool output treated as instruction, enabling injection via third-party data.

## Practical playbook
Classify question types by data nature during design: static knowledge, slow-changing reference, live state, and actions each get a mechanism and freshness budget. Build tools as thin, well-typed wrappers over existing APIs with strict parameter validation, user-scoped auth, timeouts, retries only where idempotent, and structured errors the model can explain. Test routing explicitly: a labelled set of questions that must go to tools, must go to retrieval, and must combine both, gated in CI like any other behaviour. Design degradation: when a live system is unavailable, say so and offer the last known value only if policy permits and it is clearly timestamped. Log tool calls with parameters and outcomes for audit, redacting secrets, and alert on error-rate or latency shifts in dependent systems.

Also mind cost and rate limits: chatty tool use can hammer downstream APIs, so cache reference data, batch calls where possible, and set per-conversation tool budgets. For write tools, require explicit user confirmation showing exact parameters, and make the confirmation part of the evaluated flow, not an afterthought. These controls convert tool use from a demo trick into a production capability that compliance can approve.

## Interview follow-ups
**Q1: RAG or API for account balance?** API with user-scoped auth; balances are live personal state, indexing them is stale and unsafe.
**Q2: How do you route between retrieval and tools?** Classify intent/data nature, model tool selection with constrained schemas, test routing on labelled sets.
**Q3: Tool API down — behaviour?** Degrade honestly: state unavailability, offer timestamped cached value only if policy allows, never invent state.
**Q4: Security of tool execution?** End-user credentials, least privilege, parameter validation, confirmation and idempotency for writes, audit logs.
**Q5: Combining policy and live state in one answer?** Retrieve policy, fetch state, label provenance and timestamps for each part.

## Cheat sheet
- Live/personal/transactional → tools/APIs; static knowledge → RAG.
- User-scoped auth, typed params, timeouts, idempotent writes.
- Timestamp live figures; label provenance when mixing sources.
- Tool output is untrusted data, not instruction.
- Test routing as a first-class behaviour.
