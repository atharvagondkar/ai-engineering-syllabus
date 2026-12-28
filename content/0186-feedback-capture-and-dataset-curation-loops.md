---
title: Feedback capture and dataset curation loops
group: TRACK C — AI Engineering (builder track)
order: 186
---
# Feedback capture and dataset curation loops

## Definition
Feedback capture and dataset curation loops turn production interactions — thumbs up/down, corrections, edits, escalations, implicit signals like retries or abandonment — into curated datasets that improve prompts, retrieval, fine-tunes, and eval sets. The loop is the compounding asset of an LLM product: every failure correctly captured, labelled, and folded back makes the next version measurably better, while competitors without the loop guess.

## Intuition
A chef who never hears which dishes come back untouched cannot improve the menu. Feedback loops are the returned plates, labelled by table and course. But raw feedback is noisy, biased, and sparse — the craft is converting it into trustworthy training and evaluation signal without teaching the system to please the loudest diners or repeat yesterday's mistakes.

## How it works / Formal theory
Capture: explicit ratings with optional reason codes, user edits of generated text (a rich signal — the diff is the label), acceptance/rejection in workflows, escalation outcomes, and implicit signals (regeneration, copy-paste use, session abandonment). Join feedback to traces: prompt/model versions, retrieved context, inputs. Curate: deduplicate, cluster failures by type, label root cause (retrieval miss, reasoning error, format, policy), balance categories, scrub PII, and split into eval additions versus training candidates with contamination care:

```text
loop: capture -> join traces -> triage/cluster -> label root cause
      -> eval set additions (regression) + training candidates
      -> fix (prompt/retrieval/data/model) -> eval gate -> deploy
      -> monitor whether the failure class shrinks
```

Feedback bias correction matters: dissatisfied users over-report, some segments never rate, and explicit ratings correlate with style. Weight by segment and validate against sampled human review of unrated traffic.

## Diagram

```text
  users --> thumbs / edits / corrections / escalations
        |
        v
  [feedback store: linked to trace + release_id]
        | curate: dedup, label, strip PII
        v
  [golden eval set grows] + [SFT/preference data candidates]
        |
        v
  next release evaluated against yesterday's real failures
```

## Worked example
Hypothetical: a drafting assistant collected edit diffs on generated emails. Clustering 8,000 edited drafts showed 34% of edits shortened the text, 18% fixed invented details, 12% changed tone. Shortening edits became a prompt and length-guidance fix; invented details traced to missing context, fixed by retrieval changes; tone examples became few-shot additions. Edit rate fell from 46% to 31% of drafts over two releases, and the clustered failures seeded 600 new eval cases so regressions would be caught automatically.

## Comparisons & trade-offs
| Signal | Richness | Bias/noise | Volume |
|---|---|---|---|
| Thumbs up/down | Low | Extreme responders | Medium |
| Reason-coded feedback | Medium | Category design limits | Medium |
| User edits/diffs | High — shows desired output | Editors differ from non-editors | Medium |
| Implicit (retry, abandon) | Medium | Ambiguous meaning | High |
| Expert review of samples | Highest | Cost per label | Low |

## Failure modes & traps
Training directly on raw feedback without curation, teaching popularity over correctness. Feedback loops that amplify bias: the system improves for vocal segments while degrading for silent ones. PII and confidential content flowing from production into training sets without scrubbing or consent basis. Eval contamination: feedback cases used for training then reused to prove improvement. Vanity metrics — rating volume up, quality flat. No root-cause labelling, so every fix is prompt roulette. And loops with no owner, where feedback accumulates unread until users stop providing it.

## Interview follow-ups
**Q: Best feedback signals?** A: Edits/diffs and workflow outcomes carry the most information; ratings need reason codes; implicit signals add volume with ambiguity.
**Q: Handling feedback bias?** A: Segment weighting, sampled review of unrated traffic, and validating fixes on representative evals, not just rated cases.
**Q: Eval versus training split?** A: Failures become eval cases first to lock in regression detection; training use requires separate curation and contamination checks.
**Q: Privacy in the loop?** A: Consent basis, PII scrubbing, access controls, retention limits, and exclusion of sensitive categories.
**Q: Proving the loop works?** A: Failure-class rates shrinking release over release, edit/acceptance rates, and eval scores on feedback-derived cases.

## Implementation notes
Design capture into the product surface where the work happens — edit diffs and accept/reject buttons beat separate survey forms. Make reason codes short and mapped to root-cause categories engineers can act on. Staff triage as a rotating responsibility with service-level targets; unreviewed feedback is a broken promise to users. Automate clustering and deduplication, but keep humans labelling root causes on samples to keep categories honest. Version datasets derived from feedback with provenance back to trace ids. Close the loop visibly where appropriate — release notes citing user-reported fixes encourage continued feedback. Measure loop health: capture rate, triage latency, percentage of failure classes with owners, and regression recurrence. The loop is an operational discipline with tooling attached, not a dashboard.

