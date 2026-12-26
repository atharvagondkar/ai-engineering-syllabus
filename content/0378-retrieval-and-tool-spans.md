---
title: Retrieval and tool spans
group: Latest — Dec 2026 update
order: 378
---
# Retrieval and tool spans

## Definition

Retrieval and tool spans are the trace spans representing an agent's interactions with external information and action systems. A retrieval span records a search operation: query (or its hash/reference), index/source, top-k, filters including ACL constraints, returned document IDs with scores, and latency. A tool span records a tool execution: tool name and schema version, arguments (opt-in, redacted), result summary or reference, status/error, duration, and idempotency or approval metadata for mutating calls. Together with model spans, they let a reviewer reconstruct the evidence and actions behind an answer and attribute failure to retrieval, tool behaviour, or model reasoning.

## Intuition

Most agent wrongness enters through these two doors: the evidence was wrong/absent, or the action was wrong/failed. Model spans alone show fluent reasoning over possibly garbage inputs. Retrieval spans expose whether the right document was even in the pile and how it ranked; tool spans expose whether arguments were sane and whether errors were handled or ignored. Instrumenting these boundaries well is what makes the retrieval-versus-generation failure taxonomy operational instead of theoretical — every bad answer gets a first-divergence point.

## How it works / Formal theory

Retrieval span contents:

```
operation: retrieval; source/index + version; embedding/reranker versions
query text or reference (privacy-gated); top-k requested/returned
filters: tenant, ACL scope, date ranges, document types
results: document/chunk IDs + scores (and ranks pre/post rerank)
latency breakdown: embedding, search, rerank where separable
```

Tool span contents:

```
operation: execute_tool; tool name + schema version
arguments: structured, redacted/sampled; result: summary/reference, size
status: ok/error + error type; retries linked; timeout budget vs actual
mutation metadata: idempotency key present, approval gate outcome, dry-run flag
downstream identity: service/endpoint, correlation IDs for cross-system traces
```

Design principles: IDs over content (document IDs and result references enable joins to source systems without copying sensitive payloads); scores preserved (rank/score patterns diagnose retrieval quality drift); errors as first-class status with types, never buried in result text; context propagation into downstream services so tool spans join server-side traces. These spans feed evals directly: retrieval spans aggregate into recall/precision monitoring on sampled labelled queries; tool spans aggregate into selection/argument/error-recovery metrics. Sampling keeps structure always, payloads selectively, failures preferentially.

## Diagram

```text
+--------------------------------------------------------------------+
| Retrieval and tool spans                                           |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 1. Retrieval spans: source/version, query reference, filters/ACL   |
| scope, doc IDs + scores/ranks                                      |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 2. Tool spans: name/schema version, redacted arguments, result     |
| reference, status/error type, approval/idempotency...              |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 3. IDs over content; errors as status, not text                    |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 4. These spans operationalise retrieval-vs-generation failure      |
| attribution                                                        |
+--------------------------------------------------------------------+
                                  |
  feedback: measure -> fix -> re-run (back to step 1) ----+
```


## Worked example (hypothetical)

Hypothetical: assistant gives wrong refund deadline. Trace: retrieval span shows query "refund deadline policy", top-5 documents all from the pre-2025 policy collection with high scores, ACL filter correct, index version current — but document metadata reveals effective dates in 2024; the 2025 policy document exists in the index yet ranked 9th, below the top-5 cut. Model span faithfully cited retrieved text. Diagnosis: ranking/freshness failure, not generation. Fix: recency-aware reranking for policy documents plus effective-date metadata in chunks; eval slice added for date-sensitive policy queries. A second incident the same week: tool span shows `get_order` returning 404, next model span answering from assumption — error-recovery failure, fixed in harness policy. Same symptom class ("wrong answer"), opposite fixes, separated only by span evidence.

Span design should anticipate the questions analysts will ask in aggregate. Empty-retrieval rate by source, score distribution shifts after index rebuilds, tool error rates by schema version, approval-gate override frequency, retry counts per tool: each requires the relevant fields present as structured attributes rather than buried in payload text. Designing for aggregation at instrumentation time is cheap; retrofitting after months of traces lack the field is impossible for historical data. Cardinality discipline applies: source, tool, version and status are safe dimensions; raw queries and argument values are not, and belong in sampled payloads. Where queries themselves need analysis, such as clustering unanswered questions or mining retrieval failures, route them through a governed pipeline with redaction rather than treating the trace store as a general data lake. The boundary keeps observability useful without quietly becoming an ungoverned copy of user data.

## Comparisons & trade-offs

| Span detail level | Diagnosis power | Privacy/cost | Fit |
|---|---|---|---|
| Name + duration + status only | Failure localisation, coarse | Minimal | Baseline everywhere |
| + IDs, scores, versions | Retrieval/tool quality analysis | Low | Production standard |
| + arguments/results (redacted) | Full reconstruction | Moderate; governance needed | Debugging, regulated audit |
| + full payloads retained | Replay-grade | High; sensitive-data store | Short retention, strict access |

## Failure modes & traps

- **Content over-capture:** tool arguments/results often contain personal/financial data. Redact, reference, sample; set retention by sensitivity.
- **Missing scores/ranks:** document IDs without scores cannot diagnose ranking drift. Preserve score and rank, pre/post rerank.
- **Errors as text:** tool failures returned as normal results with error strings defeat status-based alerting and eval checks. Map to span status + error type.
- **ACL invisibility:** retrieval spans without filter/tenant attributes cannot prove permission correctness after an incident. Log scope, not secrets.
- **Unlinked downstream traces:** tool calls without propagated context orphan server-side spans. Propagate trace headers; record correlation IDs.

## Interview follow-ups

**Q: Retrieval or generation failure — how do spans decide?** A: Check whether gold evidence was in returned IDs and at what rank; if present and answer still wrong, generation/reading failure; if absent or buried, retrieval/ranking failure. Aggregate this classification over sampled failures.

**Q: What tool-span fields matter for safety audit?** A: Tool/schema version, arguments (redacted), approval outcome, idempotency key, result status, actor identity and tenant — enough to reconstruct who authorised what.

**Q: How do you keep span size sane?** A: IDs and summaries by default, payload references to governed stores, truncation limits, sampling for content, full structure retained.

**Q: Metrics derived from these spans?** A: Retrieval latency/empty-result rate, score distributions, tool error/retry rates, argument-validation failures — dimensioned by source/tool/version for drift detection.

**Q: Subagent tool calls?** A: Nested under the subagent's invoke span with propagated context and inherited version/tenant attributes, preserving the causal tree.

## Cheat sheet

- Retrieval spans: source/version, query reference, filters/ACL scope, doc IDs + scores/ranks.
- Tool spans: name/schema version, redacted arguments, result reference, status/error type, approval/idempotency metadata.
- IDs over content; errors as status, not text; propagate context downstream.
- These spans operationalise retrieval-vs-generation failure attribution.
- Aggregate spans into retrieval-quality and tool-reliability metrics.

## Primary sources & fact-check

- [OpenTelemetry semantic conventions (GenAI conventions now live in their own repository; pin the version you emit)](https://opentelemetry.io/docs/specs/semconv/)

*Checked 2026-12-26 against the primary source(s) above; vendor/protocol names, defaults and deprecations change — re-verify before relying on them in a design or interview answer.*
