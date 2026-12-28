---
title: Energy and compute constraints
group: TRACK C — AI Engineering (builder track)
order: 219
---
# Energy and compute constraints

> C12. Frontier and advanced awareness [P2/L1]

## Definition

Energy and compute constraints are the physical limits shaping AI: GPU/accelerator supply, data-centre power and cooling, grid interconnection queues, memory bandwidth, and the cost and carbon intensity of electricity. They determine where models can be trained and served, what inference costs, how fast capacity grows, and why efficiency engineering is a first-order product concern rather than an afterthought.

## Intuition

Software people are used to compute being an API call away. Frontier AI runs into physics: a large training cluster draws power like a small city, transformers and grid connections take years, and every token generated converts electricity into heat. When power is the bottleneck, questions change from "can we build it?" to "where, at what energy price, and is this workload worth its watts?"

## How it works / Formal theory

Key quantities and relationships:

- **Training compute** scales roughly as 6 × parameters × tokens FLOPs; frontier runs reach 10^25–10^26 FLOPs, requiring tens of thousands of accelerators for months.
- **Inference dominates lifetime energy** for successful products: a model trained once serves billions of requests, so per-token efficiency (quantisation, distillation, routing, caching, batching) matters more than training efficiency at scale.
- **Power density:** modern AI racks draw 40–120+ kW vs ~5–10 kW for traditional servers, forcing liquid cooling and new facility designs; power usage effectiveness (PUE) measures overhead beyond IT load.
- **Memory bandwidth** often binds inference: generating tokens requires streaming model weights from memory, so tokens/second ≈ memory bandwidth / bytes per token — hence quantisation and MoE active-parameter economics.
- **Carbon intensity** varies by grid and hour; siting, renewable procurement and workload shifting (batch jobs to green hours/regions) change emissions per token materially.
- **Supply chain:** accelerator fabrication, advanced packaging and high-bandwidth memory concentrate in few suppliers/regions, creating geopolitical and lead-time constraints.

For product engineers, constraints surface as: inference price/latency by region, capacity quotas and rate limits, model choice trade-offs (small vs frontier), batch vs real-time pricing, and sustainability reporting requirements from enterprise customers and regulators.

```
tokens_per_second ≈ memory_bandwidth / (active_params x bytes_per_param)
energy_per_request = power_draw x latency / batch_efficiency
```

## Diagram

```text
  demand: tokens/day x energy/token = power draw x utilisation
  constraints stack: GPU supply -> datacentre power -> grid connect
                     -> cooling/water -> carbon budget
  engineering levers: smaller models, quantisation, batching,
  caching, routing, scheduling to cleaner/cheaper energy windows
```

## Worked example

Hypothetical: a product serves 100 million LLM requests/month averaging 800 output tokens. A frontier model costs $10 per million output tokens → $800k/month. Routing 75% of requests to a small model at $0.80 per million, with quality gates, cuts spend to roughly $260k/month. In energy terms, if the frontier serving stack draws an allocated 0.9 kWh per million output tokens (hypothetical), monthly inference energy falls from ~72 MWh to ~25 MWh. The same routing decision is simultaneously a margin decision, a capacity decision (fewer scarce GPUs) and a carbon decision — which is why efficiency work gets executive attention. A further lever: shifting nightly batch summarisation to a region/hour with lower-carbon power cuts emissions without changing models at all.

Grid realities also shape product geography. Data-centre power is allocated years ahead in many regions, so capacity launches follow substations and cooling water as much as customer demand; inference may run far from users, trading latency against available megawatts. Enterprises increasingly ask vendors for per-workload energy and carbon reporting, making metering part of the product surface. For individual engineers, the actionable habits are mundane but compounding: choose the smallest model that passes evals, cache aggressively, batch offline work, set token budgets, and delete idle GPU resources. Efficiency is also resilience — a system that needs half the compute survives capacity crunches and price rises that kill wasteful competitors.

## Comparisons & trade-offs

| Lever | Saves | Trade-off |
|---|---|---|
| Model routing (small first) | Cost, energy, latency | Quality risk; routing complexity |
| Quantisation (8/4-bit) | Memory, bandwidth, energy | Small quality loss; validation needed |
| Distillation | Permanent efficiency | Training effort; capability ceiling |
| Prompt/response caching | Repeated compute | Staleness; cache management |
| Batching / batch APIs | Utilisation, price | Latency |
| Region/time shifting | Carbon, sometimes price | Data residency, latency |
| Longer reasoning | Accuracy on hard tasks | Energy/cost per answer rises |

## Failure modes & traps

- **Ignoring inference lifetime:** optimising training cost while serving burns 100x more over the product's life.
- **Rebound effects:** efficiency gains spent on more usage (longer contexts, more agents) — total energy still rises; decide intentionally.
- **Carbon accounting games:** annual renewable certificates vs actual hourly grid intensity; report methodology honestly.
- **Capacity naivety:** launching a viral feature without quota/rate-limit planning against scarce accelerator supply.
- **Efficiency without quality gates:** quantisation/routing shipped without evals, silently degrading answers.
- **Latency-energy confusion:** fastest configuration often wastes energy; batching trades latency for efficiency.

