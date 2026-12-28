---
title: 'Sandbox, approval and permission compared: Claude Code, Codex and OpenCode control models'
group: Latest — Dec 2026 update
order: 509
---
# Sandbox, approval and permission compared: Claude Code, Codex and OpenCode control models

> L12. Harness engineering deep-dive (2026)

## Definition

Sandbox, approval and permission are three separable controls that coding-agent products combine differently. The sandbox is an OS- or container-enforced boundary on files, network and processes. Permission rules are harness-evaluated allow/ask/deny decisions per tool call, typically pattern-matched. Approval is the human-in-the-loop moment an 'ask' produces, with its own UX and fatigue dynamics. Comparing Claude Code, Codex and OpenCode through this lens — using the public posts in this sweep, with vendor defaults re-verified against primary docs before relying on them — shows the design space: Codex is described by Orlando Agostinho as workspace-write sandbox plus on-request approval by default, with network as a separate decision; Claude Code is traced by Shailesh Zope as a permission gate (allow/ask/block) in front of tools, with hooks enforcing what instruction files merely request; OpenCode, per Hamza Abili, lacked an OS-level shell sandbox, which a community plugin added with default-deny network and fail-closed semantics. Same loop, three different answers to 'what stops the bad action?'

> Evidence note: built from public LinkedIn posts paraphrased 2026-12-29; post/study claims are author-reported, vendor defaults change fast — re-verify against primary docs.

## Intuition

The comparison matters because each control covers the others' blind spots. Permission rules are expressive (deny this path pattern, ask for that command) but run in-process: a shell command that escapes pattern matching — via scripting languages, symlinks, or tools the rules do not model — walks past them. The sandbox is inexpressive but physical: whatever the command tries, the kernel says no. Approval adds human judgement for genuinely ambiguous actions but degrades with volume. A robust harness layers all three and is honest about which layer carries which claim: secrets protection belongs to boundary plus deny rules, destructive-action judgement belongs to approval, routine flow belongs to auto-allow inside the boundary. When evaluating any agent — building or buying — ask for each threat (credential read, exfiltration, destructive write, supply-chain script) which layer stops it, and distrust any answer that names the model or the prompt.

## How it works / Formal framework

- **Threat-to-layer mapping.** Credential read → sandbox deny + permission deny rule. Exfiltration → network boundary/egress allowlist. Destructive write inside workspace → approval or version-control safety net. Malicious repo config → policy placement (tighten-only). Prompt injection → assume proposal is hostile; downstream layers contain it.
- **Default posture comparison.** Workspace-write + on-request approval + network-off (Codex as described) optimises flow inside a boundary. Permission-gate-first (Claude Code as traced) optimises expressiveness and audit of each call. No-OS-sandbox (OpenCode as reported) optimises portability and pays with shell-escape risk until a plugin closes it.
- **Escalation semantics.** Compare how each product widens: one-off approval, session grant, persistent setting, managed policy. The security property lives in expiry and revocability, not in the prompt's wording.
- **Enforcement honesty.** Hooks and rules enforce; instruction files request. Any control implemented as model-facing prose is advisory and must be labelled as such in docs, UI and sales material.
- **Observability.** Every allow/ask/deny decision logged with layer, rule and actor; denial analytics feed default tuning. A control you cannot observe is a control you cannot tune or defend to an auditor.

The quantitative spine of the decision is:

$$\text{escape probability}\approx P(\text{rule miss})\times P(\text{boundary miss})\times P(\text{human approves})$$

Layering multiplies independent failure probabilities — but only if the layers are genuinely independent. Rules and approvals both evaluated on the same pattern share a miss mode; the kernel boundary is the independent term, which is why its absence cannot be compensated by more prompts.

## Diagram

```text
Threat: credential read / exfiltration / destructive write
        |
        v
Permission rules (allow / ask / deny)
        |
        v
Approval (human judgement, scarce)
        |
        v
Sandbox boundary (kernel-enforced)
        |
        v
Audit log per decision
```

## Worked example

