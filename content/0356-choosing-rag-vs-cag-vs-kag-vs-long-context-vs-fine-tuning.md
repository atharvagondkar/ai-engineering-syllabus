---
title: Choosing RAG vs CAG vs KAG vs long-context vs fine-tuning
group: Latest — Dec 2026 update
order: 356
---
# Choosing RAG vs CAG vs KAG vs long-context vs fine-tuning

## Definition

This is the architecture-selection problem for giving an LLM knowledge it does not have in weights. The candidate mechanisms: **RAG** (retrieve relevant chunks from an index at query time), **CAG** (preload a bounded corpus into a cached context prefix), **KAG** (schema-constrained knowledge graph with logical-form reasoning over structured facts plus chunks), **long-context stuffing** (put everything in the prompt per query, no cache engineering), and **fine-tuning** (bake behaviour/knowledge into model weights via training). They are not mutually exclusive — production systems layer them — but each has a regime where it dominates and regimes where it fails expensively.

## Intuition

Ask four questions about the knowledge: How big is it? How fast does it change? What shape are the questions (lookup, thematic, multi-hop, arithmetic, behavioural)? What must be auditable? A 60k-token stable manual with 500 queries/day is CAG territory. Ten million churning documents with per-user permissions is RAG. Typed facts with joins and compliance audit is KAG (or text-to-SQL). "Answer in our house style with our refusal behaviour" is fine-tuning, because that is behaviour, not knowledge. Most architecture mistakes come from using a knowledge mechanism to fix a behaviour problem, or vice versa.

## How it works / Formal theory

Decision variables and rough thresholds:

```
Corpus tokens N vs context window W:
  N < 0.5W, low churn, uniform ACLs        -> CAG / long-context candidate
  N >> W or high churn or per-user ACLs    -> RAG
Question shape:
  pinpoint lookup                          -> RAG (hybrid + rerank)
  thematic / corpus-wide                   -> GraphRAG/RAPTOR summaries, or CAG if fits
  multi-hop typed joins + arithmetic       -> KAG / text-to-SQL + RAG fallback
  style/format/refusal behaviour           -> fine-tuning (SFT/DPO), not retrieval
Update cadence:
  minutes-hours                            -> RAG incremental / TAG tools
  weekly-monthly                           -> CAG re-preload viable
  knowledge must be in weights (offline)   -> fine-tuning with refresh plan
```

Cost comparison per query, schematically: RAG ≈ retrieval + prefill(top-k tokens); CAG ≈ decode over N cached positions (cheap prefill, pricier attention, resident KV memory); long-context ≈ prefill(N) every query; fine-tuning ≈ training amortised + plain inference, but knowledge refresh means retraining and facts in weights are unauditable and hard to delete. Audit needs push toward RAG/KAG with citations; latency pushes toward CAG/fine-tuning; freshness pushes toward RAG/TAG.

## Diagram

```text
+--------------------------------------------------------------------+
| Choosing RAG vs CAG vs KAG vs long-context vs fine-tuning          |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 1. Size/churn/ACLs/question-shape/audit decide                     |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 2. CAG: N < ~0.5W, stable, uniform access                          |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 3. KAG/text-to-SQL: typed joins + arithmetic + audit               |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 4. Layer mechanisms; assign each sub-problem to the mechanism that |
| fits it                                                            |
+--------------------------------------------------------------------+
```


## Worked example (hypothetical)

Hypothetical three scenarios. (A) Employee handbook, 90k tokens, updates monthly, 2,000 queries/day, same access for all staff → CAG: one cached prefix, no retrieval misses, re-preload monthly; verify context-rot probes at depth. (B) Support knowledge base, 3M documents, hourly updates, customer-specific entitlements → RAG with hybrid search, reranking and ACL filtering; CAG impossible on size and permissions, fine-tuning impossible on freshness. (C) Financial QA over structured filings with ratio calculations and audit requirements → KAG/text-to-SQL for typed facts and arithmetic, RAG over filing text for narrative context, fine-tuning only for answer format. One company, three correct architectures — the corpus and question shape decide, not fashion.

## Comparisons & trade-offs

| Mechanism | Corpus size | Freshness | Audit/citations | Behaviour change | Main cost |
|---|---|---|---|---|---|
| RAG | Unbounded | Minutes | Strong (chunk IDs) | No | Index + retrieval quality |
| CAG | Fits window | Re-preload per change | Weak–moderate | No | KV memory, context rot |
| KAG | Schema-bound | Graph update pipeline | Strong (evidence paths) | No | Schema + extraction |
| Long-context | Fits window | Immediate | Weak | No | Per-query prefill |
| Fine-tuning | Baked in | Retrain | None | Yes — its purpose | Training + regression risk |

## Failure modes & traps

- **Fine-tuning for facts:** facts in weights cannot be cited, updated surgically, permissioned, or deleted on request; the model will still hallucinate around them. Fine-tune behaviour, retrieve facts.
- **RAG for behaviour:** no retriever fixes tone, format or refusal policy; that is prompting or fine-tuning.
- **CAG past its regime:** corpus creep beyond the window, per-tenant caches multiplying memory, stale prefixes after updates.
- **KAG without schema stability:** if the domain's entities/relations churn monthly, schema maintenance eats the benefit; start with RAG and add structure where questions demand joins.
- **Single-mechanism dogma:** refusing to layer (e.g. RAG + fine-tuned reader, CAG hot set + RAG long tail) leaves quality or cost on the table.

## Interview follow-ups

**Q: Walk me through choosing for a new use case.** A: Size the corpus against the window, measure churn and ACL granularity, classify question shapes from real examples, state audit needs, then cost each candidate per query at expected volume. Prototype the top two on a labelled question set.

**Q: When does fine-tuning beat RAG outright?** A: When the gap is behaviour — format, style, tool-use patterns, domain reasoning routines — or when latency/offline constraints forbid retrieval and knowledge is stable. Even then, RAFT-style training often combines both.

**Q: How do you layer CAG and RAG?** A: CAG for the stable hot core (policies, manuals), RAG for the long tail and fresh content; route or merge with source labels, and watch total context budget.

**Q: What evidence would flip your choice?** A: Corpus growth past window headroom, churn increase, ACL requirements appearing, measured context-rot failures, or per-query cost crossing the alternative at real volume. Name the flip conditions in the design doc.

## Cheat sheet

- Size/churn/ACLs/question-shape/audit decide; fashion does not.
- CAG: N < ~0.5W, stable, uniform access. RAG: big, churning, permissioned.
- KAG/text-to-SQL: typed joins + arithmetic + audit. Fine-tuning: behaviour, not facts.
- Layer mechanisms; assign each sub-problem to the mechanism that fits it.
- Cost per query at real volume, with named flip conditions.
