---
title: Anthropic's five agent workflow patterns as a design taxonomy
group: TRACK C — AI Engineering (builder track)
order: 458
---
# Anthropic's five agent workflow patterns as a design taxonomy

> C6. Agent engineering [P1/L3]

## Definition

Anthropic's five agent workflow patterns — prompt chaining, routing, parallelisation, orchestrator-workers, and evaluator-optimiser — form a design taxonomy for building language-model systems in which control flow is largely predetermined by code rather than chosen freely by the model at each step. They sit between a single augmented model call (retrieval, tools, memory) and a fully autonomous agent that plans and revises its own trajectory in a loop. The taxonomy's value is diagnostic: given a task, you can name which pattern fits, what guardrails it needs, and what it costs in latency, tokens, and reliability, instead of defaulting to an autonomous agent because the task sounds complex.

## Intuition

Each pattern answers a different structural question. Prompt chaining: the task decomposes into fixed sequential steps, each easier than the whole. Routing: inputs fall into categories that deserve different handling. Parallelisation: independent sub-tasks or independent opinions can run at once. Orchestrator-workers: the sub-tasks cannot be enumerated in advance, so a lead model decomposes dynamically and delegates. Evaluator-optimiser: quality improves through critique and revision against clear criteria. The recurring lesson is that workflows trade flexibility for predictability. A fixed chain cannot wander, but also cannot adapt; an autonomous agent can adapt, but its cost and failure modes are harder to bound. Start with the simplest pattern that passes evaluation, and add autonomy only where evidence demands it.

## How it works / Formal theory

Prompt chaining runs steps $s_1 \rightarrow s_2 \rightarrow \dots \rightarrow s_n$, optionally with programmatic gates between steps that validate output and branch or abort. Reliability compounds multiplicatively: if each step succeeds independently with probability $p_i$, end-to-end success is $\prod_i p_i$, so five steps at 95 per cent each yield about 77 per cent overall. Gates, retries with feedback, and making steps individually verifiable are how chains stay reliable. Latency is additive, so chains suit tasks where accuracy dominates speed.

Routing classifies an input and dispatches it to a specialised prompt, model, or tool set. Its economics are attractive: cheap models handle easy categories, expensive models handle hard ones. Expected cost is $\sum_k P(route_k) \cdot c_k$, and the design variables are classifier accuracy and the cost of misrouting. A misrouted hard query to a weak model fails silently, so routing needs confidence thresholds and a fallback route.

Parallelisation has two forms. Sectioning splits a task into independent parts run concurrently; voting runs the same task multiple times and aggregates, for example by majority or by a judge. Sectioning cuts latency towards the slowest branch rather than the sum. Voting improves reliability when errors are partly independent: with three voters each correct with probability 0.8 independently, majority correctness is $0.8^3 + 3 \times 0.8^2 \times 0.2 = 0.896$. The independence assumption is the catch; identical prompts on the same model produce correlated errors, so diversity of prompt, model, or retrieved evidence matters.

Orchestrator-workers keeps a central model that breaks a task into sub-tasks at runtime, delegates to worker models, and synthesises results. It fits open-ended work such as research or multi-file code changes where sub-tasks emerge from findings. Its risks are unbounded fan-out, duplicated work, and synthesis that papers over worker disagreement; guardrails include worker budgets, result schemas, and explicit coverage checks.

Evaluator-optimiser pairs a generator with an evaluator that critiques output against criteria, looping until acceptance or an iteration cap. It works when criteria are articulable and evaluation is easier than generation — translation nuance, code passing tests, structured extraction. Each loop adds cost and latency, and a weak evaluator can degrade output by demanding spurious changes, so the loop needs a stopping rule and preferably an evaluator grounded in tests, rubrics, or retrieved facts rather than taste alone.

Patterns compose: a router may send documents into a chain, one step of which parallelises extraction, with an evaluator-optimiser polishing the final artefact. Composition multiplies both capability and the surfaces needing evaluation, so each joint should have a contract: schema, timeout, budget, and fallback.

## Diagram

```text
Chaining:     [Step1] -> gate -> [Step2] -> gate -> [Step3]
Routing:      Input -> [Classifier] -+-> [Cheap model]
                                      +-> [Frontier model]
                                      +-> [Specialist tools]
Parallel:     Input -+-> [Worker A] -+
                     +-> [Worker B] -+-> [Aggregate]
                     +-> [Worker C] -+
Orchestrator: [Lead] -> decomposes -> [Workers...] -> [Synthesise]
Evaluator:    [Generate] -> [Evaluate] -> pass? done : revise (loop)
```

