---
title: "Judge calibration science: Cohen's kappa, TPR/TNR and disagreement analysis"
group: TRACK B — AI foundations, LLMs, RAG, agents & evals
order: 472
---
# Judge calibration science: Cohen's kappa, TPR/TNR and disagreement analysis

> B7. Evals, quality and observability [P0/L2–L3 — highest leverage]

## Definition

Judge calibration is the discipline of proving that an LLM-as-judge measures what humans mean before its scores are allowed to gate a release, rank models, or monitor production. You freeze a rubric, run the judge on cases that humans have already labelled with that same rubric, and quantify agreement in ways that expose *which* errors the judge makes, not merely how often it agrees. The core toolkit is a confusion matrix against human labels, Cohen's kappa for chance-corrected agreement, true-positive and true-negative rates (TPR/TNR) for asymmetric error costs, rank or error metrics for graded scores, and a structured read of every disagreement. Calibration is not a one-off ceremony: a new judge model, rubric edit, prompt change, or traffic shift invalidates the old numbers and triggers recalibration.

## Intuition

A judge that agrees with humans 90% of the time sounds trustworthy until you learn that 90% of cases are passes — a judge that always says "pass" scores the same while catching nothing. Raw agreement rewards guessing the majority class. Kappa asks how much better than chance the agreement is; TPR and TNR split the errors into missed failures versus false alarms, which usually carry very different costs. The disagreements themselves are the real curriculum: clustered, they reveal ambiguous rubric lines, missing examples, label errors, and genuine judge blind spots, each demanding a different fix.

## Formal framework

Treat the human label $y \in \{0,1\}$ as reference and the judge verdict $\hat{y}$ as a classifier. From counts TP, FP, TN, FN:

$$\mathrm{TPR}=\frac{TP}{TP+FN}, \qquad \mathrm{TNR}=\frac{TN}{TN+FP}, \qquad p_o=\frac{TP+TN}{N}$$

where $p_o$ is observed agreement. Cohen's kappa corrects for agreement expected from the two marginal distributions alone:

$$\kappa=\frac{p_o-p_e}{1-p_e}, \qquad p_e = P(y{=}1)P(\hat{y}{=}1)+P(y{=}0)P(\hat{y}{=}0)$$

$\kappa=1$ is perfect agreement, $\kappa=0$ is chance-level, and negative values are worse than chance. Kappa is prevalence-sensitive: with very rare failures, even a good judge can show modest kappa (the prevalence paradox), which is exactly why TPR/TNR must accompany it. For ordinal scores (1–5), use weighted kappa or Spearman's $\rho$ for rank agreement plus mean absolute error for scale drift; for continuous scores, report MAE and calibration of the score itself. Because the human-labelled set is a sample, attach uncertainty: a proportion $\hat{p}$ on $n$ cases has standard error $\sqrt{\hat{p}(1-\hat{p})/n}$, so calibration sets of 50 cases cannot certify fine thresholds — a few hundred labelled cases, stratified by slice and enriched for failures, is the practical floor for a gating judge. Finally, correct downstream pass rates for judge error rather than reporting them raw: if the judge's TPR and TNR are known, the Rogan–Gladen estimator recovers an unbiased prevalence estimate, $\hat{\pi} = (\hat{p}_{\text{judge pass}} + \mathrm{TNR} - 1)/(\mathrm{TPR}+\mathrm{TNR}-1)$, valid when the calibration error rates transfer to the scored population.

## Diagram

```text
 human-labelled set (same rubric, stratified, failure-enriched)
                |
                v
 judge run (pinned model, temp 0, reasoning then verdict)
                |
                v
 confusion matrix ---> kappa | TPR | TNR | per-slice rates
                |
                v
 disagreement review: rubric gap? label error? judge blind spot?
        |                |                    |
   fix rubric      relabel / adjudicate   change judge / escalate
                |
                v
 recalibrate on held-out labels -> ship bar -> drift re-sampling
```

## Worked example (hypothetical)

