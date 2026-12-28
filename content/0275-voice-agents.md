---
title: Voice agents
group: Latest — Dec 2026 update
order: 275
---
# Voice agents

> L6. Models, post-training & inference (2026)

## Definition
Voice agents conduct spoken conversations: automatic speech recognition (ASR) transcribes the user, a language model reasons and calls tools, text-to-speech (TTS) speaks the reply — or a realtime speech-to-speech model handles audio natively. Engineering centres on the latency budget, turn-taking, interruption (barge-in), telephony integration, and graceful recovery when recognition fails. It is the modality where a few hundred milliseconds decide whether the product feels human or broken.

## Intuition
Conversation has a rhythm: humans respond within roughly 200–500 ms of a turn ending, and silence beyond about a second feels like a dropped call. A voice agent is therefore a relay race where every handoff — endpointing, transcription, model first token, speech synthesis first audio — must be overlapped and streamed. The intelligence of the reply matters less than users think; the timing, the ability to be interrupted, and not talking over the caller matter more.

## How it works
Pipeline architecture: streaming ASR emits partial transcripts; voice activity detection and endpointing decide the user finished (silence threshold plus semantic cues); the LLM streams tokens; TTS synthesises sentence-by-sentence so audio starts before the full reply exists. Latency budget example:

```
endpointing 300ms + ASR final 100ms + LLM TTFT 400ms + TTS first audio 200ms
+ network/telephony 100ms  ~= 1.1s perceived response time (target < ~1s)
```

Speech-to-speech models collapse ASR+LLM+TTS into one audio-native model, cutting latency and preserving prosody, but historically offering weaker tool calling, harder transcript-based debugging, and less control over exact wording for compliance scripts. Barge-in: when user speech is detected during playback, stop TTS immediately, truncate the conversation history to what was actually heard, and process the interruption. Telephony adds SIP/PSTN integration, codecs (8 kHz narrowband degrades ASR), DTMF handling, call recording consent, and number provisioning via providers. Robustness features: confirmation of critical entities (amounts, dates, names spelled back), fallback to keypad or SMS link, human transfer with context summary, and handling background noise, accents and code-switching languages in ASR evaluation. Guardrails: spoken disclosures, no sensitive data read aloud without authentication, recording and retention policy.

## Diagram

```text
  voice agents:
  mic --> [VAD/endpoint] --> [streaming ASR] --> [LLM+tools]
        --> [streaming TTS] --> speaker; barge-in interrupts TTS
  budget: time_to_first_audio ~= 1s or it feels broken
  evals: WER, task success, turn-taking, latency percentiles;
  telephony adds codecs, noise, DTMF, compliance recording
```

## Worked example (hypothetical)
Hypothetical: appointment-booking voice agent for clinics, 5,000 calls/day. First version waits for full ASR, full LLM reply, then full TTS: perceived response 3.2 s, callers repeat themselves, task completion 58%. Streaming redesign: partial ASR, endpointing at 350 ms silence with semantic check, LLM streaming into sentence-level TTS, filler acknowledgement ("Let me check that") when a tool call exceeds 600 ms. Perceived response falls to 0.9 s, completion rises to 79%. Barge-in handling fixes the top complaint (agent talking over callers). Remaining failures: names misheard (add spelling confirmation), noisy environments (offer SMS fallback), and a compliance script that must be verbatim — implemented as pre-recorded/TTS-fixed text the model cannot paraphrase. Cost per completed booking is tracked against human-agent cost, not per minute alone.

Conversation design deserves equal billing with engineering: short sentences, one question at a time, explicit signposting when looking things up, and recovery phrases that acknowledge misunderstanding without blaming the caller. Test with real phone calls, background noise and varied accents from the first prototype, and record (with consent) failure calls for weekly review. Voice quality metrics should include interruption rate and repeat-request rate, which expose design flaws latency numbers hide.

## Comparisons & trade-offs
| Architecture | Latency | Control/debuggability | Tool use | Wins when |
|---|---|---|---|---|
| ASR → LLM → TTS pipeline | Higher, tunable per stage | Full transcripts, verbatim control | Strong | Compliance, complex tools, analytics |
| Speech-to-speech model | Lowest, natural prosody | Opaque, wording drift | Improving, varies | Natural conversation, low latency priority |
| Hybrid (S2S + text sidecar) | Low | Partial transcripts | Moderate | Balanced products |
| IVR + voice agent fallback | Predictable | High | Limited | Regulated, simple intents |

## Failure modes & traps
Optimising model quality while response latency makes callers hang up. Endpointing too aggressive, cutting off slow speakers; too patient, adding dead air. History containing text the user never heard because barge-in truncation was skipped, confusing later turns. Reading account numbers aloud without authentication. ASR evaluated only on clean studio audio, failing on phone codecs, accents and noise. No escape hatch to a human, trapping callers in loops. Forgetting recording consent and retention rules per jurisdiction.

