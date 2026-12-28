---
title: Access control in retrieval (permission-aware search — non-negotiable in banking)
group: TRACK B — AI foundations, LLMs, RAG, agents & evals
order: 56
---
# Access control in retrieval (permission-aware search — non-negotiable in banking)

> B5. Search, RAG and knowledge systems [P0/L2, P1/L3]

## Definition
Access control in retrieval ensures search returns only documents the requesting user is authorised to see, enforced inside the retrieval layer rather than by filtering generated answers afterwards. Permission-aware search propagates identity and entitlements into indexing metadata and query-time filters, so unauthorised content never enters the model's context. In banking and other regulated settings this is a hard requirement, not a feature.

## Intuition
A model cannot unsee a document placed in its context. If a confidential credit memo is retrieved for an unauthorised user, no prompt instruction reliably prevents leakage through paraphrase, summary, or clever questioning. The only safe place to enforce permissions is before retrieval results reach the model — the locked filing cabinet, not a polite note on the desk.

## How it works / Formal theory
At ingestion, copy ACLs from source systems onto every chunk: owner, groups, classification, region, retention. At query time, resolve the user's entitlements from the identity provider and apply them as mandatory filters in both lexical and vector search — pre-filtering during ANN traversal or filtered search in the engine, not post-filtering top-k, which both leaks timing/existence signals and destroys recall when most results are filtered out.

```
authorised(chunk, user) = user.groups intersect chunk.acl != empty
                           AND chunk.classification <= user.clearance
                           AND chunk.region in user.allowed_regions
enforce in: index metadata + query filter + citation rendering + cache keys
```

Hard parts: group membership changes must propagate quickly (revocation latency is a security metric); nested groups and inherited permissions need flattening or graph checks; shared documents with per-section permissions; and caches keyed without user scope serving another user's results. Audit logs record who retrieved what, supporting investigations and regulatory evidence. Defence in depth adds output checks, but they are a backstop, never the primary control.

## Diagram

```text
+--------------------------------+
| User identity + groups         |
+--------------------------------+
                 |
                 v
+--------------------------------+
| Query with ACL filter          |
+--------------------------------+
                 |
                 v
+--------------------------------+
| Only authorised chunks         |
+--------------------------------+
                 |
                 v
+--------------------------------+
| Generate + cite                |
+--------------------------------+
                 |
                 v
+--------------------------------+
| Cache key includes permissions |
+--------------------------------+
                 |
               `-- fail / no: block, escalate, or roll back
