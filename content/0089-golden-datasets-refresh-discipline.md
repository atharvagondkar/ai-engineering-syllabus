---
title: Golden datasets: refresh discipline
group: TRACK B — AI foundations, LLMs, RAG, agents & evals
order: 89
---
# Golden datasets: refresh discipline

> B7. Evals, quality and observability [P0/L2–L3 — highest leverage]

## Definition

Refresh discipline is the ongoing process of keeping a golden dataset representative and truthful: adding cases for new features, users, and failure modes; retiring cases whose expected behaviour is obsolete; updating labels when policy or facts change; and versioning every change so scores remain interpretable. A golden dataset is a living instrument, not a monument — without refresh, it gradually certifies a product that no longer exists, for users who no longer behave that way.

## Intuition

Products drift: new features launch, policies change, users discover new uses, attackers find new phrasings, and the model itself changes what "typical output" means. Each drift quietly invalidates some cases — the expected answer cites last year's refund policy, the edge case is now the main flow, the adversarial case was patched two models ago. Refresh is the maintenance that keeps the measuring instrument calibrated; skip it and rising scores may mean only that the exam got easier.

## How it works / Formal theory

Run refresh as a cadence with triggers. Scheduled: monthly intake of production-sampled cases, quarterly review of strata balance and label accuracy. Event-driven: every incident, major launch, policy change, or model swap adds cases and re-checks affected labels. Each case carries provenance and a review-by date; cases past it are revalidated or retired.

```text
dataset v(n+1) = v(n) + new production/failure cases
               - retired (obsolete expected behaviour, duplicates, leaked PII)
               ± relabelled (policy/fact changes, rubric clarifications)
report scores on: frozen core (trend) + current full set (coverage) — never silently mix
```

The frozen-core pattern resolves the tension between comparability and coverage. Keep a stable subset unchanged for trend lines across releases, while the full living set grows around it. When the core itself must change — rubric redefined, policy rewritten — re-baseline explicitly: score the old system on the new set if possible, annotate the break, and never present pre/post numbers as a continuous trend.

Retirement criteria matter as much as additions. Retire cases that are duplicates, that every candidate passes trivially and which no longer discriminate (keep a few as sanity checks), whose labels are disputed beyond adjudication, or whose expected behaviour the product intentionally changed. Additions should target observed gaps: failure clusters from production, under-represented segments, new languages, new attack patterns. Track set composition over time — strata proportions, segment coverage, label age — as health metrics of the instrument itself.

## Diagram

```text
+----------------------------------+
| Golden set vN                    |
+----------------------------------+
                  |
                  v
+----------------------------------+
| Add production/failure cases     |
+----------------------------------+
                  |
                  v
+----------------------------------+
| Retire obsolete, relabel changed |
+----------------------------------+
                  |
                  v
+----------------------------------+
| Frozen core for trend            |
+----------------------------------+
                  |
                  v
+----------------------------------+
| vN+1                             |
+----------------------------------+
                  |
                <-- repeat until stop condition / budget
```

## Worked example

Hypothetical: a travel assistant's golden set, built at launch, still shows 94% after a year while complaints rise. Audit finds: 18% of cases reference a discontinued fare class, no cases cover the new group-booking feature (now 25% of traffic), adversarial cases predate a known injection pattern seen in production, and labels encode an old cancellation policy. Refresh adds 150 production cases including group bookings, retires 70 obsolete, relabels 40 policy cases, and freezes a 200-case core for trends. Hypothetical re-score on the refreshed set: 86% overall, group-booking 78% — lower numbers, truer picture, and a fix list the old set could never have produced.

## Comparisons & trade-offs

| Approach | Trend comparability | Coverage of current product | Risk |
|---|---|---|---|
| Never change the set | Perfect | Decays steadily | Certifying a vanished product |
| Replace wholesale each quarter | None | High | Scores incomparable; regressions hidden |
| Frozen core + living set | Good on core | High on full set | Two numbers to explain |
| Continuous intake, versioned snapshots | Good via snapshots | High | Pipeline and labelling cost |
| Incident-only additions | Medium | Skewed to failures | Set drifts pessimistic, unrepresentative |

## Failure modes & traps

- Silent label changes: editing expected answers without versioning, so a score jump is actually an exam change. Every edit bumps the version with a changelog.
- Addition without retirement: the set bloats, run cost grows, obsolete cases punish correct new behaviour — the model fails for following current policy.
- Refreshing only from failures: the set becomes a museum of past bugs and stops estimating everyday quality. Keep random representative intake.
- Discriminative decay: cases everyone passes stay forever, inflating scores and wasting run budget. Retire or demote to sanity checks.
- Refresh as score management: quietly dropping hard cases before a launch review. Changes need review and rationale independent of the launch decision.
- Forgetting deletion obligations: retired-for-privacy cases lingering in old snapshots. Deletion propagates to all versions.

## Interview follow-ups

**Q1. Why do golden datasets decay?** Product, policy, users, attacks, and models all change; expected behaviours expire and new usage goes unrepresented, so scores drift from reality.

**Q2. How do you keep trends comparable while refreshing?** Frozen core subset for trend, living full set for coverage, versioned snapshots, and explicit re-baselining with annotated breaks when definitions change.

