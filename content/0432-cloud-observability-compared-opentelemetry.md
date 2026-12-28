---
title: Cloud observability compared + OpenTelemetry
group: Latest — Dec 2026 update
order: 432
---
# Cloud observability compared + OpenTelemetry

> L19. Cloud deployment II: AI platforms, IaC, CI/CD, FinOps & vLLM on cloud (2026)

## Definition

Cloud observability is the practice of collecting logs, metrics, and traces from running systems to answer "what is happening and why" — AWS CloudWatch with X-Ray, Google Cloud Monitoring/Trace/Logging, and Azure Monitor with Application Insights. OpenTelemetry (OTel) is the vendor-neutral instrumentation standard: APIs, SDKs, and the OTLP protocol for emitting telemetry that any backend can ingest, including GenAI semantic conventions for LLM and agent spans. For AI systems, observability extends beyond infrastructure to prompts, model calls, tool executions, token usage, and quality signals.

## Intuition

An agent failure is rarely a stack trace; it is a plausible-looking wrong answer produced by a chain of model and tool calls. Without traces, debugging means guessing which step — retrieval, prompt assembly, tool result, model reasoning — went wrong. A trace turns one user request into a readable story: spans for each model call with token counts, each tool call with arguments and latency, each retrieval with documents returned. OTel matters because that story should not be rewritten every time the company changes cloud or observability vendor.

## How it works / Formal theory

Instrument once with OTel SDKs (auto-instrumentation for frameworks, manual spans for agent steps), export via OTLP to a collector, and route from the collector to one or more backends: the cloud-native stack, or specialised LLM observability tools (Langfuse, LangSmith, Phoenix). The collector is where sampling, redaction, and cost control live: tail-based sampling keeps error and slow traces, head sampling caps volume, and processors strip PII before export. GenAI semantic conventions standardise attributes such as model name, input/output tokens, and operation type, making dashboards portable.

```text
trace = tree of spans: agent.run
          |- llm.call (model, tokens_in, tokens_out, latency, cost)
          |- retrieval (query, k, doc_ids, scores)
          |- tool.call (name, args_hash, status, latency)
          '- llm.call (final answer)
key metrics: TTFT, tokens/sec, cost/task, tool error rate, escalation rate,
             judge quality score (sampled), p50/p95/p99 end-to-end latency
telemetry cost ~ spans/day x avg_span_bytes x retention_days x price_per_GB
               + metrics cardinality (unique label combinations)
```

Cloud-native backends integrate with IAM, alerting, and the rest of the estate (CloudWatch alarms, Azure Monitor alerts, Google alerting policies) and keep data in-region for residency. Their weakness for AI workloads is prompt/trace UX and quality analytics, where specialised tools lead. A common architecture is OTel everywhere, cloud backend for infra metrics/alerts/SLOs, and an LLM observability tool for trace inspection and evaluation — accepting dual-export cost. Cardinality discipline is essential: user id or prompt hash as a metric label explodes cost; keep high-cardinality data in traces/logs, aggregates in metrics.

## Diagram

```text
+--------------------------------------------------------------------+
| Cloud observability compared + OpenTelemetry                       |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 1. OTel + OTLP + collector = instrument once, route anywhere       |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 2. Backends: CloudWatch/X-Ray, Cloud Monitoring/Trace, Azure       |
| Monitor/App Insights                                               |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 3. Trace spans: model (tokens/cost), retrieval (docs/scores), tool |
| (status/latency), all version-tagged                               |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 4. Sample errors at 100%, successes fractionally                   |
+--------------------------------------------------------------------+
```


## Worked example

Hypothetical: an agent platform emits 2 million traces/day averaging 14 spans and 18 KB per trace after redaction — about 36 GB/day of trace data. At a hypothetical $0.50/GB ingested plus retention, naive full capture costs roughly $18/day in ingestion but several times that with 90-day retention and query scanning; the team applies head sampling at 20% for successful traces, 100% for errors/escalations, and strips full prompt text to hashes plus a separately access-controlled sample. Volume falls to about 9 GB/day with debugging power retained where it matters. Dashboards track cost per completed task by model version; an alert fires when judge-scored quality on sampled traces drops 3 points week-over-week or tool error rate exceeds 2%. In this hypothetical, the first major save is diagnosing a latency regression to one MCP tool's p95 tripling after a deploy — visible in span timings within minutes, invisible in aggregate CPU graphs.

