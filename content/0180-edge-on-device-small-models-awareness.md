---
title: Edge/on-device small models awareness
group: TRACK C — AI Engineering (builder track)
order: 180
---
# Edge/on-device small models awareness

## Definition
Edge/on-device small models run inference locally on phones, laptops, browsers, or embedded hardware, using compact models (roughly 0.5B–8B parameters, quantised) and device accelerators (NPUs, GPUs, CPU SIMD). Awareness covers the constraints — memory, thermal limits, battery, model download size — and the benefits: privacy, offline operation, zero marginal cost, and low latency for small tasks. It complements rather than replaces cloud models, typically in hybrid designs.

## Intuition
A pocket calculator does not compete with a supercomputer; it wins by being present, instant, and private for arithmetic. On-device models similarly win for autocomplete, classification, summarising notifications, or voice commands on a plane — tasks where sending data to a cloud is slow, costly, or unacceptable, and where a small model's quality suffices. The art is knowing which tasks those are.

## How it works / Formal theory
Constraints arithmetic first: a 3B model at INT4 is ~1.7GB of weights; plus KV cache and runtime overhead, it must fit alongside the OS and app in device RAM, download over real networks, and update without enraging users. Decode speed is bandwidth-bound: phone memory bandwidth of tens of GB/s yields perhaps 10–40 tokens/sec for small quantised models — adequate for short outputs, painful for essays. Frameworks: llama.cpp/GGUF, MLC, ExecuTorch, Core ML, TensorFlow Lite / MediaPipe, ONNX Runtime, and browser WebGPU runtimes. Quantisation (INT4/INT8), distillation, and speculative tricks matter more here than anywhere.

```text
fit check: weights + KV cache + runtime < safe RAM budget
speed:     tokens/sec ≈ memory_bandwidth / weight_bytes_read_per_token
thermal:   sustained inference throttles; design for bursts
hybrid:    on-device for routine/private, cloud escalation for hard cases
```

Privacy is architectural: data never leaves the device, easing regulation and user trust — but telemetry and quality monitoring become harder, since you cannot inspect inputs.

## Diagram

```text
  phone/laptop: [small model INT4 ~1-4B] --> instant, offline, private
        | hard query / low confidence (with consent)
        v
  cloud: [large model] --> answer synced back
  constraints: RAM, battery/thermal, app size, update cadence,
               quality ceiling vs privacy + zero marginal cost
```

## Worked example
Hypothetical: a notes app adding on-device summarisation with a distilled 1.5B INT4 model (~0.9GB download). On recent phones it summarised a 600-word note in about 4 seconds offline; quality rated acceptable for personal notes, below cloud frontier quality on nuance. Cloud escalation offered for long documents. Benefits: zero per-use cost, works in airplane mode, notes never leave the device — a marketing and privacy win. Costs: 0.9GB install size hurt conversion on low-storage devices, older phones throttled after repeated runs, and model updates required app-release coordination.

## Comparisons & trade-offs
| Dimension | On-device | Cloud API |
|---|---|---|
| Privacy | Data stays local | Data leaves device |
| Latency | No network; device-bound speed | Network + queue + big-model speed |
| Marginal cost | ~Zero per use | Per-token forever |
| Quality ceiling | Small-model limits | Frontier models |
| Availability | Offline-capable | Needs connectivity |
| Updates | App/model downloads, fragmentation | Instant, central |
| Observability | Limited, privacy-preserving | Full traces |

## Failure modes & traps
Testing only on flagship devices while users run three-year-old phones with less RAM and aggressive thermal throttling. Download size killing install conversion. Battery drain from background inference surprising users. Quality evaluated on desktop builds that differ numerically from device quantised builds. No escalation path when the small model is out of its depth. Model files as an attack or extraction surface, and licence terms for redistributing weights. Fragmentation across OS versions, NPUs, and runtimes multiplying QA. And privacy claims undermined by telemetry that quietly ships prompts home.

## Interview follow-ups
**Q: Which tasks suit on-device?** A: Short, routine, privacy-sensitive, offline-valuable tasks where small-model quality passes evals: classification, autocomplete, redaction, simple summarisation.
**Q: Key constraints?** A: RAM, download size, memory bandwidth (token rate), thermals, battery, and device fragmentation.
**Q: Hybrid design pattern?** A: On-device first with confidence checks, cloud escalation for hard cases, clear user signalling about what leaves the device.
**Q: How do you evaluate?** A: On representative device tiers, quantised builds, quality plus latency/thermal/battery measurements.
**Q: Update strategy?** A: Versioned model downloads separate from app releases where allowed, staged rollout, rollback, size budgets.

## Implementation notes
Define a device-tier matrix from your actual user base and set minimum specs honestly; a feature that only works on flagships should say so. Budget model size against install conversion and storage complaints, and consider on-demand download with clear consent. Design interactions for burst inference: short outputs, progress indication, cancellation. Keep prompts and tasks narrow — small models reward constrained scope and structured outputs. Build privacy-preserving quality signals: opt-in feedback, aggregate success metrics, on-device evaluation suites run in CI across device farms. Plan the escalation contract with cloud models, including what data may leave and how users are informed. Treat model updates as releases with staged rollout and kill switches. Finally, revisit annually: device silicon and small-model quality improve quickly, moving tasks across the on-device boundary each cycle.

