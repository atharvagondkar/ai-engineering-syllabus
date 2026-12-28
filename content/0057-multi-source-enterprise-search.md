---
title: Multi-source/enterprise search
group: TRACK B — AI foundations, LLMs, RAG, agents & evals
order: 57
---
# Multi-source/enterprise search

> B5. Search, RAG and knowledge systems [P0/L2, P1/L3]

## Definition
Multi-source or enterprise search retrieves across many repositories — documents, tickets, chat, CRM, code, wikis, databases — through one interface, respecting each source's permissions, freshness, and structure. It combines connectors, unified indexing or federated querying, cross-source ranking, and deduplication, so a question finds the best evidence wherever it lives.

## Intuition
Company knowledge is scattered across a dozen systems, each with its own search box and vocabulary. Enterprise search is the single librarian who knows every room. The hard part is not querying twelve indexes; it is deciding that a two-week-old ticket outweighs a polished but stale wiki page, without showing either to someone unauthorised.

## How it works / Formal theory
Two architectures: centralised indexing, where connectors copy content into one index with unified chunking, embeddings, and ACL metadata; and federated search, where queries fan out to source systems' own APIs and results merge. Centralised gives consistent ranking, hybrid search, and reranking, but requires connector maintenance, ACL sync, and data-residency care. Federated keeps data in place and permissions native, but ranking across sources is guesswork and latency is bounded by the slowest source.

```
cross-source ranking signals: relevance x authority(source, author) x freshness x popularity
normalise scores per source before fusion; raw BM25/vector scores are not comparable
RRF across source lists: score = sum 1/(60+rank_in_source)
```

Source authority weighting encodes organisational truth: the policy system outranks chat, the CRM outranks a spreadsheet export. Freshness decay differs by source — tickets decay in weeks, policies on version change. Deduplication collapses the same document mirrored in three systems, keeping the authoritative copy. Query routing can skip irrelevant sources (code questions to repos, people questions to directory) to cut latency and noise.

## Diagram

```text
+------------------------+
| Query                  |
+------------------------+
             |
             v
+------------------------+
| Fan out to sources     |
+------------------------+
             |
             v
+------------------------+
| Per-source retrieval   |
+------------------------+
             |
             v
+------------------------+
| Normalise + fuse ranks |
+------------------------+
             |
             v
+------------------------+
| Unified ranked results |
+------------------------+
```

## Worked example
Hypothetical: an employee asks, "What is the current process for vendor onboarding exceptions?" Sources return a 2023 wiki page, a 2025 policy PDF, three recent tickets, and a chat thread. Naive merged ranking puts the wiki first because it matches keywords densely. With authority weighting (policy system highest), freshness decay, and duplicate collapse, the 2025 policy ranks first, a recent ticket showing the exception workflow second, and the wiki is labelled superseded. Answer accuracy on a 200-question enterprise set rises from 61% to 79% after weighting and ACL-aware indexing, with zero permission leaks in canary tests.

## Comparisons & trade-offs
| Architecture | Strength | Weakness |
|---|---|---|
| Centralised index | Unified ranking, hybrid+rerank | Connector/ACL sync burden |
| Federated fan-out | Data stays put, native ACLs | Incomparable scores, latency |
| Hybrid (index + federate) | Balance for sensitive sources | Most moving parts |
| Per-source assistants | Deep source optimisation | User must know where to ask |
| Graph over entities | People/project relationships | Build and governance effort |

## Failure modes & traps
- Ranking chat chatter above authoritative policy because of keyword density.
- ACLs lost in connector sync, exposing restricted sources.
- Stale mirrors outranking updated originals; no version lineage.
- Slowest source dictating latency with no timeout or partial results.
- Duplicate copies filling top-k, crowding out diverse evidence.
- Connectors silently failing, so a source quietly disappears from results.
- Treating all sources as equally trustworthy in citations.

## Practical playbook
Onboard sources one at a time with a per-source quality gate: connector reliability, ACL fidelity verified by canary documents, freshness lag, and recall on source-specific labelled queries. Define authority and freshness parameters with content owners, not by engineering guess, and revisit them when organisations restructure. Build cross-source evaluation queries whose answers live in known sources, including questions where the obvious source is wrong or stale, to test weighting. Monitor connector health as production infrastructure with alerting on sync lag and error rates; a dead connector is an outage users experience as "search got worse". Present provenance clearly in results and citations — source system, author, date, version status — so users can judge authority themselves.

Plan for source-specific structure: tickets have status and resolution fields, code has symbols and paths, CRM records have owners and stages. Flattening everything to plain text throws away the fields that make ranking and filtering precise. A unified schema with common fields plus source-specific extensions preserves both. Finally, negotiate data-processing terms per source early; employee chat and email carry privacy expectations that differ from document libraries, and retrofitting consent and retention is painful.

User experience details decide adoption: show which sources were searched, offer source filters for power users, and explain empty results ("no results in sources you can access") without revealing restricted content. Saved searches, alerts on new documents matching a query, and feedback buttons per result turn enterprise search from a lookup tool into a knowledge system that improves with use. Feed that feedback into authority weights and connector priorities, closing the loop between user behaviour and ranking quality.

