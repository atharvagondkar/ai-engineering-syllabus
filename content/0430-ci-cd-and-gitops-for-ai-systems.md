---
title: CI/CD and GitOps for AI systems
group: Latest — Dec 2026 update
order: 430
---
# CI/CD and GitOps for AI systems

> L19. Cloud deployment II: AI platforms, IaC, CI/CD, FinOps & vLLM on cloud (2026)

## Definition

CI/CD for AI systems extends ordinary continuous integration/delivery with model- and prompt-specific gates: the pipeline builds code, runs unit tests, then evaluates prompts, models, and agent behaviour against golden datasets before promoting an artefact through environments. GitOps is the deployment half: the desired state of the running system (container images, config, prompt/model versions) lives in Git, and an agent such as Argo CD or Flux continuously reconciles the cluster to match. Native options include GitHub Actions, AWS CodePipeline/CodeBuild, Google Cloud Build, and Azure DevOps.

## Intuition

In classic software, if tests pass, the artefact behaves as before. In AI systems, a one-line prompt edit or a silent model upgrade can change behaviour more than a refactor — and unit tests will not notice. So the pipeline needs a quality gate with the same authority as a failing test: eval scores below threshold block promotion. GitOps adds the audit trail enterprises demand: every production change is a Git commit, reviewable and revertible, including which prompt and model version served which traffic.

## How it works / Formal theory

A reference pipeline: on pull request, lint/unit tests, prompt/config schema validation, and a fast eval subset (smoke golden set, maybe 50–100 cases) with cost/latency checks. On merge, build and sign the image, run the full eval suite (hundreds to thousands of cases, including adversarial and regression cases from past incidents), compare against the currently deployed version's scores, and promote to staging for shadow or canary traffic. GitOps then syncs the approved artefact versions — image digest, prompt version, model id — to each environment via separate Git paths or branches per environment.

```text
promote if:  eval_score_new >= eval_score_prod - epsilon   (no significant regression)
         AND safety_suite pass AND p95_latency <= SLO AND cost_per_task <= budget
statistical check: compare paired per-case scores; require CI of delta to exclude
                   a regression larger than the agreed margin (e.g. -2 points)
artefact identity: image_digest + prompt_version + model_id + eval_report_id
rollback: git revert of the environment commit; Argo CD reconciles within minutes
```

Eval economics shape design: full suites cost real model spend and minutes of wall time, so tier them — fast subset per PR, full suite per merge, nightly deep runs with fresh production-sampled cases. Non-determinism demands tolerance bands and repeated runs for borderline scores rather than single-run pass/fail. Secrets and model credentials come from the cloud secret manager via OIDC federation from the CI system, never stored as long-lived keys in the repo. Environment promotion keeps data separation: staging uses synthetic or redacted data, production eval sampling follows privacy rules.

## Diagram

```text
+--------------------------------------------------------------------+
| CI/CD and GitOps for AI systems                                    |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 1. Pipeline identity: image digest + prompt version + model id +   |
| eval report, promoted together                                     |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 2. Gates: no significant regression overall or per critical slice  |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 3. Tier evals: PR smoke (~100 cases), merge full suite, nightly    |
| deep runs                                                          |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 4. GitOps (Argo CD/Flux): Git is desired state                     |
+--------------------------------------------------------------------+
```


## Worked example

Hypothetical: an agent team's pipeline runs a 120-case smoke eval on each PR (6 minutes, hypothetical $4 in model calls) and a 1,500-case full suite on merge (35 minutes, $55). A prompt change improves average task success from 88.1% to 89.0% but regresses the billing-refund slice from 94% to 89% — the slice gate (no critical slice may drop more than 2 points) blocks promotion despite the average gain. The author fixes the refund instructions, re-runs, and the change promotes to staging, then canary at 5% production traffic with online eval sampling. GitOps records image digest, prompt v47, and model version in the production environment commit; when a later incident traces to prompt v48, rollback is a single revert, reconciled in 3 minutes, with the eval report for v47 already on file. In this hypothetical quarter, the pipeline blocks 11 regressions that code review alone would have shipped.

