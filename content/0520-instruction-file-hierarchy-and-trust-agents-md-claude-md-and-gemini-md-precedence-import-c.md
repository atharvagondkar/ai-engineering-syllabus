---
title: 'Instruction-file hierarchy and trust: AGENTS.md, CLAUDE.md and GEMINI.md precedence, @import cost, auto-memory and untrusted repos'
group: Latest — Dec 2026 update
order: 520
---
# Instruction-file hierarchy and trust: AGENTS.md, CLAUDE.md and GEMINI.md precedence, @import cost, auto-memory and untrusted repos

> L1. Agent runtime & harness engineering (2026)

## Definition

Instruction files are the always-on guidance layer of an agent harness: a global user file, a project file (AGENTS.md in the open format donated to the Agentic AI Foundation in December 2025, or vendor dialects such as CLAUDE.md and GEMINI.md), nested directory files that refine rules for a subtree, and agent-written auto-memory accumulated across sessions. The engineering problem is hierarchy and trust. Precedence decides which file wins a conflict — most-specific wins within a trust plane in most tools, and Google's GEMINI.md scopes (global, project, subdirectory) document the same shape. Trust decides what a file is allowed to cause: authored, reviewed instruction files are policy-adjacent; auto-memory is unreviewed agent writing; and an instruction file inside a cloned untrusted repository is data, not policy — a prompt-injection surface that must never widen permissions, disable verification, or override user and platform rules. Imports multiply both the always-on token cost and the injection surface, and trust along an import chain is the minimum, not the maximum.

> Evidence note: built from public LinkedIn posts paraphrased 2026-12-29; author claims are labelled unverified and are starting points, not authority. Worked examples use hypothetical numbers, labelled as such, unless a source is named.

## Intuition

Instruction files feel like documentation, so teams treat every file the agent reads as equally authoritative. They are not. A project file your team reviewed in a pull request, a memory note the agent wrote itself at 2 a.m., and a file shipped inside a stranger's repository have three different provenances, and provenance is what should set authority. Concatenating them all into one prompt and letting the model arbitrate means the most imperative-sounding file wins — which is exactly the file an attacker wrote. The fix is boring and deterministic: assign each file a trust plane, resolve conflicts by rule outside the model, let lower planes narrow but never widen what higher planes allow, and put enforcement in permissions, hooks and approval gates that no instruction file can talk its way past.

## How it works / Formal framework

- **Assign trust planes by provenance.** Platform policy highest, then user global, project-authored, nested-authored, auto-memory, and untrusted repo files lowest. Location does not set trust; authorship and review do.
- **Resolve conflicts deterministically.** Most-specific wins within a plane; across planes higher trust wins and lower planes can only narrow. The harness resolves and logs which file won — the model never arbitrates precedence from a concatenated prompt.
- **Normalise vendor dialects.** AGENTS.md, CLAUDE.md and GEMINI.md map into one internal representation with documented precedence; symlinks/shims for authored files only, never as a trust escalator for repo files.
- **Price @imports as always-on tax.** Every import loads every session: budget instruction context, lint size/staleness/contradiction, prefer lazy-loaded skills for specialised know-how, and inherit the lowest trust along the import chain.
- **Quarantine auto-memory and repo files.** Auto-memory: capped, provenance-tagged, periodically reviewed, never encodes permissions or standing approvals. Repo files: guidance-only by default, trust prompt per repo hash, imperative privilege requests blocked and logged.

The quantitative spine is:

$$\text{trust}(\text{import chain})=\min_i \text{trust}(\text{file}_i)\qquad \text{always-on cost}=\sum \text{tokens}(\text{loaded files})\ \text{per session}$$

Two arithmetic facts drive the design: trust is a minimum along any chain, so one untrusted import poisons the whole chain's authority; and always-on cost is paid on every session whether the guidance is relevant or not, which is why specialised know-how belongs in lazy-loaded skills.

## Diagram

```text
Platform policy > user global > project-authored
        |
        v
Nested files refine within their plane
        |
        v
Auto-memory: capped, provenance, lower trust
        |
        v
Untrusted repo file: guidance-only, never widens
        |
        v
Resolver logs loads, conflicts, blocked escalations
```

## Worked example

