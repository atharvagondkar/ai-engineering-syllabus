---
title: Synthetic data generation and its risks
group: TRACK C — AI Engineering (builder track)
order: 124
---
# Synthetic data generation and its risks

> C2. Data engineering for AI [P1/L2–L3]

## Definition
Synthetic data is artificially generated data intended to resemble real data statistically or functionally: simulated transactions, LLM-written training examples, perturbed or resampled records, and fully simulated environments. It is used to augment scarce classes, test systems without exposing personal data, bootstrap evaluations, and train models where real data is expensive, sensitive, or unavailable.

## Intuition
Synthetic data is a photocopy of your assumptions. If the generator understands the real distribution, synthetic examples can fill gaps; if it does not, you train the model on your own misconceptions and validate it against the same misconceptions, producing confident, wrong systems. The value is real but conditional: synthetic data amplifies what you already know, it rarely teaches the model what you do not.

## How it works / Formal theory
Methods include rule-based simulation with known ground truth; statistical generators such as Gaussian copulas or CTGAN-style models for tabular data; resampling with noise; and LLM generation with prompts, personas, and constraints, followed by filtering. Quality checks compare distributions (means, correlations, category frequencies), train-on-synthetic-test-on-real (TSTR) performance, and privacy metrics such as distance to the nearest real record and membership-inference resistance:
```
utility_gap = metric(model trained on real) - metric(model trained on synthetic)
privacy_risk ≈ how much closer synthetic records are to real ones than chance
```
Deduplication against both real data and itself prevents memorised copies and mode collapse, where the generator repeats a narrow set of outputs. Provenance must label synthetic records so they can be excluded, down-weighted, or audited later. Mixing ratios matter: synthetic data often helps as augmentation alongside real data and hurts as a wholesale replacement.

## Diagram

```text
+------------------------------+
| Real data gap                |
+------------------------------+
                |
                v
+------------------------------+
| Generate synthetic data      |
+------------------------------+
                |
                v
+------------------------------+
| Privacy + utility checks     |
+------------------------------+
                |
                v
+------------------------------+
| Train, test on real held-out |
+------------------------------+
                |
                v
+------------------------------+
| Ship or discard              |
+------------------------------+
                |
              `-- fail / no: block, escalate, or roll back
```

## Worked example
Hypothetical: a classifier for rare equipment failures has only 340 real positive examples. Engineers simulate sensor traces from a physics model with randomised parameters, generating 20,000 positives, then mix them with all real data. Recall on a held-out real test set rises from 0.61 to 0.74. But a first attempt using an LLM to invent failure descriptions, without the physics model, produces fluent text with impossible sensor combinations; training on it drops real-test precision from 0.80 to 0.66. The difference is ground truth: simulation encodes verified mechanisms, free generation encodes plausibility.

## Comparisons & trade-offs
| Method | Strength | Risk | Fits |
|---|---|---|---|
| Rule/physics simulation | True labels, controllable edge cases | Simulator may miss real-world mess | Sensors, finance scenarios, games |
| Statistical tabular generators | Preserves correlations | Memorisation, weak on rare categories | Sharing data-like tables safely |
| LLM-generated text | Fast, diverse phrasing | Hallucinated facts, bias, leakage of training data | Augmenting intents, eval questions |
| Perturbation of real records | Close to real distribution | Re-identification if noise too small | Privacy-preserving releases |
| Resampling/oversampling | Simple, no new assumptions | Duplicates, overfitting to minorities | Mild imbalance |
| Fully synthetic eval sets | Coverage of rare cases | Tests your assumptions, not reality | Complement to real eval data |

## Failure modes & traps
- **Model collapse:** training generation after generation on synthetic output narrows diversity and amplifies errors.
- **Privacy leakage:** generators memorise rare real records; nearest-neighbour distance checks are mandatory before sharing.
- **Bias amplification:** LLM-generated personas stereotype; audits by subgroup are needed, not just overall accuracy.
- **Evaluating on synthetic data only:** scores inflate because test and train share generator assumptions. Keep a real held-out set sacred.
- **Label errors at scale:** weak filters let mislabelled synthetic examples outnumber real ones and dominate training.
- **Unlabelled provenance:** synthetic records mixed indistinguishably into corpora cannot be removed when problems surface.

## Interview follow-ups
**Q1: When is synthetic data the right answer?** Rare classes with a trustworthy generator, privacy-constrained testing, and edge-case coverage — always validated on real held-out data.
**Q2: How do you test privacy of synthetic records?** Nearest-neighbour distances, exact-match checks, and membership-inference attacks comparing against a baseline.
**Q3: LLM-generated training data for a classifier — safeguards?** Constrained prompts, deduplication, classifier-based filtering, human spot-checks, and a real-data test set for final judgement.
**Q4: What mixing ratio?** Start synthetic as a minority augmentation, sweep ratios, and watch real-test metrics; more synthetic is not monotonically better.
**Q5: Synthetic evaluation sets — trust them?** For regression and coverage yes; for launch decisions, anchor on real user data because synthetic tests encode your assumptions.

## Cheat sheet
- Synthetic data amplifies assumptions; ground truth quality is everything.
- Validate train-on-synthetic, test-on-real; never only synthetic-on-synthetic.
- Check privacy: nearest-neighbour distance, exact matches, inference attacks.
- Deduplicate, filter labels, audit subgroups, watch mode collapse.
- Label provenance; keep synthetic removable and down-weightable.
- Augment real data; replace it only with strong evidence.

## Practical checklist
Write down, before generating anything, which gap the synthetic data is meant to fill and which real-data metric will judge success. Generate a small pilot batch first and inspect it manually for impossible combinations, duplicated phrasing, and stereotyped content; these defects scale silently if missed early. Keep generation prompts, seeds, model versions, and filters with the dataset so the batch can be reproduced or discarded as a unit. Revisit the synthetic share after every real-data collection effort, because the right ratio falls as genuine examples accumulate.

Treat synthetic data as a hypothesis about reality, and keep collecting the real evidence that can prove it wrong.
