---
title: Human evaluation operations (annotation workflows, quality control, cost)
group: TRACK B — AI foundations, LLMs, RAG, agents & evals
order: 92
---
# Human evaluation operations (annotation workflows, quality control, cost)

> B7. Evals, quality and observability [P0/L2–L3 — highest leverage]

## Definition

Human evaluation operations is the discipline of producing trustworthy human judgements at scale: recruiting and training annotators, designing labelling tasks and guidelines, routing work, controlling quality through gold cases and agreement checks, adjudicating disagreements, and managing cost and turnaround. Humans remain the reference instrument for quality — calibrating judges, labelling golden sets, judging high-stakes outputs — so the operations around them determine how much that reference can be trusted.

## Intuition

Labelling looks like a commodity until you read the labels. Untrained annotators guess at ambiguous criteria, rush piece-rate tasks, and drift from guidelines within weeks. The operation is a small factory whose product is judgement: input quality (clear tasks, right context), process control (training, gold seeds, agreement monitoring), and output inspection (adjudication, audits) decide whether the labels measure your product or annotator noise.

## How it works / Formal theory

Task design comes first. Decompose judgement into atomic questions a trained annotator can answer reliably — "does the answer cite the policy correctly" beats "rate quality 1–10." Provide the context the system had (source documents, conversation history), anchored examples including boundary cases, and an explicit "cannot tell" option whose rate itself is a signal. Pilot with a small batch, measure agreement, fix guidelines, then scale — guidelines are code, versioned and changelogged.

```text
cost per trusted label = (annotator time + training amortised + QA/adjudication + tooling)
                         / usable labels after quality filtering
quality controls: gold seed cases (known labels), overlap double-labelling,
                  per-annotator agreement tracking, attention checks, adjudication queue
```

Quality control layers: qualification tests before production work; seeded gold cases mixed invisibly into queues (annotators falling below threshold pause for retraining); overlap sampling to compute inter-rater agreement continuously; per-annotator dashboards for speed outliers (too fast means not reading) and label-distribution skew; adjudication by senior reviewers for disagreements and gate cases. Routing matches difficulty to expertise: domain experts for medical/legal correctness, trained generalists for tone/format, and never asking annotators to judge what they cannot verify.

Cost management is throughput engineering: batch sizes, task time targets, redundancy only where it buys information (double-label samples, not everything), pre-labelling by models with human correction where anchoring risk is acceptable, and reserving expensive expert time for adjudication and guideline design. Turnaround matters too — labels arriving after the launch decision are archaeology.

## Diagram

```text
+-----------------------------+
| Annotation queue            |
+-----------------------------+
               |
               v
+-----------------------------+
| Trained annotators          |
+-----------------------------+
               |
               v
+-----------------------------+
| Gold seeds + overlap QA     |
+-----------------------------+
               |
               v
+-----------------------------+
| Adjudication                |
+-----------------------------+
               |
               v
+-----------------------------+
| Trusted labels + cost/label |
+-----------------------------+
```

## Worked example

Hypothetical: labelling 3,000 support answers for correctness and completeness. Pilot with vague guidelines: agreement kappa 0.38, average 90 seconds per case. Redesign splits criteria into binary checks with anchored examples, adds source policy text, qualification test, and 8% gold seeds. Hypothetical production run: kappa 0.71, 55 seconds per case, 4% of annotators paused by gold-seed performance and retrained. Cost model: at a hypothetical $18/hour fully loaded, 55 seconds ≈ $0.28 per label; with 15% overlap and adjudication, about $0.36 per trusted label, roughly $1,080 for the set — versus the cost of one bad launch decision made on noisy labels. The pilot's real output was not labels; it was the guideline fixes.

## Comparisons & trade-offs

| Workforce | Strength | Weakness | Fits |
|---|---|---|---|
| Internal team | Domain knowledge, context | Expensive, biased toward own product | Guidelines, adjudication, gold labels |
| Trained vendor annotators | Scale, process, turnaround | Needs training investment | Bulk labelling with QA |
| Domain experts | Verifiable correctness | Scarce, costly, slow | Medical/legal/financial gates |
| Crowd platforms | Cheap, fast | Quality variance, confidentiality | Low-risk, simple judgements |
| Model pre-label + human verify | Speed | Anchoring bias | High-volume, low-stakes triage |

## Failure modes & traps

- Vague guidelines scaled fast: thousands of labels encoding private interpretations; agreement measured too late to fix cheaply. Pilot, measure, then scale.
- Piece-rate rushing: pay structures rewarding speed over care; detect via time-per-case outliers and gold-seed failure.
- Annotator drift: standards shift over weeks; rolling gold seeds and agreement tracking catch it, one-off training does not.
- Asking unverifiable questions: annotators judging factual correctness without sources — they guess, and the guess becomes ground truth.
- Confidentiality leakage: production data with PII sent to annotators without redaction, access control, or data-processing terms.
- Adjudication bottleneck: disagreements queue for one senior reviewer and stall the pipeline; staff adjudication as a role, not a favour.

## Interview follow-ups

