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

## Deep dive — derivations, edge cases and decision rules

A VLM reads a document by slicing it into image patches, embedding each patch, and letting the language model attend over the resulting visual tokens alongside the prompt. Resolution therefore becomes an information budget: a page rendered so that small print spans only a few pixels per character has literally discarded the signal before reasoning begins, and no prompt can recover it. Token count grows roughly with image area divided by patch area, so doubling linear resolution quadruples visual tokens, cost and latency — the central trade behind preprocessing choices like cropping to the document, tiling dense pages, or extracting regions of interest first. Field accuracy then composes multiplicatively across a form: if a submission needs $k$ critical fields each extracted correctly with probability $p_i$, straight-through success is $\prod_i p_i$, which is why a demo that looks flawless field-by-field still routes a noticeable share of real submissions to review. Validators change the composition by converting silent errors into detected ones; a checksum that catches $90\%$ of misread ID numbers turns most extraction failures into review tasks rather than wrong records, trading labour for correctness at a rate you can price.

$$
P(\text{clean submission}) = \prod_{i=1}^{k} p_i, \qquad N_{\text{visual tokens}} \approx \frac{H \times W}{P^2}
$$

Suppose a hypothetical insurer extracts 9 critical fields from claim forms, each at $98.5\%$ accuracy on clean scans. Clean-submission probability is $0.985^9 \approx 87.3\%$, so about one submission in eight needs attention even with per-field numbers that sound excellent. Now add validators — arithmetic on amounts, date logic, ID checksums — that detect $80\%$ of the field errors and route those submissions to reviewers who fix them. Undetected bad submissions fall from $12.7\%$ to roughly $2.5\%$, while review volume sits near $10\%$. Sensitivity check: if phone-photo submissions drop per-field accuracy to $96\%$, clean probability falls to $0.96^9 \approx 69.3\%$ and review volume roughly triples, swamping a queue staffed for the scan-based estimate. Capacity planning must therefore use the accuracy of the worst significant input channel, and image-quality gating at upload — blur and glare detection with a retake prompt — often buys more straight-through rate than a model upgrade.

The failure catalogue is specific. Mirrored selfies of ID cards flip text and defeat reading order. Stamps and signatures occlude exactly the fields they authenticate. Handwritten corrections overwrite printed values, and the model must decide which layer is authoritative — usually the handwriting, which it may ignore. Multi-column statements invite row-slippage, pairing a date with the neighbouring amount while every individual number is transcribed correctly. Documents in scripts the vision encoder saw rarely degrade gracefully into plausible transliteration, the most dangerous error shape because it looks clean. Adversarial uploads embed instructions in faint text, exploiting the fact that the extractor is also an instruction-follower; extraction prompts must frame document content as data, and extracted payment details need independent confirmation before money moves.

Route by rules tied to field criticality. If a checksum-bearing field fails validation, then the submission goes to human review with the field's bounding box highlighted; never auto-correct a digit to make a checksum pass. If two independent extractions disagree on an amount or ID number, then review, even when each run reported high confidence. If image-quality scoring predicts per-field accuracy below the channel threshold, then ask for a retake before extraction rather than paying for review afterwards. If a document type is new or its layout fingerprint is unseen, then sample it for human labelling before trusting straight-through processing. If extracted values will trigger payment or account changes, then require agreement with an independent source — bank details on file, a second document — before acting.

### Sources

- [Kim et al., OCR-free Document Understanding Transformer (Donut)](https://arxiv.org/abs/2111.15664)
- [Huang et al., LayoutLMv3: Pre-training for Document AI with Unified Text and Image Masking](https://arxiv.org/abs/2204.08387)

## Cheat sheet

- VLMs read layout + text together; prompt for strict JSON schema, allow nulls.
- Validate deterministically: checksums, arithmetic, dates, OCR agreement.
- Measure per-field accuracy; route by validator failure and field criticality.
- Ground fields with bounding boxes for fast human review.
- Treat document text as untrusted data; guard PII end-to-end.
