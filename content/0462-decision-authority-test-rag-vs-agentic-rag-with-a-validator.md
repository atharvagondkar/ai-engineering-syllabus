---
title: Decision-authority test: RAG vs agentic RAG with a validator
group: Latest — Dec 2026 update
order: 462
---
# Decision-authority test: RAG vs agentic RAG with a validator

> L13. RAG taxonomy deep-dive: every type, when each wins (2026)

## Definition

The decision-authority test classifies a retrieval system by asking who — or what — decides what happens next. In traditional retrieval-augmented generation (RAG), the pipeline is fixed: embed the query, retrieve by similarity, stuff context, generate. Similarity decides what is seen; code decides the sequence. In agentic RAG, a model chooses the next action at each step: reformulate the query, call a different source, decompose the question, retrieve again, or stop and answer. Adding agents, tools, or a chat interface does not by itself make a system agentic; the test is whether the model holds decision authority over retrieval strategy and termination. A validator is a further stage that checks the drafted answer against retrieved evidence — groundedness, coverage, and consistency — and can trigger another retrieval round or a refusal.

## Intuition

Traditional RAG is a vending machine: fixed slots, predictable behaviour, failures that are mostly about retrieval quality. Agentic RAG is a research assistant: it can notice that the first search missed the point, split a compound question, consult a second source, and check its own work — at the price of variable cost, latency, and new failure modes such as looping, drifting off-task, or confidently verifying its own errors. The validator is the editor who asks "show me where the evidence says that" before publication. The engineering question is never which label sounds advanced; it is whether the extra decision authority measurably improves groundedness and coverage on your questions enough to pay its latency and cost, and whether the validator's checks are independent enough to catch real errors.

## How it works / Formal theory

Formalise the pipeline as stages with owners. Traditional RAG: $answer = G(q, R(q))$ where $R$ retrieves top-$k$ chunks by similarity and $G$ generates. Decision points are parameters chosen by engineers: chunking, $k$, reranking. Agentic RAG is a loop: state $s_t$ includes the question, evidence gathered, and gaps identified; the model selects action $a_t$ from a set such as search source A, search source B, decompose, compute, answer, or refuse; the loop ends on the model's judgement or a budget. Architectures commonly layer this as orchestrator to specialist agents to aggregator to validator: the orchestrator decomposes and routes, specialists retrieve from distinct sources or domains, the aggregator merges and deduplicates evidence and drafts, and the validator performs gap analysis — which sub-questions lack evidence, which claims lack citations, where sources conflict — sending the system back for targeted retrieval when gaps are material.

Evaluation must separate retrieval, generation, and validation quality. Groundedness can be scored as the fraction of answer claims supported by cited evidence; coverage as the fraction of required sub-questions answered; citation precision as the fraction of citations that actually support their claims. The validator's value is measurable: run with and without it on a labelled set and compare groundedness, coverage, latency, and cost per query. A validator that shares the generator's model, prompt framing, and evidence may share its blind spots, so independence — different model, claim-by-claim checking against raw chunks, programmatic citation verification — determines whether it catches errors or merely applauds. Verification loops need budgets: maximum rounds, maximum tokens, and a defined exit to partial answer or refusal, otherwise gap analysis becomes an infinite regress of ever-finer gaps.

Multi-source settings sharpen the trade-off. When evidence lives in documents, databases, and APIs with different query languages, model-chosen routing genuinely helps. When one well-indexed corpus answers nearly everything, agentic looping mostly adds variance. Decision authority should therefore be granted per decision: perhaps code fixes the sources and budget, the model chooses query reformulations, and the validator alone can trigger one extra round. That hybrid is often the production sweet spot.

## Diagram

```text
Traditional RAG:
Query -> Embed -> Similarity search -> Top-k -> Generate -> Answer

Agentic RAG with validator:
Query -> Orchestrator (decompose, route)
              |            |
              v            v
        Specialist A   Specialist B   (model chooses actions,
              |            |           reformulates, retries)
              +------+-----+
                     v
                 Aggregator (merge, draft, cite)
                     |
                     v
                 Validator (groundedness, gaps,
                     |       conflicts)
              gaps? -+-> targeted retrieval (budgeted)
                     |
                     v
              Answer / partial / refuse
```

