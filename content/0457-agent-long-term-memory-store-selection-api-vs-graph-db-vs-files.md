---
title: Agent long-term memory store selection: API vs graph DB vs files
group: Latest — Dec 2026 update
order: 457
---
# Agent long-term memory store selection: API vs graph DB vs files

> L3. Context & memory engineering (2026)

## Definition

Long-term memory store selection is the decision about where an agent's persistent memory physically lives — a hosted memory API, a graph database, a vector store, a relational database, or plain files — given what the agent must remember, how it will be retrieved, and what privacy, latency, cost, and operability constraints apply. The crucial separation is between memory policy and memory store. Policy decides what is worth remembering, when to write, when to consolidate, and when to forget. The store decides how those records are indexed, queried, secured, backed up, and migrated. Confusing the two produces the common failure of buying a sophisticated store and then filling it with unfiltered conversation transcripts that no retrieval method can rescue.

## Intuition

Think of the store as a filing system and the policy as an archivist. A vector store is a cabinet organised by resemblance: ask for things like this. A graph database is a wall of index cards joined by string: ask what connects to what, through which relationships. Plain files are a notebook: transparent, diffable, and trivially portable, but searched by scanning or by simple text matching. A hosted memory API hires someone else to run the cabinet, including extraction and consolidation, at the price of control and portability. None is universally best. The right question is which queries your agent actually makes. If recall is mostly "find past facts semantically similar to this situation", vectors fit. If recall is "which people, projects, and constraints relate to this entity, and how have they changed", a graph fits. If memory is small, human-auditable, and edited by hand, files may beat both.

## How it works / Formal theory

Model each memory record with fields that any store should preserve: content, type (episodic event, semantic fact, procedural preference), scope (user, tenant, task), provenance, timestamps, confidence, and expiry. Retrieval then combines signals. A typical hybrid score is:

$$score = \alpha \cdot sim(q, m) + \beta \cdot recency(m) + \gamma \cdot importance(m) + \delta \cdot graph\_proximity(q, m)$$

where $sim$ is embedding cosine similarity, recency decays with age, importance is assigned at write time or learned from use, and graph proximity rewards records connected to entities in the query. Different stores make different terms cheap. Vector stores make $sim$ fast via approximate nearest-neighbour indexes. Graph databases make proximity and multi-hop traversal fast, and represent contradictions as competing edges with validity intervals. Files make exact inspection, version control, and grep-style retrieval fast, with embedding search bolted on only if needed. Hosted APIs bundle extraction, deduplication, and ranking, so the terms exist but are tuned by the vendor.

Write policy matters as much as read performance. Writing everything inflates storage and poisons recall with stale or contradictory records; writing too little makes memory useless. Sound policies extract candidate facts, check for duplicates and conflicts against existing records, merge or supersede rather than append blindly, and record provenance so a wrong memory can be traced and deleted. Consolidation periodically compresses episodic records into semantic summaries. Forgetting is a feature: expiry dates, decay, and explicit deletion for privacy requests must propagate to indexes, backups, and derived summaries, which is far easier if records carry stable identifiers and scope tags from the start.

Capacity planning is straightforward arithmetic. If each user generates $w$ retained records per day of average size $s$ bytes, storage after $d$ days for $U$ users is approximately $U \times w \times s \times d$, before indexes and replication. Embedding indexes add a vector per record; graph stores add edges per relationship. Latency budgets must include retrieval plus reranking plus the tokens injected into context, because retrieved memory is paid for again as prompt tokens on every call. Migration cost is the hidden term: exporting records with provenance and relationships intact is easy from files and relational tables, harder from a proprietary API whose extraction logic you cannot reproduce.

## Diagram

```text
Conversation / task events
          |
          v
  Write policy: extract, dedupe, resolve conflicts
          |
          v
 +--------+--------+---------+----------+
 | Files  | Vector | Graph   | Hosted   |
 | (md/   | store  | DB      | memory   |
 |  JSON) |        |         | API      |
 +--------+--------+---------+----------+
          |
          v
  Retrieval: similarity + recency + importance
             + graph proximity, then rerank
          |
          v
  Bounded memory block injected into context
```

