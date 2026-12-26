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

## Cheat sheet

- Threat-model first: assets, entry points, trust boundaries, reachable tools.
- Three tiers: payload libraries, LLM attackers, human chaining.
- Plant per-tenant canaries; measure ASR by category; gate releases.
- Fix deterministically where possible; every success becomes a regression test.
- Test indirect paths (docs/tools/web), not just direct chat.
