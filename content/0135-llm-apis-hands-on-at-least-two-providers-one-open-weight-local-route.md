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

## Deep dive — derivations, edge cases and decision rules

**Mechanism: token economics and the KV cache.** Hosted pricing makes cost linear in tokens, but self-hosting cost is governed by memory. During autoregressive decoding, each generated token attends to all previous tokens, so implementations cache keys and values for every layer. For grouped-query attention, KV-cache size per sequence is:

$$\text{KV bytes} = 2 \times L \times H_{kv} \times d_{head} \times T \times b$$

where $L$ is layers, $H_{kv}$ KV heads, $d_{head}$ head dimension, $T$ sequence length, and $b$ bytes per element. A hypothetical 32-layer model with 8 KV heads, head dimension 128, 8,192 tokens of context, and bf16 storage needs $2 \times 32 \times 8 \times 128 \times 8{,}192 \times 2 = 1{,}073{,}741{,}824$ bytes — exactly 1 GiB per sequence. Sixteen concurrent sequences need 16 GiB of KV cache alone, on top of weights. This is why local serving throughput collapses at long context even when the weights fit comfortably, and why providers price long inputs and caching the way they do. It also explains the latency split: prefill processes the prompt in parallel and sets time-to-first-token, while decode emits one token per step and sets total time for long outputs. Comparing providers on a single latency number hides which regime your workload lives in.

**Second worked example (hypothetical).** A support-drafting feature makes 600,000 requests monthly, averaging 800 input and 200 output tokens. At invented prices of $2 per million input and $8 per million output tokens, monthly cost is $480\text{M} \times \$2/\text{M} + 120\text{M} \times \$8/\text{M} = \$960 + \$960 = \$1{,}920$. If 60% of input tokens are a stable system prompt and retrieved boilerplate eligible for prompt caching at 10% of the input price, input cost becomes $192\text{M} \times \$2/\text{M} + 288\text{M} \times \$0.20/\text{M} = \$384 + \$57.60 = \$441.60$, for a total of $1,401.60 — a saving of about 27% from prompt structure alone. Sensitivity: if output length doubles to 400 tokens, output cost doubles to $1,920 and the total rises to $2,361.60, making output-length control worth more than provider switching. A self-hosted GPU at an invented $1.20/hour costs about $876 monthly running continuously, but average load is only $600{,}000 / 2{,}592{,}000 \approx 0.23$ requests/second, so the GPU sits mostly idle unless traffic is batchable or peaks justify it; utilisation, not headline price, decides the comparison.

**Edge cases and failure modes.** Tokenisers differ across providers, so the same text is not the same token count or cost. Rate limits bind on tokens per minute as well as requests per minute, and retries after a 429 can stampede. Streaming responses can fail mid-generation after partial output has been shown or billed. Finish reasons matter: truncation at the output cap, refusal, and stop-sequence hits need distinct handling, and silently treating truncated JSON as complete corrupts downstream state. Model aliases change behaviour under a stable name; pinned versions are deprecated on provider schedules. Local quantisation to 4-bit fits weights in memory but can degrade exactly the rare-token behaviour — code, numbers, names — that evaluations underweight. Tool-calling and structured-output guarantees differ enough that an abstraction layer leaking one provider's semantics breaks the fallback path when it is needed most.

**Decision rules.** Compare providers on cost per successful task — including retries, validation failures, and human fallback — not cost per token. Structure prompts with the stable prefix first to qualify for caching, and measure cache-hit rate as a production metric. Self-host only when sustained utilisation is high, data-residency demands it, or latency control justifies operations effort; below roughly 30% average GPU utilisation, hosted usually wins once engineering time is counted. Pin model versions, log provider, model, token usage, and finish reason per request, and keep a second provider behind the same interface tested monthly, not merely configured. Cap output tokens from the task's real distribution, since output tokens are typically the expensive ones.

### Sources
- [OpenAI API documentation](https://platform.openai.com/docs/overview)
- [vLLM documentation](https://docs.vllm.ai/en/latest/)

## Cheat sheet
- Request = instructions + messages + sampling + tools/schema + limits.
- Cost = input tokens × price_in + output tokens × price_out; log usage per request.
- Check finish reason; truncation is not completion.
- Rate limits cover requests and tokens; throttle and back off client-side.
- Local memory ≈ weights + KV cache; quantisation trades quality for size.
- Choose providers by measured quality, latency, and cost per task.

## Practical checklist
Build one small feature three ways and keep notes on every API difference encountered; those notes become the abstraction design. Implement usage logging and cost dashboards from the first integration, before traffic makes the bill a surprise. Test failure behaviour deliberately: invalid keys, rate-limit responses, timeouts, truncated streams, and provider outages simulated by pointing at a dead endpoint. Re-run the evaluation set whenever a provider silently updates a model alias, and pin dated model versions where the provider allows it.