## Interview follow-ups
**Q: Where does voice latency go?** A: Endpointing, ASR finalisation, LLM TTFT, TTS first audio, network; stream and overlap every stage, budget each in milliseconds.
**Q: Pipeline vs speech-to-speech?** A: Pipeline for control, transcripts, verbatim compliance and tools; S2S for latency and prosody; hybrid when both matter.
**Q: How do you handle barge-in correctly?** A: Stop playback on detected speech, truncate history to heard portion, treat interruption as new turn, measure interruption success rate.
**Q: How do you confirm critical data by voice?** A: Read back amounts/dates, spell names, use DTMF or SMS confirmation for high-stakes fields, log confirmations.
**Q: What metrics define success?** A: Task completion, perceived response latency, interruption handling, ASR word error rate by slice, transfer rate, cost per completed task.

## Deep dive — derivations, edge cases and decision rules

### Endpointing is a statistical bet

Every voice pipeline must decide, continuously, whether the caller has finished speaking. Model the decision as a threshold on trailing silence $s$: declare end-of-turn when silence exceeds $s$ and the partial transcript looks syntactically complete. Shortening $s$ cuts perceived latency one-for-one but raises the probability of interrupting a mid-sentence pause — a caller checking a calendar, spelling a name, or thinking. Lengthening $s$ feels sluggish yet rarely offends. The asymmetry matters: users forgive 300 ms of extra silence far more readily than being talked over, so the optimum sits later than a naive latency minimisation suggests. Semantic endpointing improves the bet by conditioning on content: "my appointment is on…" predicts continuation regardless of silence, while "that's all, thanks" predicts completion even with a short pause. Formally, the system estimates $P(\text{turn complete} \mid \text{silence}, \text{transcript})$ and fires when it crosses a threshold tuned against interruption rate, not against latency alone:

$$
\text{respond when } P(\text{complete} \mid s, \text{words}) > \tau, \quad \tau \approx 0.85\text{–}0.95 \text{ in practice}
$$

### Numbers: a pharmacy refill line

Take a hypothetical refill service handling 12,000 calls a month, averaging 3.5 minutes. Telephony plus ASR, LLM and TTS together cost, say, \$0.11 per minute, so a completed call costs about \$0.39 against \$2.80 for a human agent. If task completion is 72%, blended cost per resolved request is roughly $(0.72 \times 0.39 + 0.28 \times (0.39 + 2.80)) / 1 \approx \$1.17$ per call once escalations are included. Sensitivity: vary endpointing aggressiveness so perceived latency drops 250 ms but interruptions rise, pushing completion down to 66%. Cost per call becomes $0.66 \times 0.39 + 0.34 \times 3.19 \approx \$1.34$ — the "faster" system is 15% more expensive per outcome, before counting caller frustration. Reverse the variation: adding a confirmation step for the medication name lengthens calls by 20 seconds (about \$0.04) but lifts completion to 76% by catching misheard drug names early; cost per call falls to roughly \$1.08. Latency work should therefore be justified through completion and escalation rates, never through milliseconds alone.

### Edge cases the demo never shows

Callers speak from cars, kitchens and call centres with televisions behind them; a second human voice in the room can trigger barge-in and truncate the agent mid-disclosure. Elderly callers pause longer and speak more quietly, so thresholds tuned on young testers systematically interrupt them. Code-switching mid-sentence — Hindi and English in one breath — breaks language identification that locks in after the first utterance. Numbers are the highest-stakes fragility: "fifteen" and "fifty" differ by one syllable and a factor of three in a dosage. Voicemail and answering machines will happily converse with your agent for minutes unless detection hangs up early. Finally, callers who realise they are speaking to a machine sometimes perform for it, issuing joke commands that must not reach tool calls.

### Decision rules

If interruption complaints or mid-sentence cutoffs exceed about 2% of turns, then lengthen the silence threshold or add semantic endpointing before touching model quality. If a field changes money, medication or identity, then confirm it by read-back or keypad entry regardless of ASR confidence. If ASR word error rate on real telephony audio exceeds roughly 12% for any major accent slice, then fix audio handling or switch engines for that slice rather than prompting around it. If a tool call will take longer than about 700 ms, then speak a brief filler that names the action, and never let silence exceed two seconds without an update. If barge-in occurs during a legally required disclosure, then restart or resume that disclosure; a truncated consent script is not consent. If completion rate falls while latency improves after a change, then revert — the metric hierarchy puts resolved calls above response speed.

### Sources

- Robust Speech Recognition via Large-Scale Weak Supervision (Whisper) — https://arxiv.org/abs/2212.04356
- W3C WebRTC: Real-Time Communication Between Browsers — https://www.w3.org/TR/webrtc/

## Cheat sheet
- Human turn gap ~200–500 ms; perceived response target under ~1 s.
- Stream everything: partial ASR, token streaming, sentence-level TTS.
- Barge-in: stop audio, truncate history to what was heard.
- Verbatim compliance text bypasses model paraphrase.
- Evaluate ASR on telephony audio, accents, noise — not studio recordings.
