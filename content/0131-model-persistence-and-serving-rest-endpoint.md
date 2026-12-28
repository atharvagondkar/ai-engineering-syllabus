---
title: Model persistence and serving (REST endpoint)
group: TRACK C — AI Engineering (builder track)
order: 131
---
# Model persistence and serving (REST endpoint)

> C3. Classical ML engineering [P1/L2–L3]

## Definition
Model persistence is saving a trained model — including preprocessing, feature definitions, and metadata — as a versioned artefact that can be loaded later. Serving exposes that artefact through an interface, typically a REST endpoint, that accepts feature payloads, validates them, returns predictions with model version, and meets latency, throughput, and reliability targets. The gap between a notebook model and a served model is where most ML projects quietly fail.

## Intuition
A model in a notebook is a demonstration; a served model is a product with users, uptime expectations, and failure modes at 3 a.m. Persistence must capture everything needed to reproduce predictions: weights, preprocessing state, feature order, category vocabularies, library versions, and the threshold. Serving must assume inputs will be malformed, traffic will spike, and the model will sometimes be wrong — so validation, timeouts, fallbacks, and logging are part of the model, not decoration around it.

## How it works / Formal theory
Artefacts are saved with joblib/pickle for scikit-learn, native formats for XGBoost/LightGBM, ONNX for framework-neutral inference, or a model registry such as MLflow's, which adds versioning, staging, and lineage. Pickle loading executes arbitrary code, so artefacts must come only from trusted pipelines with integrity checks. The serving layer, often FastAPI, defines a request schema with Pydantic, loads the model once at startup, and exposes `/predict` and `/health` endpoints. Latency budgets decompose:
```
p95_total = network + validation + feature_fetch + inference + serialisation
```
Batching requests improves throughput for larger models; for small tabular models, per-request overhead dominates and a lean process wins. Deployment uses containers with pinned dependencies, canary or shadow releases for new versions, and rollback to the previous artefact. Every prediction logs model version, input hash or features, score, and latency, enabling drift detection and incident reconstruction. Authentication, rate limiting, and payload size caps protect the endpoint.

## Diagram

```text
+-------------------------+
| Trained model           |
+-------------------------+
             |
             v
+-------------------------+
| Serialise + version     |
+-------------------------+
             |
             v
+-------------------------+
| REST endpoint           |
+-------------------------+
             |
             v
+-------------------------+
| Validate input, predict |
+-------------------------+
             |
             v
+-------------------------+
| Log version + latency   |
+-------------------------+
```

## Worked example
Hypothetical: a churn model is served via FastAPI in a container. The pipeline artefact is 14 MB; cold start including model load is 2.8 seconds, so the orchestrator waits for `/health` before routing traffic. At 120 requests/second, p95 latency is 38 ms, of which inference is 4 ms and feature fetching from a cache is 22 ms — optimising the model further would be pointless. A canary release sends 5% of traffic to version 12; its score distribution shifts unexpectedly because a category encoding changed, the canary is halted, and version 11 continues serving. Without versioned artefacts and shadow comparison, that defect would have reached all customers.

## Comparisons & trade-offs
| Approach | Strength | Weakness | Fits |
|---|---|---|---|
| joblib/pickle artefact | Simple, exact pipeline fidelity | Version-sensitive, code-execution risk | Scikit-learn in trusted environments |
| ONNX export | Portable, fast runtimes, language-neutral | Conversion gaps for exotic steps | Cross-platform or edge serving |
| Model registry (MLflow) | Versioning, staging, lineage, approvals | Platform to operate | Teams shipping many models |
| FastAPI service | Full control, easy schemas | You own scaling and reliability | Most tabular endpoints |
| Managed endpoints (Amazon SageMaker / Google Vertex AI — verify current service names/docs) | Autoscaling, monitoring built in | Cost, platform lock-in | Teams avoiding infra work |
| Batch scoring | Cheap, simple, no latency pressure | Stale predictions | Nightly scores, reports |

## Failure modes & traps
- **Saving the model but not preprocessing,** so serving reimplements transforms and drifts from training.
- **Loading the model per request** instead of once at startup, destroying latency.
- **Unvalidated inputs:** missing fields, wrong types, or unseen categories producing silent garbage instead of 422 errors.
- **No version in responses or logs,** making incidents impossible to attribute to a release.
- **Dependency drift:** the container installs newer library versions than training used; pin everything and test artefact loading in CI.
- **No fallback:** when the endpoint or feature store fails, callers need a defined degraded behaviour, not cascading timeouts.

## Interview follow-ups
**Q1: What goes into a model artefact?** Weights, preprocessing state, feature schema and order, threshold, training data reference, library versions, and evaluation metrics.
**Q2: How do you roll out a new model safely?** Shadow mode comparing scores, then canary traffic with automated rollback on error rate or score-distribution shift.
**Q3: p95 latency is too high. Diagnose how?** Break the budget into network, validation, feature fetch, and inference; optimise the largest term, which is often feature fetching.
**Q4: Why is pickle risky?** Deserialisation executes code; only load artefacts from trusted, integrity-checked sources, or prefer ONNX/safetensors-style formats.
**Q5: Online endpoint or batch scoring?** Decide from decision timing: if a human or system acts within seconds, serve online; if actions are daily, batch is cheaper and simpler.

