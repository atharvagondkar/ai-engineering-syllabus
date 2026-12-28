---
title: "Agentic RAG: agent-controlled retrieval"
group: Latest — Dec 2026 update
order: 348
---
# Agentic RAG: agent-controlled retrieval

## Definition

Agentic RAG replaces the fixed retrieve-then-generate pipeline with an agent loop that controls retrieval itself: the model (inside a harness) decides whether to retrieve at all, which source or index to query, how to phrase and reformulate queries, whether the evidence gathered so far is sufficient, and when to stop and answer. Retrieval becomes a tool the agent calls iteratively — decompose the question, retrieve for sub-questions, inspect results, follow up on gaps or contradictions, then synthesise with citations. The harness enforces budgets (maximum retrieval rounds, tokens, wall-clock), tool permissions, and stopping criteria so the loop terminates predictably.

## Intuition

A fixed pipeline assumes one similarity search surfaces everything needed. Multi-hop, ambiguous or exploratory questions violate that: you cannot phrase the second search until you have read the first result ("who acquired Helios?" → then "who founded that acquirer's parent?"). Agentic RAG treats research as a sequential decision process under uncertainty, closer to how an analyst works than to a database lookup. The cost is variance: latency and spend per question become distributions, not constants, and the agent can wander, repeat itself, or retrieve endlessly without converging.

## How it works / Formal theory

Loop anatomy: plan/decompose → issue retrieval tool calls (vector search, keyword search, SQL, web, graph traversal) → observe results → update an evidence state (facts gathered, gaps remaining, contradictions) → decide: retrieve more, reformulate, ask the user, or answer. Design elements that separate production systems from demos:

- **Budgets:** max rounds (commonly 3–8), max retrieved tokens, deadline; on exhaustion, answer with what exists and disclose uncertainty, or abstain.
- **Evidence sufficiency check:** an explicit criterion — e.g. every sub-question has ≥1 supporting source, or a verifier model scores coverage — rather than the generator's vibes.
- **Query reformulation:** rewriting with entities discovered in earlier rounds; deduplicating near-identical queries to prevent loops.
- **Source routing:** different indexes/tools per sub-question type, with ACLs enforced inside each tool.
- **Traceability:** every retrieval and decision logged so a wrong answer can be attributed to planning, retrieval, or synthesis.

Cost sketch: fixed RAG ≈ 1 retrieval + 1 generation. Agentic with `r` rounds ≈ `r` retrievals + `r` planning calls + synthesis over accumulated evidence; at r=4 that is commonly 3–6× the tokens and latency, so it must earn its keep on questions where fixed RAG actually fails.

## Diagram

```text
+--------------------------------------------------------------------+
| Agentic RAG: agent-controlled retrieval                            |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 1. Agent controls when/where/how to retrieve                       |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 2. Evidence state (facts, gaps, contradictions) updated each round |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 3. Expect 3-6x fixed-RAG cost; route only multi-hop/exploratory    |
| questions here                                                     |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 4. ACLs inside tools; full trace per run for attribution           |
+--------------------------------------------------------------------+
                                  |
  feedback: measure -> fix -> re-run (back to step 1) ----+
```


## Worked example (hypothetical)

Hypothetical: "Did any vendor we onboarded in 2025 have a security incident before signing?" Fixed RAG retrieves chunks about vendors and incidents in one shot; the join (onboarded in 2025 AND incident date < signing date) is unlikely to be in any single chunk. Agentic run: round 1 queries the vendor system (tool) for 2025 onboardings → 14 vendors with signing dates; round 2 searches incident reports per vendor (14 targeted searches, batched); round 3 retrieves full text for 2 candidate incidents to confirm dates; synthesis answers with a small table and citations. Total 3 rounds, ~25 tool calls. With a budget of 5 rounds the agent stops cleanly; without one, a poorly prompted agent might keep searching incident variants for vendors already cleared.

## Comparisons & trade-offs

| Approach | Question types | Latency/cost | Predictability | Debugging |
|---|---|---|---|---|
| Fixed RAG pipeline | Single-hop fact lookup | Low, constant | High | Stage-wise metrics |
| Agentic RAG | Multi-hop, exploratory, joins | 3–6×, variable | Lower; needs budgets | Trace analysis |
| Workflow with fixed branches | Known multi-step patterns | Moderate | High | Per-branch metrics |
| Human analyst + search | Anything | Hours | — | — |

## Failure modes & traps

- **Retrieval loops:** reformulating the same query with cosmetic changes, burning budget. Detect via query-embedding similarity and result-set overlap; force progress or stop.
- **Evidence hoarding:** stuffing every retrieved chunk into synthesis until context rot degrades the answer. Summarise/extract facts per round into a compact evidence state.
- **Premature stopping:** answering after round 1 because results look plausible, missing the contradicting source. Sufficiency criteria must be structural (sub-questions covered), not confidence-based alone.
- **Tool/ACL leakage:** the agent must not be able to retrieve sources the user cannot access; permissions live in tools, not in the prompt.
- **Cost blow-ups on easy questions:** routing every query through the agent taxes simple lookups. Classify first; send single-hop questions down the fixed pipeline.

## Interview follow-ups

**Q: How do you decide a question needs agentic RAG?** A: Complexity signals — multiple entities, comparisons, temporal joins, ambiguity — via a classifier or heuristics, validated against labelled traffic. Default to the cheap pipeline; escalate on evidence of insufficiency.

**Q: What are your stopping criteria?** A: Hard budgets (rounds/tokens/time) plus a sufficiency check that each decomposed sub-question has supporting evidence; on budget exhaustion, answer with disclosed gaps or abstain per product policy.

**Q: How do you evaluate it?** A: End-task accuracy plus trajectory metrics: rounds used, redundant queries, evidence coverage, cost per correct answer. Compare against fixed RAG on the same question set split by hop count.

**Q: How do you prevent runaway cost in production?** A: Per-request budgets in the harness, per-user rate limits, caching of retrieval results, and alerting on rounds-per-question distribution shifts.

## Deep dive — derivations, edge cases and decision rules

Agentic retrieval is sequential decision-making: each round buys information at token and latency cost, so the rational stopping rule is marginal value. If round $r$ raises answer-success probability by $\Delta p_r$ and correctness is worth $V$, continue while $\Delta p_rV$ exceeds round cost $c_r$ including latency penalty. In practice $\Delta p_r$ is estimated from evidence coverage: fraction of sub-questions with supporting sources, contradiction count, and novelty of new passages. Novelty decays as retrieval repeats itself; if each round's new-relevant yield falls geometrically by factor $\rho$, total yield converges to $y_1/(1-\rho)$, so budgets beyond a few rounds buy little unless queries genuinely change direction. Cost variance matters as much as mean: with rounds $R$ random, p95 latency is driven by the tail of $R$, not average rounds:

$$\text{continue iff }\Delta p_rV>c_r,\qquad \mathbb{E}[\text{cost}]=\mathbb{E}[R]\,c_{\text{round}}+c_{\text{synth}},\qquad Y_\infty=\frac{y_1}{1-\rho}$$

Parallel sub-question retrieval cuts wall-clock but not tokens, and can retrieve contradictory evidence that synthesis must reconcile. Query deduplication by embedding similarity prevents the classic loop of paraphrasing the same search.

**Second hypothetical (labelled, distinct):** a research assistant answers vendor due-diligence questions. Fixed RAG succeeds on 62% at 4k tokens; agentic rounds lift success to 74% at mean 2.6 rounds and 15k tokens, but p95 reaches 6 rounds, 41k tokens and 38 seconds. Capping at 4 rounds with an evidence-sufficiency check keeps success at 73% while cutting p95 tokens by about a third in this scenario. Sensitivity: if only 20% of questions are multi-hop, routing simple questions to fixed RAG preserves most gains at a fraction of fleet cost; if the corpus is thin, extra rounds mostly re-retrieve the same passages and $\rho$ approaches 1 for novelty decay, meaning stopping earlier loses nothing. Raising per-round $k$ from 5 to 20 increases context faster than coverage once precision drops.

Edge cases include agents retrieving to confirm a wrong premise, tool errors interpreted as absence of evidence, and citations attached to passages that do not support the claim. Prompt injection in retrieved text can steer subsequent queries. Unbounded browsing turns a bounded product into an open-ended cost centre, and identical questions may take different paths, complicating regression testing.

Decision rules: if a question is single-hop and fixed RAG recall is proven, then do not spend agent rounds. If sub-questions depend on earlier answers, then use agentic retrieval with explicit evidence state. If novelty of new passages falls under about 10% for two rounds, then stop and answer or abstain. If p95 cost exceeds budget, then cap rounds and parallelise independent sub-questions before cutting evidence quality. If sources contradict on a material fact, then retrieve specifically for adjudication rather than averaging claims.

Trace design determines whether agentic RAG can improve. Log sub-questions, queries issued, sources returned, evidence accepted or rejected, and the stopping reason; then failure review can classify errors as planning, retrieval, sufficiency judgement or synthesis. Without that split, teams tune prompts blindly. Deterministic guardrails should bound the stochastic loop: maximum rounds, token and wall-clock budgets, allowed tools per user, and citation requirements enforced by checking that cited passages exist in retrieved evidence. Caching retrieval results by normalised query helps repeated sub-questions across users only where ACLs permit sharing. Model choice can be tiered — a cheaper model plans and reformulates, a stronger model synthesises — but measure whether planner errors, not synthesis, dominate before splitting. Finally, expose progress to users on long runs; a visible evidence-gathering state converts unavoidable latency into perceived diligence, while silent waiting reads as failure.

### Sources
- [Agentic Retrieval-Augmented Generation: A Survey on Agentic RAG](https://arxiv.org/abs/2501.09136)
- [ReAct: Synergizing Reasoning and Acting in Language Models](https://arxiv.org/abs/2210.03629)

## Cheat sheet

- Agent controls when/where/how to retrieve; harness enforces rounds, token and time budgets.
- Evidence state (facts, gaps, contradictions) updated each round; sufficiency is structural.
- Expect 3–6× fixed-RAG cost; route only multi-hop/exploratory questions here.
- ACLs inside tools; full trace per run for attribution.
- Watch for loops, hoarding and premature stopping — the three classic pathologies.
