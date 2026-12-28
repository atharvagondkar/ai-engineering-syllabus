---
title: Defining quality and failure taxonomies
group: TRACK B — AI foundations, LLMs, RAG, agents & evals
order: 85
---
# Defining quality and failure taxonomies

> B7. Evals, quality and observability [P0/L2–L3 — highest leverage]

## Definition

Defining quality means specifying, for a given AI feature, the dimensions on which outputs are judged — correctness, faithfulness to sources, completeness, tone, safety, format, latency, cost — and the threshold each must meet. A failure taxonomy is the complementary catalogue: a structured, mutually exclusive-as-possible classification of how outputs go wrong, with severity levels, used to label failures consistently across evals, production monitoring, and incident review. Together they turn "quality" from an adjective into an operational contract.

## Intuition

Ask five stakeholders whether an answer is "good" and you get five criteria: the PM wants resolution, legal wants no unapproved claims, support wants empathy, engineering wants valid JSON. Until those are written as dimensions with examples, every eval debate is secretly a values debate. A taxonomy does the same for badness: "the model hallucinated" is unactionable, while "fabricated policy number, severity-1, 3.2% of billing answers" points at a fix, an owner, and a launch decision.

## How it works / Formal theory

Start from user tasks and harms, not model capabilities. For each task type, list success criteria and unacceptable outcomes. Convert criteria into dimensions with anchored scales — a 1–5 rubric where each level has a concrete example beats an unanchored "rate quality." Separate must-pass gates (safety, legal claims, PII leakage) from graded dimensions (helpfulness, style): gates are binary and non-compensatory, meaning excellence elsewhere cannot offset a gate failure.

```text
quality = gates (all must pass) + weighted dimensions, reported sliced by segment
failure record = {category, subcategory, severity, segment, example, first_seen, owner}
severity: S1 harmful/legal/financial error | S2 task failure | S3 degraded but usable | S4 cosmetic
```

Build the taxonomy empirically: sample 100–300 real outputs, label failures openly, cluster into categories, then formalise definitions with boundary examples ("wrong number quoted from source = extraction error; number absent from source = fabrication"). Categories should map to distinct fixes — retrieval miss, reasoning error, instruction disobedience, format violation, stale data, unsafe content — because a taxonomy whose buckets share one fix is reporting, not engineering. Keep it shallow enough to label reliably: 8–15 top categories with subcategories beats 60 leaves nobody distinguishes consistently.

Revisit on a cadence: new features and new failure clusters extend the taxonomy; categories that never fire or always co-fire get merged. Version it, since trend lines break when definitions change silently.

## Diagram

```text
+------------------------------------+
| Quality definition                 |
+------------------------------------+
                   |
                   v
+------------------------------------+
| Failure taxonomy + severity        |
+------------------------------------+
                   |
                   v
+------------------------------------+
| Label real failures                |
+------------------------------------+
                   |
                   v
+------------------------------------+
| Prioritise by severity x frequency |
+------------------------------------+
```

## Worked example

Hypothetical: a healthcare-information assistant. Quality dimensions: medical accuracy (gate for dosage/contraindication claims), source faithfulness, completeness of red-flag advice, empathetic tone, reading level. Failure taxonomy from 250 sampled answers: fabrication (6%), outdated guideline (2%), missing red-flag escalation (1.5%, S1), overconfident diagnosis (3%), tone failures (4%), format issues (2%). The S1 category is rare but dominates the launch decision: the team adds a red-flag checklist verifier and a refusal-and-refer path, cutting missing-escalation to 0.3% in this hypothetical re-eval, while tone work is deferred. Without severity-weighted taxonomy, effort would have followed the loudest complaint — tone — instead of the largest risk.

## Comparisons & trade-offs

| Quality framing | Strength | Weakness |
|---|---|---|
| Single overall score | Simple to track | Hides gates and segment failures |
| Dimension rubric with anchors | Diagnostic, labelable | More labelling effort |
| Binary pass/fail per case | Clear launch logic | Loses gradation for iteration |
| Failure taxonomy + severity | Prioritises fixes by risk | Needs maintenance and training |
| User satisfaction only | Real-world grounding | Lagging, biased, unattributable |

## Failure modes & traps

- Compensatory averaging: a charming, fluent, wrong answer scoring "4/5 overall." Gates must be non-compensatory.
- Taxonomy by symptom, not cause: "bad answer" buckets that mix retrieval, reasoning, and data problems, so no owner can act.
- Rubrics without anchors: raters invent private scales; agreement collapses and trends mean nothing.
- Severity inflation or deflation: everything S1 (nothing prioritised) or harm labelled cosmetic to protect a launch date.
- Copying a generic taxonomy: categories from another product miss your specific harms — dosage errors, refund amounts, code deletions.
- Defining quality without segments: criteria that hold for English power users but fail for other languages or accessibility needs.

## Interview follow-ups

**Q1. How do you define quality for a new AI feature?** Start from tasks and harms, derive dimensions and must-pass gates, anchor rubric levels with examples, and validate against sampled outputs with stakeholders before building scorers.

**Q2. How do you build a failure taxonomy?** Open-label a few hundred real outputs, cluster, define categories by distinct fixes, add severity and boundary examples, then measure labeller agreement.

**Q3. Why separate gates from graded dimensions?** Some failures — safety, legal, PII — must not be averaged away by strengths elsewhere; gates make that structural.