## Worked example

Hypothetical figures. A support agent serves 20,000 users. Policy retains 5 records per user per day, averaging 400 bytes of text. After 180 days, records total 20,000 × 5 × 180 = 18 million, raw text about 7.2 GB. Embeddings at 1,536 dimensions in float32 add roughly 6 KB per record, or about 108 GB before index overhead — fifteen times the text. Quantised or lower-dimensional embeddings cut this sharply, which is why embedding choice is a capacity decision, not only a quality one. On the read side, injecting the top 10 memories at roughly 100 tokens each adds 1,000 prompt tokens per call; at a hypothetical USD 3 per million input tokens and 1 million calls per month, that is USD 3,000 monthly for memory context alone, before caching effects. If a graph store instead returns 4 precise records totalling 400 tokens for entity-centred queries, the same traffic costs about USD 1,200 and leaves context room for the task. The lesson is not that graphs always win; it is that recall precision has a token price, and store selection should be evaluated on recall quality per injected token, latency at the 95th percentile, and monthly cost together, using the same memory feature prototyped on two stores.

## Comparisons & trade-offs

| Store | Strengths | Weaknesses | Best fit |
|---|---|---|---|
| Plain files | Transparent, diffable, portable, zero infra | Weak semantic search, concurrency limits | Small scale, human-edited memory |
| Vector store | Fast semantic recall, mature tooling | Poor relationship and temporal reasoning | Similarity-driven recall |
| Graph DB | Relationships, multi-hop, validity intervals | Modelling effort, fewer managed options | Entity-rich, evolving facts |
| Relational + vectors | Transactions, filters, one system to run | Graph traversals are awkward | Most production defaults |
| Hosted memory API | Fast start, bundled extraction | Lock-in, opaque policy, data residency | Prototypes, small teams |

## Failure modes & traps

Storing raw transcripts and calling it memory; retrieval then returns verbose, contradictory chunks. Ignoring conflict resolution, so old and new preferences both surface and the model picks arbitrarily. No scope isolation, letting one tenant's memories leak into another's context — a privacy incident, not a bug. No deletion path, so erasure requests cannot be honoured across indexes and summaries. Over-retrieval: injecting twenty memories because the store can, diluting attention and inflating cost. Evaluating stores on vendor demos rather than your own recall test set with labelled relevant records. Finally, choosing a store before deciding the write policy, then discovering the schema cannot express expiry, provenance, or supersession.

## Interview follow-ups

**1. Vector store or graph database for agent memory?** Depends on the dominant query. Similarity recall favours vectors; relationship, temporal, and multi-hop questions favour a graph; many systems use relational storage with vector indexes and add graph structure only where entities demand it.

**2. What should never be written to long-term memory?** Secrets, transient task state, unverified inferences presented as facts, and anything without a retention purpose. Write policy should require provenance, scope, and expiry.

**3. How do you handle contradictory memories?** Supersede with validity intervals rather than deleting history silently: mark the old record invalid from a timestamp, keep provenance, and retrieve the currently valid record.

**4. How would you compare two stores fairly?** Prototype the identical memory feature and write policy on both, run a labelled recall set, and compare recall quality, injected tokens, latency percentiles, cost, and operability including backup and deletion.

**5. When are plain files the right answer?** When memory is small, human-auditable, edited in review, and portability matters more than semantic search — for example a coding agent's project notes under version control.

## Mastery check

- State your write, consolidation, and forgetting policies independently of any store.
- Compute storage and injected-token cost for a given user count, write rate, and retention period.
- Design a labelled recall evaluation that could justify migrating stores.
- Show how a deletion request propagates through records, indexes, and summaries.

## Sources

- Stanislav Beliaev, LinkedIn post: https://www.linkedin.com/posts/stasbel_12-open-source-repos-that-give-your-ai-agents-activity-7536763852093554688-cP7V