Accessibility and language coverage deserve explicit testing on-device: small models often degrade first on minority languages, dialects, and atypical speech or text, and local deployment removes the option of quietly routing those users to a bigger model unless hybrid escalation is designed in. Measure quality per language and demographic slice on the quantised device build. Similarly, safety behaviour — refusals, self-harm handling, medical caution — must be evaluated on the small model itself, not inherited by assumption from its teacher. A private, offline assistant that fails safety cases is worse than no assistant, because nobody can observe or patch it quickly.

## Deep dive — derivations, edge cases and decision rules

On-device feasibility is three inequalities. Memory: weights plus KV cache plus runtime must fit a safe RAM budget that leaves room for the OS and the rest of the app, since mobile operating systems kill processes that exceed per-app limits. Speed: decode streams all weights per token, so tokens/s is bounded by memory bandwidth divided by weight bytes; prefill, being compute-bound, is bounded by accelerator FLOPs and usually feels fast by comparison. Energy: sustained inference draws watts from a battery of perhaps 15 Wh, so minutes of continuous generation are a visible percentage of charge, and thermal throttling cuts bandwidth and clocks after sustained load. A model that demos well for thirty seconds may be unusable at minute five.

$$W + KV + R \le RAM_{\text{safe}}, \qquad \text{tok/s} \le \frac{BW}{W}, \qquad E_{\text{task}} \approx P_{\text{sustained}} \times \frac{\text{output tokens}}{\text{tok/s}}$$

Quantisation relaxes the first two inequalities simultaneously: INT4 quarters weight bytes versus FP16, roughly quadrupling the bandwidth-bound token rate and shrinking download size, at some quality cost. KV cache grows with context length and can rival weights for small models at long context, so context caps are a memory feature, not just a quality choice. Neural accelerators help prefill and matrix work but do not repeal the bandwidth bound on decode.

Hypothetical worked example: a 4B model at INT4 with group overhead occupies about 2.3 GB. On a phone with effective memory bandwidth of 50 GB/s, the decode ceiling is $50/2.3 \approx 22$ tokens/s before overhead; realistically 15 tokens/s. A 200-token summary then takes about 13 s of decode — acceptable with progress UI, poor for chat. Sensitivity: a 1.5B INT4 model at about 0.9 GB raises the ceiling to $50/0.9 \approx 56$ tokens/s, realistically 35, finishing the same summary in under 6 s, if its quality passes evals. On a budget device with 25 GB/s bandwidth, the 4B model falls to roughly 7 tokens/s and the summary takes about 29 s, likely failing the product bar. Energy: at 4 W sustained, the 13 s task uses $4 \times 13 = 52$ J, about 0.014 Wh, or roughly 0.1% of a 15 Wh battery per task — negligible occasionally, material at a hundred tasks a day. Device tier, not average hardware, decides viability.

Edge cases: thermal throttling after repeated runs, invisible in single-run benchmarks. Download size suppressing install conversion on low-storage devices. Numerical differences between desktop evaluation builds and device quantised builds. Minority-language and safety behaviour degrading on the small model with no server-side observability to catch it. Model files being extracted or tampered with, and licence terms restricting weight redistribution. OS background limits killing long inference when the app is backgrounded.

Decision rules: (1) Ship on-device only if weights plus KV plus runtime fit within about 50% of the minimum supported device's RAM. (2) Require measured decode of at least 10 tokens/s on the lowest device tier for interactive use; below that, restrict to short classification-style outputs or escalate to cloud. (3) Cap download size against conversion data; prefer on-demand download with consent above roughly 500 MB. (4) Evaluate quality, safety and language slices on the actual quantised device build, per device tier. (5) Design hybrid escalation with explicit consent and signalling for anything leaving the device, and stage model updates with rollback like app releases.

Hybrid escalation needs a contract, not just a fallback call. Specify which data may leave the device, how the user is told, what happens offline when escalation is impossible, and how answers from the two models are presented so users are not confused by quality shifts mid-conversation. Confidence signals from small models are weak, so escalation triggers often work better on task features — document length, language, requested action — than on self-reported certainty. Logging escalation rates in aggregate, privacy-preservingly, tells you whether the on-device model is actually carrying its intended share of traffic.

### Sources
- [ExecuTorch documentation](https://pytorch.org/executorch/stable/)
- [llama.cpp repository](https://github.com/ggml-org/llama.cpp)

## Cheat sheet
- Small quantised models; fit = weights + KV + runtime within RAM.
- Token rate bounded by memory bandwidth; design for short bursts.
- Wins: privacy, offline, zero marginal cost. Loses: quality ceiling, fragmentation.
- Hybrid with cloud escalation is the usual answer.
- Test on real device tiers incl. thermals and battery.
