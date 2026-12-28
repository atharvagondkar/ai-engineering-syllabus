---
title: Speech: ASR, TTS and real-time voice agents
group: TRACK C — AI Engineering (builder track)
order: 204
---
# Speech: ASR, TTS and real-time voice agents

> C11. Multimodal and voice engineering [P1/L2, build-lite L3]

## Definition

Speech engineering covers automatic speech recognition (ASR, speech-to-text), text-to-speech (TTS, synthesis), and real-time voice agents that combine them with an LLM in a conversational loop. Two architectures dominate: cascaded pipelines (ASR → LLM → TTS, each streaming) and speech-to-speech models that process audio natively. The defining constraints are latency, turn-taking, interruption handling and robustness to real-world audio.

## Intuition

Text chat tolerates a two-second pause; conversation does not — humans respond within roughly 200–500ms of a turn ending, and silence reads as confusion or a dropped call. A voice agent is therefore a latency budget with a brain attached: every stage (endpointing, transcription, reasoning, synthesis, network) spends from the same few hundred milliseconds, and the user can interrupt at any moment, so the system must listen while it speaks.

## How it works / Formal theory

Pipeline components: voice activity detection (VAD) segments speech; endpointing decides the user finished (silence threshold, semantic completeness); streaming ASR emits partial transcripts; the LLM generates a response, ideally streaming tokens; streaming TTS starts speaking after the first clause, not the full reply. Barge-in: if the user speaks during playback, stop TTS immediately, truncate the conversation history to what was actually heard, and process the interruption.

Latency budget (hypothetical targets): VAD/endpointing 200–400ms, ASR finalisation 100–300ms, LLM first token 300–800ms, TTS first audio 100–300ms, network/jitter buffer 50–150ms. Total time-to-first-audio of ~800ms–1.2s feels responsive; beyond ~1.5s users repeat themselves. Techniques: speculative generation on partial transcripts, small fast models for turn management, filler/backchannel handling ("mm-hmm", "let me check"), pre-synthesised common phrases.

Quality metrics: ASR word error rate (WER) overall and on domain vocabulary (names, account numbers — digit strings need special handling), TTS naturalness (MOS-style human ratings) and intelligibility, end-to-end task success, interruption handling accuracy, and latency percentiles (p50/p95 time-to-first-audio). Robustness: accents, code-switching (e.g. Hindi-English), background noise, telephony audio (8kHz, codecs), echo cancellation. Safety/compliance: call recording consent, PII in transcripts, voice-cloning consent and disclosure that the agent is AI, DTMF fallback for sensitive digits instead of speaking card numbers.

```
WER = (substitutions + deletions + insertions) / reference_words
time_to_first_audio = endpoint + ASR + LLM_first_token + TTS_first_chunk + network
```

## Diagram

```text
  mic --> [VAD] --> [streaming ASR] --> [LLM] --> [streaming TTS]
                                                        |
  speaker <---------------------------------------------+
  WER = (substitutions + deletions + insertions) / reference words
  time_to_first_audio = endpoint + ASR + LLM TTFT + TTS chunk + net
  barge-in + turn-taking decide whether it feels like conversation
```

## Worked example

Hypothetical: a banking voice agent handles balance queries and card blocking over the phone. Cascaded design: streaming ASR with domain vocabulary boosting, LLM with tool access to account APIs (scoped per authenticated caller), streaming TTS with a disclosed synthetic voice. Latency measured: endpointing 300ms, ASR 200ms, LLM first token 450ms, TTS first audio 180ms, network 100ms → ~1.23s to first audio at p50. Speculative tool calls on partial transcripts ("block my card…" triggers card lookup before the sentence ends) and a pre-synthesised acknowledgement ("One moment, checking that for you") cut perceived latency. Card blocking requires step-up verification and explicit confirmation read-back; digits are collected via DTMF. In pilot, task success is 87%, WER on account-related terms 6%, and barge-in works in 96% of interruptions.

Deployment channel shapes design as much as model choice. Telephony brings 8kHz audio, DTMF, call recording rules and users who cannot see a screen — confirmations must be spoken, options enumerated, silence handled explicitly. In-app voice allows visual fallbacks: showing the transcript, tappable corrections and structured cards alongside speech. Designing for the channel, including graceful degradation when audio quality collapses, separates a voice product from a voice demo. Accessibility is a further dividend when done well: voice interfaces serve users for whom typing or reading is difficult, provided error recovery does not punish them.

## Comparisons & trade-offs

| Architecture | Strength | Weakness |
|---|---|---|
| Cascaded ASR→LLM→TTS | Modular, debuggable, text guardrails, any LLM | Latency adds up; prosody/emotion lost |
| Speech-to-speech model | Natural prosody, lower latency, emotion | Harder guardrails/audit; cost; less control |
| Small on-device ASR/TTS | Privacy, offline, zero marginal cost | Quality ceiling, device constraints |
| Human agent | Judgement, empathy, accountability | Cost, scale, wait times |
| IVR/DTMF menus | Deterministic, compliant | Poor UX, limited tasks |

## Failure modes & traps

- **Endpointing errors:** cutting users off mid-thought or waiting through long silences; tune with semantic endpointing, not silence alone.
- **Error compounding:** ASR mishears a name/number, LLM reasons confidently on the wrong entity; confirm critical slots by read-back.
- **Talking over interruptions:** no barge-in, or history includes unheard text, confusing later turns.
- **Telephony reality:** models tuned on clean 16kHz audio degrade on 8kHz phone codecs and noisy streets; test on real channels.
- **Speaking secrets aloud:** balances/card digits in shared spaces; offer DTMF and masked confirmations.
- **Undisclosed synthetic voice / cloned likeness:** consent and disclosure failures create legal and trust risk.

