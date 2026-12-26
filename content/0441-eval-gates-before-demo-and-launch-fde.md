---
title: Eval gates before demo and launch (FDE)
group: Latest — Dec 2026 update
order: 441
---
# Eval gates before demo and launch (FDE)

> L20. Forward Deployed Engineering (FDE) syllabus (2026)

## Definition

Eval gates before demo and launch are pre-agreed quality thresholds an FDE system must pass on customer-representative data before it is shown to executives or released to users. The gate package includes a golden dataset built from real customer cases, acceptance thresholds per metric and slice, demo honesty rules (no cherry-picked examples), and a launch-readiness checklist covering security, support, rollback, and monitoring. The gate is a contract: passing it earns launch; failing it triggers fix, rescope, or delay — decided by evidence, not calendar pressure.

## Intuition

Customers have seen AI demos that dazzle and deployments that disappoint; the gap is usually selection bias in what was shown. An eval gate replaces persuasion with a shared measurement both sides trust, built from the customer's own cases, including the ugly ones. It protects the customer from buying a mirage and protects the FDE from launching into a trust-destroying failure. Paradoxically, insisting on gates accelerates deals: sponsors can defend the pilot internally with numbers.

## How it works / Formal theory

Build the golden set from production reality: sampled historical cases stratified by type, difficulty, and value, labelled with expected outputs or scoring rubrics by customer experts, plus adversarial and edge cases (missing documents, conflicting data, out-of-scope requests that must be refused or escalated). Size it for the decision: detecting whether accuracy clears a 95% threshold within ±2 points needs on the order of 450+ cases; slice-level gates need enough cases per critical slice. Metrics combine task success, field-level accuracy where structured, groundedness/faithfulness for generated text, escalation correctness, latency, and cost per case. Human labelling quality is checked with inter-rater agreement on a double-labelled subset.

```text
gate spec example:
  golden set: 500 cases, stratified; 80 adversarial; labels by 2 customer experts,
              agreement checked on 15% overlap (target kappa >= 0.75)
  thresholds: task success >= 90% overall, >= 85% per critical slice,
              groundedness >= 0.92, unsafe-action rate = 0 on adversarial set,
              p95 latency <= 8s, cost/case <= agreed budget
  demo rule: examples drawn randomly from golden set, failures shown with analysis
  launch checklist: security sign-off, monitoring/alerts, rollback, support rota,
                    training done, escalation path staffed
```

Demo honesty is a designed practice: show the system on unseen customer cases live, include a known failure and its mitigation, and report gate metrics alongside. Launch readiness extends beyond quality: access control verified, audit logging on, data retention configured, incident contacts named, and a rollback/kill switch tested. Gates re-run on every model/prompt change after launch, with the golden set refreshed from production samples so it does not fossilise.

## Diagram

```text
+--------------------------------------------------------------------+
| Eval gates before demo and launch (FDE)                            |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 1. Golden set: stratified real cases + adversarial, expert-        |
| labelled, agreement checked                                        |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 2. Gates: numeric thresholds overall and per critical slice, fixed |
| before running                                                     |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 3. Demo honesty: random/unseen cases, failures shown with          |
| mitigations                                                        |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 4. Launch checklist: security, logging, monitoring, rollback,      |
| escalation, training                                               |
+--------------------------------------------------------------------+
                                  |
  feedback: measure -> fix -> re-run (back to step 1) ----+
```


## Worked example

Hypothetical: an FDE prepares a contract-review agent for launch at a law firm. The golden set holds 520 historical contracts with partner-labelled risk flags, including 90 adversarial cases (scanned exhibits, contradictory clauses, non-English annexes). Gate thresholds: flag recall at least 92% (missing a risk is costlier than over-flagging), precision at least 80%, grounded citations on 100% of flags, zero fabricated clauses. First run: recall 94%, precision 76%, citations 98.5% — gate fails on precision and citations. The team adds a verification pass and citation enforcement; second run passes at 93.5% recall, 83% precision, 100% citations. The executive demo uses five contracts drawn at random from the set, one of which the agent partially misses; showing the miss and the escalation design is what convinces the partners. Launch proceeds with weekly eval sampling from production and a refresh of the golden set each quarter.

## Comparisons & trade-offs

| Gate element | Weak version | Strong version |
|---|---|---|
| Dataset | Hand-picked clean examples | Stratified production sample + adversarial |
| Labels | Vendor-assumed correct | Customer experts, agreement measured |
| Thresholds | "Looks good" | Pre-agreed numeric gates per slice |
| Demo | Scripted happy path | Random/unseen cases, failures shown |
| Launch check | Model quality only | Security, monitoring, rollback, support, training |
| After launch | Gate forgotten | Re-run on changes, set refreshed from production |

## Failure modes & traps

- **Cherry-picked demo**: trust collapses when production behaves differently; random-case demos prevent it.
- **Golden set too clean**: no scans, exceptions, or adversarial inputs; gate passes, launch fails.
- **Thresholds negotiated after results**: gate becomes rubber stamp; fix numbers before running.
- **Average-only metrics**: critical slice (high-value contracts) fails while overall passes.
- **Labels unvalidated**: expert disagreement hidden; the gate measures label noise.
- **Launch checklist skipped**: quality passes but no rollback, monitoring, or escalation staffing exists.

## Interview follow-ups

**Q1. Design an eval gate a customer signs off before pilot launch.** Golden set from their cases with expert labels and adversarial slice, numeric thresholds per metric/slice, demo honesty rules, launch checklist, and re-run policy on changes.

**Q2. How big should the golden set be?** Sized to the threshold decision and slice gates: hundreds of cases for ±2-point confidence, more per critical slice; refresh from production.

**Q3. Sponsor pressures you to demo before gates pass. Response?** Demo with honest framing: show current metrics, random cases including failures, and the plan to close gaps; never present ungated results as launch-ready.

**Q4. Recall or precision for risk flagging?** Recall-weighted when misses cost more, with precision floor to avoid alert fatigue; thresholds set with the customer from error costs.

**Q5. What is on the launch-readiness checklist beyond quality?** Security/access verification, audit logging, monitoring and alerts, rollback/kill switch, escalation staffing, training, support rota.

## Cheat sheet

- Golden set: stratified real cases + adversarial, expert-labelled, agreement checked.
- Gates: numeric thresholds overall and per critical slice, fixed before running.
- Demo honesty: random/unseen cases, failures shown with mitigations.
- Launch checklist: security, logging, monitoring, rollback, escalation, training.
- Re-run gates on every model/prompt change; refresh set from production.
- Gate failure triggers fix/rescope/delay by evidence, not deadline negotiation.
