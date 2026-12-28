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

## Deep dive — derivations, edge cases and decision rules

A field learning becomes a roadmap item when its leverage exceeds its build cost, and leverage can be estimated rather than asserted. Multiply the number of accounts affected $A$ by the recurring cost per account $C$, in engineer-weeks per deployment or per quarter, by a confidence factor reflecting how well-evidenced the pattern is, then divide by the platform build cost $B$. Scores above one mean the platform investment pays for itself in avoided field work alone, before counting customer value. Frequency evidence also updates beliefs: if a workaround appears in three of the last four comparable deployments, a simple Bayesian intuition says the next deployment probably needs it too, whereas one appearance in ten deployments is an anecdote until corroborated. Attaching labelled failure cases converts the memo from opinion into training and evaluation data, which is often where the compounding value sits.

$$\text{Leverage}=\frac{A \times C \times \text{confidence}}{B}$$

The confidence factor deserves honesty: direct observation across independent customers deserves $0.8$ or more, while a single customer's idiosyncratic process, however loudly reported, deserves $0.3$ until a second account confirms it.

**Second hypothetical.** Imagine, hypothetically, FDEs at five retail deployments each building a workaround for returns-reason classification, because the model confuses damaged-in-transit with customer-changed-mind and the distinction drives carrier chargebacks. Each workaround costs about $1.5$ engineer-weeks to build and tune per deployment, and eight further retail accounts are in the pipeline. With confidence $0.8$ from five independent sightings, expected avoided work is $8\times1.5\times0.8=9.6$ engineer-weeks. Sensitivity check: if the platform fix costs six engineer-weeks, leverage is $9.6/6=1.6$ and the roadmap case is strong; if only two pipeline accounts materialise, avoided work falls to $2.4$ weeks and the same fix is a poor investment unless the labelled cases also improve the base model for other sectors. The memo should therefore state pipeline assumptions explicitly, because the decision flips on them.

Edge cases corrupt field signals in familiar ways. The loudest customer is rarely the most representative, and enterprise accounts with the most FDE attention generate the most memos, biasing the roadmap toward their segment. Survivorship bias hides the deployments that churned quietly, whose learnings never get filed. Confidential customer data cannot travel into a general memo, so failure examples must be sanitised or synthesised without losing the pattern that matters. Workarounds sometimes encode a customer's broken upstream process, and productising them enshrines that brokenness for everyone. Model improvements can also obsolete a requested feature between memo and release, making periodic revalidation worthwhile.

Use thresholds to route learnings. If the same workaround appears at three or more independent accounts, then file a quantified memo with leverage arithmetic and attached eval cases, whether or not anyone asked. If leverage exceeds roughly $1.5$, then argue for roadmap placement in the next planning cycle; between $0.7$ and $1.5$, package it as a reusable asset instead. If a single account's need is deep but unrepresentative, then build it as a priced bespoke extension rather than bending the platform. If the learning concerns model behaviour, then deliver labelled failure cases to the research or model team, not just prose. If a memo's pipeline assumptions change materially, then update the leverage score rather than letting a stale number keep winning arguments.

Close the loop with the FDEs who filed the learning. Telling the field what was built, what was rejected and why keeps memos coming; silence teaches engineers that field reporting is a tax with no return, and the next workaround stays local and invisible. A short note linking the shipped feature to the originating deployments, with the leverage arithmetic that justified it, also calibrates future memos toward evidence rather than volume.

### Sources

- [Palantir — Integrated platforms: AIP, Foundry, and Apollo](https://www.palantir.com/docs/foundry/architecture-center/platforms)
- [Anthropic — Effective context engineering for AI agents](https://www.anthropic.com/research/effective-context-engineering-for-ai-agents)

## Cheat sheet

- Memo format: pattern, accounts affected, workaround cost, evidence, proposal, leverage.
- Registry: third occurrence of a workaround triggers platform discussion.
- Platform if pattern repeats and cost recurs; configure/decline otherwise.
- Model feedback = labelled failure cases and evals, not adjectives.
- Weekly triage, monthly roadmap input, closed loop to FDEs/customers.
- Incentivise contribution; anonymise customer-confidential detail.

A final discipline is credit and visibility: when a field learning ships, name the deployments and customers (with permission) that surfaced it, in release notes and internal reviews. That recognition is not vanity; it is the incentive engine that keeps busy FDEs filing memos, and it gives sponsors evidence that their deployment improves the platform they bought into, strengthening renewal conversations.
