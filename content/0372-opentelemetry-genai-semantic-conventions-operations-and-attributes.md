---
title: "OpenTelemetry GenAI semantic conventions: operations and attributes"
group: Latest — Dec 2026 update
order: 372
---
# OpenTelemetry GenAI semantic conventions: operations and attributes

## Definition

The OpenTelemetry GenAI semantic conventions standardise how AI operations are named and described in telemetry, so traces from different frameworks and providers are comparable in any observability backend. Core elements: `gen_ai.operation.name` classifying the span (values include chat, text_completion, embeddings, execute_tool, invoke_agent, create_agent, retrieval, and others as the conventions evolve), `gen_ai.provider.name` and `gen_ai.request.model` / `gen_ai.response.model` identifying who served what, token usage attributes (`gen_ai.usage.input_tokens`, `gen_ai.usage.output_tokens`, with cache and reasoning token splits in newer revisions), finish reasons, and request parameters such as temperature and max tokens. The conventions are under active development — status has been Development/experimental, with the GenAI conventions moving to their own repository — so pinning the convention version you emit is part of correct implementation.

## Intuition

Without shared conventions, every framework invents attribute names — `llm.model`, `model_name`, `ai.model.id` — and dashboards, alerts and cost reports break at every library boundary. Semantic conventions are the contract that lets a span from one agent framework sit beside a span from another provider in the same trace and aggregate correctly. For AI systems specifically, they also encode hard-won lessons about what you will later wish you had recorded: which model snapshot actually served the request, how many tokens were cached versus fresh, why generation stopped.

## How it works / Formal theory

Span naming and attributes, schematically:

```
Span name:  "{operation} {model}"        e.g. "chat gpt-x", "execute_tool search"
Attributes (subset):
  gen_ai.operation.name        chat | execute_tool | invoke_agent | retrieval | ...
  gen_ai.provider.name         provider identifier
  gen_ai.request.model         model requested
  gen_ai.response.model        model actually served (snapshot) — may differ
  gen_ai.usage.input_tokens    prompt tokens
  gen_ai.usage.output_tokens   completion tokens
  gen_ai.response.finish_reasons  [stop | length | tool_calls | content_filter ...]
  gen_ai.request.temperature / max_tokens / top_p
  server.address / port        endpoint identity
Events (opt-in): prompt/response content capture as span events or log records,
  gated by privacy controls; evaluation results as events in newer revisions.
```

Agent-specific operations (invoke_agent, create_agent, execute_tool) let agent span trees be built consistently across harnesses. Because conventions evolve — attribute renames have occurred, e.g. around system/provider naming — production practice is: emit a pinned convention version, record that version in resource attributes, map at ingestion if backends lag, and treat convention upgrades as migrations with dashboard/alert updates, not silent library bumps. Where conventions lack a field you need (prompt template version, tenant, feature flag), use your own namespaced attributes alongside, never overload standard ones.

## Diagram

```text
+--------------------------------------------------------------------+
| OpenTelemetry GenAI semantic conventions: operations and           |
| attributes                                                         |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 1. gen_ai.operation.name: chat, execute_tool, invoke_agent,        |
| retrieval, embeddings                                              |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 2. Capture provider, requested vs served model, token usage        |
| splits, finish reasons                                             |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 3. Conventions are evolving (Development status): pin and record   |
| the version                                                        |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 4. Custom needs go in your own namespace                           |
+--------------------------------------------------------------------+
```


## Worked example (hypothetical)

Hypothetical: platform team supports three agent frameworks across two model providers. Before conventions: cost dashboard joins on three different model attribute names; a provider silently routes requests to a newer snapshot and quality shifts with no visible cause. After adopting GenAI conventions with pinned version: every chat span carries operation, provider, requested vs served model, and token splits; the snapshot change appears as `gen_ai.response.model` divergence and is correlated with the quality dip within an hour. Tool spans (`execute_tool`) and agent spans (`invoke_agent`) from different frameworks render in one trace view. Migration cost: instrumentation updates plus dashboard rewrites, amortised across every future framework/provider change.

Adoption strategy matters because conventions only pay off when coverage is broad. Partial instrumentation, with model spans conformant but tool and retrieval spans homegrown, still fragments the trace view and breaks cross-framework aggregation. A pragmatic rollout instruments the harness layer first, since harness-emitted spans cover every agent built on it, then provider SDK auto-instrumentation, then custom tools. Validation tooling helps: schema checks in CI that emit sample spans and assert required attributes, types and naming, catching instrumentation regressions before they reach production dashboards. Attribute value conventions deserve equal attention, with operation names and provider identifiers from the standard enumerations, model names as served, and error types from the standard taxonomy where possible, because free-text values fragment aggregation just as surely as inconsistent keys. The goal is boring uniformity: any span, from any service, readable by any tool, aggregatable without per-service translation tables.

## Comparisons & trade-offs

| Approach | Interoperability | Stability | Effort |
|---|---|---|---|
| OTel GenAI conventions (pinned) | High across frameworks/backends | Evolving; version pinning required | Moderate |
| Vendor/framework-native attributes | Low | Vendor-controlled | Low initially, lock-in later |
| Homegrown schema | Internal only | You control | Design + maintenance burden |
| OpenInference/OpenLLMetry conventions | Moderate (own ecosystems) | Evolving | Mapping to OTel GenAI advisable |

## Failure modes & traps

