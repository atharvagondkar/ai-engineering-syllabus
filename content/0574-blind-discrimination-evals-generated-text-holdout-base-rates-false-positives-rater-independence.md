---
title: 'Blind discrimination evals for generated text: holdout authors, base rates, false positives, rater independence and stylometry limits'
group: Latest — Dec 2026 update
order: 574
---

# Blind discrimination evals for generated text: holdout authors, base rates, false positives, rater independence and stylometry limits

> Evals deep-dive · AI Engineering

## Definition

**A blind discrimination eval presents raters with a mix of human-written and model-generated texts, labels hidden, and measures whether they can tell which is which — reported as a full confusion matrix against a stated base rate, with independent raters, a no-treatment control, and enough items to distinguish the effect from chance.** It is the eval design behind every "our AI fooled humans X times out of Y" claim, and it is almost always run badly: tiny n, the builder as sole rater, sensitivity reported without false positives, announced 50% base rate, generated items that are rewrites of the human items' content, and no baseline showing the treatment (a voice guide, a fine-tune, a humanizer) beat plain prompting. Generic eval machinery is already taught — [golden datasets](0086-golden-datasets-representative-edge-and-adversarial-cases.html), [inter-rater agreement](0088-golden-datasets-inter-rater-agreement.html), [pairwise comparison](0090-offline-evals-exact-match-rubric-scoring-pairwise-comparison.html), [LLM-as-judge calibration](0091-llm-as-judge-design-calibration-against-human-labels-biases-position-verbosity-s.html), [human evaluation operations](0092-human-evaluation-operations-annotation-workflows-quality-control-cost.html), [judge calibration science](0472-judge-calibration-science-cohens-kappa-tpr-tnr-and-disagreement-analysis.html), [pairwise vs pointwise judging](0473-pairwise-versus-pointwise-judging-swap-consistency-both-bad-and-rater-drift.html), [held-out slices and contamination](0475-golden-dataset-engineering-held-out-slices-contamination-and-living-eval-sets.html). The gap is authorship discrimination specifically: base-rate reasoning, false-positive accounting, rater independence, training-on-the-test by iterating against slop flags, and what human raters vs AI detectors vs stylometry can each actually establish about short generated text.

