---
title: RAFT and retrieval-aware fine-tuning
group: Latest — Dec 2026 update
order: 351
---
# RAFT and retrieval-aware fine-tuning

## Definition

RAFT (Retrieval-Augmented Fine-Tuning; Zhang et al., 2024, UC Berkeley/Microsoft) is a training recipe that teaches a model to answer from retrieved documents *in the presence of distractors*. Training examples contain a question, one "oracle" document that contains the answer, and several distractor documents that are topically related but do not answer it; some fraction of examples omit the oracle entirely, teaching the model to fall back on memorised knowledge or abstain appropriately. The target answer includes a chain-of-thought that quotes/cites the relevant document. RAFT is domain-specific fine-tuning for open-book QA: instead of hoping a general model copes with noisy retrieval, you train the coping behaviour explicitly.

## Intuition

Production retrieval is noisy: top-k always contains near-miss chunks. Base models trained mostly on clean text get distracted, blend distractor facts into answers, or ignore documents and answer from memory. RAFT's intuition, borrowed from how students prepare for open-book exams, is that reading comprehension under distraction is a trainable skill. Show the model thousands of examples where the answer must be extracted from one document among plausible decoys, with reasoning that points at the evidence, and it learns to select, cite and ignore.

## How it works / Formal theory

Data construction: for each question (generated or collected), retrieve candidate documents; label the oracle (contains answer) and sample `k` distractors (paper uses varying counts). Mix proportions matter: the paper's recipe includes oracle-present examples as the majority and a minority (around 20% in some settings, parameterised as P) with only distractors, forcing memorisation/abstention behaviour. Fine-tune with SFT on answers containing reasoning plus verbatim citations. Reported results: RAFT outperformed both RAG-only and fine-tuning-only baselines on domain QA sets (PubMed, HotpotQA-style, Gorilla API tasks) in the paper's experiments.

Design variables to tune on your data:

```
distractors per example: 2-5 typical; match production top-k noise level
oracle-absent fraction P: too high -> model ignores docs; too low -> hallucinates from distractors
citation format in targets: verbatim quotes enable verification at inference
base model + adapter (LoRA) vs full FT: LoRA usually sufficient for behaviour shaping
```

RAFT complements, rather than replaces, retriever improvements: it raises the ceiling on how much retrieval noise the generator tolerates, which in turn lets you raise top-k for recall without precision collapse.

## Diagram

```text
+--------------------------------------------------------------------+
| RAFT and retrieval-aware fine-tuning                               |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 1. RAFT: SFT with oracle + distractor documents                    |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 2. Mine distractors from the production retriever for realistic    |
| noise                                                              |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 3. Raises tolerated retrieval noise -> enables higher top-k recall |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 4. Evaluate accuracy + citation support + distractor               |
| contamination, incl                                                |
+--------------------------------------------------------------------+
                                  |
  feedback: measure -> fix -> re-run (back to step 1) ----+
```


## Worked example (hypothetical)

Hypothetical: insurance claims assistant, retriever top-5 with measured precision@5 of 0.4 — on average 3 of 5 chunks are distractors. Baseline model answers blend wrong policy years' limits. RAFT data: 8,000 questions generated from policy documents; each example has 1 oracle chunk + 4 distractors retrieved by the production retriever (realistic noise, not random text); 15% oracle-absent with target behaviour "state that the provided documents do not specify, then answer from general policy knowledge flagged as such" — or abstain, per product policy. After LoRA fine-tuning, hypothetical eval: answer accuracy 71% → 84%, distractor-contamination errors (facts sourced from wrong chunk) down by two-thirds, citation precision up. The retriever did not change; the reader learned to read.

## Comparisons & trade-offs

| Approach | Fixes retrieval noise | Fixes missing knowledge | Cost | Risk |
|---|---|---|---|---|
| Better retriever/reranker | Partially (fewer distractors) | No | Moderate | Recall ceiling remains |
| Prompting ("ignore irrelevant docs") | Slightly | No | Low | Inconsistent under pressure |
| RAFT fine-tuning | Strongly | Partially (oracle-absent training) | Data + training | Overfit to doc style; refresh on corpus change |
| Larger base model | Somewhat | Somewhat | High per query | Still distractible |

## Failure modes & traps

- **Distractor distribution mismatch:** training with random distractors while production distractors are near-duplicates (same policy, different year) teaches the wrong discrimination. Mine distractors with the real retriever.
- **Memorisation leakage:** oracle-absent examples can teach the model to answer from training-set facts that later change; version the training data with the corpus and retrain on major updates.
- **Citation theatre:** model learns citation format but cites the distractor; verify cited spans support claims in evaluation, not just citation presence.
- **Catastrophic narrowing:** heavy RAFT on one document style degrades general chat/reasoning; use adapters, mix general instruction data, and regression-test off-domain behaviour.
- **Answer leakage in generated questions:** synthetic questions that quote the oracle verbatim make training too easy; paraphrase and audit.

