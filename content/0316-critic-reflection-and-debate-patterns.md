---
title: Critic, reflection and debate patterns
group: Latest — Dec 2026 update
order: 316
---
# Critic, reflection and debate patterns

## Definition

Critic and reflection patterns add a review loop around generation: a model produces a draft, a critic (the same model in a fresh role, or another agent) attacks it against criteria, and the author revises. Debate extends this to multiple agents arguing opposing positions over rounds, with a judge selecting or synthesising the answer. All three trade extra compute for quality — and all three can also amplify shared errors, since critics and debaters often share the same base model and its misconceptions.

## Intuition

A writer with a tough editor improves; a writer whose editor shares all their blind spots just gets longer drafts. Reflection works when the critic has something the author lacked: explicit criteria, retrieved evidence, tool results, or a genuinely different perspective. Without that asymmetry, self-critique degenerates into the model politely agreeing with itself in more words, or worse, talking itself out of a correct answer.

## How it works / Formal theory

Reflection loop: draft → critique against named criteria (factual claims cited? edge cases handled? format valid?) → revise → optionally re-critique, capped at 1–3 rounds; gains flatten fast and can reverse as the model over-edits. Debate: N agents (often 2–3) generate answers, read each other's, rebut over R rounds, then a judge picks the best or synthesises. Cost scales roughly as N×R model calls plus judging, so the honest metric is accuracy gain per dollar and per second versus spending the same compute on a stronger single model or self-consistency sampling.

```text
reflection: draft_0 -> critique(criteria) -> draft_1 -> ... cap rounds <= 3
debate cost ≈ N agents x R rounds x tokens + judge
report: Δaccuracy / Δcost  vs  single strong model, vs self-consistency(k)
correlated-error risk: same base model => debaters share misconceptions,
majority can be confidently wrong together
```

Where it reliably helps: tasks with verifiable criteria (code with tests, maths with checkable steps, extraction against schema), and adversarial review (security critique, policy violation hunting) where the critic's job is finding faults, not confirming quality.

## Diagram

```text
+--------------------------------------------------------------------+
| Critic, reflection and debate patterns                             |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 1. Critic needs criteria/tools/evidence asymmetry, else it         |
| applauds itself                                                    |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 2. Cap reflection at 1-3 rounds                                    |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 3. Debate cost NxR + judge; report accuracy per dollar             |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 4. Same-model debaters share misconceptions                        |
+--------------------------------------------------------------------+
                                  |
  feedback: measure -> fix -> re-run (back to step 1) ----+
```


## Worked example

Hypothetical: debate on 20 hard reasoning questions, 3 agents × 2 rounds + judge, versus one strong model answering once. Single model: 13/20 correct, cost ₹18, 20 seconds. Debate: 15/20, cost ₹140, 95 seconds — accuracy +10 points at 7.8× cost. Self-consistency with 5 samples and majority vote: 14/20 at ₹90. On a different hypothetical set where all agents share a training-data misconception, debate goes 11/20 — worse than single — because two agents confidently reinforce the wrong premise and out-argue the correct one. Decision: deploy debate only for high-value, verifiable questions; use reflection with test-based criteria for code; skip both for routine queries.

A disciplined evaluation protocol: fix a labelled set of at least 50–100 representative tasks, run single-model, reflection, debate and self-consistency variants at matched budgets, and plot accuracy against cost rather than reporting a single winner. Include tasks where the base model is known to hold a misconception, because that slice reveals correlated-error amplification that averages hide. Re-run the comparison whenever the base model changes; a pattern that paid off against a weaker model often becomes pure overhead once the single model improves.

## Comparisons & trade-offs

| Pattern | Extra calls | Helps most | Main risk |
| --- | --- | --- | --- |
| Self-reflection (same context) | 1–2 | Format, obvious omissions | Agreeing with itself |
| Critic with criteria/tools | 2–4 | Verifiable tasks, fault-finding | Critic false alarms, over-editing |
| Multi-agent debate + judge | 6–15 | Hard reasoning, contested answers | Correlated errors, cost blow-up |
| Self-consistency sampling | k samples | Reasoning with majority signal | Majority shares misconception |
| Stronger single model | 1 | General quality | Price/latency of frontier tier |

## Failure modes & traps

- **Critique without criteria:** "improve this" produces churn, not improvement.
- **Over-reflection:** round 4 rewrites a correct answer into a wrong one; cap rounds and keep the best-scored draft.
- **Debate theatre:** agents performing disagreement while sharing the same wrong premise; judge picks the most fluent, not the most correct.
- **Cost denial:** reporting accuracy gain without cost/latency multiple.
- **Judge bias:** judges favour longer, more confident, first-presented answers; randomise order and score against criteria.
- **Reflection as security:** a critic prompt is not a guardrail; jailbroken authors produce jailbroken critiques.

## Interview follow-ups

**Q1. When does reflection actually help?** When the critic has asymmetric advantage: explicit criteria, tools, retrieved evidence or test results. Pure self-review in the same context adds little beyond format fixes.

