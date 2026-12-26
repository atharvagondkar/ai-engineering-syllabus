---
title: MCP long-running tasks, progress and notifications
group: Latest — Dec 2026 update
order: 299
---
# MCP long-running tasks, progress and notifications

> L9. MCP deep-dive: protocol, transports, auth & security (2026)

## Definition
Long-running MCP work — report generation, large migrations, deep research — outlives a single request/response. The tasks extension (`io.modelcontextprotocol/tasks`, official extension in the 2026-07-28 revision, polled via `tasks/get`) returns a durable task handle the client can poll, cancel and retrieve results from, even after disconnects. Progress notifications stream incremental status during execution, and list-changed notifications tell clients when tools, resources or prompts change so they can refresh discovery. Together they make asynchronous, observable tool execution a protocol feature instead of a timeout workaround.

## Intuition
Some jobs are not conversations; they are work orders. You submit the order, get a ticket number, check status, get notified when stages complete, and collect the result when ready — possibly tomorrow, possibly from a different device. Forcing such work into a synchronous call produces timeouts, lost results and duplicate submissions. Task handles plus progress turn the agent experience from staring at a spinner into managing a queue of jobs.

## How it works
Pattern: client calls a tool that supports tasks; server creates a task with ID, status (working, input-required, completed, failed, cancelled), timestamps and optional TTL, returning the handle immediately or after a short synchronous window. Client polls task status/result, or subscribes to notifications where transport supports server push (SSE streams); progress notifications carry progress token, completed/total or message updates, throttled to avoid flooding. Cancellation is explicit: client requests cancel, server stops work cooperatively, cleans partial artefacts, and marks the task cancelled — with honesty about operations that cannot be undone. Elicitation integrates: a task can enter input-required, surface the question, and resume on answer. Durability: task state persists server-side (database, not memory) so client restarts and server deploys do not orphan jobs; result retrieval is idempotent and authorisation-checked per principal — task IDs are unguessable and bound to their owner. List-changed notifications (`tools/list_changed` and equivalents) prompt clients to re-run discovery; clients diff the new list and re-apply policy before exposing changes to the model. Resource update notifications similarly invalidate cached context. Timeouts and TTLs: tasks expire, results are retained for a defined window, and clients handle expiry errors by resubmitting deliberately, not blindly.

```
call tool -> { taskId, status: working } -> progress notifications (optional)
poll/subscribe -> completed { result } | failed { error } | input-required { elicitation }
cancel(taskId) -> cooperative stop, cleanup, status: cancelled
```

Exercise: implement a long-running tool with progress, cancellation and result retrieval after client restart.

## Diagram

```text
  MCP long-running tasks (official extension
  io.modelcontextprotocol/tasks):
  tools/call --> task handle {id, status: working}
  client polls tasks/get; progress notifications where supported
        --> completed {result} | failed | input-required
            (elicitation) | cancelled
  durable server-side state; unguessable ids bound to principal;
  list-changed notifications refresh discovery (tools/list_changed)
```

> Primary source: Model Context Protocol specification, revision 2026-07-28 (current as of Dec 2026) — https://modelcontextprotocol.io/specification/2026-07-28/changelog — verify current docs before building.

## Worked example (hypothetical)
Hypothetical: a data-export MCP tool generating compliance reports over 40M rows takes 6–12 minutes. Synchronous version times out at gateway limits, users retry, and three duplicate exports compete for warehouse capacity. Task-based redesign: submission returns a task ID in under a second; progress notifications report stages (extracting, aggregating, rendering) with percentages; the host shows a job card users can leave and return to; cancellation stops the warehouse query and deletes partial files; results are downloadable for 24 hours via an authorised link. Duplicate submissions with the same idempotency key return the existing task instead of starting new work. Support tickets about "stuck exports" fall to near zero hypothetically, and warehouse cost drops because duplicates vanish.

Client UX for tasks deserves design: job lists with status, elapsed time, cancel buttons, and notifications when background work finishes, modelled on download managers users already understand. Servers should estimate duration where possible and communicate queue position honestly. Retention of completed results balances user convenience against storage and privacy, with clear expiry communicated at submission time.

## Comparisons & trade-offs
| Mechanism | Use | Watch out |
|---|---|---|
| Synchronous call | Seconds-scale tools | Timeouts, lost work, duplicates |
| Task handle + polling | Minutes-hours jobs, simple clients | Polling load, status UX |
| Progress notifications | Live status, perceived responsiveness | Flooding, proxy buffering |
| List-changed notifications | Fresh discovery after server updates | Must re-apply policy/diff before exposure |
| Cancellation | Stop cost, correct mistakes | Partial side effects need cleanup semantics |

## Failure modes & traps
Task state in server memory, orphaned by deploys and restarts. Guessable task IDs letting other users fetch results. Progress notifications at token frequency flooding clients and proxies. Cancellation that reports success while work continues billing. No TTL, so results and storage grow forever. Clients treating list-changed as trusted and exposing new tools without policy diff. Duplicate submissions without idempotency keys.

## Interview follow-ups
**Q: When does a tool need tasks instead of sync calls?** A: When runtime exceeds request/gateway timeouts or users need to disconnect and return; minutes-scale and beyond.
**Q: Polling vs notifications?** A: Notifications for live progress where transport supports push; polling as the robust baseline; combine with backoff.
**Q: How do you secure task results?** A: Unguessable IDs bound to the owning principal, authorisation on every poll/retrieval, expiry and audit.
**Q: What must cancellation guarantee?** A: Cooperative stop, cleanup of partial artefacts, honest status, and clarity about irreversible steps already taken.
**Q: How should clients handle list-changed?** A: Re-run discovery, diff against approved snapshot, re-apply allowlists/policy, then expose to the model.

## Cheat sheet
- Durable task handle: poll, cancel, retrieve after restart; state in a database.
- Progress notifications throttled; input-required integrates elicitation.
- Idempotency keys prevent duplicate long-running submissions.
- Task IDs unguessable and owner-bound; TTLs on tasks and results.
- List-changed triggers rediscovery plus policy diff, never blind trust.
