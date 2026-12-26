---
title: Failure debugging with traces
group: TRACK C — AI Engineering (builder track)
order: 151
---
# Failure debugging with traces

> C5. Production RAG engineering [P1/L3]

## Definition
Failure debugging with traces means instrumenting an LLM or RAG system so every request leaves a structured record of its stages — query rewriting, retrieval results with scores, reranking, prompt assembly, model call, tool calls, validation, and final answer — enabling a bad output to be replayed and attributed to the stage that caused it. Tracing tools such as LangSmith, Phoenix, or OpenTelemetry-based setups provide the plumbing; the discipline is deciding what to capture and how to use it.

## Intuition
LLM systems fail probabilistically and at seams: the right document ranked sixth instead of third, a filter excluded the answer, the model ignored the evidence, a tool returned stale data. Without traces, debugging is archaeology conducted through user screenshots. With traces, each failure becomes a specimen: you can see exactly what the model saw, reproduce the request, test a fix against the same inputs, and add the case to the evaluation set so it never regresses silently.

## How it works / Formal theory
A trace is a tree of spans, one per stage, sharing a request ID and carrying inputs, outputs, timing, token counts, model and prompt versions, and error states. For RAG, spans capture the original and rewritten query, filters applied, retrieved chunk IDs with scores, reranker ordering, the assembled prompt or its hash plus stored copy, generation parameters, raw model output, citation validation, and post-processing. Sampling balances storage cost against coverage: keep all failures and low-scoring responses, sample successes. Privacy controls redact personal data and set retention. Debugging workflow: reproduce from the trace, classify the failure stage — ingestion, retrieval, ranking, context assembly, generation, tool, or presentation — fix at that stage, add the case to regression evaluations, and check whether similar traces share the pattern. Aggregate trace analytics reveal systemic issues: rising abstentions, a document type dominating failures, latency concentrating in one span.

## Diagram

```text
+---------------------------+
| Failed request            |
+---------------------------+
              |
              v
+---------------------------+
| Open trace spans          |
+---------------------------+
              |
              v
+---------------------------+
| Find failing stage        |
+---------------------------+
              |
              v
+---------------------------+
| Fix retrieval/prompt/tool |
+---------------------------+
              |
              v
+---------------------------+
| Regression case added     |
+---------------------------+
```

## Worked example
Hypothetical: users report the assistant citing an old refund policy. Traces for failing requests show retrieval returning both current and superseded policy chunks, with the old chunk ranking higher because it matches query wording more closely, and the model citing it. The fix is metadata filtering by effective date plus a version boost, verified by replaying 50 failing traces: 47 now cite the current policy, and the remaining 3 become evaluation cases. Without traces, the team might have rewritten prompts or swapped models; with them, the defect was located in ranking and metadata within an hour.

## Comparisons & trade-offs
| Approach | Strength | Weakness | Notes |
|---|---|---|---|
| Full traces on every request | Complete debugging coverage | Storage, privacy burden | Sample successes, keep failures |
| Structured logs only | Simple, cheap | Hard to reconstruct stage flow | Minimum viable observability |
| Dedicated tracing platform | Visualisation, evaluation integration | Cost, data residency | LangSmith, Phoenix, similar |
| OpenTelemetry instrumentation | Vendor-neutral, joins app traces | More setup for LLM specifics | Good for platform teams |
| Replay from stored prompts | Exact reproduction | Prompt storage privacy | Store with redaction and retention |
| User feedback linked to trace ID | Failures arrive pre-attributed | Feedback volume is selective | Thumbs-down should carry trace ID |

## Failure modes & traps
- **Logging only final answers,** leaving retrieval and prompt invisible when answers go wrong.
- **No version capture:** model, prompt, index, and embedding versions missing, so traces cannot be interpreted after changes.
- **Traces without sampling strategy** drowning storage, or sampling that discards the failures you need.
- **Personal data in traces** retained indefinitely; redact and expire.
- **Debugging by anecdote:** fixing one screenshot without checking trace aggregates for the pattern's frequency.
- **Fixes without regression cases:** the same failure returns after the next prompt or index change.

## Interview follow-ups
**Q1: A user reports a wrong answer. First steps?** Pull the trace by request ID, inspect retrieved chunks and scores, the assembled prompt, and raw output; classify the failing stage before changing anything.
**Q2: What spans does a RAG trace need?** Query processing, retrieval with scores and filters, reranking, prompt assembly, generation, validation, and presentation, with versions and timings.
**Q3: How do you handle trace privacy?** Redaction at capture, access controls, short retention, and sampling that avoids storing sensitive content unnecessarily.
**Q4: From single failure to systemic fix?** Aggregate traces by failure class, document type, and stage; prioritise by frequency and harm; add regression cases.
**Q5: Tracing versus evaluation?** Traces explain individual requests; evaluations measure aggregate quality. Traces feed evaluation sets with real failures.

## Cheat sheet
- Trace every stage: query, retrieval scores, prompt, generation, validation.
- Capture model, prompt, index, and embedding versions per request.
- Keep failures, sample successes, redact personal data, expire traces.
- Classify failures by stage; fix at that stage.
- Replay failing traces to verify fixes; add them to regression sets.
- Link user feedback to trace IDs.

## Practical checklist
Instrument tracing before launch, because the first weeks of real traffic contain the failures that matter most and they cannot be reconstructed later. Build a failure-review ritual: sample traces weekly, classify them, and track class frequencies over time. Ensure trace IDs appear in logs, feedback, and support tooling so any complaint can be traced in minutes. Test trace capture in staging with known-bad inputs to confirm spans and redactions work as designed.