## Interview follow-ups
**Q1: Centralised versus federated?** Centralised for ranking quality and hybrid search; federated when data cannot move or ACLs are too dynamic; often hybrid.
**Q2: How do you rank across sources?** Normalise per-source scores, fuse with RRF, weight by authority and freshness defined with owners.
**Q3: Permissions across sources?** ACL metadata synced into index, query-time entitlement filters, canary tests per source.
**Q4: Duplicate documents everywhere?** Near-duplicate clustering, keep authoritative copy, link mirrors.
**Q5: One source is slow/down?** Timeouts with partial results, circuit breakers, health dashboards; never block the whole answer.

## Deep dive — derivations, edge cases and decision rules

### Making scores from different sources comparable

Each source ranks by its own logic: a wiki by BM25 over long pages, a ticket system by recency-weighted text match, chat by thread activity, a CRM by field-weighted relevance. Their raw scores live on unrelated scales, so merging by score is meaningless; merging by rank is the standard escape. Reciprocal rank fusion assigns each result $\sum_s 1/(60+\text{rank}_s)$, which needs no calibration and degrades gracefully when a source returns nothing. Its weakness is that it treats a source's first result as equally valuable regardless of whether that source is authoritative for the query — rank fusion alone cannot know that the policy system should beat chat for a compliance question. That knowledge enters as a per-source, possibly per-query-type prior weight $w_s$:

$$\text{score}(d) = w_{s(d)} \sum_s \frac{1}{60+\text{rank}_s(d)} \times \text{freshness}(d) \times \text{authority}(d)$$

with freshness typically an exponential decay whose half-life is source-specific — weeks for tickets, effectively infinite for a versioned policy until superseded — and authority capturing author or system trust. Learning these weights from click or outcome data is possible but treacherous, because position bias means users click what is shown first, and naive learning amplifies whatever ranking already exists. Centralised indexing sidesteps some of this by embedding everything into one space with one chunker, making scores genuinely comparable, at the price of copying data and synchronising ACLs; federated search keeps data and permissions native but forces rank-level fusion and inherits the slowest source's latency, so tail latency is set by the worst connector, not the average.

Deduplication is a ranking issue, not housekeeping: the same document mirrored in a wiki, a drive and a chat attachment can occupy three of the top five slots, crowding out distinct evidence and making the answer look triply-confirmed when it rests on one source.

### Sensitivity analysis (hypothetical)

Hypothetically, evaluate eight sources on 600 labelled enterprise questions. The best single source reaches recall@10 of 0.58; naive rank fusion across all eight reaches 0.79; adding authority and freshness weights reaches 0.84, with most of the gain concentrated in questions where a stale wiki page previously outranked a recent ticket. Query routing that skips irrelevant sources cuts p95 latency from 900 ms to 420 ms — the federated tail was dominated by two slow connectors — while costing half a recall point when the router misclassifies. Sensitivity to the fusion constant is mild between 30 and 100, but authority weights are sharp: doubling the chat weight because chat is voluminous drops accuracy on policy questions by 6 points, since fluent recent chatter outranks the governing document. The lesson is that volume is not authority, and any weight learned from raw engagement will systematically favour the chattiest source unless the training signal is correctness-based.

### Edge cases and failure analysis

Permission models differ per source — group ACLs here, sharing links there, record-level ownership in the CRM — and the unified layer must map them all without widening access; a connector that indexes with a service account and forgets per-item ACLs turns enterprise search into a data-breach engine. Freshness signals lie: a page edited yesterday to fix a typo looks newer than the policy it contradicts. Deleted source content lingering in a central index is the federated-versus-centralised risk in concrete form. Vocabulary mismatch is source-shaped — engineers write error codes in tickets, customers describe symptoms in chat — so a single query formulation under-serves both, and per-source query adaptation may be needed. People and expertise questions ("who knows about X") are not document questions at all and need directory or activity signals. Finally, sources go down: the system must degrade to partial results with honest signalling, not hang or silently present a subset as complete.

### Decision rules

- Fuse by rank with explicit authority and freshness weights per source; never merge raw scores across systems.
- Choose centralised indexing where ranking quality and hybrid search matter most, federation where data residency or native permissions dominate, and hybridise per source if needed.
- Canonicalise duplicates before context assembly, citing the authoritative, user-accessible copy.
- Route queries to plausible sources to control tail latency, with a fallback that widens the search when routed sources return little.
- Verify ACL mapping per connector with adversarial test accounts before launch, and re-verify when source permission models change.
- Measure recall and accuracy per source and per question type; a global average hides the source that is poisoning policy answers.

### Sources

- Microsoft 365 Developer Blog, "Anatomy of a Microsoft Graph connector" — https://devblogs.microsoft.com/microsoft365dev/anatomy-of-a-microsoft-graph-connector/
- OpenSearch documentation — https://docs.opensearch.org/latest/

## Cheat sheet
- Centralise for ranking; federate when data cannot move.
- Rank = relevance × authority × freshness; normalise before fusion.
- ACL fidelity per connector, canary-verified.
- Dedupe mirrors; label superseded content.
- Connector health is production infrastructure.
