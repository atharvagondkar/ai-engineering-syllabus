---
title: Building an A2A client and server end-to-end
group: Latest — Dec 2026 update
order: 308
---
# Building an A2A client and server end-to-end

## Definition

Building an A2A system means implementing both sides of the Agent2Agent protocol: a server that publishes an Agent Card, accepts messages, manages task lifecycle and streams updates; and a client that discovers the card, authenticates, sends work, follows task state and consumes artifacts. In A2A v1.0 the core operations are `SendMessage`, `SendStreamingMessage`, `GetTask`, `ListTasks`, `CancelTask`, `SubscribeToTask` and `GetExtendedAgentCard`, available over three equivalent bindings — JSON-RPC, gRPC and HTTP+JSON — with `a2a.proto` as the normative source of truth.

## Intuition

It is like opening a restaurant that also sends out for catering. The menu (Agent Card) must match what the kitchen actually serves; orders (tasks) need tickets with states — received, cooking, waiting on the customer, served, cancelled; and the customer needs ways to check status, watch progress, or cancel. Most beginner implementations build the cooking and forget the ticket system, then discover that real clients need status, cancellation and error shapes more than they need clever reasoning.

## How it works / Formal theory

Server side, in order: (1) serve the Agent Card at the well-known discovery path, declaring skills, input/output modes, security schemes and protocol version; (2) authenticate every request against those schemes before creating work; (3) implement message send — create or resume a task, run your agent logic asynchronously, persist state transitions; (4) implement get/list/cancel with owner checks; (5) stream state and artifact updates via SSE for `SendStreamingMessage`/`SubscribeToTask`; (6) return protocol-shaped errors, not stack traces.

Client side: fetch and validate the card, negotiate version (`A2A-Version` header), obtain credentials, send the message with a contextId for conversation grouping, then either stream updates or poll `GetTask` with backoff. Handle input-required and auth-required pauses as first-class outcomes, not exceptions.

```text
client: GET card -> validate skills/security -> auth
        SendStreamingMessage(msg, contextId)
server: create task(submitted) -> working -> [input/auth-required]*
        -> completed(artifacts) | failed | canceled
client: render status updates; on pause, collect answer/credential,
        resume same taskId; on terminal, verify artifact schema
polling fallback: GetTask every 1s -> 2s -> 5s (jitter), stop at terminal
```

Conformance is testable: task state transitions must be legal, artifacts must carry parts with correct media types, cancellation must actually stop work (or honestly report it cannot), and error codes must match the spec so other vendors' clients interoperate with your server.

## Diagram

```text
+--------------------------------------------------------------------+
| Building an A2A client and server end-to-end                       |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 1. Operations: SendMessage, SendStreamingMessage, GetTask,         |
| ListTasks, CancelTask, SubscribeToTask, GetExtendedAgentCard       |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 2. Three bindings (JSON-RPC, gRPC, HTTP+JSON)                      |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 3. Card must match reality: skills, modes, security schemes,       |
| version                                                            |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 4. Persist tasks; stream progress                                  |
+--------------------------------------------------------------------+
```


## Worked example

Hypothetical: you wrap an existing invoice-extraction agent as an A2A server. Day one: card with one skill `extract_invoice`, OAuth2 security, JSON-RPC binding. A separate client sends a PDF reference; the server creates a task, streams `working`, then completes with a structured artifact (vendor, total, line items). Tests you write before calling it done: unauthenticated request rejected; cancel mid-extraction stops the job and frees the worker; a second client with a different tenant cannot `GetTask` the first client's task; streaming client that disconnects can reconnect and fetch final state. Hypothetical load check: 50 concurrent tasks, p95 first-status-update under 500 ms, no task stuck in `working` after worker crash because state is persisted and a reaper fails stale tasks.

## Comparisons & trade-offs

| Binding | Strengths | Weaknesses | Choose when |
| --- | --- | --- | --- |
| JSON-RPC over HTTP | Simple, debuggable, universal | Verbose, manual streaming via SSE | Default; cross-vendor interop |
| gRPC | Typed, efficient, native streaming | Tooling, browser friction | Internal high-volume services |
| HTTP+JSON (REST-ish) | Familiar to web teams, cacheable discovery | Mapping discipline needed | Existing REST estate |
| Polling `GetTask` | Works everywhere, simple client | Latency, request volume | Short tasks, restricted networks |
| Streaming SSE | Live progress, fewer requests | Connection management, proxies | Long tasks, rich UX |

## Failure modes & traps

- **Card lies:** advertising skills, modes or security the server does not implement; clients fail in ways you cannot debug.
- **Synchronous-only design:** holding the HTTP request open for a 10-minute task; proxies and clients time out and retry, duplicating work.
- **In-memory task store:** deploys and crashes orphan every in-flight and paused task.
- **Cancel that does not cancel:** acknowledging `CancelTask` while the worker keeps spending tokens or moves money.
- **Invented error shapes:** returning HTML 500s or free-text errors that break other clients' handling.
- **No owner checks on get/list:** taskIds become bearer capabilities anyone can enumerate.

## Interview follow-ups

**Q1. What is the minimum viable A2A server?** Card endpoint, authenticated `SendMessage`, persisted task states, `GetTask`, `CancelTask`, spec-shaped errors. Streaming next; extended card when authenticated clients need more detail.

