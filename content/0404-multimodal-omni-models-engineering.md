---
title: Multimodal/omni models engineering
group: Latest — Dec 2026 update
order: 404
---
# Multimodal/omni models engineering

> L17. Models, post-training & AI security latest (2026)

## Definition

Multimodal/omni models accept and/or produce multiple modalities — text, image, audio, video — in one model, from vision-language chat to realtime speech-to-speech. Engineering them means budgeting encoder tokens, streaming audio pipelines, modality routing and latency across perception, reasoning and generation stages.

## Intuition

A text model has one input type and one output stream. An omni model is a pipeline of senses and voices sharing a brain: images become token grids, audio becomes frame streams, speech output must begin before the full answer exists. User-perceived quality is dominated by latency and synchronisation as much as model intelligence.

## How it works / Formal theory

Vision encoders (ViT-style) patchify images into embeddings projected into LLM space; resolution controls token count quadratically. Audio encoders produce frames at fixed rates (e.g. 25–50 tokens/s after compression). Native omni models tokenise audio directly and generate audio tokens decoded by a vocoder/codec, enabling speech-to-speech without separate ASR/TTS, at the cost of harder control, evaluation and text grounding.

Realtime voice pipeline budget:

```text
response_latency = endpointing + ASR/encode + LLM TTFT + first audio chunk synthesis + network/jitter buffer
human turn-taking gap ~= 200-500 ms; >1 s feels broken
audio_tokens = duration_s x tokens_per_second; image_tokens ~ (H/patch)x(W/patch)
```

Streaming design: voice activity detection and endpointing decide when the user finished; partial ASR/transcripts start LLM prefill early; TTS streams sentence/chunk-wise; barge-in cancels generation when the user interrupts. Modality routing sends text-only traffic to cheaper text models, image questions to VLM, realtime audio to omni/speech stack, based on input type, latency SLO and cost.

## Diagram

```text
+--------------------------------------------------------------------+
| Multimodal/omni models engineering                                 |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 1. Count encoder tokens (image/audio/video) in prefill, KV and     |
| cost                                                               |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 2. Voice latency is a pipeline budget                              |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 3. Cascade = control/logging; native omni = latency/prosody        |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 4. Stream everything: partials, clause-level TTS, barge-in         |
| cancellation                                                       |
+--------------------------------------------------------------------+
```


## Worked example

Hypothetical realtime voice agent: endpointing 300 ms after speech ends, encoder/ASR finalisation 150 ms, LLM TTFT 400 ms (with partial-transcript prefill overlap saving 200 ms), first TTS chunk 180 ms, network/jitter 80 ms. Total perceived gap ≈ 1.1 s — too slow. Optimisations: speculative prefill on partials, smaller/faster model for first response with reasoning in background, streaming TTS at clause level, regional deployment cutting network RTT. Target under ~700 ms for acceptable conversation. Meanwhile a document-image question tolerates 3 s TTFT but needs high resolution: routing by modality and SLO, not one pipeline for everything.

## Comparisons & trade-offs

| Architecture | Strength | Weakness | Use when |
|---|---|---|---|
| Cascaded ASR→LLM→TTS | Modular, text control/logging, best components | Latency adds up, prosody/emotion loss | Enterprise voice, compliance, text records |
| Native speech-to-speech omni | Lowest latency, paralinguistic cues | Control/eval harder, cost | Consumer realtime conversation |
| VLM (image+text) | Document/screenshot understanding | Image tokens inflate prefill/KV | Support, extraction, accessibility |
| Modality routing to specialists | Cost/quality per task | Router complexity | Mixed production traffic |
| Video understanding | Temporal reasoning | Frame tokens explode cost | Short clips, sampled frames |

## Failure modes & traps

- Image resolution defaults producing thousands of tokens per image, destroying TTFT/cost budgets.
- Voice pipeline latency budgeted per component in isolation, missing endpointing and jitter buffers.
- No barge-in handling: agent talks over user, conversation feels broken regardless of answer quality.
- Transcript/logging gaps in native audio models breaking compliance, QA and eval.
- Video frame sampling missing the decisive moment or flooding context with near-duplicate frames.
- Accent/language/dialect performance untested; average WER hides subgroup failure.
- Prompt injection via image text/audio instructions — multimodal inputs are untrusted content too.

## Interview follow-ups

**Q1. Cascaded vs native speech-to-speech?** Model answer: cascade for control, logging, component choice and compliance; native for latency/prosody. Hybrid: native front with text-side guardrails/logging where possible.

**Q2. Latency budget for voice?** Model answer: endpointing+encode+TTFT+first-audio+network under ~700 ms target; overlap stages with partials and streaming synthesis.

**Q3. Image token cost control?** Model answer: resolution policy by task, tiling only when needed, encoder-output caching, count image tokens in capacity/pricing.

**Q4. Modality routing design?** Model answer: classify input/SLO/cost, route text→text model, image→VLM, realtime audio→speech stack; fallback paths per modality.

