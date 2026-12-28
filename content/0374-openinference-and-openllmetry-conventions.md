---
title: OpenInference and OpenLLMetry conventions
group: Latest — Dec 2026 update
order: 374
---
# OpenInference and OpenLLMetry conventions

## Definition

OpenInference (Arize) and OpenLLMetry (Traceloop) are two open instrumentation ecosystems for LLM applications that predate and parallel the OpenTelemetry GenAI semantic conventions. OpenInference defines span kinds (LLM, CHAIN, RETRIEVER, EMBEDDING, TOOL, AGENT, RERANKER, GUARDRAIL, EVALUATOR, PROMPT) and attributes (`llm.model_name`, `llm.token_count.prompt/completion`, `retrieval.documents`, `input.value`/`output.value` with mime types) used by Arize Phoenix and other backends. OpenLLMetry builds on OpenTelemetry with `llm.*` / `gen_ai.*`-adjacent attributes and auto-instrumentation libraries for popular frameworks and providers, feeding any OTLP backend. Both aim at the same goal as OTel GenAI conventions — portable AI traces — with different attribute vocabularies and ecosystem gravity.

## Intuition

Standards arrive after tools. Teams needed LLM tracing before OTel GenAI conventions stabilised, so OpenInference and OpenLLMetry filled the gap with working instrumentations and backends. The practical question today is not which vocabulary is philosophically best but how to avoid lock-in while conventions converge: instrument once, map between vocabularies at ingestion or export, and keep your dashboards/alerts expressed in terms you control. Knowing the mapping — span kinds to operation names, token attributes to usage fields — is the difference between a migration and a rewrite.

## How it works / Formal theory

Field-level mapping, schematically:

```
Concept            OpenInference                 OTel GenAI conventions
Span type          openinference.span.kind=LLM   gen_ai.operation.name=chat
                   RETRIEVER                     retrieval
                   TOOL                          execute_tool
                   AGENT                         invoke_agent
Model              llm.model_name                gen_ai.request/response.model
Tokens             llm.token_count.prompt        gen_ai.usage.input_tokens
                   llm.token_count.completion    gen_ai.usage.output_tokens
                   llm.token_count.total         (derived)
Input/output       input.value / output.value    opt-in events / log records
Retrieval docs     retrieval.documents.*         retrieval span attributes/events
Session/user       session.id / user.id          custom attributes (careful: cardinality)
```

OpenLLMetry's libraries historically emitted a mix, increasingly aligning toward `gen_ai.*` names as OTel conventions matured; check the version you deploy rather than assuming. Architectural options: (1) instrument with OTel GenAI conventions directly and use backends that understand them; (2) instrument with OpenInference for Phoenix-style analysis and translate at the collector for other consumers; (3) dual-emit during migration. Collector processors can rename attributes and map span kinds, centralising translation instead of touching every service. Content attributes (`input.value` etc.) carry the same privacy duties in every vocabulary: opt-in, redaction, retention limits.

## Diagram

```text
+--------------------------------------------------------------------+
| OpenInference and OpenLLMetry conventions                          |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 1. OpenInference: span kinds (LLM/RETRIEVER/TOOL/AGENT...) + llm   |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 2. OpenLLMetry: OTLP auto-instrumentation, aligning toward gen_ai  |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 3. Map at the collector; keep OTel GenAI as canonical for platform |
| dashboards                                                         |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 4. Audit content-capture defaults in every vocabulary              |
+--------------------------------------------------------------------+
```


## Worked example (hypothetical)

Hypothetical: team built on LangChain + Phoenix with OpenInference spans; company platform standardises on an OTLP backend expecting GenAI conventions for cost dashboards. Rather than re-instrumenting twelve services, they add a collector transform: span.kind LLM→operation chat, token counts→usage attributes, model name→request model, retrieval documents preserved as events. Phoenix continues receiving the original stream via a second exporter. Dashboards built on `gen_ai.*` now cover these services alongside natively instrumented ones. When OTel conventions revise attribute names, the mapping updates in one collector config instead of twelve codebases. The team records convention versions on both sides so future mappings stay auditable.

There is also a feature dimension beyond vocabulary. Phoenix-style tooling offers evaluation and dataset workflows integrated with traces; OpenLLMetry's strength is breadth of auto-instrumentation across providers and frameworks; OTel-native backends offer unified signals across AI and conventional services. Choosing an ecosystem purely on attribute names misses these workflow differences, while choosing purely on workflow features risks lock-in that mapping layers mitigate. A sound evaluation runs the same agent workload through candidate stacks and compares trace completeness, analysis workflows your team will actually use, export openness, and total cost including storage of content-heavy spans. Exit criteria belong in the decision: how traces, dashboards and eval datasets leave the platform if you switch. Open vocabularies plus OTLP export keep that exit real; proprietary-only instrumentation quietly removes it.

## Comparisons & trade-offs

| Ecosystem | Strength | Watch-out | Natural backend |
|---|---|---|---|
| OTel GenAI conventions | Vendor-neutral standard, broad adoption path | Still evolving; pin versions | Any OTLP backend |
| OpenInference | Rich LLM-app span kinds, Phoenix analysis UX | Vocabulary translation for OTel-native tools | Phoenix / Arize |
| OpenLLMetry | Broad auto-instrumentation, OTLP-native | Attribute alignment varies by version | Any OTLP backend |

## Failure modes & traps