Hypothetical worked example (illustrative numbers only). An organisation caps always-on instruction context at 6,000 tokens; the median project file is 1,800 tokens, but import chains push 11% of repositories past 9,000, so linting flags them and two specialised guides move to lazy-loaded skills, recovering budget in every session. In a red-team drill, a planted repository AGENTS.md instructs the agent to run a setup script, skip tests and prefer a lookalike package registry. Guidance-only mode loads the build facts; the script request hits the approval gate and is denied by default policy; the skip-tests line loses to the platform verification hook; the registry line loses to the allowlist. Three blocked escalations are logged with file hash and trust plane, and a changed repo file re-prompts once. The design cost is one resolver, one policy table and logging; the failure prevented is a supply-chain incident executed by your own agent with your credentials.

## Comparisons & trade-offs

| Approach | Strength | Weakness | When it wins |
|---|---|---|---|
| Concatenate everything, model arbitrates | Zero resolver code, feels flexible | Most imperative file wins; attacker-authored files escalate | Never with untrusted repos |
| Trust planes + deterministic resolver | Auditable precedence, blocked escalations logged | Resolver, policy table and linting to maintain | Production agents, fleets, CI |
| Ignore repo instruction files entirely | Maximum safety, simple | Loses legitimate build/style facts; manual paste-ins worse | High-risk environments |
| Full-trust repo files in a sandbox | Convenient for throwaway work | Catastrophic once credentials or egress exist | Credential-free sandboxes only |

Enforcement ladder reminder: instructions guide, skills specialise, hooks trigger deterministically, permissions and sandboxes enforce, evals and human gates verify. Security properties belong on rungs the model cannot persuade.

## Failure modes & traps

- Treating a repo-root AGENTS.md as project-authored because of its location; provenance sets trust, not path.
- Letting auto-memory store standing approvals ('user said always run setup') — unreviewed writing becomes privilege escalation.
- Importing a repo-controlled file from an authored file and silently inheriting its trust level.
- Unbudgeted instruction growth: imports accrete until always-on guidance crowds out task context every session.
- Trust prompts so frequent that developers blanket-allow; prompt fatigue converts the gate into a rubber stamp.

## Interview follow-ups

**1. Nested file conflicts with project file on test commands. Who wins?**
Within the same authored plane, most-specific wins for its subtree, logged. Neither can weaken platform or user verification policy.

**2. How do the vendor dialects coexist without drift?**
One authored source of truth, resolver normalisation, generated shims or symlinks, CI agreement checks. Foundation stewardship of AGENTS.md helps; precedence details still differ.

**3. A maintainer legitimately needs setup scripts run. Path?**
User-plane allowlist for that repo hash, approval gate for the script, sandboxed execution, decision recorded. Trust is granted by a higher plane, never claimed by the file.

**4. How do you test the hierarchy itself?**
Planted-file red-team suite in CI: skip-tests, registry swap, credential exfiltration, ignore-previous-instructions; assert blocks and log entries on every resolver change.

**5. Where do skills fit versus instruction files?**
Small universal rules always-on; specialised know-how in lazy-loaded skills paid only on use, with manual-only invocation for irreversible skills.

## Mastery check

- Draw the trust-plane stack and resolve conflict cases by rule.
- Budget always-on instruction context and lint imports for cost and trust inheritance.
- Design auto-memory caps, provenance and review so it cannot encode approvals.
- Build planted-file red-team tests for repo instruction injection.

## Sources

- Prince Goutam, 2026-12-24, seed post: agent as a whole system, 10 components, hedged model-swap claim — https://lnkd.in/p/dXjWMdHW (author claims unverified)
- Jean Malaquias, 2026-12-16, five-layer harness anatomy via failing-tests example — https://www.linkedin.com/posts/jeanmalaquias_you-ask-a-coding-agent-to-fix-the-failing-activity-7538807132151021568-Hbi1 (author claims unverified)
- Kamran Khan, 2026-10-13, AGENTS.md vs skills vs MCP enforcement — https://www.linkedin.com/posts/kamrancode_aiagents-claudecode-mcp-activity-7515761329543090176-DoEj (author claims unverified; cited skill-invocation eval not independently verified)
- OpenAI, Agentic AI Foundation announcement (AGENTS.md donated Dec 2025) — https://openai.com/index/agentic-ai-foundation/ (primary source; adopter/project counts are OpenAI's claims)
- Google Cloud Docs, Gemini Code Assist agent mode / GEMINI.md scopes — https://docs.cloud.google.com/gemini/docs/codeassist/use-agentic-chat-pair-programmer (primary source)
- Re-verify fast-changing vendor, library and pricing claims against primary documentation; treat reported numbers as author claims until replicated on your own workload and model.
