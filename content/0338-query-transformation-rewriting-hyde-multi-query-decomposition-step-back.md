---
title: Query transformation: rewriting, HyDE, multi-query, decomposition, step-back
group: Latest — Dec 2026 update
order: 338
---
# Query transformation: rewriting, HyDE, multi-query, decomposition, step-back

## Definition

Query transformation modifies the user's query before retrieval to close the gap between how people ask and how documents answer. Techniques include rewriting (clarifying, expanding abbreviations, adding context from conversation), HyDE (generating a hypothetical answer document and searching by its embedding), multi-query (generating several phrasings and fusing results), decomposition (splitting multi-part questions into sub-queries), and step-back (asking a more general question first to retrieve background principles).

## Intuition

People ask librarians vague, context-dependent questions: "what about the second one?" A good librarian silently translates — resolving references, trying synonyms, splitting compound questions, and sometimes thinking "the answer probably looks like a policy clause about X" and searching for that. Query transformation automates the librarian's translation, at the cost of an extra model call and new ways to mistranslate.

## How it works / Formal theory

**Rewriting** uses conversation context to make queries standalone ("and for last year?" → "revenue for FY2025"), expands acronyms and fixes typos. **HyDE** prompts the model to write a plausible answer passage, embeds that passage, and retrieves by similarity to it — effective because hypothetical answers resemble real documents more than questions do; risk is hallucinated specifics steering retrieval. **Multi-query** generates 3–5 variants, retrieves for each, fuses with RRF, improving recall at multiplied retrieval cost. **Decomposition** splits "compare A and B on pricing and support" into sub-queries per aspect/entity, retrieving evidence for each. **Step-back** generates a general-principle query ("what determines refund eligibility?") alongside the specific one, retrieving grounding context.

```text
rewrite: q' = standalone(q, history); retrieve(q')
HyDE: h = LLM("write a passage answering q"); retrieve(embed(h))
multi-query: {q1..qn} -> retrieve each -> RRF fuse
decomposition: q -> subqueries s_i -> retrieve each -> evidence per aspect
step-back: q_general + q_specific -> retrieve both -> combined context
cost: +1 LLM call (rewrite/HyDE) or n retrievals (multi/decomp); measure recall gain
```

Route transforms by query type: conversational follow-ups need rewriting; vague questions benefit from HyDE; comparisons need decomposition. Applying all transforms to all queries burns latency and can hurt precision.

## Diagram

```text
+--------------------------------------------------------------------+
| Query transformation: rewriting, HyDE, multi-query, decomposition, |
| step-back                                                          |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 1. Rewrite for context, HyDE for vagueness, decompose comparisons  |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 2. Multi-query buys recall at multiplied retrieval cost            |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 3. Step-back retrieves principles                                  |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 4. Route transforms by query type                                  |
+--------------------------------------------------------------------+
```


## Worked example

Hypothetical: hard-query eval set of 300 questions where naive retrieval recall@10 is 58%. Rewriting conversational queries: +9 points on the follow-up subset. HyDE on vague questions: +7 points, but −3 on precise code-lookup queries (hallucinated specifics mislead), so HyDE is routed only to vague natural-language queries. Decomposition on comparison questions: answer completeness 64%→85%. Multi-query everywhere: +4 points recall at 4× retrieval cost and +300ms — adopted only for a deep-search mode. Step-back helps policy-interpretation questions (+6 faithfulness) and does nothing for factual lookups. The router, not any single transform, is the production win.

Latency budgeting decides where transforms run: a small fast model for rewriting conversational queries is usually sufficient and keeps added latency near 100–200ms, while HyDE generation quality matters more and may justify a stronger model. Cache transforms for repeated queries, and skip transformation entirely for queries that already retrieve with high confidence.

## Comparisons & trade-offs

| Transform | Fixes | Cost | Risk |
| --- | --- | --- | --- |
| Rewriting | Context-dependent, terse queries | 1 small LLM call | Rewriter drops a constraint |
| HyDE | Question/document phrasing gap | 1 generation + embed | Hallucinated specifics steer search |
| Multi-query | Phrasing variance, recall | n retrievals + fusion | Precision dilution, latency |
| Decomposition | Multi-part/comparison questions | n retrievals, synthesis | Sub-queries miss interactions |
| Step-back | Missing background principles | Extra retrieval | Generic context crowds specifics |

## Failure modes & traps

- **Transforming precise queries:** HyDE/rewrite damaging exact-code or identifier lookups that BM25 already nails.
- **Constraint loss in rewriting:** "under ₹10,000, excluding taxes" simplified away.
- **All transforms always:** latency and cost multiplied for marginal recall.
- **No hard-query eval set:** transforms tuned on easy queries where nothing was broken.
- **Decomposition without synthesis plan:** evidence per aspect retrieved, answer still one-sided.
- **Unbounded variants:** multi-query generating 10 phrasings; cap at 3–5 with fusion.

## Interview follow-ups

**Q1. When does HyDE help and hurt?** Helps vague natural questions where answer-shaped text matches documents; hurts precise lookups where hallucinated details misdirect retrieval. Route by query type.

**Q2. Rewriting vs multi-query?** Rewriting fixes one query's clarity/context; multi-query hedges phrasing variance with several retrievals. Different problems, sometimes combined.

**Q3. How do you evaluate transforms?** Hard-query labelled set, recall@k and answer quality per transform per query type, latency/cost reported; route only where gains are real.

**Q4. Decomposition risks?** Sub-queries losing interaction effects and synthesis favouring one aspect; require evidence coverage checks per sub-question.

**Q5. Step-back in one line?** Retrieve general principles alongside specifics so the model grounds interpretation, not just facts.

## Cheat sheet

- Rewrite for context, HyDE for vagueness, decompose comparisons.
- Multi-query buys recall at multiplied retrieval cost; cap variants.
- Step-back retrieves principles; specifics still required.
- Route transforms by query type; never transform precise lookups blindly.
- Evaluate on hard queries, per type, with latency accounted.

Transform prompts are production code: version them, regression-test rewrites for constraint preservation, and log original plus transformed queries in traces. When retrieval quality shifts mysteriously, the transform layer is a prime suspect that only logs can convict or clear. Every transform should be individually disable-able by configuration so incidents can shed latency without a deploy.
