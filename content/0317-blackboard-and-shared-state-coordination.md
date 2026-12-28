---
title: Blackboard and shared-state coordination
group: Latest — Dec 2026 update
order: 317
---
# Blackboard and shared-state coordination

## Definition

Blackboard coordination gives multiple agents a shared workspace — a structured state store — that they read from and write to under explicit ownership and versioning rules, instead of messaging each other directly. Agents post partial findings, claims, artifacts and status to the board; other agents react to entries relevant to their speciality. The blackboard is the system's shared memory and its audit trail, which makes its concurrency rules as important as its schema.

## Intuition

Detectives working a case pin evidence to a board: photos, timelines, hypotheses with names attached. Nobody needs to know who pinned what to use it, and a new detective can walk in and see the state of the investigation. Contrast a chain of phone calls where knowledge lives in whoever was last called. The board's weakness is the same as the detectives': two people pinning contradictory timelines, stale photos nobody removed, and no agreement on who may erase whose notes.

## How it works / Formal theory

Design the board as typed entries, not a shared text blob: each entry has an ID, type (finding, hypothesis, artifact, decision), author agent, timestamp, version, provenance (source data or tool), confidence and status (proposed, accepted, superseded, rejected). Ownership rules state who may create, amend or retire each type; a common rule is append-only with supersession — you never edit another agent's entry, you post a newer entry that supersedes it, preserving history.

Concurrency control prevents lost updates: optimistic locking with version numbers (write succeeds only if the version you read is still current), or single-writer partitions per entry type. Readers must handle staleness: an agent acting on a superseded finding wastes work or worse. Event notifications or polling with change feeds let agents react to new entries without rereading the whole board each turn — rereading everything is the context-cost trap, so agents subscribe to entry types and receive deltas.

```text
entry = {id, type, author, version, provenance, confidence, status, payload}
write(entry, expected_version): succeeds iff current_version == expected_version
supersede(old_id, new_entry): old.status = superseded; history retained
agent loop: read delta since last_seen_version -> act -> post entries
board growth control: summarise/expire low-value entries; cap context injected per turn
```

Auditability is a genuine advantage: the board records who claimed what, when, based on which evidence — exactly what incident review and regulated workflows need.

## Diagram

```text
+--------------------------------------------------------------------+
| Blackboard and shared-state coordination                           |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 1. Typed entries: author, version, provenance, confidence, status  |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 2. Append-and-supersede; never edit another agent's entry          |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 3. Optimistic locking against lost updates                         |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 4. Board = shared memory + audit trail                             |
+--------------------------------------------------------------------+
```


## Worked example

Hypothetical: an incident-response system with agents for logs, metrics, deploys and customer impact sharing a blackboard. The metrics agent posts "error rate 8% since 14:03, confidence high"; the deploy agent posts "release v2.31 at 14:01"; the logs agent posts a hypothesis "connection pool exhaustion" with evidence links. The coordinator reads deltas, sees the temporal correlation, and posts a decision entry: "rollback v2.31, owner: deploy agent." Two agents initially post conflicting root-cause hypotheses; both remain visible with evidence, and the losing one is marked superseded rather than deleted, so the post-incident review can see why the team initially chased the wrong lead. Hypothetical token saving: delta subscriptions cut board-related context by roughly 60% versus injecting the full board each turn.

## Comparisons & trade-offs

| Coordination style | Coupling | Audit trail | Concurrency risk | Context cost |
| --- | --- | --- | --- | --- |
| Blackboard/shared state | Low; via schema | Excellent, entry-level | Races, stale reads | Deltas if designed well |
| Direct messaging | Pairwise, grows N² | Scattered in transcripts | Low | Message duplication |
| Supervisor funnel | Via supervisor | Supervisor's log | Low | Compression loss |
| Shared conversation history | Total | One transcript | Turn-taking only | Grows unboundedly |
| Database as board (typed tables) | Low | Excellent | Managed by DB | Query what you need |

## Failure modes & traps

- **Shared text blob:** one mutable document every agent appends to; no types, no ownership, context explodes.
- **Lost updates:** two agents read version 5, both write version 6, one finding silently vanishes; use optimistic locking.
- **Stale-read actions:** acting on superseded entries; check status and version at action time, not read time.
- **Board poisoning:** a compromised or hallucinating agent posts false findings others trust; provenance and confidence fields, plus acceptance rules, limit spread.
- **No expiry:** entries accumulate until every turn pays to read history; summarise, archive, expire.
- **Ownership-free edits:** agents rewriting each other's entries destroys accountability; append-and-supersede instead.

## Interview follow-ups

**Q1. Blackboard or direct messaging?** Blackboard when many agents need overlapping state and audit matters; messaging for simple pairwise delegation. Boards decouple producers from consumers at the cost of schema and concurrency design.

