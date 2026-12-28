---
title: Prompt/model/config versioning
group: TRACK C — AI Engineering (builder track)
order: 182
---
# Prompt/model/config versioning

## Definition
Prompt/model/config versioning treats every ingredient that determines model behaviour — system prompts, templates, few-shot examples, model identifiers, sampling parameters, tool definitions, retrieval settings — as versioned, reviewable artefacts with immutable releases. A production response should be traceable to exact versions of all of them. Without this, "the model got worse" is undebuggable folklore, because nobody can reconstruct what changed.

## Intuition
Software teams learned decades ago that unversioned code cannot be debugged, rolled back, or audited. Prompts are code — they change behaviour as surely as functions do — yet they often live in dashboards, documents, and someone's memory. Versioning them is not bureaucracy; it is the difference between bisecting a regression in an hour and arguing about it for a week.

## How it works / Formal theory
Store prompts and configs in version control or a registry with semantic versions, changelogs, owners, and review. Deployments reference immutable version ids, never "latest". Each request log records prompt version, model version, config hash, and experiment arm. Changes flow through evaluation gates before promotion, with staged rollout and instant rollback to the previous version:

```text
release = {prompt: v14, model: provider-x-2026-01, temp: 0.2,
           tools: v6, retrieval: idx-2026-01-15, schema: v3}
log per request: release_id + config_hash + trace_id
rollback = point traffic to previous release_id (no redeploy)
```

Model versions deserve special care: provider aliases like "latest" silently change behaviour; pin dated model versions and re-evaluate before upgrading. Fine-tuned artefacts bundle base model, adapter, template, and data version as one release unit. Feature flags separate deployment from release, enabling per-cohort rollout.

## Diagram

```text
  release = {prompt v14, model snapshot, temp, tools v6,
             retrieval index id, output schema v3}  --> release_id
  every request logs release_id; evals pin to release_id
  rollback = repoint traffic to previous release_id (no redeploy)
  rule: any component change = new release, never mutate in place
```

## Worked example
Hypothetical: answer quality dropped 6 points overnight. With versioning, logs showed the drop aligned exactly with prompt v23, deployed to 100% without eval because it was "just wording". Rollback to v22 restored quality in minutes; diffing showed v23 had dropped an instruction to cite sources and added an example with a wrong format. The team added a rule: prompt changes require the eval gate and 5% canary, regardless of perceived triviality — wording is behaviour.

## Comparisons & trade-offs
| Practice | Benefit | Cost |
|---|---|---|
| Prompts in git with review | Diff, blame, rollback | Slower casual tweaks |
| Registry with immutable versions | Runtime rollback, audit | Platform to build/buy |
| Pin dated model versions | Reproducibility | Manual upgrade work |
| Config hash in every log | Exact reconstruction | Log volume discipline |
| Canary by version | Safe rollout | Traffic splitting infra |

## Failure modes & traps
Prompts edited directly in production dashboards with no history. Model alias drift changing behaviour under an unchanged prompt. Sampling parameters tweaked in code without version bump. Few-shot examples containing stale facts or PII, unreviewed. Multiple services embedding copies of the same prompt, diverging silently. Eval results recorded without the versions they tested, making them incomparable. Secrets or customer data pasted into prompt templates. And rollback that requires a full redeploy, so nobody dares use it during incidents.

## Interview follow-ups
**Q: Why version prompts like code?** A: They determine behaviour; versioning enables review, eval gates, rollback, audit, and regression bisection.
**Q: What belongs in a release unit?** A: Prompt, model id, sampling config, tool definitions, retrieval index/settings, output schema — everything behaviour-affecting.
**Q: Provider model aliases — risk?** A: Silent behaviour change; pin dated versions and re-evaluate upgrades deliberately.
**Q: How do you roll back fast?** A: Immutable versions plus traffic routing by release id, no redeploy, rehearsed.
**Q: Who owns prompt changes?** A: Named owners, code-style review, eval gate evidence attached to the change.

## Implementation notes
Start lightweight: prompts in the repo, version constants in config, release id in logs — this captures most value before any platform exists. Add a registry when multiple services or non-engineers need managed rollout. Require eval evidence in change requests proportional to risk: a typo fix needs a smoke test, a behaviour change needs the full suite and canary. Keep changelogs written for future debuggers: what changed, why, expected effect, eval result. Separate environment configs (dev/staging/prod) from versioned artefacts so promotion is identical bits. Audit access to production prompt editing; treat it like production code access. Periodically inventory live versions across services to find drift and forgotten experiments. Versioning also enables honest experimentation: A/B results attach to exact releases, so wins can be reproduced and losses explained.

Versioning also enables meaningful experimentation hygiene: every A/B arm, eval run, and incident timeline references release ids, so results remain interpretable months later when the team has forgotten which prompt was live. Deprecation needs a policy too — old versions retained for rollback and audit for a defined window, then archived with their eval evidence. For regulated deployments, version history becomes part of the compliance record showing which behaviour was approved when. Treat the version registry as production infrastructure with backups and access control; losing it during an incident removes your ability to roll back or explain.