## Comparisons & trade-offs

| Dimension | CloudWatch/X-Ray (AWS) | Cloud Monitoring/Trace (Google) | Azure Monitor/App Insights | OTel + specialised tool |
|---|---|---|---|---|
| Integration | AWS IAM/services native | GCP native, SLO tooling | Azure native, KQL queries | Vendor-neutral, portable |
| AI trace UX | Basic | Basic | Basic-moderate | Purpose-built (prompts, evals) |
| Cost model | Ingest + storage + queries | Ingest + retention | Ingest per GB | Tool pricing + export volume |
| Residency | In-region options | In-region options | In-region options | Depends on deployment |
| Lock-in | AWS formats/APIs | GCP formats | Azure/KQL | Lowest with OTel conventions |

## Failure modes & traps

- **Prompts in logs by default**: PII and secrets leak into telemetry with broad access; redact at the collector, sample content deliberately.
- **Cardinality explosion**: per-user/per-prompt metric labels multiply cost and break dashboards.
- **Sampling away the failures**: uniform low sampling discards rare error traces; use tail/error-biased sampling.
- **No version attribution**: traces without model/prompt/index version cannot explain quality shifts after deploys.
- **Alerts on infrastructure only**: CPU green while answer quality collapses; alert on quality, cost, and escalation signals.
- **Retention without policy**: traces kept forever at full fidelity; tier retention by debugging value and compliance need.

## Interview follow-ups

**Q1. Why instrument with OpenTelemetry instead of a vendor SDK?** Portability across backends and clouds, GenAI semantic conventions, collector-level sampling/redaction; vendor choice becomes a routing decision.

**Q2. What belongs in an agent trace?** Spans per model/tool/retrieval step with versions, token counts, latency, status, and cost; prompt content sampled and access-controlled, hashes otherwise.

**Q3. How do you control observability cost?** Sampling biased to errors, redaction/truncation at collector, cardinality discipline, retention tiers, and cost dashboards for telemetry itself.

**Q4. Cloud-native backend or Langfuse/LangSmith/Phoenix?** Cloud-native for infra SLOs, IAM, residency; specialised for prompt/trace UX and evals; OTel dual-export is the common compromise.

**Q5. Which alerts page a human for an AI system?** Quality-score drop, safety-filter spike, tool error rate, cost-per-task anomaly, latency SLO burn — with runbooks attached.

## Deep dive — derivations, edge cases and decision rules

Observability design is a sampling problem under a cardinality budget. Suppose a defect affects a fraction $q$ of traces and you retain $n$ sampled traces from the affected window; the probability of capturing at least one defective trace is $P=1-(1-q)^n$, so detecting a 0.1% defect with 95% probability needs

$$n \geq \frac{\ln(0.05)}{\ln(1-0.001)} \approx 2{,}995 \text{ retained traces},$$

regardless of how many millions were emitted. Tail-based sampling changes the effective $q$: retaining all error and slow traces concentrates the sample where defects live, which is why a 5% tail-sampled stream can out-detect a 50% head-sampled one for rare failures, while head sampling remains unbiased for rate estimation. Cost scales with retained bytes, $C = V \cdot s \cdot b \cdot (c_{\text{ingest}} + c_{\text{store}} \cdot T)$ for volume $V$, sample rate $s$, bytes per trace $b$ and retention $T$, but query cost and index cardinality scale with distinct label combinations: tagging spans with user id or prompt hash creates unbounded series that can cost more than the trace payload itself. Keep high-cardinality identifiers in trace attributes, and only bounded dimensions — model version, tool name, tenant tier, outcome class — on metrics.

