---
title: Capacity planning in tokens/sec
group: TRACK C — AI Engineering (builder track)
order: 178
---
# Capacity planning in tokens/sec

## Definition
Capacity planning in tokens per second sizes LLM infrastructure from token throughput rather than requests: forecast input and output token rates at peak, measure sustainable tokens/sec per replica at your latency SLO, and divide — with headroom for bursts, failures, and growth. Requests are a misleading unit when one request is 200 tokens and another is 20,000; tokens are the currency GPUs actually process, and input (prefill) and output (decode) tokens cost differently.

## Intuition
Planning by requests is like planning a water system by counting buckets without asking their size. Token-based planning measures flow: how many litres per second at peak, how much each pump moves, how many pumps with one spare. It forces the right conversations — prompt lengths, output discipline, caching — because every token saved is capacity you do not buy.

## How it works / Formal theory
Separate prefill and decode demand, since engines process them at different rates and they contend for the same GPU:

```text
peak_input_tok_s  = peak_RPS × mean_input_tokens (use p95-aware mix)
peak_output_tok_s = peak_RPS × mean_output_tokens
replicas = max( input_demand / prefill_capacity_per_replica,
                output_demand / decode_capacity_per_replica )
           × headroom (1.3-2×)  +  failure redundancy (N+1)
```

Capacities must come from load tests at SLO, not vendor peak figures, and must reflect your length distribution and batch behaviour. Little's Law links concurrency, arrival rate, and latency: concurrent sequences = RPS × mean latency, which must fit KV-cache memory. Forecast growth and seasonality; GPU lead times and reserved-instance commitments make capacity a procurement decision months ahead. For API-based systems the same maths applies to provider rate limits — tokens per minute quotas are capacity planning by another name.

## Diagram

```text
  peak RPS x mean input tokens  = peak input tok/s  (prefill demand)
  peak RPS x mean output tokens = peak output tok/s (decode demand)
  replicas = max(input_demand / prefill_capacity_per_replica,
                 output_demand / decode_capacity_per_replica)
             x headroom (burst, AZ loss, deploy drain)
  KV memory caps concurrency before compute does: check both.
```

## Worked example
Hypothetical: a chat feature peaking at 60 RPS, mean 1,200 input and 300 output tokens. Demand: 72k input tok/s, 18k output tok/s. Load-tested replica capacity at p95 TTFT SLO: 30k prefill tok/s and 7.5k decode tok/s under mixed load. Replicas needed: max(72/30, 18/7.5) = max(2.4, 2.4) = 2.4 → 3, times 1.4 headroom → 4.2 → 5, plus N+1 → 6 replicas. Prompt trimming that cut mean input to 800 tokens dropped demand to 48k tok/s and saved one replica — a software change worth a GPU. Prefix caching at 60% hit rate would cut effective prefill demand further.

## Comparisons & trade-offs
| Planning unit | Captures | Misses |
|---|---|---|
| Requests/sec | Simple intuition | Token-length variance entirely |
| Tokens/sec (in/out split) | Actual GPU work | Batching nonlinearities |
| Concurrent sequences (Little's Law) | KV-cache memory pressure | Throughput limits |
| Cost per 1k tasks | Business economics | Latency SLO feasibility |

## Failure modes & traps
Planning on mean token lengths while a long tail of huge prompts dominates prefill and memory. Using benchmark tokens/sec measured at maximum batch, where latency SLOs are already breached. Forgetting retries, agent loops, and eval traffic in demand. Headroom consumed silently by growth until peak day breaches. Single-replica maths with no failure redundancy. Ignoring regional capacity: GPUs available in one region may not exist where data residency requires. Provider rate limits treated as infinite until a launch hits tokens-per-minute caps. And no trigger-based plan — capacity decisions made in panic during incidents cost the most.

## Interview follow-ups
**Q: Why tokens not requests?** A: GPU work scales with tokens; request sizes vary 100×. Split input/output because prefill and decode capacities differ.
**Q: Where do per-replica capacities come from?** A: Load tests at latency SLO with production length distributions — never peak vendor numbers.
**Q: How much headroom?** A: Typically 30–100% depending on burstiness, growth, and failure tolerance, plus N+1 redundancy for availability.
**Q: Little's Law role?** A: Concurrency = arrival rate × latency; checks KV-cache memory feasibility at planned load.
**Q: API-based capacity planning?** A: Same token maths against provider TPM/RPM quotas, with quota-increase lead times and multi-provider fallback.

## Implementation notes
Build a living capacity model: traffic forecast, token-length distributions per feature, measured replica capacities, cache hit rates, and cost — updated monthly and after launches. Track utilisation against SLO, not raw GPU percentage; a GPU at 90% with breaching p95 is over capacity, while 60% with headroom for spikes may be correct. Model the levers quantitatively: prompt compression, output caps, caching, routing to smaller models, quantisation — each converts to replicas saved. Reserve or commit capacity for baseline, burst to on-demand or provider APIs for peaks, and test the burst path before needing it. Plan for model upgrades changing token economics: a new tokeniser or reasoning model with long internal traces can multiply output tokens overnight. Set alert thresholds on forecast-versus-actual demand so procurement starts before the cliff. Capacity planning is where engineering, product launches, and finance meet; give all three the same numbers.

Forecast uncertainty should be explicit: model demand under low, expected, and launch-success scenarios, and choose capacity that survives the expected case with a rehearsed burst path for the upside. GPU procurement and provider quota increases both have lead times measured in weeks, so trigger points belong in the plan — at sustained utilisation above a threshold, ordering starts automatically rather than after debate. Efficiency work also belongs in the forecast: scheduled prompt-trimming, caching, or routing improvements are capacity arriving on a date, and counting them requires the same delivery confidence as hardware.

## Cheat sheet
- Demand in input and output tokens/sec at peak; capacities from load tests at SLO.
- Replicas = max(prefill, decode) × headroom + N+1.
- Little's Law checks concurrency against KV memory.
- Prompt/output discipline and caching are capacity levers.
- Provider TPM quotas are capacity too — plan quota lead times.
