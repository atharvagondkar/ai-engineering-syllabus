---
title: Sampling, redaction, retention and privacy in telemetry
group: Latest — Dec 2026 update
order: 381
---
# Sampling, redaction, retention and privacy in telemetry

> L15. Telemetry & observability deep-dive (2026)

## Definition

Telemetry privacy controls decide which traces, prompts, completions, tool arguments and metadata are captured, how personal or secret values are removed, how long each class is retained, and who may read it. In an LLM system the sensitive payload is usually not the span name; it is `gen_ai.input.messages`, retrieved documents, tool results, embeddings of private text, and free-form error messages. Sampling reduces volume, redaction reduces content risk, retention limits exposure over time, and tenant isolation prevents one customer's traces becoming another customer's debugging data.

## Intuition

Treat a trace store as a second production database containing a compressed copy of user conversations. If you would not copy the primary database into a broadly accessible analytics tool, do not stream raw prompts there either. Capture structure by default — model, token counts, latency, finish reason, tool name, error class, prompt-template version — and capture content only under an explicit purpose such as evaluation, abuse investigation or a customer-approved support case.

## How it works / Formal theory

OpenTelemetry GenAI semantic conventions standardise attribute names for operations, models, usage and messages, but content attributes are opt-in because they can contain personal data. Pin the convention version: names have changed while the conventions matured, and dashboards silently break when `gen_ai.usage.input_tokens` style fields are renamed or moved.

A practical pipeline has four gates. First, classification at emission: tag spans with tenant, data class, consent/purpose and environment. Second, redaction in the SDK or collector before export: deterministic recognisers for emails, phone numbers, card numbers, API keys and national IDs; allow-listing of attributes; hashing of user IDs with a tenant-specific salt; truncation of long fields. Third, sampling: head sampling decides at trace start using a probability or rate limiter; tail sampling buffers spans in the collector and keeps traces matching error, latency or rare-route policies. Fourth, retention tiers: hot searchable storage for days, colder object storage for aggregated or sampled records, then deletion with proof.

```text
stored_bytes/day = traces/day x spans/trace x bytes/span x keep_rate x replication
monthly_cost     = stored_GB x retention_days/30 x price_per_GB_month + ingest/query cost
expected_kept_errors = errors/day x keep_rate_for_errors
```

Head sampling is cheap and predictable but can discard the one failing trace. Tail sampling preserves interesting traces, yet requires buffering, consistent trace-ID routing to one collector, and a decision wait long enough for slow agent traces to finish. A hybrid is common: keep 100% of errors and policy violations, a small percentage of successes, and all traces for a named canary tenant or release for a short window.

Redaction quality needs measurement, not hope. Maintain a labelled test set of synthetic prompts containing names, addresses, account numbers in odd formats, secrets in URLs, and PII split across tool results. Report recall per entity type; a missed card number is worse than over-redacting a city name. Also redact derived artefacts: span events, exception stack traces, HTTP headers, database query text, cache keys and filenames in uploaded documents.

## Diagram

```text
+--------------------------------------------------------------------+
| Sampling, redaction, retention and privacy in telemetry            |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 1. Default: structure and counts on, message content off           |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 2. Keep errors/policy hits at 100%                                 |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 3. Redact before export; test recogniser recall on synthetic       |
| adversarial PII                                                    |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 4. Salted, tenant-scoped hashing for user IDs                      |
+--------------------------------------------------------------------+
```


## Worked example

Hypothetical: 2 million agent requests/day, 12 spans each, 1.8 KB average span with content and 0.35 KB without. Raw content capture is about 43 GB/day before replication; metadata-only is 8.4 GB/day. Keeping all errors (1.5% of traces), 2% of successes, and 14 days hot retention gives roughly `(0.015 + 0.02 x 0.985) x 43 GB x 14 = 20.8 GB` hot for content-bearing traces, while metadata for every trace at 30 days is about 252 GB. The lesson is not the exact price; it is that content sampling and metadata retention should be budgeted separately, because debugging needs breadth of metadata and only selective depth of content.

## Comparisons & trade-offs

| Approach | Strength | Weakness | Use when |
|---|---|---|---|
| Metadata only | Lowest privacy and storage risk | Cannot inspect bad generations | Default production |
| Head sampling with content | Simple, bounded cost | Misses rare failures | High-volume stable routes |
| Tail sampling | Keeps errors and slow traces | Collector memory, routing complexity | Agents with long, branching traces |
| Full capture, short retention | Best debugging | Largest breach and deletion burden | Regulated review with strict access, brief window |
| Customer-held / in-VPC store | Data stays in tenant boundary | Harder vendor support and aggregation | Enterprise or sovereign deployments |

## Failure modes & traps

- Redacting prompts but logging the same text in tool spans, retrieval chunks or exception messages.
- Hashing emails with a global unsalted hash, which is reversible by dictionary attack for predictable addresses.
- Sampling by span instead of trace, producing orphan spans that cannot reconstruct an agent run.
- Tail-sampling wait shorter than p99 agent duration, so slow traces are decided before their error span arrives.
- Retention set in the UI while backups, exports, search indexes and eval datasets keep copies indefinitely.
- Tenant ID taken from a client-supplied header without authentication, letting traces be written into or read from another tenant.
- Treating redaction as anonymisation: a rare diagnosis plus postcode plus date can re-identify a person even after names are removed.

## Interview follow-ups

**Q1. Head or tail sampling for an agent platform?** Model answer: hybrid. Head-sample successes at a low rate for cost, tail-keep errors, guardrail hits, high latency and new-model canaries. Route by trace ID so the tail decision sees the whole trace, and size collector memory for the decision wait.

