---
title: OCR + LLM extraction pipelines with confidence and human review
group: TRACK C — AI Engineering (builder track)
order: 202
---
# OCR + LLM extraction pipelines with confidence and human review

> C11. Multimodal and voice engineering [P1/L2, build-lite L3]

## Definition

An OCR + LLM extraction pipeline converts documents into structured data in stages: OCR (or a document-AI service) extracts text with positions and per-word confidence, an LLM maps that text into a target schema, deterministic validators check the result, and low-confidence items route to human review. The design goal is straight-through processing for the easy majority with measured accuracy, and a review queue that concentrates human effort where errors actually are.

## Intuition

Think of it as an assembly line with quality gates. OCR is a fast, literal reader that sometimes misreads characters; the LLM is a smart clerk who understands which number is the total but occasionally invents; validators are the checklist that catches arithmetic slips; humans handle the genuinely ambiguous. No single stage is trusted — each stage's output is checked by a different mechanism.

## How it works / Formal theory

Pipeline stages:

1. **Ingest and classify:** detect document type (invoice, statement, ID, form), page count, language; reject unreadable scans early with a re-upload request.
2. **OCR with layout:** text blocks, tables, bounding boxes and confidence per word/line. Preserve reading order and table structure; a flat text dump destroys row/column relationships.
3. **LLM extraction:** prompt with schema, field definitions, OCR text (with layout markers) and few-shot examples; require JSON with null for absent fields and, ideally, source spans per field. Chunk long documents by page/section and merge.
4. **Validation:** type/format checks, checksum digits, cross-field arithmetic (subtotal + tax = total), date logic, reference-data lookups (vendor exists, account format), duplicate detection.
5. **Confidence scoring:** combine OCR confidence on source spans, validator results, LLM agreement across two runs/models, and field criticality into a routing score. Calibrate thresholds on labelled data to hit a target residual error rate.
6. **Human review:** reviewer UI shows document image, extracted fields with highlighted source regions, and validator failures; corrections feed back as labelled data for threshold tuning and prompt examples.
7. **Feedback loop:** track per-field accuracy, straight-through rate, review overturn rate; re-tune thresholds as document mix shifts.

```
route_to_human if any(critical field validator fails,
                      ocr_confidence(source_span) < t_field,
                      two-model disagreement on critical field)
target: residual error after review < agreed tolerance (e.g. 0.1%)
```

## Diagram

```text
  document --> [OCR / parser] --> [LLM extraction to schema]
        |                              |
        |                    validators: totals, dates, formats,
        |                    cross-field checks, confidence
        v                              v
  page images kept for audit    auto-accept | human review | reject
  measure field-level accuracy; route by field risk, not doc average
```

## Worked example

Hypothetical: accounts-payable processes 50,000 invoices/month. OCR + LLM extraction with validators achieves 96.5% field accuracy overall; invoice total (critical) is 99.1% exact before review. Routing rules send 18% of invoices to review — those with arithmetic mismatches, low OCR confidence on amounts, or unknown vendors. Reviewers correct 9% of reviewed invoices' totals, catching most errors; residual total-error rate falls to 0.08%. Review cost: 9,000 invoices × 45 seconds ≈ 112 hours/month, versus reviewing everything at 625 hours. Tightening the amount-confidence threshold from 0.85 to 0.92 raises review rate to 24% but only cuts residual error to 0.06% — the team keeps 0.85 and instead adds a vendor-master lookup that auto-resolves many flags. The numbers, not vibes, set the threshold.

## Comparisons & trade-offs

| Design choice | Benefit | Cost |
|---|---|---|
| OCR + LLM vs VLM-only | Cheaper, text is auditable | Layout loss; OCR errors propagate |
| Two-model agreement | Strong error signal | Double inference cost |
| Strict validators | Catch arithmetic/format errors deterministically | Rules to maintain per doc type |
| High review rate | Lower residual error | Labour cost, slower turnaround |
| Source-span grounding | Fast review, hallucination check | More complex extraction prompt |
| Few-shot per vendor | Higher accuracy on known formats | Example curation; overfit risk |

## Failure modes & traps

- **Uncalibrated confidence:** LLM self-reported "95% confident" is not a probability; calibrate routing on measured outcomes.
- **Review queue as rubber stamp:** reviewers shown pre-filled fields with no highlights approve errors; show source regions and validator failures prominently.
- **Silent schema drift:** a vendor changes invoice layout; accuracy drops for one slice while global metrics look fine. Monitor per-vendor/per-type.
- **OCR table collapse:** multi-column statements flattened into one stream, amounts paired with wrong dates; preserve table structure.
- **Feedback data ignored:** reviewer corrections not recycled into eval sets and thresholds, so the same errors recur.
- **PII in prompts/logs:** extracted personal data copied into traces; redact and restrict retention.

## Interview follow-ups

1. **How do you set the human-review threshold?** From labelled data: choose thresholds per critical field to meet a residual-error target at acceptable review volume; revisit as mix shifts.
2. **OCR confidence is high but extraction is wrong. How?** The LLM mapped the wrong number into a field (layout ambiguity) or hallucinated; validators, source spans and agreement checks catch mapping errors OCR cannot.
3. **How do you evaluate the pipeline?** Per-field accuracy, straight-through rate, review overturn rate, residual error after review, and cost/latency per document.
4. **Long documents that exceed context?** Page/section chunking with overlap, per-chunk extraction, deterministic merge and reconciliation across pages.
5. **When would you switch to a VLM?** When layout semantics dominate (forms, stamps, checkboxes) or OCR quality on phone photos is the bottleneck; often hybrid with cross-checks.

## Cheat sheet

- Stages: classify → OCR with layout/confidence → LLM to schema → validators → routing → review.
- Confidence = OCR span confidence + validators + model agreement, calibrated on labels.
- Route by critical-field risk; target a residual error rate, not zero review.
- Reviewer UI: image + highlighted source spans + validator failures.
- Recycle corrections into evals; monitor accuracy per document type/vendor.
