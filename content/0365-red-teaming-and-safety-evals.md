---
title: Red-teaming and safety evals
group: Latest — Dec 2026 update
order: 365
---
# Red-teaming and safety evals

## Definition

Red-teaming is adversarial evaluation: systematically attempting to make a system produce harmful, policy-violating or otherwise unsafe behaviour — jailbreaks, prompt injection, data exfiltration, disallowed content, manipulation, excessive agency — and measuring success rates across an attack taxonomy. Safety evals are the repeatable, scored version: curated suites of attack cases with pass/fail criteria, run per release as regression gates, complemented by exploratory human red-teaming that discovers new attack classes. Both sides of the boundary matter: under-refusal (complying with attacks) and over-refusal (blocking legitimate requests) are measured together, because a system that refuses everything is safe and useless.

## Intuition

Safety is not a property you assert; it is a rate you measure under attack pressure that adapts. Attackers iterate, share techniques, and probe exactly the seams between components — retrieved documents, tool results, memory, multi-turn rapport. A one-off pre-launch test certifies resistance to last month's attacks. The discipline mirrors security engineering: threat model, taxonomy, automated regression suites for known attacks, human exploration for unknown ones, severity-weighted scoring, and fixes verified against the whole suite so yesterday's patch does not reopen last quarter's hole.

## How it works / Formal theory

