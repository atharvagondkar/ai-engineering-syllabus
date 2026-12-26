---
title: Tool runtime: execution, timeouts, retries, result shaping
group: Latest — Dec 2026 update
order: 327
---
# Tool runtime: execution, timeouts, retries, result shaping

## Definition

The tool runtime is the harness layer that executes model-requested tool calls: validating arguments, running calls in parallel or sequence, enforcing per-tool timeouts, applying retry policy, shaping results before they enter context, and returning structured errors the model can recover from. It is where abstract tool schemas meet operational reality — slow APIs, partial failures, megabyte payloads and calls that must never run twice.

## Intuition

A good executive assistant does not just forward requests. She checks the request makes sense, runs independent errands in parallel, gives up on an unanswered phone after a sensible wait, retries once rather than fifty times, and reports back a summary — not a raw dump of everything she saw, and not "it failed" without saying why or what to try next. The tool runtime is that assistant for the model.

## How it works / Formal theory

Execution semantics: independent calls in one model turn run in parallel (with a concurrency cap); dependent calls sequence. Each tool declares timeout (seconds, tuned per tool — a search tool 5s, a report generator 60s), retry policy (transient errors only, exponential backoff with jitter, max attempts), and idempotency (safe to retry or not; side-effecting tools need idempotency keys). Argument validation happens before execution: schema-invalid calls return a structured error immediately, teaching the model the correct shape without burning a real API call.

Result shaping caps what enters context: truncate lists with counts ("showing 10 of 342"), extract relevant fields, summarise long text with a pointer to the full artifact, and format numbers/dates consistently. A 200KB JSON payload pasted into context costs tokens every subsequent step and buries signal.

```text
execute(call): validate args -> check permission/budget -> run with timeout T_tool
  transient error + idempotent -> retry <= R with backoff+jitter
  permanent error -> structured error {code, message, retryable: false, hint}
  success -> shape result: cap items, extract fields, summarise, attach artifact ref
parallel: independent calls concurrently, cap concurrency (e.g. 8)
every call logged: tool, args hash, latency, outcome, tokens of shaped result
```

Structured errors are a model-facing API: "date must be ISO format, got 12/03/2026" enables self-correction; "Error 400" enables guessing.

## Diagram

```text
+--------------------------------------------------------------------+
| Tool runtime: execution, timeouts, retries, result shaping         |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 1. Validate args pre-execution; errors structured with hints       |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 2. Per-tool timeouts; retries transient+idempotent only,           |
| backoff+jitter                                                     |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 3. Parallel independent calls with concurrency caps                |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 4. Shape results: cap, extract, summarise, reference full artifact |
+--------------------------------------------------------------------+
```


## Worked example

Hypothetical: an agent with search, database and email tools. Before runtime discipline: database queries returning 5,000 rows pasted into context (context blow-up, cost spike), a hanging search API stalling runs for 10 minutes, retries duplicating sent emails. After: search timeout 5s with one retry; database results capped at 20 rows plus aggregate counts and a stored artifact reference; email tool idempotency-keyed so retries cannot double-send; invalid arguments rejected pre-execution with corrective hints. Hypothetical outcomes: median run latency 48s→19s, context per step down 55%, duplicate emails zero across a month, and model self-correction on argument errors succeeding 80% of the time without human help.

Tool versioning belongs to the runtime too: when a tool's schema or behaviour changes, in-flight runs and stored traces must remain interpretable, so calls record tool version alongside arguments and outcome. Deprecating a tool means draining it — new runs get the replacement, parked runs finish against the version they started with, or fail with a clear migration error rather than mysterious argument rejections.

## Comparisons & trade-offs

| Policy choice | Benefit | Risk | Guidance |
| --- | --- | --- | --- |
| Parallel independent calls | Latency | Thundering herd on one API | Cap concurrency per tool |
| Aggressive retries | Transient-failure recovery | Duplicate side effects, storms | Idempotent tools only, backoff+jitter |
| Short timeouts | Fast failure, budget saved | Killing slow-but-valid work | Per-tool percentiles, not one global value |
| Heavy result shaping | Context/cost saved | Detail lost for follow-ups | Keep artifact reference for drill-down |
| Pre-execution validation | No wasted calls, model learns | Schema maintenance | Generate schemas from tool definitions |

## Failure modes & traps

- **Retrying non-idempotent tools:** duplicate payments/emails; keys or no retries.
- **One global timeout:** 30s for everything — too long for search, too short for report generation.
- **Raw payloads into context:** megabyte results taxing every later step.
- **Opaque errors:** "failed" with no code, retryability or hint; model flails or gives up.
- **Unbounded parallelism:** 50 simultaneous calls rate-limiting the downstream API into failure.
- **No per-tool logging:** cannot tell which tool drives latency, cost or failures.

## Interview follow-ups

**Q1. Parallel or sequential tool calls?** Parallel for independent calls with concurrency caps; sequential when later arguments depend on earlier results. The runtime, not the model, enforces caps.

**Q2. How do you set timeouts and retries?** Per tool from latency percentiles; retries only for transient errors on idempotent operations, exponential backoff with jitter, small attempt cap.

**Q3. How do you shape large results?** Cap items with counts, extract fields, summarise with artifact reference for drill-down. Measure shaped-result tokens in traces.

**Q4. What makes a good tool error?** Structured: code, human/model-readable message, retryable flag, and a corrective hint. Errors are part of the tool's API design.

**Q5. How do you prevent duplicate side effects?** Idempotency keys per logical operation, deduplication store, and no blind retries on side-effecting tools.

## Cheat sheet

- Validate args pre-execution; errors structured with hints.
- Per-tool timeouts; retries transient+idempotent only, backoff+jitter.
- Parallel independent calls with concurrency caps.
- Shape results: cap, extract, summarise, reference full artifact.
- Log every call: latency, outcome, shaped tokens.
