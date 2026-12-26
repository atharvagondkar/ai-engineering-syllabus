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

## Cheat sheet
- Artefact = model + preprocessing + schema + threshold + versions.
- Load once at startup; health-check before routing traffic.
- Validate inputs with schemas; fail loudly on malformed payloads.
- Log model version, score, latency, and input reference per prediction.
- Canary or shadow every release; keep rollback one step away.
- Pin dependencies; test artefact loading in the deployment image.

## Practical checklist
Define the API contract before training finishes: request fields with types and ranges, response fields including score and model version, error behaviour, and latency target. Load-test the endpoint at expected peak traffic multiplied by a safety factor, watching memory as well as latency, since model servers often fail by exhausting RAM under concurrency. Write a runbook covering rollback, artefact corruption, feature-store outage, and the degraded-mode decision callers should make. Review prediction logs weekly for input drift and error patterns; serving is the beginning of model ownership, not the end of the project.
