---
title: Data flywheels
group: Latest — Dec 2026 update
order: 265
---
# Data flywheels

> L5. Evals, observability & LLMOps (2026)

## Definition

A data flywheel is a designed loop where production usage generates data — feedback, corrections, outcomes, traces — that improves the system through better eval sets, prompts, retrieval corpora, or fine-tuning, which improves quality, which attracts more usage and better data. The engineering content is the capture, curation, and quality gating of that data; a flywheel is not automatic, and an ungated one amplifies errors as efficiently as it amplifies signal.

## Intuition

Every user correction is a labelled example you did not have to pay annotators for; every failed task is an eval case with real distribution. Products that instrument capture — thumbs, edits, accept/reject, escalation outcomes, explicit corrections — compound an asset competitors cannot copy: data from their own distribution. Products that do not, re-derive the same lessons from complaints quarterly. The catch: production data is biased (happy users rarely report, power users dominate), noisy, and privacy-sensitive, so curation decides whether the wheel spins up or poisons itself.

## How it works / Formal theory

Capture points: explicit feedback (ratings, corrections, chosen-vs-rejected pairs), implicit signals (accept without edit, edit distance, retry/regenerate, escalation, abandonment), outcome data (task verified complete, ticket resolved, purchase), and full traces for failure reconstruction. Curation pipeline: consent/privacy filtering and PII redaction, deduplication, quality scoring, de-biasing (stratified sampling across user segments and task types), and routing to destinations — eval sets first (cheapest, safest value), then prompt/retrieval improvements, then fine-tuning datasets (SFT from corrected outputs, preference pairs for DPO-style training).

```
loop: usage -> capture (feedback, edits, outcomes, traces)
      -> curate (redact, dedupe, score, stratify)
      -> improve (eval cases -> prompt/retrieval fixes -> fine-tune)
      -> measure (eval gates, online metrics) -> ship -> usage
quality gates: human audit sample, contamination checks vs eval holdouts,
               distribution monitoring (segment mix, label balance)
```

Synthetic data augments the wheel: generate variations of rare/hard cases, distil frontier-model outputs into training data for smaller models, simulate users for agent tasks. Gates matter more, not less: synthetic data inherits generator biases and can collapse diversity (model collapse when training recursively on own outputs without fresh real data). Mix ratios, deduplication against eval sets, and human spot-audits keep synthetic additions honest.

Feedback-loop pathologies: the system only sees data from its own current behaviour (selection bias — recommendations never shown never get clicked), popularity amplification, and adversarial manipulation (coordinated feedback poisoning). Countermeasures: exploration traffic, stratified analysis, abuse detection on feedback, and keeping eval holdouts untouched by training data.

## Diagram

```text
  data flywheel:
  users --> usage + corrections + outcomes
        ^              |
        |              v
  better product <-- [curated data] --> [evals + training]
  moat only if: data is proprietary, labelled by use, and the
  loop actually ships improvements users can feel
```

## Worked example

Hypothetical: email-drafting copilot. Capture: accept-as-is rate, edit distance on accepted drafts, explicit corrections, regenerate clicks. Weekly curation: 40k drafts → redact → stratify by user segment and email type → 600 cases to eval set refresh (failures oversampled), 8k edited drafts become SFT pairs (prompt → user-final text), regenerate-then-accept sequences become preference pairs. Quarterly fine-tune of a small model on curated data, gated by eval suite plus shadow comparison. Results over two quarters: accept-as-is 54% → 71%, edit distance down 38%, inference cost down 60% via the small model, eval set now dominated by real failure modes instead of imagined ones. Audit sample each cycle checks curation quality; a segment-mix monitor catches enterprise users dominating training data and reweights.

## Comparisons & trade-offs

| Data source | Signal quality | Volume | Risk |
|---|---|---|---|
| Explicit corrections | Highest | Low | Bias toward vocal users |
| Edit/accept behaviour | High | High | Ambiguous intent |
| Outcome verification | Highest where available | Task-dependent | Instrumentation effort |
| Thumbs/ratings | Coarse | Medium | Gaming, negativity bias |
| Implicit (retry, abandon) | Noisy | High | Misread causes |
| Synthetic generation | Controllable coverage | Unlimited | Bias inheritance, collapse |
| Human annotation | Controlled | Expensive | Distribution mismatch |

## Failure modes & traps

- Training on uncurated production data: PII leakage, error amplification, segment bias baked in.
- Eval contamination: flywheel data leaking into eval sets, scores inflate while quality stagnates. Separate holdouts with access control.
- Selection bias blindness: learning only from shown outputs and vocal users; exploration and stratification required.
- Synthetic-only scaling: recursive training on model outputs degrades diversity and tail performance.
- Feedback poisoning: coordinated manipulation steering training data; abuse detection and audit samples.
- Capture without consent/privacy design: the flywheel becomes a compliance liability. Redaction, retention, purpose limitation from day one.

## Interview follow-ups

**Q1. Where does flywheel data go first?** Eval sets — safest, fastest value. Then prompt/retrieval fixes, then fine-tuning data once curation and gating are proven.

**Q2. How do you curate production feedback?** Consent/privacy filtering, PII redaction, deduplication, quality scoring, stratified sampling across segments, human audit samples, contamination checks vs eval holdouts.

**Q3. Selection bias in flywheel data — handling?** Exploration traffic, stratified analysis and reweighting, explicit correction capture, and monitoring segment mix over time.

**Q4. Synthetic data role and risks?** Coverage of rare cases and distillation; risks are bias inheritance and model collapse without fresh real data. Gate with audits and mix ratios.

**Q5. How do you know the flywheel works?** Quality metrics trend (accept rate, edit distance, task success), eval gains on untouched holdouts, and unit-cost improvement — not data volume collected.

## Cheat sheet

- Capture: corrections, edits, outcomes, traces — instrumented from day one, consent-aware.
- Curate before use: redact, dedupe, score, stratify, audit; eval holdouts stay clean.
- Destinations in order: eval sets → prompt/retrieval → fine-tuning/preference data.
- Guard selection bias, poisoning, synthetic collapse with exploration and gates.
- Measure quality and unit cost trends, not gigabytes collected.
