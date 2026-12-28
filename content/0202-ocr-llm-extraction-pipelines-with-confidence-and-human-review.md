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

## Deep dive — derivations, edge cases and decision rules

Routing thresholds are an optimisation problem disguised as a quality knob. For each document, the pipeline estimates an error probability $e$ for critical fields; auto-accepting costs $e \times C_{\text{error}}$ in expectation, while human review costs $C_{\text{review}}$ plus a much smaller residual error. Review is worthwhile exactly when $e > C_{\text{review}} / C_{\text{error}}$, so the threshold is set by economics, not by a round confidence number. Calibration is what makes $e$ meaningful: among documents scored near $0.9$ confidence, roughly $90\%$ should actually be correct, verified on labelled data per field and per document type. OCR confidence, validator outcomes and two-model agreement are features feeding that estimate; none of them is the estimate itself. A second structural point: errors are correlated within documents. A skewed scan degrades every field at once, so per-field routing that ignores document-level quality underestimates joint failure — a document quality score should modulate all field thresholds together.

$$
\text{review if } e \cdot C_{\text{error}} > C_{\text{review}}, \qquad e^{*} = \frac{C_{\text{review}}}{C_{\text{error}}}
$$

Take a hypothetical freight-forwarder processing 30,000 bills of lading a month, where a wrong weight or consignee code costs an average of \$140 in rework and penalties, and a review takes 50 seconds at a loaded cost of \$0.85. The break-even error probability is $0.85/140 \approx 0.6\%$: any document whose estimated critical-field error risk exceeds about six in a thousand earns a review. If the calibrated scorer flags $22\%$ of documents above that line, review labour is $6{,}600 \times 50$ seconds $\approx 92$ hours monthly, and residual errors concentrate in the auto-accepted pool at under $0.6\%$ each. Sensitivity check: if a new customer segment doubles error cost to \$280 through stricter penalties, the threshold halves to $0.3\%$, review volume might rise to $31\%$, and staffing planned on the old threshold misses by roughly 40 hours a month. Conversely, if review tooling cuts handling to 25 seconds, $C_{\text{review}}$ halves and the same quality target is reachable with a smaller queue — UI investment and threshold policy are substitutes, and the equation shows the exchange rate.

Edge cases punish pipelines that assume tidy inputs. Fax-era scans invert contrast; carbon copies fade the second page; tables spanning page breaks orphan their headers. LLM extraction can silently normalise what should be preserved — expanding abbreviations, converting units, "fixing" an unusual but correct name — so schemas should demand verbatim values with normalisation as a separate, logged step. Duplicate submissions create double-payment risk that field accuracy never reveals; deduplication on document fingerprints belongs in the pipeline. Reviewer behaviour is part of the system too: if the queue is mostly false alarms, reviewers learn to approve quickly, and measured review effectiveness decays even as routing metrics look stable. Periodic seeded errors in the queue measure this vigilance directly.

Encode the policy explicitly. If estimated critical-field error exceeds $C_{\text{review}} / C_{\text{error}}$ for that document class, then route to review; recompute the threshold whenever error costs or review times change materially. If arithmetic validators fail, then review regardless of confidence scores, because a failed identity is evidence the estimate is wrong. If a vendor or template slice shows accuracy more than three points below the global mean, then tighten its thresholds and investigate layout drift before blaming the model. If reviewer overturn rate falls below a few percent for weeks, then audit for rubber-stamping with seeded errors rather than celebrating quality. If corrections are not flowing back into labelled eval sets monthly, then freeze threshold changes, because tuning without fresh ground truth is guessing.

One more operational habit pays for itself: version the extraction schema alongside the prompt and validator set, so a field-definition change triggers re-labelling of the eval sample instead of quietly redefining what accuracy meant last quarter.

### Sources

- [Li et al., TrOCR: Transformer-based Optical Character Recognition with Pre-trained Models](https://arxiv.org/abs/2109.10282)
- [Tesseract OCR documentation](https://tesseract-ocr.github.io/)

## Cheat sheet

- Stages: classify → OCR with layout/confidence → LLM to schema → validators → routing → review.
- Confidence = OCR span confidence + validators + model agreement, calibrated on labels.
- Route by critical-field risk; target a residual error rate, not zero review.
- Reviewer UI: image + highlighted source spans + validator failures.
- Recycle corrections into evals; monitor accuracy per document type/vendor.
