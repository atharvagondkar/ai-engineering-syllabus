---
title: Speech (ASR, TTS, speaker diarisation, wake word)
group: TRACK B — AI foundations, LLMs, RAG, agents & evals
order: 25
---
# Speech (ASR, TTS, speaker diarisation, wake word)

> B2. Deep learning, NLP, vision, speech foundations [P1/L1–L2]

## Definition
ASR (automatic speech recognition) converts audio to text. TTS (text-to-speech) synthesises speech from text. Speaker diarisation segments audio by who spoke when. Wake-word detection listens continuously for a trigger phrase on-device. Adjacent: speaker verification (voice biometrics), language identification, speech enhancement/noise suppression.

## Intuition
Speech is messy: accents, code-switching, background noise, overlapping talk, far-field microphones, telephony compression (8 kHz). Systems that demo well on clean read speech degrade on real calls. Latency defines usability: conversational agents need streaming ASR partials and fast TTS first-audio, while offline transcription can use large models and diarisation passes.

## How it works / Formal theory
Modern ASR: encoder (Conformer/Transformer, Whisper-style encoder–decoder) over log-mel spectrogram frames (25 ms window, 10 ms hop); CTC or attention-decoder output; language-model rescoring for domain vocabulary. Metric word error rate:
```
WER = (substitutions + deletions + insertions) / reference words
```
Report WER by accent/language/noise segment; character error rate for languages where word boundaries are fuzzy. Streaming ASR trades accuracy for latency (chunked attention, partial hypotheses, endpointing to detect utterance end). TTS: neural vocoders (HiFi-GAN-style) or autoregressive codec models; metrics MOS (mean opinion score), intelligibility, prosody naturalness; voice cloning raises consent/deepfake controls. Diarisation: voice-activity detection → speaker embeddings (x-vectors) → clustering; metric diarisation error rate (missed speech + false alarm + speaker confusion). Wake word: tiny always-on model (≤ few MB), metric false accepts per hour vs false reject rate, on-device for privacy/power; larger model verifies after trigger.

Domain adaptation: custom vocabulary/biasing for names, product terms, alphanumeric codes; fine-tuning on in-domain accented speech; punctuation/casing restoration and inverse text normalisation ("twenty five" → "25") for downstream NLP.

## Diagram

```text
+-----------------------+
| Audio                 |
+-----------------------+
            |
            v
+- [Wake word (on-device)]
+- [ASR + diarisation]
+- [LLM / dialogue]
`- [TTS speech out]
```

## Worked example
Hypothetical: Hindi–English code-switched support calls, 8 kHz telephony. Generic ASR WER 24% overall, 31% on code-switched segments, names/numbers worst. Improvements: fine-tune on 300 hours transcribed in-domain calls (WER → 16%), vocabulary biasing for product names, number formatting post-processor. Downstream intent classification on transcripts: accuracy 82% → 89%. Streaming agent variant: partial transcripts at 300 ms, endpointing silence threshold 600 ms, TTS first audio 400 ms — total perceived response ~1.3 s. Diarisation on agent+customer channels is trivial (separate channels); conference recordings need clustering, DER 12% driven by overlap segments. Evaluation set stratified by accent, noise, and call type prevents aggregate WER from hiding failing segments.

Accessibility and inclusion are speech-system quality dimensions: performance across accents, speech impairments, elderly speakers, and noisy environments determines who can use voice channels at all. Offer non-voice fallbacks, measure segment WER, and include diverse speakers in evaluation sets by design rather than discovering exclusion after launch.

Speech data governance mirrors biometrics: voice recordings are personal data, voiceprints are biometric identifiers, and retention/consent rules apply to call recordings used for training. De-identification of transcripts does not anonymise the audio itself; treat recordings and transcripts as separate risk classes.

Barge-in handling — user interrupting TTS playback — is a defining voice-agent behaviour: detect speech during playback, stop audio promptly, and treat the interruption as the next utterance. Systems without barge-in feel broken regardless of ASR accuracy.

Evaluation sets must refresh as products, vocabulary, and user populations change; a frozen WER benchmark gradually stops representing production audio, especially after channel or device-mix shifts.

Measure end-to-end task success, not only component WER, before declaring a speech system production-ready.

Operational monitoring should track audio-quality indicators — signal-to-noise ratio, clipping, silence ratio — alongside WER proxies, because many apparent model regressions are capture-path changes in devices, codecs, or call routing.

## Comparisons & trade-offs
| Component | Metric | Latency profile | Key trade-off |
|---|---|---|---|
| Streaming ASR | WER, partial stability | 200–500 ms partials | Accuracy vs responsiveness |
| Offline ASR | WER | Batch, minutes | Model size vs throughput cost |
| TTS | MOS, intelligibility | First-audio <500 ms target | Naturalness vs latency/cost |
| Diarisation | DER | Offline mostly | Overlap handling |
| Wake word | FA/hour vs FRR | Always-on, on-device | Sensitivity vs false triggers |
| Voice biometrics | EER, FAR/FRR | Seconds | Security vs convenience, spoofing |

## Failure modes & traps
Evaluating WER only on clean speech; ignoring code-switching and accent segments; ASR errors on numbers/names corrupting downstream actions (amounts, account IDs — confirm critical fields); TTS voice cloning without consent controls enabling fraud; wake-word false accepts recording private audio (privacy incident); endpointing cutting off slow speakers; diarisation speaker labels treated as identities. Also telephony reality: 8 kHz narrowband, packet loss, echo — test on production-like audio, not studio recordings.

## Interview follow-ups
**Q1. WER interpretation?** Edit distance over reference words; can exceed 100% with insertions; segment by accent/noise/domain.
**Q2. Streaming vs offline ASR?** Streaming: chunked, partials, endpointing, latency budget. Offline: full context, larger models, diarisation, best WER.
**Q3. Improve domain ASR?** In-domain fine-tuning data, vocabulary biasing, LM rescoring, audio quality (noise suppression), post-processing normalisation.
**Q4. Wake-word design?** Tiny on-device model, FA/hour vs FRR operating point, second-stage verification, privacy by local processing.
**Q5. Voice-agent latency budget?** ASR partials + endpointing + LLM first token + TTS first audio; stream every stage, target ~1 s perceived response.

## Cheat sheet
- WER=(S+D+I)/N; report by accent/noise/code-switch segment.
- ASR stack: mel features → Conformer/Transformer → CTC/attention decode → normalisation.
- Diarisation DER; wake word FA/hour vs FRR, on-device.
- Confirm critical entities (amounts, IDs) — ASR errors concentrate there.
- Test on production audio conditions: narrowband, noise, overlap.
