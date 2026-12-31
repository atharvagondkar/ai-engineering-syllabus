---
title: 'Building the admission gate in code: evidence bundles, signed approval attestations and no-review merge tiers for agent pull requests'
group: Latest — Dec 2026 update
order: 557
---
# Building the admission gate in code: evidence bundles, signed approval attestations and no-review merge tiers for agent pull requests

> Agent engineering · AI Engineering

## Definition

An **admission gate** is the code path that decides whether an agent-generated change enters the running estate: auto-admit, sampled review, mandatory human review, or reject. Its input is not the diff alone but an **evidence bundle** — a content-addressed record binding the diff hash to test and eval results, policy version, risk tier, and the identities of the generating agent and the approver. Its output is a **signed approval attestation**: a tamper-evident statement that *this* artefact, on *this* evidence, was admitted by *this* human or policy at *this* time. Verification-loop anti-gaming (0538), review economics (0078), agent identity (0412) and audit logging (0190) cover the neighbouring controls; this lesson is the gate itself — schema, signing, policy engine, backpressure and the failure modes that make gates theatre.

> Evidence note: triggered by a seed post (Gonçalo Borrêga, 2026-12-29, https://lnkd.in/p/dGG9D2u9) whose frame — intent → generation → admission → running — is a synthesis, not a measurement. Corrections that matter for implementers: MCP does **not** yet provide signed agent identity or mandatory approval before destructive action (spec: human-in-loop SHOULD; `destructiveHint` annotations are untrusted hints clients MUST treat as such; OAuth tokens name user and client, not the agent instance; signed identity is a 2026 roadmap/working-group item) — so the gate must live in your host, gateway and CI, not in protocol assumptions. AAIF's 89% is use-or-evaluating MCP among surveyed members, not production use. Uber's background agent is ≈15% of production PRs (>70% includes local agents); Ramp's ~74% merged-PR figure is company-reported at launch. LinearB/Faros/GitHub figures are vendor telemetry, correlational, with denominator traps.

## Intuition

A merge button that trusts a green checkmark is a door with a "verified" sticker. The admission gate replaces the sticker with a receipt: what was checked, by what, against which exact bytes, under which policy version, and who signed. If any input changes — one line of diff, one test result, the policy — the receipt no longer matches and admission must be re-earned. That binding, not the number of checks, is what stops evidence replay, stale approvals and "the agent said tests passed".

## How it works / Formal framework

- **Evidence-bundle schema.** Minimum fields: `artefact_hash` (diff/tree hash), `base_ref`, `agent_id` + model/version, `intent_ref` (ticket/spec hash), `checks[]` (name, version, result, artefact hash each check ran against), `eval_scores` with dataset version, `risk_tier`, `policy_version`, `created_at`, `expires_at`. Store content-addressed; the bundle hash is what gets signed.
- **Signing and verification.** Approver (human key, or policy-engine key for auto-admit) signs `hash(bundle)`. Merge path verifies: signature valid, bundle hash matches current diff hash, policy version is current, evidence not expired, approver authorised for the tier. Any mismatch fails closed for Tier 2, and per policy for lower tiers. This gives non-repudiation: the signer cannot later claim they approved a different diff.
- **Policy engine decides the tier.** Deterministic rules first (paths touched, blast radius, reversibility, data class), model judgement only as an input signal, never as the signer. Outputs: `auto-admit` (Tier 0, proven class), `sampled-review` (Tier 1, deterministic sampling by bundle hash so agents cannot game selection), `mandatory-review` (Tier 2), `reject` (evidence incomplete or checks failed).
- **No-review tiers are earned and revocable.** Entry requires measured catch rates: seeded-fault tests (inject known defects, confirm checks catch them), escape rate below threshold over a stated window, sampled human audit running from day one. Demotion is automatic on escape-rate breach — a config change by policy, not a meeting.
- **Backpressure throttles generation.** Admission queue depth and pickup wait feed WIP limits: when the waist saturates, agent fleets get fewer concurrent tasks, lower-priority generation pauses, and new work queues at intent instead of piling up as stale PRs. Stale evidence expires; a PR waiting past `expires_at` re-runs checks against current base before admission.
- **Revocation.** When admitted work is reverted or evidence is invalidated (check found buggy, dataset leaked, key compromised), mark attestations revoked, demote affected tiers, and propagate to anything settled on admission — including outcome-pricing clawback.
- **Measure gate integrity, not gate volume.** Seeded-fault catch rate per tier, escape rate per tier, sampled-audit disagreement rate, evidence-replay attempts blocked, pickup wait p50/p75. A gate admitting 10x more with unknown escape rate is not scaling; it is deferring.

$$ \text{attestation} = \text{Sign}_{k}\big(H(\text{bundle})\big) \qquad \text{admit} \iff \text{verify} \land H(\text{diff}) = \text{bundle.artefact\_hash} \land \text{now} < \text{expires\_at} $$

$$ \text{escape rate}_{\text{tier}} = \frac{\text{admitted changes later reverted or incident-linked}}{\text{admitted changes}} \qquad \text{demote if } \text{escape rate} > \theta_{\text{tier}} $$

## Diagram

```text
Agent PR + intent ref
   |
   v
Checks run against diff hash --> Evidence bundle (content-addressed)
   |                                diff hash, checks, evals, policy v, tier
   v
Policy engine: tier = f(paths, blast radius, reversibility, data class)
   |-- Tier 0 auto-admit ----> policy key signs attestation --+
   |-- Tier 1 sampled -------> human signs (sampled by hash) -+
   |-- Tier 2 mandatory -----> named human signs -------------+
   |-- Reject: evidence incomplete / checks failed
   v
Merge path verifies signature + hash match + expiry + authority
   |
   v
Running estate ---- revert / invalidation ----> revoke attestation,
                                                  demote tier, claw back
Admission queue depth --> backpressure: WIP limits on generation
```

## Worked example

Hypothetical (illustrative numbers only): a platform team routes 900 agent PRs/week through the gate. Policy tiers: 50% Tier 0 (docs, tests, generated config; seeded-fault catch rate 98.5%, escape threshold $\theta = 0.5\%$), 35% Tier 1 sampled at 1-in-4, 15% Tier 2 mandatory. Human reviews/week $= 900 \times (0.35/4 + 0.15) \approx 214$, vs 900 if everything were reviewed — and unlike blanket no-review, every auto-admit carries a policy-signed attestation and 5% of Tier 0 is human-audited. In week 6, Tier 0 escapes hit 0.9% (a generated-config class started touching feature flags): the gate auto-demotes that class to Tier 1, sampled-audit disagreement confirms the checks never covered flag semantics, and re-entry requires new seeded faults for flag changes plus two clean weeks. Evidence-replay test: an agent re-pushes a one-line change after approval; bundle hash no longer matches diff hash, merge path refuses, PR returns for re-check — the approval was for bytes that no longer exist. Queue maths: pickup wait p75 crossing 24h triggers WIP limit reduction from 60 to 35 concurrent agent tasks until wait recovers, instead of reviewers thinning to rubber-stamps. For calibration against public numbers: LinearB reports p75 pickup wait 17.6h for agentic PRs vs 3.4h unassisted (customer base, correlational — queueing/ownership, not reading speed), and Faros reports a +31.3% *relative* rise in unreviewed merges between low- and high-adoption periods (vendor telemetry; baseline share not given). Both say the waist saturates; neither licenses skipping the gate.

## Failure modes

- **Evidence replay:** approval or test results reused across a changed diff. Defence: sign the bundle hash, verify hash equality at merge.
- **Stale evidence:** checks ran against an old base; main moved; semantic conflicts invisible to text merge. Defence: expiry + re-run on base drift beyond threshold.
- **Annotation trust:** treating MCP `destructiveHint` or a tool's self-label as permission. Spec says annotations are untrusted; enforce in host/gateway policy.
- **Judge as signer:** an LLM reviewer approving its own family's output with no deterministic floor. Judges are signals; policy and humans sign.
- **Tier creep:** classes widening by accretion ("config" grows to include flags, then limits). Defence: tier definitions as versioned policy, demotion automatic, re-entry earned.
- **Approver key compromise / shared bot identity:** attestations signed by a generic token name nobody. Defence: per-agent and per-human identity, short-lived credentials, revocation path rehearsed.
- **Sampling gaming:** agents or authors learning which PRs get sampled. Defence: sample deterministically by bundle hash with a secret salt, audit the sampler.
- **Fail-open merge path:** gate service down, merges proceed "temporarily". Decide per tier in advance: Tier 2 fails closed, always.

## Decision table

| Situation | Gate behaviour | Why |
|---|---|---|
| Diff changed after approval | Refuse merge, re-run checks, re-sign | Attestation binds exact bytes |
| Proven class, catch rate measured, escapes low | Tier 0 auto-admit + sampled audit | Human minutes are the scarce resource |
| Escape rate breaches tier threshold | Automatic demotion, re-entry criteria apply | Tiers are earned, not owned |
| Destructive tool call via MCP | Host/gateway approval bound to exact action | Protocol gives hooks, not guarantees |
| Admission queue saturated | Backpressure: cut generation WIP | Inventory of stale PRs is waste, not throughput |
| Evidence invalidated post-merge | Revoke attestations, demote, claw back settlement | Admission is revocable or it is theatre |

## Sources

- Seed trigger: Gonçalo Borrêga, 2026-12-29, https://lnkd.in/p/dGG9D2u9 — frame only; statistics corrected inline.
- Primary: MCP specification, tools — SHOULD-level human-in-loop, untrusted annotations. https://modelcontextprotocol.io/specification/draft/server/tools ; authorization hardening: https://blog.modelcontextprotocol.io/posts/2026-07-28-release-candidate/
- Primary: AAIF "Turns One" (9 Dec 2026) — 89% use or are evaluating MCP. https://aaif.io/blog/aaif-turns-one-the-people-building-the-internet-of-agents
- Vendor telemetry (labelled): LinearB https://linearb.io/library/engineering-benchmarks-and-research ; Faros https://www.faros.ai/blog/ai-acceleration-whiplash-takeaways ; Ramp Inspect https://builders.ramp.com/post/why-we-built-our-background-agent ; Uber https://www.uber.com/ie/en/blog/uber-swe-benchmark/
- Cross-links in this site: [verification-loop anti-gaming](0538-verification-loop-anti-gaming-locked-tests-stop-hooks-and-fresh-context-review-for-coding-agents.html), [coding agents and review economics](0078-coding-agents-and-what-they-change-for-product-engineering-teams-spec-quality-re.html), [agent identity in the cloud](0412-agent-identity-in-the-cloud.html), [audit logging](0190-audit-logging-for-regulated-use.html).
- Cross-site companions: product decision, https://atharvagondkar.github.io/ai-pm-syllabus/0526-the-admission-waist-as-a-product-decision-intent-generation-admission-and-running-verification-capacity-no-review.html ; system design, https://atharvagondkar.github.io/system-design-syllabus/0536-design-the-admission-plane-for-agent-generated-change-verification-capacity-evidence-store-signed-attestations.html ; interview, https://atharvagondkar.github.io/ai-interview-questions/0332-agents-generate-10x-pull-requests-review-wait-tripled-no-review-merges-design-the-admission-waist.html
