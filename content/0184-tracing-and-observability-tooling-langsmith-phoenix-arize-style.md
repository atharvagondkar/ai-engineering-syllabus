---
title: Tracing and observability tooling (LangSmith/Phoenix/Arize-style)
group: TRACK C — AI Engineering (builder track)
order: 184
---
# Tracing and observability tooling (LangSmith/Phoenix/Arize-style)

## Definition
Tracing and observability tooling for LLM applications (LangSmith, Phoenix/Arize-style platforms, or OpenTelemetry-based stacks) records each request as a trace of spans — model calls, retrieval, tool executions, guardrails — with inputs, outputs, token counts, latency, and cost. It answers the operational questions logs alone cannot: what did the model see, which step failed, what changed between versions, and where time and money went.

## Intuition
Debugging an LLM feature without traces is reconstructing a conversation from a single screenshot of the last message. Traces are the flight recorder plus the itemised bill: every prompt, retrieved chunk, tool result, and token count, linked and searchable. When a user reports a bad answer, the difference between a five-minute fix and a week of guessing is whether you can replay exactly what happened.

## How it works / Formal theory
Instrumentation wraps model and tool calls in spans with a shared trace id, parent-child structure mirroring the call tree, and standard attributes: model, prompt version, tokens in/out, latency, cost, status, and sampled payloads. Data flows to a store supporting filtering by user, version, error, cost, or quality score; evaluation jobs attach scores to traces; datasets are built from selected traces for regression testing.

```text
trace: request_id
 ├─ span retrieval (query, chunks, scores, 180ms)
 ├─ span llm_call (model, prompt_v, tokens 2.1k/340, TTFT, cost)
 ├─ span tool: order_lookup (args hash, status, 240ms)
 └─ span llm_call (final answer, tokens, cost)
aggregate: p95 latency by stage, cost/task by version, error rate by tool
```

OpenTelemetry semantic conventions for GenAI aim to standardise attributes so tooling is interchangeable. Sampling balances cost and completeness: 100% of metadata, sampled payloads, full capture for errors and flagged interactions.

## Diagram

```text
  app/agent --spans--> [tracer: LangSmith / Phoenix / Arize style]
  span tree: request > retrieval > model call > tool call > model
  each span: inputs, outputs, tokens, latency, cost, release_id
        |
        v
  debug one bad run end-to-end; aggregate: cost/latency by feature,
  failure clusters --> new eval cases
```

## Worked example
Hypothetical: users reported the assistant "making up order statuses". Traces showed the order-lookup tool timing out in 7% of requests and the model, receiving an empty result, improvising a plausible status. The fix was twofold: tool timeout handling returning an explicit error the prompt instructed the model to disclose, and a retry. Without traces, the team had been tuning prompts for weeks; with traces, the failure localised in an afternoon. Cost views from the same system revealed one feature's retries doubling its token spend.

## Comparisons & trade-offs
| Approach | Strength | Limitation |
|---|---|---|
| Application logs | Cheap, familiar | Unstructured, no call-tree, hard to query |
| LLM tracing platform | Purpose-built UI, evals, datasets | Vendor cost, data residency questions |
| OpenTelemetry + generic backend | Portable, unified with services | LLM-specific views need building |
| Provider dashboards | Zero setup | Only provider-side view, no app context |

## Failure modes & traps
Logging full prompts and outputs without PII controls, creating a sensitive-data lake with broad access. Instrumentation overhead or synchronous export adding latency to user requests. Sampling that drops exactly the error traces needed. Traces without version attributes, so regressions cannot be sliced by release. Collecting everything and reviewing nothing — dashboards nobody owns. Vendor lock-in through proprietary formats with no export. And treating traces as evaluation: they show what happened, not whether it was good, until scores are attached.

## Interview follow-ups
**Q: What must a trace contain?** A: Span tree with model/prompt versions, tokens, latency, cost, tool calls, retrieval results, status — plus sampled, redacted payloads.
**Q: Sampling strategy?** A: All metadata; payloads sampled, errors and flagged traces kept fully; retention by sensitivity.
**Q: How do traces feed improvement?** A: Failure mining into eval datasets, version comparisons, cost/latency optimisation, regression replay.
**Q: Build on OpenTelemetry or buy platform?** A: OTel conventions for portability; platform for LLM-specific analysis speed — weigh residency, cost, team size.
**Q: Privacy controls?** A: Redaction at capture, access controls, retention limits, regional storage, audit of trace access.

## Implementation notes
Instrument from the first prototype; retrofitting traces after launch means the earliest, most instructive failures are unrecorded. Standardise attribute names across services so traces join up across team boundaries. Attach user feedback and quality scores to trace ids, closing the loop from complaint to evidence. Build saved views for the questions asked weekly: cost by feature, latency by stage, errors by tool, quality by version. Set retention deliberately — hot storage for recent traces, archived aggregates for trends. Review access permissions quarterly; traces concentrate prompts, documents, and user data. Evaluate platforms on export formats and self-hosting options before data gravity makes switching painful. Finally, assign ownership: someone reviews error and cost anomalies weekly, or observability becomes expensive storage.

Trace data also powers cost accountability: attributing tokens and spend to features, customers, and versions turns arguments about the AI bill into queries. Set retention and sampling with finance and compliance in the room, since traces serve billing disputes and audits as well as debugging. Beware cardinality explosions in metrics derived from traces — labelling by user id or prompt text destroys time-series stores; keep high-cardinality detail in the trace store and aggregate deliberately. Finally, test instrumentation itself: a broken exporter that silently drops spans during an incident is a second failure layered on the first.

## Cheat sheet
- Trace = span tree: retrieval, model calls, tools, guardrails, with versions/tokens/cost.
- Metadata always; payloads sampled and redacted; errors kept fully.
- Slice by prompt/model version or regressions stay hidden.
- Mine traces into eval datasets; attach quality scores.
- OpenTelemetry conventions reduce lock-in.