> Evidence note: triggered by a seed post (Veer Adyani, 2026-12-31, https://lnkd.in/p/d_gmMCUX, author claims unverified): per-person Claude writing guides from 160 scraped posts with 40 held out, fresh agents rewriting from idea + facts + guide, self blind test on 24 anonymised posts (12 AI / 12 real) catching 3/12 AI, iterated slop-flagging, approve/skip publishing via Buffer. Honesty labels, verified 2027-01-01: **3/12 is statistically compatible with chance** (below), false positives unreported so accuracy is unknowable, sole rater built the system, selection of "some of the 40" holdout undisclosed, and no no-guide control — so the result cannot attribute anything to the guide. **Corpus provenance matters to eval validity too**: posts scraped via treg free calls sit against LinkedIn §8.2 / X ToS automated-collection prohibitions (aggregators included on LinkedIn's reading; treg's terms push upstream compliance onto the user), and public posts may already be in model pretraining — holdout from your split is not holdout from the model. Literature context: humans detecting AI text cluster near chance (systematic review of 30 studies; TURING ~59%; Georgetown/PNAS political posts 58.6% correct, X at chance), so "a human couldn't tell" is the expected outcome for competent LLM text even with no voice cloning at all.

## Intuition

A discrimination eval is a classifier evaluation where the classifier is a human. Everything you know about evaluating classifiers applies, and every shortcut that would embarrass you in a model eval — reporting recall without precision, testing on training data, n=12, the model author as the labelling team, no baseline — is somehow acceptable when the claim is "fooled a human". Reframe it that way and the design writes itself: the rater emits a prediction (AI / human, ideally with confidence), ground truth is known by construction, and you report sensitivity, specificity, precision and accuracy with intervals, per slice (author, platform, length), against baselines (chance, no-guide generation, detector scores). Two further intuitions matter. First, base rate is part of the instrument: telling raters "half of these are AI" sets their threshold in a way no real feed does, so a 50%-base-rate test measures discrimination under laboratory priors, not pass-through in the wild. Second, the task you give the generator defines the claim: rewriting a held-out post from its own idea and facts tests surface rendering; generating a novel post in-voice from a fresh idea tests authorship. Most viral blind tests quietly run the first and claim the second.

## How it works / Formal framework

**1. The statistics of 3/12: do this arithmetic before believing any headline.** Treat "caught" as 3 successes in 12 trials. Under random guessing on the AI items (p = 0.5), P(X ≤ 3) for Binomial(12, 0.5) ≈ 0.073; two-sided p for a result at least this far from 6 is ≈ 0.146 — not significant at 5%. Point estimate of sensitivity is 25%, with 95% Wilson interval roughly 8.9%–53.2% (exact Clopper–Pearson ≈ 5.5%–57.2%): the interval includes chance (50%) and also genuinely poor detection, because n = 12 cannot distinguish "clones are excellent" from "rater is at/below chance, as the literature predicts for almost any AI text". Power is correspondingly low: even at true sensitivity 75%, a one-sided test needing ≥9/12 to reject chance succeeds only ~65% of the time. Design consequence: size the eval from the effect you claim. Detecting 60% vs 50% accuracy at conventional power needs on the order of 200 judgements; per-author claims need that per author, not pooled across ten voices.

$$ P(X \le 3 \mid n=12, p=0.5) = \sum_{k=0}^{3} \binom{12}{k} 0.5^{12} \approx 0.073 $$

**2. Sensitivity without false positives is not a result.** "Caught 3/12 AI" reports true positives only. With TP = 3, FN = 9 and unknown false positives among the 12 real posts, overall accuracy ranges from 62.5% (FP = 0, precision 100% — a conservative rater whose threshold, not clone quality, drives the number) through 50% (FP = 3) to 25% (FP = 9, worse than chance overall). Human raters show a bias to label text "human" (TURING), so low catch rates often measure threshold/bias, not generation quality. Report the full 2×2 confusion matrix, sensitivity, specificity, precision, and confidence ratings if collected (enabling ROC-style analysis instead of a single threshold). Any claim quoting catches without false alarms should be read as marketing until the matrix appears.

**3. Raters: independence, multiplicity, and the self-rating trap.** The builder as sole rater fails three ways: not independent (knows the method and its tells), not blind to the hypothesis (expects/hopes the clones pass), and singular (no inter-rater agreement, no estimate of rater variance — see [inter-rater agreement](0088-golden-datasets-inter-rater-agreement.html) and [human eval operations](0092-human-evaluation-operations-annotation-workflows-quality-control-cost.html)). Expertise cuts the other way: heavy AI-writing users can be far better detectors (majority vote of five frequent users misclassified 1/300 articles in one ACL 2025 study as summarised), and aggregation across raters beats individuals — so rater selection is a design variable to state, not a detail. Credible shape: multiple independent raters who do not know the method, randomised item order, attention checks, per-rater and pooled matrices, agreement statistics. Self-tests are demos; label them as such.

**4. Holdout discipline and leakage: 160/40 is necessary, not sufficient.** Splitting a corpus 160 train / 40 holdout per author is good practice in principle; the leaks are in the details. Near-duplicate posts (same thread, series, reposted template) across the split leak style and content. Selecting "some of the 40" for the test without a pre-registered random protocol invites cherry-picking (most generic real posts, best-of-several generations — state that first generations were used, or sample generations). Iterating "flag the slop, regenerate, retest" on the same distribution is training on the test: each round tunes the generator to the rater's tells, so the final number measures adaptation to that rater, not general indistinguishability — use a fresh holdout and fresh raters after iteration, or report iteration count as part of the method. "Fresh agents" control conversation memory, not model memory: public posts by known creators may be in pretraining, so the guide may be reconstructing memorised voice. And corpus acquisition is part of validity: a corpus scraped against platform terms (treg/aggregator route) is both a policy problem and a reproducibility problem — nobody can legally rebuild your dataset to check you. Prefer consented/own corpora and official exports; document provenance (see PM companions on corpus consent).

**5. Task design: rewrite vs novel generation, and the missing control.** Handing the rewriter the holdout post's idea and facts removes the hardest part of authorship — having the idea, knowing the facts, choosing omissions — and matches topic/content cues by construction. Real impersonation or in-voice production must generate novel content, where factual and style drift appear. Test both, claim only what you tested. Equally, without a control condition (same model, no guide; generic prompt; wrong person's guide) indistinguishability cannot be attributed to the guide rather than to the base model being good at platform pastiche by default — the literature (near-chance human detection generally; Georgetown/PNAS 58.6% across 19,500 paired comparisons, X at chance; a 200-marketer/30-post industry test at 61% with generic content near chance) says the null hypothesis is already "humans mostly can't tell". The interesting claim is guide > no-guide, in-voice, on novel ideas, to independent readers. Also separate the three measurement targets people conflate: content preservation, style strength, and fluency (style-transfer evaluation), plus authorship discrimination — a text can be fluent and on-topic while sounding like nobody in particular.

