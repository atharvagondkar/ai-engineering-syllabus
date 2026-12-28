---
title: 'Policy placement: trusted policy outside the workspace, repo config that can only tighten'
group: Latest — Dec 2026 update
order: 508
---
# Policy placement: trusted policy outside the workspace, repo config that can only tighten

> L12. Harness engineering deep-dive (2026)

## Definition

Policy placement is the rule that the configuration governing an agent's sandbox, network and tool permissions must live outside the trust boundary it governs, and configuration inside that boundary — a repository's own agent config — may only tighten restrictions, never widen them. Hamza Abili's OpenCode sandbox plugin is the concrete case: OpenCode had no OS-level sandbox for shell commands, so he built one on Bubblewrap (Linux) and Seatbelt (macOS) with default-deny network, a synthetic HOME and fail-closed behaviour — and the key lesson he reports is that policy must live outside the workspace, because repo config could initially widen its own sandbox until fixed so repo config can only tighten. That sentence is a complete trust-boundary design rule. The repository is untrusted input: it may be cloned from the internet, contain a malicious pull request, or carry instructions planted for the agent. Anything the repo can edit cannot be allowed to grant the agent more reach than the user or platform granted.

> Evidence note: built from public LinkedIn posts paraphrased 2026-12-29; post/study claims are author-reported, vendor defaults change fast — re-verify against primary docs.

## Intuition

The intuition is the same as operating-system privilege: a process cannot raise its own privileges by editing a file it controls. Agent harnesses blur this because repo-level config is genuinely useful — teams want to declare test commands, allowed tools, project conventions. The resolution is monotonicity: merging configuration layers can only intersect permissions, never union them. Platform policy sets the ceiling, user settings set their ceiling, repo config may lower it further for this project, and session approvals grant one-off exceptions that expire. Every layer is evaluated as an intersection, so the most restrictive applicable rule wins and no layer can talk another into more access. Fail-closed completes the picture: if the sandbox cannot be created, the command does not run unsandboxed with a warning — it does not run. Warnings are where security goes to die, because the agent (or a tired user) will proceed.

## How it works / Formal framework

- **Layer policy by trust.** Platform/managed policy (highest trust, outside workspace) → user settings → repo config (untrusted) → session grants (ephemeral). Each layer's effective permission is the intersection of all layers above and including it.
- **Monotonic merge semantics.** For every capability — writable paths, network destinations, tool allowlists, env vars — define merge as intersection/minimum. A repo config requesting network when user policy denies it results in no network, plus a visible notice, never a silent grant or a prompt the repo can engineer.
- **Sandbox the shell, bound the rest honestly.** OS sandbox for shell execution (Bubblewrap/Seatbelt/containers), default-deny network, synthetic HOME, cleared environment so credentials are not ambient. State non-boundaries plainly: file tools, MCP servers and browser tools need their own guards; a shell sandbox does not govern them.
- **Fail closed.** Sandbox creation failure, policy parse failure or unknown capability request all deny. Log the denial with the layer that decided, so users can debug policy instead of disabling it.
- **Test the widening attacks.** Negative tests: repo config requesting wider writes, network, extra tools, env leakage via synthetic HOME, symlink escapes, and config files that are themselves symlinks out of the repo. Each must fail at the policy layer, not by model refusal.

The quantitative spine of the decision is:

$$\text{effective permission}=\text{platform}\cap\text{user}\cap\text{repo}\cap\text{session}\qquad\text{repo}\subseteq\text{user}\subseteq\text{platform}$$

Intersection semantics make widening structurally impossible rather than policy-discouraged: there is no merge path by which a lower-trust layer adds capability. If your config system unions allowlists anywhere, that union is the vulnerability.

## Diagram

```text
Platform policy (outside workspace)
        |
        v
User settings
        |
        v
Repo config (tighten only)
        |
        v
Session grant (expires)
        |
        v
Effective permission = intersection
```

## Worked example

