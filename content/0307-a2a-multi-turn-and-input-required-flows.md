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
