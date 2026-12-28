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

## Deep dive — derivations, edge cases and decision rules

### Error budgeting across fields, and why routing beats raw accuracy

Extraction quality is multiplicative across fields. If a document has $F$ fields extracted independently with per-field accuracy $a$, the probability that the whole record is correct is $a^F$. At $a = 0.98$ and $F = 18$, that is only about 69.5% fully correct records, even though every field looks excellent in isolation. Independence is again a simplification — a blurry scan corrupts many fields together — but the direction is robust: record-level correctness demands either very high per-field accuracy or a mechanism that catches errors. Validators provide that mechanism for checkable fields. Arithmetic identities, checksum digits, date ordering, and reference-table lookups convert silent errors into detected ones. Routing then concentrates human effort: if validators plus confidence signals flag a fraction $r$ of documents containing most errors, post-review record accuracy approaches $1 - (1 - a^F)(1 - \text{catch rate})$. The design objective is therefore not maximum model accuracy but maximum correct records per dollar, where dollars include review labour. Confidence estimation deserves care: raw model self-reported confidence is poorly calibrated, while agreement across two sampled extractions, validator pass patterns, and field-level source-span grounding give signals that can actually be calibrated against labelled data. A reliability diagram — predicted confidence bucketed against observed accuracy — should be part of the project evidence.

$$
\text{cost per correct record} = \frac{C_{model} + r \cdot C_{review}}{P(\text{record correct after routing})}
$$

### A second scenario: onboarding forms at volume

Imagine a hypothetical service extracting 14 fields from 60,000 employee onboarding forms monthly. Per-field accuracy is 97.5%, implying fully correct records near $0.975^{14} \approx 70.2\%$ before review. Validators catch 80% of erroneous records while flagging 24% of all forms for review; reviewers fix flagged records to 99.5% correctness. Overall correct records become roughly $0.702 + 0.298 \times 0.80 \times 0.995 \approx 93.9\%$, with the unflagged residual errors dominating the remaining gap. Sensitivity: tightening flagging to 35% of forms raises catch rate to 90% and correctness to about 97.0%, but review labour grows by 46% — from 14,400 to 21,000 forms monthly. If review costs \$1.10 per form and a wrong record costs \$25 downstream, the tighter setting spends about \$7,260 more on review to prevent roughly $60{,}000 \times 0.031 \times \$25 \approx \$46{,}500$ of downstream cost, so it wins easily; if downstream cost were only \$2, it would lose. Thresholds are economic decisions wearing technical clothes.

### Edge cases that break naive pipelines

Multi-page documents split tables across pages, so line items detach from headers; page-aware chunking with header repetition prevents silent row loss. Handwritten amendments override printed values, and the correct extraction is the amendment — a rule the schema and prompts must state explicitly. Duplicate submissions of the same document must deduplicate by content hash, or downstream systems double-count. Fields that are legitimately absent must return null rather than a plausible invention, and abstention quality needs its own metric. Currency, date-format, and decimal-separator conventions vary by locale; a total of 1.234 means different things in different countries, and validators should parse with locale context. Finally, adversarial documents can embed instructions in text layers; extraction prompts must treat document content as data.

### Decision rules

- If $a^F$ at measured per-field accuracy is below your record-level target, then invest in validators and routing before buying a larger model.
- If a field is checkable deterministically, then validate it in code; never rely on model confidence for arithmetic or checksums.
- If review flag rate exceeds staffing capacity, then rank flagged items by expected error cost and review from the top rather than raising thresholds blindly.
- If confidence signals are uncalibrated on labelled data, then do not use them for routing until a reliability check passes.
- If schema changes, then version it, run old and new extractors in parallel, and diff outputs before cutover.

### Sources

- JSON Schema specification: https://json-schema.org/specification
- OpenAI, Structured outputs documentation: https://platform.openai.com/docs/guides/structured-outputs

## Cheat sheet

- Schema first: types, enums, nulls, field descriptions.
- Structured outputs + deterministic validators + repair retry + review routing.
- Eval: 200+ labelled docs, per-field accuracy, straight-through rate, cost/doc.
- Report methodology and numbers; categorise failures.
- Ship an API with auth, logging, metrics and a clear README.