```

## Worked example
Hypothetical: an internal assistant indexes HR, finance, and engineering documents in one corpus. Post-filtering after retrieval initially hides unauthorised chunks from display, but a prompt-injection test extracts salary-band content that had entered context for a general employee. Redesign: ACL metadata on chunks, entitlement filters inside hybrid search, per-user cache keys, and citation rendering that re-checks permission. Red-team extraction then returns nothing, recall for authorised users improves because top-k is no longer wasted on filtered items, and audit logs show clean separation.

## Comparisons & trade-offs
| Approach | Security | Recall/latency | Complexity |
|---|---|---|---|
| Post-filter results | Weak: content in context | Poor recall, wasted top-k | Low |
| Query-time ACL filter | Strong | Good with filtered ANN | Medium |
| Separate indexes per tenant/group | Strongest isolation | Costly at many groups | High |
| Early binding (ACL at ingest) | Strong, auditable | Needs ACL sync | Medium |
| Late binding (check at query vs source) | Freshest permissions | Source load, latency | High |

## Failure modes & traps
- Filtering displayed citations while unauthorised text remains in context.
- ACLs captured at ingest but never refreshed when group membership changes.
- Vector index without metadata filtering support, forcing insecure workarounds.
- Shared semantic cache across users with different entitlements.
- Embeddings of confidential text treated as harmless; they can leak information and must inherit classification.
- Error messages or result counts revealing existence of restricted documents.
- Service accounts with broad access used for all queries, erasing user identity.

## Practical playbook
Threat-model retrieval explicitly: who must not see what, through which paths — direct answers, citations, summaries, autocomplete, caches, logs, and embeddings. Sync entitlements from the identity provider on a schedule plus event-driven revocation for sensitive groups, and measure revocation latency as an SLO. Test with canary documents: plant uniquely-worded restricted documents and continuously probe with unauthorised test users, including injection-style prompts, alerting on any surfacing. Include permission slices in eval sets so quality is measured per entitlement group, catching recall damage from filtering. For multi-tenant products, decide early between shared index with filters and per-tenant indexes; the decision is expensive to reverse and driven by isolation requirements, tenant count, and cost. Document the control design for auditors with evidence from logs and canary tests, not assertions.

Break-glass access deserves explicit design: investigators or support staff may occasionally need broader retrieval, but it should be time-boxed, approved, and fully logged rather than a standing broad entitlement. Similarly, data-loss-prevention scanning of queries and answers complements ACLs by catching sensitive patterns even within authorised access. Periodically recertify group memberships with data owners, because permission systems rot: people change teams, projects end, and stale groups quietly widen access. The retrieval layer faithfully enforces whatever the identity system asserts, so identity hygiene is part of search security.

## Interview follow-ups
**Q1: Why not filter the model's output?** Content in context can leak via paraphrase and inference; enforcement must precede context assembly.
**Q2: Pre-filter versus post-filter in vector search?** Pre/filtered search preserves recall and security; post-filtering wastes top-k and risks leakage.
**Q3: Permission revoked — how fast must it bite?** Define revocation latency SLO; event-driven updates for sensitive groups, verified by canary probes.
**Q4: Are embeddings sensitive?** Yes, they derive from content and can leak; classify, encrypt, and ACL them like source text.
**Q5: Cache design with permissions?** Key caches by entitlement scope or avoid cross-user caching of retrieved content entirely.

## Deep dive — derivations, edge cases and decision rules

### Pre-filtering versus post-filtering, and the recall arithmetic

Let a user be authorised for a fraction $p$ of the corpus, and suppose retrieval returns the top $k$ chunks by relevance before permissions are applied. Post-filtering keeps only authorised hits, so the expected surviving count is $kp$ when authorisation is uncorrelated with relevance — and far worse when it is correlated, as when the most relevant documents are precisely the restricted ones. To reliably obtain $k$ authorised results by post-filtering, the candidate pool must grow like $k/p$; at $p=0.02$, typical for a narrowly-scoped employee in a bank-wide corpus, that means retrieving 250 candidates to fill 5 slots, with variance making some queries return almost nothing:

$$E[\text{surviving}] = kp, \qquad N_{\text{needed}} \approx \frac{k}{p}$$

Pre-filtering inverts this: the ACL predicate is pushed into the index so traversal only visits authorised chunks, and top-$k$ means top-$k$ among what the user may see. The engineering difficulty is that approximate nearest-neighbour graphs are built over all vectors; filtering during graph traversal can strand the search in a region where authorised nodes are sparse, degrading recall in ways that depend on how permissions cluster. Engines answer this differently — filtered HNSW with over-fetching, per-tenant indexes, or partition-by-classification — and the right choice depends on the distribution of $p$ across users, not on a benchmark with uniform permissions. The security argument is stronger than the recall argument, though: post-filtering still places unauthorised text inside the retrieval service's response path, and any bug, log line, cache entry or timing side-channel downstream can leak it, whereas pre-filtered content never leaves the index.

Formally, authorisation is a predicate over chunk attributes and user attributes, $\text{allow}(u,c) = (\text{groups}(u)\cap\text{acl}(c)\neq\emptyset)\land(\text{class}(c)\leq\text{clearance}(u))\land(\text{region}(c)\in\text{regions}(u))$, and every clause must be evaluated with data as fresh as the revocation SLA demands.

### Sensitivity analysis (hypothetical)

Hypothetically, simulate 10,000 queries across user cohorts with authorised fractions from 0.5 down to 0.005. Post-filtering top-50 keeps a median of 25 chunks for broad-access users but only 1–2 for the narrowest cohort, and answer accuracy for that cohort falls 18 points despite identical underlying relevance, purely from candidate starvation. Pre-filtered search restores accuracy to within a point across cohorts, but p95 latency rises from 60 ms to 140 ms for narrow cohorts because filtered graph traversal explores more nodes per accepted hit; partitioning the index by classification tier recovers most of that latency at the cost of duplicating broadly-visible chunks across partitions, growing index size by roughly 35%. Revocation sensitivity is starker: if group-membership changes propagate hourly rather than within a minute, a departed deal-team member retains searchable access for up to 60 minutes, and no ranking quality compensates for that window in an audit.

### Edge cases and failure analysis

Nested groups are the classic correctness trap: a user in group A, which is nested in group B, must inherit B's documents, and flattening must handle cycles and depth limits without silently truncating. Shared documents with per-section permissions break chunk-level inheritance — the chunking boundary and the permission boundary disagree, so the safe rule is that a chunk inherits the most restrictive ACL of any section it overlaps. Caches leak across users when keys omit entitlement scope: a cached answer or retrieved set generated for a privileged user served to an unprivileged one is a breach with no model involvement. Embeddings themselves leak weakly — nearest-neighbour structure can reveal that a restricted document exists and roughly what it concerns — so similarity scores and counts must be computed only over authorised sets, including in "no results" responses. Service accounts are another hole: ingestion or evaluation jobs running with god-mode credentials whose outputs, logs or eval sets then circulate beyond the original ACL.

### Decision rules

- Enforce permissions inside retrieval as a pre-filter on both lexical and vector paths; treat any post-filtering as a defect, not a design.
- Store stable group IDs and classification attributes on every chunk at ingestion, and include ACL changes in the content hash so permission-only updates re-index.
- Set and measure a revocation-latency SLA — minutes, not hours — covering identity changes, ACL edits and cache invalidation.
- Key every cache, including semantic and answer caches, by entitlement scope, or do not cache across users at all.
- Test with adversarial accounts: narrow-access users, revoked users, conflict-walled users, and verify zero restricted chunks in context, citations, counts and logs.
- Log who retrieved which chunk IDs for audit, and review break-glass usage as a standing agenda item.

### Sources

- OpenSearch documentation, "Document-level security" — https://docs.opensearch.org/latest/security/access-control/document-level-security/
- NIST, "Role Based Access Control" project — https://csrc.nist.gov/projects/role-based-access-control

## Cheat sheet
- Enforce ACLs in retrieval, before context; output filtering is backstop only.
- Chunk metadata: ACL, classification, region; sync revocations fast.
- Filtered ANN search, not post-filtered top-k.
- Per-entitlement cache keys; audit who retrieved what.
- Canary restricted documents probed continuously by test users.