## Worked example

Hypothetical figures. A support question-answering system handles 50,000 queries monthly. Traditional RAG costs USD 0.02 per query in model spend with 2-second median latency; labelled evaluation shows 88 per cent of claims grounded. An agentic variant with orchestrator, two specialists, and validator averages 6 model calls, costs USD 0.11 per query, median latency 9 seconds, and reaches 94 per cent grounded claims with better coverage on multi-part questions. Monthly model spend rises from USD 1,000 to USD 5,500. Whether that is worth it depends on error cost: if ungrounded answers create support escalations costing a hypothetical USD 15 each, and the agentic system prevents, say, 400 escalations monthly, it saves USD 6,000 against USD 4,500 extra spend — marginally ahead, before counting latency harm to user experience. A hybrid that routes only compound or low-confidence queries — perhaps 20 per cent — to the agentic path captures most of the gain: blended cost 0.8 × 0.02 + 0.2 × 0.11 = USD 0.038 per query, about USD 1,900 monthly. The method matters more than the numbers: classify by decision authority, measure groundedness and coverage per query class, and buy agency only where it pays.

## Comparisons & trade-offs

| Dimension | Traditional RAG | Agentic RAG | Agentic + validator |
|---|---|---|---|
| Decision authority | Code and similarity | Model chooses actions | Model plus independent check |
| Latency | Low, predictable | Variable, higher | Highest, loop-dependent |
| Cost per query | Lowest | Multiplies with calls | Adds validation rounds |
| Multi-source handling | Fixed routing | Adaptive routing | Adaptive with gap analysis |
| Failure modes | Missed retrieval, hallucination | Loops, drift, runaway cost | Validator blind spots, regress |
| Auditability | High | Trajectory-dependent | Claims checked against evidence |

## Failure modes & traps

Labelling a fixed pipeline "agentic" because it contains an agent framework, then being unable to say what decisions the model actually makes. Granting open-ended authority with no step, token, or time budget. A validator that re-reads the draft but not the evidence, or that shares the generator's misconceptions and rubber-stamps. Gap analysis with no materiality threshold, looping on trivia. Specialists retrieving overlapping evidence that the aggregator double-counts as corroboration. Evaluating only final-answer quality, so retrieval and validation contributions cannot be separated. Ignoring refusal design: when evidence is absent, the correct agentic decision may be to stop and say so, which must be an allowed, rewarded action rather than a failure the model avoids by confabulating.

## Interview follow-ups

**1. What makes RAG agentic, precisely?** The model holds decision authority over next actions — query reformulation, source selection, decomposition, stopping — rather than following a fixed retrieve-then-generate pipeline.

**2. When is traditional RAG the right choice?** One well-indexed corpus, predictable questions, tight latency or cost budgets, and evaluation showing the fixed pipeline meets groundedness targets.

**3. How do you prove a validator helps?** Ablation on a labelled set: groundedness, coverage, and citation precision with and without validation, against added latency and cost, with claim-level checking against raw evidence.

**4. How do you stop verification loops running forever?** Round and token budgets, materiality thresholds for gaps, and defined exits to partial answer or refusal.

**5. Design a hybrid.** Code fixes sources and budgets; a router sends compound or low-confidence queries to the agentic path; the validator can trigger one targeted retrieval round; everything is traced per decision.

## Mastery check

- Classify three sample systems by decision authority, naming each decision and its owner.
- Define groundedness, coverage, and citation precision, and design the labelled set to measure them.
- Cost traditional, agentic, and hybrid variants per query class with labelled hypothetical numbers.
- Specify validator independence, loop budgets, and refusal behaviour.

## Sources

- Reshma Sriraman, LinkedIn post: https://www.linkedin.com/posts/reshmawithai_rag-is-not-agentic-rag-and-adding-an-ai-activity-7497986023298220032-Z6Vr
