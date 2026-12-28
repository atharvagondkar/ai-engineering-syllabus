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

## Deep dive — derivations, edge cases and decision rules

Polling and push notifications trade load against latency in a way that can be written down. If $N$ clients each poll a task every $\Delta$ seconds, the server absorbs $N/\Delta$ status requests per second, most returning "still working". The expected delay between completion and the client noticing is $\Delta/2$ with fixed-interval polling. Exponential backoff — start at $\Delta_0$, multiply by a factor each poll up to a cap — cuts request volume for long tasks while keeping early responsiveness, at the price of slower completion detection late in the task. Progress notifications invert the trade: near-zero detection delay and no wasted polls, but the server must maintain streams and throttle updates so a chatty task does not flood clients and proxies:

$$
\text{poll load}=\frac{N}{\Delta}, \qquad \mathbb{E}[\text{detection delay}]=\frac{\Delta}{2}, \qquad \Delta_k=\min\left(\Delta_0\cdot r^{k},\ \Delta_{\max}\right)
$$

Task durability is the other half of the mechanism. A task handle is only useful if the state behind it survives client restarts, server deploys and load-balancer hops, which means persisting status, progress, result location and ownership in a database rather than process memory. The handle itself is a bearer capability unless bound to a principal: unguessable identifiers (128 bits of randomness is a sane floor) plus an authorisation check on every poll, cancel and result fetch. Idempotency keys on submission close the duplicate-work hole, mapping a retried submission to the existing task instead of starting a second warehouse query. TTLs bound storage: results retained for a stated window, then expired with a clear error that tells the client to resubmit deliberately.

Hypothetically, a reporting server runs 3,000 concurrent tasks whose clients poll every 5 seconds: that is 600 status requests per second, dwarfing the submission rate and mostly returning no change. Switching to backoff from 2 seconds doubling to a 60-second cap reduces steady-state polling for long tasks by roughly an order of magnitude, while average completion-detection delay rises toward 30 seconds for tasks finishing during a capped interval — acceptable for a 10-minute report, unacceptable for a 20-second job. Sensitivity check: if task count grows to 20,000 during a month-end spike, fixed 5-second polling means 4,000 requests per second of pure status traffic, enough to starve the workers doing the actual reports; the same spike under capped backoff stays near 350 requests per second. The design conclusion is to make poll interval adaptive to expected duration, advertise a suggested retry delay in status responses, and prefer notifications where the transport supports them.

Edge cases: cancellation that acknowledges instantly while the underlying job keeps billing is worse than honest "cancelling" state with a completion signal. Input-required tasks that wait forever for an elicitation answer hold resources; expire them and surface the expiry. Progress percentages that go backwards or stall at 99% destroy user trust faster than no percentage at all — report stages when totals are unknown. List-changed notifications arriving mid-task must not yank tools the running task depends on; clients should diff and apply policy for new calls without breaking in-flight ones. Result retrieval after expiry, or by a different principal, must fail identically so existence of other users' tasks is not leaked.

Rules: if expected runtime exceeds roughly half the gateway timeout, then return a task handle instead of holding the request. If concurrent tasks times poll rate would exceed about 10% of server request capacity, then enforce backoff or push notifications. If a submission can be retried by clients, then require an idempotency key and deduplicate on it. If cancellation cannot stop the underlying work, then say so in status and report actual termination when it happens. If task state is not in durable, principal-bound storage, then the feature is a demo, not a task system.

### Sources
- [MCP specification: Progress](https://modelcontextprotocol.io/specification/2025-06-18/basic/utilities/progress)
- [MCP specification: Cancellation](https://modelcontextprotocol.io/specification/2025-06-18/basic/utilities/cancellation)

## Cheat sheet
- Durable task handle: poll, cancel, retrieve after restart; state in a database.
- Progress notifications throttled; input-required integrates elicitation.
- Idempotency keys prevent duplicate long-running submissions.
- Task IDs unguessable and owner-bound; TTLs on tasks and results.
- List-changed triggers rediscovery plus policy diff, never blind trust.
