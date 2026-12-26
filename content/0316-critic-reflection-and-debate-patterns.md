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

## Cheat sheet

- Critic needs criteria/tools/evidence asymmetry, else it applauds itself.
- Cap reflection at 1–3 rounds; keep best-scored draft.
- Debate cost ≈ N×R + judge; report Δaccuracy per dollar.
- Same-model debaters share misconceptions; majority can be wrong together.
- Best use: verifiable tasks and adversarial fault-finding.
