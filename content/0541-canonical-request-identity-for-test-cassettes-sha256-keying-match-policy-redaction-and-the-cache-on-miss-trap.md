---
title: 'Canonical request identity for test cassettes: SHA256 keying, match policy, redaction and the cache-on-miss trap'
group: Latest — Dec 2026 update
order: 541
---

# Canonical request identity for test cassettes: SHA256 keying, match policy, redaction and the cache-on-miss trap

> Agent test cassettes · AI Engineering

## Definition

Canonical request identity is the specification that decides when two LLM requests are "the same" for cassette lookup: which fields enter the SHA256 key, how they are normalised, which are excluded, and how the specification itself is versioned. The hash is the easy part. SHA256 collisions are not the practical risk at cassette scale; canonicalisation disagreement is — two logically equal requests hashing differently (false miss, suite noise) or two different requests canonicalising to the same shape because fields were dropped (false hit, silent masking). Field selection is the spec; version it in every cassette header.

> Evidence note: seed post by Bernard Tavares, 2026-12-28 (SHA256 of canonical request shape, strict miss, cache-on-miss rejected); creator claims are author-claimed/unverified. Hypothetical numbers are labelled.

## Boundary — what this is not

This lesson is the identity discipline inside record/replay cassettes: recorded real responses served at the gateway so deterministic code runs offline. It is not hand-written mocks (0107), not trace replay scoring candidates against production traces (System Design 0485), and not eval-gate suite digests (0477 pins a suite by content digest; here the digest keys individual requests for replay) or deterministic context assembly (0492 makes assembly a pure function; here we canonicalise its output for identity). Cross-link those; do not restate them. And it is the opposite of cache-on-miss identity, where a miss quietly becomes a live call and a new baseline.

## Intuition

A cassette key is a claim: "this request is the one that produced that response." Key by test name and the claim is false the moment the prompt changes — the old answer replays to a new question and the test passes, the worst failure mode a test suite can have. Match raw HTTP bytes and the claim is false in the other direction: key reordering or whitespace produces misses that mean nothing, developers learn to bulk re-record, and review dies. Canonical identity is the narrow path between: every output-affecting field in, every volatile field out, one byte sequence per logical request, and a version stamp so changing the rules invalidates explicitly instead of mysteriously.

## How it works / Formal framework

- **In the key:** model snapshot id (never a floating alias — alias movement must miss), system and messages in order, tool definitions, temperature/top-p/seed/max tokens, response format/schema, stop sequences, provider-specific parameters that affect output. If it can change the answer, it is in.
- **Out or normalised:** request and trace ids, timestamps, auth headers and API keys, session/user ids that do not reach the prompt, header case and ordering, JSON key order and insignificant whitespace. Allowlist headers that matter (content type, provider version); denylist the rest.
- **Canonical form:** RFC 8785 JSON Canonicalization Scheme is the reference — object keys sorted recursively, no insignificant whitespace, ECMAScript number serialisation (`1.0` becomes `1`), minimal string escaping, UTF-8 output. A hand-rolled `sort_keys=True` dump is close but not identical across languages (number formatting, escaping, non-ASCII). JCS does not Unicode-normalise strings, so NFC versus NFD still hash differently, and it does not sort arrays — message and tool order remain semantic unless you decide otherwise.
- **The tool-order dilemma.** Tool order can affect model behaviour. Sorting tools for canonicalisation may mask a real change; not sorting false-misses when registration order is nondeterministic. The correct fix is deterministic registration order in code, then order-sensitive hashing — decide consciously and write it in the spec.
- **Volatile fields inside the prompt.** Dates, user ids and retrieved document ids embedded in prompt text change the hash every run. Fix by injecting clock and ids as test fixtures so prompts are reproducible, never by loosening the matcher until it matches everything. A matcher loose enough to ignore the date is loose enough to ignore the instruction next to it.
- **Match policy.** Exact match on canonical form is the gate. Normalised match is exact match after a specified normalisation — same thing, spec'd. Fuzzy or semantic matching reintroduces masking: a changed prompt that is "similar enough" replays the old answer. HTTP-level defaults are the cautionary tale: VCR.py and Betamax default matchers ignore the request body, so two different prompts to one endpoint replay one response unless body matching is added.
- **Versioning and staleness.** `canonicalisation_version`, cassette schema version, model snapshot, recorded-at and owner in the header. Spec change or snapshot retirement invalidates as a class, re-recorded deliberately with diff review. Staleness TTL plus a scheduled live-drift comparison bounds how long recorded behaviour is trusted.
- **Redaction and import safety.** Redact before recording: auth headers, PII in prompts, records in tool results. Scan cassettes in CI like code; git history retains a leaked secret after the file is fixed, so rotation is part of incident response. Prefer JSON/JSONL or safe YAML loading only, and treat third-party cassettes as untrusted input — cassette import has produced real audit findings such as path traversal in extraction.

