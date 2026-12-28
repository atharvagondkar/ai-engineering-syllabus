---
title: Refusal and fallback design when retrieval returns nothing
group: TRACK C — AI Engineering (builder track)
order: 469
---
# Refusal and fallback design when retrieval returns nothing

> C5. Production RAG engineering [P1/L3]

## Definition

Refusal and fallback design is the set of decisions a retrieval-augmented system makes when retrieval returns nothing relevant: whether to abstain, ask a clarifying question, broaden the search, hand off to a human, or give an honest no-answer. It exists because a language model given empty or irrelevant context will often still produce a fluent answer, filling the gap from parametric memory — hallucination that looks exactly like a grounded response. Since neither retrieval scores nor model confidence are reliably calibrated out of the box, the refuse/answer boundary must be designed, measured on an abstention evaluation set, and tuned as an explicit trade-off between false refusals and hallucinated answers.

## Intuition

A good librarian who cannot find the book says so, suggests a related shelf, or asks what you meant; a bad one invents a plausible summary. Users can act on an honest "I don't have that" — rephrase, search elsewhere, contact support — but they cannot detect a confident fabrication. The intuition is therefore asymmetric: the cost of a false refusal is friction, while the cost of a hallucinated answer can be a wrong decision, a compliance breach or lost trust. That asymmetry varies by domain, which is why abstention is a tunable threshold with a measured trade-off curve, not a prompt instruction. Prompting alone — "only answer from the context, say you don't know otherwise" — helps but cannot fix the problem, because the model has no reliable internal signal for whether the context actually contains the answer, and instruction-following degrades exactly on the hard, ambiguous cases.

## How it works / Formal theory

The system needs a signal for "retrieval probably contains the answer". Candidates include the top retrieval score, the margin between top scores, reranker scores, the number of chunks above a similarity floor, and post-generation checks such as whether cited passages actually support the claims made. None of these is a calibrated probability by default: cosine similarities cluster in narrow, corpus-dependent ranges, so a threshold that works on one corpus fails on another. Calibration is therefore empirical. Build an evaluation set with answerable questions (the corpus contains the answer) and unanswerable ones (it does not, including near-miss questions about adjacent topics), run the pipeline, and record the signal distribution for each class.

Choose a threshold $\tau$ on the signal $s$: answer if $s \geq \tau$, fall back otherwise. Two error rates follow: the false-refusal rate, the fraction of answerable questions refused, and the hallucination exposure, the fraction of unanswerable questions answered anyway. Sweeping $\tau$ traces a trade-off curve; the operating point is chosen from the relative costs, formalised as expected cost $C(\tau) = c_{FR} \cdot P(\text{refuse} \mid \text{answerable}) \cdot P(\text{answerable}) + c_{H} \cdot P(\text{answer} \mid \text{unanswerable}) \cdot P(\text{unanswerable})$, where $c_H$ typically far exceeds $c_{FR}$ in regulated or high-stakes settings. Fallback is a ladder, not a single refusal: first retry with a broadened or rewritten query, then ask a clarifying question if the query is ambiguous, then offer related material that was found, then hand off to a human or a search interface, and always make the no-answer honest and specific about what was searched. Post-generation verification — checking each claim against retrieved passages and refusing or hedging when support is absent — adds a second line of defence, at extra latency and cost.

## Diagram

```text
Query -> retrieve -> signal s (top score, reranker, coverage)
                         |
              s >= threshold? ---- yes ----> generate with citations
                         |                        |
                         no                verify claims vs passages
                         |                        |
              fallback ladder:              unsupported -> hedge / refuse
                1. rewrite / broaden search, retry once
                2. clarify ambiguous query
                3. show related material found
                4. human handoff / honest no-answer
                         |
              log case -> abstention eval set (answerable?)
```

## Worked example

