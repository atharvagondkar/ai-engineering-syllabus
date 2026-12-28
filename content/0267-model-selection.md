---
title: Model selection
group: Latest — Dec 2026 update
order: 267
---
# Model selection

> L6. Models, post-training & inference (2026)

## Definition
Model selection is choosing, for a defined task distribution, the model (or cascade of models) that meets quality, latency, cost, licence, data-residency and operability constraints with evidence from your own evaluation set — not from public leaderboards. Candidates span frontier closed APIs, open-weight models you self-host, and small specialised models (classifiers, extractors, distilled students) that may not be general chat models at all.

## Intuition
Think of it as procurement under uncertainty. A frontier model is a superb generalist contractor: expensive per hour, available instantly, but you cannot inspect or move them. An open-weight model is hiring in-house: fixed GPU cost, full control, you own uptime and upgrades. A small specialised model is a trained clerk for one form type: narrow, fast, cheap, and often more accurate on that form than the generalist because it never improvises outside its remit. Most production systems end up tiered: small model for the 80% routine traffic, frontier for hard or low-confidence cases.

## How it works
Start from constraints that eliminate candidates before quality is even measured: data residency (must inference stay in a region or VPC?), licence (some open-weight licences restrict commercial use, MAU thresholds, or derivative models), modality, context length actually needed (measure your p95 prompt, not the brochure maximum), tool-calling and structured-output reliability, and rate limits at peak. Then run a bake-off: a frozen golden set of 200–1,000 representative cases including edge and adversarial slices, identical prompts adapted minimally per model, scored by task metric plus guardrails (refusal rate, format validity, citation accuracy). Measure latency as time-to-first-token and total generation time at your output length, and cost per successful task, not per token.

```
cost_per_success = (input_tokens*price_in + output_tokens*price_out
                    + retries*call_cost + human_review_rate*review_cost)
                   / task_success_rate
latency_budget   = TTFT + output_tokens / decode_tokens_per_sec
```

Self-hosting maths differs: a GPU instance is a fixed hourly cost, so unit cost falls with utilisation and rises sharply at low traffic or when you provision for peaks. Include engineering cost: serving, quantisation, monitoring, on-call. A model that is 2% better but doubles p95 latency may lose in a voice or autocomplete product and win in overnight batch analysis. Record the decision, the eval version, and the re-evaluation trigger (new model release, price change, drift) in a model inventory.

## Diagram

```text
  model selection:
  requirements: task quality, latency, context, modalities,
  data residency, cost ceiling, licence
        |
        v
  shortlist --> [bake-off on golden set: quality slices,
                 p95 latency, cost/1k tasks, failure modes]
        --> pick per route (small default, large escalation)
  re-run on every major model release; switching cost is real
```

## Worked example (hypothetical)
Hypothetical: a support-ticket triage service handling 50,000 tickets/day, average 800 input and 120 output tokens. Frontier API at $3/$15 per million tokens costs (800*3 + 120*15)/1e6 = $0.0042 per ticket, about $210/day, with 96% routing accuracy on the golden set. A self-hosted 8B open-weight model on one GPU at $1.20/hour costs $28.80/day at full use but scores 91%; a fine-tuned 1B classifier costs near-zero marginal compute and scores 93% on routing alone because routing is classification, not generation. The chosen design: classifier first, frontier only when classifier confidence is below 0.7 (hypothetically 12% of tickets), giving blended accuracy 95.5% at roughly $30/day. The saving funds human review of low-confidence cases, which lifts effective accuracy above frontier-only.

## Comparisons & trade-offs
| Option | Strength | Weakness | Wins when |
|---|---|---|---|
| Frontier closed API | Best reasoning, zero ops, fast iteration | Per-token cost, data leaves boundary, version churn | Hard tasks, low/medium volume, speed to market |
| Open-weight self-hosted | Residency, customisation, predictable fixed cost | GPU ops, capacity planning, weaker peak capability | High steady volume, strict residency, fine-tuning |
| Small specialised | Cheapest, fastest, deterministic-ish | Narrow scope, needs labelled data | Classification, extraction, routing, guardrails |
| Cascade/router | Best cost-quality frontier | Routing errors, two systems to eval | Mixed difficulty traffic |

## Failure modes & traps
Selecting on MMLU-style scores that do not resemble your task; contamination and saturation make public benchmarks weak predictors. Evaluating with prompts tuned for one model and copied verbatim to others, penalising models with different conventions. Ignoring output-token inflation: a reasoning model that thinks for 4,000 tokens can cost more than a pricier-per-token model that answers in 300. Forgetting licence and acceptable-use review until legal blocks launch. Pinning an API model alias that silently updates, changing behaviour without a release. Optimising average quality while a critical slice (one language, one document type) fails badly.