**Q4. How many categories is right?** Enough that each maps to a different fix and owner, few enough to label reliably — typically 8–15 top-level, with subcategories where volume justifies.

**Q5. How does the taxonomy stay current?** Version it, review new failure clusters monthly, merge dead categories, and re-label a sample when definitions change so trends stay honest.

## Deep dive — derivations, edge cases and decision rules

### From dimensions to an aggregation rule that respects harm

A quality definition becomes operational only when its aggregation rule is explicit. The common weighted mean, $Q=\sum_i w_i x_i$ over dimensions $x_i$, is compensatory: a gain in fluency can offset a loss in correctness at exchange rate $w_{\text{fluency}}/w_{\text{correctness}}$, whether or not anyone endorsed that trade. Gates repair this by making aggregation lexicographic — a case or release must first satisfy every gate $g_j\ge\tau_j$, and only then is the weighted score compared. The failure taxonomy supplies the other half of the arithmetic: expected harm per thousand outputs is $\sum_k f_k s_k$, where $f_k$ is the frequency of failure category $k$ and $s_k$ its severity weight. This decomposition separates two very different situations that a single error rate conflates — many cosmetic failures versus a few severe ones — and it directs engineering effort to the largest $f_k s_k$ term, which is frequently not the most frequent category. Severity weights should be anchored to consequences (money lost, legal exposure, user time) rather than to how embarrassing the screenshot looks.

Taxonomy granularity has its own trade-off. Finer categories localise fixes but reduce per-category counts and inter-rater agreement; the usable frontier is where each category still accumulates enough labelled examples per review period to estimate $f_k$ and maps to a distinct owner or intervention.

$$
Q=\sum_i w_i x_i\ \text{subject to}\ g_j\ge\tau_j\ \forall j,\qquad \text{expected harm}=\sum_k f_k s_k
$$

### Second worked example (hypothetical sensitivity analysis)

Hypothetical: a benefits-eligibility assistant is scored on correctness, completeness, tone, and format with weights $0.5,0.25,0.15,0.10$. Version B improves tone from 3.8 to 4.6 and completeness from 4.0 to 4.2, but correctness slips from 4.4 to 4.25. The weighted mean moves from $4.17$ to $4.285$ — an apparent improvement bought by trading correctness for charm at the implicit exchange rate. Under a gate requiring correctness at least 4.3 on eligibility answers, B is blocked, which matches the actual risk. The harm decomposition sharpens it further: suppose per 1,000 answers, B produces 6 fabricated eligibility dates (severity weight 50), 40 incomplete explanations (weight 3), and 90 format slips (weight 0.2). Expected harm is $300+120+18=438$, dominated by the rarest category; fixing half the format slips saves 9 units, while halving fabrications saves 150. Sensitivity check: even if the fabrication weight is argued down to 20, that term is still 120 and ties the largest other contributor, so the prioritisation is robust to plausible disagreement about weights — a property worth verifying before acting on any such ranking.

### Edge cases and failure analysis

Categories that overlap in practice — an answer both unfaithful and incomplete — break mutually exclusive labelling and inflate whichever bucket raters reach for first; allow a primary cause plus secondary tags, and analyse primary-cause rates for prioritisation. Symptom-based categories such as "bad answer" or "user dissatisfied" collect unlike causes and strand ownership, while cause-based categories require raters to infer mechanism, which needs context such as retrieved passages; choose per category whether the label describes observable output or inferred cause, and do not mix the two levels in one list. Severity inflation is a political edge case: once S1 status attracts attention, teams lobby their failures into it, so severity needs anchored examples and periodic recalibration against actual incident outcomes. Dimension sets also age: a new capability such as tool use introduces failure modes (wrong tool, skipped confirmation) that a text-only taxonomy cannot express, and forcing them into "instruction disobedience" hides the fix. Finally, averages over segments can satisfy every gate while one language or user group fails it; gates should be evaluated per material segment, not only globally.

### Decision rules and thresholds

Write gates for harms that no average may offset — fabricated figures in regulated content, PII leakage, disallowed claims — and set their thresholds as rates with confidence bounds, not as zero-tolerance slogans a finite sample cannot certify. Publish weights and severity anchors alongside scores so trade-offs are contestable. Review the taxonomy when a category exceeds roughly a third of harm, when "other" exceeds about a tenth of labels, or when agreement on a category falls below the level the decisions need; each signals the instrument, not the model, needs work. Version definitions and re-baseline trends when they change. Assign every top harm term an owner and a countermeasure, or the taxonomy is reporting theatre.

### Sources

- Liang et al., [Holistic Evaluation of Language Models (HELM)](https://arxiv.org/abs/2211.09110) — multi-metric, scenario-based quality definition.
- NIST, [Generative AI Profile (NIST AI 600-1)](https://doi.org/10.6028/NIST.AI.600-1) — risk categories for confabulation, privacy and information integrity.

## Cheat sheet

- Quality = non-compensatory gates + anchored graded dimensions, sliced by segment.
- Taxonomy categories map to distinct fixes and owners.
- Severity: S1 harm/legal/financial, S2 task failure, S3 degraded, S4 cosmetic.
- Build from sampled real outputs, not imagination alone.
- Anchor every rubric level with an example; define category boundaries.
- Version definitions; silent changes break trend lines.