**Q2. How do you prevent race conditions?** Optimistic locking with versions, single-writer partitions per entry type, and idempotent writes keyed by entry ID.

**Q3. How do agents avoid rereading everything?** Change feeds and subscriptions by entry type; each agent tracks last-seen version and receives deltas, with periodic summaries for orientation.

**Q4. What if two agents post contradictory findings?** Both stay, with evidence and confidence; a decision entry resolves or supersedes. Deleting the loser destroys the audit trail and the lesson.

**Q5. How do you stop board poisoning?** Provenance requirements, acceptance thresholds for high-impact entry types, author reputation from past accuracy, and human approval for decision entries above a risk level.

## Deep dive — derivations, edge cases and decision rules

A blackboard trades message routing for shared-state contention. Its benefit is that a specialist need not know who will use a finding; its cost is that every reader must filter, trust, and reconcile what others wrote. If $k$ agents each post $m$ entries of average length $\ell$ tokens and every agent reads the whole board each round, reading cost grows as $k^2 m\ell$ per round — the board quietly becomes the context bottleneck. Indexing, subscriptions, and typed entries convert that quadratic scan into targeted reads. Freshness matters too: an entry is a claim about the world at a time, so provenance, timestamp, confidence, and supersession links are part of the data model, not metadata decoration.

$$C_{\text{read}}\approx k\cdot B,\qquad B=\sum_{i=1}^{k} m_i\ell_i,\qquad P(\text{stale read})=1-e^{-\lambda \Delta t}$$

Here $B$ is board size in tokens, $\lambda$ the rate at which underlying facts change, and $\Delta t$ entry age. When $\lambda\Delta t$ is not small, readers must revalidate rather than quote. A coordinator that periodically compacts the board into a current-state view bounds $B$, but compaction itself can drop dissenting evidence, so raw entries should remain addressable beneath the summary.

**Second hypothetical (distinct from the incident-response example above).** A grant-proposal system has agents for literature, budget, compliance, and narrative sharing a board. Each posts about 25 entries averaging 180 tokens, so $B\approx18{,}000$ tokens; if all four agents reread everything for six rounds, input is roughly $4\times6\times18{,}000=432{,}000$ tokens, most of it unchanged. With typed subscriptions — budget reads only cost and deadline entries, compliance only eligibility and format — average read falls to 4,500 tokens and total input to about 108,000, a 75% saving. Sensitivity: if entry length doubles because agents paste full source text instead of evidence links, even subscribed reads double and the board crosses the point where a coordinator-mediated summary is cheaper. Capping entry length and linking artefacts is thus a cost control, not tidiness.

Edge cases: two agents post contradictory facts and both remain "current"; a confident early hypothesis anchors later specialists, who post supporting rather than independent evidence; an agent writes instructions on the board that other agents obey, turning shared state into a prompt-injection channel; write conflicts overwrite a correction with an older cached value; and the board fills with low-value status chatter that buries the one decisive entry. Ownership ambiguity also appears — everyone can see an open question, so nobody answers it.

Decision rules: if board size exceeds about 25% of a reader's context budget, then introduce subscriptions, typed schemas, or a compacted current-state view. If contradictory entries on the same key exceed 2% of keys, then require supersession links and a named resolver. If entries lack provenance or timestamp, then treat them as hints, never as facts other agents may cite. If $\lambda\Delta t>0.2$ for a fact class, then force revalidation before use. If an entry contains imperative instructions, then quarantine it unless its author is authorised to direct other agents.

Schema design determines whether a blackboard stays usable as agents multiply. Entries should be typed claims — observation, hypothesis, decision, request, warning — each with author, evidence links, confidence, scope, and expiry, rather than free-text notes whose meaning readers must guess. A small controlled vocabulary for keys prevents the same fact appearing under five names and defeating contradiction detection. Access control belongs in the schema as well: some agents may read a class of entries without being allowed to write or supersede them. Treat the board as a database with an API, not as a shared scratchpad, and most coordination failures become queryable instead of anecdotal.

Periodic board audits — sampling entries for accuracy, staleness, and contradiction — keep the shared state trustworthy enough for specialists to build on without rechecking everything themselves.

### Sources
- [AutoGen: Enabling Next-Gen LLM Applications via Multi-Agent Conversation](https://arxiv.org/abs/2308.08155)
- [Generative Agents: Interactive Simulacra of Human Behavior](https://arxiv.org/abs/2304.03442)

## Cheat sheet

- Typed entries: author, version, provenance, confidence, status.
- Append-and-supersede; never edit another agent's entry.
- Optimistic locking against lost updates; deltas against context blow-up.
- Board = shared memory + audit trail; design expiry from day one.
- Contradictions stay visible until a decision entry resolves them.
