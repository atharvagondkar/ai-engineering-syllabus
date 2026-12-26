---
title: Memory systems
group: Latest — Dec 2026 update
order: 248
---
# Memory systems

> L3. Context & memory engineering (2026)

## Definition

A memory system is the implemented infrastructure behind agent memory tiers: storage engines (vector, graph, key-value, relational, file/git-backed), write and read pipelines, scoping (user, session, agent, tenant), and privacy controls. Products and frameworks in this space include Mem0, Zep/Graphiti (temporal knowledge graphs), Letta (formerly MemGPT, OS-style memory management), and hand-rolled combinations of Postgres + pgvector + structured fact tables — which is what most production teams actually run.

## Intuition

Memory is a database problem wearing an AI costume. The questions are the classic ones: what is the schema, what are the indexes, who can read/write what, how do updates and deletes propagate, what is the latency budget on the read path that sits inside every agent turn. The AI-specific parts — extraction, consolidation, relevance ranking — sit on top of those answers. Teams that start with "throw it in a vector DB" rediscover why databases have schemas, the hard way, in production, with user data.

## How it works / Formal theory

Storage shapes and their strengths: key-value/relational for semantic facts (exact lookup by user/entity, constraints, transactions, easy deletion); vector indexes for episodic similarity search (fuzzy recall over transcripts and documents); graphs for entity relationships and temporal facts (who worked where, when — Graphiti-style bi-temporal edges with valid-from/valid-to); files/git for procedural memory and human-readable agent notes (diffable, reviewable, portable). Hybrid is normal: facts in Postgres, episodes embedded in pgvector in the same database, procedures in git.

```
read path (per turn, latency-critical):
  scope = (tenant, user, agent)          # enforced in query, not prompt
  facts = kv.get(scope, entities in message)          # exact, ~ms
  episodes = vector.search(scope, query_embedding, k=5)  # fuzzy
  rank, dedupe, budget to <= N tokens, inject with provenance labels
write path (async, off the turn):
  extract candidates -> validate -> consolidate (merge/supersede) -> store
```

Scoping is a security boundary: every record carries tenant/user/agent keys, every query filters on them, and tests verify cross-user retrieval returns nothing. Privacy controls: consent and purpose limitation (memory for support is not memory for advertising), retention TTLs, user-visible memory inspection/edit/delete surfaces, encryption at rest, and redaction of secrets/PII at write time so they never enter the store. Letta-style tiered management adds an OS analogy: main context as RAM, external stores as disk, the agent itself issuing memory operations — powerful, but agent-managed memory needs guardrails against it deleting or corrupting its own state.

Latency and cost budgets: memory reads sit on every turn, so target tens of milliseconds and a hard token cap on injection (e.g. ≤1,500 tokens); extraction/consolidation run async with a cheaper model. Eval memory separately: recall accuracy on seeded facts, stale-fact rate, cross-user leakage tests, and downstream task improvement with memory on vs off.

## Diagram

```text
  memory system loop:
  interaction --> [extract: fact/event + provenance + timestamp]
        --> [store: vector + structured, per-user ACL]
        --> [retrieve: relevance x recency x importance]
        --> inject into context (labelled, can be overridden)
  governance: user view/delete, expiry, poisoning defence
```

## Worked example

Hypothetical: a B2B copilot, 40k users across 900 tenants. Design: Postgres holds semantic facts (tenant_id, user_id, key, value, source, valid_from, superseded_by) and episodes with pgvector embeddings in the same DB — one system to back up, scope, and delete from. Read path: facts by entity match plus top-5 episodes, filtered by tenant+user, injected ≤1,200 tokens, p95 added latency 60 ms. Write path: async extraction with a small model, consolidation job nightly merging duplicates. A graph store was evaluated and rejected: relationship queries were rare, and Postgres joins covered them. Deletion: user request cascades facts + episodes by user_id, verified by a query returning zero rows, completed within the 30-day regulatory window in minutes. Memory-on vs off eval: repeat-question rate down 18%, CSAT up, stale-fact complaints tracked as a metric with a 0.5% ceiling.

## Comparisons & trade-offs

| Store | Strength | Weakness | Fits |
|---|---|---|---|
| Relational / KV (Postgres) | Scoping, transactions, deletion, exact lookup | No fuzzy recall alone | Semantic facts, preferences |
| Vector index (pgvector, dedicated) | Similarity recall over episodes/docs | Stale/contradictory hits, weak filtering at scale | Episodic memory |
| Temporal graph (Graphiti-style) | Relationships, valid-time facts | Operational complexity | Entity-rich, time-sensitive domains |
| File / git-backed | Human-readable, diffable, portable | No query engine, concurrency care | Procedural memory, agent notes |
| Managed memory product (Mem0, Zep, Letta) | Extraction/consolidation built in | Vendor lock-in, data residency questions | Fast start, standard needs |
| Hand-rolled hybrid | Control, one DB, fits existing stack | You build extraction/consolidation | Most production teams |

## Failure modes & traps

- Vector-only memory: no exact facts, no supersession, deletion by embedding similarity is not deletion.
- Scoping enforced in prompts ("only use memories for this user") instead of query filters — one injection away from cross-user leakage.
- Synchronous extraction on the turn path: latency and cost balloon; extraction belongs async.
- Injecting unbounded retrieved memory: 6k tokens of marginal recollections crowding the actual task. Hard token budget, ranked.
- No user-facing inspect/delete: privacy requests become engineering emergencies; regulators and users both expect controls.
- Secrets and PII written into memory because extraction was indiscriminate; redact at write, audit samples.

## Interview follow-ups

**Q1. Build or buy a memory system?** Buy for speed if data-residency and scoping requirements fit; build hybrid on Postgres when control, deletion guarantees, or existing infra dominate. Either way, eval recall and leakage yourself.

**Q2. Why not store all memory as embeddings?** Facts need exactness, updates, supersession, and provable deletion — relational strengths. Embeddings serve fuzzy episodic recall. Hybrid beats either alone.

**Q3. How do you guarantee tenant isolation?** Scope keys on every record, filters in every query, isolation tests in CI, and audit logs. Never prompt-level promises.

**Q4. Where does memory sit in the latency budget?** Read path synchronous but capped (tens of ms, token budget on injection); extraction and consolidation async off-turn.

**Q5. How do you eval a memory system?** Seeded-fact recall, stale-fact rate, cross-user leakage tests, deletion verification, and task-level A/B with memory on vs off.

## Cheat sheet

- Hybrid store: relational facts + vector episodes + git procedures; graph when relationships dominate.
- Scope (tenant/user/agent) enforced in queries; deletion cascades and is verified.
- Read path: fast, token-capped, provenance-labelled. Write path: async extraction/consolidation.
- Redact secrets/PII at write; user inspect/edit/delete is a feature, not a ticket.
- Eval recall, staleness, leakage, and downstream task gain — memory must earn its tokens.
