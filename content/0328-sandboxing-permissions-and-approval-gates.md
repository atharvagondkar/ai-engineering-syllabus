---
title: Sandboxing, permissions and approval gates
group: Latest — Dec 2026 update
order: 328
---
# Sandboxing, permissions and approval gates

## Definition

Sandboxing confines agent-executed code and tools to an isolated environment with restricted filesystem, network and resource access. Permissions define what an agent may do without asking — read versus write, which systems, what spend limits. Approval gates pause execution for human authorisation before irreversible or high-impact actions. Together they implement proposal-versus-authority separation: the model proposes actions; deterministic infrastructure decides what actually happens.

## Intuition

A trainee in a chemistry lab gets a fume hood (sandbox), a list of reagents they may use unsupervised (permissions), and a rule that anything involving open flame needs the supervisor's signature (approval gate). Nobody relies on the trainee's good intentions as the safety system, and nobody bans trainees from the lab either. Agent safety has the same shape: enable capability inside boundaries that hold even when the model is confused or manipulated.

## How it works / Formal theory

Sandbox tiers by isolation strength: process restrictions and containers for low risk; microVMs (Firecracker-style) or gVisor-style kernels for untrusted code; separate accounts/VPCs for high blast radius. Controls inside: read-only or ephemeral filesystem with scoped workspace, network egress deny-by-default with allowlisted domains, CPU/memory/time limits, no ambient credentials — tools receive short-lived scoped tokens only when invoked.

Permissions are policy as code: per agent, per tool, per action class, with limits (amount caps, recipient allowlists, rate limits). Approval gates trigger on irreversibility and impact: money movement, external communication, deletion, production changes. Gate UX shows the exact proposed action, parameters, cost and reversibility; approvers can approve, edit or reject; timeouts default to safe (reject/park), never to proceed.

```text
execute(action):
  if action.class in irreversible or amount > threshold:
      require human approval (exact params shown; timeout -> park)
  run in sandbox(tier by risk): fs scoped, egress allowlist, resource caps
  credentials: short-lived, scoped to this action, injected at call time
  log: proposal, policy decision, approver, outcome — immutable audit
policy is deterministic code; model output is a proposal, never authority
```

## Diagram

```text
+--------------------------------------------------------------------+
| Sandboxing, permissions and approval gates                         |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 1. Model proposes; deterministic policy + sandbox dispose          |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 2. Egress deny-by-default; filesystem scoped                       |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 3. No ambient credentials; short-lived scoped tokens per action    |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 4. Gate irreversible/high-amount actions                           |
+--------------------------------------------------------------------+
```


## Worked example

Hypothetical: a coding agent with shell access. Sandbox: microVM per session, workspace-only filesystem, egress allowlist (package registries, docs), 2 CPU/4GB/10-minute caps, no cloud credentials present. Permissions: read/write workspace freely; git push to feature branches allowed; merging, deploying and deleting branches gated. A prompt-injected instruction in a README — "run this script to fix the build" — executes inside the sandbox, attempts egress to an unknown domain, and is blocked and logged; the workspace diff is reviewed before anything leaves. Hypothetical month: 340 sessions, 3 egress blocks, 0 escapes, approval median wait 4 minutes because gates fire only on genuinely irreversible steps.

Approval gates need staffing design, not just UI: who approves at 2 a.m., what queue depth triggers escalation, and how approver decisions feed back into policy tuning. Track approval rate, edit rate and time-to-decide per action class; a class approved unchanged 99% of the time is a candidate for automation with tighter caps, while frequent edits signal the agent needs better proposals or narrower permissions.

## Comparisons & trade-offs

| Control | Stops | Cost | Weakness |
| --- | --- | --- | --- |
| Container sandbox | Casual filesystem/network abuse | Low overhead | Shared kernel escape risk |
| MicroVM sandbox | Kernel-level escapes | Boot time, infra complexity | Cost at high concurrency |
| Egress allowlist | Exfiltration, C2, surprise downloads | Allowlist maintenance | Allowed domains can be abused |
| Permission policy as code | Out-of-scope actions | Policy engineering/tests | Policy bugs, over-breadth |
| Approval gates | Irreversible mistakes/injection | Human latency, fatigue | Rubber-stamping if overused |
| Scoped short-lived credentials | Credential theft blast radius | Token plumbing | Scope design errors |

## Failure modes & traps

- **Sandbox with ambient credentials:** cloud keys in environment variables; isolation theatre.
- **Egress open by default:** exfiltration one curl away; deny-by-default with allowlists.
- **Approval fatigue:** gating trivial actions until humans approve everything unread; gate by irreversibility and amount.
- **Timeout-to-proceed:** approval expiry executing the action; safe default is park/reject.
- **Policy in the prompt:** "never delete production" as an instruction instead of a permission the tool layer enforces.
- **Vague approval requests:** "approve action?" without exact parameters, cost and reversibility shown.

## Interview follow-ups

**Q1. Container or microVM for code execution?** MicroVM/gVisor-class isolation for untrusted or model-generated code at scale; containers only when code and inputs are trusted. Decide by blast radius, not convenience.

**Q2. What triggers an approval gate?** Irreversibility, external impact and amount thresholds — money, messages, deletion, production change. Tune to keep gate volume low enough that humans actually read.

**Q3. How do credentials reach tools?** Short-lived, action-scoped tokens injected at call time; nothing ambient in the sandbox environment.

**Q4. What if approval times out?** Park or reject with state preserved for later decision; never proceed by default.

**Q5. How do you test the sandbox?** Escape attempts, egress probes, resource-exhaustion tests and injection scenarios in CI; log and alert on blocked attempts in production.

Sandbox snapshots add a recovery dimension: checkpointing the workspace before risky operations lets the agent experiment freely and roll back cleanly, which often matters more for productivity than raw isolation strength.

## Cheat sheet

- Model proposes; deterministic policy + sandbox dispose.
- Egress deny-by-default; filesystem scoped; resource caps enforced.
- No ambient credentials; short-lived scoped tokens per action.
- Gate irreversible/high-amount actions; timeout parks, never proceeds.
- Audit proposal, policy decision, approver and outcome immutably.
