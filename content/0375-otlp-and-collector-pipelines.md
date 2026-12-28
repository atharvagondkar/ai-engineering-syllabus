---
title: OTLP and collector pipelines
group: Latest — Dec 2026 update
order: 375
---
# OTLP and collector pipelines

## Definition

OTLP (OpenTelemetry Protocol) is the wire protocol for exporting telemetry — traces, metrics, logs — from instrumented applications to collectors and backends, over gRPC or HTTP/protobuf (or JSON). The OpenTelemetry Collector is a vendor-agnostic pipeline process: receivers accept telemetry in many formats, processors transform it (batching, filtering, redaction, sampling, attribute manipulation, memory limiting), and exporters route it to one or more backends. For AI systems, the collector is the control point where privacy redaction, cost-driven sampling, convention translation and multi-backend routing are enforced centrally instead of in every service.

## Intuition

Applications should emit telemetry simply and get back to work; policy belongs in the pipeline. Without a collector, every service hardcodes backend endpoints, sampling logic and redaction rules, and changing any of them means redeploying the fleet. With a collector tier (sidecar, daemonset or gateway), platform teams govern what leaves the building: strip personal data, drop noisy spans, sample successes while keeping failures, send metrics to the cheap store and traces to the trace store, and absorb backend outages with queues and retries instead of application backpressure.

## How it works / Formal theory

Pipeline anatomy:

```
receivers:  otlp (grpc 4317 / http 4318), plus format-specific receivers
processors: memory_limiter -> batch -> filter/redact/transform -> sampling
exporters:  otlp to backends, logging/debug, file, vendor exporters
extensions: health checks, pprof, authentication
```

Key processors for AI workloads: **batch** (amortise export cost; tune size/timeout against latency), **filter** (drop health-check spans, keep error/agent spans), **transform/redaction** (hash or delete prompt content attributes, mask emails/IDs via regex or attribute rules), **tail sampling** (decide after seeing the whole trace: keep errors, slow traces, guardrail hits; sample routine successes at 1–10%), **probabilistic sampling** (head-based, cheap, blind to outcome). Backpressure: exporter queues with retry/backoff; memory limiter sheds load before OOM; persistent queues survive restarts. Sizing: collector CPU/memory scale with span volume and processor complexity — regex redaction and tail sampling are the expensive stages; load-test with realistic AI span sizes, which include large attributes when content capture is on.

Routing patterns: metrics → time-series backend, traces → trace backend, logs/events → log store, with a second sampled stream to an evaluation/analysis platform. Multi-tenancy: tenant attributes stamped at ingestion, per-tenant sampling/retention where required.

## Diagram

```text
+--------------------------------------------------------------------+
| OTLP and collector pipelines                                       |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 1. OTLP: gRPC 4317 / HTTP 4318; collector = receivers ->           |
| processors -> exporters                                            |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 2. AI pipeline essentials: memory limiter, redaction, tail         |
| sampling, batching, routing                                        |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 3. Keep failures/guardrail traces at 100%, sample routine          |
| successes                                                          |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 4. Fixture-test transforms/redaction in CI                         |
+--------------------------------------------------------------------+
```


## Worked example (hypothetical)

Hypothetical: agent platform emitting 40M spans/day, content capture on for debugging. Collector pipeline: memory limiter, redaction transform masking emails/phone numbers and dropping raw prompt attributes beyond 2k characters, tail sampling keeping 100% of error/guardrail traces and 5% of successes, batching to trace backend; metrics pipeline aggregates token/duration histograms to the metrics backend at full fidelity; a filtered stream of evaluation events goes to the eval platform. Result: trace storage cost down ~70% versus keep-everything, failures always available for debugging, privacy review satisfied because redaction is enforced centrally and tested with fixture payloads. When a backend outage hits, exporter queues absorb 30 minutes without application impact.

Pipeline configuration deserves the same engineering rigour as application code: version-controlled configs, staged rollout to collector tiers, load testing before traffic shifts, and dashboards for collector health reviewed like any production service. Processor ordering has semantic consequences, with redaction before sampling decisions that inspect content, memory limiting first so overload sheds predictably, and batching last before export; misordering creates subtle data loss or privacy gaps that only fixture tests catch. Multi-region deployments add data-residency routing: telemetry containing personal data may need to stay in-region while aggregated metrics flow globally, which collector routing expresses cleanly if tenant and region attributes are stamped at ingestion. Cost governance also lives here: per-service telemetry budgets, noisy-span reports back to owning teams, and sampling policies reviewed against debugging value, so observability spend tracks usefulness rather than span volume growth.

## Comparisons & trade-offs

| Deployment | Pros | Cons | Fit |
|---|---|---|---|
| Direct SDK → backend | Simplest | Policy in every service, lock-in | Prototypes |
| Sidecar collector | Per-service policy, isolation | Resource overhead per pod | Regulated, heterogeneous |
| Daemonset collector | Shared per node, efficient | Noisy-neighbour risk | Kubernetes fleets |
| Gateway collector tier | Central governance, routing | Extra hop, scaling responsibility | Platform standard |

## Failure modes & traps

- **Collector as single point of failure:** undersized or unmonitored collectors drop telemetry silently. Monitor collector metrics (dropped spans, queue depth), alert, and capacity-plan.
- **Tail sampling state cost:** holding traces for decisions needs memory and load-balancing so all spans of a trace reach the same collector. Misconfiguration samples incoherently.
- **Redaction gaps:** regexes miss novel PII formats; defence in depth — minimise content capture at source, redact centrally, audit with sampled inspection.
- **Batching latency:** aggressive batching delays alerts; tune timeout to alerting needs, not just throughput.
- **Silent schema mangling:** transform processors renaming attributes break dashboards downstream. Fixture-test pipeline configs in CI.