$$ \text{key} = \mathrm{SHA256}\big(\mathrm{JCS}(\text{canonical request})\big) \qquad \text{hit} \iff \text{key} \in \text{cassette} \land \text{versions match} $$

$$ \text{false hit} = \text{dropped output-affecting field} \qquad \text{false miss} = \text{volatile field left in} $$

## Diagram

```text
Raw request
  model alias? -> pin snapshot id        messages + tools (order semantic)
  params, response format, stop seqs     volatile ids / timestamps / auth
              |                                        |
              v                                        v
      INCLUDE (output-affecting)              EXCLUDE / NORMALISE
              \                                        /
               v                                      v
        canonical form (RFC 8785 JCS, canonicalisation_version stamped)
                              |
                              v
                     SHA256 key -> cassette lookup
                       |                    |
                      hit                  miss
                       |                    |
              recorded response     strict-miss failure
                                    (never cache-on-miss fill)
```

## Worked example

Hypothetical numbers, labelled as such: a suite records 500 cassettes keyed by test name. A system-prompt edit changes behaviour on a hypothetical 40 requests; all 40 replay old answers and pass, and the regression ships. Re-keyed by canonical hash, the same edit misses on exactly those 40, key-reordering in a refactor misses on zero, a temperature change from 0.2 to 0.7 misses everywhere it applies, and a rotated API key still hits everywhere because auth is excluded. One cassette initially contains a planted secret in a tool result; the redaction hook strips it before write and the CI scanner proves the committed file clean. Numbers invented; hit/miss semantics are the lesson.

## Comparisons & trade-offs

| Identity scheme | Wins when | Loses when |
| --- | --- | --- |
| Canonical hash, exact match | Change visibility, deterministic CI | Needs spec discipline and versioning |
| Test-name keying | Zero implementation effort | Prompt change replays old answer and passes |
| Raw-body HTTP matching | No client change | Key order/whitespace noise, false misses |
| Default VCR/Betamax matchers | Conventional HTTP APIs | Body ignored: prompt changes never miss |
| Fuzzy/semantic matching | Fewer misses during churn | Masking returns; "similar" is not "same" |
| Cache-on-miss keying | Local iteration | Miss becomes live call plus new baseline |

## Traps

- Floating model alias in the key, so provider-side movement never misses.
- Sorting tools (or messages) for tidiness and masking a behaviour-relevant order change.
- Loosening the matcher to absorb volatile prompt fields instead of fixture-injecting clock/ids.
- Unversioned canonicalisation: a spec tweak produces mysterious mass misses, or worse, silent hits.
- Redacting after commit, or assuming YAML cassettes are safe to load from anyone.
- Treating hash strength as the security property; field selection is.

## Follow-ups

**1. Which single field omission is most dangerous?** Tool definitions or sampling params: behaviour changes while messages look identical, so diffs stay invisible. Model snapshot is a close second.

**2. `sort_keys=True` in Python — canonical enough?** Close, not identical: number formatting, string escaping and non-ASCII handling differ from JCS and across languages. If cassettes are shared across stacks, implement or adopt JCS and stamp the version.

**3. Numbers: `1` versus `1.0` versus `1e0`?** JCS serialises them identically; raw-body matching does not. Large integers beyond double precision and `-0` need explicit rules in your spec.

**4. A miss diff shows only a date changed. Fix?** Inject the clock as a fixture so the prompt is reproducible. Do not add date-stripping to the matcher; the next volatile field will be semantic.

**5. When may identity be looser?** Local exploration caches, where a human is present and nothing merges on the result. The PR gate stays exact.

## Mastery check

You can write the canonicalisation spec for one provider request — include/exclude lists with reasons, tool-order decision, number and Unicode rules, version stamp — implement hash plus first-diff, and demonstrate: prompt edit misses, key reorder hits, temperature change misses, rotated API key hits, planted secret redacted before write, and spec-version bump invalidates explicitly.

## Sources

- Bernard Tavares, 2026-12-28 — https://lnkd.in/p/d-EDp_pN (seed; author claims unverified)
- RFC 8785, JSON Canonicalization Scheme (IETF, June 2020)
- VCR.py on PyPI (matchers, record modes) — https://pypi.org/project/vcrpy/10.0.0/
- Betamax matchers documentation — https://betamax.readthedocs.io/en/latest/matchers.html
- Promptfoo caching documentation (cache-on-miss contrast) — https://www.promptfoo.dev/docs/configuration/caching/
