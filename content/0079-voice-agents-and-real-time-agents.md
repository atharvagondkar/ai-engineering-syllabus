---
title: Voice agents and real-time agents
group: TRACK B — AI foundations, LLMs, RAG, agents & evals
order: 79
---
# Voice agents and real-time agents

> B6. Agents and agentic workflows [P0/L2, P1/L3]

## Definition

A voice agent conducts a spoken conversation: it captures audio, transcribes speech (ASR), reasons with an LLM that may call tools, and synthesises speech (TTS), all within conversational latency. A real-time agent generalises this to any stream where response timing is part of correctness — live translation, meeting assistance, telephony, robotics teleoperation. The defining constraint is the turn-taking budget: humans expect a reply to begin within roughly 200–500 ms of finishing speaking, and silence beyond about a second feels broken.

## Intuition

Text chat forgives latency; voice exposes it. Every stage — endpoint detection, transcription, model first token, tool calls, speech synthesis — spends from the same small budget, and the user hears the sum. Voice also adds phenomena text lacks: interruptions (barge-in), overlapping speech, background noise, accents, and the need to sound natural while saying numbers, names, and confirmations unambiguously. Designing a voice agent is mostly latency engineering plus conversation repair.

## How it works / Formal theory

Two architectures dominate. The cascaded pipeline chains ASR → LLM → TTS, each stage streaming partial results so synthesis can start on the first sentence while the model generates the rest. The speech-to-speech model consumes and emits audio directly, capturing prosody and emotion, but is harder to inspect, constrain, and connect to tools with exact values.

```text
latency_to_first_audio = endpointing + ASR_final + LLM_TTFT + TTS_first_chunk
typical budget: 300ms + 150ms + 400ms + 150ms ≈ 1000ms  (target < ~800ms)
```

Key components: voice activity detection and endpointing (deciding the user has finished — too eager cuts people off, too patient adds dead air); streaming ASR with partial hypotheses; turn management including barge-in, where user speech immediately stops TTS playback and cancels generation; tool calling with spoken fillers ("Let me check that") to mask lookup time; and telephony plumbing (WebRTC for browsers, SIP/PSTN for phone) with echo cancellation and jitter buffers.

Numbers and entities need special handling: ASR may hear "fifteen" as "fifty," account numbers need digit-by-digit confirmation, and TTS must pronounce dates, currencies, and codes correctly. Confirmation strategy is a design decision: read back high-stakes values, spell ambiguous names, and offer keypad (DTMF) fallback for sensitive digits. State must survive interruptions — if the user barges in mid-sentence, the agent should know what was actually heard, approximately, not what it intended to say.

Evaluation is also real-time-shaped: word error rate for ASR, latency percentiles (p50/p95 time-to-first-audio), interruption handling success, task completion, and containment (resolved without human) — plus recorded-call review for naturalness, which transcripts hide.

## Diagram

```text
+-----------------------------+
| User speech                 |
+-----------------------------+
               |
               v
+-----------------------------+
| Streaming ASR               |
+-----------------------------+
               |
               v
+-----------------------------+
| LLM first tokens            |
+-----------------------------+
               |
               v
+-----------------------------+
| Streaming TTS               |
+-----------------------------+
               |
               v
+-----------------------------+
| Audio out, barge-in handled |
+-----------------------------+
```

## Worked example

Hypothetical: a clinic appointment line. Cascaded pipeline measured p50 time-to-first-audio of 1,400 ms; callers repeat themselves, thinking the line dropped, which corrupts ASR input. Optimisations: endpointing threshold tuned from 700 ms to 350 ms of silence, streaming TTS starting on first clause, a smaller model for intent routing with escalation to a larger one, and a spoken filler before calendar lookups. Hypothetical result: p50 750 ms, p95 1,200 ms, repeat-utterance rate down from 18% to 6%, containment up from 41% to 58%. The remaining failures cluster on noisy mobile calls and surname spelling — addressed with confirmation prompts rather than more model.

## Comparisons & trade-offs

| Architecture | Latency | Controllability | Best for |
|---|---|---|---|
| Cascaded ASR→LLM→TTS | Sum of stages; streamable | High: transcripts, tools, filters at each stage | Support, booking, regulated calls |
| Speech-to-speech model | Lowest, natural prosody | Lower: opaque reasoning, exact values risky | Companions, translation, low-stakes chat |
| Hybrid: S2S front, tools via LLM | Low | Medium | Natural voice with real actions |
| IVR / DTMF menus | Instant, rigid | Total | Authentication, simple routing |
| Human agent | Variable | Total, expensive | Escalation, empathy-heavy cases |

## Failure modes & traps

- Endpointing errors: cutting off slow speakers or elderly callers; long silences after questions. Tune per population and allow "I'm still thinking" signals.
- Barge-in failure: agent talks over the user, or stops but forgets context. Cancel playback and generation together; track what was heard.
- ASR entity errors: names, numbers, medication names. Confirm high-stakes values; never silently act on a low-confidence digit string.
- Tool latency exposed: five seconds of silence during a lookup reads as a dropped call. Fillers, hold music, or progress updates are interface, not decoration.
- Cost and abuse: per-minute telephony plus model costs, robocall loops, and voice spoofing for authentication. Voice is not a password.
- Recording consent and disclosure: many jurisdictions require telling callers they speak to an AI and that calls are recorded. Build disclosure into the opening line.

