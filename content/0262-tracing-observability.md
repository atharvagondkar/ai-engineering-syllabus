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

## Deep dive — derivations, edge cases and decision rules

### Sampling changes the estimator, not just the bill

Trace storage scales with request volume, spans per request, and content captured per span. Sampling reduces that product, but naive averages over sampled traces become biased when errors are kept at a higher rate than successes. Inverse-probability weighting repairs the estimate: each retained trace contributes its measured value divided by its retention probability. A success sampled at $2\%$ therefore represents fifty successes in aggregate estimates, while an always-retained error represents itself.

$$
\hat{\mu}=\frac{1}{N}\sum_{i\in\mathrm{kept}}\frac{x_i}{\pi_i}, \qquad \mathrm{Storage/day}=N \cdot \bar{s} \cdot r_{\mathrm{effective}}
$$

Here $\pi_i$ is the retention probability for trace $i$, $\bar{s}$ mean stored trace size, and $r_{\mathrm{effective}}$ the overall retained fraction. Latency attribution needs similar care. Summing span durations double-counts parallel tool calls and asynchronous children; the user-visible delay follows the critical path through the span tree, not the arithmetic total. Clock skew across services can produce child spans that appear to start before parents, so trace assembly should tolerate small negative offsets and record monotonic durations locally. Cardinality is the metrics analogue of storage blow-up: tenant, model, prompt version, and outcome are manageable dimensions, whereas raw query text or user identifier as a metric label creates unbounded series that can overwhelm the backend even when trace storage itself is healthy.

### A second, quantified scenario

Consider a hypothetical assistant handling 18 million requests per day, with an average stored trace of 42 KB after redaction. Capturing everything would write $18\times10^6 \times 42$ KB, roughly 756 GB per day before replication and indexes. Suppose errors are $0.4\%$ of traffic and always retained, while successes are sampled at $2\%$. The effective retention rate is about $0.004+0.996 \times 0.02\approx0.0239$, yielding near 430,000 traces and about 18 GB per day. Sensitivity to content capture is severe: if prompts and tool payloads raise mean trace size to 120 KB, the same policy writes roughly 52 GB per day, and thirty days of retention approaches 1.6 TB before replication. Raising success sampling from $2\%$ to $10\%$ improves rare-slice visibility but multiplies the success portion fivefold. Tail-based sampling can target slow or expensive traces, yet the decision buffer must hold spans until the outcome is known, trading storage savings for memory and ingestion complexity.

### Blind spots and privacy hazards

Head-based sampling decides before knowing whether a request will fail, so the most interesting traces are discarded at the same rate as routine ones. Broken context propagation through queues, cron jobs, and subagents fragments one user journey into unrelated traces. Over-redaction can remove the exact entity needed to reproduce a bug, while under-redaction turns the observability platform into a concentrated store of secrets, health details, or proprietary documents. Token counts reported by providers may exclude cached tokens, reasoning tokens, or tool-result tokens depending on API version, making cost attribution drift. Feedback joined by session rather than trace can blame the wrong answer in multi-turn conversations. Dashboards averaging across prompt versions, tenants, and languages can hide a severe regression in one segment behind stable global means.

### Rules for capture and retention

- If errors and negative feedback are under $1\%$ of traffic, then retain them at $100\%$ and sample successes, applying inverse-probability weights to aggregate estimates.
- If projected trace storage exceeds the approved daily budget, then reduce content capture or success sampling before reducing error retention.
- If a span attribute has unbounded distinct values, then keep it as trace metadata and never promote it to a metric label.
- If prompt or tool content contains regulated data, then redact at capture, restrict access by role, and set retention by data class rather than one global window.
- If p95 latency regresses while mean span durations stay flat, then inspect queueing and critical-path spans before blaming model generation.

### Sources

- [OpenTelemetry GenAI semantic conventions repository](https://github.com/open-telemetry/semantic-conventions-genai)
- [W3C Trace Context Recommendation](https://www.w3.org/TR/trace-context/)

## Cheat sheet

- Trace = span tree per request: model, tools, retrieval, guardrails, with tokens/cost/latency.
- OTel GenAI conventions for portability; slice everything by prompt/model/config version.
- Sample smart: all errors and bad feedback, fraction of successes.
- Redact and retain per policy; observability data is sensitive data.
- Close the loop: trace → failure cluster → eval case → fix → verify.