## Interview follow-ups

1. **Why does inference dominate energy at scale?** Training is one-off; serving billions of requests multiplies per-token energy indefinitely.
2. **How does memory bandwidth limit token generation?** Each token streams active weights from memory; tokens/sec is bounded by bandwidth divided by bytes read per token — quantisation and sparsity help.
3. **What levers cut cost and carbon together?** Routing to small models, caching, quantisation, distillation, batching, and carbon-aware scheduling.
4. **What is PUE?** Power usage effectiveness: total facility power divided by IT power; lower is better, modern AI facilities target ~1.1–1.3.
5. **How do constraints affect product decisions?** Model choice, regional deployment, rate limits, batch vs real-time design, and pricing all reflect power/compute scarcity.

## Deep dive — derivations, edge cases and decision rules

### From FLOPs to watts: the chain of conversions

Training compute for a transformer is approximated by $C \approx 6ND$ FLOPs, where $N$ is parameters and $D$ is training tokens; the factor 6 covers forward and backward passes. Turning FLOPs into energy requires hardware efficiency: if accelerators sustain $F$ FLOPs per second at power draw $P$ watts with utilisation $u$, then energy is $E = C \cdot P / (F \cdot u)$, further multiplied by facility overhead through PUE. Each term is a lever with a different owner — model architecture sets $C$, silicon sets $F/P$, scheduling sets $u$, and facility design sets PUE. Inference obeys different physics. Autoregressive decoding at small batch is memory-bandwidth-bound: each generated token streams the active weights once, so tokens per second per sequence is capped near bandwidth divided by bytes of active weights. Batching amortises that stream across sequences, shifting the bottleneck toward arithmetic and improving energy per token, at the price of latency. Prefill, by contrast, processes many prompt tokens in parallel and is compute-bound, which is why long prompts and long generations stress different resources and should be metered separately. Carbon adds a final multiplier, grid intensity in grams per kWh, which varies by region and hour by an order of magnitude; identical computation can therefore carry very different emissions.

$$
\text{emissions} = \underbrace{\frac{C \cdot P}{F \cdot u}}_{\text{IT energy}} \times \text{PUE} \times \text{grid intensity}
$$

### A serving calculation with a sensitivity check

Take a hypothetical assistant answering 40 million requests monthly, averaging 350 output tokens each — 14 billion output tokens. Suppose the serving stack delivers a million output tokens per 0.55 kWh at current batching, so monthly inference energy is about $14{,}000 \times 0.55 = 7.7$ MWh of IT energy, or roughly 9.2 MWh at PUE 1.2. At a grid intensity of 420 g/kWh, emissions are about 3.9 tonnes monthly. Sensitivity: if average output length grows to 600 tokens because a new reasoning mode is enabled by default, tokens rise to 24 billion and energy scales to about 15.8 MWh facility-wide, a 71% increase with no change in user count — product defaults are energy policy. Conversely, routing 60% of requests to a model with one-fifth the energy per token cuts total energy by roughly 48%, dwarfing what a plausible PUE improvement from 1.2 to 1.1 would save (about 8%). The ranking of levers matters: model choice and output length first, batching second, facility overhead third.

### Edge cases and accounting traps

Utilisation illusions are common: a cluster provisioned for peak load idles at night, so energy per token computed at peak efficiency understates the monthly figure severalfold. Embodied carbon — manufacturing accelerators and buildings — is excluded from operational accounting yet material for short-lived hardware. Renewable certificates purchased annually do not mean a given hour's computation ran on clean power; hourly matching is the stricter standard. Water for cooling can bind harder than electricity in arid regions. Rebound completes the picture: cheaper tokens invite longer contexts, more agents, and always-on features, so total energy can rise while efficiency per token improves — a governance choice, not a surprise.

### Decision rules

- If output tokens per request grow by more than roughly 25% after a feature launch, then re-forecast energy and cost before celebrating engagement gains.
- If a smaller model passes quality gates on at least about 60% of traffic, then routing beats facility-level optimisation as the first efficiency lever.
- If batch jobs tolerate delay, then schedule them into low-carbon hours or regions and verify with hourly grid data, not annual certificates.
- If utilisation averages below roughly 40%, then consolidate capacity or use batch APIs before buying more efficient hardware.
- If enterprise customers ask for emissions, then report methodology — PUE, grid intensity source, and whether embodied carbon is included — alongside the number.

### Sources

- Patterson et al., Carbon Emissions and Large Neural Network Training: https://arxiv.org/abs/2104.10350
- Hoffmann et al., Training Compute-Optimal Large Language Models: https://arxiv.org/abs/2203.15556

## Cheat sheet

- Power, cooling, accelerators and memory bandwidth are hard constraints.
- Inference lifetime energy dwarfs training for successful products.
- Efficiency stack: routing, quantisation, distillation, caching, batching.
- Carbon depends on grid and hour; siting/scheduling matter.
- Measure cost, latency, quality and energy per task together.
