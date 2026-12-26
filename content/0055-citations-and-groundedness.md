---
title: Citations and groundedness
group: TRACK B — AI foundations, LLMs, RAG, agents & evals
order: 55
---
# Citations and groundedness

> B5. Search, RAG and knowledge systems [P0/L2, P1/L3]

## Definition
Citations link generated claims to the source passages that support them. Groundedness is the degree to which every factual claim in an answer is supported by retrieved evidence rather than model memory or invention. A grounded answer with accurate citations lets users verify, auditors trace, and engineers debug; an ungrounded fluent answer is a liability in any high-stakes domain.

## Intuition
Citations are footnotes in an essay, and groundedness is whether the footnotes actually say what the text claims. Decorative citations — plausible-looking references attached to unsupported statements — are worse than none, because they manufacture trust. The engineering goal is claim-level support that survives spot-checking.

## How it works / Formal theory
Provide evidence as numbered chunks with stable IDs; instruct the model to cite chunk IDs per claim and to state when evidence is insufficient. Post-process: verify cited IDs exist, extract claims, and check entailment of each claim by its cited chunk using an NLI model or LLM judge calibrated against human labels. Metrics:

```
citation precision = supported cited claims / all cited claims
citation recall    = claims with supporting citation / all factual claims
groundedness       = claims entailed by evidence / all factual claims
abstention rate    = insufficient-evidence responses / unanswerable questions (want high)
```

Design choices that help: quote-then-answer for high-stakes fields, requiring the model to copy the supporting span before paraphrasing; constrained citation tokens so IDs cannot be invented; and UI that highlights the exact source span on click. Retrieval quality bounds groundedness: if evidence is absent, the correct behaviour is abstention or a clearly-labelled general answer, depending on product policy.

## Diagram

```text
+------------------------------+
| Retrieved evidence           |
+------------------------------+
                |
                v
+------------------------------+
| Answer with citation IDs     |
+------------------------------+
                |
                v
+------------------------------+
| Claim-by-claim support check |
+------------------------------+
                |
                v
+------------------------------+
| Grounded or abstain          |
+------------------------------+
```

## Worked example
Hypothetical: a policy assistant cites sources but audit finds citation precision of only 0.71 — many citations point to topically related chunks that do not support the specific claim, especially numbers. Changes: chunk IDs constrained to the provided set, instruction to cite per sentence, an entailment check that flags unsupported claims for regeneration or removal, and abstention when retrieval scores are low. Precision rises to 0.93, groundedness to 0.95, with abstention on 8% of questions that previously received invented answers. User trust scores rise despite fewer answered questions.

## Comparisons & trade-offs
| Approach | Strength | Weakness |
|---|---|---|
| Prompt-only citations | Cheap, immediate | Invented/misattached citations |
| Constrained citation IDs | IDs always real | Support still unverified |
| Quote-then-answer | Strong grounding, auditable | Longer output, copying errors |
| Post-hoc entailment check | Catches unsupported claims | Judge cost, false flags |
| Extractive answers only | Maximally grounded | Stilted, poor synthesis |
| Abstention policy | Honest gaps | Coverage loss if threshold crude |

## Failure modes & traps
- Citation stuffing: every sentence cited, few actually supported.
- Citing a chunk for a claim that combines two chunks, neither sufficient alone.
- Numbers altered in paraphrase while citation remains — the most dangerous mismatch.
- Sources cited that the user is not authorised to see, leaking existence or content.
- Judge model sharing the generator's blind spots, passing unsupported claims.
- Groundedness measured only on answerable questions, ignoring hallucination on unanswerable ones.

## Practical playbook
Build a citation audit set: sampled production answers with human-labelled claim support, refreshed regularly, and report precision, recall, and groundedness by topic slice. Include unanswerable and adversarial questions to measure abstention, because a system that always answers will eventually invent. Make citations clickable to highlighted spans; user verification behaviour is both a trust feature and a source of correction signals. Log claim-level verification results so failure analysis can separate retrieval gaps, generation overreach, and citation misattachment. For regulated content, require quote-then-answer or extractive modes and human review thresholds based on claim type — amounts, dates, and eligibility statements get stricter checks than general explanations. Treat a drop in citation precision after a model or prompt change as a release-blocking regression, on par with accuracy loss.

Citation design also affects user behaviour: showing sources prominently invites verification but can overwhelm if every clause carries a marker. A common pattern is inline markers with a source panel listing documents, dates, and highlighted spans, letting casual users read cleanly and careful users audit. Measure whether users actually open citations and whether opening correlates with trust or with suspected errors; that signal helps prioritise grounding work. In voice interfaces, citations become spoken source names, which raises the bar further because users cannot skim footnotes.

## Interview follow-ups
**Q1: Groundedness versus correctness?** Grounded means supported by provided evidence; evidence itself could be stale or wrong, so source quality still matters.
**Q2: How do you verify citations at scale?** Claim extraction plus entailment judging calibrated on human labels, with sampled human audits.
**Q3: Evidence insufficient — behaviour?** Abstain or clearly label general knowledge per policy; never fabricate a citation to fill the gap.
**Q4: Why constrain citation IDs?** Prevents invented references; remaining risk is misattachment, caught by entailment checks.
**Q5: Citation precision 0.7 — first fixes?** Per-claim citation instruction, constrained IDs, entailment filter, better chunk granularity.

## Cheat sheet
- Metrics: citation precision/recall, groundedness, abstention rate.
- Numbered chunks, constrained IDs, cite per claim.
- Verify entailment; numbers and dates get strictest checks.
- Unanswerable questions must trigger abstention, not invention.
- Clickable highlighted spans make verification real.
