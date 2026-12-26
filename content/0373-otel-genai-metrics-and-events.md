---
title: OTel GenAI metrics and events
group: Latest — Dec 2026 update
order: 373
---
# OTel GenAI metrics and events

## Definition

Beyond spans, the OpenTelemetry GenAI conventions define metrics and events for AI operations. Metrics include operation duration histograms (`gen_ai.client.operation.duration`), token usage histograms (`gen_ai.client.token.usage`, split by token type — input/output and, in newer revisions, cache/reasoning categories), and time-to-first-token style measures for streaming responses as conventions have expanded. Events are timestamped records attached to spans or emitted as logs: prompt/response content capture (opt-in), evaluation results, and other notable occurrences during an operation. Metrics give cheap, aggregatable, alertable time series; events preserve discrete, contextual detail that aggregation would destroy.

## Intuition

Spans answer "what happened in this run?" Metrics answer "what is happening across all runs, right now, and should someone be paged?" You cannot alert on a million spans cheaply, and you cannot debug one bad run from a histogram. Mature observability uses both: metrics for dashboards, SLOs and alerts; traces for diagnosis; events for the connective tissue — the eval verdict, the guardrail trigger, the content sample — that explains metric movements. Token-usage metrics deserve special attention because in AI systems the meter is literally running: tokens are cost, and cost per feature is a product metric, not just an ops metric.

## How it works / Formal theory

Histogram design: duration and token-usage histograms with bucket boundaries suited to LLM scales (durations from tens of milliseconds to minutes for agent operations; token counts spanning orders of magnitude). Dimensions (attributes on metric points) typically include operation name, provider, requested/served model, and token type — kept low-cardinality. From these, derive request rate, error rate (via status/error dimensions), latency percentiles, tokens per request, and with pricing tables, cost rate. Streaming adds time-to-first-token (TTFT) and time-per-output-token (TPOT) as first-class latency measures, because total duration hides the user-perceived responsiveness of streamed answers.

Events in the GenAI conventions have evolved: earlier revisions defined span events for system/user/assistant messages and tool calls; the direction of travel is toward log-based event records with standardised names, including evaluation-result events (`gen_ai.evaluation.result` style) carrying evaluator name, score and label. Because this area is actively changing, pin convention versions and verify event names against the version you emit. Content-bearing events remain opt-in with redaction: the default telemetry posture records that an operation happened, how long it took and what it cost — not what the user said.

Aggregation architecture matters at scale: SDKs aggregate histograms in-process and export periodically via OTLP; collectors can further aggregate, filter dimensions, and route metrics to time-series backends while traces go to trace stores. Exemplar links connect histogram buckets back to example trace IDs, closing the loop from alert to diagnosis.

## Diagram

```text
+--------------------------------------------------------------------+
| OTel GenAI metrics and events                                      |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 1. Metrics: operation duration + token usage histograms, TTFT/TPOT |
| for streaming                                                      |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 2. Events: opt-in content capture, evaluation results, guardrail   |
| occurrences                                                        |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 3. Low-cardinality dimensions only                                 |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 4. Percentiles with volume minimums                                |
+--------------------------------------------------------------------+
```


## Worked example (hypothetical)

Hypothetical: chat product emitting GenAI metrics for two models. Dashboard: operation duration p50/p95 by model, token usage by type, TTFT p95, error rate. A release shifts traffic to a reasoning model: duration p95 rises 4s → 11s, output tokens per request triple (reasoning tokens now visible as their own type), cost rate doubles, while TTFT stays flat — users see first tokens quickly but wait longer for completion. Alert on cost-rate burn fires before the monthly bill does; product decides reasoning depth is worth it for complex intents only and routes simple intents back. An evaluation-result event stream from sampled quality scoring shows accuracy up 2 points on complex slice, flat elsewhere, supporting the routing decision with evidence rather than preference.

## Comparisons & trade-offs

| Signal | Aggregation cost | Diagnostic depth | Alerting | Retention economics |
|---|---|---|---|---|
| Metrics (histograms) | Low | Low (distributions) | Excellent | Long retention cheap |
| Spans/traces | Higher | High (per run) | Poor directly | Sampled/short retention |
| Events/logs | Moderate | Moderate (discrete facts) | Moderate | Depends on volume/content |
| Exemplars linking metrics→traces | Low | Bridges both | — | Small overhead, high value |

## Failure modes & traps

- **Cardinality explosion:** labelling metrics by user, session or prompt hash destroys backend performance and budget. Dimensions stay low-cardinality; identity lives in traces.
- **Bucket mismatch:** default histogram buckets tuned for web requests misrepresent LLM durations/token counts; percentiles become fiction. Configure boundaries for your scales.
- **Averages instead of percentiles:** mean latency hides the tail users remember. Alert on p95/p99 with volume minimums.
- **Content events by default:** prompt/response events without redaction/retention policy create a sensitive-data store. Opt-in per environment.
- **Convention version drift:** metric/event names change across revisions; unpinned upgrades break dashboards silently. Pin and migrate deliberately.

## Interview follow-ups

**Q: Metrics or traces for cost attribution?** A: Metrics for rates and alerts by model/feature dimensions; traces for per-task cost reconstruction and long-tail investigation. Pricing tables join at query time so price changes do not require re-instrumentation.

**Q: Why histograms over precomputed averages?** A: Histograms preserve distribution shape, allow percentile estimation and re-aggregation across dimensions; averages destroy tail information irreversibly.

**Q: What belongs in an event versus a span attribute?** A: Discrete occurrences during an operation (eval verdict, guardrail hit, content sample) as events; stable operation descriptors as attributes.

**Q: How do you alert on token spend?** A: Cost-rate burn alerts over windows with budget-derived thresholds, dimensioned by model/feature so the alert names the culprit.

**Q: TTFT vs total duration — which SLO?** A: Both: TTFT for perceived responsiveness in streaming, total duration/TPOT for completion and cost. Report by model and intent slice.

## Cheat sheet

- Metrics: operation duration + token usage histograms, TTFT/TPOT for streaming.
- Events: opt-in content capture, evaluation results, guardrail occurrences.
- Low-cardinality dimensions only; identity belongs in traces.
- Percentiles with volume minimums; exemplars link alerts to traces.
- Pin convention versions — names in this area are still evolving.

## Primary sources & fact-check

- [OpenTelemetry semantic conventions (GenAI conventions now live in their own repository; pin the version you emit)](https://opentelemetry.io/docs/specs/semconv/)

*Checked 2026-12-26 against the primary source(s) above; vendor/protocol names, defaults and deprecations change — re-verify before relying on them in a design or interview answer.*
