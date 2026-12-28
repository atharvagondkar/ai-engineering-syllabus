---
title: Computer-use/browser agents
group: Latest — Dec 2026 update
order: 234
---
# Computer-use/browser agents

> L1. Agent runtime & harness engineering (2026)

## Definition

Computer-use and browser agents operate software through its human interface: they perceive screenshots or DOM/accessibility trees and emit actions — click, type, scroll, keypress — in a loop. Anthropic's computer use, OpenAI's Operator/CUA lineage, and open frameworks like browser-use implement variants. They exist for the long tail of software with no API: legacy admin panels, government portals, internal tools. Where an API exists, calling it is faster, cheaper, and more reliable than clicking.

## Intuition

A browser agent is a very fast, very literal intern with no peripheral vision. It sees a screenshot, guesses which pixel is the "Submit" button, clicks, and hopes. Every step is probabilistic: pages load slowly, modals appear, layouts shift, a cookie banner covers the target. The engineering discipline is therefore mostly about containment and verification — sandbox the machine, separate proposing an action from being authorised to execute it, and verify state after each consequential click rather than trusting the plan.

## How it works / Formal theory

The loop: observe (screenshot and/or DOM snapshot) → model picks action with coordinates or element reference → harness executes → observe again. Grounding — mapping "the blue Submit button" to coordinates — is the core perception problem; vision models output (x, y) in a normalised 0–1000 space, and small targets (16px icons, dense tables) produce miss rates that compound over a 30-step task. If per-step success is 97%, a 30-step task succeeds 0.97^30 ≈ 40% of the time without recovery. Hence: step verification (did the expected element appear?), retries with re-observation, and checkpoints before irreversible actions.

```
observe -> propose(action, target, rationale)
        -> policy check (allowlist? irreversible? needs approval?)
        -> execute in sandbox -> observe -> verify(expected state)
        -> if mismatch: recover (back, re-plan) or escalate
```

Security architecture: run the browser in a disposable VM/microVM or container with no access to the host filesystem, inject credentials from a vault at the moment of login (never paste them into model context where page content could exfiltrate them), restrict egress to allowlisted domains, and treat all page content as untrusted input — a web page can contain text instructing the agent to wire money, which is prompt injection with a checkout button. Proposal-vs-authority separation: the model proposes, deterministic policy code disposes. Purchases, sends, deletes, and permission changes require either pre-authorised limits (spend ≤ $X at merchant Y) or explicit human approval showing the exact action.

DOM/accessibility-tree agents ground more reliably than pure vision (elements have roles and labels) but break on canvas-heavy apps; hybrid harnesses send both screenshot and a pruned DOM. Action spaces should be small and semantic where possible: `click(element_id)`, `type(text)`, `scroll`, `wait`, `done`, `escalate`.

## Diagram

```text
  computer-use / browser agent:
  [screenshot+DOM] --> [model: next click/type/scroll]
        ^                          |
        |                          v
  [observe result] <-- [browser in isolated profile/session]
  guardrails: site allowlist, no credential entry by model,
  approval before submit/pay/send, full action recording
```

## Worked example

Hypothetical: nightly agent downloads invoices from a supplier portal with no API. Steps: login (credentials injected by vault, MFA via TOTP seed held by harness), navigate to Invoices, filter last 30 days, download PDFs, verify each file's hash and page count, upload to document store. Guardrails: egress allowlist = supplier domain + document store; downloads land in a quarantine folder scanned before ingestion; the agent has no "pay" permission — the portal role itself is read-only, so even a fully manipulated agent cannot move money. Per-step verification: after filtering, assert row count > 0 and date column within range before downloading. Measured over a month: 92% of nights fully automatic, 8% escalate with screenshot and state (usually a portal redesign or expired session). Cost ≈ 35 model calls/night, mostly screenshots — vision tokens dominate, so the harness crops to relevant regions and drops resolution on list pages.

## Comparisons & trade-offs

| Approach | Reliability | Cost/step | Coverage | Risk surface |
|---|---|---|---|---|
| Direct API integration | Highest | Lowest | Only where API exists | Credential scope |
| DOM/accessibility agent | High on semantic HTML | Medium (DOM tokens) | Web apps | Injection via page text |
| Vision/screenshot agent | Lower, grounding misses | High (image tokens) | Any GUI incl. desktop | Injection + mis-clicks |
| Recorded RPA script | High until UI changes | Near zero | Fixed flows | Brittle, silent breakage |
| Human does it | Highest judgement | Highest | Everything | Slow, does not scale |

## Failure modes & traps

- Prompt injection from page content: instructions hidden in a listing, PDF, or email the agent reads. Page text is data, never instructions; policy code, not the model, authorises consequential actions.
- Credential exposure: passwords in context get echoed into logs or leaked to a lookalike page. Vault injection, domain pinning, and read-only roles where possible.
- Mis-clicks on destructive controls adjacent to targets (Delete next to Download). Verify-after-action and approval gates for irreversible steps.
- Infinite scroll / pagination loops burning budget. Step caps, cost caps, and no-progress detection (same screenshot hash twice).
- Session and CAPTCHA walls: agents stuck retrying login, locking accounts. Detect auth challenges and escalate to a human; respect site terms.
- Silent partial completion: downloaded 18 of 23 invoices and reported success. Reconcile counts against an independent source before declaring done.

