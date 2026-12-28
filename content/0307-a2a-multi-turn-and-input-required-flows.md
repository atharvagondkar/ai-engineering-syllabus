---
title: A2A multi-turn and input-required flows
group: Latest — Dec 2026 update
order: 307
---
# A2A multi-turn and input-required flows

## Definition

In A2A, a task is not required to finish in one exchange. When the remote agent needs clarification or missing information, it moves the task to `TASK_STATE_INPUT_REQUIRED` and returns a question; the client later sends a follow-up message carrying the same taskId, and the agent resumes where it paused. Multi-turn flow is therefore task-scoped statefulness over a stateless transport: each HTTP request is independent, but the task object — its history, artifacts and state — persists server-side until a terminal state.

## Intuition

It is the difference between a vending machine and a good travel agent. The vending machine either dispenses or fails. The travel agent says "I can book this, but window or aisle?" and picks up the same booking when you answer tomorrow. Input-required turns an underspecified request from an error into a designed pause. The engineering consequence is that you are now storing resumable work: questions, partial results, deadlines and the identity allowed to resume them.

## How it works / Formal theory

The client sends an initial message; the server creates a task with a taskId and contextId. If information is missing, the server sets state to input-required and includes the question as a message or artifact. The client (or its user) answers with a follow-up `SendMessage` referencing the same taskId; in A2A v1.0 requests also carry the `A2A-Version` header so both sides agree on semantics. The server appends the answer to task history and continues execution, possibly pausing again.

Design decisions that matter: one question per pause or a batch? A single focused question ("which account?") gets answered; a form of nine fields gets abandoned. Each pause needs a TTL — a task waiting 30 days for an answer should expire into a defined terminal state, releasing locks and reservations. Resumption must be authorised: only the original caller (or its tenant) may answer, otherwise anyone who learns a taskId can steer someone else's task. Idempotency keys on follow-ups prevent a retried answer from being applied twice.

```text
states: submitted -> working -> input-required -> working -> completed
                              \-> auth-required -> working
                              \-> failed | canceled | rejected
resume(taskId, answer) valid iff state == input-required
   AND caller == task.owner AND now < task.expires_at
   AND idempotency_key not seen before
```

Clarification UX is part of the protocol design: surface the question verbatim with its options, show what has already been done, and let the user cancel instead of answering. A paused task that looks like a hung spinner trains users to abandon and restart, duplicating work.

## Diagram

```text
+--------------------------------------------------------------------+
| A2A multi-turn and input-required flows                            |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 1. Pause, do not fail: TASK_STATE_INPUT_REQUIRED + follow-up on    |
| same taskId                                                        |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 2. Persist task state server-side                                  |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 3. Every pause: specific question, owner-only resume, idempotency  |
| key, TTL                                                           |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 4. Cap clarification rounds; expire into a defined terminal state  |
+--------------------------------------------------------------------+
```


## Worked example

Hypothetical: a user asks an expenses agent to "file last week's travel claim." The agent finds three trips and pauses: "Which trip — Pune (Mon), Bengaluru (Wed), or both?" The client renders the question with buttons. The user answers two hours later from their phone; the follow-up carries the same taskId, the agent resumes with its earlier receipt extraction intact, and files the claim. Total model calls: the extraction was not repeated, saving a hypothetical 40% of tokens versus restarting. If no answer arrives in 72 hours, the task expires, the draft claim is discarded, and the user gets a clear "expired, ask again" state rather than a silent zombie task.

## Comparisons & trade-offs

| Approach | User experience | State burden | Failure behaviour |
| --- | --- | --- | --- |
| Input-required pause/resume | One targeted question, work preserved | Server stores task + history | Expires cleanly after TTL |
| Fail and restart | Repeat everything | None | Duplicate side effects on retry |
| Guess the missing value | Fast, sometimes wrong | None | Silent wrong actions |
| Long-lived open connection | Feels live | Connection held for hours | Drops lose the task |
| Batch form up front | Friction before any value | Form state only | Abandonment, stale answers |

## Failure modes & traps

- **Question storms:** pausing for every minor ambiguity; cap clarification rounds (for example 3) and then escalate or return a partial result.
- **No TTL:** paused tasks accumulate, hold reservations and leak storage; expiry is a feature.
- **Unauthorised resume:** accepting follow-ups from any caller who knows the taskId.
- **Re-asking answered questions:** resumption that ignores history destroys trust instantly; test resume-after-delay explicitly.
- **Blocking threads:** holding a worker or connection open while waiting for a human instead of persisting state and releasing resources.
- **Ambiguous questions:** "please provide more info" instead of a specific, answerable question with options.

## Interview follow-ups

**Q1. How is input-required different from auth-required?** Input-required needs information to continue the work; auth-required needs a credential or consent. Both pause and resume on the same taskId, but they route to different UX and security handling.

**Q2. Where does task state live?** Server-side, persisted (database or durable store), keyed by taskId with owner, state, history and expiry — never only in process memory, or a deploy kills every paused task.

