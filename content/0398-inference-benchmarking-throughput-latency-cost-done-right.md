---
title: Inference benchmarking: throughput, latency, cost done right
group: Latest — Dec 2026 update
order: 398
---
# Inference benchmarking: throughput, latency, cost done right

> L16. vLLM & inference serving latest deep-dive (2026)

## Definition

Inference benchmarking measures serving performance as users experience it: time to first token (TTFT), inter-token latency (ITL/TPOT), end-to-end latency percentiles, throughput at a stated latency SLO (goodput), and cost per million tokens or per completed task — under a declared model, hardware, precision, prompt/output length distribution and arrival pattern.

## Intuition

Tokens/second alone is marketing. A configuration can double aggregate throughput by batching aggressively while every user waits three seconds for the first token. Benchmarks must pin the workload and the SLO, then ask how much useful work the system completes inside those bounds and at what cost.

## How it works / Formal theory

Define the workload: prompt-length distribution (p50/p95/max), output-length distribution, arrival process (open-loop Poisson/bursty vs closed-loop fixed concurrency), cache state (cold/warm prefix), sampling parameters and structured-output/tool features. Open-loop load generation is essential: closed-loop clients self-throttle when the server slows, hiding queueing (coordinated omission).

```text
TTFT = queue_time + prefill_time (+ encoder/transfer time)
ITL  = mean/percentile gap between streamed tokens; TPOT = (E2E - TTFT)/(output_tokens-1)
goodput = requests/s (or tokens/s) meeting TTFT and ITL SLOs simultaneously
cost_per_1M_output_tokens = GPU_hourly_cost x replicas / (goodput_tokens_s x 3600) x 1e6
cost_per_task = total serving cost / successful tasks (eval-defined success)
```

Report percentiles (p50/p95/p99), not means; latency distributions are heavy-tailed. Sweep concurrency/request rate to find the knee where queueing explodes, and report performance at the knee with headroom, not at saturation. Separate input vs output token costs: prefill and decode have different economics, and cached input tokens cheaper still.

## Diagram

```text
+--------------------------------------------------------------------+
| Inference benchmarking: throughput, latency, cost done right       |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 1. Pin workload: length distributions, arrival pattern, cache      |
| state, precision                                                   |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 2. TTFT + ITL percentiles + goodput under SLO + cost/task          |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 3. Open-loop load; sweep to the knee                               |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 4. Separate input, cached-input and output token economics         |
+--------------------------------------------------------------------+
```


## Worked example

Hypothetical: two configs on identical GPUs, workload p50 prompt 1,200 tokens, p95 6,000, outputs p50 300. Config A (huge batch): 9,000 tokens/s aggregate, TTFT p95 2.8 s, ITL p95 180 ms. Config B (tuned budget): 6,500 tokens/s, TTFT p95 550 ms, ITL p95 65 ms. SLO: TTFT p95 < 800 ms, ITL p95 < 100 ms. Config A goodput is near zero at peak load despite higher raw throughput; Config B delivers 6,500 goodput tokens/s. At a hypothetical $3/GPU-hour, B costs about `$3/(6500x3600) x 1e6 ≈ $0.13` per 1M output tokens before input-token and platform costs. The benchmark conclusion reverses the headline number.

## Comparisons & trade-offs

| Metric | Reveals | Hides | Report with |
|---|---|---|---|
| Tokens/s (aggregate) | Raw capacity | Latency, queueing | SLO goodput |
| TTFT percentiles | Responsiveness, prefill/queue | Streaming smoothness | ITL percentiles |
| ITL/TPOT percentiles | Streaming quality | Admission delay | TTFT, queue time |
| Goodput under SLO | Useful work | Cost | Cost/1M tokens, cost/task |
| Cost/task | Business efficiency | Quality differences | Eval success rate |
| GPU utilisation | Busyness | Useful vs wasted work | Preemptions, goodput |

## Failure modes & traps

- Closed-loop load generators hiding queueing via coordinated omission.
- Uniform prompt/output lengths flattering schedulers; production mixes are wide.
- Warm-cache benchmarks quoted for cold-cache production, or vice versa; state cache conditions.
- Short runs measuring startup transients or missing thermal/clock throttling and memory fragmentation over hours.
- Comparing across different precision, sampling or output lengths without disclosure.
- Ignoring failed/timed-out requests in averages — survivorship bias in latency stats.
- Cost per token without quality: a cheaper model needing retries can cost more per successful task.

## Interview follow-ups

**Q1. Design a benchmark for a chat deployment.** Model answer: replay production length distributions open-loop, sweep request rate, report TTFT/ITL percentiles, goodput at SLO, cost/1M tokens and per task, cold and warm cache separately.

**Q2. Why percentiles over means?** Model answer: user pain lives in the tail; queueing and long prompts create heavy tails means conceal.

**Q3. Throughput doubled, users unhappy — how?** Model answer: larger batches/queues raise aggregate tokens/s while TTFT/ITL breach SLO; goodput fell while throughput rose.

**Q4. Open vs closed loop?** Model answer: open-loop fixes arrival rate regardless of server speed, exposing queueing; closed-loop fixes concurrency and self-throttles, understating latency under overload.

**Q5. Cost metric for leadership?** Model answer: cost per successful task at SLO, with cost/1M input/output/cached tokens as supporting detail.

## Cheat sheet

- Pin workload: length distributions, arrival pattern, cache state, precision.
- TTFT + ITL percentiles + goodput under SLO + cost/task.
- Open-loop load; sweep to the knee; report with headroom.
- Separate input, cached-input and output token economics.
- Count failures/timeouts; no survivorship bias.
- Raw tokens/s without SLO is not a result.

Reproducibility separates engineering benchmarks from anecdotes: record engine and driver versions, GPU type and count, parallelism, precision, scheduler flags, prompt dataset hash, sampling parameters and ambient conditions such as other tenants on shared nodes. Publish the load-generator configuration alongside results so another engineer can rerun and get comparable numbers. When results change after an upgrade, this record turns "it got slower" into a bisectable diff. Finally, benchmark the failure and overload regime, not just the happy path: behaviour at 150% of peak load — graceful shedding versus cascading timeouts — is a production property users will eventually meet, and it is invisible in benchmarks that stop at the knee.


Finally, tie benchmark cadence to change: rerun the suite on engine upgrades, model swaps, quantisation changes and scheduler-flag edits, storing results as time series with configuration hashes. Performance regressions then surface as diffs against a known baseline in review, rather than as user complaints weeks later with no record of what changed.

## Primary sources & fact-check

- [vLLM docs — V1 user guide (unified token-budget scheduler; chunked prefill on by default where possible)](https://docs.vllm.ai/en/v0.12.0/usage/v1_guide/)
- [vLLM docs — Automatic Prefix Caching (full-block, parent-chained hashes; SHA-256 default since v0.11)](https://docs.vllm.ai/en/v0.20.1/design/prefix_caching/)

*Checked 2026-12-26 against the primary source(s) above; vendor/protocol names, defaults and deprecations change — re-verify before relying on them in a design or interview answer.*
