---
title: Multimodal engineering
group: Latest — Dec 2026 update
order: 274
---
# Multimodal engineering

> L6. Models, post-training & inference (2026)

## Definition
Multimodal engineering builds systems that perceive and produce more than text: vision-language models (VLMs) reading documents, screenshots and photos; document AI combining OCR, layout analysis and extraction; image generation and editing; audio and video understanding. The engineering core is preprocessing, resolution/token budgeting, grounding outputs to source regions, and evaluating per-modality failure modes rather than trusting a single demo.

## Intuition
A VLM is like a colleague who can look at the same screen as you — powerful, but their eyesight has quirks: small print blurs, dense tables scramble, and they may describe what usually is there rather than what is there. Traditional OCR is a careful transcriptionist who reads characters exactly but understands nothing. Production document systems combine both: OCR for exact text and coordinates, VLM for layout understanding and reasoning, validators for truth. Knowing which eye to trust for which field is the craft.

## How it works
Images enter VLMs as visual tokens: the image is split into patches, encoded, and projected into the language model's embedding space. Cost and quality scale with resolution — many models tile large images, so a 4K screenshot may consume thousands of tokens and still lose small text if downscaled. Preprocessing therefore matters: crop to relevant regions, deskew and enhance scans, render PDF pages at sufficient DPI (often 200–300), preserve tables as structured text alongside the image, and pass page numbers and coordinates so answers can cite regions. Document pipelines typically run OCR (with bounding boxes and confidence), layout detection, then VLM extraction against a schema, then deterministic validation (totals, checksums, date logic) and human review below confidence thresholds. Image generation/editing adds prompt design, seed/consistency control, safety filters and provenance watermarking. Video understanding samples frames (often 1 fps or scene-based) plus audio transcript, trading temporal detail against token cost; events between sampled frames are invisible unless sampling adapts.

```
image token cost ~ tiles * tokens_per_tile   (e.g. 4 tiles * 256 = 1024 tokens)
extraction confidence = f(OCR confidence, VLM self-consistency, validator pass)
route to human if confidence < threshold tuned to error cost
```

Evaluation needs modality-specific golden sets: scanned vs born-digital documents, rotated/low-contrast images, handwriting, charts, screenshots at production resolution. Metrics: field-level extraction accuracy, grounding accuracy (does the cited box contain the value?), hallucination rate on absent fields, and latency/cost per page.

## Diagram

```text
  multimodal engineering:
  inputs: text | image | audio | video | documents
        --> [encoders -> shared representation] --> [LLM core]
        --> outputs: text | structured fields | audio | image
  engineering: preprocessing per modality, token cost per image/
  minute, evals per modality pair, graceful text fallback
```

## Worked example (hypothetical)
Hypothetical: processing 20,000 supplier invoices/month. Pure VLM extraction: 92% field accuracy, but totals fields hallucinated on 3% of low-quality scans and no coordinates for audit. Hybrid pipeline: OCR with boxes, VLM schema extraction constrained to OCR text, validator checking line items sum to total within 0.01, confidence routing. Field accuracy rises to 97.5%; 6% of invoices go to human review, mostly genuinely ambiguous scans; every extracted field carries a bounding box auditors can click. Cost per invoice is hypothetically $0.03 versus $0.45 for full manual entry. A screenshot-understanding feature in the same product fails initially because images are downscaled to 768px wide, making 11px text illegible; cropping UI regions before sending fixes accuracy without changing models — a preprocessing win, not a model win.

Accessibility and internationalisation are multimodal concerns too: alt-text quality for generated images, OCR accuracy across scripts and languages, and VLM performance on non-Western document layouts all need slices in the golden set. Store original media with retention rules, since images and audio carry biometric and location metadata; strip EXIF data and govern face-containing content explicitly rather than discovering it in an audit.

## Comparisons & trade-offs
| Approach | Strength | Weakness | Wins when |
|---|---|---|---|
| OCR + rules/templates | Exact text, coordinates, cheap | Brittle to layout variety | Fixed forms, high volume |
| VLM direct | Layout reasoning, flexible | Hallucination, token cost, no exact boxes | Varied documents, QA over images |
| Hybrid OCR+VLM+validators | Accuracy + auditability | Pipeline complexity | Regulated document processing |
| Specialised doc-AI service | Managed, prebuilt models | Cost, residency, customisation limits | Standard doc types, fast start |
| Image generation models | Creative assets, editing | Consistency, safety, provenance | Marketing/design workflows |

## Failure modes & traps
Downscaling destroying small text, then blaming the model. Asking for values absent from the document and accepting invented ones; require nulls and evidence boxes. Evaluating on clean demo PDFs while production is phone photos of crumpled paper. Ignoring per-page token cost until a 200-page document blows the budget; page-filter with retrieval first. No PII handling for images containing faces, signatures or ID documents. Video answers about moments between sampled frames stated with false confidence.

## Interview follow-ups
**Q: VLM or OCR for invoices?** A: Hybrid: OCR for exact characters and coordinates, VLM for layout/semantics, validators for arithmetic, humans below confidence threshold.
**Q: How do you control image token cost?** A: Crop regions, right-size resolution to text size, page-filter documents, cache repeated images, measure tokens per page in evals.
**Q: How do you detect hallucinated fields?** A: Require evidence bounding boxes, cross-check against OCR text, self-consistency sampling, validators, and absent-field tests in the golden set.
**Q: What breaks in video understanding?** A: Temporal sampling gaps, audio-visual misalignment, long-video token cost; mitigate with scene detection, transcript alignment, hierarchical summarisation.
**Q: How do you evaluate multimodal systems?** A: Stratified golden sets by quality/layout/modality, field-level and grounding metrics, hallucination rate, cost/latency per item.

## Cheat sheet
- Visual tokens scale with tiles/resolution; crop before you upscale model size.
- OCR = exact text + boxes; VLM = layout + reasoning; validators = truth checks.
- Require evidence coordinates and nullable fields; route low confidence to humans.
- Render documents at 200–300 DPI; test on production-quality images, not demos.
- Video: frame sampling rate defines what can possibly be seen; align transcript.
