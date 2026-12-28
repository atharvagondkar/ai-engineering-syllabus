---
title: Continuous batching in depth
group: Latest — Dec 2026 update
order: 385
---
# Continuous batching in depth

> L16. vLLM & inference serving latest deep-dive (2026)

## Definition

Continuous batching (iteration-level scheduling) admits and retires requests at every decode step rather than waiting for a whole batch to finish. At each iteration the engine forms a batch from currently active sequences, generates one token for each, drops finished sequences, and backfills slots with waiting requests whose prefill can be scheduled.

## Intuition

Static batching is a bus that leaves only when every passenger reaches their stop: a request generating 20 tokens waits behind one generating 2,000. Continuous batching is a train stopping every token — passengers board and alight continuously, so GPU slots rarely idle while work waits. The gain is largest when output lengths vary widely, which is exactly real chat and agent traffic.

## How it works / Formal theory

Decode is memory-bandwidth-bound: each step reads model weights once and applies them to every sequence in the batch, so larger batches raise tokens/s almost linearly until compute or KV bandwidth saturates. Prefill is compute-bound and processes many tokens per sequence at once. A continuous-batching scheduler therefore manages two resources per step: sequence slots and token budget.

```text
utilisation_static  ~= mean_output_len / max_output_len   (rough, per batch)
step_tokens         = num_decode_seqs + prefill_tokens_this_step
throughput_tokens_s = batch_seqs / step_time(batch_seqs, context_len)
latency_ITL         ~= step_time + scheduling/queue delay
```

With outputs uniform between 50 and 1,000 tokens, static batching wastes most slots most of the time; continuous batching keeps batch size near the cap whenever a queue exists. The trade-off is tail latency: a very large batch raises per-step time, so each user's inter-token latency grows even as aggregate throughput climbs. Admission control, priority classes and preemption policy decide whose latency is protected.

Preemption handles KV exhaustion: pause a sequence, free its blocks, recompute its KV when rescheduled (or swap blocks to CPU memory). Recompute costs a fresh prefill of its context; swapping costs PCIe/NVLink bandwidth both ways. For short contexts recompute is usually cheaper; for very long contexts swapping can win if bandwidth is free.

## Diagram

```text
+--------------------------------------------------------------------+
| Continuous batching in depth                                       |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 1. Admit/retire per decode step                                    |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 2. Decode is bandwidth-bound: batching amortises weight reads      |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 3. Cap batch by ITL SLO and KV capacity, not by maximum the engine |
| allows                                                             |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 4. Pair with chunked prefill so admissions do not stall decodes    |
+--------------------------------------------------------------------+
```


## Worked example

Hypothetical: batch cap 64, outputs averaging 200 tokens, step time 25 ms at full batch. Static batches of 64 with max length ~900 tokens take about `900 x 25 ms = 22.5 s` while producing `64 x 200 = 12,800` tokens: ~570 tokens/s, and short requests wait for the longest. Continuous batching holding ~64 active sequences produces `64 / 0.025 = 2,560` tokens/s — roughly 4.5x — and a 50-token request finishes in about `50 x 25 ms = 1.25 s` plus queueing. Numbers are illustrative; step time grows with batch and context, but the direction and rough magnitude are typical for varied-length traffic.

## Comparisons & trade-offs

| Strategy | Throughput | Tail latency | Complexity | Best for |
|---|---|---|---|---|
| Static batching | Low with varied lengths | Short requests blocked by long ones | Minimal | Offline uniform jobs |
| Dynamic (time-window) batching | Medium | Window adds delay | Low | Simple APIs, embeddings |
| Continuous batching | High | ITL grows with batch cap | Scheduler + paged KV | LLM serving default |
| Continuous + priority/preemption | High, controlled | Protected classes keep SLO | Policy tuning | Multi-tenant platforms |

## Failure modes & traps

- Raising batch cap for throughput until ITL p99 breaches SLO; report goodput, not peak tokens/s.
- Prefill bursts starving decode: without chunked prefill or token budgets, one 32k prompt stalls every active sequence.
- Head-of-line blocking by priority inversion: bulk offline jobs filling slots ahead of interactive traffic without separate pools or quotas.
- Preemption thrash from over-admission relative to KV capacity; recompute work masquerades as utilisation.
- Benchmarking with fixed output lengths, which flatters static batching and hides continuous batching's real advantage.
- Ignoring sampling/grammar CPU cost per sequence; at large batch, CPU post-processing can gate the next step.

## Interview follow-ups

**Q1. Why does continuous batching help more in chat than in embeddings?** Model answer: chat outputs vary by orders of magnitude and decode is iterative; embedding requests are single-pass and uniform, so static/dynamic batching already packs well.

**Q2. Batch 32 vs 256 — what changes?** Model answer: throughput per GPU rises sub-linearly, ITL and TTFT queueing worsen, KV pressure and preemption risk grow. Choose by SLO goodput under realistic length mix.

**Q3. Recompute or swap on preemption?** Model answer: compare context length: recompute cost scales with prefill FLOPs, swap with KV bytes over bus bandwidth. Short context → recompute; long context and idle bus → swap.

**Q4. How do you protect interactive latency in a shared pool?** Model answer: priority scheduling, reserved sequence/token budget, separate replicas for bulk work, and admission limits per tenant.

