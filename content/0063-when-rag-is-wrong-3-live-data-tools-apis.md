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

## Deep dive — derivations, edge cases and decision rules

The choice between an index and an API is governed by a staleness probability, not by intuition about "real-time". Model changes to the underlying record as a Poisson process with rate $\lambda$ per minute. If an answer is served from a copy of age $A$ minutes, the probability that at least one change has occurred since the copy was taken — that the answer is stale — is

$$P(\text{stale}) = 1 - e^{-\lambda A}.$$

An index refreshed every $T$ minutes serves copies whose age averages $T/2$ and reaches $T$ just before refresh, so worst-case staleness is $1-e^{-\lambda T}$. A tool call replaces age with latency: the value is current as of the API read, and staleness only accrues during the seconds between read and user action. Caching a tool result with TTL $\tau$ reintroduces exactly the same formula with $A \le \tau$, which is the right way to set TTLs: choose the staleness probability you can tolerate, invert the formula, and get $\tau = -\ln(1-P_{\text{tol}})/\lambda$. Consistency requirements sit on top of this: read-your-writes (a user who just paid must see the payment) cannot be satisfied by any cache or index, only by reading the system of record or a replica with session consistency, and monotonic reads matter when a conversation quotes a balance twice and must not watch it go backwards.

Fan-out is the second derivation. A hybrid answer that calls $n$ APIs in parallel has latency set by the slowest, so if each call independently has a $1\%$ chance of exceeding two seconds, the chance at least one does is $1-0.99^n$ — already $9.6\%$ at $n=10$. Availability multiplies the same way: five dependencies at $99.9\%$ each give a composite near $99.5\%$ before your own service is counted, which is why tool-based designs need per-dependency timeouts, bulkheads, and a degradation answer that is honest rather than invented.

**Second worked example (hypothetical).** Inventory for a popular SKU changes at $\lambda = 0.2$ per minute. A vector index refreshed every 15 minutes serves worst-case copies with $P(\text{stale}) = 1-e^{-3} \approx 95\%$; even the average copy, aged 7.5 minutes, is stale with probability $1-e^{-1.5} \approx 78\%$. A tool call with a 30-second result cache caps staleness at $1-e^{-0.1} \approx 9.5\%$, and an uncached call is exact at read time. Sensitivity: if the SKU goes viral and $\lambda$ rises to $2$ per minute, the 30-second cache degrades to $1-e^{-1} \approx 63\%$ stale, so TTLs tuned in quiet periods silently fail during peaks — either adapt TTL to observed change rate or drop caching for hot items and accept the API load, budgeted against rate limits.

Edge cases are mostly about ambiguity. A write tool that times out has an unknown outcome: the payment may or may not have landed, and only an idempotency key plus a status read can resolve it; retrying blindly double-charges, and reporting failure may lie. Pagination hides state — "your recent transactions" from page one is not a complete answer, and the model must know a cursor exists. Clock skew between services makes "as of" timestamps misleading unless taken from the source system's response. Authorisation tokens expire mid-conversation, so a tool that worked at turn two can return 401 at turn nine; the recovery is re-authentication, not apology-and-invention. Rate limits return 429 with retry-after semantics that a chatty agent loop will violate unless the runtime, not the model, enforces backoff. And eventual consistency inside the source system itself means even the API can briefly disagree with a just-completed write.

Decision rules: route to tools whenever tolerable staleness $P_{\text{tol}}$ and change rate $\lambda$ imply a maximum copy age shorter than your index refresh interval; whenever data is per-user, permissioned, or actionable; and whenever read-your-writes is expected. Keep retrieval for static or slow reference material where $1-e^{-\lambda T}$ is negligible and citations matter. Set cache TTLs from the inverted formula per data class, enforce timeouts and retry budgets in the runtime, timestamp every live figure from the source, and predefine the degraded answer for each dependency before launch — "I can't check right now" is a designed state, not an improvisation.

### Sources

- OpenAI, "Function calling" guide — https://developers.openai.com/api/docs/guides/function-calling?api-mode=chat&site_locale=en
- Hardt, "The OAuth 2.0 Authorization Framework", RFC 6749 — https://www.rfc-editor.org/rfc/rfc6749

## Cheat sheet
- Live/personal/transactional → tools/APIs; static knowledge → RAG.
- User-scoped auth, typed params, timeouts, idempotent writes.
- Timestamp live figures; label provenance when mixing sources.
- Tool output is untrusted data, not instruction.
- Test routing as a first-class behaviour.