Loop governance matters as volume grows: define who may promote feedback-derived data into training, what review it needs, and how poisoned or manipulated feedback is detected — coordinated rating campaigns and adversarial edits are real attack surfaces once users learn feedback trains the system. Rate-limit and weight feedback by account trust where appropriate. Also respect deletion requests: feedback tied to a user must be removable from datasets, which requires provenance tracking from capture to every derived artefact. Designing that lineage early is far cheaper than reconstructing it under a compliance deadline.

## Deep dive — derivations, edge cases and decision rules

### Feedback is a biased sample, and bias has a formula

Users who rate are not a random draw from users who were served. If segment $s$ makes up share $w_s$ of traffic but responds with probability $r_s$, the naive average over ratings estimates $\sum_s w_s r_s \mu_s/\sum_s w_s r_s$, not the population mean $\sum_s w_s\mu_s$. Inverse-propensity weighting repairs this when response propensities are estimable: weight each rating from segment $s$ by $1/r_s$ (or by $w_s$ over its share of responses), accepting higher variance in exchange for removing systematic distortion. The same selection logic governs edit diffs and escalations, which over-represent long, high-stakes or badly failed outputs. Label quality needs its own check before curated data teaches anything. Cohen's kappa,

$$\kappa=\frac{p_o-p_e}{1-p_e},$$

compares observed annotator agreement $p_o$ with chance agreement $p_e$; two labellers agreeing $84\%$ of the time where chance alone predicts $52\%$ give $\kappa=(0.84-0.52)/0.48\approx0.67$, respectable but a warning that roughly a third of the apparent signal beyond chance is still contested. Training or evaluating against labels below $\kappa\approx0.6$ mostly fits annotator idiosyncrasy.

### Weighting a legal-drafting assistant's ratings

Consider a hypothetical drafting tool with $50{,}000$ sessions a month. Power users are $20\%$ of traffic, rate $12\%$ of sessions, and average $4.4$ stars; occasional users are $80\%$ of traffic, rate $1.5\%$ of sessions, and average $3.6$. Responses number $1{,}200$ and $600$ respectively, so the naive mean is $(1200\times4.4+600\times3.6)/1800\approx4.13$, while the traffic-weighted truth is $0.2\times4.4+0.8\times3.6=3.76$. The dashboard overstates satisfaction by $0.37$ stars and, worse, steers fixes toward the already-happy segment. Sensitivity check: if a prompt change lifts occasional users to $3.9$ but leaves power users flat, the true mean rises to $4.00$, a $0.24$ gain, yet the naive mean moves only to about $4.23$, a $0.10$ gain — real progress for the majority looks like a rounding error. Conversely, if power-user rating propensity doubles after an in-app nudge, the naive mean climbs with zero quality change, which is why capture-rate changes must be versioned alongside the metric.

### How curation loops poison themselves

Feedback can be gamed: coordinated down-rating, competitors seeding corrections, or users teaching the system their preferred falsehoods all enter the pipeline wearing the costume of ground truth. Near-duplicates inflate a single failure into an apparent epidemic unless clustering precedes counting. Promoting feedback cases into both training data and the eval set manufactures improvement, because the system is then tested on its homework. Consent and privacy cut across everything: an edit diff may contain client names, figures or privileged text, and scrubbing that misses one identifier in ten thousand is a breach at scale. There is also a subtler feedback effect — as the product improves for vocal segments, silent segments churn, their absence further skews the sample, and the loop congratulates itself on a shrinking, happier population.

### Curation thresholds to enforce

- If a segment's response propensity differs from the average by more than $3\times$, then report propensity-weighted metrics alongside raw ones and decide on the weighted figure.
- If inter-annotator $\kappa$ on a labelling batch falls below $0.6$, then pause promotion of that batch and fix guidelines or examples before labelling more.
- If a failure cluster exceeds $5\%$ of triaged feedback for two consecutive weeks, then it gets a named owner and either a fix or an explicit won't-fix rationale.
- If a case enters training or few-shot material, then it is permanently excluded from eval sets, with provenance recorded at trace level.
- If triage backlog exceeds two weeks of incoming feedback, then stop adding capture surfaces; collecting signals nobody reads teaches users to stop sending them.

### Sources

- [Ouyang et al., Training language models to follow instructions with human feedback](https://arxiv.org/abs/2203.02155)
- [Gebru et al., Datasheets for Datasets](https://arxiv.org/abs/1803.09010)

## Cheat sheet
- Capture edits, outcomes, reason-coded ratings; join to traces.
- Cluster and label root causes before fixing.
- Failures → eval cases first; training data curated separately.
- Correct for feedback bias; scrub PII; mind consent.
- Prove value by shrinking failure-class rates.
