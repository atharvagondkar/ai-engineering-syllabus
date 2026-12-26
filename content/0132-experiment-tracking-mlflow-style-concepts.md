---
title: Experiment tracking (MLflow-style concepts)
group: TRACK C — AI Engineering (builder track)
order: 132
---
# Experiment tracking (MLflow-style concepts)

> C3. Classical ML engineering [P1/L2–L3]

## Definition
Experiment tracking is the systematic recording of every modelling run: code version, data version, hyperparameters, metrics, artefacts, and environment, organised so runs can be compared, reproduced, and promoted to production. MLflow is the canonical open-source example, with tracking, model registry, and artefact storage; Weights & Biases, Neptune, and cloud equivalents follow the same concepts. It replaces the spreadsheet-and-memory system that collapses after the tenth experiment.

## Intuition
Machine-learning development is a search process, and searches need lab notebooks. Without tracking, the team cannot answer “which configuration produced the model in production, and what did we try before it?” Decisions get relitigated, good runs get lost, and regressions cannot be attributed. Tracking turns experiments from folklore into evidence: every claim about what worked points to a run with recorded data, code, and metrics.

## How it works / Formal theory
A run logs parameters (hyperparameters, feature set identifier), metrics (validation scores, possibly per epoch or fold), tags (owner, purpose, dataset), and artefacts (model file, plots, confusion matrices, feature importance). Autologging captures framework details automatically; explicit logging captures domain metrics. The model registry adds named models with versions and stages — staging, production, archived — plus approval workflows. Reproducibility requires the full tuple:
```
run = (code_commit, data_version, config, seed, environment, metrics, artefact)
```
Tracking servers store metadata in a database and artefacts in object storage. Comparisons should use identical evaluation protocols; a run scored on a different split is not comparable, so split identity belongs in the logged parameters. For LLM work, the same discipline extends to prompt versions, evaluation sets, and generation parameters.

## Diagram

```text
+---------------------------+
| Experiment run            |
+---------------------------+
              |
              v
+---------------------------+
| Log params, data, metrics |
+---------------------------+
              |
              v
+---------------------------+
| Compare runs              |
+---------------------------+
              |
              v
+---------------------------+
| Register best model       |
+---------------------------+
              |
              v
+---------------------------+
| Promote with lineage      |
+---------------------------+
```

## Worked example
Hypothetical: over three weeks a team runs 140 experiments on a default-prediction model. Tracking shows the best validation PR-AUC, 0.47, came from run 96 with target-encoded merchant features — but that run used a data snapshot later found to contain leakage. The best clean run is 0.44, and the registry promotes that artefact with its data version recorded. When production performance dips two months later, the team compares live feature distributions against the promoted run's training snapshot and identifies an upstream schema change within hours. Without tracking, both the leakage discovery and the diagnosis would have relied on memory.

## Comparisons & trade-offs
| Approach | Strength | Weakness | Fits |
|---|---|---|---|
| Spreadsheets / notebooks | Zero setup | Unsearchable, incomplete, unreproducible | First few experiments only |
| MLflow self-hosted | Open, registry included, framework-agnostic | You operate server and storage | Most teams wanting control |
| Weights & Biases | Rich visualisation, collaboration | SaaS data considerations, cost | Research-heavy teams |
| Cloud-native (Google Vertex AI / Amazon SageMaker — verify current service names/docs) | Integrated with platform | Lock-in, variable ergonomics | Already-committed cloud users |
| Git + config files only | Versions code and config | No metrics/artefact linkage | Necessary complement, not a substitute |

## Failure modes & traps
- **Logging metrics without data version,** so the winning run cannot be reproduced or audited.
- **Comparing runs across different splits or metric definitions,** producing confident but meaningless rankings.
- **Tracking only successes:** failed runs carry information about what does not work; log everything, tag intent.
- **Artefact sprawl:** every run storing full models forever; apply retention policies, keep promoted versions.
- **Secrets in parameters:** API keys or connection strings logged as config; scrub before logging.
- **Registry without discipline:** production pointing at “latest” instead of a pinned, approved version.

## Interview follow-ups
**Q1: Minimum viable tracking for a small team?** Log config, data version, code commit, seed, headline metrics, and the artefact for every run — even a disciplined folder structure beats memory.
**Q2: How does tracking help reproducibility?** It records the full tuple needed to rerun; missing any element — data, code, environment — breaks exact reproduction.
**Q3: Registry stages versus tags?** Stages or aliases give deployment a stable pointer to an approved version while experimentation continues elsewhere.
**Q4: What do you log for LLM experiments?** Prompt template version, model identifier, temperature and decoding settings, evaluation set version, and per-example outputs for error analysis.
**Q5: How do you prevent metric gaming?** Fixed evaluation protocol recorded with runs, locked test sets, and review of promoted models against clean data versions.

## Cheat sheet
- Log params, metrics, data version, code commit, seed, environment, artefacts.
- Identical evaluation protocol or runs are not comparable.
- Registry: named models, pinned versions, staged promotion, rollback.
- Log failures too; they map the search space.
- Scrub secrets; apply artefact retention.
- Tracking extends to prompts and eval sets for LLM work.

## Practical checklist
Adopt tracking from the first experiment, not after the project succeeds, because the early baseline runs are exactly the comparisons later decisions need. Agree naming conventions for experiments and tags so runs remain findable across team members. Automate logging inside the training script or pipeline rather than relying on manual entries after the fact. Review the experiment history in team meetings: patterns in failed runs often reveal data problems or unrealistic targets earlier than any single result.
Treat the tracking system as the team's memory: if a result is not recorded there with its data and code versions, it did not happen in any sense a colleague can build on.
Good tracking also shortens onboarding, because new engineers can replay the search history instead of repeating dead ends.
