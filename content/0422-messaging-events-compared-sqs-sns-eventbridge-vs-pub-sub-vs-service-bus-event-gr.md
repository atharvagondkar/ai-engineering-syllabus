---
title: Messaging/events compared: SQS/SNS/EventBridge vs Pub/Sub vs Service Bus/Event Grid
group: Latest — Dec 2026 update
order: 422
---
# Messaging/events compared: SQS/SNS/EventBridge vs Pub/Sub vs Service Bus/Event Grid

> L18. Cloud deployment I: AWS vs Google Cloud vs Azure foundations (2026)

## Definition

Messaging and event services decouple producers from consumers through queues (point-to-point, one consumer processes each message) and pub/sub topics (fan-out, every subscriber gets a copy). The cloud mappings are AWS SQS (queue), SNS (fan-out) and EventBridge (event routing); Google Cloud Pub/Sub (both patterns) with Eventarc; and Azure Service Bus (enterprise queues/topics) with Event Grid (event routing). For AI systems they carry asynchronous agent jobs, document-ingestion tasks, webhook deliveries, and completion notifications — anywhere work outlives an HTTP request.

## Intuition

An LLM call takes seconds; an agent run takes minutes. Holding an HTTP connection open for that is fragile, so you hand the job to a queue and let workers pull at their own pace. The queue is a shock absorber: a traffic spike becomes queue depth instead of cascading timeouts, and a crashed worker's message reappears for another worker. The price is that delivery is at-least-once in practice, ordering is weak unless you pay for it, and "exactly once" is an illusion you simulate with idempotent consumers.

## How it works / Formal theory

Core mechanics: a consumer receives a message, which becomes invisible for a visibility timeout; deleting it acknowledges success, while timeout expiry redelivers it. After a configured number of failed receives, the message moves to a dead-letter queue (DLQ) for inspection. FIFO/ordered variants (SQS FIFO, Pub/Sub ordering keys, Service Bus sessions) preserve order within a group at throughput cost. Fan-out topics push copies to many subscribers; event buses route by content rules to targets.

```text
required workers   = arrival_rate x avg_processing_time / target_utilisation
queue wait (Little) L = lambda x W   # depth = arrival rate x time in system
visibility timeout > p99 processing time, else duplicate processing mid-flight
idempotency: store processed message_id / job_id; on redelivery, return prior result
retry policy: exponential backoff with jitter; max receives -> DLQ; DLQ depth alarm > 0
```

Idempotent consumers carry the correctness weight: every job carries a client-generated idempotency key, side effects (tool calls, emails, charges) check-and-record that key transactionally, and redelivery becomes harmless. Poison messages — malformed payloads that always crash the worker — must land in the DLQ quickly rather than blocking the queue, and DLQ replay needs a runbook, not just an alarm. Payload limits matter for AI: SQS caps messages at 256 KB, so documents and images travel by reference (object-store URI) with the message carrying pointers and metadata. Long agent runs also need heartbeat/visibility extension or a state machine outside the queue, because a 20-minute job cannot hide inside a 5-minute visibility window without renewal.

## Diagram

```text
+--------------------------------------------------------------------+
| Messaging/events compared: SQS/SNS/EventBridge vs Pub/Sub vs       |
| Service Bus/Event Grid                                             |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 1. SQS/SNS/EventBridge (AWS), Pub/Sub/Eventarc (Google), Service   |
| Bus/Event Grid (Azure)                                             |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 2. Delivery is at-least-once; exactly-once is simulated with       |
| idempotency keys                                                   |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 3. Visibility timeout must exceed p99 processing time or be        |
| heartbeat-extended                                                 |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 4. DLQ + alarm + throttled replay is part of the design, not an    |
| afterthought                                                       |
+--------------------------------------------------------------------+
```


## Worked example

