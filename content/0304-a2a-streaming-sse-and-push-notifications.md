---
title: A2A streaming (SSE) and push notifications
group: Latest — Dec 2026 update
order: 304
---
# A2A streaming (SSE) and push notifications

> L10. A2A deep-dive & MCP↔A2A composition (2026)

## Definition
A2A delivers task updates two ways. Streaming keeps a connection open and pushes incremental events — status changes, message and artifact updates — over Server-Sent Events while the client is connected. Push notifications send webhooks to a client-registered URL when task state changes, suiting long-running or disconnected workflows. In v1.0, operations include SendStreamingMessage and SubscribeToTask, StreamResponse payloads carry updates without a kind discriminator or final flag (stream closure signals terminal state), and push-notification config operations manage webhook registrations.

## Intuition
Streaming is watching the kitchen pass: you see each dish as it is plated. Push is the text message saying your table is ready while you are elsewhere. Polling — repeatedly asking "is it done yet?" — is the fallback both improve on. Real systems need streaming for interactive responsiveness, push for hour-long jobs and offline clients, and polling as the reconciliation truth when either channel drops something.

## How it works
Streaming flow: client sends a message with streaming enabled or subscribes to an existing task; server emits SSE events for task status updates, agent messages and artifact chunks (append semantics for growing artifacts); stream closure indicates terminal state in v1.0, so clients must treat close plus final task fetch as completion proof. Ordering: events for a task are ordered; clients apply updates idempotently using task/artifact IDs and timestamps, tolerating duplicates after reconnect. Reconnect/resubscribe: on disconnect, client resubscribes to the task and reconciles by fetching current task state, since events during the gap may be missed unless the server replays from an event cursor. Heartbeats keep streams alive through proxies; buffering proxies must be configured for SSE. Push flow: client registers a push config (webhook URL, authentication token/credentials, optional metadata) per task or globally; server POSTs task updates to the webhook with retries and backoff on failure. Webhook security: HTTPS only, verify signatures or bearer tokens, protect against replay with timestamps/nonces or event IDs, validate that the URL belongs to the registering client (SSRF defence — block internal addresses), and treat payloads as notifications to fetch authoritative state rather than trusting embedded content blindly. Delivery semantics are at-least-once for push and best-effort-with-reconciliation for streaming; exactly-once is achieved by idempotent consumers, not the transport.

```
stream: SendStreamingMessage / SubscribeToTask -> SSE events -> close = terminal
push:   register config { url, auth } -> POST updates (retry+backoff, signed)
both:   idempotent apply by taskId/artifactId; reconcile by fetching task state
```

Exercise: implement both channels and kill the client mid-task to test recovery via resubscribe and push.

## Diagram

```text
  A2A updates, three ways:
  streaming: SendStreamingMessage / SubscribeToTask --> SSE
             StreamResponse events; stream close = terminal
             (no final flag in v1.0; fetch task to confirm)
  polling:   GetTask on an interval (simple, firewall-friendly)
  push:      CreateTaskPushNotificationConfig --> webhook POSTs
             (sign + replay-protect; at-least-once delivery)
```

> Primary source: Agent2Agent (A2A) Protocol specification v1.0.0 — https://a2a-protocol.org/v1.0.0/specification — verify current docs before building.

## Worked example (hypothetical)
Hypothetical: a document-review agent processes contracts in 2–20 minutes. Interactive users watch streaming: status events show extraction, clause analysis, risk scoring stages, and artifact chunks append findings as they complete, so value appears in seconds. Overnight batch submissions register push webhooks; the workflow system receives completion callbacks, verifies signatures, fetches the final task and artifacts, and routes contracts for signature — no polling fleet required. Failure drill: a client laptop sleeps mid-stream; on wake it resubscribes, fetches current task state, and reconciles artifact chunks by ID without duplicates. A webhook endpoint outage causes server retries with backoff for two hours, then dead-letters with an alert; tasks themselves remain safely stored and fetchable. Hypothetical, but the division of labour is the standard pattern.

Operational dashboards should track stream disconnect rates, resubscribe success, webhook delivery latency and failure rates, and reconciliation mismatches. Alert on dead-letter growth and signature verification failures, which indicate misconfiguration or attack. Capacity planning counts held SSE connections and webhook retry load during downstream outages, both invisible in simple request metrics.

## Comparisons & trade-offs
| Channel | Best for | Weakness | Semantics |
|---|---|---|---|
| Streaming (SSE) | Interactive, incremental artifacts | Connection held; proxy/timeout issues | Ordered events; reconcile after reconnect |
| Push webhooks | Long-running, disconnected clients | Webhook security, retry/dead-letter ops | At-least-once; idempotent consumers |
| Polling | Simplicity, reconciliation truth | Latency, load | Authoritative fetch on demand |
| Combined | Production robustness | More moving parts | Stream + push + poll reconciliation |

## Failure modes & traps
Treating stream closure as success without fetching final task state. Assuming events missed during disconnect will replay automatically. Webhooks without signature verification or replay protection. SSRF via client-supplied webhook URLs pointing at internal services. Retry storms hammering a down webhook endpoint without backoff or dead-lettering. Duplicate artifact chunks applied twice after reconnect. Proxies buffering SSE so "streaming" arrives all at once.

