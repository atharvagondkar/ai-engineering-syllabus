---
title: 'MCP Events delivery semantics: at-least-once delivery, dedupe, ordering, replay and backpressure'
group: Latest — Dec 2026 update
order: 522
---
# MCP Events delivery semantics: at-least-once delivery, dedupe, ordering, replay and backpressure

> L9. MCP deep-dive: protocol, transports, auth & security (2026)

## Definition

MCP Events is a beta extension (SEP-3415; TypeScript SDK docs scope it to the 2026-07-28 revision) for server-to-client trigger notifications such as new email or a repository push, while standardised server-initiated push and webhooks remain roadmap priority one. Because the stateless core removed protocol sessions, there is no durable connection to assume delivery over: delivery semantics are an engineering contract you design and test, not a property you inherit. The defensible contract is at-least-once delivery with stable event IDs, ordering per aggregate rather than globally, replay from cursors within a bounded retention window, acknowledgement only after durable enqueue, and backpressure that isolates slow consumers. Exactly-once belongs to actions, achieved by idempotent consumers, never promised by the transport.

> Evidence note: built from public LinkedIn posts paraphrased 2026-12-29 and primary MCP/Claude sources; author claims are labelled unverified, roadmap items are not firm commitments, and beta/stable/GA status is stated per primitive. Worked examples use hypothetical numbers, labelled as such, unless a source is named.

## Intuition

Every event system eventually delivers the same event twice, delivers two events out of order, and disconnects at the worst moment; the only choice is whether those are tested paths or production surprises. The mental shift is to treat an event as a hint that state may have changed, not as the state itself. A consumer that re-reads current state and acts idempotently is naturally immune to duplicates, reordering and most staleness, while a consumer that executes payload instructions faithfully will eventually double-send, double-charge or review stale code. Design the boring machinery — dedupe store, sequence numbers, cursors, dead letters — before the clever agent behaviour, because the agent's initiative is only as trustworthy as the delivery contract underneath it.

## How it works / Formal framework

- **At-least-once plus dedupe store.** Stable event IDs, dedupe keyed by subscription and event ID with TTL beyond the replay window, ack after durable enqueue. Redelivery is normal traffic, measured, not an error path.
- **Ordering per aggregate only.** Partition by mailbox thread, repository branch or equivalent aggregate; sequence numbers with gap detection. Global ordering serialises the system for no correctness gain.
- **Replay cursors and bounded retention.** Per-subscription cursor, reconnect replay within retention, state-diff reconciliation beyond it. Infinite replay promises become storage incidents; reconciliation is the honest long tail.
- **Backpressure and coalescing.** Per-subscription queues, concurrency caps, burst coalescing to latest state, urgency classes with load shedding, dead-letter handling for poison events, slow-consumer isolation.
- **Authorisation and signing at delivery.** Signed webhooks with replay-window checks; subscription authorisation re-checked at delivery time so revoked permissions stop queued events, not just future subscriptions.

The quantitative spine is:

$$\text{duplicate rate}=\frac{\text{redeliveries absorbed by dedupe}}{\text{events delivered}}\qquad \text{delivery lag}=t_{\text{durable enqueue}}-t_{\text{event occurred}}$$

Duplicate rate should be visible and boring; a sudden zero usually means dedupe or metrics broke, not that providers became perfect. Delivery lag measured to durable enqueue, not to agent action, keeps transport health separate from agent latency.

## Diagram

```text
Source event with stable ID and sequence
        |
        v
Signed ingress, schema validation
        |
        v
Durable queue partitioned by aggregate
        |
        v
Dedupe, ordering check, coalescing
        |
        v
Agent re-reads state, idempotent action
```

## Worked example

