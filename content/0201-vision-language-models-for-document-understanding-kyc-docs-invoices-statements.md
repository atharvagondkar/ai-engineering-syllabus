---
title: Vision-language models for document understanding (KYC docs, invoices, statements)
group: TRACK C — AI Engineering (builder track)
order: 201
---
# Vision-language models for document understanding (KYC docs, invoices, statements)

> C11. Multimodal and voice engineering [P1/L2, build-lite L3]

## Definition

Vision-language models (VLMs) for document understanding are multimodal models that take a document image — KYC identity cards, passports, invoices, bank statements, forms — plus a prompt, and return structured data: fields, tables, and answers grounded in the page layout. Unlike OCR-then-parse pipelines, a VLM jointly uses visual layout (positions, fonts, stamps, checkboxes) and language, which matters when meaning depends on where text sits, not just what it says.

## Intuition

OCR gives you a bag of words; a human clerk sees a form — this number is under "Total due", that stamp says "PAID", the signature overlaps the photo. VLMs approximate the clerk: they read layout and content together, handle rotated phone photos and varied templates without per-vendor rules, and can answer questions ("does the name match the account holder?") rather than only transcribing. The trade is probabilistic output where OCR was deterministic.

## How it works / Formal theory

A VLM encodes image patches with a vision encoder, projects them into the language model's token space, and generates text conditioned on image + prompt. For extraction, prompt for strict JSON against a schema, one document type per call, with field definitions and examples. Engineering concerns:

- **Image preparation:** deskew, crop to document, resolution high enough for small print (often 150–300 DPI equivalent); multi-page statements need page-by-page extraction plus reconciliation.
- **Grounding:** ask for bounding boxes or page references per field so humans and validators can verify; check that extracted values actually appear in OCR text as a cross-check.
- **Validation:** deterministic rules after extraction — checksum digits on ID numbers, date parsing and plausibility, invoice arithmetic (line items sum to subtotal, tax, total), currency and format normalisation.
- **Confidence and routing:** self-reported confidence is poorly calibrated; use agreement across two models/prompts, validator pass/fail, and field criticality to route to human review.
- **Privacy:** KYC documents are highly sensitive; minimise retention, encrypt at rest, restrict which providers may process them, redact before logging, respect data-residency rules.
- **Fraud signals:** VLMs can flag inconsistencies (font mismatches, edited regions, photo/signature anomalies) but are not forensic tools; treat flags as triage for human or specialised checks.

Accuracy is measured per field (exact-match rate for IDs, numeric tolerance for amounts), not per document, because one wrong digit in an account number fails the task while a misread address line may not.

## Diagram

```text
  KYC doc / invoice / statement (scan, photo, PDF)
        |
        v
  [vision-language model: read layout + text together]
        |
        v
  structured fields + confidence + source regions
        |
        +-- high confidence --> downstream system
        +-- low / inconsistent --> human review queue
```

## Worked example

Hypothetical: onboarding verifies a passport photo plus a utility bill. The VLM extracts name, date of birth, passport number, expiry and MRZ lines as JSON with bounding boxes. Validators check the MRZ check digits, confirm expiry is in the future, and compare the extracted name against the application form with fuzzy matching. The utility bill extraction yields address and issue date; a rule requires issue within 90 days. In a hypothetical evaluation of 2,000 documents, field accuracy is 99.2% for passport number after MRZ validation, 97.8% for address; 6% of submissions route to human review due to validator failures or low agreement, and reviewers see the image with field boxes highlighted, resolving each in ~40 seconds. Straight-through processing is 94% with an auditable trail per field.

## Comparisons & trade-offs

| Approach | Strength | Weakness |
|---|---|---|
| Template OCR + rules | Deterministic, cheap at scale | Breaks on new layouts; heavy maintenance |
| OCR + LLM parsing | Good text, flexible parsing | Loses layout; OCR errors propagate |
| VLM end-to-end | Layout-aware, template-free, Q&A | Probabilistic, costlier, hallucination risk |
| VLM + OCR cross-check | Catches invented values | Two systems to run and reconcile |
| Human review | Highest assurance | Slow, expensive; use selectively |

## Failure modes & traps

- **Hallucinated fields:** a plausible but invented ID number when the image is blurry; validators and "not visible" options must catch it — always allow null.
- **Small-print blindness:** downscaled images lose footnotes, expiry dates and amounts; test at production resolution.
- **Table misalignment:** statement rows shifted by one line, pairing dates with wrong amounts; reconcile running balances.
- **Prompt injection in documents:** text in an uploaded invoice instructing the model to approve payment; treat document content as data, validate amounts against independent sources.
- **PII sprawl:** document images and extractions copied into logs, traces and training sets without controls.
- **Template overfitting:** eval set from one bank's statement format; production brings fifty formats and phone photos at angles.

## Interview follow-ups

1. **VLM vs OCR+LLM for invoices?** VLM when layout carries meaning and templates vary; OCR+LLM when text quality is high, volume is huge and cost per page dominates. Hybrid cross-check for critical fields.
2. **How do you stop hallucinated ID numbers?** Schema with nullable fields, checksum/MRZ validation, OCR agreement check, bounding-box grounding, human review on validator failure.
3. **How do you measure quality?** Per-field exact-match/tolerance accuracy on a representative labelled set, straight-through rate, and review-queue precision — not a single document score.
4. **How do you handle a 40-page statement?** Page-level extraction, then deterministic reconciliation (opening + credits − debits = closing), flagging pages that break the chain.
5. **Privacy controls for KYC images?** Minimise retention, encrypt, access-log, approved processors only, redact logs, delete raw images after verification per policy.

## Cheat sheet

- VLMs read layout + text together; prompt for strict JSON schema, allow nulls.
- Validate deterministically: checksums, arithmetic, dates, OCR agreement.
- Measure per-field accuracy; route by validator failure and field criticality.
- Ground fields with bounding boxes for fast human review.
- Treat document text as untrusted data; guard PII end-to-end.
