---
title: 'Caller, proxy, callee: viewpoint-aware evidence, pod/node breakdowns and absolute-scale impact'
group: Latest — Dec 2026 update
order: 512
---
# Caller, proxy, callee: viewpoint-aware evidence, pod/node breakdowns and absolute-scale impact

> Incident / RCA agents (2026)

## Definition

Viewpoint-aware evidence means examining the same service call from three vantage points — the caller that sent it, the proxy or mesh layer that carried it (Envoy in Khoj.AI's case), and the callee that received it — before assigning blame. Each viewpoint sees a different truth: the caller sees latency and errors, the proxy sees connection behaviour, retries and its own resource limits, the callee sees the requests that actually arrived and how its instances handled them. Khoj.AI's blog highlights this as a core rigour item, alongside pod- and node-level breakdowns and judging impact at absolute scale rather than percentages alone. The classic wrong answer it prevents: caller-side latency spikes, so the agent blames the callee, when the callee is healthy and the real cause is proxy connection exhaustion, a retry storm, one bad pod, or a node under pressure. Disagreement between viewpoints is not noise to average away; it is the diagnostic signal that localises the fault.

> Evidence note: built from the Meesho Khoj.AI engineering blog (primary source) plus public LinkedIn posts paraphrased 2026-12-29. Accuracy, MTTR and hours-saved figures are author/vendor-reported and are **not comparable** across systems — ground truth, alert mix, lab vs production, and diagnosis vs remediation all differ. Worked examples are hypothetical unless a source is named.

## Intuition

Every distributed-systems engineer has been burned by one-sided telemetry. The checkout service reports payment calls timing out; payment's own dashboards look green. Both are telling the truth: requests are dying between them, or queueing in a proxy, or landing on one sick pod while the fleet average stays pretty. Averages and single viewpoints systematically hide exactly the failures that page you — partial, localised, viewpoint-dependent ones. So the investigation discipline is reconciliation: for each suspect hop, compare caller-observed errors, proxy-observed errors and callee-observed errors over the same window; compare latency percentiles per viewpoint; then break the callee down by pod and node to see whether 'the service' is sick or one instance is. Absolute scale completes the picture: a 300% error increase on a service handling 12 requests a minute is a curiosity, while a 0.4% increase on checkout at peak is a revenue incident. Percentages rank anomalies; absolute numbers rank impact, and remediation priority follows impact.

## How it works / Formal framework

- **Collect three viewpoints per hop.** Caller metrics (latency, errors, retries, timeouts), proxy metrics (connection pools, queueing, 5xx by origin, config version), callee metrics (request rate received, handler latency, saturation). Same window, same service identity, or the comparison is fiction.
- **Read disagreement patterns deterministically.** Caller errors + proxy 5xx + callee healthy points at proxy/network/config. Caller latency up + callee handler latency flat points at queueing or retries. Callee errors matching caller errors points inside the callee. Encode these as checks feeding the model, not as model guesswork.
- **Break down by pod and node.** Per-pod error/latency/restart/memory views and per-node pressure before concluding about 'the service'. One OOM-killing pod, one noisy node or one bad availability zone is a different fix from a fleet-wide regression.
- **Judge impact at absolute scale.** Report affected requests/users/orders per minute and error-budget burn alongside percentages. Rank hypotheses and remediation urgency by absolute impact; use percentages only to spot anomalies.
- **Show the reconciliation in the verdict.** The hypothesis cites which viewpoints agree, which disagree and how the disagreement localises the fault. Evidence an on-call can verify in one glance is what earns trust; a bare conclusion does not.

The quantitative spine of the decision is:

$$\text{impact}=\text{error rate}\times\text{request rate}\qquad \Delta_{\text{viewpoint}}=\text{caller errors}-\text{callee errors}\ \Rightarrow\ \text{fault between them}$$

Two quantitative habits: multiply rates by volume before ranking, and subtract viewpoints before blaming. A large caller-minus-callee error gap with a healthy proxy view implicates the network path or client behaviour; with proxy errors matching the caller, it implicates the proxy layer itself.

## Diagram

```text
Caller view: latency, errors, retries
        |
        v
Proxy view: pools, queueing, 5xx origin
        |
        v
Callee view: received rate, handler latency
        |
        v
Pod/node breakdown of the suspect
        |
        v
Reconciled verdict with absolute impact
```

## Worked example

Hypothetical worked example (illustrative numbers only). Alert: checkout p99 latency doubles, error rate up from 0.3% to 2.1% at 4,000 requests per minute — about 72 extra failed checkouts per minute, a real incident. A symptom-first agent blames the payment service, whose caller-side latency from checkout is indeed terrible. Viewpoint reconciliation tells another story: payment's callee view shows received request rate down 35%, handler latency normal, errors flat — payment is healthy and receiving less traffic. The proxy view shows connection-pool saturation and queueing on the checkout-to-payment route, beginning four minutes after a config change lowered the pool size. Pod breakdown confirms checkout pods are queueing on the pool, not CPU-bound. Verdict: proxy connection-pool config change, not payment. Remediation proposed: restore pool size, approve-first because it is a config change on a revenue path. The counterfactual matters: rolling back payment (the symptom-first answer) would have burned thirty minutes, changed nothing, and taught the memory system a false lesson. Three viewpoints and absolute impact turned a plausible wrong answer into a localised, verifiable one.

## Comparisons & trade-offs

| Approach | Strength | Weakness | When it wins |
|---|---|---|---|
| Three-viewpoint reconciliation (Khoj-style) | Localises proxy/network/partial faults; verifiable verdicts | Needs proxy telemetry and consistent service identity | Mesh/proxy architectures, revenue paths |
| Caller-side only | Simple; matches the alert | Systematically blames callees for path faults | Never as the sole evidence |
| Callee-side only | Sees handler truth | Blind to requests that never arrived | Capacity and handler debugging |
| Trace-only investigation | Per-request causality when sampled | Sampling gaps; no absolute scale; costly at volume | Complement to metrics viewpoints |

Viewpoint reconciliation costs instrumentation discipline: proxy metrics must exist, service identity must match across viewpoints, and clocks/windows must align. That cost is precisely why it differentiates — teams that pay it get localised verdicts, teams that do not get confident blame. If your proxy emits nothing, that gap is your first roadmap item, ahead of any model upgrade.

## Failure modes & traps

- Blaming the callee from caller latency alone — the canonical wrong answer this discipline exists to prevent.
- Fleet averages hiding one bad pod or node; always check the per-instance distribution before concluding about a service.
- Ranking incidents by percentage change without absolute volume, paging humans for trivia while revenue leaks quietly.
- Comparing viewpoints over different windows or mismatched service names and treating the mismatch as signal.
- Averaging disagreeing viewpoints into a mushy middle instead of reading the disagreement as localisation evidence.

## Interview follow-ups

**1. Checkout says payment is timing out; payment dashboards are green. Where do you look?**
Between them: proxy pool/queueing/5xx origin, connection behaviour, retry amplification, and per-pod views on both sides — over the same window, with absolute failed-request counts.

**2. How do you encode viewpoint reasoning so the model does not guess?**
Deterministic reconciliation checks in code produce structured findings (caller-callee error gap, proxy saturation flags, pod outliers) that the model reasons over, rather than raw series it must interpret freehand.

**3. Percentages or absolutes in the verdict?**
Both, ranked by absolutes: error rate times request rate gives affected users per minute and budget burn; percentages flag anomalies on low-volume services.

**4. What if there is no proxy layer?**
Caller and callee viewpoints plus network/connection metrics still reconcile; the missing middle view is stated as an evidence gap, and instrumentation becomes a recommendation.

**5. How does this interact with change-first?**
Changes explain timing, viewpoints explain location. The config change four minutes before pool saturation is the cause; reconciliation is how you prove the mechanism instead of correlating by clock alone.

## Mastery check

- Reconcile caller/proxy/callee evidence over aligned windows for a suspect hop.
- Encode disagreement patterns as deterministic checks feeding the agent.
- Break suspects down by pod/node and rank by absolute impact, not percentages.
- Write verdicts that show the reconciliation an on-call can verify.

## Sources

- Meesho engineering blog (primary): Khoj.AI caller/Envoy proxy/callee viewpoints, pod/node breakdowns, absolute-scale impact — https://www.meesho.io/blog/from-hypothesis-to-answer-how-we-took-khoj-ai-to-80-accuracy
- Khushal Kumar, seed explainer post on Khoj.AI — https://lnkd.in/p/dtut_Run
- Siddarth Jain (DrDroid), hypothesis tested and rejected, pod-level memory drill-down (vendor-reported) — https://www.linkedin.com/posts/siddarth-jain227_ai-debugs-a-new-k8s-issue-and-identifies-activity-7428286875485974528-U_6O
- Creator posts above are starting points, not authority: re-verify fast-changing vendor, protocol and pricing claims against primary documentation, and treat reported numbers as author claims until replicated.
