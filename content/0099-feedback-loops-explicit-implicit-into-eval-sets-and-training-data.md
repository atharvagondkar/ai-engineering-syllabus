---
title: Feedback loops (explicit/implicit) into eval sets and training data
group: TRACK B — AI foundations, LLMs, RAG, agents & evals
order: 99
---
# Feedback loops (explicit/implicit) into eval sets and training data

> B7. Evals, quality and observability [P0/L2–L3 — highest leverage]

## Definition

A feedback loop is the pipeline that converts user reactions in production into improved system behaviour: explicit feedback (thumbs up/down, ratings, corrections, free-text complaints) and implicit feedback (accepting, editing, overriding, rephrasing, abandoning, escalating) are captured, curated, and routed into eval sets, prompt/retrieval fixes, and — where appropriate — fine-tuning or preference training data. The loop, not any single signal, is the asset: it determines whether the system compounds learning from usage or repeats its mistakes at scale.

## Intuition

Every user interaction is a tiny labelled experiment, but the labels are messy: silence may mean satisfaction or surrender; an edit may fix an error or just personalise style; a thumbs-down may target the policy, not the answer. Building the loop means designing capture that disambiguates cheaply, curation that filters noise and abuse, and routing that sends each signal to the cheapest effective fix — most feedback should become eval cases and product fixes long before it becomes training data.

## How it works / Formal theory

Capture design: place explicit feedback where cost is low and context is fresh (per-answer thumbs with optional reason chips), and instrument implicit signals everywhere (accept/edit/override/escalate/rephrase/abandon with timestamps). Join feedback to the full trace — prompt, retrieved context, model version — or it cannot be diagnosed.

Curation: deduplicate, cluster by failure taxonomy, estimate severity and frequency, strip PII, and detect manipulation (coordinated feedback, competitor poisoning, users training the system toward their preference against policy). Human review samples validate that signal interpretation is right — for example, that edits really indicate errors in this product.

```text
signal -> join trace -> classify (taxonomy, severity, segment)
       -> route: eval case | prompt/retrieval fix | content fix | training candidate | ignore (noise/abuse)
       -> verify fix on eval set -> ship via rollout gates -> watch signal move
loop health: time from signal to verified fix; % of top clusters addressed per cycle
```

Routing economics: an eval case costs minutes and protects forever; a prompt fix costs hours; fine-tuning costs days plus regression risk. Preference training (DPO-style) from accept/edit/reject pairs is powerful but inherits feedback biases — users prefer confident, agreeable, verbose answers — so training data needs filtering, balancing, and offline eval gates before deployment. Feedback loops can also entrench inequity: vocal segments get fixes, silent segments keep failing; stratified sampling of non-feedback traffic counters this.

## Diagram

```text
+---------------------------------+
| User feedback signal            |
+---------------------------------+
                 |
                 v
+---------------------------------+
| Join to trace                   |
+---------------------------------+
                 |
                 v
+---------------------------------+
| Classify failure                |
+---------------------------------+
                 |
                 v
+---------------------------------+
| Eval case / fix / training data |
+---------------------------------+
                 |
                 v
+---------------------------------+
| Verify improvement live         |
+---------------------------------+
                 |
               <-- repeat until stop condition / budget
```

## Worked example

Hypothetical: a drafting copilot collects edits as implicit feedback. Clustering 20,000 edited drafts shows the largest cluster is tone corrections in customer-apology emails — users systematically soften the model's phrasing. Route: 60 edited pairs become eval cases with a tone rubric; a prompt change with two exemplars is tested offline (tone pass 71% → 88% hypothetical), shipped via canary, and edit distance on apology drafts falls 34% online. Only after prompt fixes plateau does the team consider preference training on curated edit pairs, gated by the same eval set. The loop turned silent user labour into a measured improvement without a training run.

## Comparisons & trade-offs

| Signal | Volume | Clarity | Bias / risk |
|---|---|---|---|
| Thumbs / ratings | Low | Medium | Extreme responders, sparse |
| Free-text feedback | Low | High | Vocal minority, PII in text |
| Accept / override | High | Medium | UI placement, defaults, blandness |
| Edits (diff) | High | High for drafting | Style personalisation vs error correction |
| Rephrase / abandon | High | Medium | Ambiguous cause |
| Escalation | Medium | High | Escape-hatch design confounds |
| Corrections (explicit fix) | Low | Highest | Rare; needs easy UX |

## Failure modes & traps

- Feedback without trace join: knowing users are unhappy, never why. Join every signal to prompt, context, and version.
- Training directly on raw feedback: poisoning, bias toward agreeable verbosity, and policy erosion. Curate, balance, gate with evals.
- Vocal-minority optimisation: fixes follow complainers while silent segments fail unmeasured. Sample non-feedback traffic for audit.
- Loop with no verification: changes shipped because feedback suggested them, never checked on eval sets or online guardrails.
- Feedback UX that taxes users: mandatory surveys destroying response quality and goodwill. One-tap first, detail optional.
- Privacy leakage: free-text feedback and edits containing PII flowing into training sets. Redact and govern like production data.

## Interview follow-ups

**Q1. Explicit versus implicit feedback — which matters more?** Implicit for volume and behavioural honesty, explicit for clarity of intent; design capture for both and join to traces.

**Q2. How does feedback become an eval case?** Cluster by taxonomy, sample representative failures, label expected behaviour, add to golden/regression sets with provenance, verify fixes against them.

**Q3. When should feedback become training data?** After cheaper fixes plateau, with curation against bias/poisoning, balanced segments, and offline eval gates — preference pairs from edits/accepts are the usual candidate.

**Q4. How do you guard against feedback poisoning?** Anomaly detection on volume/source, human review samples, policy gates that feedback cannot override, and never training on unfiltered streams.

**Q5. How do you measure loop health?** Signal-to-fix cycle time, coverage of top failure clusters, eval-set growth from production, and whether targeted online signals actually move after fixes.

## Cheat sheet

- Capture explicit (thumbs, reasons, corrections) + implicit (accept, edit, override, rephrase, escalate).
- Join every signal to its trace; unjoined feedback is unactionable.
- Route cheapest-first: eval case → prompt/content fix → training data.
- Curate against bias, poisoning, PII; sample silent traffic too.
- Verify every feedback-driven change on evals and online guardrails.
- Loop health = cycle time and cluster coverage, not feedback volume.
