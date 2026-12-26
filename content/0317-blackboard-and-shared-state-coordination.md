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

## Cheat sheet

- Typed entries: author, version, provenance, confidence, status.
- Append-and-supersede; never edit another agent's entry.
- Optimistic locking against lost updates; deltas against context blow-up.
- Board = shared memory + audit trail; design expiry from day one.
- Contradictions stay visible until a decision entry resolves them.
