---
title: Tool contract design and sandboxing
group: TRACK C — AI Engineering (builder track)
order: 154
---
# Tool contract design and sandboxing

## Definition
A tool contract is the machine-checkable agreement between an agent and a capability it may invoke: name, typed input schema, typed output schema, error taxonomy, side-effect class (read-only, reversible write, irreversible), timeout, and cost. Sandboxing is the enforcement layer around execution — least-privilege credentials, network egress rules, filesystem isolation, resource limits — so that even a manipulated or confused model cannot exceed the contract's blast radius. The contract is what the model sees; the sandbox is what reality enforces.

## Intuition
A good tool is like a bank teller window: a narrow slot, a form with required fields, and no way to reach the vault. If you instead hand the model a general shell and a database connection string, every prompt injection in every document it reads becomes a potential full compromise. Narrow, typed, single-purpose tools convert an unbounded security problem into a finite list of auditable operations.

## How it works / Formal theory
Design inputs as enums and bounded types rather than free text wherever possible: `status: enum[open, closed]`, `limit: int 1..100`, `account_id: pattern ^acct_[0-9]+$`. Validate server-side with the same schema shown to the model; never trust model-generated arguments. Outputs should be compact and structured — identifiers and summaries, not raw dumps — with explicit truncation flags. Errors return a code, a retryable boolean, and a corrective hint the model can act on:

```text
{"error": "ORDER_NOT_FOUND", "retryable": false,
 "hint": "Check the order id format: ord_ followed by 8 digits."}
```

Sandbox tiers escalate with risk: read-only APIs run with scoped tokens; code execution runs in a container or microVM with no network, a read-only filesystem except a scratch directory, CPU/memory/wall-clock limits (e.g. 2 vCPU, 1 GiB, 30 s), and seccomp-style syscall filtering. Credentials are injected by the harness per call, never present in the model's context, and scoped to the single operation — a refund tool's token can refund, nothing else.

## Diagram

```text
  model proposes call        harness enforces contract        sandbox
  +----------------+   validate schema/args   +-----------+  +----------+
  | tool name+args | -----------------------> | allowlist |->| isolated |
  +----------------+   reject: structured err | quotas    |  | no net/  |
         ^              {retryable, hint}     | timeout   |  | fs scope |
         |                                     +-----------+  +----+-----+
         +------------- typed result / structured error <---------+
```

## Worked example
Hypothetical: an analytics agent with a `run_sql` tool. Version one accepted arbitrary SQL against production; a test prompt injection in a support ticket coaxed it into `SELECT`ing a users table with emails. Version two: the tool accepts a named metric from an enum plus date range and segment enum, compiles to parameterised SQL server-side, runs against a read replica with a 10-second statement timeout and 1,000-row cap, and masks PII columns at the view level. Capability dropped slightly — ad-hoc queries now need a new metric definition — but the worst case fell from data exfiltration to "wrong aggregate number".

## Comparisons & trade-offs
| Design | Flexibility | Safety | Maintenance |
|---|---|---|---|
| Generic shell/SQL tool | Highest | Poor; injection = compromise | Low upfront, high incident cost |
| Typed narrow tools | Bounded by catalogue | Strong; finite blast radius | New tool per capability |
| Typed tools + approval for writes | Bounded | Strongest for irreversible ops | Approval UX to build |
| Code interpreter in sandbox | High for computation | Good if egress blocked | Sandbox infra to run |

## Failure modes & traps
Schema drift: the model-facing description says one thing, the implementation another, producing systematic invalid calls. Overly permissive string fields that smuggle instructions into downstream systems (a `notes` field rendered in an admin UI is stored XSS waiting to happen). Secrets leaking through tool outputs — error messages echoing connection strings. Timeout mismatch: tool times out at 30 s but the underlying job keeps running and later commits. And the classic: read-only in name, but the "search" tool accepts a URL, enabling SSRF against internal metadata endpoints; allowlist hosts and block private IP ranges.

## Interview follow-ups
**Q: Model keeps sending invalid arguments. Fix?** A: Tighten the schema (enums, patterns), add examples in the description, return corrective errors, and validate server-side regardless — then measure invalid-call rate per tool.
**Q: How do you sandbox code execution?** A: Isolated container/microVM, no network egress, read-only FS plus scratch, CPU/memory/time limits, dropped privileges, per-run ephemeral environment.
**Q: Where do credentials live?** A: In the harness, injected per call, scoped to the operation, short-lived; never in prompts, state, or tool outputs.
**Q: Read-only tool — is it safe?** A: Not automatically: SSRF, data exfiltration via returned content, and cost abuse (expensive queries) all apply to reads.
**Q: How granular should tools be?** A: One verb, one resource, bounded parameters. If a tool needs a `mode` flag with five behaviours, it is five tools wearing a trench coat.

## Implementation notes
Generate the model-facing tool description from the same schema object used for server-side validation, so the two cannot drift apart. Include one positive example and one common-mistake example per tool; models imitate examples more reliably than they parse prose rules. Keep the tool catalogue small and orthogonal — overlapping tools with similar names are a leading cause of wrong-tool selection, and selection accuracy degrades as catalogues grow past a few dozen entries, at which point retrieval over tool descriptions or hierarchical routing becomes worthwhile. Rate-limit per tool and per user, because a looping agent can otherwise convert a cheap read tool into a denial-of-service against your own backend. Log every invocation with argument hashes and outcome codes; a rising invalid-argument rate after a model upgrade is an early-warning signal that the new model reads your schemas differently. For destructive tools, add a dry-run mode that returns what would happen; agents can self-check with it, and humans reviewing approvals get a concrete preview. Review contracts whenever the underlying API changes, and treat a contract change like an API version bump, with evaluation runs before rollout.

## Cheat sheet
- Contract = schema in, schema out, error taxonomy, side-effect class, timeout, cost.
- Enums and bounded types beat free text; validate server-side always.
- Structured errors: code + retryable + hint.
- Sandbox: least-privilege scoped tokens, no egress by default, resource caps, ephemeral FS.
- Block SSRF: host allowlists, private-IP denial, redirect checks.
- Worst-case analysis per tool before shipping it.
