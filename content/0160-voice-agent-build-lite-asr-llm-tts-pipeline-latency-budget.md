---
title: Voice agent build-lite (ASR → LLM → TTS pipeline, latency budget)
group: TRACK C — AI Engineering (builder track)
order: 160
---
# Voice agent build-lite (ASR → LLM → TTS pipeline, latency budget)

## Definition
A voice agent is a real-time pipeline: automatic speech recognition (ASR) transcribes the caller, a language model decides the response (often with tools), and text-to-speech (TTS) speaks it, all within a latency budget tight enough to feel conversational. "Build-lite" means assembling this from streaming APIs — partial transcripts, token streaming, sentence-chunked synthesis — with turn-taking, interruption (barge-in) handling, and telephony or WebRTC transport. The engineering is dominated by latency and by the messiness of speech: accents, noise, interruptions, and silence.

## Intuition
Humans expect a reply within a few hundred milliseconds and start talking over each other the moment a pause feels like a finished turn. A text chatbot can think for five seconds behind a spinner; a voice agent that pauses two seconds sounds broken or rude. So the design goal is not total response time but time-to-first-audio, and every stage must stream rather than wait for completion.

## How it works / Formal theory
Budget the pipeline end to end. A realistic hypothetical target: endpointing (detecting the user finished) 300 ms, ASR finalisation 150 ms, LLM first token 400 ms, TTS first audio chunk 250 ms, network/transport 100 ms — roughly 1.2 s to first audio, with anything under ~800 ms feeling snappy. Streaming overlaps stages: ASR emits partials, the LLM starts on a likely-final transcript, TTS synthesises sentence by sentence as tokens arrive.

```text
time_to_first_audio ≈ endpointing + ASR_final + LLM_TTFT
                    + first_sentence_buffer + TTS_first_chunk + transport
```

Turn-taking uses voice activity detection plus semantic endpointing — "I need to change my booking to—" should not trigger a response just because of a breath. Barge-in: if the user speaks while TTS plays, stop playback immediately, truncate the assistant's recorded turn to what was actually heard, and feed the interruption into context. Tool calls during conversation need filler ("Let me check that for you") or hold music, because silence during a 3-second lookup reads as a dropped call. Numbers, dates, and names need spoken-form normalisation, and confirmation strategies for critical details: "That's B as in Bravo, correct?"

## Diagram

```text
  mic --> [VAD/endpoint] --> [ASR streaming] --> [LLM streaming]
                                                       |
  speaker <-- [TTS streaming] <-- first sentence chunk-+
  latency budget: endpoint 200ms + ASR 150 + LLM TTFT 400
                  + TTS first audio 200 + network 100  ~= 1.05s
  barge-in: user speech --> stop TTS, cancel LLM, listen again
```

## Worked example
Hypothetical: an appointment-booking voice agent. First version waited for full ASR, full LLM response, then full TTS: median time-to-first-audio 3.8 s, and 31% of callers repeated themselves or said "hello?" during pauses. Streaming version: partial ASR, sentence-chunked TTS, filler phrases during calendar lookups. Median time-to-first-audio fell to 950 ms, repeat-rate to 6%, and completed bookings rose from 71% to 84% of calls (hypothetical). Remaining failures were mostly ASR errors on names and postcodes, addressed by spelling confirmation for those fields rather than a bigger model.

## Comparisons & trade-offs
| Architecture | Latency | Control | Cost/complexity |
|---|---|---|---|
| Cascaded ASR→LLM→TTS | Higher, sum of stages | Full: tools, transcripts, guardrails | Moderate; three vendors possible |
| Speech-to-speech model | Lowest, natural prosody | Less: opaque, harder tool/audit | Simpler pipeline, vendor lock-in |
| IVR menus + DTMF | Instant | Total | Cheap, hated by users, low completion |
| Human agent | Natural | Full judgement | Most expensive per minute |

## Failure modes & traps
Endpointing cutting users off mid-sentence, or waiting so long the conversation feels underwater — tune per use case and test with real speech, not typed transcripts. ASR errors compounding: a misheard account number fed to tools and then confidently repeated back. Echo and feedback when TTS audio re-enters the microphone and the agent interrupts itself. No barge-in, forcing users to listen to long wrong answers. Hallucinated confirmations: saying "booked" before the tool call succeeded. Privacy: call recording consent, retention, and PII in transcripts. Latency regressions from a single slow stage — instrument each stage's percentiles separately, because averages hide the tail that users remember.

## Interview follow-ups
**Q: What latency target and why?** A: Time-to-first-audio under about a second; human turn gaps are ~200 ms, and beyond ~1.5 s callers assume failure. Stream every stage to overlap delays.
**Q: Cascaded vs speech-to-speech?** A: Cascaded gives transcripts, tool control, and guardrails; speech-to-speech gives prosody and latency. Regulated or tool-heavy flows favour cascaded.
**Q: How do you handle interruptions?** A: VAD-triggered playback stop, truncate assistant context to what was heard, treat the interruption as the new user turn.
**Q: Tool call takes 4 seconds. UX?** A: Immediate filler acknowledgement, periodic updates, and never claim completion before the tool confirms.
**Q: How do you evaluate?** A: Task completion, time-to-first-audio percentiles, ASR word-error rate on your callers' accents, interruption handling, and human review of sampled calls.

## Implementation notes
Choose transport early — telephony (SIP/PSTN via a provider) brings phone-number reach and per-minute costs; WebRTC suits in-app voice with better audio quality. Handle jitter, packet loss, and codec transcoding as first-class concerns; a brilliant model behind garbled audio still fails. Build a test harness with recorded and synthetic speech covering accents, background noise, interruptions, and silence, and run it on every prompt or model change. Log per-stage latency percentiles and full transcripts with consent, and review failed calls weekly — voice failure modes are audible in ways metrics flatten. Design escalation to humans with context transfer: the human should receive the transcript and collected details, not make the caller start over. Finally, mind the economics: per-minute costs stack across ASR, LLM, TTS, and telephony, so model choice and response brevity are margin decisions, not just quality ones. Short, confirmable utterances usually beat eloquent paragraphs nobody can skim.

## Cheat sheet
- Optimise time-to-first-audio; stream ASR, LLM, and TTS sentence by sentence.
- Budget: endpointing + ASR + LLM TTFT + TTS first chunk + transport ≈ ≤1 s.
- Barge-in: stop playback, truncate context to what was heard.
- Filler during tool calls; confirm critical fields by spelling.
- Instrument each stage's p50/p95; evaluate on real speech, not text.
