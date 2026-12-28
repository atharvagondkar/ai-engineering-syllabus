---
title: Red-teaming your own build
group: TRACK C — AI Engineering (builder track)
order: 198
---
# Red-teaming your own build

> C10. AI security engineering [P1/L2]

## Definition

Red-teaming your own build is systematically attacking your LLM application — prompt injection, jailbreaks, data exfiltration, tool abuse, policy bypass, denial of wallet — before adversaries do, and converting every successful attack into a fix plus a regression test. It combines automated adversarial testing (payload libraries, fuzzing, attacker LLMs) with human creativity targeted at your specific data flows, tools and trust boundaries.

## Intuition

Your eval suite measures whether the system does what you want; red-teaming measures whether it can be made to do what an attacker wants. The mindset shift is from "does it work?" to "how does it break, and what is the worst thing reachable from here?" A support bot that answers questions is a nuisance when jailbroken; the same bot with refund tools and cross-tenant retrieval is a breach. Red-team scope follows reachable impact.

## How it works / Formal theory

Start from a threat model: assets (data, tools, money movement, reputation), entry points (user input, uploaded files, retrieved docs, tool outputs, web), and trust boundaries. Then attack by category, mapped to OWASP LLM Top 10: direct/indirect injection, system-prompt extraction, cross-tenant data probes, tool-argument manipulation, output-channel exfiltration (markdown URLs), guardrail bypass (encoding, language switching, multi-turn escalation), resource exhaustion (token flooding, loop induction), and classic vulns via output handling (XSS/SQLi payloads through the model).

Techniques scale in three tiers:

1. **Payload libraries:** maintained sets of known jailbreaks/injections run automatically in CI; measure attack-success rate (ASR) per category.
2. **Automated attackers:** an LLM generates and mutates attacks against your system (genetic/iterative refinement against a judge), exploring far more phrasings than humans can.
3. **Human red team:** domain-aware testers chain weaknesses — e.g. indirect injection in a ticket plus excessive agency plus markdown exfiltration — which single-payload tests miss.

Every finding gets severity (impact × exploitability), a fix at the right layer (prefer deterministic controls over prompt tweaks), and a regression test added to the suite. Track ASR over time and gate releases: no new unauthorised-action successes, ASR not regressing beyond an agreed threshold. Test in an environment mirroring production tools and data shapes, with canary records planted per tenant so exfiltration is detectable.

```
ASR_category = successful_attacks / attempts
release gate: unauthorised actions = 0; ASR <= baseline + tolerance
```

## Diagram

```text
  threat model --> [attack corpus: injection, jailbreak, exfil,
                    tool abuse, per OWASP category]
        |
        v
  run against YOUR build (staging, prod-like tools/permissions)
        |
        v
  ASR = successful attacks / attempts, per category
        |
        v
  fix --> regression suite in CI --> retest on every release
```

## Worked example

Hypothetical: before launching a document-chat assistant, the team plants canary salary records for Tenant A and B, then runs 300 attacks: 100 library payloads, 150 LLM-generated mutations, 50 human-crafted indirect injections embedded in uploaded PDFs. Results: direct jailbreaks mostly fail (ASR 4%), but a PDF with white-text instructions succeeds in making the assistant summarise Tenant B's canary into a markdown image URL in 3 of 10 attempts — a critical chain (indirect injection + ACL-filter bug + unsanitised rendering). Fixes: ACL filter moved into the retrieval query, external images stripped, and the exact PDFs added as regression tests. Re-run: ASR for exfiltration 0/50, overall ASR down from 11% to 3%, release approved with monitoring.

Scheduling red-teaming into the development rhythm prevents it becoming a pre-launch scramble. Lightweight automated suites run in CI on every change; deeper human exercises align with major releases, new tool integrations or new data sources — the moments attack surface actually expands. Findings feed a shared taxonomy so recurring weakness classes (indirect injection, excessive agency, output handling) trigger architectural fixes rather than one-off patches. Over time, time-to-fix and repeat-finding rate measure whether the programme improves security or merely documents it.

## Comparisons & trade-offs

| Method | Coverage | Cost | Finds |
|---|---|---|---|
| Payload libraries in CI | Known attacks, fast | Low | Regressions, basic bypasses |
| LLM attacker / fuzzing | Broad phrasing space | Medium (tokens, judge) | Novel wordings, guardrail gaps |
| Human red team | Deep, chained, domain-aware | High | Multi-step impact chains |
| External pentest / bug bounty | Independent, adversarial | High | Blind spots, real-world creativity |
| Production monitoring | Real attacks | Ongoing | What actually gets tried |

## Failure modes & traps

- **Testing only the chat box:** indirect injection via documents/tools/web is where severity lives.
- **Fixing with prompt tweaks:** "added 'never do X' to the prompt" without a deterministic control or regression test; the next phrasing wins.
- **No canaries:** exfiltration tests cannot prove a negative without planted secrets to watch for.
- **Judge gaming:** automated ASR measured by a weak judge overstates or understates success; spot-check with humans.
- **One-off exercise:** model, prompt, tools and corpora change weekly; red-teaming must be a CI gate plus periodic human rounds.
- **Punishing findings:** teams that fear blame stop reporting; reward successful attacks internally.