## Interview follow-ups

**Q: RAFT vs just improving the reranker?** A: Reranking reduces distractors; RAFT teaches robustness to those that remain and to oracle-absent cases. They compose: better retrieval lowers required robustness, RAFT raises tolerated noise, together permitting higher top-k recall.

**Q: How do you choose the oracle-absent fraction?** A: Match production reality — measure how often top-k lacks the answer. Train slightly above that rate so abstention/fallback is well-learned, and define target behaviour by product policy (abstain vs flagged general answer).

**Q: How do you evaluate RAFT honestly?** A: Held-out questions with production-retrieved contexts, scoring accuracy, citation support, and contamination rate; include oracle-absent slice separately. Compare same retriever, base vs RAFT model.

**Q: When is RAFT not worth it?** A: Small query volume, rapidly changing corpus/style, or when retrieval precision is already high and errors are mostly missing-knowledge. Fine-tuning has a maintenance tail.

## Deep dive — derivations, edge cases and decision rules

RAFT trains a model to answer from retrieved context containing oracle passages plus distractors, teaching both extraction and ignoring irrelevant evidence. If training mixes oracle-containing examples with fraction $\alpha$ and oracle-absent examples with $1-\alpha$, the model learns a prior over whether context suffices; too high $\alpha$ teaches blind trust in context, too low teaches ignoring retrieval and answering from weights. Distractor difficulty matters similarly: random distractors teach easy filtering, while near-miss distractors from the same document teach discrimination but risk teaching that relevant-looking evidence is usually wrong. The effective signal per example is not tokens but labelled decisions: which passages to use, which to reject, and how to cite or reason from the chosen ones. Chain-of-thought supervision derived from oracle passages can leak answers if reasoning mentions facts absent from provided context at inference:

$$\mathcal{L}=\alpha\,\mathcal{L}_{\text{oracle+distractors}}+(1-\alpha)\,\mathcal{L}_{\text{no oracle}},\qquad P(\text{trust context})\uparrow\text{ with }\alpha$$

Domain adaptation and retrieval robustness are separate axes: fine-tuning on domain text improves vocabulary and format, while distractor training improves evidence selection. Evaluating only final answers confounds the two, so measure citation precision and answer accuracy with oracle removed as diagnostics.

**Second hypothetical (labelled, distinct):** a clinical-guideline assistant trains on 20,000 questions, each with one oracle passage and four distractors. At $\alpha=1.0$ it answers fluently from context but follows a planted wrong passage in 31% of adversarial tests; at $\alpha=0.8$ with 20% no-oracle examples teaching abstention or parametric fallback, planted-passage compliance falls to 14% while normal accuracy drops only one point in this scenario. Sensitivity: increasing distractors from four to nine per example lengthens training sequences and may improve filtering, but if distractors are random rather than near-miss, gains plateau quickly. If the retriever improves after training, the model may be over-trained to distrust context that is now usually correct, so $\alpha$ should track production retriever precision.

Edge cases include oracle passages that answer by coincidence with outdated guidance, distractors containing the correct answer labelled as irrelevant, and training questions generated from the same chunks used for evaluation. Fine-tuning can damage general instruction following or refusal behaviour. Memorising training documents masquerades as retrieval skill until the corpus changes.

Decision rules: if production retrieval precision is measured, then set $\alpha$ and distractor hardness to match or slightly exceed that difficulty. If answers must abstain when evidence is absent, then include no-oracle examples explicitly. If planted-wrong-passage compliance exceeds target, then add adversarial distractors and support-checking supervision. If corpus updates frequently, then evaluate on post-training documents before claiming robustness. If general capability regresses, then mix in general instruction data or use parameter-efficient tuning.

Training data construction is where RAFT succeeds or fails. Oracle passages must be the passages a retriever could plausibly return, not hand-polished excerpts, or the model learns evidence styles production never provides. Distractors sampled from the actual retriever's top results for each question teach realistic discrimination; random corpus passages are too easy and inflate confidence. Deduplicate near-identical training questions against evaluation sets at document level, not just string level, to avoid leakage through paraphrase. Monitor catastrophic forgetting with a small general benchmark and a refusal or safety suite, since domain tuning can shift both. After deployment, log cases where the model ignores retrieved evidence or follows a distractor, and feed those patterns into the next training mix; RAFT is best run as a loop tied to retriever behaviour, not a one-off fine-tune frozen while the index evolves around it.

### Sources
- [RAFT: Adapting Language Model to Domain Specific RAG](https://arxiv.org/abs/2403.10131)
- [Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks](https://arxiv.org/abs/2005.11401)

## Cheat sheet

- RAFT: SFT with oracle + distractor documents; minority oracle-absent; answers cite evidence (2024).
- Mine distractors from the production retriever for realistic noise.
- Raises tolerated retrieval noise → enables higher top-k recall.
- Evaluate accuracy + citation support + distractor contamination, incl. oracle-absent slice.
- Version training data with corpus; watch general-capability regression.
