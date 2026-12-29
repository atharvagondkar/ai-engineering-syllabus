---
title: 'Record/replay cassettes for agent tests: VCR-style gateway interception, strict-miss failures and offline deterministic CI'
group: Latest — Dec 2026 update
order: 540
---

# Record/replay cassettes for agent tests: VCR-style gateway interception, strict-miss failures and offline deterministic CI

> Agent test cassettes · AI Engineering

## Definition

A record/replay cassette system intercepts at the model/tool gateway. In record mode it wraps the real stack — explicitly including retries and the circuit breaker — and stores each request/response pair keyed by a SHA256 hash of the canonical request. In replay mode it is not a wrapper at all: a replayer class implements the gateway interface with no upstream object, serves recorded responses, and throws a strict-miss error (the seed's `CassetteMissError`, carrying cassette name and hash) when a request matches nothing. There is no fallback to the model, not even once, so CI runs the full agent loop deterministically, offline and free, and a prompt or tool-schema change fails the suite instead of being absorbed by it.

> Evidence note: seed post by Bernard Tavares, 2026-12-28; creator claims are author-claimed/unverified. Prior art credited: VCR-style HTTP cassettes in conventional testing. Hypothetical numbers are labelled.

## Boundary — what this is not

Cassettes serve recorded real responses at the gateway so deterministic agent code runs offline. They are not hand-written mocks/test doubles (0107 Testing: mock model clients at the interface, mocks encode your assumptions, snapshot tests of model output as anti-pattern), not trace replay (System Design 0485: re-executing a candidate against recorded production traces and scoring it, model still in the loop), and not eval gates (0183/0477), which score quality of new live outputs. Replay grades nothing; it removes the model so the shell can be tested. Quality needs graders and live evals paired on top.

## Intuition

Mocking the agent function tests your assumptions about the model. Calling the live model tests the provider's mood, your budget and the network, all at once, nondeterministically. Recording sits between: real responses, captured once through the real stack, then replayed forever until a human deliberately re-records. The design choice that makes it a gate rather than a cache is what happens on a miss. A cache fills itself and passes; a cassette fails and asks. Everything else — canonicalisation, sequence matching, redaction — exists to make that failure trustworthy: misses mean behaviour-relevant change, hits mean genuinely unchanged requests.

## How it works / Formal framework

- **Seam placement.** Gateway interface first choice: prompt construction, parsing, tool dispatch and state all execute; provider serialisation noise does not. HTTP-level interception (VCR.py/Betamax style) works when client code cannot change, but default matchers ignore the request body — for LLM POSTs that means prompt changes do not miss — so body matching must be canonicalised parsed JSON. Function-level mocking bypasses the code most worth testing.
- **Record through, replay below.** Record wraps retries and circuit breaker (0143) so a recorded 429-then-success sequence is real. Replay sits below those policies so they still execute against recorded failures; if the replayer replaces the whole stack, retry/breaker logic is untested. Beware recording during a provider incident: degraded behaviour becomes "expected" until re-recorded.
- **Structural no-upstream.** A replayer with no upstream object beats a `record_mode=none` flag: no env var or config typo can re-enable spend or silent passing in CI. Add egress denial in CI runners as proof, and keep record as a separate explicit mode requiring a cassette name.
- **Strict-miss error design.** Name the cassette, the request hash, and ideally the first difference against the nearest recorded request. The fix path — explicit re-record, grouped diff, review — should be one command plus reading, or developers will route around the gate.
- **Trajectory matching.** Multi-step runs match as sequences: divergence at step n fails with expected-vs-actual request diff; a recorded interaction never consumed fails (the agent stopped making a call); call count/order changes fail. Per-request hash hits alone miss trajectory regressions.
- **Streaming fidelity.** Replay assembled messages for logic tests; replay recorded chunk sequences where the SSE parser is under test. Always preserve finish reason, usage and tool-call argument fragments. Hand-make failure fixtures — mid-stream drop, malformed tool JSON, breaker-open — because cassettes only contain what actually happened.
- **Lifecycle.** Schema and canonicalisation versions, model snapshot, recorded-at, owner and expiry in every cassette; re-record on snapshot change and staleness TTL; bulk re-record without diff review is blocked. Redact secrets/PII before recording, scan cassettes in CI, safe-load YAML or prefer JSON/JSONL, treat imported cassettes as untrusted.

$$ \text{key} = \mathrm{SHA256}\big(\mathrm{canonical}(\text{model, messages, tools, params, format})\big) \qquad \text{miss} \Rightarrow \text{fail}(\text{cassette}, \text{key}) $$

$$ \text{replay} \equiv \text{gateway implementation},\ \text{upstream} = \varnothing \;\Rightarrow\; P(\text{live call in CI}) = 0 \text{ by construction} $$

## Diagram

```text
RECORD (explicit, named cassette, human present)
agent -> retries + circuit breaker -> gateway recorder -> live model/tools
                                            |
                                            v
                              cassette: hash -> response (+ metadata)

REPLAY (CI, egress denied)
agent -> retries + circuit breaker -> LLMReplayer (no upstream object)
                                            |
                          hit --------------+-------------- miss
                           |                                 |
                    recorded response              CassetteMissError
                    (sequence-checked)             (cassette name + hash)
                                                             |
                                              deliberate re-record + diff review
```

## Worked example

Hypothetical numbers, labelled as such: 240 agent tests calling the live model take 38 minutes, cost a hypothetical $41 per run and flake 6% of builds. After cassettes, the suite replays in 90 seconds at $0 with zero flakes over 200 builds. A one-word system-prompt edit produces 31 strict misses, each naming its cassette; the re-record diff shows two responses changed tool choice — caught in review. A nightly live eval on 60 golden cases separately catches a provider-side shift cassettes could not. Numbers invented; shell-proof versus model-proof separation is the lesson.

## Comparisons & trade-offs

| Approach | Wins when | Loses when |
| --- | --- | --- |
| Gateway cassettes, strict-miss | Real responses, deterministic CI, change visibility | Prompt churn makes re-record frequent; needs canonicalisation discipline |
| HTTP VCR cassettes | No client-code change possible | Default matchers ignore body; header/serialisation noise |
| Hand-written fixtures (respx-style) | Fabricated failure modes, frequent prompt change | Encodes assumptions, drifts from provider shapes |
| Function mocks / test doubles | Pure logic units | Bypasses prompt construction and parsing |
| Live calls + temperature 0/seed | Tiny suite, quality signal | Best-effort determinism, cost, keys, flake |

## Traps

- Cache-on-miss in CI: self-healing suite, silently approved prompt changes.
- Keying by test name or sequence position only: new prompt, old answer, green build.
- Recording inside the retry/breaker stack, or replaying above it, so policies never execute.
- Fuzzy matching to cut misses: masking reintroduced with extra steps.
- Committing unredacted cassettes; git history keeps the secret after the fix.
- Treating cassette-green as quality or live-behaviour proof.

## Follow-ups

**1. A prompt edit causes 300 misses. Is the design wrong?** No — the signal is working. Make the fix cheap: first-diff in the error, one re-record command, diffs grouped by cause, review sampled by risk. Noise misses mean canonicalisation/fixtures need work, not the miss policy.

**2. Why not temperature 0 plus seed?** Best-effort, not a contract: serving changes, batching and snapshot retirement still move outputs, and tests still need network, keys and tokens. Replay removes the model; sampling controls only ask it to behave.

**3. Tools live, model replayed — deterministic?** No. Tool results, clock, RNG and retrieval state are nondeterministic inputs too. Replay or fixture them at the same seam and inject clock/ids, or scope the claim explicitly.

**4. How do you test a mid-stream drop that never happened?** Hand-made fixtures beside cassettes, labelled as designed failure modes versus observed reality.

**5. What stops bulk re-record to green?** Named cassette plus reason, per-cassette diff artefact, CODEOWNERS review on cassette paths, re-record churn metric.

## Mastery check

You can implement a two-mode gateway where replay has no upstream object; prove zero network calls under egress denial; make a one-word prompt edit fail with cassette name and hash; exercise retry/breaker policy against recorded failures; fail on unused interactions and sequence divergence; and state exactly what the suite does not prove, with the live-eval pairing that restores that proof.

## Sources

- Bernard Tavares, 2026-12-28 — https://lnkd.in/p/d-EDp_pN (seed; author claims unverified)
- Raj Shrinivasan, respx fixtures vs VCR cassettes counterpoint (author-claimed) — https://www.linkedin.com/posts/rajshrinivasan_aiengineering-productionai-testingstrategy-activity-7468646664921133057-ARV5
- VCR.py on PyPI (record modes, matchers) — https://pypi.org/project/vcrpy/10.0.0/
- Anthropic, Demystifying evals for AI agents (Jan 2026) — https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents
