---
title: Field learnings into product/model roadmap
group: Latest — Dec 2026 update
order: 451
---
# Field learnings into product/model roadmap

> L20. Forward Deployed Engineering (FDE) syllabus (2026)

## Definition

Field learnings into product/model roadmap is the feedback system by which FDE deployment experience changes what the vendor builds: repeated customer patterns become platform features, integration connectors, eval suites, or model improvements, while one-off needs stay configuration or are declined. It includes structured field-feedback memos, pattern tracking across accounts, bespoke-versus-platform decision criteria, and direct collaboration with product and research teams on capabilities and failure modes observed in production.

## Intuition

FDEs see the future of the product before anyone else: the integration every customer needs, the failure mode evals missed, the workflow that actually matters. Without a feedback system, those insights die in engagement notes and every deployment re-solves the same problems. With one, each customer deployment makes the product better for the next — the compounding advantage that justifies the FDE model's cost.

## How it works / Formal theory

Capture learnings in a standard memo format: customer context (anonymised where needed), workflow and pain, what was built as workaround, evidence (frequency across accounts, impact metrics, failure examples), and proposal (feature, connector, eval, model feedback, documentation). Track patterns in a shared registry so the third occurrence of a workaround triggers a platform discussion automatically. Decision criteria for bespoke versus platform: how many customers share the need, strategic value, build/maintain cost, whether configuration or extension points suffice, and roadmap fit. Model feedback needs concrete artefacts: failing examples with expected behaviour, eval cases, and severity — research teams act on reproducible cases, not adjectives.

```text
field-feedback memo:
  pattern observed + accounts affected (count, segments)
  workaround built + its maintenance cost per deployment
  evidence: metrics, failure examples, eval cases attached
  proposal: platform feature / connector / eval / model fix / docs
  expected leverage: deployments saved x time, or quality delta
bespoke vs platform test:
  platform if: >=3 accounts share need OR strategic segment blocker
               AND workaround cost recurs per deployment
  configure if: extension point covers it; decline if: single-account,
               roadmap-conflicting, or unsafe
```

Cadence matters: weekly FDE-product sync for pattern triage, monthly roadmap input with quantified leverage, and closed-loop communication back to FDEs and customers when learnings ship. FDEs also validate product changes in the field: beta features deployed with friendly customers, eval results reported back. Incentives must reward contribution — asset reuse and roadmap impact counted in FDE reviews — or delivery pressure crowds feedback out.

## Diagram

```text
+--------------------------------------------------------------------+
| Field learnings into product/model roadmap                         |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 1. Memo format: pattern, accounts affected, workaround cost,       |
| evidence, proposal, leverage                                       |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 2. Registry: third occurrence of a workaround triggers platform    |
| discussion                                                         |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 3. Platform if pattern repeats and cost recurs                     |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 4. Model feedback = labelled failure cases and evals, not          |
| adjectives                                                         |
+--------------------------------------------------------------------+
```


## Worked example

Hypothetical: across three insurance deployments, FDEs each build a workaround for scanned-document extraction failures: confidence gating plus human-review queue routing. The third FDE files a field memo quantifying it: workaround costs about 2.5 weeks per deployment, affects all document-heavy segments, and failure examples show systematic errors on low-quality scans. Product decision: build extraction-confidence routing as a platform feature with a review-queue integration; research receives 400 labelled failure cases, improving the extraction model's scan robustness in the next release. Deployment time for the next four insurance customers drops by roughly two weeks each, and the workaround code is retired. In this hypothetical, the memo's quantified leverage — accounts affected, recurring cost, attached eval cases — is what moved it from anecdote to roadmap.

## Comparisons & trade-offs

| Feedback channel | Strength | Weakness | Use for |
|---|---|---|---|
| Field memo + registry | Quantified, trackable patterns | Writing discipline needed | Platform/feature proposals |
| FDE-product sync | Fast triage, context | Meeting cost | Weekly pattern review |
| Eval cases to research | Reproducible model feedback | Curation effort | Model failure modes |
| Beta deployments | Real validation | Customer coordination | Pre-release features |
| Anecdotes in chat | Zero friction | Untrackable, unpersuasive | Early signal only |

## Failure modes & traps

- **Learnings stay in engagement notes**: patterns never aggregate; workarounds rebuilt forever.
- **Anecdote without evidence**: product cannot prioritise; attach metrics and failure cases.
- **Everything becomes platform**: roadmap bloated with single-customer features; apply decision criteria.
- **No closed loop**: FDEs stop contributing when feedback vanishes silently.
- **Customer-confidential leakage**: memos must anonymise and respect data agreements.
- **Delivery pressure crowds out feedback**: incentives must count roadmap impact and reuse.

## Interview follow-ups

**Q1. How do you turn field work into roadmap input?** Standard memos with pattern frequency, workaround cost, evidence and eval cases; registry tracking; weekly triage; quantified leverage for prioritisation.

**Q2. Bespoke or platform — decision criteria?** Accounts sharing the need, recurring workaround cost, strategic fit, configuration sufficiency; platform when pattern repeats, configure or decline otherwise.

**Q3. What does research need from the field?** Reproducible failure examples with expected behaviour, eval cases, severity and frequency — not general quality complaints.

**Q4. How do you keep feedback flowing under delivery pressure?** Lightweight memo format, registry automation, incentives counting reuse/roadmap impact, closed-loop reporting.

**Q5. Example of a field learning that changed the product?** Structure: pattern across accounts, workaround cost, evidence, proposal, shipped change, measured leverage.

## Cheat sheet

- Memo format: pattern, accounts affected, workaround cost, evidence, proposal, leverage.
- Registry: third occurrence of a workaround triggers platform discussion.
- Platform if pattern repeats and cost recurs; configure/decline otherwise.
- Model feedback = labelled failure cases and evals, not adjectives.
- Weekly triage, monthly roadmap input, closed loop to FDEs/customers.
- Incentivise contribution; anonymise customer-confidential detail.

A final discipline is credit and visibility: when a field learning ships, name the deployments and customers (with permission) that surfaced it, in release notes and internal reviews. That recognition is not vanity; it is the incentive engine that keeps busy FDEs filing memos, and it gives sponsors evidence that their deployment improves the platform they bought into, strengthening renewal conversations.
