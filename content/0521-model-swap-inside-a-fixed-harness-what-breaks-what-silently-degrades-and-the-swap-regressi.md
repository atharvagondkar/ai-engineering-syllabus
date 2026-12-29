---
title: 'Model swap inside a fixed harness: what breaks, what silently degrades, and the swap regression protocol'
group: Latest — Dec 2026 update
order: 521
---
# Model swap inside a fixed harness: what breaks, what silently degrades, and the swap regression protocol

> L1. Agent runtime & harness engineering (2026)

## Definition

A model swap inside a fixed harness holds instructions, skills, tools, compaction, permissions and loop limits constant and changes only the underlying model. The naive expectation — better benchmark, better agent — routinely fails, because the harness was co-designed with the old model. Tool-call formats and parallelism habits differ, including formats a model was post-trained on. Compaction thresholds sized for one context window and tokenizer fire at the wrong time under another, and the summariser keeps different things. Skill-trigger descriptions tuned until one model's router fired may under- or over-trigger. Stop and no-progress behaviour calibrated to one model's step economy misfires: terser models stop early, verbose ones burn budget. Prompt scaffolding that compensated for the old model's weaknesses becomes dead weight or active harm. Portability is contested: swap-the-model claims (the seed's is hedged) against co-design evidence that leading harnesses are model-specific. The engineering answer is a swap regression protocol that measures the breakage, re-tunes only model-coupled knobs, and gates on a pre-committed delta.

> Evidence note: built from public LinkedIn posts paraphrased 2026-12-29; author claims are labelled unverified and are starting points, not authority. Worked examples use hypothetical numbers, labelled as such, unless a source is named.

## Intuition

Freezing the harness feels like a controlled experiment, and it is — but it controls for the wrong thing. You are not measuring the new model; you are measuring the fit between the new model and a harness tuned around the old one, the way a replacement part machined for one engine tells you little about its quality in another. The degradation is usually silent and concentrated: short tasks stay flat while long multi-tool tasks fall off a cliff, format retries triple, compaction summarises away constraints mid-task, a skill family stops loading. Aggregate success drops a few points and leadership concludes the model is worse. Slicing and trace diffing usually tell a different story: a handful of couplings, each fixable at the adapter or threshold layer, and a residual delta that can be priced honestly.

## How it works / Formal framework

- **Freeze, slice, then diagnose.** Same golden set and harness version, both models; slice the delta by task type, length, tool count and failure class; check sample size before believing points. Concentrated drops mean coupling, uniform drops mean capability.
- **Diff traces for format and parallelism.** Malformed arguments, schema drift, single-vs-parallel call patterns, retry counts. Fix at the adapter layer with validation and repair; track format-error rate as a swap metric.
- **Re-scale compaction to the new window.** Thresholds as fractions of window, not inherited absolute tokens; probe summary fidelity for constraint preservation; watch success sliced by task length.
- **Re-tune triggers and stop rules.** Skill-load rate per family for both models; rewrite descriptions before bodies. Turns-to-complete, early-stop and budget-exhaustion rates; stop on outcome checks, not model mannerisms.
- **Ablate compensating scaffolding, then gate.** Remove old-model workarounds one at a time on the golden set; keep only what earns its tokens. Gate on the pre-committed delta with rollback to the prior model-plus-knobs bundle.

The quantitative spine is:

$$\Delta_{\text{frozen}}=\text{success}_{\text{new, frozen}}-\text{success}_{\text{old}}\qquad \Delta_{\text{residual}}=\text{success}_{\text{new, re-tuned}}-\text{success}_{\text{old}}$$

The frozen delta prices lock-in; the residual delta after re-tuning prices the exit. Reporting only the first invites a wrong rollback; reporting only the second hides the re-tuning cost. Report both, with engineer-days.

## Diagram

```text
Freeze harness + golden set
        |
        v
Swap model, slice delta by task/length/failure
        |
        v
Trace diff: format, compaction, triggers, stop
        |
        v
Re-tune coupled knobs, ablate scaffolding
        |
        v
Gate on pre-committed delta, rollback bundle ready
```

## Worked example