**6. Detectors and stylometry: secondary signals with known failure modes.** AI detectors score statistical patterns (perplexity-class signals), not authorship: Liang et al. (Patterns 2023) found seven GPT detectors misclassifying non-native-English TOEFL essays as AI at 61.22% average false-positive rate, bypassable by prompting for linguistic diversity; editing/paraphrasing and short templated social posts degrade them further. Neither "detector flagged it" nor "detector passed it" proves authorship — use detectors as a secondary, bias-documented signal, never as ground truth, and never as a gate on human writers. Stylometry on short posts is sparse-signal: function-word frequencies go high-variance, topic noise dominates style, cross-topic separation of what vs how is hard; transformer methods help but adversarial mimicry and lack of standardised evaluation remain open, and forensic open-set work treats stylometry as ranking/triage, not single-name identification. Pre-registered style-imitation work (Idiolect, 2026: prompting/fine-tuning/style-transfer all below the real author's LUAR range) suggests measured authorship gaps persist even when casual readers are fooled — human discrimination and stylometric verification are different instruments measuring different things; report which one your claim rests on. Slop tells-lists (rule-of-three, em dashes, negative parallelism) are rater heuristics with copy-cluster provenance, not validated detectors; humans mimicking AI style ("Claudish" priming) further breaks tell-based judgement.

**7. A credible protocol, and when not to run one.** Pre-register: authors, corpus provenance/consent, split protocol, generation task (rewrite vs novel), controls (no-guide), item sampling (random, first-generation), rater pool (independent, method-blind), base rate (state it; consider unannounced/lower base-rate arms for ecological validity), and analysis (confusion matrix, intervals, per-author/per-platform slices, confidence). Size for the claimed effect (≥100 items per condition as a floor for headline claims; more per author). Iterate on a development set; final numbers on untouched holdout with fresh raters. Add detector/stylometry as secondary signals with bias caveats. Publish the matrix, not the catch count. When NOT to run: when the decision does not depend on indistinguishability (most product decisions depend on quality, truth and permission — see PM companions), when corpus rights are murky, or when the only use of a passing score is to justify undisclosed mimicry. An eval whose success criterion is deception needs a policy review before a power analysis.

## Diagram

```text
Claim: "AI in creator voices fooled raters 9/12"
  |
  v
Reframe: human = classifier -> demand classifier-eval rigour
  confusion matrix (TP/FN/FP/TN) | base rate stated | intervals
  3/12 sensitivity: Wilson 95% ~9-53%, two-sided p~0.146
  FP unknown -> accuracy anywhere 62.5% .. 25%  => uninterpretable
  |
  v
Design checks
  raters independent + multiple?   (builder-as-rater = demo)
  holdout clean? (near-dupes, selection, iterate-then-retest,
                  pretraining memorisation, corpus provenance)
  task = rewrite (idea+facts given) or novel in-voice generation?
  control = no-guide baseline?     (null: humans near chance anyway)
  n sized for claimed effect?      (per author, not pooled)
  |
  v
Secondary signals, bias-documented: AI detectors (61% FPR on
  non-native essays, Liang 2023) | stylometry (sparse on short
  posts; triage not identification) | tells-lists (heuristics)
Verdict rule: no matrix + no control + self-rater = marketing,
  whatever the catch count
```

## Worked example

Hypothetical (illustrative only): a team claims its voice-guide system "passes as our founder" after the founder catches 3/12 AI drafts in a 24-post self-test. Rebuild the eval properly. **Corpus:** founder's own consented posts, 160/40 split with near-duplicate series kept on one side, provenance documented. **Conditions:** guide vs no-guide, novel ideas from the founder's real note queue (not rewrites of holdout posts), first generations only, randomised. **Raters:** 12 independent readers who know the founder's writing but not the method; each rates 40 items (20 AI across conditions, 20 real holdout), base rate announced as "some are AI" with a second unannounced arm; confidence 1–5 collected. **Analysis:** confusion matrices per condition; guide sensitivity 38% (95% CI 29–48%) vs no-guide 44% (35–54%) — overlapping intervals, no significant guide advantage on discrimination; specificity 71% shows raters over-call AI on the founder's templated real posts; per-platform slice shows short posts near chance, long posts detectable. **Decision:** the guide may still earn its keep on edit-distance and cadence (product metrics), but the indistinguishability claim is withdrawn, publishing stays human-approved with disclosure policy applied, and iteration continues on a development set with a fresh holdout reserved. That is what the same experiment looks like when it can actually change a decision.

## Decision table

| Situation | Eval call | Why |
|---|---|---|
| Catch count quoted, no false positives | Reject as evidence; demand confusion matrix | Accuracy/precision unknowable from sensitivity alone |
| n = 12 AI items, 3 caught | Chance-compatible (p ≈ 0.146 two-sided) | Wilson interval ~9–53% includes 50% |
| Builder is sole rater | Demo, not eval | Not independent, knows tells, n_raters = 1 |
| Iterated slop-flagging then retested same set | Training on the test; fresh holdout + raters | Final number measures adaptation to that rater |
| Rewrites of holdout idea+facts | Claim rendering only, not authorship | Hardest part of authorship removed by construction |
| No no-guide control | Cannot attribute effect to guide | Null is already near-chance human detection |
| Announced 50% base rate | Lab discrimination, not feed pass-through | Threshold set by announced prior |
| Detector pass/fail as proof | Secondary signal only, bias stated | 61% FPR on non-native essays (Liang 2023) |
| Stylometry on short posts | Triage/ranking signal | Sparse signal; not single-name identification |
| Pooled across 10 authors | Report per-author slices | Pooling hides 2-works/8-fails |
| Corpus scraped via aggregator | Provenance + reproducibility failure | ToS risk; nobody can rebuild dataset to verify |
| Success = undisclosed mimicry | Policy review before power analysis | Indistinguishability from a person is a liability |

## Traps

- **Sensitivity theatre.** "Fooled 9/12" with false alarms unreported; a conservative rater manufactures the headline.
- **Self-rating with iteration.** Flag slop, regenerate, retest yourself: you have trained generator and rater on each other and measured the coupling.
- **Holdout in name only.** Near-duplicates across the split, hand-picked test items, best-of-n generations, public posts possibly memorised in pretraining.
- **Rewrite-as-authorship.** Idea and facts supplied, surface rendering tested, novel in-voice generation claimed.
- **Detector as ground truth.** Especially punitive to non-native writers; a pass proves little, a flag proves less.
- **Tells-list epistemology.** Copy-clustered heuristic lists treated as validated detection, while humans primed by AI style get flagged for writing like the model.

## Interview follow-ups

- "A founder claims AI posts in creators' voices fooled him 9 times out of 12. Evaluate the claim." Strong answers compute the binomial/Wilson reality of 3/12, demand false positives and the confusion matrix, name self-rater/base-rate/rewrite-task/no-control flaws, cite near-chance human detection literature as the null, and specify the pre-registered multi-rater controlled design that could actually support the claim.
- "Design an eval for whether our voice guide beats plain prompting." Strong answers use consented corpus with clean holdout, novel-idea generation, guide vs no-guide conditions, independent method-blind raters, sized samples with intervals, per-author slices, confidence ratings, and product metrics (edit distance, approval quality) alongside discrimination.
- "Can we use an AI detector to gate submissions?" Strong answers refuse detector-as-ground-truth, cite false-positive bias against non-native writers, propose provenance/process controls and human review, and keep detectors as documented secondary signals.

## Sources

- Seed trigger: Veer Adyani, 2026-12-31, https://lnkd.in/p/d_gmMCUX — author claims (160/40 corpus, 3/12 blind test, treg legality) unverified; design flaws analysed, not endorsed.
- Detection literature: systematic review, humans near chance https://arxiv.org/pdf/2604.03437 · TURING (LREC 2026, ~59%) https://aclanthology.org/2026.lrec-1.355.pdf · Georgetown McCourt/PNAS (58.6%, X at chance) https://mccourt.georgetown.edu/news/mccourt-faculty-find-people-struggle-to-tell-ai-from-human-political-posts/ · Liang et al. detector bias, arXiv:2304.02819 https://arxiv.org/abs/2304.02819v1 · Idiolect pre-registered style imitation https://idiolect.app/research/present-but-unreproducible (founder research for own product — interest flagged) · industry blind test (self-reported methodology, verify before citing) https://themarketingverdict.com/ai-vs-human-content
- Provenance/terms: treg free social API https://treg.to/free/social-media-api · treg Terms https://treg.to/terms · LinkedIn prohibited software / §8.2 https://www.linkedin.cn/help/learning/answer/a1341387 · Buffer AI-Generated flagging https://support.buffer.com/articles/flagging-posts-as-ai-generated-in-buffer-V7jAnzYJ5n
- Cross-links in this site: [golden datasets](0086-golden-datasets-representative-edge-and-adversarial-cases.html), [inter-rater agreement](0088-golden-datasets-inter-rater-agreement.html), [pairwise comparison](0090-offline-evals-exact-match-rubric-scoring-pairwise-comparison.html), [LLM-as-judge calibration](0091-llm-as-judge-design-calibration-against-human-labels-biases-position-verbosity-s.html), [human evaluation operations](0092-human-evaluation-operations-annotation-workflows-quality-control-cost.html), [judge calibration science](0472-judge-calibration-science-cohens-kappa-tpr-tnr-and-disagreement-analysis.html), [pairwise vs pointwise](0473-pairwise-versus-pointwise-judging-swap-consistency-both-bad-and-rater-drift.html), [held-out slices and contamination](0475-golden-dataset-engineering-held-out-slices-contamination-and-living-eval-sets.html).
- Cross-site companions: https://atharvagondkar.github.io/ai-pm-syllabus/0532-voice-guide-from-your-own-corpus-personal-content-system-approve-skip-scheduled-publish.html · https://atharvagondkar.github.io/ai-pm-syllabus/0533-ai-generated-content-disclosure-voice-mimicry-corpus-consent-labelling-impersonation-scraping-tos.html · https://atharvagondkar.github.io/system-design-syllabus/ · https://atharvagondkar.github.io/ai-interview-questions/
