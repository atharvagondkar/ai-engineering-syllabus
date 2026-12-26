---
title: Debugging and logging
group: TRACK C — AI Engineering (builder track)
order: 108
---
# Debugging and logging

> C1. Software engineering foundations [P1/L3]

## Definition

Debugging is the systematic isolation of why a system misbehaves: reproduce, narrow, hypothesise, test, fix, and verify — ideally leaving a regression test behind. Logging is the instrumentation that makes debugging possible in production: structured, leveled records of what the system did, with context identifiers that connect events across services. For AI systems, debugging spans deterministic code and probabilistic behaviour, so logs must capture prompts, retrieved context, tool calls, and versions alongside conventional errors.

## Intuition

Debugging without logs is interrogating a witness with amnesia. The failures that matter happen in production, under data and timing you cannot recreate from memory. Good logging is writing the witness statement in advance: enough structured detail to reconstruct the incident, at a volume and sensitivity level you can afford to keep. The skill pair is really one loop — instrument, observe, hypothesise, verify — applied at increasing speed as tooling improves.

## How it works / Formal theory

Debugging method: reproduce reliably first (a failing test, a replayed trace, a minimal input); bisect the space — which commit, which component, which input feature triggers it; form one hypothesis at a time and design the cheapest test that could refute it; fix root cause, not symptom; add a regression test or eval case; check for sibling instances of the same bug class. Tools: interactive debugger (breakpoints, step, inspect), print/logging probes for async and distributed paths, trace replay for AI behaviour, git bisect for regressions.

Logging design: structured JSON logs with consistent fields — timestamp, level, service, trace/request id, user segment (not raw identity), event name, duration, outcome — plus AI-specific attributes: model, prompt version, tokens, cost, tool calls, retrieval hits. Levels used with discipline: DEBUG for development detail, INFO for significant events, WARNING for recoverable anomalies, ERROR for failures needing attention. Log at boundaries and decision points, not inside hot loops.

```text
log record: {ts, level, service, trace_id, event, duration_ms,
             model, prompt_version, tokens_in, tokens_out, cost, outcome, error_type}
rules: structured fields > prose | ids on everything | no secrets/PII
       sample high-volume success, keep all errors | retention matched to debugging need
```

Correlation is the multiplier: one trace id propagated through API, queue, model calls, and tools turns scattered logs into a single story. Alerting sits on top of aggregated logs/metrics — error-rate and latency alerts with links to example traces — while log volume, cardinality, and retention are cost-managed like any other resource.

## Diagram

```text
+----------------------------+
| Incident / bug             |
+----------------------------+
               |
               v
+----------------------------+
| Structured logs + trace ID |
+----------------------------+
               |
               v
+----------------------------+
| Reproduce locally          |
+----------------------------+
               |
               v
+----------------------------+
| Fix + regression test      |
+----------------------------+
               |
               v
+----------------------------+
| Monitor error rate         |
+----------------------------+
```

## Worked example

Hypothetical: intermittent 500 errors in an AI summarisation endpoint, roughly 2% of requests, no pattern in aggregate dashboards. Structured logs sliced by error type show a JSON parse failure; slicing further by input length reveals failures only above 40k characters, and trace examples show model output truncated at the token limit, producing unterminated JSON. Root cause: max_tokens too small for long inputs, no truncation handling. Fix: raise limit for long inputs, add output-repair fallback, log finish_reason explicitly, and add an integration test with a long fixture. Hypothetical error rate falls to 0.1%, and the finish_reason field later catches a second truncation bug in a different feature within minutes. The debugging took an hour because the logs could answer questions nobody had anticipated exactly.

## Comparisons & trade-offs

| Technique | Strength | Weakness | Fits |
|---|---|---|---|
| Interactive debugger | Deep state inspection | Local, single-process | Reproducible logic bugs |
| Structured logging | Production reconstruction, aggregation | Volume/cost, PII care | Distributed and AI systems |
| Trace replay | Exact AI behaviour reproduction | Needs capture infrastructure | Prompt/retrieval/tool failures |
| Print debugging | Immediate, zero setup | Unstructured, temporary | Quick local checks |
| Metrics/alerts | Fast detection | Cannot explain individual cases | Knowing something broke |
| Core dumps / profilers | Performance and crash depth | Specialist tooling | Latency, memory issues |

## Failure modes & traps

- Logging prose without fields: "error occurred!!" cannot be aggregated, sliced, or alerted on. Structured fields with ids.
- Secrets and PII in logs: prompts and payloads logged raw, spreading exposure to log infrastructure. Redact; log identifiers and hashes where possible.
- Log volume without sampling or retention policy: cost explosion, then panicked deletion of the evidence. Sample successes, keep errors, expire deliberately.
- Debugging by random changes: shotgun edits until symptoms move, root cause intact. Reproduce, hypothesise, refute.
- Fix without regression test: the same bug returns next quarter wearing a different hat.
- ERROR level for everything: alert fatigue; reserve ERROR for actionable failures, WARNING for anomalies.

## Interview follow-ups

**Q1. Walk through debugging a production AI failure.** Reproduce from trace, slice logs by version/segment/input features, bisect component and commit, hypothesise root cause, verify with cheapest test, fix, add regression/eval case.

**Q2. What makes logs useful?** Structured fields, correlation ids, boundary/decision-point placement, disciplined levels, AI attributes (model/prompt versions, tokens, tools), redaction, and retention/sampling policy.

**Q3. Debugger or logs?** Debugger for reproducible local logic; logs/traces for production, async, distributed, and probabilistic behaviour that cannot be paused.

**Q4. How do you debug a quality regression, not a crash?** Trace comparison across versions, eval-suite bisection over commits, failure clustering — same method, statistical evidence.

**Q5. How do you control log cost and privacy?** Sample high-volume success, keep errors, limit cardinality, redact PII/secrets, set retention, restrict access.

## Cheat sheet

- Method: reproduce → bisect → hypothesise → refute cheaply → fix root cause → regression test.
- Structured JSON logs: ids, levels, duration, outcome, model/prompt versions, tokens, cost.
- One trace id across services, queues, model and tool calls.
- Log boundaries and decisions; ERROR means actionable.
- Redact secrets/PII; sample successes, keep errors; retention by policy.
- Every fixed bug leaves a test or eval case behind.