Hypothetical: an async agent pipeline receives 300 jobs/minute at peak; each run averages 90 seconds of worker time. Required concurrency is 300/60 x 90 = 450 workers at 100% utilisation, so provision autoscaling to about 560 at 80% target. Jobs are submitted with idempotency keys; the API writes the job row and enqueues in one flow, returning a job id for polling/webhook completion. Visibility timeout is 180 seconds with heartbeat extension for long runs. A downstream tool outage causes failures: retries back off 30 s, 2 min, 8 min; after 5 receives messages go to the DLQ. In this hypothetical incident 1,200 jobs dead-letter over 40 minutes; once the tool recovers, operators replay the DLQ at a throttled 50/minute to avoid a thundering herd, and idempotency keys ensure the 3% that had actually completed before failing do not double-send customer emails.

## Comparisons & trade-offs

| Need | AWS | Google Cloud | Azure | Notes |
|---|---|---|---|---|
| Work queue | SQS | Pub/Sub subscription | Service Bus queue | Visibility/ack semantics differ in detail |
| Fan-out | SNS | Pub/Sub topic | Service Bus topic / Event Grid | Push vs pull delivery options |
| Event routing | EventBridge | Eventarc | Event Grid | Content-based rules, SaaS sources |
| Ordering | SQS FIFO (message groups) | Ordering keys | Sessions | Throughput cost per group |
| Dead-lettering | DLQ per queue | Dead-letter topic | DLQ subqueue | Replay tooling varies; build your own |
| Max payload | 256 KB (SQS) | 10 MB (Pub/Sub) | 256 KB–100 MB by tier | Pass large artefacts by reference |

## Failure modes & traps

- **Exactly-once assumption**: duplicates are normal; a non-idempotent consumer double-charges, double-sends, or double-books.
- **Visibility timeout too short**: slow agent runs get redelivered while still executing, doubling cost and side effects.
- **No DLQ alarm or replay path**: failed jobs silently accumulate; users discover losses before engineers do.
- **Queue as database**: storing the only copy of job state in messages; keep state in a database, messages carry ids.
- **Retry storms**: fixed-interval retries synchronise after an outage and re-crush the dependency; jitter and caps are mandatory.
- **Ordering assumed globally**: only per-group ordering exists; cross-group sequencing needs explicit design.

## Interview follow-ups

**Q1. Design an async agent job pipeline.** API persists job + idempotency key, enqueues id; workers pull, heartbeat, checkpoint state to a database, emit completion events; retries with backoff, DLQ with replay; status via polling or webhook.

**Q2. How do you achieve effectively-once processing?** At-least-once delivery plus idempotent consumers: dedupe table keyed by job id, transactional side-effect recording, and safe-to-repeat tool calls.

**Q3. Queue or pub/sub for job completion events?** Pub/sub fan-out: billing, notifications, and analytics each subscribe independently; a queue would force consumers to compete for the same message.

**Q4. A poison message keeps crashing workers. Response?** Max-receive count routes it to the DLQ; alarm, inspect payload, fix producer validation, replay or discard with an audit note.

**Q5. How do you size worker autoscaling?** Workers = arrival rate x processing time / target utilisation (Little's law), scale on queue depth and oldest-message age, cap concurrency to protect downstream quotas.

## Cheat sheet

- SQS/SNS/EventBridge (AWS), Pub/Sub/Eventarc (Google), Service Bus/Event Grid (Azure).
- Delivery is at-least-once; exactly-once is simulated with idempotency keys.
- Visibility timeout must exceed p99 processing time or be heartbeat-extended.
- DLQ + alarm + throttled replay is part of the design, not an afterthought.
- Little's law: depth = arrival rate x time in system; workers = rate x duration / utilisation.
- Large payloads by reference: message carries object-store URI, not the document.

## Primary sources & fact-check

- [AWS docs — Amazon Bedrock AgentCore overview (Harness, Runtime, Memory, Gateway, Identity and companion services)](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/what-is-bedrock-agentcore.html)
- [Google Cloud docs — Gemini Enterprise Agent Platform, agents overview (Agent Runtime, Sessions, Memory Bank)](https://cloud.google.com/gemini-enterprise-agent-platform/agents)
- [Microsoft Learn — What is Microsoft Foundry Agent Service? (prompt, voice-based prompt and hosted agents)](https://learn.microsoft.com/en-us/azure/foundry/agents/overview)

*Checked 2026-12-26 against the primary source(s) above; vendor/protocol names, defaults and deprecations change — re-verify before relying on them in a design or interview answer.*