## Interview follow-ups

1. **Cascaded vs speech-to-speech?** Cascaded for control, guardrails, auditability and model choice; speech-to-speech for naturalness/latency when those outweigh control.
2. **How do you hit sub-second response?** Streaming everything, clause-level TTS, speculative generation/tool calls, fast turn-management model, filler phrases, latency budget per stage with p95 tracking.
3. **How do you handle interruptions?** Continuous VAD during playback, immediate TTS stop, truncate history to heard portion, treat interruption as new turn.
4. **How do you evaluate ASR for your domain?** WER on representative calls, sliced by accent/noise/channel, plus slot-level accuracy for names/numbers that drive actions.
5. **Safety controls specific to voice?** AI disclosure, recording consent, DTMF for sensitive digits, read-back confirmation for irreversible actions, transcript PII handling.

## Deep dive — derivations, edge cases and decision rules

A voice turn is a race between two clocks: the user's expectation of a reply, shaped by human conversation gaps of a few hundred milliseconds, and a pipeline whose stages each add delay. Endpointing is the hidden tax — waiting for silence to confirm the user finished costs the full silence threshold on every turn, so semantic endpointing that predicts completion from partial transcript meaning buys back hundreds of milliseconds. Streaming changes the arithmetic from a sum of stage totals to a sum of stage first-output latencies: ASR emits partials while the user still speaks, the LLM can begin on a stable prefix, and TTS speaks the first clause while later clauses generate. What the user perceives is time-to-first-audio, $T = t_{\text{endpoint}} + t_{\text{ASR-final}} + t_{\text{LLM-first-token}} + t_{\text{TTS-first-chunk}} + t_{\text{network}}$, but what determines conversational quality also includes variance: a system averaging 900ms with a p95 of 2.4 seconds feels broken, because unpredictable pauses read as failure. Barge-in adds a state-consistency requirement — the dialogue history must record only the prefix of the agent's utterance the user actually heard, estimated from playback position at interruption.

$$
T_{\text{first-audio}} = t_{\text{endpoint}} + t_{\text{ASR}} + t_{\text{LLM}} + t_{\text{TTS}} + t_{\text{net}}, \qquad \text{WER} = \frac{S + D + I}{N}
$$

Consider a hypothetical utility-company voice agent handling outage reports. Measured stage latencies at p50: endpointing 350ms, ASR finalisation 180ms, LLM first token 520ms, TTS first chunk 160ms, network 90ms — total $1{,}300$ms, noticeably sluggish. Two changes: semantic endpointing cuts the silence wait to 180ms on clearly complete utterances, and speculative LLM generation on partial transcripts hides 300ms of model latency when the final transcript matches the speculation, which happens in $78\%$ of turns. Expected time-to-first-audio falls to roughly $1{,}300 - 170 - 0.78 \times 300 \approx 900$ms. Sensitivity check: during a storm, callers speak over background noise and partial transcripts churn, so speculation hit rate drops to $45\%$ and ASR finalisation stretches to 320ms; expected latency climbs back near $1{,}150$ms exactly when call volume spikes. Designing to the calm-weather average therefore fails at peak need — budgets should be set at p95 under degraded audio, with graceful fillers when the budget is blown.

Real audio supplies the edge cases. Echo from speakerphone playback makes the agent hear itself and barge in on its own voice unless echo cancellation is tuned. Names, addresses and account numbers concentrate ASR errors where consequences live; overall WER can look fine while slot accuracy is unacceptable. Code-switching speakers defeat language identification that commits to one language per call. Long numbers spoken digit-by-digit collide with endpointing, which hears pauses as turn endings. TTS mispronounces the very names ASR struggled with, undermining trust in confirmation read-backs. Silence itself is ambiguous — thinking, confusion, a muted phone, a dropped line — and each interpretation wants a different response, from patient waiting to a reprompt to a callback offer.

Set channel-aware rules. If p95 time-to-first-audio exceeds about 1.5 seconds on telephony traffic, then add fillers, speculation or a faster turn model before adding features. If a slot drives an irreversible action, then confirm it by read-back or keypad entry regardless of ASR confidence. If the user interrupts, then stop playback within roughly 200ms and truncate history to the heard prefix. If WER on domain terms exceeds twice the overall WER, then invest in vocabulary boosting and slot-specific grammars rather than a bigger general model. If audio quality metrics collapse mid-call, then offer a channel switch — SMS link, callback, human — instead of forcing repeated failed turns.

Recording consent, retention limits and transcript redaction deserve the same latency-style budgeting: decide them per channel before launch, since retrofitting compliance onto stored call audio is far harder than collecting it correctly.

### Sources

- [Radford et al., Robust Speech Recognition via Large-Scale Weak Supervision (Whisper)](https://arxiv.org/abs/2212.04356)
- [Ren et al., FastSpeech 2: Fast and High-Quality End-to-End Text to Speech](https://arxiv.org/abs/2006.04558)

## Cheat sheet

- Latency budget: endpoint + ASR + LLM first token + TTS first chunk + network; target ~1s to first audio.
- Stream every stage; speak clause-by-clause; support barge-in with history truncation.
- Metrics: WER (domain-sliced), task success, p50/p95 latency, interruption accuracy.
- Confirm critical slots; DTMF for secrets; disclose AI voice; consent for recording/cloning.
- Test on telephony audio, accents, noise and code-switching — not studio samples.