## Interview follow-ups

**Q1. Where does voice latency actually go?** Endpointing, ASR finalisation, LLM time-to-first-token, TTS first chunk, network/telephony. Streaming every stage and starting TTS on the first clause are the main wins; quote p95, not averages.

**Q2. Cascaded pipeline or speech-to-speech?** Cascaded when transcripts, tool precision, compliance, and debuggability matter; S2S when naturalness and latency dominate and stakes are low. Hybrid is increasingly common.

**Q3. How do you handle interruptions?** Detect user speech during playback, stop TTS immediately, cancel or truncate generation, and continue from the user's new utterance while remembering what portion was heard.

**Q4. How do you confirm a phone number reliably?** Read back digit-by-digit, accept correction of a single digit, offer DTMF entry, and check ASR confidence before acting.

**Q5. What metrics define success?** Time-to-first-audio p50/p95, task completion/containment, escalation rate, ASR word error rate on your callers, and repeat-utterance rate as a latency symptom.

## Deep dive — derivations, edge cases and decision rules

Voice latency is a budget that must be summed honestly, because perceived responsiveness is set by time-to-first-audio, not total response time. For a cascaded pipeline,

$$T_{\text{first}} = T_{\text{endpoint}} + T_{\text{ASR}} + T_{\text{LLM,first}} + T_{\text{TTS,first}} + T_{\text{network}}.$$

Endpointing — deciding the caller has finished — is usually the largest single term and the only one that is a deliberate trade: waiting $w$ milliseconds of silence cuts off fewer mid-sentence pauses but adds $w$ to every turn. Human conversation tolerates gaps around 200–300 ms before they feel like hesitation; beyond roughly 800 ms callers start repeating themselves, which corrupts the very input you are processing. Streaming attacks the other terms: ASR partials let the LLM start on a near-final transcript, and clause-level TTS starts speaking before the full answer exists, so the sum becomes closer to a max of overlapping stages than a serial chain.

**Second worked example (hypothetical).** A support line measures endpointing 600 ms, ASR finalisation 250 ms, LLM first token 400 ms, TTS first audio 300 ms, network and jitter buffer 150 ms: $T_{\text{first}}=1{,}700$ ms, and 22% of callers talk over the agent's opening. Tuning endpointing to 350 ms with a smarter turn model, streaming TTS by clause (first audio at 120 ms), and routing simple intents to a small model (first token 150 ms) gives $350+250+150+120+150=1{,}020$ ms for routed turns. Sensitivity: the endpointing cut raises mid-sentence cut-offs from 1% to 4% of turns; each cut-off costs a repair exchange of about 6 seconds, so expected added call time is $0.03\times6=0.18$ s per turn against 0.25 s saved on every turn — still favourable, but only just, and it reverses for callers who pause to think, such as elderly users dictating account numbers. Segment the threshold by context: after "my number is…" wait longer.

Barge-in is the other defining mechanism. The agent must stop speaking within a few hundred milliseconds of detecting caller speech, flush its playback buffer, and — hardest — reconcile state: the caller interrupted at word twelve of a forty-word answer, so the agent's record of what was communicated must be the truncated version, not the generated one. Systems that log the full generated text produce agents that insist they already explained things the caller never heard. Echo cancellation failures create a nastier loop, where the agent hears itself, treats it as barge-in, and stutters. Tool calls during a call need spoken cover ("let me check that") plus a hard timeout, because silence during a lookup reads as a dropped line.

Edge cases: numbers, names, and addresses, where ASR errors are both likely and consequential — confirm digit-by-digit for anything that commits; background noise and speakerphone echo degrading voice-activity detection; callers switching language mid-call; and compliance recording, consent, and disclosure that the caller is speaking to an AI, which vary by jurisdiction. Decision rules: budget latency per stage and alert on p95 time-to-first-audio, not averages; prefer cascaded pipelines when you need transcript-level control, tool precision, or auditability, and speech-to-speech models when naturalness and latency dominate and you can tolerate opaque internals; design repair dialogues as first-class flows; and evaluate with real call recordings across accents and noise conditions, because lab audio flatters every stage of the budget.

### Sources
- [OpenAI API documentation](https://platform.openai.com/docs)
- [Whisper: Robust Speech Recognition via Large-Scale Weak Supervision](https://arxiv.org/abs/2212.04356)

## Cheat sheet

- Budget: reply should start within ~200–500 ms ideally; >1 s feels broken.
- Latency = endpointing + ASR + LLM TTFT + TTS first chunk; stream everything.
- Barge-in: stop playback + generation together; remember what was heard.
- Confirm names/numbers; DTMF fallback for digits; voice ≠ authentication.
- Fillers mask tool latency; silence reads as failure.
- Metrics: TTFA p95, containment, WER, escalation, repeat rate.
- Disclose AI identity and recording where required.