Suppose, hypothetically, an internal policy assistant is evaluated on 500 answerable and 500 unanswerable questions. At a lenient threshold it answers 98 per cent of answerable questions but also answers 40 per cent of unanswerable ones, most with fabricated policy details. At a strict threshold it answers only 85 per cent of answerable questions — a 15 per cent false-refusal rate that will annoy users — but answers just 5 per cent of unanswerable ones. If a fabricated policy answer is judged, hypothetically, twenty times as costly as a false refusal, expected cost strongly favours the strict threshold, and the product work shifts to reducing false refusals through better retrieval and clarification rather than loosening the threshold. The fallback ladder then recovers value: of the refused answerable questions, suppose query rewriting rescues a third and clarification another portion, while human handoff catches the rest with the retrieved near-misses attached so the human starts ahead. Every production refusal is logged and sampled for labelling, so the answerable/unanswerable balance and threshold are re-estimated as the corpus changes. All figures here are illustrative, not measured.

## Comparisons & trade-offs

| Strategy | Reduces hallucination | Cost or downside | Prefer when |
|---|---|---|---|
| Prompt instruction only | Weakly | Unreliable on hard cases; no measurement | Never as the only control |
| Retrieval-score threshold | Yes, if calibrated per corpus | False refusals; threshold drift | First line of defence |
| Reranker-score threshold | Better signal than raw similarity | Extra model call and latency | Reranker already in pipeline |
| Query rewrite / broaden, then retry | Recovers answerable misses | Latency; may retrieve noise | Vocabulary mismatch is common |
| Clarifying question | Resolves ambiguity | Extra user turn; some users drop off | Ambiguous, underspecified queries |
| Human handoff | Safest for high stakes | Staffing cost; slower | Regulated, irreversible or angry-user cases |
| Claim verification post-generation | Catches unsupported statements | Cost, latency, verifier errors | Citations and auditability required |

## Failure modes & traps

The central trap is trusting an uncalibrated score: treating cosine similarity as a probability, copying a threshold from a tutorial or another corpus, or assuming the model's verbalised confidence means anything. A second trap is evaluating only on answerable questions, which makes any threshold look free; without unanswerable and near-miss questions, hallucination exposure is invisible. Fallback traps include a refusal so generic it gives the user no next step, a clarification loop that asks repeatedly without progress, broadening search until irrelevant material forces an answer, and handoff that discards the conversation context. Corpus change is a silent trap: new documents make previously unanswerable questions answerable and shift score distributions, so thresholds need scheduled re-calibration and monitoring of refusal rate by topic. Finally, over-refusal has its own failure mode — users learn the assistant "never knows anything" and route around it — so false-refusal rate belongs on the same dashboard as hallucination rate, with sampled human review of both.

## Interview follow-ups

**1. Retrieval returns nothing relevant. What should the system do?** Follow a designed fallback ladder: retry with rewritten or broadened search, clarify if ambiguous, surface related material, hand off or give an honest no-answer — never silently answer from parametric memory in a grounded product.

**2. Why can't prompting fix hallucination here?** The model lacks a reliable internal signal for whether context contains the answer, and instruction-following is weakest on ambiguous cases; you need an external, calibrated signal and measurement.

**3. How do you build an abstention evaluation set?** Collect answerable questions with known supporting passages and unanswerable ones, including near-misses on adjacent topics, label them against the actual corpus, and keep the set refreshed as the corpus changes.

**4. How do you pick the threshold?** Sweep it on the evaluation set, plot false-refusal against hallucination exposure, weight by their relative costs in the domain, and monitor both rates in production.

**5. What signals besides top retrieval score can drive abstention?** Reranker scores, score margins, chunk coverage of query terms, citation support checks on the generated answer, and disagreement between retrieval variants.

## Mastery check

- Design an abstention evaluation set, including near-miss unanswerable questions.
- Given signal distributions for both classes, choose a threshold from stated error costs and defend it.
- Specify a fallback ladder for a domain you choose, with logging at each rung.
- Explain why thresholds drift and how you would monitor and re-calibrate them.

## Sources

- Source: Akhila G — https://www.linkedin.com/posts/akhila-g_interviewer-a-user-asks-your-chatbot-whats-activity-7488900023787905024-1f9m