Small teams sometimes resist versioning as overhead, yet the lightweight version — prompts in the repository, a version constant, the release id in logs — takes an afternoon and pays for itself at the first regression. The expensive version is the absence of it, discovered during an incident when nobody can say what changed.

## Deep dive — derivations, edge cases and decision rules

### Content addressing makes a release a mathematical object

Versioning works when identity is derived from content rather than assigned by a human. Define a release as a tuple $R=(P,M,\theta,T,I,S)$ covering prompt, model snapshot, sampling parameters, tool definitions, retrieval index and output schema, and identify it by a hash of a canonical serialisation:

$$\mathrm{id}(R)=H(\mathrm{canon}(P)\,\|\,\mathrm{canon}(M)\,\|\,\mathrm{canon}(\theta)\,\|\,\mathrm{canon}(T)\,\|\,\mathrm{canon}(I)\,\|\,\mathrm{canon}(S))$$

Two consequences follow. First, equality is decidable: if two deployments report the same $\mathrm{id}$, they are behaviourally the same artefact up to hash collision, and with a 128-bit hash the birthday bound puts a collision probability near $n^2/2^{129}$, negligible for any realistic $n$ of releases. Second, any change, however small, produces a new identity, which is exactly the property that makes bisection possible. If a regression appeared somewhere in the last $n$ releases and the fault is monotone (once bad, stays bad until fixed), binary search over release ids finds the introducing change in $\lceil\log_2 n\rceil$ evaluations rather than $n$. Canonicalisation is where teams quietly fail: JSON key order, float formatting ($0.20$ versus $0.2$), trailing whitespace in a template and Unicode normalisation must all be pinned, or the same logical release hashes differently in different services and the identity guarantee evaporates.

### Bisecting a checkout summariser

Suppose a hypothetical order-summary feature shipped $128$ releases in a quarter and complaint rates doubled at some unknown point. Linear replay of each release against a fixed probe set costs $128$ evaluation runs; bisection needs $\lceil\log_2 128\rceil=7$. At $25$ minutes and $\$18$ of judge and inference cost per run, that is the difference between $53$ hours and under $3$ hours, and between $\$2{,}304$ and $\$126$. The search lands on a release whose only diff was temperature $0.2\to0.7$ in a config file nobody reviewed as "behaviour". Sensitivity check: if releases were weekly rather than roughly daily, $n$ drops to about $13$ and bisection saves only $9$ runs — the payoff scales with change frequency, which is precisely when teams resist the overhead. A second sensitivity runs the other way: if the fault is non-monotone, say it depends on an interaction between prompt v41 and index build I-9 that later releases masked, bisection's premise fails and the $7$-run answer can finger the wrong change; the remedy is to bisect over the tuple components separately, holding the others pinned.

### Failure shapes specific to versioned behaviour

Provider-side drift defeats pinning when the "dated" model snapshot is itself re-pointed or when safety filters behind the same identifier change; your hash is stable while behaviour moves, so periodic re-evaluation of an unchanged release is still necessary. Partial rollouts create a subtler trap: two releases live simultaneously means aggregate metrics mix populations, and a regression in a $5\%$ canary can hide inside a healthy-looking total. Secrets and customer examples embedded in few-shot prompts become permanent once committed to history; rotating them out of the current version does not remove them from old tags, so redaction requires history rewriting and credential rotation, not an edit. Rollback also has a data dimension: if release $R_{new}$ wrote records in a new schema or populated a cache with new-format entries, reverting code to $R_{old}$ may make it choke on its successor's artefacts.

### Rules for promotion and rollback

- If a change alters any element of $R$, including temperature or a single few-shot example, then it mints a new release id and goes through the same gate as a prompt rewrite.
- If the eval delta's confidence interval includes a regression larger than your tolerance (say $1$ point), then canary at $5\%$ or less rather than shipping to everyone on a point estimate.
- If rollback requires a redeploy or a data migration, then it is not a rollback mechanism; rehearse traffic repointing until it completes in under $10$ minutes.
- If a release has served no traffic for $90$ days and is not the designated fallback, then archive it with its eval evidence instead of keeping it deployable.
- If two services embed copies of one prompt, then extract it into a shared versioned artefact before the copies diverge, not after an incident proves they have.

### Sources

- [Semantic Versioning 2.0.0 specification](https://semver.org/)
- [Git documentation: git-tag](https://git-scm.com/docs/git-tag)

## Cheat sheet
- Prompts are code: version, review, eval-gate, canary, rollback.
- Release unit = prompt + model + sampling + tools + retrieval + schema.
- Pin dated model versions; aliases drift silently.
- Log release id and config hash on every request.
- Rollback by traffic routing to immutable prior version.