## Interview follow-ups
**Q: Streaming or push for a 2-hour task?** A: Push webhooks plus polling reconciliation; holding a stream for hours is fragile and wasteful.
**Q: How do you recover from stream disconnects?** A: Resubscribe, fetch authoritative task state, apply updates idempotently by IDs, tolerate duplicates.
**Q: How do you secure webhooks?** A: HTTPS, signatures/tokens, replay protection, SSRF validation of URLs, and fetching state rather than trusting payloads.
**Q: What signals terminal state in v1.0 streaming?** A: Stream closure, confirmed by fetching the final task; no final flag on events.
**Q: Delivery guarantees?** A: At-least-once push, ordered streaming with reconciliation; exactly-once via idempotent consumers.

## Deep dive — derivations, edge cases and decision rules

### Polling, streaming, and push have different cost curves

Let a task run for duration $D$ and produce $k$ meaningful updates. Polling every $\Delta$ seconds costs $D/\Delta$ requests per task and detects completion with mean delay $\Delta/2$; halving detection delay doubles request volume, an unforgiving trade. Streaming over SSE costs one connection held for $D$ plus $k$ events, with near-zero detection delay, but the held connection consumes a file descriptor, load-balancer state, and proxy buffers for the whole duration — cheap for minutes, expensive for days, and impossible once the client process exits. Push notifications cost $k$ webhook POSTs (often just one, at terminal state) and survive client downtime, but each delivery needs retry logic, signature verification, and idempotent handling because the server cannot distinguish "webhook down" from "webhook slow".

The crossover is derivable. If a request costs $r$ units and holding a connection costs $h$ units per second, polling costs $rD/\Delta$ while streaming costs $hD + kr$. For fixed acceptable delay $\Delta/2 \le L$, polling cost is at least $rD/(2L)$, growing linearly in $D$; streaming also grows linearly but with slope $h$, typically far smaller than $r/(2L)$ when $L$ is seconds. Push wins when $D$ is large and $k$ is small, because its cost is essentially independent of $D$:

$$C_{\text{poll}} \approx \frac{rD}{2L}, \qquad C_{\text{stream}} \approx hD + kr, \qquad C_{\text{push}} \approx kr + \text{retry overhead}.$$



### A second quantified example (hypothetical)

Hypothetical: a fleet-telemetry agent runs 20,000 concurrent analysis tasks averaging 12 minutes, each emitting about 8 status updates. Polling every 5 seconds generates $20{,}000/5 = 4{,}000$ requests/second, of which over 99% return an unchanged state; at 2 KB per response that is 8 MB/s of pure "not yet". Streaming holds 20,000 SSE connections and moves only $20{,}000 \times 8$ events over 12 minutes, about 222 events/second. Sensitivity check: if mean duration falls to 20 seconds (a faster model), polling at 5-second intervals costs only 4 requests per task and detection delay averages 2.5 seconds — acceptable for batch consumers, and the operational simplicity of polling may beat maintaining SSE through proxies. If duration instead stretches to 6 hours, streaming holds connections through deploys and laptop sleeps, and push plus a final fetch becomes the only sane default.

### Where each channel fails

SSE through buffering proxies is the silent killer: events are generated promptly but flushed in batches, so the client sees a frozen UI then a burst, and heartbeat comments are the usual fix because they force flushes and detect dead peers. Stream closure semantics matter in v1.0 — closure signals terminal or interrupted state, so a client that treats any close as success will celebrate tasks that actually paused for input; the safe pattern is close-then-fetch to confirm state. Push webhooks fail in the opposite direction: the server retries with backoff, the client's endpoint recovers and receives a burst of stale notifications out of order, and only task timestamps or state monotonicity prevent an old "working" event overwriting "completed". Finally, duplicate delivery is guaranteed eventually in all three channels; consumers keyed by task ID and artifact ID with idempotent application survive it, consumers appending blindly do not.

### Decision rules

- If expected $D$ is under about 30 seconds and no human watches, then poll with backoff or block; streaming infrastructure is not earning its keep.
- If a human watches and updates arrive more often than every few seconds, then stream, with heartbeats at 15–30 seconds to defeat proxy buffering.
- If $D$ can exceed the client's process lifetime, or the client is serverless/mobile, then register push for terminal and interrupted states and treat the webhook as a hint to fetch, not as truth.
- If a stream closes or a webhook arrives, then fetch the task and reconcile by ID and timestamp before rendering or acting.

### Sources

- [A2A Protocol specification](https://a2a-protocol.org/dev/specification/)
- [A2A project repository](https://github.com/a2aproject/A2A)

## Cheat sheet
- Streaming SSE for interactive updates; push webhooks for disconnected/long tasks.
- v1.0: SendStreamingMessage, SubscribeToTask, StreamResponse; closure = terminal.
- Reconnect: resubscribe + fetch task state + idempotent apply by ID.
- Webhooks: signed, replay-protected, SSRF-checked, retried with backoff, dead-lettered.
- Polling remains reconciliation truth when channels drop events.