**Q2. Where should redaction run?** Model answer: as early as possible — SDK or sidecar/collector inside the trust boundary, before export to a SaaS trace store. Collector-only redaction after network transit still exposes data to intermediate systems and logs.

**Q3. How do you debug a bad answer without storing prompts?** Model answer: store prompt-template version, retrieved document IDs and versions, model and sampling parameters, tool names with redacted argument shapes, and a reproducible request ID. For content, use time-boxed, access-approved capture for that tenant or case.

**Q4. What retention would you propose?** Model answer: separate tiers, for example metadata 30–90 days, sampled content 7–14 days, security/audit events longer under legal policy, eval sets only with consent and de-identification. State deletion propagation to backups and indexes.

**Q5. How do you prove tenant isolation?** Model answer: authenticated tenant claim bound at ingestion, query-time enforcement in the store, per-tenant encryption keys where required, and negative tests attempting cross-tenant trace-ID lookup.

## Deep dive — derivations, edge cases and decision rules

Sampling design is a storage equation multiplied by an estimation problem. For $R$ requests per day, $s$ spans per request, $b$ bytes per span, keep probability $p$, retention $T$ days and replication factor $k$, stored volume is approximately $RsbpT k$, before indexes and compaction overhead. The subtlety is that $p$ is rarely uniform: errors, slow traces, negative feedback and rare tenants are kept at higher rates than ordinary successes. Any population estimate from such a biased sample needs inverse-probability weighting, where a trace kept with probability $p_i$ represents $1/p_i$ traces. Unweighted dashboards then report the sampler's preferences as if they were product behaviour, inflating error share exactly because errors were deliberately retained.

$$\text{stored bytes}\approx R\cdot s\cdot b\cdot p\cdot T\cdot k,\qquad \hat X=\sum_{i\in\text{kept}}\frac{x_i}{p_i},\qquad \text{weight}_i=\frac{1}{p_i}$$

**Second hypothetical (distinct from the worked example).** Suppose 600,000 agent requests arrive daily, each producing 9 spans. Content-bearing spans average 2.5 KB, so raw content is about 13.5 GB/day; metadata-only spans at 0.3 KB are about 1.62 GB/day. Keep all of the 2% error traces and 1% of successes, giving an overall content keep rate near $0.02+0.01\cdot0.98=2.98\%$, or roughly 0.40 GB/day. Twenty-one days of sampled content is about 8.4 GB before replication, whereas 90 days of complete metadata is about 146 GB, and tripling for replication makes metadata the larger bill. Sensitivity is linear and unforgiving: if tool outputs double content span size to 5 KB, sampled content doubles; if span count grows from 9 to 18 because an agent loop is instrumented per token, every tier doubles even though user traffic did not change.

Redaction failures hide outside the obvious prompt field. Personal data appears in URLs, file names, exception messages, retrieved documents, tool arguments, user identifiers and free-text feedback. Hashing a low-entropy identifier such as a phone number is not anonymisation, because the input space can be enumerated. Head sampling decides before the outcome is known and therefore discards most rare failures; tail sampling keeps interesting traces but must buffer all spans until the decision, so a traffic spike can overflow the collector and silently drop exactly the incident traces it existed to save. Retention deletion must propagate to replicas, backups, exports, eval datasets and vendor subprocessors, or the policy is only a user-interface promise. Conversely, deleting content too aggressively destroys reproducibility for safety investigations, which argues for a narrow, access-controlled legal-hold path rather than indefinite retention for everyone.

Apply thresholds by data class, not by habit. If a field can contain user content, then default to not capturing it, sample it only under a named debugging purpose, and keep it for days rather than months. If redaction recall on a labelled test set is below about 99% for direct identifiers, then quarantine that stream from general dashboards until detectors improve. If a tenant or intent contributes under 0.1% of traffic, then use stratified sampling with explicit weights, because uniform sampling will leave too few traces to diagnose it. If collector buffer utilisation exceeds roughly 70% during peak, then shed ordinary successes before errors and alert on sampler drops as a telemetry incident. If a trace receives negative feedback or a safety flag, then force-retain it under the incident policy even when the probabilistic sampler would have discarded it.

Retention tiers should follow the half-life of usefulness. Full content is most valuable in the first days, when a regression can still be bisected; after that, aggregated metrics, redacted exemplars and confirmed failure cases usually carry the remaining value at far lower risk. A defensible schedule might keep sampled content hot for seven to fourteen days, metadata for ninety days, and de-identified aggregates for a year, with each tier justified by a named use. Deletion requests need a trace-level index from user or tenant to stored objects, otherwise erasure becomes a full-scan expedition. Test the deletion path with synthetic personal data before an auditor or regulator tests it for you.

### Sources

- [OpenTelemetry — sampling concepts](https://opentelemetry.io/docs/concepts/sampling/)
- [OpenTelemetry — semantic conventions](https://opentelemetry.io/docs/specs/semconv/)

## Cheat sheet

- Default: structure and counts on, message content off.
- Keep errors/policy hits at 100%; sample successes; canary releases temporarily higher.
- Redact before export; test recogniser recall on synthetic adversarial PII.
- Salted, tenant-scoped hashing for user IDs; never log secrets or auth headers.
- Budget metadata and content separately; include replication, indexes and backups.
- Retention must cover exports, eval datasets, search indexes and backups, with deletion evidence.
- Pin OpenTelemetry semantic-convention versions and alert on attribute-name drift.

## Primary sources & fact-check

- [OpenTelemetry semantic conventions (GenAI conventions now live in their own repository; pin the version you emit)](https://opentelemetry.io/docs/specs/semconv/)

*Checked 2026-12-26 against the primary source(s) above; vendor/protocol names, defaults and deprecations change — re-verify before relying on them in a design or interview answer.*
