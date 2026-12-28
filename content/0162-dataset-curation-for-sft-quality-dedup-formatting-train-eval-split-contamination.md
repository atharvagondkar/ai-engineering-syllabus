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

## Deep dive — derivations, edge cases and decision rules

**Mechanism and derivation.** Two quantities quietly determine whether an SFT dataset helps: label noise and leakage. For binary labels flipped independently with probability $\eta$, the usable signal scales as $(1-2\eta)$, so effective sample size shrinks quadratically, $n_{\mathrm{eff}} \approx n(1-2\eta)^2$; at $\eta=0.1$ you keep only 64% of your data's value, and at $\eta=0.2$ only 36%. Leakage inflates measurement instead: if a fraction $c$ of the eval set has near-twins in training that the model memorises, observed accuracy is $A_{\mathrm{obs}} = (1-c)A_{\mathrm{true}} + c A_{\mathrm{mem}}$, with $A_{\mathrm{mem}}$ near 1. Near-duplicate detection itself is statistical: MinHash estimates Jaccard similarity $J$ from $k$ hash minima, with standard error $\sqrt{J(1-J)/k}$, so $k=128$ and $J=0.8$ give a standard error near 0.035 — thresholds must sit several standard errors from the similarity you actually care about, or borderline pairs flip classification between runs.

$$n_{\mathrm{eff}} \approx n(1-2\eta)^2, \qquad A_{\mathrm{obs}} = (1-c)A_{\mathrm{true}} + cA_{\mathrm{mem}}$$

**Second worked example (hypothetical).** A team assembles 80,000 SFT pairs for insurance-claim triage. Double-labelling a 1,000-example audit sample shows 12% disagreement, implying $\eta \approx 0.06$ per annotator if errors are independent, so $n_{\mathrm{eff}} \approx 80{,}000 \times 0.88^2 \approx 62{,}000$ — already a fifth of the budget wasted. Their eval shows 91% accuracy, but an overlap audit finds $c=0.08$ of eval examples have near-duplicates in training; solving $0.91 = 0.92 A_{\mathrm{true}} + 0.08$ gives $A_{\mathrm{true}} \approx 90.2\%$, a modest correction. Sensitivity: if contamination were $c=0.25$, the same 91% would imply $A_{\mathrm{true}} = (0.91-0.25)/0.75 = 88\%$, and a competing dataset honestly scoring 89% would actually be better. If adjudication cuts $\eta$ to 0.03, effective data rises to $80{,}000 \times 0.94^2 \approx 70{,}700$, worth more than buying 10,000 fresh noisy examples.

**Edge cases and failure modes.** Dedup can delete legitimate repetition: boilerplate refusals or standard disclaimers should recur, and collapsing them teaches the model they are rare. Embedding-based dedup at a fixed cosine threshold removes hard negatives that merely look similar, flattening decision boundaries. Group-aware splits by customer fail when one customer dominates volume, leaving an eval set from a handful of groups with huge variance. Synthetic data generated from eval-adjacent prompts contaminates without any literal overlap. PII scrubbing that replaces names with a single token teaches the model to emit that token. Finally, filtering by a judge model imports the judge's style preferences, so the dataset drifts toward verbose, hedged answers regardless of the target behaviour.

**Decision rules.** Spend on adjudication before volume whenever audited disagreement exceeds ~10%. Set MinHash $k \geq 128$ and validate the similarity threshold by hand-labelling 200 pairs near it. Require contamination $c < 1\%$ on the frozen eval, measured by both 13-gram overlap and embedding neighbours above ~0.95 cosine. Cap any single template family at a few percent of training tokens. Keep category proportions within about a factor of three of production unless deliberately rebalancing rare critical classes, and record that choice in the manifest. If a filter removes more than half the raw pool, inspect what it removed before trusting what remains.

**Audit note.** Keep a permanent audit sample: a few hundred examples, double-labelled and adjudicated, drawn from production distribution and never trained on. Re-score each dataset version against it, because aggregate counts hide drift in what the filters keep. Track three numbers per version — audited label error $\eta$, contamination fraction $c$ against the frozen eval, and the share of tokens from the single largest template family. If any moves adversely while total size grows, the dataset got worse, not bigger. Provenance fields per example (source, generator model and version, filter outcomes, licence) make it possible to excise a bad batch later; without them, the only remedy for a discovered defect is discarding the whole dataset and starting again.

### Sources
- Zhou et al., LIMA: Less Is More for Alignment: https://arxiv.org/abs/2305.11206
- Lee et al., Deduplicating Training Data Makes Language Models Better: https://arxiv.org/abs/2107.06499

## Cheat sheet
- Quality and consistency beat volume; bad examples teach bad habits.
- Dedup exact → near (MinHash) → semantic (embeddings).
- Group-aware splits; check n-gram overlap for contamination.
- One chat template; completion-only loss.
- Version datasets with manifests; read samples at every stage.
