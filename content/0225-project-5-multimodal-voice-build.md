---
title: Project 5 — Multimodal/voice build
group: TRACK C — AI Engineering (builder track)
order: 225
---
# Project 5 — Multimodal/voice build

> Builder project ladder (portfolio evidence, in order)

## Definition

Project 5 is building a working multimodal or voice application — for example a voice agent that answers questions and performs actions, or a document/image assistant combining vision, extraction and chat — with real-time interaction, measured latency and quality, and safety controls. It demonstrates breadth beyond text: audio pipelines, vision grounding, streaming UX and modality-specific evaluation.

## Intuition

Text chat forgives latency and ambiguity; voice and vision do not. Users interrupt, mumble, photograph documents at angles and expect answers in about a second. Building one multimodal system end-to-end teaches where the demo-to-product gap lives: endpointing, grounding, error recovery and evaluation on messy real inputs rather than clean samples.

## How it works / Formal theory

Choose one build and do it properly:

**Option A — Voice agent:** streaming ASR → LLM with tools → streaming TTS; voice activity detection and endpointing; barge-in handling with history truncation; latency budget per stage with p50/p95 time-to-first-audio; confirmation read-backs for consequential actions; DTMF or keypad fallback for sensitive digits; AI-voice disclosure and recording consent. Evaluate WER on domain terms, task success, interruption handling, latency percentiles.

**Option B — Multimodal document/image assistant:** image/document ingestion, VLM extraction or Q&A with bounding-box grounding, OCR cross-checks, structured outputs with validation, human-review routing, per-field accuracy evaluation on varied real-world captures (angles, lighting, blur).

Common engineering requirements either way:

1. **Streaming architecture:** partial results early (transcript partials, token streaming, clause-level TTS) to hit perceived-latency targets.
2. **Error recovery UX:** clarifying questions, read-back confirmations, graceful fallback to text/human.
3. **Evaluation harness:** labelled set from realistic inputs; modality metrics (WER, field accuracy, grounding IoU) plus end-to-end task success; sliced by accent/noise/document type.
4. **Safety/privacy:** PII handling in audio/images/transcripts, retention limits, consent, guardrails on actions.
5. **Cost/latency accounting:** per-minute/per-document cost, stage-wise latency breakdown, optimisation log (speculative calls, smaller models, caching).

```
voice latency = endpoint + ASR + LLM_first_token + TTS_first_chunk + network
target: p50 time-to-first-audio ~1s; measure p95, not just mean
```

Stretch: code-switching language support, on-device wake word/VAD, image+voice combined flow (photograph a bill, discuss it by voice).

## Diagram

```text
  Project 5: multimodal voice build
  mic --> [ASR] --> [LLM + tools] --> [TTS] --> speaker
    + camera/doc image input --> [VLM] --^
  latency budget end-to-end; barge-in; WER + task-success evals;
  fallback to text when audio/confidence fails
```

## Worked example

Hypothetical voice build: an appointment-booking agent for a clinic, tested on 300 scripted-plus-improvised calls including background noise and two accents. First version: time-to-first-audio p50 1.9s (endpointing waits too long, TTS waits for full reply), task success 71%, failures from date mishearing ("fifteenth" vs "fiftieth") and talking over interruptions. Iterations: semantic endpointing, clause-level TTS streaming, speculative calendar lookup on partial transcripts, read-back confirmation for date/time, barge-in with history truncation. Result: p50 1.05s, p95 1.6s, task success 88%, WER on names/dates down from 14% to 7% with vocabulary boosting and confirmation. Cost $0.06/minute all-in. The write-up shows stage-wise latency before/after — the evidence that matters.

A further design decision is where intelligence lives during the interaction. In a voice build, a fast small model can handle turn management — detecting intent, filling slots, issuing acknowledgements — while a larger model reasons only when the task requires it, keeping conversational latency low without sacrificing capability. In a vision build, a cheap classifier can triage image quality (blur, glare, wrong document) before an expensive VLM call, prompting a retake instead of extracting garbage. Both patterns share a principle: spend heavy compute only after cheap checks confirm the input deserves it. Instrumentation should therefore log not just final outcomes but stage-level decisions — endpointing delays, triage rejections, confirmation corrections — because those logs reveal whether failures come from perception, reasoning or interaction design. A short optimisation diary recording each change, its measured effect on latency and task success, and any regression it caused turns the project from a demo into engineering evidence, and gives interviewers concrete trade-offs to discuss.

## Comparisons & trade-offs

| Choice | Benefit | Cost |
|---|---|---|
| Cascaded ASR→LLM→TTS | Control, guardrails, debuggability | Latency adds up; prosody loss |
| Speech-to-speech model | Naturalness, lower latency | Less control/auditability |
| VLM-only document handling | Layout awareness | Hallucination; cost per page |
| OCR+VLM cross-check | Catches invented values | Two pipelines to run |
| Cloud APIs | Fast to build, quality | Per-minute/page cost, data egress |
| On-device components | Privacy, offline, latency | Quality ceiling, device variance |

## Failure modes & traps

