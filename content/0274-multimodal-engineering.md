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

## Deep dive — derivations, edge cases and decision rules

### Resolution is a token budget in disguise

A vision encoder cuts an image into patches — commonly $14 \times 14$ or $16 \times 16$ pixels — then merges or projects them into visual tokens. For an image of width $W$ and height $H$ with patch size $p$ and a merge factor $m$, the token count scales as:

$$
N_{\text{vis}} \approx \frac{W \cdot H}{p^2 \cdot m}
$$

The quadratic term is the trap: doubling resolution in each dimension quadruples visual tokens, and attention cost over the combined sequence grows faster still. Legibility, meanwhile, depends on how many patches a character spans. A glyph 10 pixels tall inside a 14-pixel patch grid is sub-patch detail; the encoder may preserve some of it, but small-print tables and footnotes sit exactly in this danger zone. This is why cropping beats upscaling: cropping a region of interest to one quarter of the frame and rendering it at the same pixel dimensions multiplies effective resolution on that region by four in area terms, at unchanged token cost. Tiling strategies in production VLMs formalise this, but the engineer still chooses what gets tiled — a full-page tile grid wastes tokens on margins and logos while starving the dense table that carries the answer.

### Worked numbers: reading utility bills

Suppose a service extracts readings from 90,000 photographed meter bills monthly. Sending each full photo at high resolution costs a hypothetical 2,048 visual tokens and yields 94% field accuracy; a two-stage pipeline first runs a cheap detector to crop the meter window and the billing table, sending two crops totalling 768 tokens, and accuracy rises to 97% because digits are larger relative to patches. At a hypothetical blended price of \$3 per million input tokens, token cost falls from about \$553 to \$207 monthly, while errors drop from 5,400 to 2,700 records. Sensitivity check: vary photo quality so that 20% of submissions are blurry or skewed. Detector crops then misalign on perhaps a third of those, and pipeline accuracy on that slice falls to 85%, dragging overall accuracy to roughly $0.8 \times 97 + 0.2 \times 85 = 94.6\%$ — barely better than the naive approach, though still cheaper. The fix that sensitivity analysis points to is a quality gate: if blur or skew metrics fail, request a retake or route to humans, rather than spending more tokens on an unreadable image.

### Failure modes beyond blur

Charts mislead in a specific way: VLMs read axis labels and legends plausibly but interpolate bar heights poorly, so quantitative chart questions need data-table extraction or code-based measurement, not eyeballing. Handwriting and non-Latin scripts degrade unevenly across models, and an aggregate accuracy number hides a failing language slice. Screenshots introduce stale-state risk — the model describes the UI element that usually sits in a corner rather than the one rendered. Generated images bring their own edge: text rendered inside images is frequently misspelled, and editing models drift identity across iterations. Audio-visual inputs add synchronisation errors, where the transcript belongs to a different moment than the sampled frame being described.

### Decision rules

If the smallest text that matters spans fewer than about two patches at your chosen resolution, then crop or tile before considering a larger model. If visual tokens exceed roughly 60% of total input tokens on a text-heavy task, then test whether OCR text plus a low-resolution image matches accuracy at a fraction of the cost. If a field must be auditable, then require a bounding box and verify the box actually contains the returned value on a sampled basis; grounding accuracy below 95% means the citation feature is theatre. If absent-field hallucination exceeds 1% on your golden set, then add explicit null options and absent-field test cases before launch. If per-item cost is dominated by pages or frames nobody reads, then add a retrieval or scene-detection filter and measure recall of the filter separately. If users submit phone photos, then build the golden set from phone photos — clean scans will flatter every metric you report.

### Sources

- Learning Transferable Visual Models From Natural Language Supervision (CLIP) — https://arxiv.org/abs/2103.00020
- Visual Instruction Tuning (LLaVA) — https://arxiv.org/abs/2304.08485

## Cheat sheet
- Visual tokens scale with tiles/resolution; crop before you upscale model size.
- OCR = exact text + boxes; VLM = layout + reasoning; validators = truth checks.
- Require evidence coordinates and nullable fields; route low confidence to humans.
- Render documents at 200–300 DPI; test on production-quality images, not demos.
- Video: frame sampling rate defines what can possibly be seen; align transcript.