## Comparisons & trade-offs

| Approach | Strength | Weakness | Fit |
|---|---|---|---|
| GitHub Actions + Argo CD | Ecosystem, GitOps audit trail | You assemble eval tooling | Kubernetes estates, multi-cloud |
| CodePipeline/CodeBuild | Native AWS IAM, artefacts | AWS-centric, YAML verbosity | AWS-only shops |
| Cloud Build | Native GCP, fast, OIDC | GCP-centric | Google Cloud estates |
| Azure DevOps | Enterprise controls, boards integration | Heavier process | Microsoft-standardised orgs |
| Push-based CD (no GitOps) | Simple to start | Drift, weak audit, manual rollback | Small teams, early stage |

## Failure modes & traps

- **Eval gate without teeth**: scores reported but promotion proceeds anyway under deadline pressure; gates must block by default with explicit override audit.
- **Golden set rot**: cases no longer resemble production traffic; refresh from sampled, labelled production data on a cadence.
- **Average-only gating**: overall score rises while a critical slice (refunds, safety) regresses; gate per slice.
- **Flaky evals**: non-determinism makes the pipeline cry wolf; use tolerance bands, seeds where possible, and paired comparisons.
- **Prompt/model versions outside Git**: production behaviour cannot be reproduced or rolled back; version everything that changes behaviour.
- **Long-lived cloud keys in CI**: leaked keys compromise the estate; use OIDC federation and short-lived credentials.

## Interview follow-ups

**Q1. What is different about CI/CD for AI versus classic software?** Behaviour changes via prompts/models/data, not only code; eval gates with statistical tolerance, slice-level thresholds, and versioned prompts/models join unit tests as promotion criteria.

**Q2. How do you stop a prompt regression reaching production?** Smoke evals on PR, full golden suite on merge, per-slice gates, canary with online evals, and GitOps rollback by revert.

**Q3. Why GitOps for AI systems specifically?** The full behaviour identity — image, prompt, model, config — is one auditable, revertible commit per environment; drift between Git and cluster is detected automatically.

**Q4. Evals are slow and costly. How do you tier them?** Fast subset per PR, full suite on merge, nightly deep/adversarial runs; cache where valid, parallelise, and budget eval spend as a line item.

**Q5. How do you handle non-deterministic eval scores?** Paired per-case comparison against the incumbent, confidence intervals on the delta, tolerance margins, and re-runs for borderline results.

## Deep dive — derivations, edge cases and decision rules

### Canary detection power, derived

A canary is a statistical test, and its power is computable before deployment. To detect a change $\delta$ in success rate near baseline $a$ with conventional error rates, required samples per arm scale as $n\approx 16\,a(1-a)/\delta^2$ (roughly, for 80% power at 5% significance, two-sided). At $a=0.90$, detecting $\delta=0.02$ needs about $16\cdot0.09/0.0004=3{,}600$ sessions per arm; detecting $\delta=0.005$ needs about 57,600 — sixteen times more for a four-times-smaller effect. Canary percentage and duration follow from traffic: at $\lambda$ sessions/day and canary fraction $f$, time to a decision is $n/(f\lambda)$ days, which often argues for larger $f$ with automatic rollback over a timid 1% canary that cannot distinguish signal from noise.

$$n\approx\frac{16\,a(1-a)}{\delta^2},\qquad T_{decide}=\frac{n}{f\lambda},\qquad \text{SE}=\sqrt{\frac{a(1-a)}{n}}$$

Eval suites obey the same maths offline: a 120-case smoke suite at $a=0.9$ has SE $\approx2.7$ points, so it catches gross breakage only; slice gates need per-slice $n$, because a critical slice with 30 cases has SE near 5.5 points and will false-alarm or false-pass constantly. Sequential monitoring (always-valid p-values / SPRT) lets you peek continuously without inflating false positives, unlike repeated fixed-horizon tests.