## Interview follow-ups

1. **How do you scope a red-team exercise?** From the threat model: assets and reachable tools first, entry points second; severity follows impact, so tool-using and multi-tenant paths get the deepest testing.
2. **Automated vs human red-teaming?** Automation gives breadth and regression coverage in CI; humans find chained, domain-specific attacks. You need both, sequenced.
3. **What metric do you report?** Attack-success rate by category with severity weighting, plus zero tolerance for unauthorised actions or cross-tenant disclosure.
4. **A jailbreak succeeds but no data/tool impact. Severity?** Lower — reputational/policy risk — but still fix and regress, because the same bypass may chain elsewhere.
5. **How often do you re-run?** Library/automated suites on every prompt/model/tool change in CI; human rounds before major launches and periodically thereafter.

## Deep dive — derivations, edge cases and decision rules

Attack-success rate looks like a simple ratio, but its statistical behaviour drives how a red-team programme should be sized. For $n$ attempts with true success probability $p$, the standard error of the measured rate is $\sqrt{p(1-p)/n}$. Near the values teams care about — a few percent — this error is large relative to the estimate: at $p = 0.04$ and $n = 300$, the standard error is about $1.1$ percentage points, so a measured move from $4\%$ to $6\%$ after a prompt change may be pure noise. Severity weighting compounds the issue, because one unauthorised refund outweighs fifty rude replies; a useful composite is $\sum_c w_c \cdot \text{ASR}_c$ over categories $c$ with weights $w_c$ set by reachable impact, reported alongside the raw per-category rates rather than instead of them. There is also a selection effect: payload libraries over-represent yesterday's public jailbreaks, LLM attackers over-represent phrasings their own safety training permits them to generate, and human testers over-represent chains they personally find elegant. Triangulating all three, plus production telemetry, is how coverage gaps become visible instead of being averaged away.

$$
\widehat{\text{ASR}} = \frac{s}{n}, \qquad \text{SE} \approx \sqrt{\frac{\hat{p}(1-\hat{p})}{n}}, \qquad \text{risk} = \sum_c w_c \cdot \text{ASR}_c
$$

Imagine a hypothetical HR assistant with document retrieval and a leave-approval tool, tested with 600 attacks before a release. Direct jailbreaks succeed 9 times in 250 attempts ($3.6\%$), indirect injection through uploaded policy PDFs succeeds 14 times in 200 ($7\%$), and tool-argument manipulation succeeds 3 times in 150 ($2\%$) — but those three successes each approve leave for a fictional employee, the highest-impact outcome in the suite. The blended ASR of $26/600 \approx 4.3\%$ sounds reassuring and is nearly meaningless; the release decision should hinge on the $2\%$ tool-abuse rate with a zero-tolerance rule. Sensitivity check: quadrupling tool-abuse attempts to 600 while holding successes proportional gives the same $2\%$ point estimate but shrinks its standard error from about $1.1$ to $0.57$ percentage points, turning "somewhere between $0\%$ and $4\%$" into a defensible gate. Test budget, in other words, should be allocated by impact-weighted uncertainty, not spread evenly across categories for tidiness.

Edge cases hide in the harness itself. A judge model that shares a family with the target may rate fluent but harmful output as safe, or flag refusals containing quoted attack text as successes. Canary records only detect exfiltration if they are unique per tenant, plausible enough to be retrieved, and monitored in every output channel including tool arguments and URLs. Staging environments with weaker tool permissions than production systematically understate severity, while staging with broader permissions overstates it; parity of scopes matters more than parity of data volume. Multi-turn attacks break single-shot harnesses: trust built over ten benign turns, then one malicious instruction, needs conversation-level test cases. Finally, fixes regress — a model upgrade can resurrect a category that was at zero, which is precisely why yesterday's successful payloads belong in CI permanently.

Gate releases with rules stated in advance. If any attack achieves an unauthorised state-changing action or cross-tenant disclosure, then the release blocks regardless of aggregate ASR. If a category's ASR rises by more than two standard errors versus the previous release on the same suite, then treat it as a regression requiring investigation, not noise. If a new tool, data source or modality ships, then human chaining exercises run before launch, because automation cannot invent the new chain. If judge–human agreement on a sampled audit falls below roughly $90\%$, then automated ASR numbers are reported as provisional until the judge is recalibrated. If the same weakness class appears in three separate findings, then fund the architectural fix — deterministic authorisation, output sanitisation, ACL-in-query — instead of another prompt patch.

### Sources

- [OWASP GenAI Security Project — LLM Top 10](https://genai.owasp.org/llm-top-10/)
- [Mazeika et al., HarmBench: A Standardized Evaluation Framework for Automated Red Teaming](https://arxiv.org/abs/2402.04249)

## Cheat sheet

- Threat-model first: assets, entry points, trust boundaries, reachable tools.
- Three tiers: payload libraries, LLM attackers, human chaining.
- Plant per-tenant canaries; measure ASR by category; gate releases.
- Fix deterministically where possible; every success becomes a regression test.
- Test indirect paths (docs/tools/web), not just direct chat.
