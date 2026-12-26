---
title: Testing (unit, integration, eval tests)
group: TRACK C — AI Engineering (builder track)
order: 107
---
# Testing (unit, integration, eval tests)

> C1. Software engineering foundations [P1/L3]

## Definition

Testing for AI systems layers three kinds of checks. Unit tests verify deterministic code in isolation — parsers, validators, chunkers, scoring functions. Integration tests verify components working together — API endpoints, database and vector-store interactions, tool execution, end-to-end request paths with mocked or sandboxed models. Eval tests verify probabilistic behaviour — model output quality on curated cases against thresholds. Each layer catches failures the others cannot; AI systems need all three, wired into CI with appropriate speed and strictness per layer.

## Intuition

A model can be brilliant inside a broken system: the retriever returns nothing, the JSON parser chokes on a trailing comma, the tool call times out — users experience failure regardless of model quality. Conversely, flawless plumbing around a degrading prompt ships polished wrong answers. Testing layers map to failure classes: code correctness, system wiring, and behaviour quality. The craft is allocating effort so the cheapest test that can catch a failure is the one that runs most often.

## How it works / Formal theory

Unit tests: fast (milliseconds), deterministic, no network. Test pure logic exhaustively — text splitting, metadata extraction, prompt template rendering, output parsing and validation, retry/backoff logic with fake clocks, cost calculation. Mock model clients at the interface so unit tests never call real APIs.

Integration tests: fewer, slower, exercising real wiring with test doubles where needed — FastAPI endpoints via test client, database operations against a test instance, vector store insert/query, tool execution in sandbox, auth and error paths. Contract tests pin external API assumptions so provider changes fail loudly here rather than in production.

Eval tests: golden cases scored by deterministic checks, calibrated judges, or both, asserted against thresholds with tolerance for stochasticity. They are statistical tests, not assertions: fixed seeds/temperature where possible, paired comparisons against baselines, gate cases at zero tolerance.

```text
pyramid for AI systems:
  many unit tests        (ms each, every commit)
  fewer integration      (seconds, every PR)
  eval smoke suite       (minutes, every PR touching prompts/models)
  full eval + human      (nightly / release candidate)
flaky test policy: quarantine with owner + expiry; never ignore silently
```

Test data discipline applies throughout: fixtures versioned, factories for synthetic cases, no production PII in test data, and eval cases promoted from real failures. Coverage metrics guide unit testing of critical logic but are a means, not a target — 100% coverage of trivial code beside untested error paths is theatre.

## Diagram

```text
+--------------------------+
| Unit tests (ms)          |
+--------------------------+
              |
              v
+--------------------------+
| Integration tests        |
+--------------------------+
              |
              v
+--------------------------+
| Eval smoke suite         |
+--------------------------+
              |
              v
+--------------------------+
| Full eval + human review |
+--------------------------+
              |
              v
+--------------------------+
| Release                  |
+--------------------------+
```

## Worked example

Hypothetical: a RAG service ships three bugs in a month — a chunker splitting tables mid-row, a vector-store query returning stale documents after an index rebuild, and answer faithfulness dropping after a prompt edit. Each maps to a missing layer. Response: unit tests for chunker boundary cases including tables; an integration test that inserts, rebuilds, and queries the index asserting freshness; eval smoke suite in CI gating prompt changes on faithfulness with gate cases. Hypothetical following quarter: two of the three bug classes are caught pre-merge, and the third — a novel chunking edge — becomes a unit test the day it is found. The pyramid is built from scars, systematised.

## Comparisons & trade-offs

| Layer | Speed | Determinism | Catches | Misses |
|---|---|---|---|---|
| Unit | Milliseconds | Full | Logic, parsing, edge cases | Wiring, model behaviour |
| Integration | Seconds | Mostly | API/DB/tool wiring, contracts | Output quality |
| Eval smoke | Minutes | Statistical | Behaviour regressions, gate failures | Rare cases, deep quality |
| Full eval + human | Hours–days | Statistical/judgement | Launch-grade quality evidence | Fast feedback |
| Manual QA | Slow | Human | UX, surprise failures | Scale, repeatability |

## Failure modes & traps

- Only evals, no unit tests: model quality measured while plumbing bugs ship; failures misattributed to the model.
- Only unit tests, no evals: deterministic code perfect, prompt regression invisible until users complain.
- Mocking everything in integration tests: mocks encode your assumptions; real provider behaviour diverges silently. Contract tests plus occasional live checks.
- Flaky tests tolerated: random failures train the team to ignore red CI, including real regressions. Quarantine, fix, or delete with expiry.
- Asserting exact model text in unit tests: brittle to any model change; assert structure, schema, and properties instead.
- Test data with real PII: fixtures copied from production spreading exposure. Synthetic or redacted data only.

## Interview follow-ups

**Q1. How does testing differ for AI systems?** A third layer — eval tests for probabilistic behaviour with statistical thresholds — joins unit and integration tests for deterministic code and wiring.

**Q2. What do you unit test in a RAG system?** Chunking, parsing, metadata handling, prompt rendering, output validation, scoring logic — pure functions with mocked model/store clients.

**Q3. How do you test code that calls an LLM?** Mock the client for unit/integration tests asserting structure and error handling; eval tests separately measure real model behaviour quality.

**Q4. How do you handle flaky eval tests in CI?** Tolerance bands from measured variance, paired baselines, fixed settings, quarantine with owner/expiry for genuinely unstable cases.

**Q5. Where does coverage matter most?** Critical deterministic logic and error paths; coverage percentage alone is a weak target beside failure-class coverage across layers.

## Cheat sheet

- Three layers: unit (logic), integration (wiring), eval (behaviour quality).
- Unit: fast, deterministic, mocked models; assert properties not exact model text.
- Integration: real wiring, contract tests for external APIs.
- Eval: statistical thresholds, gate cases zero-tolerance, paired baselines.
- Pyramid cadence: unit every commit, integration+eval smoke per PR, full nightly/release.
- Flaky tests quarantined with owner and expiry — never silently ignored.
