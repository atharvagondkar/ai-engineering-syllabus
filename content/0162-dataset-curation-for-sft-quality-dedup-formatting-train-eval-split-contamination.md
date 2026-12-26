---
title: Dataset curation for SFT (quality, dedup, formatting, train/eval split, contamination)
group: TRACK C — AI Engineering (builder track)
order: 162
---
# Dataset curation for SFT (quality, dedup, formatting, train/eval split, contamination)

## Definition
Dataset curation for supervised fine-tuning (SFT) is the work of assembling instruction–response pairs that teach the desired behaviour: sourcing or synthesising examples, filtering for quality, deduplicating, formatting into the model's chat template, splitting into train and evaluation sets without leakage, and checking for contamination — evaluation data appearing in training, which inflates scores and destroys the eval's meaning. Models imitate their training data's distribution, including its errors, so curation quality caps model quality.

## Intuition
Training data is the textbook the model studies the night before the exam. A textbook with duplicated chapters, wrong answers, and the exam questions leaked inside produces a student who looks brilliant in rehearsal and fails in the room. Ten thousand carefully reviewed examples routinely beat a hundred thousand scraped ones, because every bad example actively teaches a bad habit.

## How it works / Formal theory
Pipeline stages: collect from logs (with consent and PII scrubbing), human writing, or synthetic generation; filter by length, language, toxicity, and quality heuristics or a judge model; deduplicate exact and near-duplicates (MinHash/LSH over n-grams, embedding similarity above ~0.95 cosine as a starting threshold); balance categories so rare-but-important behaviours are not drowned; format consistently with the exact chat template and special tokens used at inference. Split by group, not by row — all examples from one customer, document, or template family go to one side — otherwise near-identical examples straddle train and eval and leakage masquerades as skill:

```text
dedup:     exact hash -> MinHash near-dup -> embedding clusters
split:     group-aware (source/customer/template), 90/5/5 train/dev/test
contamin.: n-gram overlap (e.g. 13-gram) between train and eval/benchmarks
format:    single chat template, loss on responses only (completion-only)
```

Completion-only loss — masking the prompt tokens so gradients come from the response — is standard for SFT and prevents the model learning to generate user turns.

## Diagram

```text
  raw sources --> [clean/dedup: exact+near] --> [format: chat template]
        --> [quality filter] --> [split: train | eval (no overlap)]
        --> [contamination check vs eval/benchmarks]
        --> SFT dataset vN (versioned, provenance per example)
  leak path to block: eval example --near-dup--> train set = fake gains
```

## Worked example
Hypothetical: building SFT data for a claims-summary assistant. Raw pool: 120,000 log-derived pairs. PII scrubbing and quality filters removed 38%; near-duplicate detection found template-generated summaries repeated thousands of times and collapsed them, leaving 41,000. Category balancing upweighted rare fraud-flag summaries from 0.4% to 4%. Group-aware split by claim id produced a 2,000-example test set. A contamination check found 3% of test examples had near-twins in training from an earlier random split — removing them dropped measured accuracy from 93% to 88%, an honest number that then guided real improvements.

## Comparisons & trade-offs
| Source | Quality | Cost | Risk |
|---|---|---|---|
| Production logs | Real distribution | Scrubbing, consent, labelling | PII, biased toward easy cases, past mistakes |
| Human-written | Highest, targeted | Slow, expensive per example | Narrow coverage, annotator drift |
| Synthetic (strong model) | Good, scalable | Generation + filtering compute | Distils teacher's errors/style, licence terms |
| Public datasets | Free, broad | Filtering effort | Contamination, distribution mismatch |

## Failure modes & traps
Random row splits leaking near-duplicates into eval. Training on the model's own unfiltered outputs, amplifying its errors (model collapse in miniature). Format inconsistency — mixed templates teach the model that format is optional. Label inconsistency between annotators with no adjudication guidelines. PII or secrets surviving scrubbing into weights, where they can be regurgitated. Class imbalance teaching the model to ignore rare critical cases. Synthetic data that is fluent but factually wrong, passing style filters. And no dataset versioning, making a regression impossible to attribute to a data change.

## Interview follow-ups
**Q: How much SFT data do you need?** A: Quality dominates; hundreds of excellent examples can shift format, thousands to tens of thousands for robust behaviour. Scale only after error analysis says coverage is the gap.
**Q: How do you prevent contamination?** A: Group-aware splits, n-gram and embedding overlap checks against eval and public benchmarks, and a private held-out set refreshed periodically.
**Q: Why completion-only loss?** A: Gradients should teach responses, not prompt generation; masking prompts improves sample efficiency and format adherence.
**Q: Logs as training data — concerns?** A: Consent, PII, feedback bias (only satisfied users respond), and reinforcing past model mistakes; filter and scrub aggressively.
**Q: Dedup methods?** A: Exact hashing, MinHash for near-duplicates, embedding clustering for semantic duplicates; thresholds tuned by inspecting samples.

## Implementation notes
Version datasets immutably with a manifest: sources, filters applied, counts at each stage, split seed, and template version — so any model can be traced to exact data. Inspect random samples manually at every stage; automated filters have blind spots that ten minutes of reading exposes. Write annotation guidelines with examples and edge cases, measure inter-annotator agreement, and adjudicate disagreements rather than averaging them into noise. Keep a small golden set of hand-verified examples for smoke tests, separate from the larger eval. Track category coverage against production traffic so training distribution matches deployment, or deliberately differs where you want behaviour change — and document which. Store data with access controls proportional to its sensitivity; training sets concentrate exactly the data you least want leaked. Finally, plan refresh cadence: behaviour, products, and policies drift, and a dataset frozen at launch quietly becomes a liability.

## Cheat sheet
- Quality and consistency beat volume; bad examples teach bad habits.
- Dedup exact → near (MinHash) → semantic (embeddings).
- Group-aware splits; check n-gram overlap for contamination.
- One chat template; completion-only loss.
- Version datasets with manifests; read samples at every stage.
