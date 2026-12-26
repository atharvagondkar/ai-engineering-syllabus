---
title: Tracing/observability
group: Latest — Dec 2026 update
order: 262
---
# Tracing/observability

> L5. Evals, observability & LLMOps (2026)

## Definition

Tracing for AI systems records each request as a tree of spans — model calls, tool calls, retrieval, reranking, guardrails — with inputs, outputs, token counts, latency, cost, and errors attached. OpenTelemetry's GenAI semantic conventions standardise attribute names (model, token usage, finish reasons) so traces are portable across backends; LangSmith, Langfuse, Phoenix/Arize, and similar tools provide AI-specific visualisation, dataset capture, and evaluation hooks on top of trace data.

## Intuition

When a user reports "the bot gave a wrong answer", a traditional log line saying `POST /chat 200 1.2s` is useless. You need to replay the exact prompt, retrieved chunks, tool calls, and model outputs for that request. Traces are flight recorders for nondeterministic systems: without them, debugging is re-running and hoping; with them, every failure is inspectable, clusterable, and convertible into an eval case.

## How it works / Formal theory

Instrumentation: wrap model/tool/retrieval calls in spans under a trace id propagated through the request (and across agent sub-calls, queues, and services). Span attributes follow GenAI conventions: `gen_ai.system`, `gen_ai.request.model`, `gen_ai.usage.input_tokens/output_tokens`, plus your own: prompt version, feature, user/tenant (hashed where required), experiment arm, cost computed from token counts and price table. Events on spans capture prompt/response content where policy allows, with redaction for PII/secrets and sampling controls for volume.

```
trace_id=abc123
  span agent_run            4.2s  cost=$0.031  outcome=success
    span llm_call           0.9s  model=X in=2,340 out=180 prompt_v=14
    span tool search_docs   0.3s  results=8  recall_proxy=0.82
    span llm_call           1.4s  model=X in=5,120 out=420
    span guardrail_check    0.05s verdict=pass
```

Derived observability: latency breakdown by stage (retrieval vs generation vs tools), cost per feature/user/task, error rates by tool, token distributions, cache hit rates, and quality signals joined from feedback and online evals. Trace sampling: keep 100% of errors and low-rated interactions, sample successes; tail-based sampling decides after outcome known. Retention and privacy: prompts contain user data — set retention windows, access controls, redaction pipelines, and regional storage per policy; observability must not become the breach.

Feedback loop integration: one click from a bad trace to an eval dataset case; dashboards alerting on cost spikes, latency regressions, error-rate jumps, and quality-proxy drops after deploys. Trace data also powers error analysis: sample failures, cluster by pattern, fix the largest cluster, verify in evals.

## Diagram

```text
  tracing & observability:
  request --> span tree [retrieval][model][tool][model]
  each span: I/O, tokens, latency, cost, release_id, user/feature
        --> store --> debug single runs; aggregate cost/latency/
        quality by slice; alert on drift/error/cost anomalies
  redact PII at capture; sample smartly at volume
```

## Worked example

Hypothetical: support copilot, answer quality complaints spike after a deploy. Traces sliced by prompt version show v15 (new) with retrieval span returning 8 chunks but average chunk relevance score down 30% vs v14 — the deploy also changed chunking config, and smaller chunks diluted relevance. Latency unchanged, cost unchanged, errors flat: only trace-level stage metrics reveal it. Rollback of chunking config restores relevance; v15 prompt re-ships alone and quality holds. A second incident: cost per task triples overnight; traces show one tenant's agent looping tool calls (47 calls/run vs median 4) after a tool description change; step-cap alert fires, description reverted, loop-detection rule added. Both fixes took under an hour because the evidence was already recorded.

## Comparisons & trade-offs

| Approach | Visibility | Cost/effort | Limitation |
|---|---|---|---|
| Plain application logs | Request-level only | Minimal | No prompt/tool/retrieval detail |
| OpenTelemetry GenAI spans | Portable, vendor-neutral traces | Instrumentation work | Need backend + AI views |
| LangSmith / Langfuse / Phoenix | AI-native UI, evals, datasets | Vendor cost, data sharing review | Lock-in, residency questions |
| Self-hosted (OTel + ClickHouse etc.) | Full control, residency | Ops burden | Build dashboards/eval hooks |
| Full content capture | Perfect replay | Storage, privacy risk | Redaction/retention mandatory |
| Metadata-only spans | Cheap, safer | Cannot replay failures | Debugging blind spots |

## Failure modes & traps

- No trace propagation across queues/subagents: one user request becomes five disconnected traces.
- Capturing raw prompts with PII/secrets into a third-party tool without redaction, retention, or access control.
- Sampling uniformly at 1%: rare failures never captured. Keep errors and negative feedback at 100%.
- Metrics without versions: latency/cost/quality not sliced by prompt/model/config version, so deploys cannot be blamed or cleared.
- Traces nobody looks at: no alerts on cost/error/quality proxies, no path from trace to eval case.
- Cardinality explosions: user ids and raw queries as metric labels crushing the metrics backend. Labels for dimensions, attributes for detail.

## Interview follow-ups

**Q1. What belongs in an LLM trace span?** Model, prompt version, token usage, latency, cost, finish reason, tool name/arguments summary, retrieval counts/scores, outcome, and content subject to redaction policy — under a propagated trace id.

**Q2. OpenTelemetry GenAI conventions — why care?** Standard attribute names make traces portable across backends and tools, avoiding lock-in to one vendor's schema.

**Q3. Sampling strategy?** 100% of errors/negative feedback, sampled successes, tail-based decisions; retention and redaction per privacy policy.

**Q4. How do traces feed improvement?** Error analysis clustering, one-click conversion of failures to eval cases, deploy-sliced quality/cost alerts, and verification that fixes moved stage metrics.

**Q5. Privacy handling for prompt capture?** Redact PII/secrets at capture, hash identifiers, retention windows, access controls, regional storage, and metadata-only mode where policy requires.

## Cheat sheet

- Trace = span tree per request: model, tools, retrieval, guardrails, with tokens/cost/latency.
- OTel GenAI conventions for portability; slice everything by prompt/model/config version.
- Sample smart: all errors and bad feedback, fraction of successes.
- Redact and retain per policy; observability data is sensitive data.
- Close the loop: trace → failure cluster → eval case → fix → verify.