## Deep dive — derivations, edge cases and decision rules

**Mechanism: utilisation, not raw inference time, sets replica count.** A single-threaded replica with mean service time $S$ seconds per request can complete at most $\mu = 1/S$ requests per second. At arrival rate $\lambda$, utilisation is $\rho = \lambda S$ per replica, and queueing delay grows nonlinearly as $\rho$ approaches 1. For the simplest M/M/1 queue, mean response time is:

$$W = \frac{S}{1-\rho}, \qquad \rho = \lambda S < 1$$

At $\rho = 0.5$, response time is already $2S$; at $\rho = 0.9$ it is $10S$, before any network or feature-fetch cost. Real serving stacks are not M/M/1 — arrivals are burstier and service times vary by payload — but the shape of the curve is the lesson: running replicas near saturation converts small traffic increases into large p95/p99 latency. Little's law, $L = \lambda W$, connects the three quantities operators actually observe: concurrency $L$, throughput $\lambda$, and latency $W$. If concurrency is capped by a thread pool or connection limit, throughput is capped at $L/W$ no matter how fast the model itself is. Persistence interacts with this directly: artefact size and format determine cold-start load time, which determines how quickly autoscaling can add capacity during a spike, and whether a rolling deploy briefly halves effective capacity.

**Second worked example (hypothetical).** A pricing model receives 240 requests/second at peak. Each replica handles one request at a time with $S = 45$ ms, so $\mu = 1/0.045 \approx 22.2$ requests/second. Targeting $\rho \le 0.7$ gives usable capacity of about $15.6$ requests/second per replica, so the fleet needs $\lceil 240/15.6 \rceil = 16$ replicas. Sensitivity: if a feature change doubles service time to 90 ms, usable capacity halves to $7.8$ per replica and the requirement jumps to 31 replicas — a model change that looks harmless in a notebook doubles infrastructure cost. If instead requests are batched 8 at a time and a batch takes 120 ms, per-replica throughput rises to $8/0.12 \approx 66.7$ requests/second, or $46.7$ at $\rho = 0.7$, needing only $\lceil 240/46.7 \rceil = 6$ replicas, at the price of batch-formation waiting time added to every request. If peak traffic grows 50% to 360 requests/second with the original design, replicas rise to $\lceil 360/15.6 \rceil = 24$. The decision is therefore not "is inference fast?" but which combination of batching delay, utilisation headroom, and replica count meets the latency budget at peak.

**Edge cases and failure modes.** Pickle/joblib artefacts execute arbitrary code on load and break across library versions; an artefact that loads in staging may fail or silently change behaviour after a scikit-learn upgrade. Feature order or category-vocabulary drift between training and serving produces plausible-looking but wrong scores — the most dangerous failure because nothing errors. Unseen categories, nulls in fields that were never null in training, and extreme values outside the training range each need an explicit policy, not an exception or silent imputation. Health checks that only test process liveness route traffic to replicas whose model failed to load. Timeouts without circuit breakers let a slow feature store exhaust every worker thread. Returning a score without model version makes incidents undebuggable after the fact.

**Decision rules.** Keep sustained $\rho$ at or below roughly 0.7 per replica for latency-sensitive endpoints; above 0.85, treat it as an incident precursor. Ship preprocessing inside the artefact (a single pipeline object) whenever possible, and verify artefact integrity with a checksum before load. Require `/health` to confirm the model is loaded and a smoke prediction succeeds before the replica receives traffic. Set client timeouts from the p99 budget, not from hope, and define a fallback — previous model version, rules, or a safe default score — for when the endpoint times out. Choose batch scoring when decisions tolerate hours; choose online serving only when the action must happen in seconds, because online multiplies operational cost. Roll out with shadow scoring first, then a canary of about 5% with automatic rollback on error-rate or score-distribution shift.

### Sources
- [scikit-learn model persistence documentation](https://scikit-learn.org/stable/model_persistence.html)
- [FastAPI documentation](https://fastapi.tiangolo.com/)

## Cheat sheet
- Artefact = model + preprocessing + schema + threshold + versions.
- Load once at startup; health-check before routing traffic.
- Validate inputs with schemas; fail loudly on malformed payloads.
- Log model version, score, latency, and input reference per prediction.
- Canary or shadow every release; keep rollback one step away.
- Pin dependencies; test artefact loading in the deployment image.

## Practical checklist
Define the API contract before training finishes: request fields with types and ranges, response fields including score and model version, error behaviour, and latency target. Load-test the endpoint at expected peak traffic multiplied by a safety factor, watching memory as well as latency, since model servers often fail by exhausting RAM under concurrency. Write a runbook covering rollback, artefact corruption, feature-store outage, and the degraded-mode decision callers should make. Review prediction logs weekly for input drift and error patterns; serving is the beginning of model ownership, not the end of the project.
