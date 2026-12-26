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

## Cheat sheet
- Pretrain self-supervised broadly; adapt via prompt → LoRA → full fine-tune spectrum.
- LoRA ΔW=BA, r small: ~0.1–1% trainable params, swappable adapters.
- Transfer cuts labelled-data needs 10–100×; verify domain match, watch forgetting.
- At volume, fine-tuned small model often beats prompted frontier model on cost/latency.
- Licence + contamination checks are part of model selection.