### Second hypothetical (distinct from the worked example)

Hypothetical: a support agent serves $\lambda=40{,}000$ sessions/day at $a=0.92$ task success. The team wants to catch a $\delta=0.01$ regression: $n\approx16\cdot0.0736/0.0001\approx11{,}800$ sessions per arm. At $f=5\%$ canary (2,000 sessions/day) that is about 6 days to decide — too slow for weekly prompt iteration — while $f=25\%$ decides in about 1.2 days but exposes more users if the change is bad. Sensitivity: relaxing the detectable effect to $\delta=0.02$ quarters $n$ to about 2,950 and the 5% canary decides in ~1.5 days; pairing the canary with offline evals on 2,000 golden cases (SE $\approx0.6$ points) catches most regressions before any user exposure, reserving the canary for distribution shift the golden set cannot see. If traffic were 400 sessions/day, no canary fraction detects 1-point regressions quickly, and the honest design is bigger offline evals plus shadow deployment.

### Edge cases and failure modes

GitOps reconciles declared state, but prompts, model versions, tool schemas, retrieval indexes and feature flags are all state: if any lives outside git (portal edits, console tweaks, index rebuilds), rollback by revert is incomplete. Non-determinism breaks naive diffing — the same prompt and model can pass evals by luck, so fix seeds/temperature where possible and report confidence intervals, not point scores. Eval leakage (golden cases drifting into prompts or fine-tuning data) inflates offline scores while production stagnates; rotate held-out cases. Data migrations and index rebuilds are not revertible by git revert, so sequence them expand-contract style with backward-compatible readers. Finally, online eval judges drift too: judge-model upgrades change scores without any agent change, so version the judge and recalibrate on human-labelled samples.

### Decision rules

- If $T_{decide}$ at your canary fraction exceeds the release cadence, then raise $f$, accept a larger $\delta$, or move detection offline — do not run an underpowered canary and call it safety.
- If a critical slice has under ~200 eval cases, then treat its gate as advisory until the slice grows; SE above ~2 points makes hard gates noise.
- If a change touches prompt, model, tools or index, then it ships through the same pipeline and versioning as code, with all four recorded in the deployment commit.
- If rollback cannot restore data/index state, then require a forward-fix plan and backward-compatible migration before promotion.

### Sources

- [Argo CD — Documentation](https://argo-cd.readthedocs.io/en/stable/)
- [GitHub Docs — Using environments for deployment](https://docs.github.com/en/actions/deployment/targeting-different-environments/using-environments-for-deployment)

## Cheat sheet

- Pipeline identity: image digest + prompt version + model id + eval report, promoted together.
- Gates: no significant regression overall or per critical slice; safety, latency, cost budgets included.
- Tier evals: PR smoke (~100 cases), merge full suite, nightly deep runs.
- GitOps (Argo CD/Flux): Git is desired state; rollback = revert; drift detected continuously.
- OIDC federation for CI credentials; no long-lived keys in repos.
- Refresh golden sets from production; an eval suite is a living asset.

## Primary sources & fact-check

- [AWS docs — Amazon Bedrock AgentCore overview (Harness, Runtime, Memory, Gateway, Identity and companion services)](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/what-is-bedrock-agentcore.html)
- [Google Cloud docs — Gemini Enterprise Agent Platform, agents overview (Agent Runtime, Sessions, Memory Bank)](https://cloud.google.com/gemini-enterprise-agent-platform/agents)
- [Microsoft Learn — What is Microsoft Foundry Agent Service? (prompt, voice-based prompt and hosted agents)](https://learn.microsoft.com/en-us/azure/foundry/agents/overview)

*Checked 2026-12-26 against the primary source(s) above; vendor/protocol names, defaults and deprecations change — re-verify before relying on them in a design or interview answer.*
