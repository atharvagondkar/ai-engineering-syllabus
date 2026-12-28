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

## Deep dive — derivations, edge cases and decision rules

Configuration resolution is a precedence function, and most config incidents are precedence surprises. A typical order, from strongest to weakest, is explicit constructor arguments, process environment variables, a local dotenv file, secret files, and code defaults. When the same name appears in two layers, the stronger layer silently wins, so debugging requires printing the source of each effective value with secrets redacted, not merely the value. Typing adds a second derivation: an environment variable is always a string at the operating-system boundary, and a settings model parses that string into a float, boolean, URL, or list. Boolean parsing is a notorious trap, because the string "false" is truthy in naive Python checks; a typed parser removes that class of bug by defining the accepted spellings once.

Feature flags multiply the state space combinatorially. With $n$ independent boolean flags there are $2^n$ possible behaviour combinations, and no test suite covers all of them once $n$ reaches double figures. The practical consequence is that flags must be short-lived, mutually aware where they interact, and removed after rollout, otherwise the system being tested in staging is one arbitrary point in a large space rather than the configuration customers run. Behaviour-defining values such as model name, prompt version, retrieval index, and temperature belong to the same risk class as flags: changing one changes outputs without changing code, so the change needs an owner, a reason, an evaluation result, and a revert path.

$$
\mathrm{combinations}=2^{n}, \qquad \mathrm{effective}(k)=\mathrm{value\ from\ highest\text{-}precedence\ source\ defining}\ k
$$

Hypothetical worked example: a service has $14$ live flags, hence $16{,}384$ combinations, but only the all-off legacy path and the all-on target path are tested. A new retriever flag interacts with an old reranker flag so that enabling the retriever alone doubles latency, while enabling both is fine. A staged rollout that flips flags one at a time walks through the bad intermediate state in production. The fix is not more exhaustive testing, which is impossible at that size, but reducing live flags to, say, $5$ by deleting completed rollouts, declaring the retriever and reranker as one coupled change, and canarying the exact production combination. Sensitivity is stark: each additional permanent flag doubles the untested space, while each deleted flag halves it.

Edge cases include secrets leaking through exception traces that dump settings, config values baked into container images at build time, and local dotenv files accidentally copied into deployment artefacts. Time-based values are another trap: a timeout of $30$ means seconds in one module and milliseconds in another unless the unit is in the name. Empty string versus unset matters too; an empty API key should fail validation rather than fall through to a default. Rotating a secret requires overlap, where old and new credentials are both accepted briefly, or every instance must restart in lockstep. Clock-dependent flags, such as a model switch scheduled by date, need a timezone and a test at the boundary.

Decision rules: one typed settings object, constructed once and injected, with required secrets having no defaults and numeric fields carrying range constraints. Commit an example file listing every variable with dummy values, keep real local files out of version control, and fail startup when required values are missing or malformed. Classify each setting as secret, behaviour-defining, or operational, and apply the strictest handling that fits. Give every flag an owner and an expiry date at creation, review flags older than one release cycle, and log effective non-secret config at startup so an incident responder can answer what the process believed. If a value must change faster than a deploy and affects answers, gate it like a deploy; if it never changes, consider whether it is code rather than config.

### Sources
- The Twelve-Factor App, Config: https://12factor.net/config
- Pydantic Settings documentation: https://pydantic.dev/docs/validation/2.9/concepts/pydantic_settings/

## Cheat sheet

- Code identical across environments; config supplies the differences.
- Secrets in a manager, injected at runtime; .env.example committed, .env never.
- Typed settings validated at startup; required values fail fast.
- Environment parity of shape so staging predicts production.
- Feature flags: owner + expiry + removal; behaviour config gated like deploys.
- One settings object; no scattered os.environ reads.
