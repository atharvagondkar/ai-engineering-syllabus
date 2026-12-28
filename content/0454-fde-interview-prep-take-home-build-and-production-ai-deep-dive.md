---
title: FDE interview prep: take-home build and production AI deep dive
group: Latest — Dec 2026 update
order: 454
---
# FDE interview prep: take-home build and production AI deep dive

> L20. Forward Deployed Engineering (FDE) syllabus (2026)

## Definition

FDE interview prep for take-home builds and production AI deep dives covers two technical components: a take-home exercise building a working agent or RAG system with evaluations and documentation, and a deep-dive discussion of a production AI system you built — architecture, failure modes, cost/latency, security, and what you would change. Assessors look for working software, eval discipline, production thinking, and honest reflection, weighted above algorithmic cleverness.

## Intuition

The take-home simulates the FDE's first build: ambiguous brief, limited time, need to show judgement about scope, quality measurement, and communication — not just code. The deep dive tests whether your production experience is real: people who operated systems know where they break, what they cost, and which decisions they regret. Preparing artefacts and numbers in advance — eval reports, architecture diagrams, cost breakdowns — separates credible candidates from narrators.

## How it works / Formal theory

Take-home structure that scores well: working system end-to-end on a narrow slice; README covering problem framing, architecture, how to run, design decisions and trade-offs, evaluation methodology with results, known limitations, and next steps; eval harness with a small golden set (30–100 cases) reporting task success/quality metrics and failure examples; sensible production touches within timebox — input validation, error handling, logging/tracing, cost awareness, basic guardrails. Timebox ruthlessly: a complete narrow system with evals beats a broad unfinished one. Demo script: 5-minute walkthrough including a failure case and how the system handles it.

```text
take-home deliverable checklist:
  [ ] runs end-to-end from README instructions in minutes
  [ ] narrow slice done well; scope decisions stated
  [ ] eval: golden set, metrics, results table, failure analysis
  [ ] architecture diagram + trade-offs + limitations + next steps
  [ ] production touches: errors, logging, guardrails, cost estimate
  [ ] demo script incl. one failure/escalation path
deep-dive preparation per past system:
  architecture, scale numbers, latency/cost per task, eval design,
  top 3 failure modes + mitigations, security/identity design,
  hardest trade-off, what you would redo
```

Deep-dive answers should quantify: requests/day, tokens and cost per task, p95 latency, eval scores before/after key changes, incident examples with detection and fix. Expect follow-ups on scaling 10x, cost reduction, security threats (prompt injection, data leakage), and model migration. Honest limitations and lessons score higher than flawless narratives.

## Diagram

```text
+--------------------------------------------------------------------+
| FDE interview prep: take-home build and production AI deep dive    |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 1. Take-home: narrow complete system + eval report + README with   |
| trade-offs/limitations                                             |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 2. Golden set 30-100 cases incl                                    |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 3. Production touches: validation, errors, logging, guardrails,    |
| cost per task                                                      |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 4. Demo includes a failure/escalation path                         |
+--------------------------------------------------------------------+
```


## Worked example

Hypothetical take-home: "Build an agent that answers questions over these 200 support documents, with citations." Strong submission: ingestion pipeline with chunking rationale, hybrid retrieval, citation-enforced answers with refusal on out-of-scope questions, golden set of 60 questions (including 10 unanswerable) showing answer accuracy 87%, citation correctness 95%, refusal precision 90%, failure analysis grouping errors into retrieval misses versus reasoning slips, cost estimate per 1,000 queries, and README limitations (no ACLs, English only, index rebuild manual). Demo shows two successes, one refusal, one failure with diagnosis. In the deep dive, the candidate discusses a past production agent: 30k tasks/day, $0.11 cost per task, p95 latency 5.8 s, eval gate design, a prompt-injection incident and the policy-layer fix, and the caching decision they would revisit. Numbers and artefacts make both halves credible.

## Comparisons & trade-offs

| Dimension | Weak signal | Strong signal |
|---|---|---|
| Scope | Broad, unfinished | Narrow, complete, decisions stated |
| Evals | None or vibes | Golden set, metrics, failure analysis |
| README | Run instructions only | Framing, trade-offs, limitations, next steps |
| Production thinking | Happy path only | Errors, logging, guardrails, cost |
| Deep dive | Feature narration | Numbers, failures, incidents, regrets |
| Demo | Scripted successes | Failure/escalation path included |

## Failure modes & traps

- **No eval report**: quality asserted, not measured; the core FDE skill unproven.
- **README neglect**: assessors cannot run or understand the system; judgement invisible.
- **Over-scoping**: half-built breadth instead of complete depth within timebox.
- **Happy-path demo**: no failure handling shown; production readiness doubted.
- **Unquantified deep dive**: no scale/cost/latency/eval numbers; experience sounds theoretical.
- **Defensiveness on limitations**: hiding weaknesses instead of analysing them.

## Interview follow-ups

