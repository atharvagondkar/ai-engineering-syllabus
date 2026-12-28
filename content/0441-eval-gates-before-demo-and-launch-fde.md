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

## Deep dive — derivations, edge cases and decision rules

An eval gate is a decision rule applied to a noisy estimate, so its threshold must account for sampling error in the golden set. An observed pass rate $\hat{p}$ on $n$ cases carries standard error $\sqrt{\hat{p}(1-\hat{p})/n}$; gating at exactly the target means a system truly at target passes only half the time, while a system two points below target can still pass on a lucky set. The defensible gate uses the lower confidence bound:

$$\text{pass if } \hat{p} - z_{1-\alpha}\sqrt{\frac{\hat{p}(1-\hat{p})}{n}} \geq p_{\text{target}},$$

or equivalently sizes $n$ so the interval is narrower than the margin that matters. At $\hat{p}=0.93$ and $n=500$, the standard error is about 1.14 points, so a 92% target with a 95% lower bound near 91.1% should not pass — the set is too small to certify the claim. Repeated trials matter for agents: if a task succeeds with probability $s$ per attempt, pass-all-$k$ reliability is $s^k$, so a demo-friendly 90% single-attempt agent is a 59% agent across five independent customer interactions, which is the number operations actually feels.

Second hypothetical: a refund-resolution agent must show at least 95% policy-correct decisions before launch. On a 400-case golden set it scores 96.0%, but the 95% lower bound is about 94.1%, below target, so the gate correctly holds. Expanding the set to 1,200 cases at the same score tightens the bound to roughly 94.9%, still short; either quality must genuinely improve or the target must be renegotiated with the risk owner. Sensitivity: if 8% of golden labels are themselves wrong — plausible where policy changed mid-year — measured accuracy caps near 92% for a perfect agent, and the team would chase a gate that label noise makes unreachable; auditing label quality is therefore part of gate design, not an afterthought.

Edge cases undermine gates quietly. Golden sets leak into prompts and few-shot examples, inflating scores without improving behaviour. Judge models share failure modes with the agent they grade, especially same-family judges rating their own style. Demo sets cherry-picked by the sponsor teach the team to optimise theatre. Distribution shift between historical cases and launch traffic — new product lines, seasonal intents — makes a passed gate stale within weeks. Safety slices are small by construction, so a zero-failure result on 40 adversarial cases bounds the failure rate only below roughly 7% at 95% confidence, a fact that must be stated rather than rounded to safe.

Decision rules: if the lower confidence bound, not the point estimate, misses the target, the gate fails or the set grows. If any zero-tolerance class — fabricated citations, policy violations, PII leakage — appears even once, block launch regardless of aggregate score. If label audit disagreement exceeds about 5%, fix labels before tuning the agent. If judge and human scores diverge by more than a pre-set margin on a calibration sample, suspend judge-based gating. If launch traffic mix differs materially from the golden set, re-weight scores by segment or collect fresh cases before expanding rollout.

Gate design should separate capability evals, which probe what the system might do next and may legitimately score below target, from regression evals, which protect behaviour already promised and must stay green. Mixing the two produces either timid launches or ignored red dashboards. Fresh production failures should enter the golden set continuously, with deduplication so that one loud incident does not swamp the distribution. Human review of a sample of judge verdicts, reported as an agreement rate alongside the gate result, keeps the measurement instrument itself under measurement. The demo then becomes a draw from the same distribution the gate certified, rather than a separate performance.

### Sources

- [Anthropic — demystifying evals for AI agents](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents)
- [OpenAI — evaluation documentation](https://platform.openai.com/docs/guides/evals)

## Cheat sheet

- Golden set: stratified real cases + adversarial, expert-labelled, agreement checked.
- Gates: numeric thresholds overall and per critical slice, fixed before running.
- Demo honesty: random/unseen cases, failures shown with mitigations.
- Launch checklist: security, logging, monitoring, rollback, escalation, training.
- Re-run gates on every model/prompt change; refresh set from production.
- Gate failure triggers fix/rescope/delay by evidence, not deadline negotiation.