## Interview follow-ups

**Q: Head vs tail sampling for agents?** A: Tail where affordable — keep errors, slow and guardrail traces deterministically, sample successes; head sampling only as a coarse pre-filter at very high volume. Agent traces are valuable precisely when they fail.

**Q: Where does redaction belong?** A: Minimise at source, enforce at collector, verify with fixtures and audits. Central enforcement survives service-team mistakes.

**Q: How do you size collectors?** A: Load-test with production-like span volume/size and processor chain; watch CPU, memory, queue depth and dropped-data metrics; scale horizontally with trace-ID-aware load balancing for tail sampling.

**Q: Backend migration strategy?** A: Add new exporter alongside old, dual-write, compare aggregates, cut dashboards over, remove old exporter — no application changes. This is the collector's core payoff.

**Q: What telemetry about telemetry?** A: Collector self-metrics: received/refused/dropped spans, exporter queue and failures, processor latency. Alert on drops; silent loss is the worst failure.

## Deep dive — derivations, edge cases and decision rules

A collector pipeline is a queueing system, and its stability condition is unforgiving: if arrival rate $\lambda$ exceeds service rate $\mu$ for a sustained period, queues grow until memory limits drop data. Batching trades latency for throughput by amortising per-request overhead, while the memory limiter protects the process by refusing or shedding load before the operating system kills it. Tail sampling improves evidence quality by deciding after seeing whether a trace contains errors, but it requires buffering spans until traces complete or a decision window expires, so memory cost scales with arrival rate multiplied by window length. Head sampling is cheaper and stateless yet discards failures at the same rate as successes. Processor ordering matters semantically: redaction must run before export to any backend, sampling before expensive transforms saves compute, and attribute translation before routing allows routes to key on canonical fields. Backpressure behaviour, whether exporters queue, drop or block receivers, determines whether a backend outage becomes an application outage.

$$\rho=\frac{\lambda}{\mu}<1,\qquad M_{\text{tail}}\approx \lambda_{\text{spans}}\times W_{\text{decision}}\times \bar s_{\text{span}}$$

Take a second hypothetical, distinct from the 40-million-span platform: a hospital summarisation service emits 6,000 spans per second averaging 2 kilobytes, with a thirty-second tail-sampling decision window. Buffered payload is roughly $6000\times30\times2$ kilobytes, about 360 megabytes before overhead, which fits a collector with two gigabytes but not one capped at 512 megabytes once queues and exporters are counted. Sensitivity is linear and therefore predictable: doubling traffic during clinic hours doubles buffer demand, while shortening the window to ten seconds cuts memory by two-thirds at the risk of deciding before late error spans arrive. If the trace backend slows so exporter service rate falls to eighty percent of arrival rate, the queue grows by 1,200 spans per second and a ten-minute outage accumulates over 700,000 spans, forcing a pre-planned shed policy rather than improvisation.

Edge cases include poison spans with enormous attributes that stall batching, clock skew defeating tail-sampling trace assembly, and redaction transforms that miss content split across events. Collector upgrades can change processor defaults. Multi-tenancy in one pipeline risks one tenant's burst evicting another's error traces. Exporting to two backends with different retention and privacy rules from one pipeline can accidentally send raw content to the backend approved only for aggregates. Compression helps bandwidth but costs CPU exactly when the collector is busiest.

Decision rules should be capacity-based. If sustained utilisation $\rho$ exceeds $0.7$ on any exporter, then scale collectors or reduce volume before adding features. If tail-sampling memory estimate exceeds half the collector limit, then shorten the window or shard by trace identifier. If a backend is down and queues exceed a set depth, then shed success traces before error traces according to a written policy. If redaction is required, then place it before every exporter and test it with synthetic secrets in CI. If span payload p99 exceeds ten times the median, then truncate or reference large attributes at emission.

Operational maturity shows in how the collector itself is observed. Its own metrics for refused spans, queue depth, exporter failures and processor latency should alert before data loss becomes silent. Configuration should be versioned and tested with synthetic telemetry in CI, including redaction cases and sampling policies, because a pipeline change can blind every dashboard at once. Load testing should use realistic span sizes and burst patterns rather than average rates, since incidents correlate traffic spikes with the moments observability matters most. Capacity plans need headroom for the error storms that multiply span volume precisely when the system is failing, which is when dropping telemetry is most damaging.

### Sources

- [OpenTelemetry Collector documentation](https://opentelemetry.io/docs/collector/)
- [OTLP specification](https://opentelemetry.io/docs/specs/otlp/)

## Cheat sheet

- OTLP: gRPC 4317 / HTTP 4318; collector = receivers → processors → exporters.
- AI pipeline essentials: memory limiter, redaction, tail sampling, batching, routing.
- Keep failures/guardrail traces at 100%, sample routine successes.
- Fixture-test transforms/redaction in CI; monitor dropped-span metrics.
- Collector centralises policy and backend migration; size and alert it like production.

## Primary sources & fact-check

- [OpenTelemetry semantic conventions (GenAI conventions now live in their own repository; pin the version you emit)](https://opentelemetry.io/docs/specs/semconv/)

*Checked 2026-12-26 against the primary source(s) above; vendor/protocol names, defaults and deprecations change — re-verify before relying on them in a design or interview answer.*
