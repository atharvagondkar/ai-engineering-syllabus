---
title: Citation grounding and claim-level verification
group: Latest — Dec 2026 update
order: 354
---
# Citation grounding and claim-level verification

## Definition

Citation grounding is the discipline of tying every factual claim in a generated answer to a specific retrieved source span, and claim-level verification is the automated checking that each cited span actually supports its claim. The pipeline decomposes an answer into atomic claims, maps each claim to citation(s), and scores entailment — supported, partially supported, unsupported, or contradicted — using NLI models, LLM judges, or both. Unsupported claims are removed, rewritten, flagged, or cause abstention, depending on product risk. The goal is not decorative footnotes; it is making hallucination detectable per claim before the user sees the answer.

## Intuition

A paragraph-level citation ("Sources: [1][2]") lets a fluent answer smuggle in invented details between true ones. Claim-level grounding forces the unit of accountability down to the sentence or fact: this number, from this span, or it does not ship. It also changes generation behaviour — models instructed to cite per claim, with verification downstream, hallucinate less than models asked to append sources at the end. For regulated domains, the verification log itself becomes audit evidence.

## How it works / Formal theory

Stages: (1) retrieval with stable chunk/span IDs; (2) generation constrained to cite span IDs inline per claim, ideally quoting or tightly paraphrasing; (3) claim extraction — split answer into atomic claims, each with its citations; (4) verification — entailment check of claim against cited span text (not the whole document), plus checks that cited IDs exist and were actually retrieved for this query; (5) repair policy — drop unsupported claims, regenerate with feedback, downgrade confidence language, or abstain if core claims fail.

Metrics:

```
citation precision = supported citations / total citations
citation recall    = claims with supporting citation / total factual claims
claim support rate = supported claims / total claims
unsupported-claim rate = the headline risk metric; track by claim type
```

Verification models have their own error rates, so calibrate: sample verified claims for human audit, measure verifier precision/recall, and set thresholds accordingly. Numeric claims deserve special handling — exact value/date/unit matching against the span, since NLI models are notoriously lax about numbers.

## Diagram

```text
+--------------------------------------------------------------------+
| Citation grounding and claim-level verification                    |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 1. Decompose answers into atomic claims                            |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 2. Metrics: citation precision/recall, claim support rate,         |
| unsupported-claim rate                                             |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 3. Deterministic numeric/date checks alongside entailment models   |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 4. Repair policy by risk: drop, rewrite, flag, or abstain          |
+--------------------------------------------------------------------+
```


## Worked example (hypothetical)

Hypothetical: benefits assistant answers "You get 26 weeks of parental leave [S3], paid at 80% of salary [S3], and must apply 4 weeks in advance [S7]." Claim extraction yields three claims. Verification: claim 1 supported by S3 ("26 weeks"); claim 2 contradicted — S3 says 70% after week 12, so 80% flat is wrong; claim 3 unsupported — S7 discusses application forms but no 4-week rule. Repair: regenerate constrained to verified facts, producing "26 weeks [S3]; 80% for the first 12 weeks, then 70% [S3]" and dropping the deadline claim or flagging it as unverified. Without claim-level checks, the answer looked perfectly cited while containing two errors in three claims.

A practical refinement is tiered verification by claim risk. Not every sentence needs the same scrutiny: dates, amounts, eligibility conditions, medical or legal assertions and anything a user might act on irreversibly get strict verification with deterministic checks, while connective or summarising sentences get lighter treatment. This keeps latency and judge cost proportional to harm. It also helps to verify during generation rather than only after it: constrained decoding or structured output that forces claim–citation pairs makes extraction trivial and prevents the common failure where citations are retrofitted onto a finished paragraph. Finally, track verification outcomes as telemetry — unsupported-claim rate by intent, source collection and model version — because a rising rate is often the earliest signal of retrieval decay, a stale index, or a provider model change, arriving before user complaints do.

## Comparisons & trade-offs

| Approach | Granularity | Catches smuggled claims | Latency/cost | Audit value |
|---|---|---|---|---|
| Sources list at end | Answer | No | Minimal | Low |
| Inline citations, unverified | Claim (asserted) | No — citations may lie | Low | Medium |
| Claim extraction + entailment verification | Claim (checked) | Yes, within verifier accuracy | +1 model pass | High |
| Quote-then-answer (extractive) | Span | Mostly — synthesis limited | Moderate | High |

## Failure modes & traps

- **Citation hallucination:** invented IDs or real IDs attached to claims they do not support. Existence checks are trivial; support checks are the real work.
- **Verifier blind spots:** numbers, dates, negations and comparatives ("higher than") slip past NLI/judge models; add deterministic checks for numeric claims.
- **Claim extraction misses:** compound sentences hide multiple claims; if extraction under-splits, verification under-checks. Audit extraction recall on sampled answers.
- **Over-abstention:** strict thresholds drop true claims whose spans paraphrase heavily, making answers uselessly hedged. Tune per risk tier; not every claim needs the same bar.
- **Retrieval-set contamination:** verifying against spans the model never saw (or that the user cannot access) breaks the accountability chain and possibly ACLs.

## Interview follow-ups

**Q: How do you make the generator cite properly?** A: Provide span IDs in context, instruct per-claim inline citation with short quotes, use structured output where feasible, and feed verification failures back as regeneration constraints. Measure citation precision/recall, not vibes.

**Q: NLI model or LLM judge for verification?** A: NLI is cheap and consistent for entailment; LLM judges handle paraphrase and multi-span synthesis better but cost more and drift. Common pattern: NLI/deterministic checks first, judge for borderline, human audit sampling over both.

**Q: What do you do with an unsupported core claim?** A: Depends on stakes: remove and answer partially with disclosure for low risk; abstain/escalate for regulated or safety-critical. Never silently keep it because the answer reads better.

**Q: How do you report quality?** A: Unsupported-claim rate per answer and per claim type, citation precision/recall, abstention rate, and verifier accuracy against human labels — trended per release.

## Cheat sheet

- Decompose answers into atomic claims; verify each against its cited span.
- Metrics: citation precision/recall, claim support rate, unsupported-claim rate.
- Deterministic numeric/date checks alongside entailment models.
- Repair policy by risk: drop, rewrite, flag, or abstain.
- Calibrate the verifier itself against human audits.
