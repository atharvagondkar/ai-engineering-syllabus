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

## Deep dive — derivations, edge cases and decision rules

An approval gate is an economic decision disguised as a safety feature. Let an action class carry probability $q$ of being harmful or wrong if executed unreviewed, expected loss $L$ when it is, and let review cost $C$ per gate once approver time and delay are honestly priced. Gating everything in the class costs $C$ per action and, if reviewers catch a fraction $d$ of bad actions, leaves residual expected loss $qL(1-d)$. The gate earns its keep only when $qLd > C$, which rearranges into a threshold on expected loss rather than on any single field like amount:

$$\text{gate iff } qL > \frac{C}{d}, \qquad \text{equivalently } L > \frac{C}{qd}.$$

This explains why amount thresholds alone misfire: a large but routine, reversible, well-tested transfer may have tiny $q$, while a small irreversible deletion aimed at a production bucket has modest $L$ in currency and enormous $L$ in recovery time. Sandbox layering follows a parallel multiplication. If filesystem scoping, egress denial, and credential absence each independently stop a fraction of escape paths, the residual exposure is the product of the individual miss rates — but only under independence. A single misconfigured identity that grants both network egress and credential access collapses the product back to one layer, which is why isolation audits should hunt for correlated failures rather than counting controls.

Second, hypothetical example: an agent tidying a data lake proposes deleting stale partitions. Review costs about 6 dollars of engineer time and delay per gate ($C=6$), reviewers catch $d=0.9$ of bad deletions, and history suggests $q=0.01$ of proposals target a partition that is actually needed, with recovery loss $L=\$4{,}000$. Then $qLd = 0.01 \times 4000 \times 0.9 = \$36$ saved per gate against \$6 spent, so gating clearly pays. Sensitivity check: if better dry-run diffs cut $q$ to $0.001$, the saving falls to \$3.60 per gate, below the 6-dollar cost, and the right move flips — auto-approve deletions that pass the dry-run checks, keep gates for partitions younger than 90 days where $q$ remains higher, and spend the saved approver attention on sampling audits. The threshold formula also shows why improving proposal quality ($q$) and improving reviewer catch rate ($d$) are substitutes for gating volume.

Edge cases: approval requests that bundle many actions into one click defeat review, because the approver cannot partially accept; split bundles so each irreversible item is individually decidable. Time-of-check versus time-of-use gaps let an approved action execute against changed state — the file approved for deletion is replaced before execution — so approval should bind to a hash of parameters and target state, rechecked at execution. Sandboxes leak through side channels nobody listed: DNS queries encoding data in subdomains, package-registry uploads, timing channels, and error messages that echo secrets into logs outside the boundary. Permissions granted to a tool rather than to an action class quietly widen when a new tool version adds capabilities under the same name.

Decision rules with thresholds:

- If $qL$ for an action class, estimated from incident and edit history, exceeds roughly ten times the review cost, then gate it; if it falls below review cost for two consecutive months, then demote it to sampled post-hoc audit.
- If an action is irreversible and touches production data, then gate it regardless of amount, and bind approval to a parameter hash rechecked at execution.
- If approval rate for a class exceeds 98% with near-zero edits over 200 decisions, then treat the gate as fatigue risk and either automate with tighter caps or investigate rubber-stamping.
- If untrusted code or untrusted input drives execution, then require microVM-class isolation; containers suffice only when both code and inputs are trusted.
- If egress is needed, then allowlist named domains with per-domain purpose; any wildcard egress rule requires the same review as a credential grant.

### Sources

- [gVisor documentation](https://gvisor.dev/docs/)
- [Firecracker microVM project](https://github.com/firecracker-microvm/firecracker)

## Cheat sheet

- Model proposes; deterministic policy + sandbox dispose.
- Egress deny-by-default; filesystem scoped; resource caps enforced.
- No ambient credentials; short-lived scoped tokens per action.
- Gate irreversible/high-amount actions; timeout parks, never proceeds.
- Audit proposal, policy decision, approver and outcome immutably.
