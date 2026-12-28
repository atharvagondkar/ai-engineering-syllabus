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

## Deep dive — derivations, edge cases and decision rules

Histograms, not averages, are the honest primitive for GenAI latency and token metrics because both distributions are heavy-tailed. A histogram with bucket boundaries $b_i$ estimates quantiles by interpolation inside buckets, so bucket placement determines which percentile questions can be answered accurately; coarse buckets above ten seconds make p99 little more than a guess. Mean duration can stay flat while p95 doubles when a reasoning mode affects a minority of requests, which is exactly the failure mode averages conceal. Token-usage histograms split by token type allow cost rate to be derived as a weighted sum, where input, output, cache and reasoning tokens carry different prices. Events complement metrics by preserving individual occurrences, such as evaluation results or content capture, but event volume scales with requests, so sampling and retention decide whether events are evidence or merely expensive logs. The design question is which questions must be answerable in aggregate, cheaply and alertably, and which require per-request reconstruction from traces.

$$\text{cost rate}=\sum_{\text{type}} \text{price}_{\text{type}}\times \text{tokens}_{\text{type}}/\text{second},\qquad \hat q_p \approx b_i+\frac{pN-C_{i-1}}{c_i}(b_{i+1}-b_i)$$

Take a second hypothetical, distinct from the reasoning-model traffic shift: a code-review assistant emits duration and token histograms for two models. Mean duration is 3.1 seconds for both, yet p95 is 6 seconds for one and 19 seconds for the other because long diffs trigger extended reasoning. Sensitivity to bucket design is immediate: with buckets ending at 5, 10 and 30 seconds, the p95 estimate for the slow model interpolates across a twenty-second-wide bucket and can err by several seconds, while adding boundaries at 15 and 20 seconds sharpens the estimate without new instrumentation. Cost sensitivity is similar. Output tokens average 900, but the top decile averages 6,000 reasoning-heavy tokens and contributes over forty percent of spend, so an alert on mean tokens per request fires late compared with an alert on cost rate computed from the token-type split.

Edge cases include histogram aggregation across services with different bucket boundaries, which cannot be merged exactly after the fact. Exemplars linking metrics to traces are valuable but sampled exemplars may point to unrepresentative requests. Evaluation events emitted only for sampled traffic can be mistaken for population quality. Metric labels carrying prompt version with hundreds of values recreate cardinality problems. Clock-based duration includes queueing that users feel but model providers do not control, so alert ownership must match the measured interval.

Decision rules keep signals actionable. If p95 latency matters for an SLO, then place histogram buckets densely around the SLO threshold. If cost rate rises twenty percent while request rate is flat, then inspect token-type mix before blaming traffic. If evaluation events cover under five percent of requests, then report coverage beside every quality number derived from them. If a label would exceed about one hundred values, then move that dimension to traces. If mean and p95 move in opposite directions, then trust the percentile and segment by request size or intent.

Alert design should pair every metric threshold with the action it triggers, because a duration alert without an owner is decoration. Burn-rate alerts on cost and error budgets react faster than fixed monthly thresholds and scale with traffic. Events carrying evaluation scores need the evaluator identity and version, since a judge upgrade can shift scores without any product change. Sampling rates for events must be emitted as metadata so analysts can weight estimates correctly. Cardinality budgets should be reviewed when new labels are proposed, with the same seriousness as database index changes, because metric series are long-lived commitments that are painful to retract once dashboards depend on them.

### Sources

- [OpenTelemetry GenAI semantic conventions](https://opentelemetry.io/docs/specs/semconv/gen-ai/)
- [Langfuse documentation](https://langfuse.com/docs)

## Cheat sheet

- Metrics: operation duration + token usage histograms, TTFT/TPOT for streaming.
- Events: opt-in content capture, evaluation results, guardrail occurrences.
- Low-cardinality dimensions only; identity belongs in traces.
- Percentiles with volume minimums; exemplars link alerts to traces.
- Pin convention versions — names in this area are still evolving.

## Primary sources & fact-check

- [OpenTelemetry semantic conventions (GenAI conventions now live in their own repository; pin the version you emit)](https://opentelemetry.io/docs/specs/semconv/)

*Checked 2026-12-26 against the primary source(s) above; vendor/protocol names, defaults and deprecations change — re-verify before relying on them in a design or interview answer.*