**Q1. How do you ensure annotation quality?** Atomic tasks, anchored guidelines, qualification tests, seeded gold cases, overlap agreement monitoring, per-annotator tracking, and adjudication — measured continuously, not assumed.

**Q2. How do you design a labelling task?** Decompose into verifiable atomic questions, supply the context needed to verify, anchor boundary examples, allow "cannot tell," and pilot before scaling.

**Q3. How do you manage cost?** Redundancy only on samples, model pre-labelling where anchoring is acceptable, expert time reserved for adjudication/guidelines, and cost per trusted label as the unit.

**Q4. Internal, vendor, or crowd?** Internal for guidelines and gold, trained vendors for scale, experts for verifiable domain gates, crowd only for low-risk simple judgements with strong QA.

**Q5. What metrics run the operation?** Inter-rater agreement, gold-seed accuracy, time per case, adjudication rate, cost per trusted label, and turnaround versus decision deadlines.

## Deep dive — derivations, edge cases and decision rules

The statistical core of annotation operations is estimating a latent true label from fallible raters. In the Dawid–Skene model each annotator $k$ has a confusion matrix $\theta^{(k)}_{j\ell}=P(\text{label }\ell\mid \text{true }j)$, class priors are $\rho_j$, and labels are conditionally independent given truth. The posterior over an item's true class is then

$$P(Y_i=j\mid \text{labels})\propto \rho_j\prod_k \theta^{(k)}_{j,\,\ell_{ik}},$$

and EM alternates between soft-assigning items with this posterior and re-estimating each $\theta^{(k)}$ from expected counts. This buys two things majority vote cannot: annotators are weighted by demonstrated per-class reliability (a rater who never flags violations contributes little evidence about violations), and every label carries a posterior uncertainty that can route borderline items to adjudication instead of pretending consensus. The conditional-independence assumption is the price: if all annotators share the same misleading guideline, EM converges confidently to the shared error, which is why gold seeds with known labels must anchor the system externally.

Redundancy has sharply diminishing returns that should drive overlap design. If annotators are independently 80% accurate, majority-vote error with three raters is $3(0.2)^2(0.8)+(0.2)^3=0.104$; with five raters it falls to about $0.058$; with seven, about $0.033$. Each doubling of labelling cost buys a smaller absolute gain, and none of it fixes correlated error. **Hypothetical sensitivity analysis:** a queue of 10,000 items at 60 seconds each and a fully loaded \$20/hour costs \$0.33 per label. Single-labelling everything costs \$3,333 at 80% accuracy. Triple-labelling everything costs \$10,000 for roughly 90% consensus accuracy. The smarter design — single-label all, triple-label a random 15% overlap plus all model-flagged uncertain items, adjudicate disagreements — might cost about \$4,600 while estimating agreement continuously and concentrating spend where posterior entropy is highest. If annotator accuracy drops to 65% because guidelines are vague, triple-labelling only reaches about 72% consensus; spending the same money on guideline revision and retraining to reach 85% single-rater accuracy dominates any redundancy scheme. Measure first, then buy redundancy only against independent noise.

Failure modes are operational before they are statistical. Gold seeds that are easier than production items certify annotators who then fail on hard cases, so seeds must match the production difficulty mix and rotate before they are memorised or shared. Speed floors matter: an annotator averaging 8 seconds on items whose median is 55 seconds is pattern-matching, and per-annotator time distributions detect this earlier than accuracy does. Label-distribution skew — one rater using "cannot tell" at triple the team rate — usually signals a guideline interpretation split, not laziness. Pre-labelling with a model anchors humans toward the suggestion, inflating apparent agreement while importing model bias into the "human" ground truth; if pre-labels are used, hide them from a control subsample to measure the anchoring effect. Fatigue and drift mean Monday's calibration decays by Friday; rolling seeds and weekly agreement-by-annotator reviews are controls, not bureaucracy.

Decision rules: pilot 200–300 items before scaling and do not scale until $\kappa$ or Krippendorff's $\alpha$ reaches roughly 0.65–0.70 for the primary criterion, or the criterion is split until it does; pause and retrain annotators below about 85% gold-seed accuracy or beyond two standard deviations on speed; adjudicate items whose Dawid–Skene posterior maximum is below 0.8 rather than forcing a label; reserve expert hours for guideline authorship, seed creation, and adjudication, where one expert hour improves thousands of labels; and track cost per *trusted* label — total spend divided by labels surviving QA — as the unit economics, since raw cost per label rewards exactly the rushing that destroys trust.

### Sources

- Dawid & Skene, *Maximum Likelihood Estimation of Observer Error-Rates Using the EM Algorithm* — https://doi.org/10.2307/2346806
- Cohen, *A Coefficient of Agreement for Nominal Scales* — https://doi.org/10.1177/001316446002000104

## Cheat sheet

- Atomic, verifiable questions with context and anchored examples.
- Pilot → measure agreement → fix guidelines → scale. Guidelines are versioned code.
- QA: qualification, gold seeds, overlap sampling, per-annotator tracking, adjudication.
- Cost unit = cost per trusted label, including QA and training.
- Experts for gates and adjudication; generalists for bulk; redact before sharing data.
- Watch drift continuously; training decays.
