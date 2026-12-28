---
title: Langfuse vs LangSmith vs Phoenix architecture comparison
group: Latest — Dec 2026 update
order: 382
---
# Langfuse vs LangSmith vs Phoenix architecture comparison

> L15. Telemetry & observability deep-dive (2026)

## Definition

Langfuse, LangSmith and Phoenix are LLM observability and evaluation platforms: they ingest traces of model calls, retrievals and tool steps, attach scores and human feedback, manage prompts/datasets, and run offline or online evaluations. The architectural choice is mainly about data gravity and operating model — self-hosted open source, vendor SaaS tied to a framework ecosystem, or OpenTelemetry-native tracing with evaluation layered on top.

## Intuition

All three answer "what did the agent do, was it good, and did the last change regress it?" They differ in where traces live, how tightly they couple to LangChain/LangGraph, how their data model represents nested agent steps, and whether evaluation is a first-class workflow or an add-on. Choose for the constraint you cannot change later: data residency, framework lock-in, or eval workflow.

## How it works / Formal theory

The shared data model is a trace containing observations/spans (generation, retrieval, tool, chain) with inputs, outputs, token usage, cost, latency and metadata, plus scores attached at trace or observation level. Langfuse models traces, observations and scores, offers prompt management and datasets, and can be self-hosted (typically Postgres plus ClickHouse-class analytics storage in larger deployments) or used as cloud. LangSmith is LangChain's hosted platform with deep LangChain/LangGraph instrumentation, dataset/eval workflows, annotation queues and prompt hub integration. Phoenix, from Arize, is OpenTelemetry/OpenInference-native, can run locally or self-hosted, and emphasises tracing, embedding/RAG analysis and evaluation with spans emitted in OTel format.

Ingestion matters more than dashboards. SDK-native instrumentation is convenient but couples code to vendor callbacks. OTLP ingestion lets you emit OpenTelemetry GenAI spans once and route to multiple backends, at the cost of mapping semantic conventions to each platform's expected attributes. For migration safety, emit OTel from the application, keep prompt-template and dataset IDs in span attributes, and treat the platform as replaceable storage plus UI.

Cost drivers are trace volume, content size, retention, seats and eval runs. Estimate before choosing:

```text
events/month = requests/month x spans/request
stored_GB    = events x avg_span_KB / 1e6 x retention_months x replication
eval_cost    = dataset_size x variants x judge_tokens x judge_price
```

A platform that is cheap at 100k traces/month can dominate at 50M spans/month if pricing is per event and agent traces average 20 spans.

## Diagram

```text
+--------------------------------------------------------------------+
| Langfuse vs LangSmith vs Phoenix architecture comparison           |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 1. Core model everywhere: trace -> spans/observations -> scores    |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 2. Langfuse: self-host control; LangSmith: LangChain-native SaaS   |
| speed                                                              |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 3. Emit OTel once; route to backends                               |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 4. Price on spans/events and retention, not requests               |
+--------------------------------------------------------------------+
```


## Worked example

Hypothetical: a support agent handles 1.2M requests/month, 14 spans each, 2 KB/span with sampled content. That is 16.8M events and about 34 GB/month ingested before indexes/replication. If a SaaS plan charges per event, the span count — not requests — sets the bill, so dropping noisy retrieval-child spans or sampling successes at 10% cuts events to roughly 2.5M/month while keeping all errors. Self-hosting flips the cost to infrastructure plus an engineer owning upgrades, backups and ClickHouse/Postgres capacity. The worked decision: regulated data plus existing Kubernetes platform team favours self-hosted Langfuse or Phoenix; a small LangGraph team wanting annotation queues tomorrow favours LangSmith SaaS.

## Comparisons & trade-offs

| Dimension | Langfuse | LangSmith | Phoenix |
|---|---|---|---|
| Deployment | Cloud or self-host (open source core) | Hosted SaaS primarily | Local, self-host or Arize cloud |
| Instrumentation | SDKs, OTel ingestion, many framework integrations | Deepest with LangChain/LangGraph; SDK/OTel options | OpenTelemetry/OpenInference native |
| Data model | Trace → observation → score; prompts, datasets | Run tree, datasets, experiments, annotation queues | Spans/traces, evals, embedding & RAG views |
| Strength | Self-host control, prompt/dataset workflow, cost transparency | Fastest path for LangChain teams, mature eval/annotation UX | Vendor-neutral tracing, local debugging, ML observability lineage |
| Risk | You operate storage at scale | Framework/vendor lock-in, data leaves VPC | Smaller prompt-management surface; check enterprise features needed |
| Pricing driver | Events/observations, retention, seats | Traces/seats and usage tiers | Self-host infra or Arize platform pricing |

Verify current feature and pricing details before procurement; these platforms change quickly.

## Failure modes & traps

- Instrumenting with a vendor SDK everywhere, then discovering migration means touching every call site. Prefer OTel emission with a thin internal wrapper.
- Sending full prompts to SaaS before legal review because the demo needed content capture.
- Comparing list prices on requests while your agent emits 15–30 spans per request.
- Self-hosting without sizing analytical storage; trace queries over months of spans need columnar storage, partitioning and retention jobs.
- Scores without identity: judge scores must record judge model, prompt version and dataset version or trend lines are meaningless.
- Assuming trace search equals audit log; observability stores are usually mutable and sampled, unlike compliance audit trails.

## Interview follow-ups

**Q1. Which would you pick for a bank's internal agent?** Model answer: self-hosted option inside the VPC (Langfuse or Phoenix) or SaaS only with approved data residency, content redaction and contractual retention/deletion. Data gravity beats UI preference.

