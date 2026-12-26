---
title: Computer/browser use agents
group: TRACK B — AI foundations, LLMs, RAG, agents & evals
order: 77
---
# Computer/browser use agents

> B6. Agents and agentic workflows [P0/L2, P1/L3]

## Definition

A computer-use or browser-use agent is a model-driven loop that perceives a graphical interface — screenshot, accessibility tree, or DOM — chooses a primitive action such as click, type, scroll, or keypress, executes it in a real or sandboxed environment, and repeats until a goal state is reached or a stop condition fires. It differs from API tool use: the interface was designed for humans, so state is partially observable, coordinates drift, and there is no typed schema guaranteeing what a button does. The agent is therefore a perception–action controller over an unstable surface, not a function caller.

## Intuition

Think of a new employee given a laptop and a task like "reconcile these invoices in the finance portal." They look, click, read the result, recover from a modal they did not expect, and know when to ask. Computer use automates that loop. Its value appears exactly where no API exists: legacy portals, third-party SaaS without integrations, and long-tail workflows too rare to build connectors for. Its weakness is the same place: every pixel is an opportunity to misread, misclick, or be deceived by page content.

## How it works / Formal theory

The loop is observe → ground → act → verify. Observation may be a screenshot (vision model reads layout), an accessibility/DOM tree (text, cheaper, but misses canvas and visual state), or both. Grounding maps intent ("the blue Submit button") to coordinates or an element id. Action execution goes through Playwright, a virtual machine, or OS-level input. Verification checks a postcondition — URL changed, toast appeared, record count increased — rather than trusting the model's claim of success.

```text
state_t = observe(env)            # screenshot and/or DOM/a11y tree
action_t = policy(goal, history, state_t)
env.step(action_t)                # click(x,y) | type(text) | scroll | key
success = check_postcondition(env)  # independent of model narration
stop if success or steps > N or cost > budget or risky action needs approval
```

Reliability compounds multiplicatively. If each step succeeds with probability p and a task needs n steps, end-to-end success is roughly p^n assuming independence. At p = 0.95 and n = 20, that is 0.36. This single equation explains most design choices: shorten trajectories, replace GUI steps with APIs where available, add verification and retry at checkpoints, and split long tasks into subgoals with confirmed state between them. Latency and cost also scale with steps: each step is typically a vision-model call over a screenshot, so a 30-step task may take minutes and cost orders of magnitude more than one API call.

Safety needs an explicit action policy. Read-only navigation, form filling, and irreversible actions (send, pay, delete, submit) belong in different risk tiers. Prompt injection is native here: a web page can contain text instructing the agent to exfiltrate data or click elsewhere, and the model reads page text and user instructions in the same channel. Mitigations include domain allowlists, credential isolation (the agent never sees passwords; a vault injects them), sandboxed browsers with no access to internal networks, and human approval before state-changing actions.

## Diagram

```text
+-----------------------------------+
| Goal                              |
+-----------------------------------+
                  |
                  v
+-----------------------------------+
| Screenshot / DOM observe          |
+-----------------------------------+
                  |
                  v
+-----------------------------------+
| Click / type action               |
+-----------------------------------+
                  |
                  v
+-----------------------------------+
| Verify postcondition              |
+-----------------------------------+
                  |
                  v
+-----------------------------------+
| Done, stop, or approve risky step |
+-----------------------------------+
                  |
                <-- repeat until stop condition / budget
```

## Worked example

Hypothetical: an operations team must update supplier bank details in 40 vendor portals that lack APIs. A human takes 12 minutes per portal. A browser agent averages 25 steps; measured per-step success is 0.97, giving 0.97^25 ≈ 0.47 full success without recovery. Adding a verification screenshot after each form section and one retry per section raises effective success to about 0.85 in this hypothetical pilot, with the remaining 15% escalated to a human with the trajectory attached. At a hypothetical $0.04 per step, cost per portal is about $1.00 plus retries — far below 12 minutes of loaded labour, but only because bank-detail changes still require a human to approve the final submit screen. Removing that approval to chase the last 15% would convert a productivity tool into a fraud surface.

## Comparisons & trade-offs

| Approach | Strength | Weakness | Use when |
|---|---|---|---|
| API / MCP tool | Typed, fast, testable, cheap | Needs integration per system | API exists and is stable |
| DOM/a11y-tree agent | Cheap text state, precise element targeting | Breaks on canvas, shadow DOM, visual-only cues | Standard web apps, cost-sensitive |
| Screenshot/vision agent | Works on any GUI, reads layout like a human | Slow, costly, coordinate errors | Legacy desktop apps, no DOM access |
| Recorded RPA script | Deterministic, auditable | Brittle to any UI change | Fixed high-volume process with frozen UI |
| Hybrid: API first, GUI fallback | Reliability where possible, coverage elsewhere | Two systems to maintain | Most production deployments |

## Failure modes & traps

- Grounding errors: clicking a near-identical button, a cookie banner's "Accept all," or an element that moved after a late render. Waiting for network idle and re-observing before acting reduces this.
- State illusion: the model narrates "form submitted" because it clicked, while validation errors sit below the fold. Verify postconditions in the environment, never in the transcript.
- Injection via page content: ads, emails, or documents telling the agent to ignore instructions. Treat all page text as data, not commands.
- Credential and session leakage: agents logged in as a broad admin account can reach far beyond the task. Scope accounts to the minimum role and short-lived sessions.
- Infinite recovery loops: retrying a failing login until lockout, or oscillating between two pages. Cap steps, detect repeated states by hashing screenshots/URLs, and escalate.
- Benchmark overfitting: strong scores on WebArena/OSWorld-style tasks do not transfer automatically to a cluttered enterprise portal with SSO, MFA, and timeouts.

## Interview follow-ups

**Q1. Why do computer-use agents fail long tasks even when demos look good?** Per-step errors compound as p^n; demos use short, clean trajectories. Production tasks add modals, slow loads, and ambiguous state. The fix is architectural — checkpoints, verification, API shortcuts, human gates — not just a better model.

**Q2. Screenshot or DOM — which observation do you choose?** DOM/a11y is cheaper and precisely targetable but blind to canvas and visual semantics; screenshots generalise but cost more and ground worse. Production systems often send both: DOM for candidate elements, screenshot for layout verification.

**Q3. How do you defend against prompt injection from a web page?** Separate instruction hierarchy (page text is untrusted data), allowlist domains, sandbox the browser, keep credentials out of model context, and require approval for irreversible actions. No prompt wording alone solves it.

**Q4. When is computer use the wrong tool?** When a stable API exists, when volume is high and the UI is frozen (scripted automation wins), or when actions are irreversible and high-value without a human checkpoint.

**Q5. How do you evaluate one?** Task completion rate on a representative suite, steps and cost per completed task, escalation rate, and harmful-action rate — measured in a sandboxed replica, not by inspecting transcripts.

## Cheat sheet

- Loop: observe → ground → act → verify postcondition; stop on success, step cap, budget, or approval gate.
- Reliability: success ≈ p^n; p=0.95, n=20 → 0.36. Shorten trajectories relentlessly.
- Observation: DOM/a11y = cheap + precise; screenshot = general + costly; hybrid is common.
- Risk tiers: navigate < fill < submit/send/pay/delete; gate the last tier with humans.
- Security: page text is data; allowlist domains; vault-injected credentials; least-privilege accounts; sandboxed browser.
- Metrics: completion rate, cost/task, steps/task, escalation rate, harmful-action rate.