**Q1. Walk through your take-home design decisions.** Problem framing, scope slice, architecture, trade-offs, eval results with failure analysis, limitations, next steps.

**Q2. How did you evaluate quality?** Golden set construction, metrics chosen and why, results, error taxonomy, what you would improve with more time.

**Q3. Deep dive: hardest production failure you owned?** Detection, impact, root cause, mitigation, eval case added, systemic fix.

**Q4. How would this scale 10x, and what breaks first?** Bottleneck analysis across model throughput, retrieval, queues, cost; specific mitigations per layer.

**Q5. Security threats to your system and defences?** Prompt injection, data leakage, tool authorisation, PII handling; layered controls outside the model.

## Deep dive — derivations, edge cases and decision rules

Take-home and production deep-dive rounds reward the same quantity: demonstrated judgement per hour of effort. Score yourself against a plausible rubric, correctness and evaluation, system design, failure analysis, cost and latency awareness, and communication, then allocate preparation time to the weakest weighted component rather than the most enjoyable. Evaluation claims need sample-size arithmetic. Accuracy $\hat{p}$ on $n$ cases has standard error $\sqrt{\hat{p}(1-\hat{p})/n}$, so $87\%$ on sixty questions carries a standard error near $4.3\%$ and a confidence interval roughly eight points wide either way; presenting that honestly, with failure categories, signals more seniority than a bare $87\%$. Cost per task derives from token counts: input and output tokens times their prices, plus retrieval and tool calls, divided by successful tasks rather than attempted ones, because failures that retry are part of the real unit cost.

$$\text{Cost per success}=\frac{\text{total spend including retries}}{\text{successful tasks}}, \qquad \mathrm{SE}=\sqrt{\frac{\hat{p}(1-\hat{p})}{n}}$$

Latency deserves the same treatment: report percentiles and where time goes, retrieval, model generation, tool calls, rather than a single average that hides the tail users actually feel.

**Second hypothetical.** Suppose, hypothetically, a take-home asks for an agent that drafts meeting actions from transcripts and files them into a task tracker. A strong submission processes forty sample transcripts, reports action-item recall of $82\%$ and precision of $88\%$ against human labels, and shows that most misses are implicit actions with no named owner. Cost works out at about $9{,}000$ input and $600$ output tokens per meeting, a few cents per meeting at typical API prices, with p95 latency of eleven seconds dominated by the model call. Sensitivity check: expanding the labelled set from forty to two hundred transcripts narrows the recall interval from roughly $\pm12$ points to $\pm5$, which may matter more to the rubric than adding a calendar integration. If the tracker write is irreversible, the design adds a confirmation step, and explaining that choice through error cost beats demonstrating autonomous filing.

Edge cases separate production experience from tutorial experience. Overfitting prompts to the provided documents, then claiming general accuracy, collapses under one follow-up question. Retrieval that ignores access control leaks documents across users, a flaw interviewers probe deliberately. Refusal behaviour is usually untested, so out-of-scope questions get confident fabrications. Demo scripts that show only successes leave the failure analysis, often the highest-weighted rubric item, to improvisation. In the deep dive, candidates who cannot recall their own system's cost, latency percentiles or worst incident sound like passengers on their own project, while candidates who invent precise numbers they never measured risk a credibility collapse when probed.

Apply allocation rules. If the take-home is time-boxed, then reserve at least a quarter of the time for evaluation, failure analysis and the README, because those sections carry disproportionate rubric weight. If your labelled set is under about fifty cases, then present intervals and categories rather than point claims. If the system takes irreversible actions, then build confirmation or undo before adding features. If you cannot state your past system's scale, unit cost, latency tail and worst failure from memory, then reconstruct them before the interview rather than hoping they are not asked. If a design choice has no named alternative you rejected, then prepare one, because the follow-up question is always why not the simpler thing.

Keep a one-page production fact sheet for every system you might discuss: scale, latency percentiles, unit cost, eval design, worst incident, and the decision you would reverse. Reviewing it before the loop prevents the vague hand-waving that deep dives are designed to expose. Where numbers were never measured, write that down too and be ready to explain what you would instrument now, which converts a gap into evidence of growth.

### Sources

- [OpenAI — Interview guide](https://openai.com/interview-guide/)
- [Anthropic — Effective context engineering for AI agents](https://www.anthropic.com/research/effective-context-engineering-for-ai-agents)

## Cheat sheet

- Take-home: narrow complete system + eval report + README with trade-offs/limitations.
- Golden set 30–100 cases incl. unanswerable/adversarial; report metrics and failures.
- Production touches: validation, errors, logging, guardrails, cost per task.
- Demo includes a failure/escalation path.
- Deep dive: quantify scale, latency, cost, evals; incidents and regrets ready.
- Honest limitations with analysis outscore flawless narratives.

One more preparation habit pays off in both components: rehearse explaining your system to a non-technical stakeholder in two minutes and to a principal engineer in ten, using the same facts at different depths. FDE interviews deliberately switch audiences mid-conversation, and candidates who can only operate at one altitude look risky for customer-facing work.
