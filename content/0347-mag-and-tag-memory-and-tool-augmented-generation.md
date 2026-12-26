---
title: "MAG and TAG: memory- and tool-augmented generation"
group: Latest — Dec 2026 update
order: 347
---
# MAG and TAG: memory- and tool-augmented generation

## Definition

Memory-Augmented Generation (MAG) and Tool-Augmented Generation (TAG) name two ways an LLM system reaches beyond its weights and the immediate prompt. MAG reads from and writes to persistent memory across sessions — user preferences, prior decisions, episodic summaries, profile facts — so generation is conditioned on accumulated state, not just the current conversation. TAG calls external tools at inference time — APIs, SQL databases, calculators, code execution, search — so generation is grounded in live, authoritative data rather than retrieved static text. Both sit alongside RAG in the augmentation taxonomy: RAG fetches documents, MAG fetches *remembered state*, TAG fetches *computed or live facts*. A production assistant typically routes each query (or sub-query) to some combination of the three.

## Intuition

Ask "what did we decide about the pricing experiment last week?" — no document corpus contains that; it lives in interaction history, so MAG. Ask "what is account 4471's current balance?" — no static document should answer that; it must be computed from the live ledger, so TAG. Ask "what does the refund policy say?" — RAG. Systems fail when one mechanism is stretched to cover another's job: stuffing balances into a vector index (stale, unauditable), or hoping the model remembers preferences it was never given a store for. The engineering skill is the router and the write policies, not the labels.

## How it works / Formal theory

**MAG architecture:** memory tiers — working memory (current context), episodic (summaries of past sessions), semantic/profile (distilled facts: "prefers concise answers", "team uses metric X"), and procedural (learned routines/skills). Write path: extract candidate facts after interactions, deduplicate and reconcile conflicts ("moved to Berlin" supersedes "lives in Pune"), stamp provenance and timestamps, apply retention/consent rules. Read path: retrieve relevant memories by embedding + recency + importance scoring, inject with clear framing so the model treats them as fallible recollection, not ground truth.

**TAG architecture:** tool registry with typed schemas; the model (or a planner) selects tools, emits structured arguments, a runtime validates permissions and executes, results return as observations, and the loop repeats until answerable. Key controls: least-privilege credentials per tool, idempotency keys for mutating calls, timeouts/retries, and result-size limits so a `SELECT *` cannot flood context.

**Routing:** classify the information need — static knowledge → RAG; user/session state → MAG; live/computed/authoritative → TAG; pure reasoning → none. Hybrid questions decompose: "Based on my usual risk tolerance (MAG), should I rebalance given today's prices (TAG) under the current policy (RAG)?"

## Diagram

```text
+--------------------------------------------------------------------+
| MAG and TAG: memory- and tool-augmented generation                 |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 1. RAG = documents, MAG = remembered state across sessions, TAG =  |
| live tools/APIs/SQL/code                                           |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 2. MAG needs write policy, conflict resolution, provenance,        |
| deletion                                                           |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 3. TAG needs typed schemas, least privilege, idempotency, approval |
| gates for mutations                                                |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 4. The router is a first-class component: log and evaluate its     |
| decisions                                                          |
+--------------------------------------------------------------------+
```


## Worked example (hypothetical)

Hypothetical support assistant, three consecutive user turns. (1) "What's your return window?" → RAG over policy docs, answer 30 days with citation. (2) "And for the order I placed yesterday?" → TAG: `get_order(user_id, latest)` returns order date and status; combined with the policy, compute days remaining — arithmetic in code, not in the model's head. (3) "Remember I prefer email updates, not SMS." → MAG write: profile fact stored with timestamp and source; next session's notifications respect it, and the user can inspect/delete it. If turn 2 were answered from a nightly-exported document index instead of the orders API, a same-day cancellation would produce a confidently wrong answer — the classic TAG-vs-RAG freshness trap.

## Comparisons & trade-offs

| Dimension | RAG | MAG | TAG |
|---|---|---|---|
| Source | Static document corpus | Accumulated interaction state | Live systems/APIs |
| Freshness | Index refresh cadence | Write-time | Real-time |
| Personalisation | None by default | Core purpose | Via account data |
| Auditability | Chunk citations | Provenance of stored facts | Tool-call logs |
| Key risk | Retrieval misses, staleness | False/poisoned memories, privacy | Excessive agency, wrong arguments |
| Cost driver | Indexing + retrieval | Extraction/reconciliation writes | API calls, latency chains |

## Failure modes & traps

- **Memory poisoning and false memories:** an extracted "fact" that was actually a hypothetical, a joke, or another person's detail gets stored and then confidently recalled. Mitigate with extraction confidence, user-visible memory, and easy deletion.
- **Stale memory presented as current:** preferences and roles change; memories need timestamps, decay, and conflict resolution, plus phrasing that allows correction.
- **Tool misuse:** wrong arguments, unnecessary mutating calls, or chaining tools to exfiltrate data. Schema validation, permission scoping and approval gates for irreversible actions are non-negotiable.
- **Router errors:** sending a live-data question to RAG yields stale answers; sending a policy question to a tool yields whatever the API returns, uninterpreted. Log routing decisions and evaluate them as their own component.
- **Privacy leakage across users:** memory retrieval without strict tenant isolation is a breach; test with cross-user probes.

## Interview follow-ups

**Q: How do you decide what gets written to memory?** A: Explicit user requests always; implicit facts only above an extraction-confidence threshold, excluding sensitive categories unless consented. Every write carries provenance and is user-inspectable and deletable.

**Q: MAG vs simply keeping a long conversation history?** A: History is verbatim, unbounded and session-bound; memory is distilled, deduplicated, cross-session and queryable. History also cannot forget selectively, which privacy rules may require.

**Q: How do you evaluate a TAG system?** A: Tool-selection accuracy, argument correctness, task completion, and recovery after tool errors — with mocked tools including failure injection, not just happy-path APIs.

**Q: A query needs all three — how do you orchestrate?** A: Decompose into sub-questions, route each, then synthesise with source attribution per claim so memory-derived, tool-derived and document-derived statements are distinguishable.

## Cheat sheet

- RAG = documents, MAG = remembered state across sessions, TAG = live tools/APIs/SQL/code.
- MAG needs write policy, conflict resolution, provenance, deletion; recall is fallible.
- TAG needs typed schemas, least privilege, idempotency, approval gates for mutations.
- The router is a first-class component: log and evaluate its decisions.
- Never answer live authoritative questions from a static index.
