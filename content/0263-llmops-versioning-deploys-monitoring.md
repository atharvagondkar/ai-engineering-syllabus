---
title: LLMOps: versioning, deploys & monitoring
group: Latest — Dec 2026 update
order: 263
---
# LLMOps: versioning, deploys & monitoring

> L5. Evals, observability & LLMOps (2026)

## Definition

LLMOps is the operational discipline for AI features in production: versioning every behaviour-determining artifact (prompts, models, retrieval config, tools, guardrails), deploying changes through shadow/canary stages with quality gates, monitoring quality, cost, latency, and drift continuously, and running incident playbooks with fast rollback when behaviour degrades. It extends DevOps/MLOps to systems whose behaviour changes when text changes and whose failures are statistical, not just crashes.

## Intuition

A prompt edit is a production deploy with blast radius equal to a code release, but teams routinely ship it like a typo fix. LLMOps closes that gap: every change is versioned, evaluated before exposure, rolled out gradually while quality metrics watch, and reversible in minutes. The monitoring half matters equally — AI features degrade silently (drift, provider changes, corpus staleness) without throwing errors, so quality itself must be a monitored signal with alerts.

## How it works / Formal theory

Versioned bundle: a release is a tuple (prompt_version, model_snapshot, retrieval_config, tool_schemas, guardrail_config, sampling_params) recorded on every trace, so any behaviour can be attributed to an exact configuration. Deploy pipeline: offline eval gates (golden/edge/adversarial suites, regression thresholds) → shadow mode (new version runs on live traffic, outputs logged not served, compared) → canary (1–5% served, quality/cost/latency/error metrics vs control) → gradual ramp → full. Rollback is a pointer flip to the previous bundle, rehearsed, not improvised.

```
release = {prompt_v, model_snapshot, retrieval_cfg, tools_v, guardrails_v, params}
gate: eval_delta >= -epsilon per slice; canary: quality/cost/latency within bounds
monitor: quality proxies (accept/edit/escalate rates, judge sampling),
         drift (input distribution, retrieval relevance, refusal rate),
         cost per task, p95 latency, error/tool-failure rates
alert -> playbook: rollback bundle / disable feature flag / route to fallback model
```

Monitoring quality without ground truth: proxy metrics (acceptance, edit distance, escalation, CSAT), sampled LLM-judge scoring of live traffic, human review queues for flagged cases, and drift detection on inputs and retrieved-context relevance. Provider risk: model aliases change, endpoints deprecate, rate limits bite — pin snapshots, maintain a tested fallback model route, and alert on provider error/latency shifts. Incident playbooks predefine responses for quality drop, cost spike, provider outage, and safety incident (guardrail breach), each with owner, first actions, and rollback criteria. Feature flags per AI capability allow disabling a misbehaving agent tool or feature without a deploy.

## Diagram

```text
  LLMOps lifecycle:
  [prompt/model/config versioned] --> [eval gate in CI]
        --> [canary deploy] --> [monitor: quality/cost/latency]
        --> [feedback -> dataset] --> next version
  rollback = repoint to previous release bundle; every artefact
  (index, adapter, prompt) versioned together
```

## Worked example

Hypothetical: a summarisation feature, weekly prompt iterations. Pipeline: PR changes prompt v22→v23; CI runs 400-case eval suite, gate requires no slice down >1 point — passes (+1.8 overall). Shadow 24h: judge-scored quality +2.1 vs v22 on live distribution, cost +3%. Canary 5% for 48h: acceptance rate 78.4% vs 76.9% control, p95 latency flat, no error change. Ramp to 100%. Two weeks later, provider silently updates the model behind the alias; sampled judge scores drop 5 points and refusal rate doubles — alert fires, on-call pins the previous snapshot (kept in config), quality restores within 30 minutes, incident review adds alias-change detection via response model-id monitoring. The system worked because versions, gates, and quality monitoring existed before the incident.

## Comparisons & trade-offs

| Practice | Prevents | Cost |
|---|---|---|
| Versioned release bundle on every trace | Unattributable behaviour | Config discipline |
| Eval gates in CI | Regressions reaching users | Suite maintenance, CI time |
| Shadow mode | Live-distribution surprises | Double inference on shadow traffic |
| Canary with quality metrics | Full-blast-radius failures | Traffic splitting, metric plumbing |
| Sampled judge monitoring | Silent quality drift | Judge cost, calibration |
| Model snapshot pinning + fallback route | Provider-change incidents | Delayed upgrades, dual testing |
| Feature flags per capability | Emergency deploys | Flag hygiene |
| Incident playbooks | Improvised response | Writing/rehearsing them |

## Failure modes & traps

- Prompt/model changes shipped without eval gates or version records; degradation discovered via user complaints.
- Canary judged on errors/latency only; quality regression sails through because nothing crashed.
- No rollback rehearsal: pointer exists, nobody has flipped it, dependencies moved on.
- Monitoring averages while a tenant/language slice collapses; slice quality metrics like evals.
- Fallback model route untested; outage day reveals prompt incompatibility.
- Drift alerts with no owner or playbook; dashboards admired, incidents unhandled.

