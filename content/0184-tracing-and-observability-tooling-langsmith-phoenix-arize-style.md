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

## Deep dive — derivations, edge cases and decision rules

### Sampling without lying to yourself

Head sampling decides at request start whether to keep a trace, which is cheap but blind: you cannot know a request will error before it runs. Tail sampling buffers spans and decides after completion, keeping errors and slow traces preferentially, at the cost of memory and a collector tier. Whichever you choose, estimates must be reweighted. If trace $i$ is retained with probability $p_i$ and carries cost $c_i$, the Horvitz–Thompson estimator

$$\hat C=\sum_{i\ \mathrm{retained}} \frac{c_i}{p_i}$$

is unbiased for total spend, whereas naively summing retained traces undercounts by roughly the sampling factor and, worse, distorts comparisons when $p_i$ differs by route or error status. The same logic applies to latency percentiles, which cannot be reweighted as simply: a sample enriched for slow traces yields a p95 that describes your sampling policy, not your users, unless you compute quantiles with inverse-probability weights. Span overhead follows its own arithmetic. Each span costs serialisation, network export and storage; synchronous export puts that cost on the user's critical path, while an in-process queue with a bounded buffer converts overload into dropped spans — a deliberate trade that must be metered, because silent drops during incidents remove exactly the evidence you opened the tool to find.

### Storage maths for a travel-planning agent

Take a hypothetical planner handling $2.4$ million requests a day, averaging $9$ spans per trace at $1.8$ KB per span once attributes and truncated payloads are included. Full retention is $2.4\times10^6 \times 9 \times 1.8\ \mathrm{KB}\approx 38.9$ GB per day, or about $1.17$ TB for a $30$-day hot window before replication and indexing, which commonly multiply the bill by two to three. A policy of keeping all error traces (assume $1.5\%$ of traffic), all traces slower than $8$ s (another $1\%$), and a $5\%$ uniform sample of the rest retains roughly $7.4\%$ of volume — under $3$ GB a day — while preserving incident evidence. Sensitivity check: if engineers start attaching full retrieved documents to spans and average span size jumps to $8$ KB, full retention balloons to about $173$ GB a day and even the sampled policy exceeds $12$ GB daily; payload discipline, not sampling rate, is the dominant lever. Halving the uniform sample from $5\%$ to $2.5\%$ in that world saves far less than truncating payloads to hashes plus a pointer into access-controlled storage.

### Blind spots traces create

A trace shows what the system did, not whether it was right; without attached quality scores, a beautiful waterfall can document a confidently wrong answer. High-cardinality attributes — raw user ids, session ids, free-text queries as metric labels — explode index costs and can turn a metrics backend into the outage. Clock skew across services makes child spans appear to start before parents, corrupting latency attribution until timestamps are treated as approximate. Async work breaks parentage when queues, retries or background jobs fail to propagate context, leaving orphan spans that look like independent requests. Privacy is the sharpest edge: prompts concentrate personal data, and a trace store with broad internal read access quietly becomes the most sensitive database in the company, subject to the same retention and erasure duties as the product database itself.

### Operating rules for trace data

- If a span attribute can take more than roughly $1{,}000$ distinct values, then keep it on traces for filtering but never promote it to a metric label.
- If export drops exceed $0.1\%$ of spans over an hour, then page on the pipeline, because you are losing incident evidence precisely when load is high.
- If payloads exceed a few kilobytes per span, then store hashes and references by default and fetch bodies under separate authorisation.
- If error traces are sampled below $100\%$, then require a written justification; errors are rare enough to keep and expensive to reconstruct.
- If nobody has opened a saved view in $30$ days, then delete the view and its alerts rather than letting stale dashboards imply coverage.

### Sources

- [OpenTelemetry semantic conventions for generative AI](https://opentelemetry.io/docs/specs/semconv/gen-ai/)
- [W3C Trace Context specification](https://www.w3.org/TR/trace-context/)

## Cheat sheet
- Trace = span tree: retrieval, model calls, tools, guardrails, with versions/tokens/cost.
- Metadata always; payloads sampled and redacted; errors kept fully.
- Slice by prompt/model version or regressions stay hidden.
- Mine traces into eval datasets; attach quality scores.
- OpenTelemetry conventions reduce lock-in.
