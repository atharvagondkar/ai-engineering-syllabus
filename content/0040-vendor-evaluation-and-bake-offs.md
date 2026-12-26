---
title: Vendor evaluation and bake-offs
group: TRACK B — AI foundations, LLMs, RAG, agents & evals
order: 40
---
# Vendor evaluation and bake-offs

> B3. LLM and foundation-model fluency [P0/L2]

## Definition
Vendor evaluation is the structured comparison of model or platform providers against your workload, constraints, and risk appetite; a bake-off is the head-to-head empirical phase where shortlisted vendors run the same tasks, prompts, and scoring under controlled conditions. It covers quality, latency, cost, reliability, security, data handling, support, and commercial terms — not just model accuracy.

## Intuition
Buying a model API resembles hiring a contractor, not buying a laptop. The demo is the interview; the bake-off is a paid trial week with real tickets. Two vendors with similar headline quality can differ tenfold in p99 latency under load, in how they handle data retention, or in whether their rate limits survive your peak hour. The evaluation exists to surface those differences before contract signature makes them expensive.

## How it works / Formal theory
Stage 1, requirements: define workload profile (requests/day, token lengths, peak multiplier), quality bar per slice, latency SLOs (p50/p95/p99), data classification, regions, and must-pass compliance gates (SOC 2, ISO 27001, DPA, sub-processors, retention and training-use policy). Stage 2, desk shortlist of 3–5 vendors using model cards and pricing. Stage 3, bake-off: same private benchmark (300–1,000 cases), same prompts adapted only where vendor format requires, blind scoring, load test at 1.5–2× expected peak, and failure injection (timeouts, malformed output). Stage 4, weighted scorecard and total cost of ownership.

```
TCO/year = token spend + platform fees + integration eng + eval/ops + exit/migration reserve
effective cost per success = total spend / (requests x task success rate)
score = sum(w_i * normalised_metric_i), with must-pass gates applied before weighting
```

Normalise metrics to 0–1 against pre-set anchors, fix weights before seeing results, and record who set them. Include exit criteria: export of prompts, logs, fine-tunes, and embeddings; price-change notice; deprecation policy for model versions, since a silent version swap can regress quality overnight.

## Diagram

```text
+-------------------------------+
| Vendor candidates             |
+-------------------------------+
                |
                v
+-------------------------------+
| Same eval set + prompts       |
+-------------------------------+
                |
                v
+-------------------------------+
| Quality/cost/latency bake-off |
+-------------------------------+
                |
                v
+-------------------------------+
| Terms + exit review           |
+-------------------------------+
                |
                v
+-------------------------------+
| Pick + fallback vendor        |
+-------------------------------+
```

## Worked example
Hypothetical: Vendor A charges $3 per million input tokens, B charges $5. On 40M input tokens/month that is $120 versus $200. But A succeeds on 78% of tasks, B on 86%, and each failure triggers a human review costing $0.40. At 200,000 requests/month, failures are 44,000 versus 28,000, costing $17,600 versus $11,200. Effective monthly cost: A ≈ $17,720, B ≈ $11,400. The pricier token wins because failure handling dominates token spend — a common result in support and operations workloads.

## Comparisons & trade-offs
| Dimension | Cheap/fast vendor | Premium vendor | What to verify |
|---|---|---|---|
| Quality | Adequate on easy slices | Better tail/risk slices | Slice scores, not mean |
| Latency | Low p50, spiky p99 | Stable under load | Load test at peak ×2 |
| Data terms | Trains on inputs by default | Zero retention option | DPA, sub-processors |
| Lock-in | Proprietary features | Portable APIs | Export and exit clause |
| Support | Ticket queue | Named engineer, SLA | Escalation path, credits |

## Failure modes & traps
- Letting each vendor tune prompts privately on your benchmark; that measures their sales engineering, not the model.
- Scoring unblinded, so brand preference contaminates rubric judgements.
- Testing at average load only; rate limits and p99 blow up at month-end peaks.
- Comparing token price instead of cost per successful task including retries and human fallback.
- Skipping version-pinning terms: an auto-upgraded model can change behaviour mid-contract.
- Weights chosen after results arrive, rationalising the favourite.
- Ignoring data-residency and retention until legal review blocks launch.

## Practical playbook
Run the bake-off in two rounds. Round one is a screening pass on 200–300 cases with scripted prompts to eliminate vendors that fail gates or fall far behind on quality; this keeps evaluation cost and vendor management effort proportionate. Round two gives the two finalists the full benchmark, load test, security review, and a reference-call round with existing customers of similar scale. Ask references specifically about incidents, deprecation surprises, and support responsiveness during outages, because those answers rarely appear in sales material.

Score operational maturity as its own category: status page history, incident postmortems, rate-limit transparency, observability hooks (request IDs, token usage reporting, log export), and sandbox quality. A vendor whose API lacks idempotency keys, usage metering per tenant, or per-key limits will impose engineering work on you later; price that work into the scorecard explicitly as integration weeks. Also test the boring paths: key rotation, billing alerts, quota increase turnaround, and behaviour when you exceed limits — a clean 429 with retry-after headers is worth more than a slightly better model that fails silently. Finally, negotiate from evidence: slice-level results and load-test numbers give concrete leverage on price, SLA credits, and version-pinning terms, whereas negotiating from leaderboard impressions gives none.

## Interview follow-ups
**Q1: How do you stop a bake-off being gamed?** Private held-out cases, identical tasks, blind scoring, fixed weights agreed in advance, and a sealed refresh set for the finalists.
**Q2: Vendor wins quality but fails data terms. Now?** Must-pass gates precede scoring: negotiate zero-retention/regional processing or disqualify; quality cannot compensate for a compliance breach.
**Q3: How do you compare cost fairly?** Cost per successful task including retries, fallbacks, human review, and platform fees over a year, at forecast volume with growth.
**Q4: What latency numbers do you demand?** p50/p95/p99 time-to-first-token and full response at stated concurrency, measured in your region during load test, with SLA credits.
**Q5: How do you de-risk lock-in?** Abstraction layer over vendor APIs, portable prompts/evals, export rights, version deprecation notice of 90+ days, and an annual re-bake-off clause.

## Cheat sheet
- Gates first (compliance, data, region), weighted score second.
- Cost per success = spend / (requests × success rate); failures often dominate.
- Load test at 1.5–2× peak; report p95/p99, not averages.
- Fix weights and anchors before results; blind the scoring.
- Contract: retention, training use, version pinning, deprecation notice, exit export.
