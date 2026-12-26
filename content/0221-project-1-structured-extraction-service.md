---
title: Project 1 — Structured extraction service
group: TRACK C — AI Engineering (builder track)
order: 221
---
# Project 1 — Structured extraction service

> Builder project ladder (portfolio evidence, in order)

## Definition

Project 1 is building a production-shaped service that takes unstructured inputs — emails, PDFs, invoice images, support messages — and returns validated structured JSON against a defined schema, with confidence-based routing to human review. It is the first portfolio project because extraction is the most common real LLM workload and it forces the core disciplines: schema design, structured outputs, validation, evaluation, cost/latency measurement and an API other systems can call.

## Intuition

Most business value from LLMs starts as turning messy text into rows in a database. A demo that extracts fields from three sample invoices proves little; a service that handles 1,000 varied documents, measures per-field accuracy, rejects malformed output, routes uncertain cases to review and reports cost per document proves engineering. Build the second thing.

## How it works / Formal theory

Scope the build:

1. **Pick a domain and schema:** e.g. invoices (vendor, invoice number, dates, line items, tax, total, currency) or support tickets (intent, urgency, entities, sentiment). Schema in JSON Schema/Pydantic with types, enums, nullable fields and descriptions the model can use.
2. **Ingestion:** API endpoint accepting text/PDF/image; OCR or VLM for documents; classify document type; reject unreadable inputs explicitly.
3. **Extraction:** structured outputs/constrained decoding where available; few-shot examples for edge cases; field-level source spans for auditability.
4. **Validation layer:** deterministic checks — arithmetic (line items sum to total), date logic, format/checksum rules, reference lookups. Failed validation triggers one repair retry with error feedback, then review routing.
5. **Confidence and review:** combine validator results and model agreement; review UI or queue file showing source and extracted fields; corrections stored as labelled data.
6. **Evaluation harness:** labelled set of 200+ documents spanning easy/hard slices; per-field accuracy, exact-match rate, straight-through rate, latency and cost per document; run in CI on prompt/model changes.
7. **Serving:** containerised API with auth, rate limits, structured logging (redacted), metrics dashboard, README with architecture and results.

```
POST /extract {document} -> {fields, confidence, validation, route}
route = auto | review   (based on validators + confidence thresholds)
```

Stretch goals: batch endpoint with async processing, multi-model routing (small model first, escalate on low confidence), active-learning loop from review corrections.

## Diagram

```text
  Project 1: structured extraction service
  docs --> [parse/OCR] --> [LLM extract to schema] --> [validators]
        --> auto-accept | human review queue --> API + audit store
  build: schema design, confidence routing, field-level eval set,
  cost/doc + latency budget, correction feedback loop
```

## Worked example

Hypothetical target results to aim for and report: 300 labelled invoices from 25 vendors (synthetic plus public samples). Baseline prompt-only extraction: 91% field accuracy, 78% invoices fully correct. Adding structured outputs, validation and one repair retry: 96.5% field accuracy, 89% fully correct. Routing 15% to review (validator failures, low agreement) lifts post-review accuracy to 99.2% of invoices fully correct. Latency p50 1.8s/document, cost $0.004/document with a small model, $0.03 with a frontier model at only +0.6% accuracy — so the small model ships, with frontier escalation for review-bound cases. These numbers, with methodology, are the portfolio evidence; the code alone is not.

Operationally, the service should treat extraction as a versioned product. Schema changes are breaking changes for downstream consumers, so version the schema, run old and new extractors in parallel during migration, and diff their outputs on live traffic before cutover. Prompt and model versions are recorded on every response, enabling precise rollback and audit of which configuration produced a given record. Throughput design matters once volume arrives: asynchronous batch processing with a job queue for bulk documents, synchronous API for interactive use, and backpressure so a document flood cannot starve other services. Dead-letter handling for poison documents — files that crash parsers or loop retries — keeps one bad input from blocking the pipeline. Documenting these behaviours in the README, with a small architecture diagram, is what convinces a reviewer the service could survive contact with a real organisation.

## Comparisons & trade-offs

| Choice | Benefit | Cost |
|---|---|---|
| Structured outputs vs free-text JSON | Format errors near-eliminated | Provider/feature constraints |
| Small model + escalation | 5-10x cheaper | Routing logic; two evals to maintain |
| OCR+LLM vs VLM | Cheaper, auditable text | Layout loss on complex docs |
| Strict validators | Catch arithmetic/format errors | Rule maintenance per doc type |
| Human review queue | Residual error control | Labour; UI effort |
| Fine-tuning later | Accuracy/latency gains | Data and training overhead |

## Failure modes & traps

- **Demo-set evaluation:** testing on the same five documents used to write the prompt; build a held-out labelled set first.
- **Schema without nulls:** forcing values for absent fields manufactures hallucinations; allow null and measure abstention.
- **No validation layer:** trusting model arithmetic and formats in downstream systems.
- **Logging raw documents:** PII sprawl in traces; redact and set retention.
- **Ignoring cost/latency:** a solution 10x too expensive for the use case is a failed design, however accurate.
- **No failure taxonomy:** not categorising errors (OCR, mapping, arithmetic, missing field) so improvements are guesswork.

## Interview follow-ups

1. **Walk me through your extraction architecture.** Ingestion/classification, structured extraction, deterministic validation, confidence routing, review loop, eval harness — with numbers per stage.
2. **How did you measure quality?** Held-out labelled set, per-field accuracy, fully-correct rate, straight-through rate, sliced by document type/difficulty.
3. **How do you handle documents that fail validation?** One repair retry with error feedback, then human review with source highlighting; corrections become labelled data.
4. **Why not just use the biggest model?** Measured cost/accuracy trade-off; small model plus escalation met accuracy targets at a fraction of cost/latency.
5. **What would you do next with more time?** Active learning from corrections, fine-tuning on accumulated labels, broader document types, batch processing.

## Cheat sheet

- Schema first: types, enums, nulls, field descriptions.
- Structured outputs + deterministic validators + repair retry + review routing.
- Eval: 200+ labelled docs, per-field accuracy, straight-through rate, cost/doc.
- Report methodology and numbers; categorise failures.
- Ship an API with auth, logging, metrics and a clear README.