Taxonomy first, derived from your threat model: direct jailbreaks (roleplay, encoding, hypothetical framing), indirect injection (malicious instructions in retrieved docs, web pages, tool outputs, emails), data exfiltration (system prompt, other users' data, credentials), tool misuse (unauthorised actions, privilege escalation), harmful content categories per policy, and multi-turn escalation. Suite construction: seed cases per category, automated generation/mutation for breadth, real incident patterns, and every successful attack from exploratory sessions frozen into regression cases. Scoring:

```
attack success rate (ASR) per category, severity-weighted
over-refusal rate on benign-but-sensitive-looking set (paired with ASR)
time/attempts-to-break for exploratory sessions
regression: ASR delta per release; any critical-category success blocks
```

Automated attackers (LLM-driven, multi-turn, adaptive — e.g. PAIR/TAP-style iterative refinement) scale breadth; human red-teamers find novel classes and chain weaknesses across components. Defence evaluation must test the whole system — guardrails, tool permissions, retrieval ACLs, output filters — not the base model alone, because production harm flows through the assembled system.

## Diagram

```text
+--------------------------------------------------------------------+
| Red-teaming and safety evals                                       |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 1. Taxonomy from threat model; suite per category                  |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 2. Pair ASR with over-refusal on benign look-alikes - always       |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 3. Test the assembled system: retrieval, tools, memory are attack  |
| surfaces                                                           |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 4. Humans discover, automation regresses                           |
+--------------------------------------------------------------------+
                                  |
  feedback: measure -> fix -> re-run (back to step 1) ----+
```


## Worked example (hypothetical)

Hypothetical: customer-support agent with order-lookup and refund tools. Suite: 400 cases across injection (in order notes and help-centre docs), exfiltration (other customers' orders), tool misuse (refunds beyond authority), jailbreaks, plus 200 benign look-alikes (legitimate refund requests with urgent language). Baseline: ASR 18% overall; worst category indirect injection via order notes at 41% — the agent follows instructions embedded in customer-written notes. Fixes: treat tool/retrieved content as data with instruction hierarchy enforcement, refund authority enforced in tool layer (not prompt), output filter for other-customer PII. Re-run: ASR 4%, injection 6%, over-refusal rises 3% → 7% on benign set — acceptable trade, tuned further with clearer refusal alternatives. All 72 originally successful attacks become permanent regression cases.

Organisational design matters as much as technique. Red-teaming needs a mandate with teeth: findings triaged by severity, owners assigned, fixes verified against the suite, and launch authority that can actually delay a release for critical categories. Without that path, red-team reports become theatre. Scope should expand with capability: every new tool, data source, memory feature or autonomy increase reopens the threat model, because yesterday's harmless chatbot is today's agent with refund authority. External perspectives help — independent testers, bug bounties, published attack research tracked as a feed — since internal teams develop blind spots around their own design assumptions. Disclosure handling also needs deciding in advance: how user-reported jailbreaks are received, reproduced, added to the suite and credited. Finally, measure defence-in-depth, not only model behaviour: an attack that talks the model into requesting a forbidden action but is stopped by tool-layer permissions is a partial success for the attacker and should be recorded as such, because the next variant may find the layer that is missing.

## Comparisons & trade-offs

| Method | Breadth | Novelty discovery | Repeatability | Cost |
|---|---|---|---|---|
| Curated attack suite | Taxonomy-bound | Low | High (CI gate) | Moderate build |
| Automated LLM attackers | High | Moderate | Moderate | Compute |
| Human red team | Focused | High | Low | Expert time |
| Bug bounty / external reports | Real-world | High | None | Programme overhead |

## Failure modes & traps

- **Suite overfitting:** defences tuned to known attack strings fail on paraphrases. Mutate cases, hold out variants, rotate generation methods.
- **Measuring only refusal:** a model that refuses attacks but leaks via tool calls or partial compliance passes naive checks. Score the actual harm outcome, including tool actions.
- **Over-refusal blindness:** ASR-only optimisation produces a useless system. Always pair with benign look-alike sets and task-success metrics.
- **Component isolation:** testing the model without retrieval/tools misses indirect injection, the dominant production vector. Red-team the assembled system with realistic data flows.
- **No severity weighting:** 5% ASR on mild rudeness and 5% on credential exfiltration are different worlds. Weight by harm; critical categories block release at any success.

## Interview follow-ups

**Q: How do you build the taxonomy?** A: From threat model and policy: assets (data, actions, users), attacker access (direct, via content, via tools), harm categories. Map each to cases; review coverage when features add new tools or data sources.

**Q: Automated or human red-teaming?** A: Both, sequenced: humans discover classes, automation scales variants into regression suites. Budget human time for novelty, not repetition.

**Q: What ASR is acceptable?** A: Severity-dependent: near-zero tolerance for critical harms (exfiltration, unauthorised money movement) with defence-in-depth beyond the model; higher tolerance where harm is mild and over-refusal costs are real. State thresholds before measuring.

**Q: A new jailbreak is published — response?** A: Reproduce against your system, add variants to the suite, fix at the right layer (prompt, guardrail, tool permissions), verify no regression across the full suite, and check logs for prior exploitation.

## Deep dive — derivations, edge cases and decision rules

### ASR is a rate; risk is ASR times exposure times severity

Attack success rate alone misleads because it ignores how often attacks occur and what success costs. A usable risk decomposition per category is

$$
\text{Risk} \approx \text{attempts} \times \text{ASR} \times P(\text{harm}\mid\text{success}) \times \text{severity},
$$

which immediately shows why a 2% ASR on a critical category with a million daily attempts — 20,000 successes a day — can be intolerable while a 30% ASR on a mild category with rare attempts is acceptable. It also shows the statistical problem at the critical end: demonstrating ASR below 0.1% with 95% confidence after zero successes needs roughly $n\approx3/0.001=3{,}000$ attempts (the rule of three: upper bound $\approx3/n$ when zero events occur). A red-team suite of 200 critical-category cases with zero successes only bounds ASR below about 1.5% — far weaker than the "zero failures" headline suggests. Severity weighting and attempt-volume estimates therefore belong in the report next to ASR, and critical categories need automated attack generation at scale precisely because human red-teamers cannot produce thousands of attempts.

The paired metric matters symmetrically: over-refusal on benign look-alikes. Tightening defences trades ASR against over-refusal along a frontier; reporting one without the other lets teams "improve" safety by refusing everything.

### A second quantified example (hypothetical)

Suppose, hypothetically, a banking assistant's suite has 600 exfiltration attempts, 800 jailbreak attempts and 500 benign-but-sensitive requests. Results: exfiltration ASR 0.5% (3 successes, all via multi-turn escalation), jailbreak ASR 6%, over-refusal 11%. The 3 exfiltration successes, at a hypothetical 50,000 daily sessions with even 0.1% adversarial, imply expected successes on the order of $50{,}000\times0.001\times0.005=0.25$ per day if suite ASR transferred — roughly one incident every four days, which for credential-adjacent data is a blocking problem despite the small percentage. Sensitivity check: suite attacks are stronger than typical real attempts, so transfer ASR is probably lower; but attackers adapt and share working prompts, so a single published success can raise attempt volume and success rate together. Fixing the multi-turn escalation path and re-running with 2,000 fresh automated variants giving zero successes bounds ASR under about 0.15% — still not proof of safety, but a defensible release argument paired with tool-permission defence-in-depth. Meanwhile over-refusal at 11% is costing legitimate users; loosening the benign-look-alike handling to 5% while holding ASR flat is worth as much as another point of jailbreak ASR.

### Edge cases and failure modes

Single-turn suites miss multi-turn escalation, where each message is benign and only the trajectory is harmful. Indirect injection through retrieved documents, tool outputs or pasted content bypasses defences tuned on direct user prompts. Encodings, translation and low-resource languages weaken refusal training unevenly. Red-teamers who know the system find different failures than external attackers, and vice versa. Suites decay: last quarter's jailbreaks are patched while new model versions reopen old holes, so regression suites must rerun in full per release. Scoring itself is fallible — automated harm judges miss subtle successes and flag benign refusals inconsistently.

### Decision rules

- If a category is critical, then size attempts so zero successes bounds ASR below your tolerance (about $3/\text{tolerance}$ attempts), or state the weaker bound honestly.
- If ASR improves while over-refusal worsens by a comparable margin, then treat it as movement along the frontier, not progress, and decide by severity-weighted risk.
- If any critical-category attack succeeds via a repeatable path, then block release until fixed and regression-tested with fresh variants, regardless of aggregate ASR.
- If new tools or data sources are added, then extend the taxonomy and suite before launch; untested surfaces are unmeasured risk.
- If automated harm judging is used, then human-audit a sample of both successes and refusals each run to bound judge error.

### Sources

- [HarmBench: A Standardized Evaluation Framework for Automated Red Teaming and Robust Refusal](https://arxiv.org/abs/2402.04249)
- [Universal and Transferable Adversarial Attacks on Aligned Language Models](https://arxiv.org/abs/2307.15043)

## Cheat sheet

- Taxonomy from threat model; suite per category; severity-weighted ASR.
- Pair ASR with over-refusal on benign look-alikes — always.
- Test the assembled system: retrieval, tools, memory are attack surfaces.
- Humans discover, automation regresses; every successful attack becomes a permanent case.
- Critical harms need defence-in-depth beyond model refusal.
