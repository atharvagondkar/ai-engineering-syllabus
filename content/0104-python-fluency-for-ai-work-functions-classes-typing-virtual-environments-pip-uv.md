---
title: Python fluency for AI work (functions, classes, typing, virtual environments, pip/uv, Jupyter vs scripts)
group: TRACK C — AI Engineering (builder track)
order: 104
---
# Python fluency for AI work (functions, classes, typing, virtual environments, pip/uv, Jupyter vs scripts)

> C1. Software engineering foundations [P1/L3]

## Definition

Python fluency for AI work means writing clear, typed, reproducible Python beyond notebook snippets: functions with single responsibilities, classes and dataclasses for structured data, type hints that tools can check, isolated virtual environments with pinned dependencies managed by pip or uv, and knowing when Jupyter exploration must graduate into scripts and packages. AI prototypes fail in production less from model quality than from unreproducible environments, untyped data plumbing, and notebook state nobody can rerun.

## Intuition

A notebook is a lab bench: perfect for exploration, terrible as a factory. Cells run out of order, variables hold ghosts of deleted experiments, and "it worked on my machine" usually means unpinned packages and a Python version nobody recorded. Fluency is the discipline of making AI work rerunnable by someone else — including yourself in three months — without archaeology. Types, environments, and structure are not ceremony; they are how experiments become systems.

## How it works / Formal theory

Functions first: small, pure where possible, explicit inputs and outputs, no hidden global state. Classes when state and behaviour belong together — a retriever, an eval runner, a client wrapper — and dataclasses or Pydantic models for data crossing boundaries, so malformed model output fails loudly at parsing instead of silently downstream.

Type hints plus a checker (mypy or pyright) catch the classic AI plumbing bugs: passing a list where a string belongs, Optional values used unchecked, dict keys misspelled. Modern Python typing — list[str], dict[str, float], Optional, Protocol for interfaces — documents intent in a form tools enforce.

```python
from dataclasses import dataclass

@dataclass
class EvalCase:
    id: str
    prompt: str
    expected: str
    tags: list[str]

def score_cases(cases: list[EvalCase], model: str) -> dict[str, float]:
    results: dict[str, float] = {}
    for case in cases:
        results[case.id] = judge(model, case.prompt, case.expected)
    return results
```

Environments: one virtual environment per project, dependencies declared in pyproject.toml, versions pinned in a lockfile. pip with venv and requirements files is the baseline; uv adds fast resolution, locking, and Python version management in one tool. The rule that matters is reproducibility: a fresh clone plus one command recreates the environment, in CI and on a teammate's machine, with the same package versions that produced your results.

Jupyter versus scripts: notebooks for exploration, visualisation, and narrative analysis; scripts/packages for anything scheduled, tested, deployed, or reused. The graduation path is mechanical — extract functions into modules, replace cell state with parameters and config, add a main entry point, write tests — and should happen as soon as a second person or a second run depends on the code.

## Diagram

```text
+-----------------------------+
| Python script / notebook    |
+-----------------------------+
               |
               v
+-----------------------------+
| Typed functions + classes   |
+-----------------------------+
               |
               v
+-----------------------------+
| venv + pinned deps (pip/uv) |
+-----------------------------+
               |
               v
+-----------------------------+
| Tests + lint                |
+-----------------------------+
               |
               v
+-----------------------------+
| Reproducible run            |
+-----------------------------+
```

## Worked example

Hypothetical: an eval notebook that "worked last month" now produces different scores. Investigation finds three causes: cells had been run out of order so a prompt variable held an older version, the judge library auto-upgraded and changed a default, and a data file was edited in place. The team extracts the pipeline into a package: typed dataclasses for cases, prompt templates versioned in files, pyproject.toml with uv lockfile pinning every dependency, and a CLI entry point `python -m evals.run --suite golden-v3`. Hypothetical result: reruns are bit-identical in configuration, CI runs the smoke suite on every change, and score changes now mean something changed deliberately.

## Comparisons & trade-offs

| Tool / style | Strength | Weakness | Use when |
|---|---|---|---|
| Jupyter notebook | Exploration, visualisation, narrative | Hidden state, hard to test/deploy | Analysis, prototyping, teaching |
| Scripts + modules | Reproducible, testable, schedulable | Slower to explore | Pipelines, evals, services |
| pip + venv + requirements | Universal, simple | Slower, locking is manual | Baseline projects |
| uv + pyproject + lockfile | Fast, reproducible, manages Python | Newer tool to learn | Default for new projects |
| Untyped dicts everywhere | Quick to write | Silent key/type bugs | Throwaway exploration only |
| Dataclasses/Pydantic + hints | Checked boundaries, self-documenting | Upfront structure | Anything crossing a boundary |

## Failure modes & traps

- Notebook state ghosts: results depending on cell execution order or deleted variables. Restart-and-run-all before trusting any notebook result.
- Unpinned dependencies: "works on my machine" and irreproducible evals. Lockfiles, committed to version control.
- Global mutable state in functions: hidden coupling that breaks parallelism and testing. Pass inputs explicitly.
- Dict-shaped data everywhere: misspelled keys and type confusion surfacing far from the cause. Dataclasses/Pydantic at boundaries.
- One environment for everything: package conflicts across projects, mystery breakage after an unrelated install. One venv per project.
- Secrets in notebooks: API keys committed to git inside .ipynb files. Environment variables and secret managers, always.

## Interview follow-ups

**Q1. When does a notebook become a script?** When a second person, a schedule, a test, or a deployment depends on it — extract functions, parameterise, add entry point and tests.

**Q2. Why type hints in AI code specifically?** Data plumbing between models, tools, and stores is where silent shape bugs live; hints plus a checker catch them before runtime, and document interfaces for teammates and coding agents.

**Q3. pip versus uv?** Both manage packages; uv adds fast locking and Python version management with pyproject.toml. The essential practice either way is pinned, committed, reproducible environments.

**Q4. How do you make an experiment reproducible?** Pinned environment, versioned prompts/data/config, seeded randomness where applicable, and a single command that reruns it identically in CI.

**Q5. Dataclass or dict for model outputs?** Dataclass/Pydantic at boundaries so malformed output fails at parse time with a clear error, not downstream as a mystery.

## Cheat sheet

- Small pure functions; classes for stateful components; dataclasses/Pydantic at boundaries.
- Type hints + mypy/pyright; treat checker errors as bugs, not noise.
- One venv per project; pyproject.toml + committed lockfile; uv for speed and locking.
- Notebooks explore; scripts/packages ship. Restart-and-run-all before trusting results.
- No secrets in code or notebooks; environment variables or secret manager.
- Reproducibility test: fresh clone + one command = same environment and results.