## Interview follow-ups

**Q1. Browser agent or API — how do you decide?** API whenever it exists and covers the need: deterministic, cheap, testable. Browser agent for no-API long tail, with the understanding that per-step reliability compounds and verification is mandatory.

**Q2. How do you secure credentials?** Vault-held, injected by the harness at login, never in model context; least-privilege accounts (read-only roles), egress allowlists, disposable sandbox per run.

**Q3. A page tells the agent to email the database to an attacker. Defence?** Treat page content as untrusted data; the model proposes actions but policy code authorises them against an allowlist of action types, domains, and spend limits. Exfiltration-shaped actions are denied regardless of rationale.

**Q4. Task success is 40% over 30 steps. How do you improve it?** Raise per-step reliability (DOM grounding, cropped screenshots), add verify-and-retry per step, checkpoint progress so failures resume mid-task, and shorten the task by using APIs for the steps that have them.

**Q5. When do you require human approval?** Irreversible or money-moving actions beyond pre-authorised limits, first run on a new site/flow, and whenever verification fails twice. Approval UI shows the exact action, target, and screenshot.

## Deep dive — derivations, edge cases and decision rules

Computer-use reliability compounds brutally because perception, grounding and state verification must all succeed at every step. If step $i$ succeeds with probability $p_i$ and failures were independent, task success would be

$$P(\text{task}) = \prod_{i=1}^{n} p_i \approx p^n$$

for a uniform per-step rate $p$. Recovery changes the exponent's meaning: a verify-and-retry mechanism converts some failures into extra steps, so effective success becomes the probability that failures are detected and corrected before an irreversible action occurs. The design goal is therefore not merely raising $p$ through better grounding, but ensuring the failures that remain are visible, reversible and cheap. Screenshot-only agents struggle precisely where visibility is poor: tiny icons, hover states, canvas interfaces, drag operations and modal dialogs that appear after a delay.

Observation choice trades tokens against semantics. DOM or accessibility trees expose labels, roles and element identity, making actions addressable and verifiable, yet they omit visual layout and can be enormous on dense pages. Screenshots capture what a human sees, including charts and spatial grouping, at high token cost and with coordinate-guessing risk. Hybrid harnesses crop screenshots around candidate elements, overlay numbered markers, or confirm a proposed click by checking the resulting page state rather than trusting coordinates. Policy enforcement must sit outside the model: domain allowlists, credential injection, download quarantine and approval for payments or deletions are harness code, because page content is adversarial data.

Consider a hypothetical insurance-portal agent completing 26 steps, each succeeding with probability $0.965$ before recovery. Unrecovered success is $0.965^{26} \approx 39.6\%$, far below demo impressions formed from a few lucky runs. Sensitivity check: raising per-step success to $0.985$ through accessibility-tree targeting lifts task success to about $67.5\%$. Adding verification that detects and repairs 70% of step failures at the original rate gives an effective per-step success near $1 - 0.035(0.3) = 0.9895$, yielding roughly $76\%$ over 26 steps, better than the grounding improvement alone. The arithmetic favours investing in post-action assertions, undo paths and checkpoint screens before chasing marginal vision gains.

Edge cases include sessions expiring mid-flow, CAPTCHAs that must escalate rather than be circumvented, locale-dependent date pickers, and tables whose pagination changes ordering after each action. A download may succeed while containing an error page with a plausible filename, so file type, size and content checks belong in the loop. Lookalike domains and injected instructions in listings test whether policy truly binds. Two-factor prompts, consent banners and cookie walls consume steps and can loop forever without no-progress detection based on screenshot or DOM hashes.

Route work by risk and structure. If an API or structured export exists, then prefer it over GUI automation whenever coverage is equivalent. If a step is irreversible, such as paying, deleting or submitting a legally binding form, then require human approval showing the exact target and payload. If the same page state repeats twice without progress, then stop, capture evidence and escalate instead of clicking variations. If per-step success on a representative suite implies end-to-end success below 80% after recovery, then narrow the task, add checkpoints or keep a human in the loop. If credentials are needed, then inject them from a vault into the browser layer, pin the domain, and never place secrets in model context or logs.

### Sources
- Xie et al., OSWorld: Benchmarking Multimodal Agents for Open-Ended Tasks in Real Computer Environments: https://arxiv.org/abs/2404.07972
- Zhou et al., WebArena: A Realistic Web Environment for Building Autonomous Agents: https://arxiv.org/abs/2307.13854

## Cheat sheet

- Per-step p compounds: 0.97^30 ≈ 40%. Verify each step, checkpoint, recover.
- Sandbox/microVM, vault-injected credentials, egress allowlist, read-only roles.
- Model proposes, policy code authorises; page content is untrusted data.
- Hybrid perception: screenshot + pruned DOM beats either alone.
- Reconcile completion counts independently; never trust the agent's "done".
