---
title: "Golden dataset engineering: held-out slices, contamination and living eval sets"
group: TRACK B — AI foundations, LLMs, RAG, agents & evals
order: 475
---
# Golden dataset engineering: held-out slices, contamination and living eval sets

> B7. Evals, quality and observability [P0/L2–L3 — highest leverage]

## Definition

A golden dataset is a versioned, curated set of evaluation cases with known expected behaviour, used to measure an LLM system repeatedly across prompts, models, and releases. Engineering one well means deciding what each case asserts (expected behaviour and rubric, not necessarily one exact output string), covering the real distribution plus its dangerous edges — unanswerable questions, multi-passage reasoning, adversarial inputs, stale-document traps — splitting cases into a tuning slice you may iterate against and a held-out slice you touch only for honest measurement, and defending the set against contamination: leakage into prompts, few-shot examples, fine-tuning data, or the judge's calibration set. Because production traffic drifts, a golden set is a living artefact: failures sampled from production enter it, obsolete cases retire, and every change is versioned so scores remain comparable or their breaks are explicit.

## Intuition

A golden set is a contract about what "good" means, written as examples. If it contains only clean, answerable, single-document questions, it certifies a system that production will immediately embarrass. If engineers tune prompts against the same cases they report scores on, the set quietly becomes training data and the score becomes memorisation. If it never changes, it fossilises: last year's intents, policies, and document versions get measured forever while this year's failures go uncounted. The engineering is therefore mostly governance — splits, versioning, refresh cadence, contamination hygiene — wrapped around careful case authoring.

## Formal framework

Partition the set $D$ into tuning $D_{\text{tune}}$, held-out $D_{\text{hold}}$, and optionally a judge-calibration slice $D_{\text{cal}}$, pairwise disjoint. Report headline quality on $D_{\text{hold}}$; iterate freely on $D_{\text{tune}}$; calibrate judges on $D_{\text{cal}}$ so judge error and system error are not estimated on identical cases. Size each slice for the decision: estimating a pass rate within $\pm e$ at 95% confidence needs roughly

$$n \approx \frac{z^2\, p(1-p)}{e^2}$$

cases — about 385 for $e=0.05$ at worst-case $p=0.5$, and per-slice gates multiply this by the number of critical slices. Stratify by intent, difficulty, language, and risk so slice estimates exist where failures cost most, and weight aggregate scores back to production mix when strata are oversampled: $\hat{p} = \sum_s W_s \hat{p}_s$ with $W_s$ the production share. Contamination control is set hygiene: no case, near-duplicate, or paraphrase of $D_{\text{hold}}$ may appear in prompts, retrieval corpora used for few-shot examples, fine-tuning data, or synthetic-data seeds; check with embedding similarity and n-gram overlap, and record provenance per case. Living-set maintenance adds production failures at rate $\lambda$ and retires stale cases, keeping a frozen regression core $D_{\text{core}} \subseteq D$ unchanged so long-run trends stay interpretable while the rotating portion tracks current traffic.

## Diagram

```text
 production traffic + failures + adversarial authoring
                        |
                        v
              case authoring: input, expected
              behaviour, rubric, slice tags, provenance
                        |
        +---------------+---------------+----------------+
        |               |               |                |
   D_tune          D_hold           D_cal         D_core (frozen)
   iterate         report only      judge         trend line
   freely          honest score     calibration
        |               |               |
        +---- contamination checks: overlap vs prompts,
              fine-tuning data, few-shot, synthetic seeds
                        |
              versioned release of the dataset
              (changelog: added / retired / relabelled)
```

## Worked example (hypothetical)

