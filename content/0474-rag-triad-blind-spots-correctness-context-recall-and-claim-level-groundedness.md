---
title: "RAG triad blind spots: correctness, context recall and claim-level groundedness"
group: TRACK B — AI foundations, LLMs, RAG, agents & evals
order: 474
---
# RAG triad blind spots: correctness, context recall and claim-level groundedness

> B7. Evals, quality and observability [P0/L2–L3 — highest leverage]

## Definition

The RAG triad scores three relationships: context relevance (retrieved chunks bear on the question), groundedness or faithfulness (the answer is supported by those chunks), and answer relevance (the answer addresses the question). It is a useful smoke alarm and a dangerous certificate. All three legs can be green while the answer is wrong, because the triad never asks whether the retrieved context is itself correct and current, whether retrieval missed the decisive document, or whether one unsupported claim hides inside an otherwise faithful paragraph. Closing the blind spots means adding correctness against reference facts or a trusted source, context recall against the evidence that *should* have been found, and claim-level groundedness that decomposes the answer into atomic claims and scores each one.

## Intuition

Groundedness is loyalty to the retrieved text, not loyalty to the truth. If the index contains last year's pricing page, a perfectly grounded answer faithfully reproduces stale prices. Context relevance judges what arrived, not what is missing: retrieving three on-topic chunks scores well even when the one chunk containing the exception clause ranked eleventh. And a binary grounded/ungrounded verdict on a ten-claim answer treats nine supported claims plus one invented deadline the same as total fabrication — or, with a lenient judge, waves it through entirely. Each blind spot corresponds to a question the triad does not ask, so the fix is additional measurements, not a better triad judge.

## Formal framework

Decompose an answer into atomic claims $c_1,\dots,c_m$ and label each as supported, contradicted, or unsupported by the retrieved context $C$:

$$\text{groundedness} = \frac{|\{c_i : C \models c_i\}|}{m}, \qquad \text{contradiction rate} = \frac{|\{c_i : C \models \neg c_i\}|}{m}$$

Weight claims by criticality $w_i$ when one wrong number outweighs five harmless sentences: $\sum_i w_i \mathbb{1}[C \models c_i] / \sum_i w_i$. Context recall needs a reference set of gold evidence $G$ (documents or facts required to answer):

$$\text{context recall} = \frac{|G \cap C|}{|G|}, \qquad \text{context precision} = \frac{|\{c \in C : c \text{ useful}\}|}{|C|}$$

Correctness compares the answer's claims with reference facts $F$ independent of retrieval: the share of claims entailed by $F$, with contradicted claims counted separately because confident wrongness is worse than omission. The four quantities diagnose different repairs: low recall points at chunking, embeddings, or query rewriting; high groundedness with low correctness points at corpus quality, freshness, or access control; high recall with low groundedness points at generation ignoring or over-extending context; low answer relevance with everything else green points at prompt or intent handling. Report the joint distribution, not just means: the dangerous cell is groundedness high *and* correctness low, which averages conceal.

## Diagram

```text
 question
    |
    v
 retrieval ----> context C ----> generation ----> answer
    |               |                              |
    |               |                              +-> claims c1..cm
    |               v                              |
    |        context relevance                     v
    |        context recall vs gold G      claim-level groundedness
    |        context precision             correctness vs facts F
    v                                              |
 missing evidence?                    answer relevance to question
    |
    +--> triad green + correctness red = stale/wrong corpus
         triad green + recall red      = decisive doc not retrieved
```

## Worked example (hypothetical)

Hypothetical: an HR-policy assistant is evaluated on 300 questions. Triad means look launch-ready: context relevance 0.91, groundedness 0.94, answer relevance 0.93. Adding the missing measurements changes the story. Claim decomposition finds a mean of 6.2 claims per answer with claim-level groundedness 0.88 — the binary judge had been passing answers containing one unsupported claim. Correctness against the current policy handbook is 0.81, and 11% of answers are fully grounded yet wrong because the index still contains a superseded leave policy that retrieval prefers. Context recall against gold evidence is 0.74: in a quarter of questions the exception clause never reaches the generator, so answers are relevant, grounded, and incomplete. The repair list is now specific — purge and re-index stale policy versions, add hybrid search plus a reranker to lift recall, and require citations per claim — whereas the triad alone would have shipped the system.

## Comparisons & trade-offs

| Measurement | Question it answers | Cost / requirement |
|---|---|---|
| Context relevance | Is retrieved text on-topic? | Judge only, no labels |
| Groundedness (binary) | Is the answer broadly supported? | Cheap, hides single bad claims |
| Claim-level groundedness | Which claims lack support? | Decomposition + per-claim judging |
| Context recall | Did we find the needed evidence? | Gold evidence labels |
| Correctness | Is the answer actually true? | Reference facts, freshness upkeep |
| Answer relevance | Did it address the question? | Judge only, gameable by restating |

## Failure modes & traps

- **Grounded in garbage**: stale, wrong, or unauthorised documents produce faithful, incorrect answers; corpus governance is an eval concern.
- **Recall invisibility**: scoring only retrieved chunks cannot detect missing evidence; unanswerable-looking questions may be retrieval failures.
- **Binary faithfulness**: one invented figure inside a supported paragraph passes or fails the whole answer with no localisation.
- **Judge sharing the generator's blind spot**: same-family judges accept plausible paraphrases of unsupported claims; calibrate and consider family separation.
- **Relevance gaming**: answers that restate the question with confident filler score relevant while adding no correct content.
- **Averaging away the dangerous cell**: report grounded-but-wrong and relevant-but-incomplete rates explicitly, per slice.

## Interview follow-ups

**Q1. Triad is green, users say answers are wrong. Where do you look?** Correctness versus current facts, corpus freshness, context recall against gold evidence, and claim-level support.

**Q2. Faithfulness vs correctness — why both?** Faithfulness measures loyalty to retrieved context; correctness measures truth. Their divergence diagnoses corpus problems.

**Q3. How do you measure context recall without gold labels?** Build a small gold-evidence set for critical questions, or approximate with reference answers decomposed into required facts.

**Q4. Why decompose into claims?** Localises unsupported content, enables weighted scoring by criticality, and gives engineers fixable units instead of a paragraph verdict.

**Q5. High recall, low groundedness: fix retrieval or generation?** Generation: prompt constraints, citation enforcement, smaller context, or a verification pass; retrieval is already delivering evidence.

Operationally, sequence the measurements by cost. Run the triad plus claim-level groundedness continuously on sampled production traffic, since they need no labels. Maintain correctness and context recall on a smaller, curated gold set reviewed whenever the corpus changes materially, because reference facts and gold evidence decay. Alert on the joint cells rather than the means: a rising grounded-but-wrong rate signals corpus rot, while rising relevant-but-incomplete answers signal retrieval decay, and each routes to a different owning team with a different fix.

## Mastery check

For a medical-information RAG system, define the claim decomposition, criticality weights, gold-evidence construction, and correctness reference; then state which single joint rate you would gate launch on and why the triad mean is insufficient.

## Sources

- Mahdi Habibi — https://www.linkedin.com/pulse/your-rag-triad-all-green-answers-still-wrong-mahdi-habibi-vg19e
- Primary: TruLens RAG triad; Es et al., RAGAS; Min et al., FActScore claim-level verification; Snowflake/TruLens judge benchmarks.