**Q3. What triggers a refresh besides schedule?** Incidents, launches, policy changes, model swaps, new segments or languages, and observed divergence between offline scores and online metrics.

**Q4. When do you retire a case?** Obsolete expected behaviour, duplicates, non-discriminating trivial passes, unresolvable label disputes, or privacy deletion.

**Q5. How do you know the set itself is healthy?** Composition metrics: strata balance, segment coverage, label age, per-case pass-rate distribution, and correlation with online outcomes.

## Deep dive — derivations, edge cases and decision rules

### Staleness as a measurable quantity

A golden set's validity decays through three channels: input drift (users ask different things), label drift (policy or facts change what counts as correct), and discrimination decay (cases every candidate now passes stop separating versions). Each is measurable. Input drift can be tracked by comparing the set's segment mix against current traffic, for example with population stability index over segment shares, $\text{PSI}=\sum_h (a_h-b_h)\ln(a_h/b_h)$ for set share $a_h$ versus traffic share $b_h$. Label staleness is the fraction of cases whose expected behaviour references superseded policy, prices, or product behaviour, estimable by auditing a sample against current sources. Discrimination decay shows up as a rising share of cases with pass rates pinned near 100% across versions; those cases still guard against catastrophic regression but contribute almost no information about improvements, since a Bernoulli outcome near $p=1$ has variance $p(1-p)$ near zero.

The frozen-core-plus-living-set design separates the two estimands: trend on the core, coverage on the full set. When the core must change, a bridging study — scoring the same system versions on old and new cores — estimates the instrument shift so the trend break is quantified rather than hidden.

$$
\text{PSI}=\sum_h (a_h-b_h)\ln\frac{a_h}{b_h},\qquad \mathrm{Var}(\text{case outcome})=p(1-p)
$$

### Second worked example (hypothetical sensitivity analysis)

Hypothetical: a set of 800 cases turns over through monthly intake of 60 production cases and retirement of 40 obsolete ones. After six months, roughly $800-6\cdot40=560$ original cases remain if retirements hit originals, so 30% of the instrument is new — scores across that span mix system change with instrument change unless a frozen core anchors the trend. Suppose the 250-case frozen core shows 88% to 90% across two releases while the full living set shows 86% to 91%; the extra three points are composition, likely easier new cases or retired hard ones, and reporting only the full-set figure overstates progress. Sensitivity to label drift is sharper: if 12% of cases encode an old refund policy and the system now answers per new policy, those cases fail systematically, depressing the score by up to 12 points on affected segments and potentially blocking a correct launch. Auditing 100 sampled cases and finding 9 stale labels estimates staleness near 9% with a standard error around 2.9 points — enough to trigger a relabelling pass before the next gate. The arithmetic argues for budgeting refresh as a fixed fraction of eval effort, not as cleanup when time permits.

### Edge cases and failure analysis

Refresh itself introduces failure modes. Adding only cases from recent incidents skews the set toward yesterday's failures and away from representative traffic, so intake quotas per stratum should survive incident enthusiasm. Retiring every case the system now passes removes regression protection precisely where a model swap could re-break behaviour; keep a deliberate residue of solved cases as canaries. Relabelling under a clarified rubric without re-baselining creates phantom improvements or regressions in trend lines. Version sprawl is an operational edge: if teams score against different snapshots, results stop being comparable and arguments multiply, so snapshot identifiers belong in every reported number. Privacy obligations also refresh — cases sourced from production may need deletion or re-redaction as retention expires, and a frozen core does not exempt anyone from that. Finally, adversarial strata need faster rotation than representative ones because attack patterns evolve and patched cases saturate, so a single refresh cadence for the whole set under-serves its most volatile part.

### Decision rules and thresholds

Run scheduled intake and review with event triggers: incidents, launches, policy changes, and model swaps each add cases and revalidate affected labels within a set window. Track instrument-health metrics — segment-mix PSI against traffic, audited stale-label rate, saturated-case share, median label age — with thresholds that force action, such as PSI above 0.1 prompting rebalancing or stale labels above 5% prompting relabelling before gating. Report frozen-core trend and full-set coverage side by side, annotate breaks, and bridge with overlapping scoring when the core changes. Cap the share of any single incident or template in intake, dedupe against existing cases, and give every case a review-by date with an owner. Treat a rising score on an unrefreshed set as a hypothesis about the instrument, not evidence about the product.

### Sources

- Gebru et al., [Datasheets for Datasets](https://arxiv.org/abs/1803.09010) — maintenance, versioning and retirement documentation for datasets.
- NIST, [AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework) — measure and manage functions applied to ongoing monitoring.

## Cheat sheet

- Refresh = add (new usage/failures) + retire (obsolete) + relabel (policy/facts), all versioned.
- Frozen core for trends; living set for coverage; annotate re-baselines.
- Triggers: monthly intake, quarterly audit, plus incidents/launches/policy changes.
- Keep random representative intake, not failures only.
- Retire non-discriminating and obsolete cases; they inflate and mislead.
- Dataset health metrics: coverage, label age, strata balance, online correlation.