**Q2. How do you avoid lock-in?** Model answer: emit OpenTelemetry GenAI spans from a thin wrapper, keep datasets/prompts exportable in git or object storage, and avoid vendor-only attributes for critical fields like tenant, template version and score definitions.

**Q3. What breaks at 10x volume?** Model answer: ingestion cost, span cardinality, query latency over long retention, and collector backpressure. Mitigate with sampling, span pruning, retention tiers and columnar storage.

**Q4. How do evals integrate?** Model answer: production traces sampled into datasets, offline experiments per prompt/model variant, online judge scores on sampled traffic, human annotation queues for disagreements; all scores versioned by judge and rubric.

**Q5. LangChain shop — is LangSmith automatic?** Model answer: often fastest, but still check data residency, per-event cost at agent span counts, and export/migration path. Convenience now versus switching cost later.

## Deep dive — derivations, edge cases and decision rules

Compare these platforms as data systems with different centres of gravity, not as feature checklists. The ingest unit is usually the span or event, so monthly volume is requests multiplied by spans per request and by the fraction retained after sampling. Storage then multiplies by retention and replication, while query cost grows with the cardinality of dimensions such as user, session, prompt version and tool name. A useful total-cost model separates variable platform charges from fixed operating labour: SaaS converts volume into a bill, self-hosting converts it into infrastructure plus upgrades, backups, access control and on-call ownership. Break-even volume is where the per-event charge equals that fixed monthly burden, and it moves whenever instrumentation adds spans.

$$E_{\text{month}}=R\cdot s\cdot p,\qquad C_{\text{SaaS}}\approx E\cdot c_{\text{event}},\qquad E_{\text{break-even}}\approx\frac{C_{\text{infra}}+C_{\text{ops}}}{c_{\text{event}}}$$

**Second hypothetical (distinct from the worked example).** Imagine 5 million requests per month, 18 spans each, and sampling that retains all errors plus enough successes to keep 25% of events overall. Ingest is $5\text{M}\cdot18\cdot0.25=22.5$ million events monthly. At a purely hypothetical $2 per 100,000 events, the variable charge is $450; at $10 per 100,000 it is $2,250, before seats or retention add-ons. If self-hosting costs $1,800 in infrastructure plus 0.15 of an engineer-month valued at $3,000, the fixed burden is $4,800, so SaaS wins on arithmetic until volume or unit price rises several-fold. Sensitivity is dominated by span discipline: instrumenting every retrieval chunk and agent retry can push $s$ from 18 to 40, more than doubling events without any user growth, while cutting success sampling from 25% to 5% can make an apparently expensive platform cheap and still preserve error traces.

Architecturally, Langfuse is often chosen when prompts, scores, datasets and traces should live in one open, self-hostable system; LangSmith is strongest when the application already lives in LangChain or LangGraph and the team wants managed evaluation and annotation workflows with minimal platform work; Phoenix appeals when OpenTelemetry/OpenInference ingestion, local or self-hosted operation and framework neutrality matter most. Those are tendencies, not laws, and each product changes quickly. Edge cases include semantic-convention mismatches that make the same span appear as a generic function in one system and a retriever in another, dataset exports that lose score provenance, and prompt-management features quietly becoming a production dependency. Data residency can veto an otherwise winning SaaS, while a self-hosted deployment without tested restore is merely a slower way to lose traces. Multi-tenant products must also check project isolation, API-key scoping and whether end-user identifiers leak into shared dashboards.

Decide with gates before scores. If regulated content cannot leave your cloud, then eliminate managed options that cannot meet residency and retention terms, regardless of interface quality. If the team has no platform owner and needs annotation queues this week, then prefer the managed product that matches your framework. If traces already arrive as OpenTelemetry from several languages, then weight Phoenix or Langfuse ingestion and export fidelity above framework-specific conveniences. If forecast retained events exceed break-even for two consecutive quarters and you have Kubernetes operations capacity, then pilot self-hosting with production-shaped load. If a two-week pilot cannot reproduce one incident, one eval dataset and one prompt rollback end to end, then do not migrate on the strength of a sales comparison table.

Run the pilot as a bake-off on identical instrumentation rather than three separate demos. Emit the same traces to each candidate for two weeks, then score time to answer five questions: which prompt version caused a quality dip, which tool call dominates latency, what a session cost, which dataset case regressed, and how a trace is exported for an incident report. Measure ingestion lag, query latency at production cardinality and the effort to add a custom score. Also test exit costs early: export traces, prompts, datasets and annotations in open formats, because a platform that cannot be left will eventually price like it knows that.

### Sources

- [Langfuse documentation](https://langfuse.com/docs)
- [Arize Phoenix documentation](https://arize.com/docs/phoenix)

## Cheat sheet

- Core model everywhere: trace → spans/observations → scores; datasets and prompts alongside.
- Langfuse: self-host control. LangSmith: LangChain-native SaaS speed. Phoenix: OTel-native, local/self-host.
- Emit OTel once; route to backends; keep critical attributes vendor-neutral.
- Price on spans/events and retention, not requests.
- Content capture opt-in, redacted, tenant-isolated regardless of vendor.
- Version every score: judge model, rubric, dataset, prompt template.
- Re-verify features/pricing at procurement time; this market moves quarterly.

## Primary sources & fact-check

- [OpenTelemetry semantic conventions (GenAI conventions now live in their own repository; pin the version you emit)](https://opentelemetry.io/docs/specs/semconv/)

*Checked 2026-12-26 against the primary source(s) above; vendor/protocol names, defaults and deprecations change — re-verify before relying on them in a design or interview answer.*
