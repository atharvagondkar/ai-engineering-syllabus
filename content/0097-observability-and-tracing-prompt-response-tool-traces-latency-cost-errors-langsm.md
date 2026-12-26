---
title: Observability and tracing (prompt/response/tool traces, latency, cost, errors — LangSmith/Phoenix-style tooling at concept level)
group: TRACK B — AI foundations, LLMs, RAG, agents & evals
order: 97
---
# Observability and tracing (prompt/response/tool traces, latency, cost, errors — LangSmith/Phoenix-style tooling at concept level)

> B7. Evals, quality and observability [P0/L2–L3 — highest leverage]

## Definition

Observability for AI systems means recording enough structured detail about each request — inputs, prompts, retrieved context, model and tool calls, outputs, latency, token usage, cost, errors, and user outcome — to reconstruct, debug, and measure behaviour after the fact. Tracing links those records into a tree per request or agent run: a root span for the user task, child spans for retrieval, model calls, and tool executions. Tooling in the LangSmith/Phoenix family provides this capture, visualisation, and dataset-building layer; the concepts matter more than any vendor.

## Intuition

When a user reports "the assistant gave a wrong refund amount yesterday," observability decides whether you investigate or shrug. With traces, you replay the exact prompt, retrieved policy chunk, model version, and tool result — and discover the retriever returned last year's policy. Without them, you have an anecdote and a hope. AI systems fail in ways unit tests cannot enumerate; traces are the flight recorder that makes those failures diagnosable and convertible into eval cases.

## How it works / Formal theory

Instrument at the boundaries: every model call (model, version, prompt template version, input/output tokens, latency, finish reason), every retrieval (query, documents returned with scores), every tool call (name, arguments, result, duration, error), and the request envelope (user segment, session, feature flags, final outcome, feedback). Propagate a trace id through all of it, including async jobs and subagents, so one user task is one tree.

```text
trace = {trace_id, root: user_task,
  spans: [retrieval(query, docs, scores, ms),
          llm(model, prompt_version, tokens_in/out, ms, cost),
          tool(name, args, result_status, ms)],
  outcome: success/escalated/abandoned, feedback, total_cost, total_ms}
aggregates: p50/p95 latency by span, cost per task, error rate by tool/model,
            quality scores joined from judges/feedback — all sliceable by segment/version
```

Sampling and retention balance insight against cost and privacy. Full capture of prompts and outputs is invaluable for debugging and eval-building, and is also a concentrated store of user data: redact PII, encrypt, restrict access, set retention windows, and sample high-volume happy paths while keeping all errors, escalations, and negative-feedback traces. Structured fields beat free-text logs: you cannot aggregate what you cannot query.

The payoff loop: traces feed error analysis (cluster failures), golden datasets (promote real cases), cost management (find the expensive span), and incident response (scope blast radius by version and segment). Observability is therefore not monitoring decoration; it is the data supply chain for every other quality practice.

## Diagram

```text
+---------------------------------+
| Request                         |
+---------------------------------+
                 |
                 v
+---------------------------------+
| Trace spans: retrieval/LLM/tool |
+---------------------------------+
                 |
                 v
+---------------------------------+
| Latency, tokens, cost, errors   |
+---------------------------------+
                 |
                 v
+---------------------------------+
| Dashboards + alerts             |
+---------------------------------+
                 |
                 v
+---------------------------------+
| Debug by trace ID               |
+---------------------------------+
```

## Worked example

Hypothetical: escalation rate for a support assistant jumps from 18% to 26% on a Tuesday. Aggregate dashboards show no deploy that day. Trace slicing by model version reveals the provider silently shifted traffic to a new model snapshot; slicing by intent shows the increase concentrated in multi-step billing queries, where traces show the new model skipping a required account-lookup tool call and answering from memory. The team pins the previous model version, adds tool-call-required validation, and converts 40 traced failures into regression cases. Hypothetical time to diagnosis: under an hour with traces; without them, days of guessing. The incident also justifies version pinning and provider-change alerts.

## Comparisons & trade-offs

| Layer | Captures | Strength | Limit |
|---|---|---|---|
| Application logs | Events, errors | Cheap, familiar | Unstructured; no prompt/tool detail |
| LLM tracing (LangSmith/Phoenix-style) | Prompts, spans, tokens, cost, feedback | Replayable, eval-ready | Data volume, PII governance |
| Metrics/dashboards | Aggregated latency, cost, errors | Fast alerting | Cannot explain individual failures |
| Session replay / transcripts | User-visible conversation | Product insight | Misses retrieval/tool internals |
| Distributed tracing (OpenTelemetry-style) | Service-to-service spans | Whole-system view | Needs AI-specific span attributes |

## Failure modes & traps

- Logging outputs but not inputs/context: you see the wrong answer, never why. Capture prompt, retrieved docs, and tool results, with redaction.
- No version fields: model, prompt, index, and flag versions absent, so regressions cannot be attributed. Version everything that can change behaviour.
- PII hoarding: full transcripts retained forever with broad access. Redact, restrict, expire; deletion must reach trace stores.
- Sampling away the failures: aggressive sampling that keeps 1% of everything loses rare errors. Keep all errors/escalations/negative feedback; sample successes.
- Dashboards without drill-down: averages alert, but nobody can reach the offending traces. Every aggregate should click through to examples.
- Cost blindness per span: total spend known, culprit span unknown. Attribute tokens and cost to spans, features, and segments.

## Interview follow-ups

**Q1. What do you log for an LLM feature?** Trace tree per request: inputs, prompt/model/index versions, retrieval results, tool calls, outputs, tokens, latency, cost, errors, outcome, feedback — redacted and access-controlled.

**Q2. How do traces help beyond debugging?** They supply error analysis, golden-dataset cases, cost attribution, incident scoping, and judge/feedback joins for quality monitoring.

**Q3. How do you handle privacy in traces?** PII redaction, encryption, least-privilege access, retention limits, sampling successes while keeping failures, and deletion propagation.

**Q4. Latency p95 doubled. How do traces localise it?** Span-level latency breakdown shows whether retrieval, model, tool, or queueing grew, sliced by version and segment.

**Q5. Build or buy tracing tooling?** Concepts are standard (spans, attributes, sampling); LangSmith/Phoenix-style tools accelerate capture and eval integration, while OpenTelemetry-style standards avoid lock-in.

## Cheat sheet

- One trace tree per task; spans for retrieval, model, tools; propagate trace id everywhere.
- Log versions: model, prompt, index, flags — attribution depends on them.
- Tokens, latency, cost, errors per span; aggregates must drill to examples.
- Keep all failures; sample successes; redact PII; expire data.
- Traces feed evals, error analysis, cost control, incident response.
- Structured fields, not free-text logs — queryable or useless.
