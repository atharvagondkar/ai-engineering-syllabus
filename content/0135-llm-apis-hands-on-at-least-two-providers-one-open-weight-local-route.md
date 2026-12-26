---
title: LLM APIs hands-on (at least two providers + one open-weight/local route)
group: TRACK C — AI Engineering (builder track)
order: 135
---
# LLM APIs hands-on (at least two providers + one open-weight/local route)

> C4. LLM application engineering [P1/L3]

## Definition
Hands-on LLM API competence means building the same small application against at least two hosted providers — for example OpenAI and Anthropic, or Google and a cloud-hosted offering — plus one open-weight model run locally or self-hosted, such as a Llama, Qwen, or Mistral model via Ollama or vLLM. The point is learning what is portable across providers, what differs, and what operating a model yourself actually involves.

## Intuition
Providers look interchangeable in marketing and differ in the details that break production: message formats, tool-calling schemas, structured-output guarantees, context limits, rate limits, pricing units, latency profiles, and how refusals or truncation are signalled. Building against two providers forces an abstraction layer based on evidence rather than speculation. Running an open-weight model teaches the other side: tokenisation, quantisation, GPU memory, throughput, and the absence of a provider absorbing your scaling problems.

## How it works / Formal theory
Common request anatomy: system/developer instructions, conversation messages with roles, sampling parameters (temperature, top-p), maximum output tokens, tools or response schema, and streaming flags. Responses carry generated text or tool calls, finish reason, and usage counts for input and output tokens. Cost accounting is:
```
request_cost = input_tokens × price_in + output_tokens × price_out
```
with cached-input discounts on some providers. Streaming delivers tokens incrementally via server-sent events, cutting perceived latency; time to first token and tokens per second are the operative metrics. Rate limits apply per minute on requests and tokens, requiring client-side throttling and backoff. For local serving, model memory is roughly parameters × bytes per parameter: a 8B model in 4-bit quantisation needs about 4–5 GB plus KV cache, which grows with context length and batch size. vLLM-style serving uses paged attention and continuous batching to raise throughput.

## Diagram

```text
+------------------------------+
| Same task                    |
+------------------------------+
                |
                v
+------------------------------+
| Provider A API               |
+------------------------------+
                |
                v
+------------------------------+
| Provider B API               |
+------------------------------+
                |
                v
+------------------------------+
| Open-weight local model      |
+------------------------------+
                |
                v
+------------------------------+
| Compare quality/cost/latency |
+------------------------------+
```

## Worked example
Hypothetical: a summarisation feature processes 50,000 documents monthly, averaging 3,000 input and 300 output tokens. Provider A at invented prices of $3 per million input and $15 per million output tokens costs 150M × $3/M + 15M × $15/M = $450 + $225 = $675 monthly. Provider B is 20% cheaper but its p95 latency is 1.8× higher and its structured-output mode fails validation on 0.7% of requests versus 0.1%. A local 8B model on a rented GPU costs a flat $700 monthly and handles the volume, but quality evaluation shows summary faithfulness 4 points lower. The team ships provider A, keeps B as fallback behind the same interface, and reserves local serving for a future privacy-sensitive tier.

## Comparisons & trade-offs
| Route | Strength | Weakness | Fits |
|---|---|---|---|
| Hosted frontier API | Best quality, no infra, fast start | Per-token cost, data leaves boundary, rate limits | Most product features |
| Second hosted provider | Fallback, price leverage, capability differences | Double integration and evaluation | Reliability-critical features |
| Cloud-hosted open models | Data residency, managed scaling | Fewer model choices, cloud pricing | Regulated industries |
| Self-hosted vLLM | Control, predictable cost at high volume | GPU ops, capacity planning, upgrades | Sustained high throughput |
| Local Ollama-style | Private, free, offline development | Limited quality/speed on consumer hardware | Prototyping, personal tools |
| Aggregator gateways | One API over many models | Extra hop, feature lag | Rapid model experimentation |

## Failure modes & traps
- **Assuming identical semantics:** temperature, stop sequences, and tool formats differ; port prompts and re-evaluate, never assume.
- **Ignoring finish reasons:** truncated outputs parsed as complete answers; check for length stops and handle continuation.
- **No timeout/retry discipline:** hung requests pile up; set deadlines, retry only idempotent failures with backoff.
- **Keys in client code or repositories:** provider keys belong in server-side secret management with rotation.
- **Underestimating local serving:** KV cache growth and concurrency, not just weights, determine GPU memory and throughput.
- **Evaluating on vibes:** provider choice needs a task evaluation set with quality, latency, and cost measured together.

## Interview follow-ups
**Q1: Why build against two providers?** To learn portability boundaries, enable fallback during outages, and negotiate from evidence about quality and cost differences.
**Q2: When does self-hosting win economically?** Sustained high utilisation where flat GPU cost beats per-token pricing, or hard data-residency requirements — after counting operations effort.
**Q3: How do you abstract providers without losing features?** A thin internal interface for common operations, with provider-specific capabilities exposed explicitly rather than hidden.
**Q4: Streaming — what changes client-side?** Incremental rendering, partial-output handling, cancellation, and error recovery mid-stream.
**Q5: How do you compare models for a task?** Fixed evaluation set, blind scoring where feasible, plus p95 latency, failure rates, and cost per successful task.

## Cheat sheet
- Request = instructions + messages + sampling + tools/schema + limits.
- Cost = input tokens × price_in + output tokens × price_out; log usage per request.
- Check finish reason; truncation is not completion.
- Rate limits cover requests and tokens; throttle and back off client-side.
- Local memory ≈ weights + KV cache; quantisation trades quality for size.
- Choose providers by measured quality, latency, and cost per task.

## Practical checklist
Build one small feature three ways and keep notes on every API difference encountered; those notes become the abstraction design. Implement usage logging and cost dashboards from the first integration, before traffic makes the bill a surprise. Test failure behaviour deliberately: invalid keys, rate-limit responses, timeouts, truncated streams, and provider outages simulated by pointing at a dead endpoint. Re-run the evaluation set whenever a provider silently updates a model alias, and pin dated model versions where the provider allows it.
