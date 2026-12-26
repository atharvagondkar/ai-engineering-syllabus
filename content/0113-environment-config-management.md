---
title: Environment/config management
group: TRACK C — AI Engineering (builder track)
order: 113
---
# Environment/config management

> C1. Software engineering foundations [P1/L3]

## Definition

Environment and configuration management is the discipline of separating code from the values that vary by context — API keys, model names, endpoints, feature flags, thresholds, database URLs — and supplying them per environment (local, staging, production) through environment variables, typed config objects, and secret managers. The same build artefact runs everywhere; only configuration changes. For AI systems this includes prompt versions, model selections, and eval thresholds, which are behaviour-defining config, not constants to bury in code.

## Intuition

Hardcoded config is a landmine with a timer: the staging database URL in production code, the API key in git history, the model name that requires a deploy to change during an incident. Externalised config turns those into controlled dials — change the model by updating a value, roll back by reverting it, audit who changed what. Twelve-factor app principles captured this long ago: config in the environment, strict separation from code.

## How it works / Formal theory

Layer configuration by sensitivity and change rate. Non-secret config (model name, temperature defaults, timeouts, feature flags) in versioned files or a config service, reviewed like code. Secrets (API keys, database passwords, tokens) in a secret manager, injected at runtime, never in repositories or images. Environment variables are the delivery mechanism into the process; a typed settings object (Pydantic Settings in Python) parses and validates them at startup so missing or malformed config fails fast with a clear message, not at first request.

```python
from pydantic_settings import BaseSettings

class Settings(BaseSettings):
    model_name: str = "gpt-example"
    temperature: float = 0.2
    request_timeout_s: float = 30.0
    database_url: str            # required; from secret manager in prod
    api_key: str                 # required; never committed
    feature_new_retriever: bool = False

settings = Settings()  # fails fast at startup if required values are missing
```

Environment parity: local, staging, and production differ in values and scale, not in shape — same variables, same code paths, so staging actually predicts production. A committed .env.example documents every variable with dummy values; real .env files are gitignored and used only locally. Feature flags deserve config treatment with lifecycle discipline: flags have owners and expiry, or they accumulate into untestable combinatorial behaviour. Config changes in production are changes — logged, attributable, reversible, and for behaviour-affecting values (model, prompt version) gated like deploys with eval checks.

## Diagram

```text
+-------------------------------+
| Env vars / secret manager     |
+-------------------------------+
                |
                v
+-------------------------------+
| Typed Settings at startup     |
+-------------------------------+
                |
                v
+-------------------------------+
| Fail fast if missing          |
+-------------------------------+
                |
                v
+-------------------------------+
| Same artefact, per-env values |
+-------------------------------+
```

## Worked example

Hypothetical: an AI service hardcodes its model name and a fallback endpoint in three modules; during a provider incident, switching models requires code edits, review, and a deploy while users wait. After config refactor — typed Settings, model and endpoints from environment, secrets from the manager, flags for the new retriever — the same incident is handled by updating two config values, canarying via flag to 5% of traffic, and rolling back by reverting the value when latency disappoints. Hypothetical incident response drops from hours to minutes, and a startup validation error catches a missing database URL in staging instead of production. Config became an operational control surface instead of archaeology.

## Comparisons & trade-offs

| Approach | Change speed | Safety | Fits |
|---|---|---|---|
| Hardcoded constants | Deploy required | Poor; secrets leak risk | Truly invariant values only |
| .env files per environment | Fast locally | Medium; file handling risk | Local development |
| Env vars + typed settings | Fast, validated at startup | Good | Default for services |
| Secret manager injection | Fast, audited, rotatable | Strong | All credentials in production |
| Config service / feature flags | Runtime, gradual rollout | Good with lifecycle discipline | Behaviour switches, experiments |
| Config in database, edited by hand | Fast | Poor auditability | Rarely justified |

## Failure modes & traps

- Secrets in git, images, or logs: committed .env files and printed settings objects. Secret manager, redaction, scanning, rotation on exposure.
- Config drift between environments: staging missing variables production has, so staging success predicts nothing. Same shape everywhere; startup validation.
- Silent defaults for critical values: missing API key defaulting to a test key in production. Required fields fail fast.
- Flag accumulation: dozens of stale feature flags creating untestable combinations. Owners, expiry dates, removal as part of rollout completion.
- Unreviewed production config changes: model or prompt version swapped with no eval gate or audit trail. Treat behaviour config like deploys.
- Config scattered across modules: values read ad hoc from os.environ in twenty places. One typed settings object, injected where needed.

## Interview follow-ups

**Q1. Why separate config from code?** Same artefact across environments, fast operational changes and rollback, secrets kept out of repositories, and behaviour dials controlled without deploys.

**Q2. Where do secrets live in each environment?** Locally in gitignored .env; in production in a secret manager injected at runtime with scoped access, audit, and rotation.

**Q3. How do you validate configuration?** Typed settings object parsed at startup; required values have no defaults; malformed config fails fast before serving traffic.

**Q4. How do feature flags fit config management?** Runtime behaviour switches with owners and expiry, gradual rollout and instant rollback, removed after full launch to avoid combinatorial debt.

**Q5. Model name as config — any special care?** Yes: behaviour-defining, so changes get eval gates, canary rollout, audit logging, and instant revert like a deploy.

## Cheat sheet

- Code identical across environments; config supplies the differences.
- Secrets in a manager, injected at runtime; .env.example committed, .env never.
- Typed settings validated at startup; required values fail fast.
- Environment parity of shape so staging predicts production.
- Feature flags: owner + expiry + removal; behaviour config gated like deploys.
- One settings object; no scattered os.environ reads.