- **Unpinned convention versions:** library upgrades rename attributes; dashboards silently empty. Pin, record version, migrate deliberately.
- **Requested vs served model confusion:** logging only the requested alias hides provider-side snapshot changes. Always capture response model.
- **Content capture by default:** prompts/responses in span attributes leak personal data into telemetry stores. Opt-in, redact, sample.
- **High-cardinality attributes:** user IDs or full prompts as metric labels explode backend cost. Keep identity in traces/logs, aggregates in metrics.
- **Overloading standard attributes:** stuffing internal meanings into standard fields breaks cross-tool aggregation. Namespace custom attributes.

## Interview follow-ups

**Q: Why not just log JSON your own way?** A: You can, until a second framework, provider or backend arrives. Conventions buy comparable traces, portable dashboards and library instrumentation for free; custom fields ride alongside in your namespace.

**Q: How do you handle convention churn?** A: Pin versions, record them in resource attributes, dual-emit or map during transitions, and update dashboards/alerts as part of the migration.

**Q: Which attributes are non-negotiable?** A: Operation name, provider, requested and served model, input/output tokens (with cache/reasoning splits where available), finish reasons, error type — plus your prompt/config versions as custom attributes.

**Q: Where does content belong?** A: Opt-in events/log records with redaction and retention controls, referenced from spans — not default span attributes.

## Deep dive — derivations, edge cases and decision rules

Semantic conventions are a schema contract, and their economic value follows cardinality arithmetic. A metric or indexed attribute combination creates one time series per distinct label tuple, so adding an attribute with $v$ values multiplies series count by up to $v$ when combined with existing labels. Model name with a dozen values is manageable; conversation identifier with millions of values is a cardinality explosion that can dominate backend cost and query latency. Span attributes tolerate higher cardinality than metric labels because spans are stored as events rather than pre-aggregated series, but indexing every attribute for search recreates the same cost in another form. The convention design therefore separates low-cardinality operational attributes, such as operation name, provider and model, from high-cardinality identity and content, which belong in traces or logs with retention controls. Requested versus served model is the canonical example of a cheap attribute pair with outsized diagnostic value: their divergence rate is a direct measure of silent provider routing or alias movement.

$$N_{\text{series}}\approx\prod_j v_j,\qquad \text{divergence rate}=\frac{\#\{\text{requested}\neq\text{served}\}}{\#\text{calls}}$$

Consider a second hypothetical, distinct from the multi-framework platform: a voice-agent company emits chat spans from four services and adds tenant identifier, with 8,000 tenants, as a metric label beside model and operation. Series count jumps from roughly $4\times6=24$ combinations to a theoretical $192{,}000$, and the metrics backend bill rises before any dashboard uses tenant-level latency. Sensitivity is multiplicative, so adding region with five values on top would approach a million series. Moving tenant to span attributes and keeping a separate, deliberately aggregated per-tenant daily rollup preserves billing questions without paying streaming cardinality. In the same hypothetical, requested-versus-served divergence sits at $0.3\%$ normally, then spikes to $18\%$ for one provider region; that single ratio localises a routing change faster than quality sampling, which needs thousands of judged calls to confirm a two-point drop.

Edge cases include convention version skew, where one service emits an older attribute name and dashboards silently split one population into two. Provider names that embed deployment regions fragment aggregation. Token attributes can double-count when cache-read tokens are included in input tokens by one provider and reported separately by another, so cost formulas must know each provider's accounting convention. Finish reasons are provider-specific strings that need mapping before cross-provider refusal rates mean anything. Content capture enabled for debugging in one environment can leak into production through shared configuration.

Decision rules protect the contract. If an attribute has more than roughly one hundred distinct values, then keep it out of metric labels. If requested-versus-served divergence exceeds one percent for an hour, then alert as a provider-change event. If a convention version changes, then dual-emit or map in the collector and update dashboards in the same change. If token splits are unavailable from a provider, then record totals only and flag cost estimates as approximate rather than inventing splits. If a custom attribute is needed, then namespace it under your organisation instead of overloading a standard field.

Adoption works best when conventions are enforced by instrumentation libraries rather than by reviewer vigilance. Shared wrappers that set operation, provider, model and token attributes make the correct span the easy span, while lint rules or collector transforms can reject or repair spans missing required fields. Dashboards should display convention version alongside data so a rename is visible as a schema event instead of a mysterious traffic drop. During transitions, mapping old names to new in the collector preserves historical queries, but the mapping needs an expiry date or it becomes permanent translation debt. The goal is boring uniformity at the boundary so that interesting variation in behaviour remains visible.

### Sources

- [OpenTelemetry GenAI semantic conventions](https://opentelemetry.io/docs/specs/semconv/gen-ai/)
- [OpenLLMetry](https://github.com/traceloop/openllmetry)

## Cheat sheet

- `gen_ai.operation.name`: chat, execute_tool, invoke_agent, retrieval, embeddings...
- Capture provider, requested vs served model, token usage splits, finish reasons.
- Conventions are evolving (Development status): pin and record the version.
- Custom needs go in your own namespace; never overload standard attributes.
- Content capture opt-in and redacted; keep cardinality out of metrics.

## Primary sources & fact-check

- [OpenTelemetry semantic conventions (GenAI conventions now live in their own repository; pin the version you emit)](https://opentelemetry.io/docs/specs/semconv/)

*Checked 2026-12-26 against the primary source(s) above; vendor/protocol names, defaults and deprecations change — re-verify before relying on them in a design or interview answer.*