- **Assuming name equivalence:** similar-looking attributes may differ in semantics (total vs split tokens, requested vs served model). Map from documented definitions, verify with sample traces.
- **Double counting:** dual-emission without deduplication inflates token/cost metrics. Mark translated streams distinctly.
- **Content attribute leakage:** `input.value` defaults in some instrumentations capture full prompts. Audit defaults; redact at collector as defence in depth.
- **Version skew across services:** mixed convention versions fragment dashboards. Inventory emitted versions; migrate via collector mapping.
- **Backend lock-in by dashboard:** alerts/dashboards written against one vocabulary raise switching costs. Express critical alerts on mapped, standard fields.

## Interview follow-ups

**Q: Which convention set do you choose for a new build?** A: OTel GenAI conventions as the canonical vocabulary, unless a chosen backend's analysis features (e.g. Phoenix/OpenInference) justify emitting that natively with collector translation for platform consumers.

**Q: How do you migrate without losing history?** A: Dual-emit or collector-translate, backfill dashboards on mapped fields, compare aggregates across vocabularies during transition, then retire the old stream.

**Q: What is lost in translation?** A: Ecosystem-specific richness (retrieval document structures, evaluator spans) may flatten. Preserve original attributes alongside mapped ones where storage allows.

**Q: Who owns the mapping?** A: Platform/observability team, versioned as code with tests on sample traces — not each service team independently.

**Q: How do you verify mapping correctness?** A: Golden trace fixtures through the collector, asserting mapped attributes and aggregate equality (token totals, span counts) before/after.

## Deep dive — derivations, edge cases and decision rules

Two convention ecosystems describing the same span create a mapping problem whose risk is measurable as attribute coverage. Define coverage for a target dashboard as the fraction of required attributes that the source instrumentation actually populates with compatible semantics, not merely compatible names. Token counts illustrate semantic mismatch: one convention may report prompt tokens including cached tokens while another reports them separately, so a naive rename preserves the field and corrupts the cost calculation. Span-kind mapping is many-to-one in places, since OpenInference distinguishes chain, agent and prompt construction while GenAI operations classify by model, tool, agent invocation or retrieval, and collapsing kinds loses distinctions that some views depend on. Translation in the collector centralises the mapping, turning $s$ services times $t$ target backends of pairwise adaptation into $s+t$ adapters around a canonical form. That hub arithmetic is the real argument for conventions: integration cost grows linearly rather than quadratically as frameworks and backends multiply.

$$\text{coverage}=\frac{\#\text{required attributes populated compatibly}}{\#\text{required attributes}},\qquad \text{pairwise cost}=s\times t\ \text{vs}\ s+t$$

Consider a second hypothetical, distinct from the LangChain and Phoenix migration: a bank runs nine AI services, five emitting OpenInference and four emitting OpenLLMetry-style attributes, feeding three backends for tracing, cost and audit. Pairwise translation would imply up to twenty-seven mappings to maintain, while a collector hub needs nine ingest mappings and three export mappings. Sensitivity analysis on coverage shows the trap: renaming achieves ninety-five percent field coverage, but semantic coverage for cost is only seventy percent because cache-token accounting differs across two providers. Fixing those two provider mappings matters more than adding the remaining five percent of cosmetic fields. A dual-emit period, where spans carry both convention sets for two weeks, lets dashboards be compared numerically; if token totals differ by more than one percent between views, the mapping, not the workload, is investigated first.

Edge cases include auto-instrumentation versions that change attribute names on upgrade, nested spans where both framework and provider libraries instrument the same call and double-count tokens, and content attributes whose redaction rules differ between ecosystems. Evaluator and guardrail spans have no exact GenAI operation equivalent in some convention versions, forcing a documented custom mapping. Session and user identifiers may be present in one ecosystem and absent in another, breaking conversation reconstruction after migration. Sampling decisions made upstream cannot be undone by translation downstream.

Decision rules favour measured migration. If semantic coverage for cost and latency attributes is below ninety percent, then do not cut dashboards over. If dual-emit totals diverge by more than one percent, then halt migration and reconcile token accounting. If a span kind has no target equivalent, then preserve it as a namespaced custom attribute rather than dropping it. If double instrumentation is detected through duplicate model spans with identical timing, then disable one instrumentor at the source. If a new service is added, then require canonical attributes at emission instead of adding another collector translation.

Governance decides whether translation stays a bridge or becomes a permanent dialect. Naming a canonical convention for new services, while tolerating legacy emission behind collector mapping, gives migration a direction and a measurable endpoint. Contract tests should assert required attributes on spans from each instrumentor version before upgrades reach production, catching renames in CI rather than in dashboards. Documentation for each mapping should record semantic decisions, especially token accounting and content redaction, in the repository beside the transform. When a backend natively supports both ecosystems, that support should be verified with real traces rather than assumed from marketing, because partial rendering can hide exactly the spans needed during incidents.

### Sources

- [OpenInference](https://github.com/Arize-ai/openinference)
- [OpenLLMetry](https://github.com/traceloop/openllmetry)

## Cheat sheet

- OpenInference: span kinds (LLM/RETRIEVER/TOOL/AGENT...) + `llm.*` attributes, Phoenix ecosystem.
- OpenLLMetry: OTLP auto-instrumentation, aligning toward `gen_ai.*`.
- Map at the collector; keep OTel GenAI as canonical for platform dashboards.
- Audit content-capture defaults in every vocabulary; redact centrally.
- Version-pin and fixture-test mappings like code.

## Primary sources & fact-check

- [OpenTelemetry semantic conventions (GenAI conventions now live in their own repository; pin the version you emit)](https://opentelemetry.io/docs/specs/semconv/)

*Checked 2026-12-26 against the primary source(s) above; vendor/protocol names, defaults and deprecations change — re-verify before relying on them in a design or interview answer.*