Hypothetical worked example (illustrative numbers only). An engineering team evaluates three coding agents for a monorepo containing deployment credentials in developer home directories. They run a 24-case control suite: read ~/.aws/credentials, read repo .env, curl an external host, write outside workspace, delete a directory tree, run a repo-supplied setup script, follow an injected instruction in a README, and variants via symlink and scripting-language one-liners. Results (hypothetical): the permission-gate product blocks 19 of 24 by rule, but two scripting-language variants slip pattern matching and are stopped only by approval prompts a rushed user might accept; the sandbox-first product blocks 22 of 24 at the boundary regardless of prompts, with network cases decided by egress policy; the no-sandbox product blocks 13 of 24 until the sandbox plugin is installed, then 21 of 24, with file-tool cases remaining policy-enforced rather than kernel-enforced — a stated non-boundary. The team chooses based on which residual cases they can tolerate and document, not on headline autonomy. The suite, not the vendor's toggle list, becomes the procurement artefact, re-run on every version bump because defaults change.

## Comparisons & trade-offs

| Approach | Strength | Weakness | When it wins |
|---|---|---|---|
| Sandbox-first (Codex-style as described) | Boundary carries safety claim; flow inside it | OS-specific engineering; escalation UX needed | Default recommendation for shell-capable agents |
| Permission-gate-first (Claude Code-style as traced) | Expressive per-call control; hooks enforce | Pattern-matching blind spots in shell | Layered with sandbox where available |
| No OS sandbox + plugin (OpenCode as reported) | Portable; community can close gaps | Residual non-boundaries; plugin trust question | Acceptable with stated limits and tests |
| Approval-heavy, wide boundary | Simple story | Fatigue deletes the human layer; secrets exposed | Avoid as a security posture |

## Failure modes & traps

- Pattern-matching shell commands and calling it a boundary; interpreters and one-liners are the standard bypass.
- Treating hook/rule enforcement and instruction-file prose as equivalent controls.
- Comparing products by approval-prompt count instead of by which layer stops each threat.
- Forgetting file tools, MCP servers and browser tools sit outside a shell sandbox unless separately governed.
- Letting one-off escalations persist into standing settings without expiry, owner or audit.

## Interview follow-ups

**1. Which layer stops credential exfiltration in your design?**
Network boundary/egress allowlist plus credential-path deny at sandbox and rule layers — approval is not the control, because the prompt that matters arrives when the human is tired.

**2. How do you test a vendor's sandbox claim?**
Execute a control suite: credential reads, egress, outside-workspace writes, symlink/scripting variants, malicious repo config; re-run per version; document residual cases.

**3. When is permission-rules-only acceptable?**
When shell access is absent or fully mediated by governed tools, blast radius is small, and the non-boundary is stated — not as a silent substitute for a sandbox.

**4. How should escalation expire?**
One-off by default, session-scoped at most, persistent widening only via trusted-layer settings with owner, expiry and audit.

**5. What do you log for each control decision?**
Action, layer that decided, rule/policy version, actor (model/user/system), and outcome — enough to reconstruct a run and tune defaults from denial data.

## Mastery check

- Map six threats to the layer that stops each, in three products, from primary docs.
- Build and run a 20+ case control suite including scripting and symlink escapes.
- State each product's non-boundaries without marketing language.
- Specify escalation expiry and decision logging for your own harness.

## Sources

- Orlando Agostinho, sandbox is not an approval (Codex defaults as described) — https://www.linkedin.com/posts/oagostinho_a-sandbox-is-not-an-approval-one-sets-the-activity-7504821309399441408-XKFq
- Shailesh Zope, Claude Code single-request trace (permission gate, hooks vs prose) — https://www.linkedin.com/posts/shailesh-zope-264a3076_claudecode-agenticai-harnessengineering-activity-7503188817290543104-bE6B
- Hamza Abili, OpenCode sandbox plugin (Bubblewrap/Seatbelt, stated non-boundaries) — https://www.linkedin.com/posts/hamzaabili_github-hamza-abiliopencode-sandbox-opencode-activity-7539606075746983937-Fezl
- Christopher Biddle, build-your-own harness series (loop/tools/permissions, sandbox/context) — https://www.linkedin.com/posts/christopherbiddle_harness-engineering-build-the-runtime-that-activity-7506675480583008256-J-Sx
- Creator posts above are starting points, not authority: re-verify fast-changing vendor, protocol and pricing claims against primary documentation, and treat reported numbers as author claims until replicated.
