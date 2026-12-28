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

## Deep dive — derivations, edge cases and decision rules

A bake-off is a measurement exercise wrapped in a procurement decision, and both halves can be gamed — including by your own team. The scorecard half is a weighted sum over normalised metrics, $S = \sum_i w_i x_i$, applied only after must-pass gates (data handling, region, retention, security review) eliminate infeasible vendors.

$$S = \sum_i w_i x_i \quad (\text{applied only to gate-passing vendors})$$

Two disciplines keep it honest. First, normalisation anchors must be set before results arrive: mapping quality 80–95% to 0–1 versus 0–100% changes effective weights dramatically, because a metric with a narrow observed range gets amplified or muted by the anchor choice. Second, sensitivity analysis must accompany the ranking: compute how far weights would have to move to reverse the decision, and if that distance is smaller than the disagreement among stakeholders, the bake-off has not actually decided anything — gather more evidence or negotiate.

The measurement half needs the same rigour: identical private benchmark, prompts adapted only where vendor format genuinely requires it, blind scoring, load testing above expected peak, and failure injection, because vendors differ most in p99 latency under load, rate-limit behaviour, malformed-output rates and error semantics, none of which a demo reveals. Queueing makes load tests non-negotiable: waiting time scales roughly like $1/(1-\rho)$ in utilisation $\rho$, so a vendor comfortable at 70% of its rate limit (multiplier about 3.3) can be unusable at 90% (multiplier 10).

**Second worked example (hypothetical).** Vendors A and B pass all gates. Weights fixed in advance: quality 0.45, cost 0.25, latency 0.15, risk/terms 0.15. Normalised scores: A = (0.90, 0.60, 0.70, 0.80), B = (0.84, 0.85, 0.85, 0.70). Totals are $S_A = 0.405+0.150+0.105+0.120 = 0.780$ and $S_B = 0.378+0.2125+0.1275+0.105 = 0.823$, so B leads by 0.043 despite lower quality. Sensitivity: transferring weight $d$ from cost to quality changes the gap by $d\cdot[(-0.06) - (0.25)] = -0.31d$, so the ranking reverses at $d \approx 0.139$, i.e. if quality weight rises from 0.45 to about 0.59 at cost's expense. That is a plausible stakeholder disagreement, so the honest conclusion is "B wins unless quality is worth roughly 0.59 weight", and the decision meeting should argue about that number, not about whose demo felt smarter. Total cost of ownership must also price failure and exit: token spend plus integration engineering, evaluation and operations, human handling of failures, and a migration reserve covering prompt re-tuning, embedding regeneration (embeddings are not portable across vendors), fine-tune loss and re-validation. A vendor 20% cheaper per token but requiring a proprietary fine-tuning format carries an exit cost that belongs in year-one arithmetic, amortised over the contract term.

Edge cases arrive after signature. Silent model-version swaps behind an alias can regress quality overnight; contract for version pinning, deprecation notice periods and change logs, and monitor production quality with a canary eval so swaps are detected by you rather than by users. Rate limits, regional capacity and support response times are negotiated quantities that degrade exactly during your peak incident; test them and write remedies into the agreement. Subprocessor and retention-policy changes can invalidate your original compliance gate, so require notice and re-approval rights. Bake-off contamination is real: vendors given your benchmark items will, legitimately or not, optimise toward them, so hold back a sealed split for final verification and rotate items between evaluation rounds. Cherry-picked references and roadmap promises are not evidence; weight what you measured under load. Finally, single-vendor dependence converts their outage into your outage — a tested fallback, even to a weaker model, has quantifiable value in avoided downtime.

Decision rules: (1) gates before weights, weights and anchors before results, and publish the reversal thresholds with the ranking; (2) run finalists on the same sealed benchmark, blind-scored, at 1.5–2 times expected peak with failure injection, and compare effective cost per successful task rather than price per token; (3) contract for version pinning, deprecation and price-change notice, data-use and subprocessor terms, and export of prompts, logs and evaluation data; (4) keep a warm fallback vendor or open-weight deployment and rehearse switching; (5) re-run a lightweight bake-off on contract renewal, major version change, or quality drift beyond your error budget. The goal is not picking a winner once, but keeping the decision reversible and evidence-based.

### Sources
- NIST, AI Risk Management Framework: https://www.nist.gov/itl/ai-risk-management-framework
- Liang et al., Holistic Evaluation of Language Models: https://arxiv.org/abs/2211.09110

## Cheat sheet
- Gates first (compliance, data, region), weighted score second.
- Cost per success = spend / (requests × success rate); failures often dominate.
- Load test at 1.5–2× peak; report p95/p99, not averages.
- Fix weights and anchors before results; blind the scoring.
- Contract: retention, training use, version pinning, deprecation notice, exit export.
