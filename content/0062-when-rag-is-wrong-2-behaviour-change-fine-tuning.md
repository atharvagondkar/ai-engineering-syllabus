---
title: When RAG is wrong (2): behaviour change → fine-tuning
group: TRACK B — AI foundations, LLMs, RAG, agents & evals
order: 62
---
# When RAG is wrong (2): behaviour change → fine-tuning

> B5. Search, RAG and knowledge systems [P0/L2, P1/L3]

## Definition
Fine-tuning adapts a model's weights on task-specific examples to change behaviour — format, style, classification boundaries, domain conventions, or consistent procedure-following. RAG changes what the model knows at inference time by supplying documents. When the problem is behaviour rather than knowledge, retrieval is the wrong tool: no document in context reliably overrides a model's ingrained response patterns across thousands of requests.

## Intuition
RAG hands the employee reference material; fine-tuning is training. If the employee knows the facts but writes in the wrong format, ignores the house style, or misclassifies edge cases the same way every time, more reference material will not fix it. Training on examples of correct behaviour will.

## How it works / Formal theory
Fine-tuning methods range from full-parameter training to parameter-efficient adapters such as LoRA, which trains small low-rank matrices while freezing base weights. Supervised fine-tuning on curated input–output pairs teaches format and decision boundaries; preference methods (DPO and relatives) optimise chosen versus rejected outputs. Data quality dominates: hundreds to thousands of clean, representative examples with consistent labels typically beat tens of thousands of noisy ones.

```
choose fine-tuning when: behaviour/format/style error dominates failure taxonomy
choose RAG when: facts change, corpus large, citations/provenance required
combine: fine-tune behaviour + retrieve current facts (common in production)
watch: catastrophic forgetting, overfitting to narrow distribution, eval on held-out set
```

Costs include data curation, training runs, evaluation, and re-training on base-model upgrades. Fine-tuned knowledge goes stale and cannot cite sources; facts baked into weights are hard to update, audit, or delete, which matters for privacy and compliance.

## Diagram

```text
+-----------------------------------+
| Failure analysis                  |
+-----------------------------------+
                  |
                  v
+-----------------------------------+
| Behaviour/format errors dominate? |
+-----------------------------------+
                  |
                  v
+-----------------------------------+
| Fine-tune behaviour               |
+-----------------------------------+
                  |
                  v
+-----------------------------------+
| Facts still via RAG/tools         |
+-----------------------------------+
                  |
                `-- fail / no: block, escalate, or roll back