Hypothetical: a support-answer judge must flag ungrounded replies. Humans label 400 answers, 100 truly failing and 300 passing. The judge catches 82 failures (TP), misses 18 (FN), false-alarms on 24 good answers (FP), and passes 276 (TN). Then $\mathrm{TPR}=0.82$, $\mathrm{TNR}=0.92$, and $p_o=358/400=0.895$. Marginals give $p_e = 0.25 \times 0.265 + 0.75 \times 0.735 = 0.618$, so $\kappa=(0.895-0.618)/(1-0.618)\approx0.73$ — respectable, yet the judge still lets 18% of bad answers through, which may be unacceptable if ungrounded replies create refunds. Reading the 42 disagreements shows 15 misses share one pattern: answers citing a correct policy number but an outdated effective date, which the rubric never mentions. Adding that clause and two examples, then recalibrating on a fresh 300-case held-out set, lifts TPR to 0.91 at TNR 0.90. Note the discipline: tuning on the calibration set and re-reporting on the same cases would have inflated both numbers.

## Comparisons & trade-offs

| Metric | What it tells you | Blind spot |
|---|---|---|
| Raw agreement | Overall match rate | Majority-class guessing looks good |
| Cohen's kappa | Agreement beyond chance | Falls under extreme prevalence |
| TPR (recall on failures) | Share of real failures caught | Ignores false-alarm cost |
| TNR (specificity) | Share of good cases passed | Ignores missed failures |
| Spearman / MAE | Rank / scale fidelity for graded scores | Hides threshold-region errors |
| Per-slice rates | Where the judge is weak | Small slices give noisy estimates |

## Failure modes & traps

- **Calibrating on easy cases**: a set sampled from happy-path traffic contains few failures, so TPR is estimated from a handful of cases and collapses in production.
- **Rubric mismatch**: humans label with tacit knowledge the judge prompt never states; disagreement then measures underspecification, not judge quality.
- **Tuning and testing on the same labels**: iterating the prompt against the calibration set overfits it; keep a held-out slice for the reported numbers.
- **Treating human labels as infallible**: low human–human agreement caps achievable kappa; adjudicate label disputes before blaming the judge.
- **One global number**: aggregate kappa can hide a slice (a language, intent, or document type) where the judge is near chance.
- **Silent judge drift**: provider model updates or rubric edits change error rates; pin versions and re-sample human labels on a schedule.

## Interview follow-ups

**Q1. Your judge agrees with humans 92% of the time. Is it good?** Not answerable alone: ask for prevalence, kappa, TPR/TNR, and slice breakdowns; a majority-class guesser can hit 92%.

**Q2. Kappa is 0.55 but TPR/TNR are both above 0.9. Reconcile.** Likely extreme prevalence compressing kappa; report all three and judge fitness by error costs, not a kappa folklore threshold.

**Q3. How many human labels do you need?** Enough that confidence intervals on TPR/TNR are narrower than your ship margin; enrich for failures and critical slices rather than sampling purely at random.

**Q4. Judge and humans disagree on 15% of cases. Next step?** Cluster disagreements into rubric gaps, label errors, and judge blind spots; fix each cause differently, then recalibrate on held-out labels.

**Q5. When must you recalibrate?** On judge model or rubric change, traffic-mix shift, or scheduled drift checks where fresh human labels show error rates moving outside their intervals.

## Mastery check

Given TP=45, FN=5, FP=30, TN=220, compute TPR, TNR, $p_o$, $p_e$, and kappa; state which error dominates, whether you would let this judge block releases for a safety-critical failure class, and what additional slice data you would demand before deciding.

## Sources

- Dhruw Gupta — https://www.linkedin.com/posts/dhruw-gupta-b1251116_llmasajudge-generativeai-mlflow-activity-7514723630891618304-JiA_
- Lan Chu — https://www.linkedin.com/posts/lanchuhuong_i-just-finished-reading-evals-for-ai-engineers-activity-7537540661839826944-oL84
- Primary: Cohen (1960), coefficient of agreement; Husain & Shankar, *Evals for AI Engineers* (TPR/TNR calibration); Zheng et al., MT-Bench judge agreement; Anthropic, demystifying evals for AI agents.