## Interview follow-ups
**Q: How do you run a fair bake-off?** A: Frozen golden set stratified by slice, same scoring rubric, per-model prompt adaptation logged, blind human spot-checks, report quality, p50/p95 latency, cost per success and failure taxonomy per model; pre-register the decision threshold so results are not rationalised afterwards.
**Q: When does self-hosting beat an API on cost?** A: When sustained utilisation is high enough that fixed GPU cost divided by throughput undercuts per-token pricing, including ops headcount; at spiky low volume the API usually wins despite higher unit price.
**Q: What if the best model fails data-residency rules?** A: It is eliminated, not traded off; use regional endpoints, VPC deployment, or open-weight in-region, and document the constraint for auditors.
**Q: How often do you re-evaluate?** A: On trigger events — new releases, price changes, drift alerts, task change — with the same golden set plus fresh production samples, shadow-mode first.
**Q: Why might a smaller model beat a frontier model?** A: Fine-tuned on narrow in-distribution data it has less variance, faster responses, and no tendency to over-elaborate; capability beyond the task adds cost and failure surface.

## Deep dive — derivations, edge cases and decision rules

### Break-even volume and cascade expectations

Self-hosting converts variable per-token pricing into fixed capacity cost plus a smaller variable component. If monthly fixed cost is $F$, API cost per task is $a$, and self-hosted variable cost per task is $v$, the break-even volume is $F/(a-v)$, provided quality and success rates are comparable. Below that volume, idle GPUs dominate; above it, utilisation turns fixed cost into an advantage. Peak-to-average traffic ratio matters because capacity must serve peaks or queue them, so average utilisation can look healthy while p95 latency fails every morning.

$$
N^{*}=\frac{F}{a-v}, \qquad E[C_{\mathrm{cascade}}]=(1-e)C_{\mathrm{small}}+e\left(C_{\mathrm{small}}+C_{\mathrm{large}}\right)
$$

In a cascade, $e$ is the escalation fraction. The small model is paid for every task, including escalated ones, unless routing happens before generation from cheap features. Expected quality similarly depends on which tasks escalate, not merely how many. A confidence score that escalates easy but unusual-looking cases while retaining confidently wrong cases produces poor economics and poor quality. Calibration of that confidence on the production distribution is therefore part of model selection. Licence, residency, and deletion guarantees are constraints rather than weighted preferences; a model failing them should not re-enter through a high quality score. Switching costs include prompt retuning, eval reruns, safety review, and operational runbooks, so a tiny benchmark lead rarely justifies migration by itself.

### A second, quantified scenario

Suppose a document-routing workload reaches 9 million tasks per month. An API option costs $0.011$ dollars per task at $93\%$ success. A self-hosted fleet costs $18{,}000$ dollars monthly in fixed GPU and platform expense, plus $0.002$ dollars variable cost per task. Break-even volume is $18{,}000/(0.011-0.002)=2$ million tasks monthly. At 9 million tasks, self-hosted unit cost is $18{,}000/9{,}000{,}000+0.002=0.004$ dollars per task, comfortably below the API. Sensitivity reverses at low volume: at 1 million tasks, unit cost becomes $0.020$ dollars, nearly double the API, before counting engineering time. A cascade changes the comparison again. If a small model costs $0.0015$ dollars, escalation to the API occurs for $18\%$ of tasks, and escalated tasks pay both models, expected cost is $0.0015+0.18(0.011)=0.00348$ dollars per task. If escalation drifts to $40\%$ after a document-format change, expected cost rises to $0.0059$ dollars, still cheap but with a very different margin and latency profile.

### Selection errors that survive bake-offs

Golden sets collected from last year's product can miss new modalities, languages, or adversarial behaviour. Prompt adaptation may be unequal: one candidate receives weeks of tuning while another is judged on a copied prompt. Output length differences distort cost and latency comparisons, particularly with reasoning models. Rate limits and regional capacity can make the winning API unavailable at peak. Open-weight models shift risk to patching, serving vulnerabilities, and hardware procurement. Small specialised models can fail abruptly outside their training distribution, whereas frontier models degrade more gracefully. Vendor roadmaps matter too: deprecated snapshots, changed safety filters, and revised pricing can invalidate a decision within a quarter. A model inventory with review triggers prevents the original bake-off from becoming permanent folklore.

### Rules for making the choice defensible

- If sustained volume is under half the calculated break-even point, then choose elastic APIs unless residency or licence constraints forbid them.
- If escalation fraction exceeds $35\%$ in a cascade, then re-evaluate whether the small model is actually carrying the workload or merely adding a toll booth.
- If two candidates differ by under two quality points on the golden set, then decide on cost per success, latency, operability, and slice failures.
- If a critical slice trails the headline score by over five points, then require routing, fine-tuning, or human review for that slice before launch.
- If provider pricing, snapshot availability, or safety behaviour changes, then rerun the frozen bake-off before renewing the selection.

### Sources

- [Llama 2: Open Foundation and Fine-Tuned Chat Models](https://arxiv.org/abs/2307.09288)
- [Mistral 7B](https://arxiv.org/abs/2310.06825)

## Cheat sheet
- Eliminate on residency, licence, modality, context, rate limits first; rank on quality second.
- Metric: cost per successful task, p95 latency at real output length, slice-level quality.
- Golden set 200–1,000 cases minimum for a launch decision; stratify, include adversarial slices.
- Cascade pattern: cheap model + confidence threshold + frontier escalation.
- Pin exact model versions; re-run bake-off on releases, price or drift triggers.