## Interview follow-ups

**Q1. What gets versioned in an LLM release?** Prompt, model snapshot, retrieval config, tool schemas, guardrails, sampling params — as one bundle stamped on traces.

**Q2. Shadow vs canary?** Shadow runs new version on live inputs without serving outputs (safe comparison); canary serves a small percentage with quality/cost/latency gates before ramp.

**Q3. How do you monitor quality without labels?** Proxy metrics (accept/edit/escalate), sampled calibrated judges, human review queues, drift detection on inputs/retrieval/refusals — sliced by version and segment.

**Q4. Provider changes the model behind an alias. Defence?** Pin snapshots, monitor response model ids and quality proxies, alert, roll back pin, maintain tested fallback route.

**Q5. Incident playbook essentials?** Predefined triggers, owners, first actions, rollback criteria for quality drop, cost spike, outage, safety breach — rehearsed, with feature flags for instant disable.

## Deep dive — derivations, edge cases and decision rules

### Exposure is a statistical quantity

A canary limits blast radius, but it also limits how quickly harm can be detected. For a binary quality proxy such as acceptance, the standard error in the canary arm depends on canary sample size, while the number of users exposed to a defect grows linearly with traffic share and time. Release engineering balances those two quantities: enough exposure to learn, little enough that a bad bundle harms few people before rollback. Sequential monitoring complicates the arithmetic because checking a dashboard every minute and stopping on any dip inflates false alarms unless thresholds account for repeated looks.

$$
\mathrm{SE}_{\mathrm{canary}}=\sqrt{\frac{p(1-p)}{n_{\mathrm{canary}}}}, \qquad E[\mathrm{affected}]=N_{\mathrm{exposed}}\times \delta_{\mathrm{defect}}
$$

Shadow deployment removes user exposure but not cost or bias. Shadow traffic duplicates inference spend, and because shadow outputs are never acted upon, downstream effects such as user edits, tool side effects, and escalation behaviour cannot be observed. Version bundles matter because behaviour is produced by an interaction: a prompt tuned for one model snapshot may fail with a retrieval change that alters chunk order. Attributing outcomes to only the most recently changed component is therefore unreliable. Rollback also has stateful edges. Rolling back a prompt is easy; rolling back an index, migrated conversation memory, or tool schema that external systems have adopted may require compatibility shims.

### A second, quantified scenario

Imagine a drafting feature serving 240,000 requests per day with baseline acceptance $p=0.74$. A $3\%$ canary receives 7,200 requests daily, giving a standard error near $\sqrt{0.74 \times 0.26/7200}\approx0.0052$, or about half a percentage point. A genuine two-point acceptance drop is therefore visible within a day, subject to slice mix and repeated-look discipline. If the defect raises harmful-output rate by $\delta=0.02$, expected affected requests during that day are $7200 \times 0.02=144$, versus 4,800 under immediate full rollout. Sensitivity to canary size is sharp: shrinking to $0.5\%$ yields 1,200 requests, standard error about $1.27$ points, and a two-point drop becomes ambiguous, potentially extending exposure over several days. Enlarging to $10\%$ detects faster but exposes 24,000 requests before the first daily gate. The right share depends on defect severity, traffic volume, and whether automated rollback can act in minutes rather than waiting for a human review.

### Operational edge cases

Provider aliases can change model behaviour without any internal deploy, so the release bundle must record the served model identifier returned by the API, not merely the requested alias. Feature flags can leave a combinatorial maze where the tested configuration is not the one any tenant actually receives. Cached prompts, embeddings, or tool results may survive rollback and continue serving the bad behaviour. Evaluation gates trained on last month's traffic can pass a bundle that fails on a new document type or language. Alert thresholds based on global averages miss a tenant-specific outage. Fallback models may have different refusal behaviour, context limits, or tool-calling syntax, turning an outage response into a quality incident. Incident playbooks that name a rollback command but not the data owner, communications owner, and criteria for re-release tend to stall under pressure.

### Rules for promotion and rollback

- If canary sample size cannot resolve the smallest quality drop worth acting on, then extend duration or increase share explicitly instead of declaring the canary clean.
- If any critical slice drops more than two points with adequate sample size, then halt promotion even when the global average improves.
- If served model identifiers change without an internal release, then freeze promotion, run the regression suite, and treat the event as an unplanned deploy.
- If rollback has not been rehearsed within the last quarter, then do not claim a minute-level recovery objective for the next launch.
- If shadow quality improves but cost per task rises over $15\%$, then require a canary with budget alerts before full rollout.

### Sources

- [Google Site Reliability Engineering book](https://sre.google/sre-book/table-of-contents/)
- [Kubernetes Deployments documentation](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/)

## Cheat sheet

- Release bundle versioned and stamped on traces; rollback is a rehearsed pointer flip.
- Pipeline: eval gates → shadow → canary with quality metrics → ramp.
- Monitor quality proxies, drift, cost/task, latency, errors — sliced, alerted, owned.
- Pin model snapshots; tested fallback route; feature flags per capability.
- Playbooks for quality drop, cost spike, outage, safety incident.
