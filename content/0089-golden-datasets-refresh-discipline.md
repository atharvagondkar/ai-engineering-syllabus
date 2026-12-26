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

## Cheat sheet

- Refresh = add (new usage/failures) + retire (obsolete) + relabel (policy/facts), all versioned.
- Frozen core for trends; living set for coverage; annotate re-baselines.
- Triggers: monthly intake, quarterly audit, plus incidents/launches/policy changes.
- Keep random representative intake, not failures only.
- Retire non-discriminating and obsolete cases; they inflate and mislead.
- Dataset health metrics: coverage, label age, strata balance, online correlation.
