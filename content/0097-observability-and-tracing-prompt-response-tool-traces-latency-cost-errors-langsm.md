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

## Deep dive — derivations, edge cases and decision rules

A trace is a tree of spans, and its quantitative behaviour follows from tree arithmetic. Total latency is not the sum of span durations when spans run in parallel; it is the critical path — the longest root-to-leaf chain — so optimising a span off the critical path changes cost but not user-visible latency, while a modest retrieval span on the path can dominate p95. Tail latency compounds across sequential calls: if an agent makes 10 sequential model or tool calls each with p95 latency $L$, the probability at least one call exceeds its p95 is $1-0.95^{10}\approx 40\%$, which is why agent p95 latency looks nothing like single-call p95 and why per-span percentile budgets must be allocated, not copied. Cost attribution is additive over spans, $C_{\text{trace}}=\sum_{\text{spans}}(t_{\text{in}}p_{\text{in}}+t_{\text{out}}p_{\text{out}})$, and joining that sum to outcome gives the unit economics that matter: cost per successful task, $E[C]/P(\text{success})$, which penalises cheap-but-failing configurations that cost-per-request flatters. Sampling introduces estimation: if happy-path traces are kept with probability $q=0.05$ and failures always, unbiased volume estimates need inverse-probability weighting, $\hat N=\sum_i 1/q_i$, and unweighted dashboards over sampled stores systematically overstate failure share by design.

$$C_{\text{per success}}=\frac{E[C_{\text{trace}}]}{P(\text{success})},\qquad \hat N=\sum_i \frac{1}{q_i},\qquad P(\text{any span}>p95)=1-0.95^{m}.$$

**Hypothetical sensitivity analysis.** A feature handles 2 million requests a day; a full trace with prompts, retrieved passages, and outputs averages 30 KB, so unsampled capture is 60 GB a day, about 1.8 TB a month before indexing overhead. Keeping all errors, escalations, and negative-feedback traces (say 8% of traffic) plus a 2% sample of successes cuts storage to roughly $0.08+0.02(0.92)\approx 9.8\%$, about 6 GB a day, while retaining every trace anyone will actually debug. The sensitivity that bites is elsewhere: if the success sample is 2% but a rare intent is 0.1% of traffic, that intent contributes only about 40 sampled traces a day, too few to estimate its judge-score trend; stratified sampling — higher keep rates for rare intents, new versions, and small languages — fixes estimation where uniform sampling starves it. Latency sensitivity: retrieval p95 400 ms, model p95 2.5 s, tool p95 800 ms in sequence gives a critical path near 3.7 s at p95-of-sum, but the true trace p95 is higher because the spans' bad draws do not coincide neatly; measuring only span p95s and adding them misstates the user experience in both directions.

Edge cases are governance-shaped. Prompts and retrieved documents concentrate PII and confidential content into one queryable store; redaction must happen at capture, access must be least-privilege with audit, retention must expire, and user-deletion requests must propagate into trace storage and any datasets derived from it. Trace IDs must propagate through queues, retries, and subagents or the tree fragments exactly where incidents live. Clock skew across services corrupts span ordering unless durations are measured locally and parentage is explicit. High-cardinality attributes — raw user IDs, full prompts as metric labels — explode metrics backends; keep them in trace attributes, never as metric dimensions. Finally, observability data is itself a product surface: if engineers cannot go from an alert to example traces in two clicks, the system will be bypassed under incident pressure.

Decision rules: instrument model, retrieval, and tool spans with version fields (model snapshot, prompt template, index version, flags) as non-negotiable attributes, since unattributable regressions are the costliest kind; keep 100% of failures, escalations, and negative feedback, sample successes stratified by intent and version, and weight estimates by inverse keep probability; alert on cost per successful task and critical-path p95, not raw spend or mean latency; set retention in tiers — full traces for weeks, aggregated metrics for quarters — and review trace-store access like production database access.

### Sources

- OpenTelemetry, *Traces* (concepts documentation) — https://opentelemetry.io/docs/concepts/signals/traces/
- LangChain, *LangSmith documentation* — https://docs.smith.langchain.com/

## Cheat sheet

- One trace tree per task; spans for retrieval, model, tools; propagate trace id everywhere.
- Log versions: model, prompt, index, flags — attribution depends on them.
- Tokens, latency, cost, errors per span; aggregates must drill to examples.
- Keep all failures; sample successes; redact PII; expire data.
- Traces feed evals, error analysis, cost control, incident response.
- Structured fields, not free-text logs — queryable or useless.
