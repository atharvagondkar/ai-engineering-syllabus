---
title: Functions compared: Lambda vs Cloud Functions vs Azure Functions
group: Latest — Dec 2026 update
order: 418
---
# Functions compared: Lambda vs Cloud Functions vs Azure Functions

> L18. Cloud deployment I: AWS vs Google Cloud vs Azure foundations (2026)

## Definition

Function platforms — AWS Lambda, Google Cloud Functions (2nd gen, on Cloud Run infrastructure), Azure Functions — run event-driven code snippets triggered by HTTP, queues, storage events, schedules and streams, billed per invocation and duration. In AI systems they implement tools, glue between services, document-processing steps and event reactions around the model, rather than hosting the model itself.

## Intuition

Agents need many small, bursty capabilities: fetch a record, convert a file, write a ticket, react to an upload. Functions give each capability an isolated, auto-scaling, pay-per-use home with its own IAM identity. The constraints — timeout, payload, cold start, statelessness — shape which tool designs fit.

## How it works / Formal theory

Trigger → function instance (microVM/container) → handler with event payload → downstream calls. Scaling is per-invocation concurrency with account/region limits; provisioned concurrency/reserved capacity mitigates cold starts on Lambda, min instances on Google/Azure equivalents. Limits to design around (verify current values): max duration (Lambda 15 min; Google/Azure configurable tiers), payload sizes (synchronous HTTP limits in MB range), memory/CPU coupling (Lambda CPU scales with memory), ephemeral storage, VPC networking cold-start/ENI behaviour (largely improved), and package/image size.

```text
cost = invocations x request_fee + GB_seconds x duration_rate
tool_latency = cold_start? + handler_time + downstream_time  (must fit agent tool timeout)
idempotency: key = hash(business_operation_id); store result, return on duplicate delivery
```

Event delivery is at-least-once for queues/streams: idempotency keys, deduplication stores and DLQs (dead-letter queues) with alarms are mandatory design elements. Durable orchestration (Step Functions, Workflows, Durable Functions) coordinates multi-step/long-running flows beyond single-function timeouts, with state, retries and human-approval waits.

## Diagram

```text
+--------------------------------------------------------------------+
| Functions compared: Lambda vs Cloud Functions vs Azure Functions   |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 1. Functions = event glue and agent tools, not model hosting       |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 2. At-least-once delivery: idempotency + DLQ always                |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 3. Timeout/payload/cold-start limits shape tool design             |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 4. One function, one least-privilege identity per tool             |
+--------------------------------------------------------------------+
```


## Worked example

Hypothetical MCP tool backed by Lambda: `create_ticket` tool invoked by agent. API gateway/tool gateway authenticates agent token, function validates arguments against schema, checks idempotency table for operation ID (duplicate agent retry returns original ticket instead of creating second), calls ITSM API with vaulted credential via IAM-scoped secret access, writes audit record, returns ticket ID. Async failures go to DLQ with alarm; p95 latency 600 ms warm, cold start adds ~400 ms on idle — provisioned concurrency for business-hours profile. Payloads are small JSON; document conversion tool instead receives S3 event, processes file in function with ephemeral storage, writes result to bucket, emits completion event. Each tool gets its own function and least-privilege role.

## Comparisons & trade-offs

| Dimension | AWS Lambda | Google Cloud Functions | Azure Functions |
|---|---|---|---|
| Runtime base | Firecracker microVMs | Cloud Run (2nd gen) | App Service / container plans |
| Triggers | API GW, SQS, S3, EventBridge, streams | HTTP, Pub/Sub, storage, Eventarc | HTTP, Service Bus, Blob, Event Grid, timers |
| Max duration | 15 min | Tier-dependent (up to 60 min HTTP class) | Plan-dependent |
| Cold-start control | Provisioned concurrency, SnapStart (Java) | Min instances | Premium plan / always-ready |
| Orchestration | Step Functions | Workflows | Durable Functions |
| Identity | IAM execution role | Service account | Managed identity |
| AI fit | Tool functions, event glue, Bedrock integration | Vertex AI adjacent glue | Azure OpenAI adjacent glue |

Verify current limits/pricing per platform before committing designs.

## Failure modes & traps

- Non-idempotent tools under at-least-once delivery creating duplicate tickets/orders/charges.
- Function timeout shorter than downstream LLM/tool call; retries multiply cost and side effects.
- Payload limits exceeded by base64 documents/images passed inline instead of object-storage references.
- Cold starts in agent tool path breaching interaction latency; provisioned concurrency/min instances unbudgeted.
- Over-privileged execution role shared across tools; one function compromise reaches everything.
- No DLQ/alarm: poison events retry silently or vanish.
- Synchronous chains of functions (function calling function calling function) accumulating latency and failure modes; use queues/orchestration.

## Interview follow-ups

**Q1. Design an MCP tool as a function.** Model answer: authenticated gateway, schema validation, idempotency store, least-privilege role, vaulted downstream credential, audit log, DLQ, latency budget including cold start.

**Q2. Functions vs containers for tools?** Model answer: functions for bursty event glue and small tools; containers for sustained load, long duration, custom runtime/GPU, streaming.

**Q3. Handle at-least-once delivery?** Model answer: idempotency keys on business operation, deduplication store, DLQ with alarms, safe retry semantics.

**Q4. Long-running workflow?** Model answer: durable orchestration (Step Functions/Workflows/Durable Functions) with state, retries, human approval; functions as steps.

**Q5. Cold-start strategy?** Model answer: provisioned concurrency/min instances on SLO paths, slim packages, runtime choice, measure cold p95 contribution.

