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

## Deep dive — derivations, edge cases and decision rules

### Mechanism: shrinking the reachable action space

A contract's security value is measurable as the size of the action space it leaves reachable. A free-text SQL field admits effectively unbounded distinct operations; an enum of 12 metrics, 5 segments and a bounded date range admits a finite, enumerable set. In information terms, a parameter with $k$ allowed values carries at most $\log_2 k$ bits of attacker-controlled choice, so replacing strings with enums and bounded integers directly caps how much instruction an injected prompt can encode. Expected loss for a tool can be framed as

$$E[\text{loss}]=P(\text{misuse})\times \text{blast radius},\qquad \text{blast radius}\le \text{rows}\times\text{fields}\times\text{value per record}$$

Sandbox limits bound the second factor even when the first is not small: row caps, statement timeouts, egress denial and scoped credentials each truncate a different dimension of the radius.

### Second worked example (hypothetical)

Hypothetical: an analytics tool scans data at \$5 per TB. Unbounded, a manipulated query scanning 2 TB costs \$10 per call; a looping agent issuing 100 such calls costs \$1,000 before anyone notices. Capping scanned bytes at 10 GB per call bounds cost at $0.01\text{ TB}\times\$5=\$0.05$ per call and \$5 for 100 calls. On the data side, returning at most 1,000 rows of 8 aggregate fields exposes at most 8,000 values, versus a 100,000-row raw export exposing 800,000 values including identifiers. Sensitivity: raising the row cap to 10,000 for a legitimate export use case multiplies worst-case exposure tenfold, which is why that variant should be a separate, approval-gated tool rather than a larger default limit on the everyday one.

### Edge cases and failure modes

Redirects defeat naive URL allowlists: an allowed host can 302 to an internal metadata address, and DNS rebinding can make a checked hostname resolve privately at connect time; validate the final resolved IP. Time-of-check versus time-of-use gaps let a file path pass validation then be swapped for a symlink. Schemas without `additionalProperties: false` accept smuggled fields downstream systems may honour. Unicode homographs and control characters in identifiers bypass pattern checks that assume ASCII. A tool that times out client-side may still commit server-side, so timeout must pair with cancellation or idempotency. Tool output is itself untrusted: a returned document can carry instructions aimed at the next model turn.

### Decision rules

Classify each tool by side-effect class and require, before shipping, a written worst case: maximum rows, bytes, dollars and records affected in one call and in one hour. Default to no network egress, read-only filesystem plus scratch, and CPU/memory/wall-clock caps for any code execution. Reject schemas with unbounded strings where an enum or pattern is feasible, and fail validation on unknown fields. Rate-limit per tool and per user so a loop cannot convert a cheap read into a denial of service. Treat any contract change as a version bump requiring invalid-call-rate measurement on an evaluation set before rollout.

### Contract testing and catalogue governance

Contracts should be tested like APIs, with a conformance suite per tool: valid calls at boundary values (limit exactly 1 and exactly 100), invalid calls that must be rejected (unknown fields, out-of-range integers, malformed identifiers), and adversarial calls drawn from injection attempts. Run the suite in CI against the real implementation, not a mock, because drift between the model-facing schema and server validation is precisely the failure being hunted. Catalogue governance matters as tools accumulate: overlapping tools with similar names degrade selection accuracy, and deprecated tools left in the catalogue keep attracting calls. Version tools explicitly, log selection rates per tool, and retire tools whose call volume or success rate collapses. For sandboxing, test escape assumptions directly — attempt egress to a metadata address, write outside the scratch directory, and exceed memory in staging — rather than trusting configuration review. A sandbox control that has never been attacked in a test is a hypothesis, and the first real test will be conducted by an adversary through the model.

### Sources

- [JSON Schema specification](https://json-schema.org/specification)
- [gVisor documentation](https://gvisor.dev/docs/)

## Cheat sheet
- Contract = schema in, schema out, error taxonomy, side-effect class, timeout, cost.
- Enums and bounded types beat free text; validate server-side always.
- Structured errors: code + retryable + hint.
- Sandbox: least-privilege scoped tokens, no egress by default, resource caps, ephemeral FS.
- Block SSRF: host allowlists, private-IP denial, redirect checks.
- Worst-case analysis per tool before shipping it.