**Q3. How do you stop clarification loops?** Round budget, progress check (did the answer change anything?), and a fallback: proceed with a stated assumption, return partial results, or hand to a human.

**Q4. What if the answer contradicts earlier input?** Treat the latest answer as authoritative for that field, record both in history, and re-validate downstream steps that depended on the old value.

**Q5. How do you test multi-turn flows?** Scripted pause → delay → resume, resume by wrong caller (must fail), duplicate follow-up (idempotent), and expiry after TTL.

## Deep dive — derivations, edge cases and decision rules

### Clarification as value of information

Pausing to ask is justified when the expected cost of acting on a guess exceeds the cost of the round trip. If the agent's belief over interpretations has top probability $p$, acting now errs with probability $1-p$ at cost $L$; asking costs one turn — user attention, latency, abandonment risk $a$ — and resolves the ambiguity with probability $r$. Ask when

$$(1-p)L \;>\; \text{turn cost} + a \cdot V,$$

where $V$ is the value of completing the task at all. This framing explains why the same ambiguity deserves a question for a payment ("which account?") and a silent default for a summary ("brief or detailed?"): $L$ differs by orders of magnitude while turn cost is similar. It also disciplines question design. A question whose answers barely change the action has low information value however uncertain the agent feels; a question that splits the interpretation space into action-distinct branches is valuable even at moderate uncertainty. Batching questions trades turn count against answer quality: each additional field in a single pause raises abandonment and partial-answer rates, so expected rounds is not simply minimised by asking everything at once. If each pause independently risks abandonment $a = 0.08$, a flow needing three sequential pauses completes with probability $(1-a)^3 \approx 78\%$, while one batched pause with abandonment $0.15$ completes 85% of the time but may collect noisier answers — the optimum depends on which effect your users exhibit, and it is measurable.

### A second quantified example (hypothetical)

Hypothetical: a travel-booking agent pauses on 30% of 5,000 daily tasks to ask about dates, airports, or fare class; median answer time is 40 minutes, but 10% of answers take over a day. Parked inventory averages $5{,}000 \times 0.30 \times (0.9 \times 0.7\text{h} + 0.1 \times 30\text{h}) / 24 \approx 227$ tasks at any moment — trivial storage, but the day-plus tail holds fare quotes that expire after 6 hours, so those resumes must re-price and sometimes re-ask. Sensitivity check: if a redesign asks one batched question instead of up to three sequential ones, pauses per task fall from 0.42 to 0.30 and abandonment per pause rises from 6% to 9%; completion rises from roughly $(0.94)^{0.42}$-adjusted levels to a net gain of about 2 percentage points, but wrong-answer rates on the third field climb from 3% to 11%, shifting cost into rework. If instead the agent guesses when $p > 0.85$ and states its assumption, pauses drop by a third with error cost concentrated in cheap-to-fix fields — the better lever when $L$ is small.

### Failure modes in paused conversations

Clarification loops are the visible failure: the agent asks, the answer does not reduce uncertainty (the user replies "the usual one"), and it asks again, burning the round budget. Progress checks — did this answer change any field the plan depends on? — detect loops that round counts alone miss. Stale-context resumes are subtler: the world changed during the pause (prices, availability, the user's own earlier instruction superseded in another channel), and resuming the frozen plan produces a correct execution of an obsolete intent; revalidation of volatile fields on resume is the fix. Duplicate follow-ups from retried clients can apply an answer twice — booking two seats for one confirmation — unless idempotency keys make resume exactly-once.

### Decision rules

- If $(1-p)L$ is below the measured cost of a turn, then act on the best interpretation and state the assumption in the artifact.
- If a pause is needed, then ask the single question whose answers lead to different actions; defer questions whose answers do not change the next step.
- If two consecutive answers change no plan-relevant field, then stop asking: proceed with a stated assumption, return partial results, or hand to a human.
- If the pause can outlive the validity of quotes, locks, or permissions it holds, then revalidate those on resume and set TTL no longer than their validity.

### Sources

- [A2A Protocol specification](https://a2a-protocol.org/dev/specification/)
- [A2A project repository](https://github.com/a2aproject/A2A)

## Cheat sheet

- Pause, do not fail: `TASK_STATE_INPUT_REQUIRED` + follow-up on same taskId.
- Persist task state server-side; release workers while waiting.
- Every pause: specific question, owner-only resume, idempotency key, TTL.
- Cap clarification rounds; expire into a defined terminal state.
- v1.0: resumable via `SendMessage`, `A2A-Version` header required.

## Primary sources & fact-check

- [A2A Protocol specification (v1.0.0; `spec/a2a.proto` is the normative data model)](https://a2a-protocol.org/dev/specification/)
- [A2A Protocol — Agent Discovery / Agent Card](https://a2a-protocol.org/latest/topics/agent-discovery/)

*Checked 2026-12-26 against the primary source(s) above; vendor/protocol names, defaults and deprecations change — re-verify before relying on them in a design or interview answer.*