**Q5. Multimodal safety/eval?** Model answer: injection via image/audio text, subgroup ASR quality, hallucination grounding tests, transcript audit trails.

## Deep dive — derivations, edge cases and decision rules

Omni models unify modalities by converting each into token streams with very different rates, and serving cost is set by the sum of those rates over time. Text arrives sparsely, images become hundreds or thousands of patch tokens at once, audio becomes a steady stream of frames or codec tokens, and video multiplies image cost by frame rate. A minute of video at one sampled frame per second with 256 tokens per frame is already about 15k visual tokens before audio, so context budget and prefill compute are consumed by sampling policy choices, not by user intent. Output side symmetry matters too: speech generation adds a second autoregressive stream whose tokens must stay ahead of playback.

$$T_{\mathrm{total}}=T_{\mathrm{text}}+f_{\mathrm{img}}N_{\mathrm{patch}}+r_{\mathrm{audio}}D+r_{\mathrm{video}}D,\qquad \mathrm{RTF}=\frac{\mathrm{compute\ time}}{\mathrm{audio\ duration}}$$

Real-time factor below 1 is necessary but not sufficient for conversation; latency to first audio, jitter buffer depth and barge-in handling determine perceived quality. Architectures such as thinker-talker designs separate semantic reasoning from speech rendering so text and audio generation do not interfere, but they add a synchronisation contract between streams. Modality encoders also create a prefill profile unlike text: vision towers batch poorly across variable resolutions, audio encoders stream in chunks, and the language model cannot start until enough multimodal tokens are ready, unless partial-prefill overlap is engineered.

**Second hypothetical (distinct from the worked example).** Consider a meeting assistant ingesting one hour of video with frames sampled every 2 seconds at 196 tokens each, plus audio at 12.5 tokens per second. Visual tokens total $1800\times196=352{,}800$ and audio tokens total 45,000, far beyond a 128k context, forcing summarisation, retrieval over segments, or aggressive token merging before the language model sees anything. Sensitivity: sampling every 10 seconds cuts visual tokens to about 70,560, fitting context with room for reasoning but risking missed slide changes or gestures; merging patches 4x has a similar effect with different quality loss; processing only diarised speech segments and keyframes detected by scene change can cut input by an order of magnitude, shifting cost into preprocessing pipelines whose errors then bound answer quality.

Edge cases are cross-modal consistency failures. The model may answer from audio while ignoring contradictory on-screen text, misalign timestamps between speech and video, or hallucinate visual details at low resolution that higher resolution would refute. Streaming speech can drift from the text answer, pronounce numbers differently, or continue speaking after interruption if cancellation does not propagate to the talker and audio buffer. Privacy and consent risks expand because microphones and cameras capture bystanders, and retention policy for raw media differs from text logs. Evaluation must slice by modality combination, since strong text scores can hide weak audio reasoning, and latency must be measured as time to first meaningful audio under network jitter, not model TTFT alone.

Decision rules with thresholds:

- If multimodal tokens exceed roughly half the context budget for typical inputs, then invest in sampling, merging or segment retrieval before larger context windows.
- If conversational latency target is under about 700 ms to first audio, then stream encoders, overlap partial prefill, and keep a fast first-response path.
- If speech output is required, then test barge-in cancellation and text-audio consistency explicitly; do not treat TTS as an afterthought.
- If one modality dominates errors in sliced evaluation, then route that modality to a specialist model or higher-resolution path rather than scaling the omni model uniformly.
- If raw audio or video retention is not consented, then process transiently, store transcripts or embeddings only, and enforce that boundary in the serving layer.

### Sources

- [Qwen2.5-Omni Technical Report](https://arxiv.org/abs/2503.20215)
- [Robust Speech Recognition via Large-Scale Weak Supervision (Whisper)](https://arxiv.org/abs/2212.04356)

## Cheat sheet

- Count encoder tokens (image/audio/video) in prefill, KV and cost.
- Voice latency is a pipeline budget; endpointing and jitter count.
- Cascade = control/logging; native omni = latency/prosody.
- Stream everything: partials, clause-level TTS, barge-in cancellation.
- Route by modality and SLO to specialist models.
- Multimodal inputs are untrusted: injection and subgroup evals required.

Product metrics should be modality-specific: voice measures turn-gap latency, interruption handling and task completion per call; vision measures grounding accuracy and extraction field accuracy; video measures temporal localisation. A single blended "multimodal quality" score hides which sense is failing. Instrument each stage's latency and error rate separately so optimisation targets the actual bottleneck rather than the most visible model.


Data governance expands with each modality: voice recordings, images and video carry biometric and location metadata, consent requirements and retention rules stricter than text logs. Capture, redaction and deletion pipelines must handle raw media and derived transcripts/embeddings alike, with access controls reflecting that a voiceprint or face image is identifying in ways a text prompt may not be. Modality expansion without governance expansion is a compliance incident waiting for its trigger.


Accessibility is a genuine multimodal dividend when engineered deliberately: captions, audio description, image alt-text and voice interfaces widen who can use the product, provided quality is evaluated with the users who depend on them.
