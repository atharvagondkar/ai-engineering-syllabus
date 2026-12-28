---
title: Transfer learning and pre-training/fine-tuning paradigm
group: TRACK B — AI foundations, LLMs, RAG, agents & evals
order: 22
---
# Transfer learning and pre-training/fine-tuning paradigm

> B2. Deep learning, NLP, vision, speech foundations [P1/L1–L2]

## Definition
Transfer learning reuses representations learned on one task/domain for another. The modern paradigm: pretrain a large model self-supervised on broad data, then adapt to specific tasks via fine-tuning (updating weights on task data), parameter-efficient methods (LoRA, adapters), or prompting/in-context learning (no weight updates).

## Intuition
Pretraining is general education; fine-tuning is job training; prompting is giving instructions to an educated hire. Before this paradigm, every NLP/vision task trained from scratch on its own labelled data — expensive and data-starved. Now the expensive general capability is amortised across thousands of downstream tasks, and labelled-data needs fell by orders of magnitude.

## How it works / Formal theory
Pretraining objectives: next-token prediction (decoders), masked modelling (encoders), contrastive image–text (CLIP), masked image modelling (MAE). Scaling laws relate loss to parameters/data/compute; compute-optimal training balances model size and token count (Chinchilla-style ~20 tokens/parameter as a reference point, though inference-cost considerations now favour smaller models trained longer). Adaptation spectrum:
```
Prompting / few-shot: 0 weight updates, capability from context
LoRA: ΔW = BA, rank r≪d; train ~0.1–1% params, merge or swap adapters
Full fine-tuning: update all weights; max adaptation, max cost/risk
```
Catastrophic forgetting: fine-tuning on narrow data degrades general abilities; mitigations include low LR, few epochs, mixing general data, LoRA's constrained update. Negative transfer: source domain too different (pretrained on English web, fine-tune on specialised codes) can hurt vs training smaller from scratch. Domain-adaptive pretraining (continue pretraining on in-domain unlabelled text) bridges gaps. Evaluation must use held-out task data untouched by adaptation, and check for benchmark contamination in pretraining corpora.

Data efficiency numbers: BERT-era fine-tuning reached strong classification with 1k–10k labels vs 100k+ from scratch; LLM few-shot often matches fine-tuning with 0–50 examples for format-following, while fine-tuning wins on consistency, latency (shorter prompts), and narrow distribution mastery.

## Diagram

```text
+------------------------------+
| Pretrain on broad corpus     |
+------------------------------+
                |
                v
+------------------------------+
| Base model                   |
+------------------------------+
                |
                v
+------------------------------+
| Prompt / adapter / fine-tune |
+------------------------------+
                |
                v
+------------------------------+
| Task eval                    |
+------------------------------+
                |
                v
+------------------------------+
| Deploy adapted model         |
+------------------------------+
```

## Worked example
Hypothetical: classify insurance claim narratives into 25 categories, 6,000 labelled examples. From-scratch TF-IDF + logistic: macro-F1 0.62. Frozen encoder embeddings + logistic: 0.74. Fine-tuned encoder: 0.81. Prompted frontier LLM few-shot: 0.79, but $0.004/document and 900 ms vs encoder $0.00002 and 10 ms at 500k docs/month — LLM cost $2,000/month and latency risk vs encoder ~$10/month. Decision: fine-tuned encoder in production, LLM used offline to label ambiguous cases and bootstrap training data for new categories (distillation loop). Transfer learning here is an economics decision as much as accuracy.

Governance follows adaptation choice: prompting sends data to the model provider per call; fine-tuning sends training data once but creates a derived artefact with its own retention and deletion questions; LoRA adapters are small, auditable, and deletable per customer, which suits multi-tenant products. Data-residency and privacy reviews should evaluate the adaptation path, not only the base model. Versioning must bind base model + adapter/fine-tune + prompt template together, since changing any one changes behaviour.

Continual adaptation adds a further choice: periodic retraining on fresh labelled data versus retrieval/prompt updates for changing knowledge. Fine-tuning teaches behaviour and format durably but knowledge baked into weights stales; retrieval updates facts without retraining. Most production systems combine both: fine-tune for behaviour, retrieve for facts, and evaluate each layer separately so regressions are attributable.

Base-model upgrades restart adaptation validation: a LoRA adapter trained on version N does not transfer to N+1, and prompts tuned for one model may regress on its successor. Treat base-model migration as a project with evaluation gates, not a config flip.

## Comparisons & trade-offs
| Adaptation | Data needed | Cost | Strength | Risk |
|---|---|---|---|---|
| Prompting/few-shot | 0–50 examples | Per-call tokens | Instant, flexible | Variance, prompt length cost |
| LoRA/PEFT | 100s–100ks | Low training, swappable | Many tasks, one base | Capacity ceiling |
| Full fine-tuning | 1k–1M+ | High, per-task model | Max task mastery | Forgetting, maintenance |
| Frozen features + head | 100s–10ks | Minimal | Fast, stable | Representation mismatch |
| Train from scratch | 100k+ typically | High | Full control, no licence issues | Data hunger, weaker features |

## Failure modes & traps
Fine-tuning on tiny/noisy data and destroying base capability; evaluating on data seen in fine-tuning; ignoring licence terms of pretrained weights for commercial use; assuming bigger base model always transfers better (domain match can beat scale); prompt-only solution whose per-call cost explodes at volume where fine-tuned small model would be 100× cheaper; adapter sprawl without versioning/governance. Also data contamination: fine-tuning on test-like examples inflates reported gains.

