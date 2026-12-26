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

## Cheat sheet
- Streaming SSE for interactive updates; push webhooks for disconnected/long tasks.
- v1.0: SendStreamingMessage, SubscribeToTask, StreamResponse; closure = terminal.
- Reconnect: resubscribe + fetch task state + idempotent apply by ID.
- Webhooks: signed, replay-protected, SSRF-checked, retried with backoff, dead-lettered.
- Polling remains reconciliation truth when channels drop events.
