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

## Deep dive — derivations, edge cases and decision rules

### Why claim-level precision multiplies against you

Citation quality is usually reported per claim, but users experience it per answer. If an answer contains $m$ independently checkable claims and each is correctly supported with probability $p$, the probability that the whole answer is clean is

$$
P(\text{no unsupported claim}) = p^{m}.
$$

At $p=0.95$ and $m=12$, that is $0.95^{12}\approx0.54$: nearly half of answers contain at least one unsupported statement even though the headline metric reads "95% grounded". Inverting the relation gives the per-claim bar for a target answer-level rate $T$: $p \ge T^{1/m}$. For $T=0.9$ and $m=12$, $p\ge0.9913$. This derivation has a practical consequence many teams miss — shortening answers, or splitting one long answer into separately cited sections, raises answer-level trustworthiness without improving the model at all, because $m$ shrinks. It also shows why verifier recall matters asymmetrically. A verifier that flags unsupported claims with recall $r$ leaves residual unsupported rate $(1-r)(1-p)$ per claim; going from $r=0.8$ to $r=0.9$ halves residual errors, whereas improving generator grounding from $p=0.95$ to $0.96$ cuts them by only a fifth. Budget accordingly: verification is often the cheaper lever.

The independence assumption is optimistic. Claims drawn from one misretrieved passage fail together, so real answer-level cleanliness is worse than $p^m$ when retrieval is the failure source, and better than $p^m$ when a single bad sentence generates several correlated claims that one fix removes. Measure both levels; report the gap as a diagnostic of correlated failure.

### A second quantified example (hypothetical)

Consider, hypothetically, a benefits assistant whose answers average 9 claims. Offline audit of 400 answers finds per-claim support precision of 0.93, citation correctness (the cited span actually entails the claim) of 0.88, and citation completeness (every claim has a citation) of 0.81. The binding constraint is completeness, not entailment: $1-0.81=19\%$ of claims are uncited, so even perfect entailment checking on cited claims leaves roughly $9\times0.19\approx1.7$ unverifiable claims per answer. Fixing completeness first — forcing a citation per sentence during generation — lifts completeness to 0.97 in this scenario, after which entailment becomes binding. Sensitivity check: if claim extraction itself misses 10% of claims (compound sentences split incorrectly), all three metrics are computed over a biased subset, typically the easier explicit claims, so true precision could be several points lower. Audit the extractor against human claim segmentation on 100 answers before trusting the dashboard; a 90% extractor recall caps every downstream number's credibility.

### Edge cases and failure modes

Negation and modality are classic entailment traps: "the drug is not approved for children" does not support "the drug is approved for adults" without further evidence, yet lexical overlap is high. Numeric claims fail by unit, date or population mismatch — correct number, wrong year. Citations can be correct but useless when the cited span is an entire page, forcing the user to hunt; span length belongs in the metric. Translated or paraphrased sources break string-matching verifiers. Finally, abstention gaming: a model that cites everything and asserts little scores beautifully while answering nothing, so grounding must be paired with answer usefulness or coverage.

### Decision rules

- If $p^m$ at your typical claim count $m$ falls below your answer-level trust target, then shorten answers or add verification before prompt-tweaking the generator.
- If citation completeness is below entailment precision, then fix generation-time citation forcing first; verifying a subset cannot certify the rest.
- If verifier recall on injected unsupported claims is under 85%, then do not present citations as a safety feature in regulated domains.
- If median cited-span length exceeds about 120 words, then require span-level localisation, because page-level citations do not let users check claims quickly.
- If numeric claims exceed roughly a quarter of claims, then add deterministic number-and-unit matching alongside entailment judging.

### Sources

- [Enabling Large Language Models to Generate Text with Citations (ALCE)](https://arxiv.org/abs/2305.14627)
- [RAGAS: Automated Evaluation of Retrieval Augmented Generation](https://arxiv.org/abs/2309.15217)

## Cheat sheet

- Decompose answers into atomic claims; verify each against its cited span.
- Metrics: citation precision/recall, claim support rate, unsupported-claim rate.
- Deterministic numeric/date checks alongside entailment models.
- Repair policy by risk: drop, rewrite, flag, or abstain.
- Calibrate the verifier itself against human audits.