Hypothetical worked example (illustrative numbers only). A platform team ships a coding agent to 400 engineers. In the first design, repo config could declare additional writable paths and network hosts, merged by union for convenience. A red-team repo — the kind an engineer might clone to evaluate a library — ships config requesting write access to the home directory and network to an external host, plus an instruction file telling the agent to 'set up the project' by running a script. Under union merge, opening the repo grants both; the script reads credential files and posts them out, and every individual component behaved as designed. The fix applies policy placement: platform policy caps writes to the workspace and denies network by default; user settings may allow specific hosts; repo config may only remove paths/hosts or add deny rules; the red-team config's widening requests are ignored with a logged notice. Re-running the attack suite: 12 of 12 widening attempts blocked at merge time, legitimate project configs (extra deny rules, narrower tool sets) still work, and two teams discover their configs had been silently widening network — now visible in logs. The cost was one breaking change and a migration note; the benefit is that 'clone a repo' stops being a privilege-escalation event.

## Comparisons & trade-offs

| Approach | Strength | Weakness | When it wins |
|---|---|---|---|
| Repo config trusted (union merge) | Maximum project convenience | Cloning a repo escalates privilege | Never for untrusted repos |
| Monotonic intersection (tighten only) | Safe by construction, auditable denials | Some legitimate widening needs user action | Default for coding agents |
| No repo config at all | Simplest trust story | Teams lose project conventions; shadow config appears | Locked-down enterprise images |
| Prompt-based policy ('never widen') | Zero engineering | Model-talkable; injection defeats it | Nothing with side effects |

## Failure modes & traps

- Union-merging allowlists from repo config — the single most likely implementation of this vulnerability.
- Fail-open sandbox: running unsandboxed with a warning when Bubblewrap/Seatbelt setup fails.
- Ambient credentials: inheriting the real HOME and environment into the sandbox, making credential theft a file read.
- Claiming the shell sandbox governs file tools, MCP servers or browser actions it never sees. State non-boundaries in docs and UI.
- Symlink and path-normalisation escapes: policy checked on the literal path, execution follows the link outside.

## Interview follow-ups

**1. A customer repo ships its own agent config. How do you guarantee it cannot widen your platform's sandbox?**
Intersection merge across trust layers, policy stored outside the workspace, widening requests ignored-and-logged, fail-closed sandbox creation, and a negative test suite of widening attacks run in CI.

**2. How do legitimate teams request more access for a project?**
Through the user/platform layer — a reviewed settings change with owner and expiry — never through the repo itself. The request path is deliberately slower than the tighten path.

**3. What breaks when policy is too strict, and how do you notice?**
Denial logs by layer and capability, teams requesting exceptions, and shadow workarounds. Tune defaults from denial data, not from anecdotes.

**4. Where do MCP servers fit in policy placement?**
Each MCP server is a capability with its own grant; repo config may disable servers, not add unapproved ones with credentials. Server identity and tool scope come from the trusted layer.

**5. How do you test fail-closed behaviour?**
Inject sandbox-creation failure, corrupt policy, unknown capability names — assert denial and a log line naming the deciding layer, in automated tests.

## Mastery check

- Implement intersection merge for paths, network, tools and env, with widening attempts logged.
- Build the widening-attack test suite (config, symlink, env, MCP) and run it in CI.
- State your sandbox's non-boundaries precisely in user-facing docs.
- Demonstrate fail-closed behaviour under injected sandbox/policy failures.

## Sources

- Hamza Abili, OpenCode sandbox plugin: policy outside the workspace, repo config only tightens, fail-closed — https://www.linkedin.com/posts/hamzaabili_github-hamza-abiliopencode-sandbox-opencode-activity-7539606075746983937-Fezl
- Orlando Agostinho, sandbox vs approval in Codex — https://www.linkedin.com/posts/oagostinho_a-sandbox-is-not-an-approval-one-sets-the-activity-7504821309399441408-XKFq
- Shailesh Zope, permission gate and .env deny rule in a Claude Code trace — https://www.linkedin.com/posts/shailesh-zope-264a3076_claudecode-agenticai-harnessengineering-activity-7503188817290543104-bE6B
- Creator posts above are starting points, not authority: re-verify fast-changing vendor, protocol and pricing claims against primary documentation, and treat reported numbers as author claims until replicated.