Second hypothetical: a coding agent emits 5 million traces daily at 22 KB each, about 110 GB unfiltered. Head sampling at 10% retains 11 GB, yet a regression affecting 0.05% of sessions in one repository language yields an expected 25 defective traces before sampling and only 2.5 after, giving roughly a 92% chance of seeing at least one but almost no ability to estimate its rate or compare versions. Switching to tail sampling that keeps every trace with a tool error, a judge score below threshold, or latency above the p99, plus a 2% uniform baseline, retains a similar volume while capturing nearly all defective traces. Sensitivity: if average trace size doubles because full prompts are attached, retained volume doubles with no detection gain, whereas redacting prompts to hashes plus a separately governed sample cuts bytes per trace by an assumed 60% and funds a higher baseline rate.

Edge cases are mostly silent. Clock skew across services makes span waterfalls show negative durations and misattributes latency to the model. Sampling decisions made independently per service fragment traces, so the gateway's decision must propagate in trace context. GenAI semantic conventions evolve, and emitting a renamed attribute without pinning the convention version breaks dashboards exactly during an incident. Judge scores attached asynchronously may land after the trace is sampled out, orphaning the quality signal. PII redaction applied after export to a vendor backend is not redaction at all from a compliance standpoint; it must happen in the collector pipeline before egress. Finally, cost-per-task metrics mislead when retries are untagged, because a failing tool loop inflates tokens while looking like model spend.

Decision rules: if a defect class matters at rate $q$, then set retained volume from the detection formula, not from a percentage habit. If an attribute's distinct values can exceed roughly ten thousand, keep it off metric labels. If error or escalation traces are not retained at 100%, treat quality dashboards as estimates and label them as such. If judge coverage falls below the pre-set fraction of sampled traces, block quality-based alerting conclusions until coverage recovers. If telemetry spend exceeds a fixed share, say 3–5%, of inference spend, cut payload size and retention before cutting error-trace capture.

Trace exemplars linking metrics back to example traces close the loop between aggregate alerts and debuggable evidence, and they should be sampled deliberately from the tail rather than whichever trace happened to be retained. Retention tiering follows the same logic: hot storage for days, cheaper object storage for weeks, and only aggregated metrics beyond that, because the marginal debugging value of a raw span decays far faster than its storage bill. For agent systems specifically, token counts, tool-call counts and judge verdicts belong on the root span so that cost and quality can be sliced without reconstructing the tree. A useful discipline is to define three questions every dashboard must answer — is quality holding, what does a successful task cost, and which segment changed — and delete panels that answer none of them.

### Sources

- [OpenTelemetry documentation](https://opentelemetry.io/docs/)
- [OpenTelemetry semantic conventions](https://opentelemetry.io/docs/specs/semconv/)

## Cheat sheet

- OTel + OTLP + collector = instrument once, route anywhere; GenAI conventions standardise LLM spans.
- Backends: CloudWatch/X-Ray, Cloud Monitoring/Trace, Azure Monitor/App Insights; specialised: Langfuse/LangSmith/Phoenix.
- Trace spans: model (tokens/cost), retrieval (docs/scores), tool (status/latency), all version-tagged.
- Sample errors at 100%, successes fractionally; redact PII at the collector.
- Metrics: TTFT, cost/task, tool error rate, escalation, judge quality, p95 latency.
- Cardinality kills budgets: high-cardinality in traces, aggregates in metrics.

## Primary sources & fact-check

- [OpenTelemetry semantic conventions (GenAI conventions now live in their own repository; pin the version you emit)](https://opentelemetry.io/docs/specs/semconv/)
- [AWS docs — Amazon Bedrock AgentCore overview (Harness, Runtime, Memory, Gateway, Identity and companion services)](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/what-is-bedrock-agentcore.html)
- [Google Cloud docs — Gemini Enterprise Agent Platform, agents overview (Agent Runtime, Sessions, Memory Bank)](https://cloud.google.com/gemini-enterprise-agent-platform/agents)
- [Microsoft Learn — What is Microsoft Foundry Agent Service? (prompt, voice-based prompt and hosted agents)](https://learn.microsoft.com/en-us/azure/foundry/agents/overview)

*Checked 2026-12-26 against the primary source(s) above; vendor/protocol names, defaults and deprecations change — re-verify before relying on them in a design or interview answer.*
