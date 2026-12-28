---
title: "Judge system design: multi-family juries, escalation and verdict caching"
group: TRACK B — AI foundations, LLMs, RAG, agents & evals
order: 478
---
# Judge system design: multi-family juries, escalation and verdict caching

> B7. Evals, quality and observability [P0/L2–L3 — highest leverage]

## Definition

Judge system design treats the LLM-as-judge not as a prompt but as a production measurement system with its own architecture, versioning, ship bar, and monitoring. Its core elements are explicit rubrics with structured outputs (reasoning first, then a machine-readable verdict), reference-guided judging where gold answers exist, a jury of judges drawn from different model families so correlated biases do not masquerade as consensus, disagreement routing that sends split verdicts to stronger models or humans, cost-tiered escalation from cheap judges upward, and verdict caching keyed by hashes of input, output, rubric, and judge version. The lifecycle mirrors any production system: build a benchmark of human-labelled cases, align and calibrate the judge against it, ship the judge into the serving or CI path behind a quality bar, then monitor agreement with fresh human labels indefinitely.

## Intuition

A single judge from the same family as the generator shares its stylistic preferences and blind spots, so agreement between them is weak evidence. A jury only helps if its members err independently — three checkpoints of one family are one opinion repeated. Disagreement, usually treated as noise to average away, is actually the most informative signal in the system: it marks ambiguous rubrics, hard cases, and emerging failure modes, and it tells you exactly where expensive human attention earns its keep. Caching and tiering exist because judging everything with the strongest model is unaffordable, while judging everything cheaply is untrustworthy; the design problem is allocating judgement budget by uncertainty and stakes.

## Formal framework

Let judges $j=1,\dots,m$ produce verdicts $v_j$ with calibrated error rates. Under conditional independence given the true label, majority voting improves accuracy rapidly; with pairwise error correlation $\rho$, effective jury size shrinks toward $m_{\text{eff}} \approx m/(1+(m-1)\rho)$, which is why family diversity, different rubric framings, and varied temperatures matter more than raw count. Weight votes by calibrated reliability, e.g. $w_j \propto \log(\mathrm{TPR}_j \cdot \mathrm{TNR}_j / ((1-\mathrm{TPR}_j)(1-\mathrm{TNR}_j)))$ in the spirit of Dawid–Skene aggregation, re-estimated as calibration data refreshes. Escalation is a decision rule on jury entropy or margin: if the weighted vote margin $| \sum_j w_j v_j |$ falls below threshold $\delta$, or the case is high-stakes, route to a stronger judge or human queue; choose $\delta$ to meet a review budget $B$, i.e. escalate the fraction of cases where expected error cost exceeds review cost. Expected judging cost per case is then

$$E[C] = C_{\text{cheap}} + P(\text{escalate}) \cdot C_{\text{strong}} + P(\text{human}) \cdot C_{\text{human}}$$

and caching multiplies savings: a verdict is reused when $\text{hash}(\text{input}, \text{output}, \text{rubric version}, \text{judge version})$ matches, which is common in CI reruns and regression suites. Cache invalidation is version-driven, never time-driven alone: any rubric or judge change changes the key by construction. Judge health is monitored as agreement (kappa, TPR/TNR) against a rolling human-labelled sample, with alarms when error rates leave their calibration intervals.

## Diagram

```text
 case (input, output, rubric, reference?)
                    |
                    v
        cache lookup by content hash ----hit----> verdict
                    | miss
                    v
   cheap judge(s) -> jury across model families
                    |
            margin / agreement?
          /                       \
   clear verdict              split or high-stakes
        |                           |
        v                           v
   record verdict          stronger judge -> still split?
   + reasoning                      |
                                    v
                            human review queue
                                    |
                    labels feed recalibration + rubric fixes
```

## Worked example (hypothetical)

Hypothetical: a platform judges 50,000 answers per day for quality monitoring. A single frontier judge at $0.02 per verdict costs $1,000/day; a cheap judge at $0.002 costs $100 but shows kappa 0.58 against humans, too weak alone. The tiered design runs two cheap judges from different families on every case ($200/day); they agree on 84% of cases with kappa 0.81 against human labels on that agreed subset. The 16% split cases escalate to the frontier judge ($160/day), and the 2% where the frontier judge is also low-margin go to humans at $0.50 per label ($500/day) — still under the single-judge cost, with better measured accuracy and a daily stream of hard-case labels for recalibration. Verdict caching across CI reruns cuts eval-suite judging cost a further 35%. When a provider silently updates one cheap judge, rolling kappa on the human sample drops from 0.74 to 0.61 within two days, triggering version pinning and recalibration before bad verdicts contaminate release decisions.

## Comparisons & trade-offs

| Design element | Benefit | Cost / risk |
|---|---|---|
| Single strong judge | Simple, consistent | Expensive; family bias unchecked |
| Same-family jury | Cheap variance reduction | Correlated errors, false consensus |
| Multi-family jury | Independent errors, real consensus | Integration and calibration overhead |
| Disagreement escalation | Spends budget where uncertain | Queue latency; threshold tuning |
| Human review of splits | Gold labels on hard cases | Cost; reviewer fatigue if overused |
| Verdict caching | Large CI savings, reproducibility | Stale verdicts if keys omit versions |

## Failure modes & traps

- **Jury of clones**: multiple same-family judges agree because they share biases, not because the verdict is right.
- **Averaging away disagreement**: split verdicts are routed nowhere and the hardest cases get the least scrutiny.
- **Unstructured verdicts**: free-text scores cannot be parsed, cached, or aggregated reliably; require reasoning-then-verdict JSON.
- **Cache keys missing rubric/judge version**: old verdicts silently survive measurement changes.
- **No ship bar for the judge**: an uncalibrated judge enters the serving path and its errors become product behaviour.
- **Human queue as rubber stamp**: excessive volume or poor UX degrades reviewers into approving everything; sample and audit reviewers too.
- **Escalation threshold set by gut**: tie it to review budget and error cost, and re-tune as agreement rates shift.

## Interview follow-ups

**Q1. Design a trustworthy judge for production.** Rubric plus structured verdicts, multi-family jury, disagreement escalation to strong judge/humans, caching, calibration benchmark, drift monitoring.

**Q2. Why multi-family rather than more judges?** Error independence: correlated same-family errors cap the benefit of voting regardless of jury size.

**Q3. How do you set the escalation threshold?** From review budget and error costs: escalate lowest-margin cases until marginal accuracy gain per dollar flattens.

**Q4. What goes in the verdict cache key?** Hashes of input, output, rubric version, judge model/version, and decoding settings; any change must miss the cache.

**Q5. How do you know the judge degraded?** Rolling human-labelled sample tracking kappa and TPR/TNR against calibration intervals, alarmed like any production metric.

## Mastery check

Sketch a judge system for 20,000 daily verdicts with a $300/day budget: choose tiers, jury composition, escalation rule, cache key, and the monitoring sample size needed to detect a kappa drop of 0.1 within a week.

## Sources

- Shubham Darokar — https://www.linkedin.com/posts/shubhamdarokar_generativeai-llm-agenticai-activity-7479386814219481089-p5FS
- Shivani Virdi — https://www.linkedin.com/posts/shivanivirdi_if-i-had-to-put-an-llm-judge-in-production-activity-7535676844315078656-5Ha_
- Primary: Verga et al., replacing judges with juries (PoLL); Zheng et al., MT-Bench; Dawid & Skene (1979) rater aggregation.