Hypothetical worked example (illustrative numbers only). Golden set of 400 tasks: old model 81% success, new model 73% under the frozen harness. Slicing shows short single-tool tasks flat (88% versus 87%) while long multi-tool tasks fall from 74% to 58%. Trace diff finds format-error retries tripled on patch-style edits, compaction firing at the inherited 120k threshold although the new window is larger — summarising away constraints mid-task — and one skill family's load rate down from 92% to 61%. Re-tuning only coupled knobs (edit-format adapter, compaction threshold scaled to the new window, two skill descriptions rewritten, one obsolete scaffolding block removed) recovers success to 80% at 30% lower cost per successful task, inside the pre-committed 2-point gate. The honest report: not plug-and-play, not 'model is worse' — a 3-engineer-day re-tune with a measured residual delta, and the protocol becomes mandatory for every future swap.

## Comparisons & trade-offs

| Approach | Strength | Weakness | When it wins |
|---|---|---|---|
| Frozen harness, accept or rollback | Clean measurement of fit, zero re-tune cost | Confuses fit with quality; wrong verdicts both ways | As a diagnostic column, never the verdict |
| Swap regression protocol (re-tune + gate) | Measured residual delta, priced exit, rollback ready | Golden set, shadow replay and re-tune time | Production swaps and deprecations |
| Fork harness per model | Each co-design optimised | Every change made twice; portability quietly dies | Genuinely different long-term workloads |
| Adapter layer only | Cheap format translation | Misses compaction, trigger and stop couplings | First step, rarely sufficient alone |

Author-cited swap benchmarks from social posts are starting points, not evidence: replicate on your harness, your tasks and your models, or label the figure unverified in every document that repeats it.

## Failure modes & traps

- Declaring the new model worse from a frozen-harness result; you measured co-design fit.
- Re-tuning prompts ad hoc until the golden set recovers, with no pre-committed gate — overfitting dressed as portability.
- Inheriting absolute token thresholds across models with different windows and tokenizers.
- Watching only final success while format retries, compaction timing and skill-load rates shift underneath.
- Judging the swap on price per token while turns, retries and interventions quietly multiply.

## Interview follow-ups

**1. How do you separate capability from harness fit cleanly?**
Two-by-two: both models under frozen and minimally re-tuned harnesses, same eval set. Frozen column measures fit; re-tuned column approximates capability in your system.

**2. Which layers are genuinely portable?**
Instructions, skill bodies, evals, traces and policy mostly travel; formats, thresholds, triggers, stop calibration and scaffolding are coupled. Name layers in every claim.

**3. Leadership wants rollback today. What do you ship?**
Rollback the default route, keep the candidate in shadow, time-box sliced diagnosis and re-tune estimate. Rollback is routing, not a verdict.

**4. What do you log permanently to make swaps cheap?**
Model-plus-knob bundle version per request, skill-load and compaction events, format-error counts, stop reason and outcome — next diagnosis becomes a query.

**5. How often run swap drills when not swapping?**
On deprecation notices and per major release cycle, against one alternate model, to keep the exit ramp real and priced.

## Mastery check

- Slice a swap delta and attribute it to format, compaction, trigger, stop or scaffolding couplings from traces.
- Re-scale thresholds and re-tune descriptions without touching portable layers.
- Run the two-by-two frozen/re-tuned comparison and report both deltas with effort.
- Write the swap regression protocol with pre-committed gate and rollback bundle.

## Sources

- Prince Goutam, 2026-12-24, seed post: agent as a whole system, 10 components, hedged model-swap claim — https://lnkd.in/p/dXjWMdHW (author claims unverified)
- Handle quandang13 (display name unverified), 2026-04-17, counter-argument: harnesses are model co-designs, not portable — https://www.linkedin.com/posts/quandang13_someone-told-me-you-need-to-read-the-output-activity-7450841852896862208-z-xu (author claims unverified; cited benchmark figure not independently verified)
- Brij Pandey, 2026-05-26, harness-vs-model 10 components (components image-only, not text-verified) — https://www.linkedin.com/posts/brijpandeyji_%F0%9D%97%AC%F0%9D%97%BC%F0%9D%98%82%F0%9D%97%BF-%F0%9D%97%AE%F0%9D%97%B4%F0%9D%97%B2%F0%9D%97%BB%F0%9D%98%81-%F0%9D%97%B6%F0%9D%98%80%F0%9D%97%BB%F0%9D%98%81-%F0%9D%98%81%F0%9D%97%B5%F0%9D%97%B2-%F0%9D%97%BA%F0%9D%97%BC-activity-7465055310014193664-W-LX (author claims unverified)
- Re-verify fast-changing vendor, library and pricing claims against primary documentation; treat reported numbers as author claims until replicated on your own workload and model.