**Q2. Streaming or polling?** Streaming for long tasks and UX; polling as fallback. Design the client to survive stream drops by re-fetching task state, since the task — not the connection — is the source of truth.

**Q3. How do you wrap an existing agent?** Adapter layer: translate A2A messages to your agent's input, map its outputs to artifacts, map its pauses to input/auth-required, and keep protocol code out of agent logic.

**Q4. How do you test conformance?** Golden request/response fixtures per operation, illegal state-transition tests, cross-tenant access tests, and an interop check with a client you did not write.

**Q5. What breaks first in production?** Stuck `working` tasks after crashes and duplicate submissions on client retry — solve with persisted state, stale-task reaping and idempotency keys.

## Deep dive — derivations, edge cases and decision rules

### Sizing the server: concurrency, queues, and the reaper

An A2A server is a queueing system wearing a protocol. Tasks arrive at rate $\lambda$, each occupies a worker for mean service time $1/\mu$ while in working state, and utilisation $\rho = \lambda/(c\mu)$ for $c$ workers determines waiting: as $\rho \to 1$, queueing delay explodes roughly as $1/(1-\rho)$, so a system at 95% utilisation has about twenty times the queueing delay of one at 50%, for identical service times. Agent service times are heavy-tailed — most tasks finish in seconds, a few run for minutes — which worsens waiting beyond the exponential-service formulas and argues for separating short and long skills into different worker pools so a 10-minute research task cannot head-of-line block fifty 5-second extractions. Little's law, $L = \lambda W$, sizes the task store: at $\lambda = 20$ tasks/second and mean end-to-end $W = 90$ seconds including pauses, about 1,800 tasks are live at once, each with history and artifacts that must be durable before the first status event is emitted, because a client that receives a task ID must be able to fetch that task after any replica dies.

$$ \rho = \frac{\lambda}{c\mu}, \qquad E[\text{queue wait}] \;\propto\; \frac{1}{1-\rho} $$

The client has symmetric obligations. Polling clients multiply server load by their poll frequency; streaming clients hold connections that must survive deploys via resubscription; both must handle input-required and auth-required as normal outcomes with their own UX, not exceptions.

### A second quantified example (hypothetical)

Hypothetical: a document-intelligence server receives 12 tasks/second at peak; extraction tasks average 8 seconds of worker time, research tasks average 240 seconds, in a 90/10 mix. Mean service time is $0.9 \times 8 + 0.1 \times 240 = 31.2$ seconds, so keeping $\rho \le 0.7$ needs $c \ge 12 \times 31.2 / 0.7 \approx 535$ workers in one pool. Splitting pools — extraction needs $12 \times 0.9 \times 8 / 0.7 \approx 123$ workers, research needs $12 \times 0.1 \times 240 / 0.7 \approx 411$ — totals the same, but extraction p95 latency is now insulated from research bursts. Sensitivity check: if research share rises to 25% during a product launch, the research pool saturates ($\rho$ would exceed 1) and its queue grows unboundedly while extraction stays healthy; admission control that rejects or defers research tasks with a clear rejected state protects the whole server, whereas a single pool would degrade both skills together.

### End-to-end failure modes

The most common beginner defect is state in process memory: tasks vanish on deploy, `GetTask` 404s for IDs clients hold, and streaming resubscription has nothing to resubscribe to. Close behind is unauthenticated or unscoped task access, where any caller who guesses or learns a task ID can read another tenant's artifacts — owner checks belong on get, list, cancel, and subscribe alike. Cancellation that merely flips a flag while the worker keeps spending tokens (or worse, completes a side effect) violates the client's reasonable expectation; cooperative cancellation needs checkpoints inside the agent loop. Card drift — advertising streaming or a skill the deployment does not actually honour — breaks clients that branch on capabilities, and is only caught by contract tests that exercise every advertised skill and capability against the real server.

### Decision rules

- If peak $\rho$ would exceed about 0.7 in any worker pool, then add capacity or admission control before launch; queueing delay, not service time, will dominate complaints.
- If skill service times differ by more than about $10\times$, then run separate pools per latency class.
- If a task ID has been returned to a client, then the task must already be durable and fetchable from any replica — persist before you acknowledge.
- If cancel cannot stop side effects within one checkpoint interval, then say so in the skill description and design the client UX around that honesty.

### Sources

- [A2A Protocol specification](https://a2a-protocol.org/dev/specification/)
- [A2A project repository](https://github.com/a2aproject/A2A)

## Cheat sheet

- Operations: SendMessage, SendStreamingMessage, GetTask, ListTasks, CancelTask, SubscribeToTask, GetExtendedAgentCard.
- Three bindings (JSON-RPC, gRPC, HTTP+JSON); `a2a.proto` is normative.
- Card must match reality: skills, modes, security schemes, version.
- Persist tasks; stream progress; poll as fallback; cancel for real.
- Authenticate first, owner-check every task access, spec-shaped errors.

## Primary sources & fact-check

- [A2A Protocol specification (v1.0.0; `spec/a2a.proto` is the normative data model)](https://a2a-protocol.org/dev/specification/)
- [A2A Protocol — Agent Discovery / Agent Card](https://a2a-protocol.org/latest/topics/agent-discovery/)

*Checked 2026-12-26 against the primary source(s) above; vendor/protocol names, defaults and deprecations change — re-verify before relying on them in a design or interview answer.*