**Q5. What metrics prove it works?** Model answer: batch-size distribution, tokens/s, TTFT/ITL percentiles, queue time, preemption count, and SLO goodput before/after at equal traffic mix.

## Deep dive — derivations, edge cases and decision rules

Continuous batching reschedules at iteration granularity: finished sequences leave after a decode step and waiting requests join without waiting for the slowest member of a fixed batch. The throughput identity is simple but often misread. With $B$ active sequences and step time $t(B)$, output throughput is $B/t(B)$ tokens per second, while each individual user experiences inter-token latency near $t(B)$. Batching helps because decode is frequently memory-bandwidth bound: model weights are read once per step and amortised across $B$ tokens, whereas each sequence still reads its own growing KV cache. As $B$ or context length rises, KV traffic and attention work eventually dominate, step time grows faster, and marginal throughput per unit of added latency collapses.

$$\text{throughput}(B)=\frac{B}{t(B)},\qquad \text{ITL}\approx t(B),\qquad \text{weight bytes per output token}\approx\frac{W}{B}$$

**Second hypothetical (distinct from the worked example).** Suppose measured step times on one replica are 18 ms at $B=16$, 22 ms at $B=32$, 31 ms at $B=64$ and 48 ms at $B=128$. Throughput is then about 889, 1,455, 2,065 and 2,667 tokens/s respectively. Moving from 32 to 64 gains 42% throughput but worsens inter-token latency from 22 to 31 ms; moving from 64 to 128 gains only 29% while latency rises another 55%. If the product SLO is 40 ms inter-token latency, $B=128$ is not a valid operating point despite its higher token rate. Sensitivity to context is decisive: at 1k context the KV read per step may be modest, but at 32k context each sequence's attention traffic can make $t(B)$ grow almost linearly, so the same batch cap that was efficient for chat becomes a latency trap for document workloads.

The failure mode is admission without regard to residence time. A long-output request occupies a slot and KV blocks for hundreds of steps; many such requests can crowd out short interactive traffic even though no static-batch straggler exists. Prefill of newly admitted requests interferes with decode unless chunked or budgeted, creating periodic latency spikes that average throughput hides. Fairness also matters: first-come scheduling can let a tenant flooding long prompts monopolise the replica, while shortest-job policies need output-length predictions that users can game. Preemption under KV pressure converts apparent concurrency into repeated work. Finally, batching cannot fix a single-user latency problem when arrival rate is low; an empty replica still pays full weight-read time for one token.

Set batch limits from the knee of the measured curve. If doubling $B$ raises throughput by less than about 15% while inter-token latency rises by more than 25%, then stay at the lower cap for latency-sensitive traffic. If p99 inter-token latency is below half the SLO and queues are growing, then raise concurrency or token budget until one constraint binds. If average context length doubles, then re-measure $t(B)$ before assuming the old cap still fits. If long-output jobs exceed roughly a third of occupied slot-time, then consider separate pools or weighted fair scheduling. If preemption or KV utilisation above about 95% appears, then reduce admission even if GPU compute utilisation looks low, because memory is the real batch limit.

Arrival pattern matters as much as batch cap. Under steady load, continuous batching keeps slots full and smooths output; under bursty load, the queue alternates between empty and saturated, and tail latency is set by burst absorption rather than average throughput. Autoscaling that reacts after a minute cannot rescue a thirty-second burst, so admission control, request deadlines and graceful degradation decide user experience. Report goodput — requests meeting latency SLOs per GPU-hour — alongside raw tokens/s, because a configuration can raise token throughput by admitting more long jobs while reducing the number of users actually served within target. That distinction is the difference between a benchmark and a service.

### Sources

- [Orca: iteration-level scheduling (OSDI 2022)](https://www.usenix.org/conference/osdi22/presentation/yu)
- [vLLM V1 user guide](https://docs.vllm.ai/en/v0.12.0/usage/v1_guide/)

## Cheat sheet

- Admit/retire per decode step; never wait for the longest sequence.
- Decode is bandwidth-bound: batching amortises weight reads.
- Cap batch by ITL SLO and KV capacity, not by maximum the engine allows.
- Pair with chunked prefill so admissions do not stall decodes.
- Preemption: recompute short contexts, consider swap for long ones.
- Judge by goodput under SLO with varied output lengths.

In practice, validate with a load test that replays production length distributions and arrival patterns, including bursts. A scheduler that looks excellent under steady synthetic load can still queue badly when fifty long prompts arrive together, because prefill admission — not decode batching — becomes the bottleneck. Report queue time separately from execution time so the two failure modes are never confused.

## Primary sources & fact-check

- [vLLM docs — V1 user guide (unified token-budget scheduler; chunked prefill on by default where possible)](https://docs.vllm.ai/en/v0.12.0/usage/v1_guide/)
- [vLLM docs — Automatic Prefix Caching (full-block, parent-chained hashes; SHA-256 default since v0.11)](https://docs.vllm.ai/en/v0.20.1/design/prefix_caching/)

*Checked 2026-12-26 against the primary source(s) above; vendor/protocol names, defaults and deprecations change — re-verify before relying on them in a design or interview answer.*