```

## Worked example
Hypothetical: a claims-triage classifier must output one of 14 labels in strict JSON with house definitions. Prompting with definitions and exemplars reaches 82%; RAG over the definitions manual adds nothing because the definitions were already in the prompt — errors are boundary judgements, not missing facts. Fine-tuning on 6,000 adjudicated tickets with LoRA lifts accuracy to 91% and format validity to near 100%, while retrieval still supplies current policy text for explanation fields. Behaviour was trained; facts stayed retrieved.

## Comparisons & trade-offs
| Dimension | Fine-tuning | RAG |
|---|---|---|
| Changes | Behaviour, format, boundaries | Knowledge at inference |
| Update speed | Retrain/redeploy | Re-index documents |
| Citations | None inherent | Source-linked |
| Data need | Labelled examples | Document corpus |
| Staleness | Baked in, silent | Visible via document dates |
| Deletion/audit | Hard in weights | Remove document, done |

## Failure modes & traps
- Fine-tuning to inject frequently changing facts, then serving stale answers confidently.
- Training on unrepresentative or inconsistently labelled data, automating past mistakes.
- No held-out eval; training accuracy mistaken for generalisation.
- Catastrophic forgetting degrading general abilities the product also needs.
- Privacy: personal data memorised in weights, resistant to deletion requests.
- Skipping the cheaper test: prompt plus exemplars may already reach the bar.

## Practical playbook
Diagnose first with the failure taxonomy: if evidence-present errors dominate and errors are consistent in form or boundary, fine-tuning is a candidate; if facts are missing or stale, fix retrieval. Exhaust prompt engineering and exemplar curation first, since they are cheaper and reversible, and keep the best prompt version as the baseline any fine-tune must beat on held-out data. Invest in label quality: adjudicated examples, documented boundary rules, and coverage of edge cases and slices, because the model will faithfully learn label noise. Plan the lifecycle before training — retraining cadence, base-model upgrade path, evaluation gates, and rollback — and keep retrieval for facts so the fine-tune stays behaviour-focused and durable. Evaluate for forgetting on general capability probes relevant to the product, not only task accuracy.

Small models fine-tuned for a narrow task often beat large general models on that task at a fraction of latency and cost; include that option in the comparison, especially for classification, extraction, and routing.

Governance for fine-tuned models mirrors software release management: dataset version, training configuration, base model version, evaluation report, and approver recorded for every artefact. Without that lineage, a behaviour regression cannot be traced to data, hyperparameters, or base-model change. Keep training data under the same privacy and retention controls as production data, since examples often derive from real user interactions. These records also answer auditor questions about how automated decisions were produced, which matters increasingly for regulated classification and triage systems.

Distillation is a related option: use a large model's outputs, filtered and verified, as training data for a smaller model. It can transfer task behaviour cheaply, but inherits the teacher's errors and any licence restrictions on outputs, so verification and legal review belong in the plan.

## Interview follow-ups
**Q1: RAG or fine-tuning?** Knowledge problems → RAG; behaviour/format/boundary problems → fine-tuning; production often combines both.
**Q2: What is LoRA?** Parameter-efficient fine-tuning training low-rank adapter matrices while base weights stay frozen.
**Q3: Data requirements?** Hundreds–thousands of clean, representative, consistently labelled examples; quality over volume.
**Q4: Fine-tuning risks?** Stale baked facts, forgetting, memorised personal data, no citations.
**Q5: How do you prove it helped?** Held-out eval versus best prompt baseline, sliced, plus forgetting probes.

## Deep dive — derivations, edge cases and decision rules

Fine-tuning moves behaviour by gradient descent on examples; retrieval moves knowledge by conditioning. The formal object in supervised fine-tuning is the masked cross-entropy over target tokens only,

$$\mathcal{L}_{\text{SFT}} = -\sum_{t \in \text{target}} \log \pi_\theta(y_t \mid x, y_{<t}),$$

which is why label consistency matters more than volume: every contradictory label pair pushes probability mass in opposite directions at the same decision boundary, and the model resolves the conflict by splitting mass, which surfaces as exactly the boundary wobble you were trying to remove. LoRA constrains the weight update for a matrix $W \in \mathbb{R}^{d \times k}$ to a low-rank product $\Delta W = \frac{\alpha}{r}BA$ with $B \in \mathbb{R}^{d \times r}$, $A \in \mathbb{R}^{r \times k}$, so trainable parameters fall from $dk$ to $r(d+k)$ while the frozen $W$ preserves general capability. Preference tuning instead optimises a margin between chosen and rejected completions; DPO's loss, $-\log \sigma\left(\beta \log \frac{\pi_\theta(y_w|x)}{\pi_{\text{ref}}(y_w|x)} - \beta \log \frac{\pi_\theta(y_l|x)}{\pi_{\text{ref}}(y_l|x)}\right)$, shows the reference model acting as an anchor that prices deviation from the base policy — raise $\beta$ and behaviour moves less per example.

The economic derivation is equally important. Prompting pays a recurring tax: exemplars and definitions of $E$ tokens on every request. Fine-tuning pays once — data curation plus training — and then serves with a short prompt. Break-even request volume is $N^* = \text{fixed cost} / (E \cdot p)$ for input price $p$, after which the fine-tune is cheaper even before accuracy differences are counted. But the fixed cost recurs at every base-model upgrade, so the honest denominator uses volume per model generation, not lifetime volume.

**Second worked example (hypothetical).** A routing classifier uses a 3,000-token exemplar prompt at $\$3$ per million input tokens, i.e. $\$0.009$ of exemplar tax per request. Curation and LoRA training cost $\$4{,}500$ all-in. Break-even is $4{,}500/0.009 = 500{,}000$ requests — about 17 days at 30,000 requests a day, but never if volume is 2,000 a day and the base model is upgraded quarterly. Parameter sensitivity: for a $4096 \times 4096$ attention matrix, full training updates $16.7$M weights; LoRA at $r=16$ trains $16 \times 8192 = 131{,}072$, under $0.8\%$, and doubling to $r=32$ doubles adapter size while typically buying little once the task is narrow — rank is a capacity knob for behavioural complexity, not a quality dial to maximise. Label-noise sensitivity cuts the other way: if adjudicators themselves agree only $92\%$ of the time, a model scoring $95\%$ against held-out labels from the same pool is probably fitting adjudicator quirks, and the ceiling worth chasing is agreement with a gold panel, not with noisy labels.

Edge cases: near-duplicate leakage between train and test inflates held-out scores, so split by customer, ticket thread, or time rather than by row. Class imbalance teaches the prior of the training set; if production mix shifts, a classifier tuned to yesterday's prevalence misroutes systematically, so monitor predicted-label distribution against expected prevalence. Catastrophic forgetting is measurable — track perplexity or accuracy on a small general probe set before and after — and is worst with full fine-tuning at high learning rates on narrow data. Behaviour trained on one language or register may not transfer; slice evals by language and channel. Finally, a fine-tune can learn to emit the right label with fabricated rationale text, which matters if explanations are shown to users or auditors.

Decision rules: fine-tune when a failure taxonomy on at least a few hundred graded errors shows behaviour, format, or boundary errors dominating missing-fact errors; when the behaviour is stable for quarters, not weeks; when you can assemble adjudicated examples covering the slices that matter; and when volume clears the break-even or latency demands a smaller model. Stay with prompting when the best prompt is within a couple of points of target, when definitions change monthly, or when citations are required. Ship only if the fine-tune beats the best prompt baseline on a sealed, slice-reported eval and passes forgetting probes; otherwise you have bought an artefact to maintain in exchange for nothing.

### Sources

- Hu et al., "LoRA: Low-Rank Adaptation of Large Language Models" — https://arxiv.org/abs/2106.09685
- Rafailov et al., "Direct Preference Optimization: Your Language Model is Secretly a Reward Model" — https://arxiv.org/abs/2305.18290

## Cheat sheet
- Behaviour → fine-tune; facts → retrieve; combine deliberately.
- Label quality dominates dataset size.
- LoRA: cheap adapters, frozen base.
- Baked facts go stale and resist deletion/audit.
- Beat the best prompt baseline on held-out data or do not ship.
