---
title: Prompt/model/config version attribution in traces
group: Latest — Dec 2026 update
order: 377
---
# Prompt/model/config version attribution in traces

## Definition

Version attribution is stamping every trace and span with the exact versions that produced it: prompt template version (or content hash), model requested and model snapshot actually served, harness/agent code version, retrieval index version, tool schema versions, sampling parameters, feature flags and experiment assignments. When quality, cost or latency shifts, attribution lets you bisect the change to a specific version boundary by filtering traces, instead of guessing among simultaneous changes. It is the AI-system analogue of build IDs in crash reports: without it, production behaviour is irreproducible and regressions are unassignable.

## Intuition

AI systems change along more axes than conventional software, and several axes change without you: providers update model snapshots behind stable aliases, prompts are edited in dashboards, indexes rebuild nightly, flags flip for cohorts. When Monday's answers are worse than Friday's, the candidate causes multiply. Version attribution converts that investigation from archaeology into a query: group sampled quality scores by prompt version, model snapshot and index version; the dimension along which the break aligns is your culprit. Teams skip it because everything works today; they pay for it during the first unexplained regression.

## How it works / Formal theory

What to stamp, where:

```
Root/run span:  app release, harness version, experiment/flag assignments,
                tenant/cohort, feature, config bundle version/hash
Model spans:    prompt template id+version (or hash of rendered prompt),
                requested model, served model snapshot, temperature/top_p,
                max tokens, tool schema version
Retrieval spans: index name+version, embedding model version, reranker version,
                top-k and filter parameters
Tool spans:     tool name+schema version, downstream service version if known
```

Implementation principles: versions are immutable identifiers (semantic version or content hash), never mutable labels like "latest" or "prod"; stamping happens in instrumentation libraries/harness, not by developer discipline per call site; attributes propagate to child spans and into metrics dimensions (low-cardinality versions are safe dimensions) and eval records, so offline and online data join on versions. Prompt content itself is stored by reference (template registry) with hash verification, respecting privacy — the version ID plus registry gives reproducibility without copying user data into traces. Deployment practice: canary releases differ by exactly one version dimension where possible; dashboards default to version-split views during rollouts; rollback means reverting a version pointer, and traces confirm which version actually served after rollback.

## Diagram

```text
+--------------------------------------------------------------------+
| Prompt/model/config version attribution in traces                  |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 1. Stamp prompt, served model, harness, index, tool schema, flags  |
| - immutably                                                        |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 2. Automatic stamping in harness/libraries                         |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 3. Version-split dashboards are the regression bisection tool      |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 4. Mutable labels ("latest", "prod") destroy attribution           |
+--------------------------------------------------------------------+
```


## Worked example (hypothetical)

Hypothetical: sampled quality score drops 4 points over a weekend; no application deploy occurred. Version-split analysis: prompt version constant, index version changed Saturday 02:00 (nightly rebuild with a new embedding model version — an infrastructure change nobody announced), served model snapshot constant. Slice by index version: old index 88%, new index 81%, concentrated in table-heavy documents the new embedding handles worse. Rollback to previous index version restores 88%; embedding upgrade re-enters through eval gates with a table-document slice added. Total diagnosis time with attribution: under an hour. Without it: days of prompt archaeology while users absorb the regression.

Attribution also enables controlled experimentation on AI behaviour. When prompt or model variants run as experiments, version stamps define the arms precisely and join exposure to quality, cost and latency outcomes without bespoke logging per experiment. This only works if assignment is stamped at run creation and immutable for the run's duration; mid-run flag flips that change behaviour without changing stamps poison analysis. The same stamps support incident forensics months later: given a user complaint with a timestamp, filtering traces by cohort and version reconstructs exactly what system they experienced, which matters for regulated advice, financial calculations and safety incidents where a vague recollection is not a sufficient record. Retention of version metadata should therefore outlive payload retention: small, non-sensitive, and disproportionately valuable when questions arrive late.

## Comparisons & trade-offs

| Practice | Bisection power | Overhead | Risk |
|---|---|---|---|
| No version stamping | None | Zero | Unexplainable regressions |
| App release only | Coarse | Minimal | Misses prompt/model/index changes |
| Full dimension stamping | Precise | Instrumentation discipline | Cardinality if versions explode |
| Content hashes everywhere | Exact reproducibility | Storage/privacy care | Hash without registry is opaque |

## Failure modes & traps

- **Mutable labels:** "prod prompt" edited in place destroys history. Immutable versions with pointers; edits create new versions.
- **Requested-model-only logging:** provider snapshot changes invisible. Capture served model from response metadata.
- **Partial propagation:** subagents/tools missing version attributes break joins. Stamp at harness level, inherit by default, test with fixture traces.
- **Flag/experiment omission:** cohort differences masquerade as regressions. Stamp assignments on the root span.
- **Version cardinality explosion:** per-request unique versions (timestamps as versions) ruin metric dimensions. Versions change on deploy/config events, not per request.

## Interview follow-ups

**Q: Minimum viable attribution?** A: Prompt version, served model snapshot, app/harness release, index version — stamped automatically. Add tool schema and flag dimensions as the system grows.

**Q: Prompt edited in a vendor dashboard — how do you cope?** A: Sync prompts into version control/registry, deploy by version ID, hash rendered templates in traces to detect out-of-band edits.

**Q: How does attribution interact with evals?** A: Eval records carry the same version dimensions, so offline scores and online quality join cleanly; regression gates compare version tuples, not vibes.

**Q: Rollback verification?** A: After reverting a version pointer, filter traces by timestamp and version to confirm traffic actually moved; stale caches/config propagation show up immediately.

**Q: Privacy limits?** A: Version IDs and hashes, not content. Rendered prompts with user data stay out of traces unless opt-in capture with redaction is justified.

## Cheat sheet

- Stamp prompt, served model, harness, index, tool schema, flags — immutably.
- Automatic stamping in harness/libraries; inherit to child spans.
- Version-split dashboards are the regression bisection tool.
- Mutable labels ("latest", "prod") destroy attribution; use versions/hashes.
- Join eval and production data on version tuples.

## Primary sources & fact-check

- [OpenTelemetry semantic conventions (GenAI conventions now live in their own repository; pin the version you emit)](https://opentelemetry.io/docs/specs/semconv/)

*Checked 2026-12-26 against the primary source(s) above; vendor/protocol names, defaults and deprecations change — re-verify before relying on them in a design or interview answer.*
