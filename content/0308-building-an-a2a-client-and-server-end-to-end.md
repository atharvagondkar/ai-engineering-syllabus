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