Hypothetical worked example (illustrative numbers only). A mail provider retries a webhook batch three times during a partial outage. The first delivery enqueues durably and acks; the second and third hit the dedupe store and absorb without reaching the agent. Separately, two repository pushes arrive out of order: sequence numbers flag the regression, the trigger re-reads the current head, and the review starts once on the latest code. A client disconnects for six hours; on reconnect it replays from its cursor within the seven-day retention window, coalescing 214 queued triggers into 19 state re-reads. One subscription's authorisation was revoked during the outage, so its queued events are dropped at delivery-time check with an audit entry. Chaos tests in CI replay duplicate, out-of-order, gap and poison-event scenarios on every change to the delivery path, because each has already happened in production somewhere.

## Comparisons & trade-offs

| Approach | Strength | Weakness | When it wins |
|---|---|---|---|
| At-most-once, fire and forget | Simplest possible delivery | Silent loss; always-on agent misses exactly the important trigger | Disposable telemetry only |
| At-least-once plus idempotent consumer | Duplicates harmless, loss recoverable, testable | Dedupe store, cursors and idempotency design required | Default for agent triggers |
| Exactly-once transport claims | Beautiful slide | Unachievable across crashes and retries; hides consumer duties | Never as a design premise |
| Polling reconciliation only | No beta dependency, simple correctness | Latency and cost at scale, no true reactivity | Fallback and long-tail recovery path |

Review any Events design by asking what happens on duplicate, out-of-order, disconnect and revocation. Four concrete answers mean a delivery contract; adjectives mean a hope.

## Failure modes & traps

- Acknowledging before durable enqueue, converting crashes into silent event loss.
- Executing payload instructions instead of re-reading state, so stale duplicates cause real duplicate actions.
- Global ordering requirements that bottleneck fan-out behind one slow aggregate.
- Dedupe TTL shorter than provider retry plus replay windows, reopening duplicate actions.
- Authorising only at subscribe time while queued events outlive revoked consent.

## Interview follow-ups

**1. How long should dedupe records live?**
Beyond the maximum of provider retry window and replay retention, with the action ledger's idempotency keys as the second line of defence after TTL expiry.

**2. What goes in the event payload?**
IDs, aggregate key, sequence, timestamps and minimal metadata. Content is re-read under current authorisation, which also limits data leakage through the bus.

**3. Poison event keeps crashing the consumer. Path?**
Bounded retries with backoff, then dead-letter with alerting and a replay-after-fix tool; one poison event must not stall its partition indefinitely.

**4. How do you test beta wire-format change readiness?**
Adapter isolation plus contract tests: internal event schema is stable, beta mapping is one module, conformance tests swap with the spec.

**5. Where does backpressure signal to the source?**
Ingress rate limits and urgency-based shedding with explicit responses; silently accepting unbounded queues converts backpressure into memory failure.

## Mastery check

- Implement subscribe, deliver, dedupe and replay against a mock server.
- Write chaos tests for duplicate, out-of-order, gap, poison and revocation.
- Size retention, dedupe TTL and queue caps from stated traffic assumptions.
- Explain why exactly-once action is a consumer property, not a transport property.

## Sources

- Sydney Runkle, 2026-12-28, seed post: all-in on MCP for 2027, persistent agents, Tasks/Events/Skills/Elicitation/Apps, roadmap — https://lnkd.in/p/dFbmWssC (author claims labelled; 6B downloads unverified)
- MCP TypeScript SDK docs, Events extension (Beta, SEP-3415) — https://ts.sdk.modelcontextprotocol.io/v2/servers/events.html (primary source)
- MCP project, roadmap (updated 2026-11-16; current thinking, not firm commitments; next spec targeted 2027-03-30) — https://modelcontextprotocol.io/development/roadmap (primary source)
- MCP project, 2026-07-28 spec release: stateless core, MRTR elicitation, cache hints — https://blog.modelcontextprotocol.io/posts/2026-07-28/ (primary source)
- Re-verify fast-changing spec, extension-status and host-support claims against primary documentation before building or teaching; treat reported numbers as author claims until replicated.
