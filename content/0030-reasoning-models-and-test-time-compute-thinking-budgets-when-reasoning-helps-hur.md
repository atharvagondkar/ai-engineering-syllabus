---
title: Reasoning models and test-time compute (thinking budgets, when reasoning helps/hurts cost/latency)
group: TRACK B — AI foundations, LLMs, RAG, agents & evals
order: 30
---
# Reasoning models and test-time compute (thinking budgets, when reasoning helps/hurts cost/latency)

> B3. LLM and foundation-model fluency [P0/L2]

## Definition
Reasoning models are LLMs trained (often with RL on verifiable problems) to generate extended internal chain-of-thought before answering. Test-time compute is the inference budget spent thinking: thinking tokens, self-consistency samples, search/verification passes. Thinking budgets cap or allocate that spend per request based on task difficulty and value.

## Intuition
Some problems need scratch paper: multi-step maths, code debugging, planning, constraint satisfaction. Others need a reflex: classification, extraction, formatting. Reasoning models trade latency and cost for accuracy on hard problems; spending thinking tokens on easy tasks burns money and time, and can even hurt — overthinking simple questions, talking itself out of correct answers, or producing verbose rationalisation.

## How it works / Formal theory
Training: RL with verifiable rewards (maths answers, code tests) plus SFT on reasoning traces teaches decomposition, backtracking, self-checking. Inference scaling: accuracy improves roughly log-linearly with thinking tokens/samples up to saturation:
```
Self-consistency: sample k chains, majority vote → accuracy ↑, cost ×k
Best-of-n with verifier: generate n, score, pick best → verifier quality caps gains
Budget forcing: minimum/maximum thinking tokens per request difficulty tier
```
Routing is the engineering core: classify request difficulty/value, allocate budget tiers (e.g., 0 / 2k / 16k thinking tokens), escalate only when confidence low or verification fails. Latency arithmetic: thinking tokens decode sequentially; 8k thinking tokens at 80 tok/s = 100 s — unacceptable interactively, fine for async analysis. Cost: thinking tokens billed as output tokens typically; a 10× thinking budget is ~10× cost. Evaluation must measure accuracy per dollar/second, not accuracy alone, on representative task mix — benchmarks of hard problems overstate reasoning value for typical product traffic dominated by easy requests.

Reasoning traces are not faithful explanations necessarily; they are computation substrate. Do not present raw traces as audit justification without verification.

## Diagram

```text
+--------------------------------+
| Request                        |
+--------------------------------+
                 |
                 v
+--------------------------------+
| Difficulty / stakes?           |
+--------------------------------+
                 |
                 v
+--------------------------------+
| Set thinking budget            |
+--------------------------------+
                 |
                 v
+--------------------------------+
| Reason + verify                |
+--------------------------------+
                 |
                 v
+--------------------------------+
| Answer within cost/latency cap |
+--------------------------------+
                 |
               `-- fail / no: block, escalate, or roll back
```

## Worked example
Hypothetical: coding assistant. Task mix: 60% autocomplete/small edits, 30% function implementation, 10% hard debugging. Non-reasoning model: pass rates 92% / 71% / 38%, latency ~2 s, cost $0.01/request avg. Reasoning model max budget everywhere: 93% / 84% / 67%, latency 25 s avg, cost $0.14/request — 14× cost, UX damage on easy tasks. Routed design: easy → fast model; medium → reasoning 2k budget; hard → reasoning 12k + test-execution verification loop. Blended: pass 92% / 82% / 65%, latency 4.1 s avg, cost $0.035/request. Routing captures most accuracy gain at quarter of naive cost. Difficulty classifier errors monitored; user override ("think harder") provided.

Product UX for reasoning needs progress signalling, cancellation, and async patterns for long thinks: show status, stream partial results where safe, allow background completion with notification for minute-scale budgets. Caching reasoning results for repeated/similar problems, and distilling reasoning traces into faster models for recurring task types, convert test-time compute into training-time investment when patterns stabilise. Budget governance — per-user/team quotas, cost dashboards by task type — prevents silent spend growth as usage scales.

Distinguish reasoning from retrieval/tool use: thinking longer does not supply missing facts; hard-but-factual tasks need grounding first, reasoning second.

Set maximum budgets as hard caps with graceful degradation: answer with best-so-far rather than timing out silently.

Report cost and latency distributions (p50/p95) alongside accuracy in every reasoning-model evaluation; means hide tail pain.

User-facing controls for effort level, where offered, need sensible defaults so most users never think about budgets.

Benchmarks should publish budget alongside score; an accuracy number without thinking-token spend is incomplete information for engineering decisions.

Routing thresholds deserve periodic recalibration as models and prices change.

## Comparisons & trade-offs
| Strategy | Accuracy on hard | Latency/cost | Fits |
|---|---|---|---|
| Fast model, no thinking | Baseline | Lowest | Classification, extraction, chat |
| Reasoning, fixed high budget | Highest | 10–50× cost, slow | Async analysis, hard problems |
| Routed budgets | Near-highest blended | Moderate | Mixed product traffic |
| Self-consistency k samples | ↑ via voting | ×k cost | Verifiable-answer tasks |
| Verifier/best-of-n | ↑ if verifier strong | ×n + verifier | Code/maths with tests |
| Tool-augmented reasoning | ↑ grounding | Tool latency | Calculation, retrieval, execution |

## Failure modes & traps
Reasoning everywhere by default; budgets set by benchmark marketing rather than task-mix economics; thinking tokens leaking into user-visible output inappropriately; latency SLOs blown by tail thinking lengths (cap and stream progress); reasoning traces trusted as explanations/audit; overthinking degrading simple tasks; cost forecasting ignoring thinking-token billing. Also evaluation only on hard benchmarks, then surprise at product-level ROI.

## Interview follow-ups
**Q1. When does reasoning help most?** Multi-step verifiable problems: maths, code, planning, logic; gains saturate with budget.
**Q2. When does it hurt?** Easy/reflex tasks: cost, latency, overthinking errors, verbosity.
**Q3. Budget routing design?** Difficulty/value classifier, tiered caps, confidence-based escalation, user override, accuracy-per-dollar evaluation.
**Q4. Self-consistency vs longer chain?** Parallel samples + vote vs sequential depth; voting suits multiple solution paths, depth suits long dependencies.
**Q5. Verifier role?** Tests/reward models select among candidates; verifier quality and gaming resistance cap system gains.

## Cheat sheet
- Reasoning = trained chain-of-thought + test-time compute spend; accuracy ~log in budget, saturating.
- Thinking tokens decode sequentially and bill as output: latency/cost arithmetic first.
- Route by difficulty/value; measure accuracy per dollar/second on real task mix.
- Self-consistency/best-of-n multiply cost; verifiers cap gains.
- Traces are computation, not faithful audit explanations.