## Worked example

Hypothetical numbers. A document-processing task arrives at 10,000 documents per day. Option one, a single frontier-model call per document at USD 0.05, costs USD 500 daily with, say, 90 per cent acceptable output. Option two, routing: a classifier costing USD 0.001 sends 70 per cent of simple documents to a small model at USD 0.008 and 30 per cent to the frontier model. Expected cost per document is 0.001 + 0.7 × 0.008 + 0.3 × 0.05 = USD 0.0216, about USD 216 daily, a saving of roughly 57 per cent, provided misrouting stays low. Option three adds an evaluator-optimiser only on the frontier route: evaluation at USD 0.01 plus revision on 30 per cent of those documents at USD 0.05 adds 0.3 × (0.01 + 0.3 × 0.05) = USD 0.0075 per document overall, taking the total to about USD 291 daily. Whether that premium is justified depends on measured quality gain on the hard slice, not on intuition. Latency also differs: routing adds a classification hop, chaining adds sequential steps, and parallel sectioning could cut wall-clock time while raising token spend. The disciplined move is to implement the cheapest pattern, evaluate per slice, and add structure exactly where failures concentrate.

## Comparisons & trade-offs

| Pattern | Control flow | Latency | Cost profile | Reliability lever | Typical failure |
|---|---|---|---|---|---|
| Prompt chaining | Fixed sequence | Additive | Sum of steps | Gates between steps | Compounded step errors |
| Routing | Classifier dispatch | One extra hop | Cheap for easy inputs | Confidence fallback | Silent misrouting |
| Parallelisation | Concurrent branches | Slowest branch | Multiplies calls | Voting / aggregation | Correlated errors |
| Orchestrator-workers | Dynamic decomposition | Variable | Fan-out dependent | Budgets, schemas | Runaway delegation |
| Evaluator-optimiser | Critique loop | Iterations × step | Loop dependent | Rubric / tests | Weak evaluator degrades output |

## Failure modes & traps

Reaching for an autonomous agent when a chain would pass, then inheriting unbounded cost and hard-to-reproduce failures. Building chains whose steps cannot be individually evaluated, so quality problems cannot be localised. Routing without measuring misroute cost. Voting with near-identical prompts and claiming independence. Orchestrators with no worker budget or coverage check. Evaluator loops with no iteration cap or with an evaluator weaker than the generator. Finally, composing patterns without contracts at the joints, so schemas drift and errors surface far from their cause. The taxonomy is a menu of trade-offs, not a maturity ladder: more autonomy is not more advanced.

## Interview follow-ups

**1. When does a workflow beat an autonomous agent?** When the task structure is knowable in advance, outputs must be predictable and auditable, and evaluation shows the fixed flow passes; autonomy earns its cost only where sub-tasks genuinely emerge at runtime.

**2. A five-step chain underperforms a single call. Why?** Compounded errors: each step's failures multiply, and intermediate representations may discard information. Add gates, verify steps individually, or collapse steps.

**3. How do you set a routing threshold?** Measure classifier confidence against downstream success and cost per slice; route to the expensive path when expected failure cost exceeds the saving, and monitor misroute rate in production.

**4. Voting did not improve accuracy. Diagnose.** Errors are likely correlated — same model, same prompt, same evidence. Diversify prompts, models, or retrieval, or use a judge with additional information.

**5. When is evaluator-optimiser the wrong pattern?** When criteria cannot be articulated or checked more reliably than generation itself; the loop then adds cost and may degrade output. Prefer tests, retrieval grounding, or human review.

## Mastery check

- Re-architect one task into each applicable pattern and state cost, latency, and failure mode for each.
- Compute end-to-end reliability for a chain and majority-vote reliability under stated independence assumptions.
- Justify the simplest pattern that passes a defined evaluation, and name the evidence that would force more autonomy.
- Specify guardrails per pattern: gates, thresholds, budgets, iteration caps.

## Sources

- Sreevani Pedaballi, LinkedIn post: https://www.linkedin.com/posts/sreevani-pedaballi-81736516_ai-agenticai-llm-activity-7461612132808413185-2rYu