## Deep dive — derivations, edge cases and decision rules

### Cold-start budget, derived

Treat a tool call as a latency budget, not a hope. If the agent framework allows $T_{tool}$ per tool and the downstream API needs $T_{down}$ at p95, the function platform may spend at most the remainder on queueing, init and handler code. Concurrency follows Little's law: with arrival rate $\lambda$ requests/second and mean duration $W$ seconds, mean in-flight executions are $L=\lambda W$, and provisioned/minimum instances must cover a high percentile of $L$, not its mean, because arrivals are Poisson-like and bursty.

$$T_{init}^{max}=T_{tool}-T_{down}^{p95}-T_{handler}^{p95}-T_{margin},\qquad N_{warm}\approx \lambda W+z\sqrt{\lambda W}$$

The square-root term is the burst allowance: at $\lambda W=100$, fluctuations of order $\sqrt{100}=10$ are routine, so provisioning exactly 100 warm slots still cold-starts regularly. Cost splits the same way: on-demand billing pays only for executed GB-seconds, while provisioned concurrency (Lambda), minimum instances (Cloud Functions/Cloud Run) or a Premium/always-ready plan (Azure) converts latency insurance into a fixed hourly charge, worthwhile only when cold starts actually breach the budget.

### Second hypothetical (distinct from the worked example)

Hypothetical: a `lookup_order` tool sees $\lambda=30$ req/s at peak, mean duration $W=0.25$ s, so $L=7.5$ concurrent executions; provisioning $N_{warm}=14$ covers roughly mean plus two square-root units. Warm p95 is 220 ms, cold init adds 700 ms, and the agent tool timeout is 1,500 ms with downstream p95 of 600 ms, leaving $T_{init}^{max}\approx500$ ms after margin — a cold start alone can therefore breach the budget even though averages look fine. Sensitivity: if a downstream slowdown doubles $W$ to 0.5 s, $L$ doubles to 15 and the same 14 warm slots saturate, so cold starts and throttling appear together precisely during the incident; if traffic instead falls to 3 req/s overnight, 14 always-warm slots are mostly idle spend and a schedule-based floor of 2 is cheaper with acceptable first-call latency.

### Edge cases and failure modes

Scale-out is not instantaneous on any cloud: a step from 0 to 500 concurrent invocations hits account/region concurrency quotas and per-function scaling rates, producing throttles that agents retry into a self-inflicted storm unless retries use jittered backoff and a concurrency cap per tool. VPC-attached functions can add networking setup to init on some configurations, and large container images or heavy ML imports inflate init far beyond the platform floor — measure init separately from handler time in logs. Synchronous payload limits (single-digit MB) silently break tools that return whole documents; return a signed object-store URL plus a summary instead. Finally, a function that times out after committing a side effect but before responding is indistinguishable from one that never ran, which is why the idempotency record must be written before, or atomically with, the side effect.

### Decision rules

- If $T_{init}^{p95} > T_{init}^{max}$ on a user-facing tool, then buy warm capacity (provisioned concurrency/min instances) sized by $N_{warm}$ above; if the tool is async or batch, then accept cold starts and spend nothing.
- If mean duration exceeds roughly 5 minutes, payloads exceed a few MB, or the step needs a GPU/local model, then move it to containers/VMs and keep the function as a thin trigger.
- If one tool's blast radius differs (payments vs read-only lookup), then split functions and IAM roles per tool even when a shared function would be cheaper.
- If throttles appear while downstream latency is rising, then cap function concurrency to protect the downstream rather than raising quotas blindly.

### Sources

- [AWS Lambda — Understanding Lambda function scaling and concurrency](https://docs.aws.amazon.com/lambda/latest/dg/lambda-concurrency.html)
- [Microsoft Learn — Azure Functions scale and hosting](https://learn.microsoft.com/en-us/azure/azure-functions/functions-scale)

## Cheat sheet

- Functions = event glue and agent tools, not model hosting.
- At-least-once delivery: idempotency + DLQ always.
- Timeout/payload/cold-start limits shape tool design; verify current values.
- One function, one least-privilege identity per tool.
- Pass object references, not inline documents.
- Durable orchestration for multi-step/long-running flows.

Observability per function closes the loop: structured logs with correlation IDs from agent trace to function invocation to downstream call, duration/cold-start metrics, error and DLQ alarms, and cost attribution per tool. When an agent action fails, the trace should show whether the model chose badly, the tool failed, or the downstream system rejected — three different fixes that look identical without instrumentation.


Security review for function-based tools includes dependency scanning of deployment packages, runtime version lifecycle (deprecated runtimes lose patching), and environment-variable hygiene. Small functions accumulate into a large attack surface precisely because each looks trivial; inventory, ownership and patching cadence must scale with count, not with individual function size.

## Primary sources & fact-check

- [AWS docs — Amazon Bedrock AgentCore overview (Harness, Runtime, Memory, Gateway, Identity and companion services)](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/what-is-bedrock-agentcore.html)
- [Google Cloud docs — Gemini Enterprise Agent Platform, agents overview (Agent Runtime, Sessions, Memory Bank)](https://cloud.google.com/gemini-enterprise-agent-platform/agents)
- [Microsoft Learn — What is Microsoft Foundry Agent Service? (prompt, voice-based prompt and hosted agents)](https://learn.microsoft.com/en-us/azure/foundry/agents/overview)

*Checked 2026-12-26 against the primary source(s) above; vendor/protocol names, defaults and deprecations change — re-verify before relying on them in a design or interview answer.*