Hypothetical: a banking-assistant team builds 600 golden cases: 360 from sampled real queries, 120 edge cases (unanswerable, ambiguous, multi-document), 80 adversarial (prompt injection, requests for disallowed advice), and 40 freshness traps where an outdated circular contradicts the current one. Split: 300 tuning, 200 held-out, 100 judge-calibration, with a 150-case frozen core drawn across slices. Early prompt iterations lift tuning pass rate from 71% to 88%; held-out, checked weekly rather than per iteration, moves 70% to 79% — the nine-point gap is overfitting made visible, and it redirects effort from prompt tweaks to retrieval fixes. A contamination audit finds 14 held-out questions paraphrased inside a few-shot example bank; removing them drops the held-out score two points and, more importantly, restores its meaning. Monthly, 30 production failures enter tuning, five graduate to held-out after relabelling review, and retired cases are archived with reasons in the changelog.

## Comparisons & trade-offs

| Choice | Benefit | Cost / risk |
|---|---|---|
| Expected behaviour + rubric | Accepts valid phrasing variety | Rubric ambiguity needs calibration |
| Exact expected output | Deterministic checking | Penalises correct alternatives |
| Large held-out slice | Honest, low-variance scores | Fewer cases to debug against |
| Production-sampled cases | Matches real distribution | Privacy review; label cost |
| Synthetic cases | Cheap edge coverage | Distribution mismatch, self-confirmation |
| Frozen core + rotating set | Trend comparability + freshness | Two numbers to explain |

## Failure modes & traps

- **Tuning on the test**: iterating against held-out cases, even by "just looking", converts them into tuning data.
- **Contamination by paraphrase**: near-duplicates in prompts or fine-tuning inflate scores without improving behaviour.
- **Answerable-only bias**: no unanswerable or refusal cases, so the system learns to always answer and hallucinates when evidence is absent.
- **Label rot**: policies and documents change but expected behaviour does not; the set starts rewarding wrong answers.
- **Judge-calibration overlap**: calibrating the judge on the same cases it then gates hides correlated errors.
- **Unversioned edits**: silent case changes make score movements uninterpretable; every dataset release needs a changelog.

## Interview follow-ups

**Q1. How do you build a golden set from scratch?** Sample real traffic, add edge/adversarial/unanswerable cases, define expected behaviour with rubrics, stratify, split tuning/held-out/calibration, version it.

**Q2. How big should it be?** Sized from the confidence width your decisions need, per critical slice; hundreds for gate-grade estimates, fewer for directional debugging.

**Q3. Tuning score 90%, held-out 78%. Diagnosis?** Overfitting to tuning cases or contamination; audit overlap, restrict held-out access, fix generalisable causes.

**Q4. How does the set stay alive without breaking trends?** Frozen regression core for trend, rotating production-failure intake, versioned releases with changelogs, periodic label audits.

**Q5. Expected output or expected behaviour?** Behaviour plus rubric for open-ended tasks; exact outputs only where the answer space is genuinely closed.

Case authoring quality deserves the same rigour as split hygiene. Each case should record its source, slice tags, expected behaviour, rubric, and the failure it exists to catch; cases nobody can explain get retired at review. Double-label a subset and measure labeller agreement, because ambiguous expected behaviour manufactures apparent system failures. Prefer fewer, sharper cases with crisp rubrics over bulk synthetic volume: a golden set is a measuring instrument, and instrument precision beats instrument size once basic coverage exists.

## Mastery check

Design the split, slice tags, contamination checks, and refresh policy for a 500-case golden set for a legal-document assistant; state which number you report to leadership, how often held-out may be run, and what happens when a policy change invalidates 10% of labels.

## Sources

- Kunal Keshav — https://www.linkedin.com/posts/kunalkeshav_rag-aiengineering-llm-activity-7526856752131371008-gFDe
- Girish Hiremath — https://www.linkedin.com/posts/girish-b-hiremath_day-47-activity-7505447884587237376-Y_Ci
- Sivaranjan A — https://lnkd.in/p/dPzf5dbq
- Primary: Anthropic, demystifying evals for AI agents; OpenAI evaluation documentation; Husain & Shankar, *Evals for AI Engineers*.
