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

## Deep dive — derivations, edge cases and decision rules

Feedback becomes training signal through preference pairs, and the mathematics shows both the power and the bias. Direct Preference Optimisation fits a policy $\pi_\theta$ against a reference $\pi_{\text{ref}}$ using pairs $(x,y_w,y_l)$ where $y_w$ was preferred:

$$\mathcal{L}_{\text{DPO}}=-\mathbb{E}\left[\ln \sigma\left(\beta\ln\frac{\pi_\theta(y_w\mid x)}{\pi_{\text{ref}}(y_w\mid x)}-\beta\ln\frac{\pi_\theta(y_l\mid x)}{\pi_{\text{ref}}(y_l\mid x)}\right)\right].$$

The loss increases the implicit reward margin between chosen and rejected responses, with $\beta$ controlling how far the policy may drift from the reference. What the derivation assumes is that $y_w$ is genuinely better; production feedback only guarantees $y_w$ was *selected* — accepted, unedited, or thumbed-up — under a particular interface, by a self-selected user, possibly because it was longer, more confident, or more agreeable. Selection bias enters formally: feedback observes outcomes conditional on the user bothering to react, so naive training optimises $P(\text{approve}\mid x,y,\text{reacted})$ rather than quality, and vocal segments dominate the gradient in proportion to their reaction rate, not their population share. Edit pairs are richer — the user's edited draft $y'$ against the model's $y$ is a near-ideal preference pair — but edits mix error correction with personal style, and training on style edits teaches the model one segment's voice as universal truth.

**Hypothetical sensitivity analysis.** A copilot shows 1 million drafts monthly: 25% accepted unchanged, 50% edited, 25% discarded; thumbs feedback arrives on only 2% of drafts, 70% positive. Treating accepts as chosen and discards as rejected yields 500,000 pairs, but acceptance is confounded by task difficulty — easy drafts are accepted regardless of model quality — so pairs must be matched within intent and difficulty strata or the model learns "be the kind of answer easy tasks get." Suppose a coordinated or merely enthusiastic segment comprising 3% of users generates 30% of thumbs-downs targeting a policy-compliant refusal style; unfiltered preference training on thumbs data would erode that refusal behaviour, which is why policy-gated behaviours must be excluded from feedback training entirely, not merely downweighted. Volume sensitivity cuts the other way for eval routing: if the top failure cluster is 8% of edited drafts, 60 curated cases from it give a regression set where a fix moving cluster pass rate from 70% to 88% is detectable, whereas the same 60 cases spread across all feedback would measure nothing precisely.

Edge cases: implicit signals invert under interface changes — moving the regenerate button changes rephrase rates without any quality change, breaking trend comparability; version feedback definitions with UI releases. Silence is ambiguous between satisfaction and surrender, and abandonment after a wrong answer looks identical to abandonment after a sufficient one in shallow logs; joining to downstream outcomes (task completed elsewhere, repeat contact) disambiguates. Feedback text and edits contain PII and occasionally credentials; they inherit production-data governance before entering any training set. Delayed feedback — a correction arriving days later — must join to the trace and version that produced the output, not the current one. Feedback loops also create feedback *effects*: showing users a model tuned to past approvers narrows the distribution of future reactions, a narrowing that looks like rising satisfaction while coverage of minority needs decays.

Decision rules: route cheapest-first — eval case, then prompt/retrieval/content fix, then training — and require evidence that cheaper routes plateaued before preference training; stratify and cap per-user and per-segment contribution to any training set, exclude policy-gated behaviour, and hold out feedback from a random traffic sample as an untouched audit stream; validate every feedback-trained candidate on offline evals including slices with low feedback propensity, and ship through canary gates watching the silent segments, not only the vocal ones; measure loop health by median signal-to-verified-fix time and share of top clusters addressed per cycle, since feedback volume alone measures interface placement, not learning.

### Sources

- Ouyang et al., *Training Language Models to Follow Instructions with Human Feedback* — https://arxiv.org/abs/2203.02155
- Rafailov et al., *Direct Preference Optimization: Your Language Model is Secretly a Reward Model* — https://arxiv.org/abs/2305.18290

## Cheat sheet

- Capture explicit (thumbs, reasons, corrections) + implicit (accept, edit, override, rephrase, escalate).
- Join every signal to its trace; unjoined feedback is unactionable.
- Route cheapest-first: eval case → prompt/content fix → training data.
- Curate against bias, poisoning, PII; sample silent traffic too.
- Verify every feedback-driven change on evals and online guardrails.
- Loop health = cycle time and cluster coverage, not feedback volume.
