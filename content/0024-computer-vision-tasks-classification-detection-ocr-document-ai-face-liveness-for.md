---
title: Computer vision tasks (classification, detection, OCR/document AI, face/liveness for KYC — with bias/privacy caveats)
group: TRACK B — AI foundations, LLMs, RAG, agents & evals
order: 24
---
# Computer vision tasks (classification, detection, OCR/document AI, face/liveness for KYC — with bias/privacy caveats)

> B2. Deep learning, NLP, vision, speech foundations [P1/L1–L2]

## Definition
Vision tasks: classification (what is in the image), object detection (what + where, bounding boxes), segmentation (pixel-level masks), OCR (text from images), document AI (layout understanding + field extraction from forms/invoices/IDs), face recognition/verification (1:1 match, 1:N identification), liveness detection (real person vs photo/video/deepfake presentation attack) for KYC onboarding.

## Intuition
Vision systems fail differently from text: lighting, angle, blur, occlusion, device quality, and demographic variation shift performance. KYC face systems add identity stakes: false accepts enable fraud, false rejects exclude legitimate users — unevenly across demographics if training data and thresholds are careless. Privacy is intrinsic: faces are biometric identifiers, regulated accordingly.

## How it works / Formal theory
Architectures: CNNs (ResNet, EfficientNet) and vision transformers (ViT) as backbones; detection heads (YOLO single-stage, Faster R-CNN two-stage) predicting boxes + classes; metric mAP@IoU thresholds (IoU = intersection/union of predicted vs true box; mAP@0.5 and COCO mAP@[0.5:0.95]). OCR pipeline: text detection → recognition (CRNN/transformer) → layout/field extraction (LayoutLM-style multimodal models combining text + position + image). Face verification: embedding model (ArcFace-style margin loss) → cosine similarity vs threshold; metrics FAR (false accept rate) and FRR (false reject rate), EER where equal; operating threshold chosen by risk: KYC typically targets FAR ≤ 0.1% or lower, accepting higher FRR handled by fallback review. Liveness: passive (texture/depth cues, rPPG) and active (challenge-response movements), evaluated against presentation-attack instruments per ISO 30107 (APCER/BPCER rates).

Bias evidence: face recognition error rates historically varied by demographic group (NIST FRVT evaluations document differentials); mitigation requires representative training/eval data, per-group FAR/FRR reporting, threshold policy review, and human fallback paths that do not become discriminatory dead ends. Privacy: biometric template protection, retention limits, consent, purpose limitation, on-device processing where feasible, regulatory compliance (GDPR special-category data, India's DPDP Act, sector KYC norms).

## Diagram

```text
+---------------------------+
| Image / document          |
+---------------------------+
              |
              v
+---------------------------+
| Detect + crop             |
+---------------------------+
              |
              v
+---------------------------+
| Classify / OCR / liveness |
+---------------------------+
              |
              v
+---------------------------+
| Confidence + bias checks  |
+---------------------------+
              |
              v
+---------------------------+
| Decision or human review  |
+---------------------------+
```

## Worked example
Hypothetical: digital KYC onboarding, 100k applicants/month. Document OCR extracts ID fields (field accuracy 97.5%, human review below confidence threshold). Selfie vs ID-photo verification at threshold targeting FAR 0.05%: FRR 3.2% overall but 5.8% for applicants over 60 (photo ageing) and 4.9% in low-light captures from budget devices. Liveness passive check blocks presentation attacks; APCER 1.1% on test attack set. Design response: capture guidance (lighting/angle feedback in real time), retry allowance, video-KYC human fallback for persistent rejects, per-segment FRR monitoring with disparity alerts. Straight-through rate 88%; fraud team tracks false-accept losses; inclusion metrics reviewed alongside fraud metrics — both are product quality.

Data governance for vision is stricter than text: training images of people require lawful basis and consent management; dataset provenance (scraped vs consented) affects both ethics and licence risk. Retention of raw KYC images vs derived templates should follow regulatory minima, with encryption and access logging. Vendor evaluation should demand demographic performance evidence on populations matching yours, not headline accuracy.

Edge versus cloud inference trades latency, privacy, and model size: on-device quality checks (blur, glare, face presence) guide capture before upload, while heavy verification runs server-side. This split improves both user experience and server cost, and reduces sensitive image transmission for obviously unusable captures.

Adversarial robustness matters for KYC: printed photos, screen replay, masks, and injected synthetic video attack different layers, so defence combines liveness, device signals, velocity checks, and manual review for high-risk cases.

## Comparisons & trade-offs
| Task | Output | Metric | Main risk |
|---|---|---|---|
| Classification | Image label | Top-1/macro-F1 | Domain shift (device/lighting) |
| Detection | Boxes + classes | mAP@IoU | Small/occluded objects |
| OCR/document AI | Text + fields | Field accuracy | Layout variety, handwriting |
| Face verification 1:1 | Match score | FAR/FRR at threshold | Demographic differentials |
| Face identification 1:N | Ranked candidates | Rank-1, FPIR/FNIR | Scale, watchlist governance |
| Liveness | Live/attack score | APCER/BPCER | Novel attack types, deepfakes |

## Failure modes & traps
Aggregate accuracy hiding demographic FRR disparities; threshold copied from vendor benchmark on different population/devices; OCR confidence ignored, corrupt fields flowing downstream; training data scraped without consent/licence; biometric templates stored reversibly or retained beyond purpose; liveness tested only against printed photos while attackers use injected video/deepfakes; no fallback path, converting model rejects into customer exclusion. Also image-quality gates absent: blurry captures scored anyway instead of prompting retake.

## Interview follow-ups
**Q1. FAR vs FRR threshold choice for KYC?** Risk-based: cap FAR for fraud, manage FRR via capture guidance/retries/human fallback; report both per segment.
**Q2. mAP meaning?** Mean average precision across classes at IoU threshold(s); COCO averages IoU 0.5–0.95, stricter localisation.
**Q3. Document AI vs plain OCR?** OCR gives text; document AI adds layout + field semantics + validation for structured extraction.
**Q4. Bias mitigation in face systems?** Representative data, per-group evaluation, threshold policy, fallback paths, ongoing disparity monitoring, vendor evidence (NIST-style).
**Q5. Liveness attack evolution?** Photos → replay video → masks → deepfake injection; defence-in-depth: device attestation, injection detection, risk signals beyond face.

## Cheat sheet
- Detection metric mAP@IoU; OCR quality = field accuracy, not character accuracy alone.
- Face verification: embedding cosine vs threshold; govern FAR, manage FRR, report per segment.
- Liveness: APCER/BPCER against evolving presentation attacks; ISO 30107 framing.
- Biometrics = sensitive data: consent, retention, template protection, purpose limits.
- Capture guidance + human fallback convert model limits into inclusion, not exclusion.
