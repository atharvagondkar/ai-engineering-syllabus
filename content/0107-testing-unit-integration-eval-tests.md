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


## Deep dive — derivations, edge cases and decision rules

Eval tests are statistical tests wearing the clothes of assertions, and their design follows from power calculations. To detect a drop from 90% to 88% pass rate with conventional error rates (two-sided $\alpha = 0.05$, power 0.8), an unpaired comparison needs on the order of 3,800 cases per side — far more than most golden sets — while a paired comparison on identical cases, where only discordant outcomes carry information, can need several times fewer when candidates mostly agree. The practical consequence is that a 200-case smoke suite cannot certify two-point differences; it can catch five-to-ten-point collapses and gate-case violations, and pretending otherwise manufactures both false alarms and false confidence. Gate cases invert the logic: a single failure is decisive by policy, not by statistics, so their count should reflect coverage of catastrophic behaviours rather than power.

Flakiness compounds across a suite by simple probability. If each of $n$ tests independently flakes with probability $f$ per run, the chance of at least one spurious failure is $1 - (1-f)^n$. A suite of 500 tests each flaking once in a thousand runs therefore fails spuriously on about 39% of runs — enough to train a team to ignore red CI entirely, at which point the suite's real signal is also ignored. This is why flaky-test budgets are quantitative: keeping spurious suite failure under 5% with 500 tests requires per-test flake rates near $10^{-4}$, achieved by quarantining offenders with owners and expiry dates rather than rerunning until green, which also biases eval results upward by selecting lucky runs.

$$\Pr(\text{at least one flake}) = 1 - (1-f)^n, \qquad n_{\text{per side}} \approx \frac{2\,(z_{\alpha/2} + z_{\beta})^2\,\bar{p}(1-\bar{p})}{\delta^2}$$

Hypothetical sensitivity analysis: a team gates prompt changes on a 300-case eval suite with a threshold of "no more than 2 points below baseline". Baseline pass rate is 90%, so the standard error of a single run's score is $\sqrt{0.9 \times 0.1/300} \approx 1.7$ points, and the difference between two independent runs has standard error near 2.4 points — meaning an unchanged system breaches the 2-point band on roughly one run in five, purely from sampling and model stochasticity. Pairing on identical cases and fixing decoding settings shrinks the difference variance substantially; widening the band to 5 points makes false alarms rare but lets real 3-point regressions through; enlarging the suite to 1,200 cases halves the standard error and makes a 2-point band meaningful at four times the per-run cost. There is no free parameter: band width, suite size, and false-alarm rate trade against each other on a curve the team should choose from explicitly, ideally by tier — a fast wide-band smoke gate per PR and a narrow-band deep suite nightly.

Edge cases: mocks that encode your assumptions about a provider's API pass forever while the real API drifts, which contract tests or a small live-canary suite exist to catch. Test-order dependence — shared database rows, leaked environment variables, a mutated global fixture — produces failures that vanish when run alone, so randomising order in CI is a detection tool, not a nuisance. Snapshot tests of model output fail on every legitimate improvement and teach developers to bless diffs unread; asserting schema, required fields, and forbidden content survives model changes. Coverage percentages reward testing trivial getters while error paths stay bare; mutation testing, which checks whether tests kill deliberately introduced faults, measures the thing coverage only proxies, at higher compute cost. Eval cases promoted from production failures must be deduped and labelled, or one loud bug becomes thirty near-identical cases that overweight its fix.

Decision rules: place each check at the cheapest layer that can catch its failure class — pure logic in unit tests, wiring in integration tests with real components where feasible, behaviour quality in eval tests with bands derived from measured variance; mock the model client for deterministic layers and never assert exact generated text there; give every flaky test an owner and a quarantine expiry, deleting or fixing by that date; size eval suites from the smallest regression worth blocking, and state that number in the suite's documentation; and treat a newly found production bug as unfinished until a test at the appropriate layer reproduces it.

### Sources

- pytest documentation — https://docs.pytest.org/en/stable/
- Python documentation, "unittest.mock" — https://docs.python.org/3/library/unittest.mock.html

## Cheat sheet

- Three layers: unit (logic), integration (wiring), eval (behaviour quality).
- Unit: fast, deterministic, mocked models; assert properties not exact model text.
- Integration: real wiring, contract tests for external APIs.
- Eval: statistical thresholds, gate cases zero-tolerance, paired baselines.
- Pyramid cadence: unit every commit, integration+eval smoke per PR, full nightly/release.
- Flaky tests quarantined with owner and expiry — never silently ignored.