## Interview follow-ups
**Q1. LoRA intuition?** Weight update is low-rank: ΔW=BA with small r; train A,B only, freeze base; merge for serving or hot-swap adapters.
**Q2. Fine-tune vs prompt decision?** Volume × per-call cost, consistency/latency needs, label availability, taxonomy churn, data-privacy constraints.
**Q3. Catastrophic forgetting mitigation?** Low LR, early stop, LoRA, replay/mixed data, evaluate general capability after tuning.
**Q4. Negative transfer example?** Source domain mismatch; check frozen-feature baseline vs from-scratch before committing.
**Q5. Distillation role?** Large teacher labels data / generates rationales; small student fine-tuned for cheap serving.

## Deep dive — derivations, edge cases and decision rules

Transfer learning works because pretraining shapes the geometry of the representation space before any task label arrives. Formally, pretraining minimises a self-supervised loss $\mathcal{L}_{\mathrm{pre}}(\theta)$ over unlabelled data; fine-tuning then optimises $\mathcal{L}_{\mathrm{task}}(\theta+\Delta)$ starting from $\theta^\ast$ rather than from random initialisation. The benefit is best understood as a prior: features such as syntax, entity types, and visual textures are already linearly separable or nearly so, so the downstream optimisation mainly reweights and recombines them. This is why a linear probe on frozen features is a meaningful diagnostic — if a probe already performs well, the task needs little representational change and full fine-tuning mostly risks destroying useful structure, a phenomenon called catastrophic forgetting when $\Delta$ is large or the learning rate is too high for the data volume.

LoRA makes the low-rank hypothesis algebraic. Instead of updating a weight matrix $W\in\mathbb{R}^{d\times k}$ directly, it learns

$$
W' = W + \Delta W = W + BA,\qquad B\in\mathbb{R}^{d\times r},\ A\in\mathbb{R}^{r\times k},\ r\ll\min(d,k),
$$

so trainable parameters fall from $dk$ to $r(d+k)$. For $d=k=4096$ and $r=16$, that is $131{,}072$ parameters instead of $16.8$ million per matrix, a 128-fold reduction, and adapters for many tasks can share one frozen base model in memory. The scaling factor $\alpha/r$ multiplies $BA$, which matters when comparing ranks: doubling $r$ while holding $\alpha$ fixed halves the effective step scale. Chinchilla-style scaling supplies the pretraining counterpart, $L(N,D)$ decreasing as a power law in parameters $N$ and tokens $D$, with compute-optimal allocation near $D\approx 20N$ tokens; training a smaller model far beyond that point is wasteful for loss alone but often rational once inference cost over billions of requests is priced in.

**Second worked example (hypothetical).** A fintech has 4,000 labelled dispute narratives and needs a classifier. Prompting a hosted frontier model yields 87% accuracy at \$0.004 per call; at 300,000 calls/month that is \$1,200/month. LoRA fine-tuning a 7B open model on the 4,000 examples might reach 90% because labels encode house policy the frontier model cannot guess, and self-hosted inference at 250 requests/second/GPU needs a fraction of one GPU, say \$250/month amortised. Sensitivity to label quality dominates: if 10% of labels are wrong, fine-tuned accuracy may drop to 84%, below prompting, because the adapter faithfully learns annotator error; cleaning 400 labels then beats doubling data to 8,000 noisy ones. Conversely, if volume were 3,000 calls/month, prompting costs \$12 and fine-tuning engineering time is never recovered. The crossover is therefore a volume-and-label-quality calculation, not a modelling preference.

Failure modes cluster at the distribution boundary. Negative transfer occurs when pretraining domain and target diverge sharply — a model pretrained on web text fine-tuned on terse log lines or OCR-garbled forms may underperform a smaller model trained from scratch on in-domain data. Fine-tuning on a narrow slice (only escalated complaints) biases the decision threshold for the general population. Adapters trained sequentially on related tasks can interfere when merged naively, because $B_1A_1+B_2A_2$ assumes task updates commute, which they need not. Prompting fails differently: capability is present but elicitation is brittle, so small wording changes swing outputs, and there is no weight change to audit when behaviour regresses after a provider model update.

Decision rules: start with prompting to establish a baseline within hours; move to LoRA or full fine-tuning when you have at least hundreds to thousands of trustworthy labels, a stable task definition, and either volume, latency, privacy, or unit-cost pressure. Prefer LoRA when serving many variants or when GPU memory for optimiser states is binding; prefer full fine-tuning when the domain shift is deep (new language, new modality tokens) and data are plentiful. Always hold out a test set drawn from the deployment distribution, report the prompting baseline beside the fine-tuned result, and re-check forgetting on a small general-capability set before shipping.

### Sources
- Hu et al., *LoRA: Low-Rank Adaptation of Large Language Models* — https://arxiv.org/abs/2106.09685
- Hoffmann et al., *Training Compute-Optimal Large Language Models* (Chinchilla) — https://arxiv.org/abs/2203.15556

## Cheat sheet
- Pretrain self-supervised broadly; adapt via prompt → LoRA → full fine-tune spectrum.
- LoRA ΔW=BA, r small: ~0.1–1% trainable params, swappable adapters.
- Transfer cuts labelled-data needs 10–100×; verify domain match, watch forgetting.
- At volume, fine-tuned small model often beats prompted frontier model on cost/latency.
- Licence + contamination checks are part of model selection.
