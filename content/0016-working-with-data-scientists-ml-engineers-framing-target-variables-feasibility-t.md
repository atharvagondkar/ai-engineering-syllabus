---
title: Working with data scientists/ML engineers (framing target variables, feasibility, timelines)
group: TRACK B — AI foundations, LLMs, RAG, agents & evals
order: 16
---
# Working with data scientists/ML engineers (framing target variables, feasibility, timelines)

> B1. AI/ML foundations [P0/L2]

## Definition
This is the collaboration discipline between product/engineering and data science/ML engineering: translating a business decision into a target variable, features available at decision time, an evaluation metric tied to economics, and a delivery plan that accounts for label delay, data readiness, and experiment duration. Feasibility means checking signal existence, data access, latency/cost constraints, and legal/fairness limits before committing timelines.

## Intuition
Most ML project friction is framing friction. "Predict churn" is not a target variable; "probability account closes within 90 days, scored weekly, to trigger retention offers costing $20 with save value $300" is. Data scientists cannot rescue a target that does not match the decision, and product cannot plan around a model whose labels mature in six months unless that is surfaced on day one.

## How it works / Formal theory
A framing document specifies: decision and action triggered; prediction unit and timing; target definition y = g(events in (t, t+W]) with window W; features available at t (point-in-time); baseline (current rules/heuristic performance); primary metric and operating point economics (cost matrix, capacity); data sources, volume, label delay, known biases; latency/throughput/cost budgets; risks (fairness, privacy, feedback loops); experiment design; success/kill criteria. Feasibility spikes: label audit (count positives, maturity), feature availability check, quick baseline model (logistic/boosting in days) to estimate signal ceiling, leakage scan. Timeline estimation must include data access approvals, labelling, pipeline building, shadow/canary periods, and label-maturity waits — model training is often the shortest phase. Typical honest ranges: baseline in 1–2 weeks if data exists; production v1 in 6–12 weeks including pipelines and experiment; label delay can dominate everything.

Roles: data scientists own framing, experimentation, evaluation; ML engineers own pipelines, serving, reliability; product owns decision economics and adoption; domain/ops own label definitions and review capacity. Interfaces: shared framing doc, model card, experiment registry. Communication rhythm: weekly demo on real slices/error analysis, not metric theatre.

Proxy targets deserve explicit negotiation: clicks as relevance proxy, chargebacks as fraud proxy, "escalation" as dissatisfaction proxy. Each proxy has known distortion; document it and plan periodic validation against the true outcome. Uplift framing — predicting treatment effect rather than outcome — changes data requirements entirely (randomised treatment logs) and should be decided early, because observational data cannot be retrofitted into causal estimates cheaply.

## Diagram

```text
+----------------------------+
| Business decision          |
+----------------------------+
               |
               v
+----------------------------+
| Target y + window + unit   |
+----------------------------+
               |
               v
+----------------------------+
| Feasibility + data audit   |
+----------------------------+
               |
               v
+----------------------------+
| Baseline + timeline        |
+----------------------------+
               |
               v
+----------------------------+
| Ship / iterate with owners |
+----------------------------+
```

## Worked example
Hypothetical: "AI to reduce support costs." Framing workshop converts this into: predict, at ticket creation, probability ticket needs human specialist vs self-serve article resolves it; action: show article + deflection path; economics: specialist handling $18, failed deflection adds delay cost $4; threshold from cost ratio. Feasibility spike: 400k historical tickets, resolution labels available, but "resolved by article" labels exist only where articles were shown — selection bias flagged; a 5% randomised article-show exploration bucket is added to collect unbiased data. Baseline logistic model AUC 0.74 in week 2; realistic deflection gain estimated 6–9%, not the 30% in the original pitch. Timeline reset to 8 weeks including exploration data collection. The framing conversation, not modelling, created the value.

Written artefacts prevent the commonest collaboration failures. A one-page framing doc, a data-audit note, and an experiment plan — reviewed together before modelling starts — cost days and save quarters. Error-analysis reviews should include product and operations: looking at 50 concrete failures together aligns intuition faster than metric debates, and often reveals label-definition or UX fixes worth more than model gains. When estimates slip, communicate which dependency moved (data access, label maturity, capacity) rather than silently absorbing delay into quality cuts like skipping shadow mode.

## Comparisons & trade-offs
| Framing choice | Upside | Cost/risk |
|---|---|---|
| Outcome prediction (churn risk) | Simple, uses historical labels | May target unsavable users |
| Uplift prediction | Targets persuadables | Needs randomised treatment data |
| Proxy target | Fast labels, volume | Distortion vs true goal |
| True outcome target | Aligned incentives | Label delay, scarcity |
| Classification framing | Clear threshold economics | Loses magnitude information |
| Expected-value regression | Directly optimises money | Sensitive to cost estimates |

## Failure modes & traps
Committing dates before label/data audit; target variable defined by whatever column exists; success metric = AUC with no operating-point economics; data access/legal review started after modelling; no baseline, so improvement is unmeasurable; ops capacity (reviewers, retention budget) not sized for model output volume; handoff model: data science throws model over wall to engineering without serving/fallback design. Also stakeholder metric shopping after results arrive — pre-register primary metric and decision rule.

## Interview follow-ups
**Q1. First questions for a new ML request?** What decision changes, at what moment, with what action costs/capacity, what labels exist with what delay, what is the baseline?
**Q2. Estimate timeline honestly?** Audit data/labels first, spike a baseline, include pipeline + shadow/canary + label maturity; give ranges with dependencies named.
**Q3. Stakeholder wants 99% accuracy?** Translate to confusion-cell economics at operating point; show base-rate arithmetic; negotiate cost-weighted target.
**Q4. Proxy vs true target?** Use proxy for iteration speed, validate periodically against true outcome, document distortion, watch Goodhart effects.
**Q5. Data scientist vs ML engineer ownership?** DS: framing/evaluation/experiments. MLE: pipelines/serving/reliability. Shared: monitoring, error analysis, launch decisions.

## Cheat sheet
- Frame: decision, unit, timing, y=g(events in (t,t+W]), features at t, baseline, economics, capacity.
- Feasibility spike: label audit + quick baseline before committing timelines.
- Label delay and data access usually dominate schedule, not training.
- Proxy targets: document distortion, validate against true outcome.
- Pre-register metric, operating point, success/kill criteria.