**Q2. Debate or self-consistency?** Measure both on your eval: debate adds rebuttal, self-consistency adds independent samples. Report accuracy per dollar; often sampling wins.

**Q3. How do you stop over-editing?** Round cap, keep best draft by criteria score, and require the critic to cite a specific defect before a revision is accepted.

**Q4. What breaks debate?** Correlated misconceptions across same-model debaters and a biased judge. Mitigate with diverse models, evidence requirements and criteria-based judging.

**Q5. Where would you deploy a critic in production?** Fault-finding gates: security review of generated code, policy checks on drafts, citation verification — places where finding one defect pays for many calls.

## Deep dive — derivations, edge cases and decision rules

Debate helps when agents bring partially independent evidence and harms when they mainly exchange confidence. Model each agent's log-odds for the correct answer as signal plus noise. If $n$ agents have pairwise error correlation $\rho$, the effective number of independent voices is far below $n$; averaging correlated opinions sharpens certainty without adding information. A judge who sees fluent consensus then mistakes agreement for evidence. Reflection has the same structure over time: a critic can correct slips it can detect, but repeated self-critique on a misconception produces increasingly polished wrong answers. The gain therefore depends on new information per round — retrieved evidence, tool results, a different decomposition — not on rounds as such.

$$n_{\text{eff}}=\frac{n}{1+(n-1)\rho},\qquad \operatorname{Var}(\bar{x})=\frac{\sigma^2}{n}\bigl[1+(n-1)\rho\bigr]$$

With $n=5$ and $\rho=0.6$, $n_{\text{eff}}\approx1.47$: five similar agents are barely one-and-a-half independent reasoners. Reducing correlation by diversifying sources, prompts, or models usually beats adding a sixth debater. Cost scales roughly linearly in agents and rounds, while accuracy gains saturate with $n_{\text{eff}}$, which is why debate is a targeted tool for high-value ambiguity rather than a default.

**Second hypothetical (distinct from the reasoning-question example above).** A medical-triage drafting aid (clinician-reviewed) uses three critics: one checks red-flag symptoms, one checks medication interactions, one checks missing history. On 500 hypothetical vignettes, a single drafter misses a red flag in 9% and the specialised red-flag critic catches 70% of those misses, cutting misses to 2.7%, while adding false alarms on 4% of safe cases. Three generic debaters instead catch only 35% of misses because all anchor on the draft's framing, leaving 5.85%. Sensitivity: if the red-flag critic is shown the drafter's reassuring conclusion first and its catch rate falls to 45%, misses rise to about 5.0%, erasing most of the specialisation advantage. Blinding critics to the conclusion, and giving each a distinct checklist and data slice, is the measurable design choice.

Edge cases include sycophantic convergence, where agents flip to the majority without new evidence; a confident wrong agent dominating through verbosity; critics inventing objections to appear useful, degrading correct answers; debate over a question with a checkable answer that nobody checks with a tool; and reflection loops that "fix" a correct calculation into an error. Judge bias toward the last speaker or the longest answer is another failure, as is leaking the expected answer into the critic prompt during evaluation, which inflates measured gains.

Decision rules: if pairwise agreement on wrong answers exceeds 50%, then treat agents as one voice and diversify inputs before adding rounds. If a round adds no new evidence, tool output, or decomposition, then stop; cap debate at two rounds by default. If critic false-objection rate on known-correct answers exceeds 8%, then require critics to cite a checkable defect before any revision. If the answer is mechanically verifiable, then run the verifier instead of debating. If accuracy gain per doubling of cost is under 2 percentage points on a held-out set, then route only the hardest decile to debate.

Evaluation design can easily flatter debate. Compare against equal-cost baselines — self-consistency, a larger single model, or retrieval — rather than against one cheap sample, and score the cases where debate changed the answer separately from those where it merely confirmed it. Track flip direction: correct-to-wrong flips are the signature of social pressure or critic overreach, while wrong-to-correct flips measure genuine correction. If flips are roughly symmetric, the panel is adding variance, not wisdom, whatever the headline accuracy says. Stratify by difficulty too, since debate that helps the hardest decile while harming easy questions should be routed selectively, not applied universally.

In practice, route easy questions to a single model, reserve panels for genuinely ambiguous high-value cases, and re-measure the routing boundary whenever models change.

### Sources
- [Reflexion: Language Agents with Verbal Reinforcement Learning](https://arxiv.org/abs/2303.11366)
- [AutoGen: Enabling Next-Gen LLM Applications via Multi-Agent Conversation](https://arxiv.org/abs/2308.08155)

## Cheat sheet

- Critic needs criteria/tools/evidence asymmetry, else it applauds itself.
- Cap reflection at 1–3 rounds; keep best-scored draft.
- Debate cost ≈ N×R + judge; report Δaccuracy per dollar.
- Same-model debaters share misconceptions; majority can be wrong together.
- Best use: verifiable tasks and adversarial fault-finding.