- **Clean-sample evaluation:** studio audio/flatbed scans in tests, street noise/phone photos in production.
- **No barge-in:** agent talks over users; history includes unheard text.
- **Unconfirmed critical slots:** dates, amounts, names acted on without read-back.
- **Latency measured as mean only:** p95 stalls destroy conversational feel.
- **PII in recordings/images retained indefinitely** without consent/retention policy.
- **Undisclosed synthetic voice** or cloned likeness without consent.

## Interview follow-ups

1. **How did you hit your latency target?** Stage-wise budget, streaming everywhere, semantic endpointing, speculative tool calls, clause-level TTS — with p50/p95 measurements.
2. **How did you evaluate quality?** Modality metrics (WER/field accuracy) sliced by conditions, plus end-to-end task success on realistic inputs.
3. **How do interruptions work?** Continuous VAD, immediate playback stop, history truncation to heard portion, interruption as new turn.
4. **Cascaded vs speech-to-speech — why your choice?** Control/guardrails/auditability vs naturalness/latency, justified for the use case.
5. **Safety/privacy controls?** Disclosure, consent, PII retention limits, confirmation for consequential actions, sensitive-digit handling.

## Deep dive — derivations, edge cases and decision rules

### Latency budgets and error propagation across modalities

A voice turn is a pipeline of delays that mostly add: endpointing wait, recognition finalisation, model time-to-first-token, tool calls, speech synthesis first chunk, and network transit. Perceived responsiveness is governed by the sum, but each stage trades latency against accuracy differently. Endpointing is the clearest example: waiting longer after speech ends reduces premature cut-offs but adds dead air to every turn; semantic endpointing — predicting whether the utterance is complete from its content — shifts that trade-off rather than merely sliding along it. Errors propagate multiplicatively in effect if not in form. If recognition corrupts a critical slot (a date, an amount, a name) with probability $e$, and the dialogue fails to detect it, task success is capped near $1 - e$ regardless of model quality; read-back confirmation converts that cap into a much smaller residual, at the cost of one extra turn. Word error rate is therefore the wrong headline metric: errors on filler words are harmless, errors on slots are fatal, and slot error rate weighted by consequence is the quantity to optimise. The same logic governs vision builds, where field-level accuracy on amounts and identifiers matters more than generic caption quality, and grounding — showing which region produced a value — lets users and validators check the extraction. A compact budget keeps design honest:

$$
T_{turn} = T_{endpoint} + T_{ASR} + T_{LLM} + T_{tools} + T_{TTS} + T_{network} \le T_{target}
$$

Every feature proposal should state which term it grows and what it buys.

### A second scenario: photographing utility bills

Imagine a hypothetical assistant that reads photographed utility bills and answers questions about charges. On 600 real phone photos — varied angles, glare, crumpled paper — a VLM alone extracts the total amount due correctly 93.8% of the time. Adding an OCR cross-check that flags disagreement between OCR text and VLM output routes 11% of bills to a confirmation prompt showing the cropped amount region; confirmed totals reach 99.1% correctness, while unflagged bills are 99.6% correct. Sensitivity: if photo quality degrades in a new user segment and flag rate rises to 26%, confirmation friction grows but correctness holds near 98.7%, because the cross-check catches what the VLM misses; removing the cross-check to save 0.4 seconds per bill would drop correctness back toward 94% on that segment, an unacceptable trade when users pay the extracted amount. Cost is \$0.018 per bill with the VLM plus negligible OCR, versus \$0.006 for OCR alone at 89% correctness — the expensive component earns its place only in combination with verification.

### Edge cases in real interaction

Barge-in handling must truncate conversation history to what the user actually heard, or the model believes it said things that were interrupted. Accent, dialect, and code-switching slices often lag headline WER by double digits; evaluating only on standard accents ships a product that fails the users who most need voice access. Background speakers and television audio create false turns. Sensitive digits spoken aloud leak to bystanders; keypad entry or masked confirmation is a safety feature. Images carry metadata — location, timestamps — that must be stripped before storage. Synthetic voice disclosure and recording consent are legal requirements in many jurisdictions, not courtesy. Accessibility cuts both ways: voice helps some users and excludes others, so a text path must remain first-class.

### Decision rules

- If p95 time-to-first-audio exceeds roughly 1.8 seconds, then profile stage by stage and stream earlier; do not average away the tail.
- If a slot is consequential (money, dates, identity), then confirm it by read-back or visual crop regardless of recognition confidence.
- If any accent, noise, or document-quality slice lags the headline metric by over about 8 points, then fix that slice before adding features.
- If two independent extraction paths disagree, then route to confirmation rather than silently choosing one.
- If recordings or images contain personal data, then set retention limits, strip metadata, and obtain consent before launch, not after.

### Sources

- Radford et al., Robust Speech Recognition via Large-Scale Weak Supervision (Whisper): https://arxiv.org/abs/2212.04356
- W3C, Web Speech API specification: https://www.w3.org/TR/speech-api/

## Cheat sheet

- Pick voice or vision; build streaming, error recovery and eval properly.
- Latency budget per stage; report p50/p95 time-to-first-audio.
- Evaluate on messy real inputs, sliced by accent/noise/document type.
- Confirm critical slots; support barge-in; disclose AI voice.
- Report cost per minute/document with optimisation log.
