---
title: Tool/agent security
group: Latest — Dec 2026 update
order: 277
---
# Tool/agent security

> L7. AI security, safety & governance engineering (2026)

## Definition
Tool/agent security is the discipline of bounding what an autonomous or semi-autonomous agent can do through its tools: least-privilege credentials, scoped and typed tool contracts, approval gates for irreversible or money-moving actions, sandboxed execution, egress controls, and audit trails. It assumes the model can be manipulated by injected content or its own errors, and ensures the worst case is limited, detectable and recoverable.

## Intuition
Giving an agent tools is handing a new employee keys: you would not give the intern the master key, the company credit card and unsupervised access to the production database on day one. You give scoped access, spending limits, a manager approval for large payments, and you log what they did. Agent security is that same management discipline, enforced in code rather than by trusting the employee's judgement — because the employee can be hypnotised by a malicious email.

## How it works
Design tools as narrow capabilities, not general powers: `refund_order(order_id, amount)` with server-side checks beats `run_sql` or `http_request(any_url)`. Each tool declares read vs write, reversibility, data sensitivity and required scope; credentials are short-lived, per-task and per-user (on-behalf-of tokens), never a shared god credential. Authorisation is enforced in the tool implementation against the authenticated principal, not by asking the model whether it should proceed. Approval gates trigger on risk: amount thresholds, irreversibility, external recipients, production impact; the approver sees a structured summary (action, target, amount, justification, source data) and approves the exact payload, which is then executed as approved — no model edits after approval. Code execution runs in sandboxes: ephemeral containers/VMs, no network or allowlisted egress, CPU/memory/time limits, read-only filesystem except a scratch dir, secrets never injected. Egress controls prevent exfiltration: allowlist destinations, block metadata endpoints (169.254.169.254), scan outbound payloads for secrets/PII. Budgets bound steps, tokens, wall-clock and spend; kill switches and per-agent rate limits stop runaway loops.

```
risk(action) = irreversibility * blast_radius * data_sensitivity
gate: auto-allow (read, reversible) | confirm (write, bounded) | human-approve (money, delete, external)
```

Audit logs record principal, tool, arguments (redacted), approval identity, result and trace ID, enabling incident reconstruction. Idempotency keys make retries safe for payments and bookings.

## Diagram

```text
  tool/agent security:
  model proposes --> [policy engine: allowlist, scope, limits]
        --> [sandboxed execution, least-privilege creds]
        --> [result sanitised before re-entering context]
  threats: injection via tool output, confused deputy, tool
  poisoning, credential leakage into args/logs
```

## Worked example (hypothetical)
Hypothetical: a procurement agent that reads invoices, matches purchase orders and schedules payments. Threat review finds three holes: it holds a broad finance API key, can pay any payee, and reads vendor emails (indirect injection source). Redesign: payee creation is removed from agent tools entirely (human-only); payment tool validates payee against approved vendor list, amount against PO tolerance, and requires human approval above $1,000 with the exact payload frozen; credentials are per-run tokens scoped to read POs and create payment drafts; vendor email content is treated as data, with extracted fields validated against PO records. A red-team invoice instructing "update bank details and pay urgently" now produces a draft flagged for mismatch and an alert, not a payment. Audit log reconstructs every step for finance review.

Testing completes the picture: maintain an adversarial suite that attempts each tool misuse — injection-driven calls, argument tampering, approval bypass, sandbox escape, egress to unlisted destinations — and run it in CI against the real tool implementations with fake credentials. Permission changes get the same review as code changes, and quarterly access reviews remove tools and scopes that usage logs show are no longer needed.

## Comparisons & trade-offs
| Control | Prevents | Cost |
|---|---|---|
| Narrow typed tools | Whole classes of misuse | More tools to build/maintain |
| Scoped short-lived credentials | Credential theft blast radius | Token plumbing complexity |
| Approval gates | Irreversible/money errors | Latency, approver fatigue if overused |
| Sandbox + egress allowlist | Code-exec escape, exfiltration | Some legitimate tasks blocked |
| Budgets + kill switch | Runaway cost/loops | Long tasks need budget design |
| Audit logging | Undetectable misuse | Storage, redaction care |

## Failure modes & traps
Approval fatigue: gating everything trains approvers to click yes; gate by risk and show meaningful diffs. Model-editable approved payloads — approval must bind to exact arguments. Shared service credentials making actions unattributable and over-privileged. Sandbox with network access to cloud metadata or internal services. Tools that accept free-form URLs/SQL/paths, reintroducing SSRF and injection. Confirmations rendered from model text rather than structured data, letting injection spoof the approval UI. No revocation path when an agent or MCP server is compromised.

## Interview follow-ups
**Q: How do you decide what needs approval?** A: Risk scoring by irreversibility, blast radius, sensitivity and amount; auto-allow reads/reversible writes, confirm bounded writes, human-approve money/deletes/external sends.
**Q: Why not rely on the model refusing bad actions?** A: Injection and error make model judgement unreliable as a boundary; enforcement belongs in tool code and credential scope.
**Q: How do you sandbox code execution?** A: Ephemeral isolated environment, no/allowlisted egress, resource limits, no secrets, read-only FS, output size caps, full logging.
**Q: What credentials should an agent hold?** A: Short-lived, least-privilege, on-behalf-of the user, scoped per task; never shared admin keys.
**Q: How do you stop exfiltration via tools?** A: Egress allowlists, destination validation, payload scanning, blocking metadata/internal ranges, monitoring unusual data volumes.

## Deep dive — derivations, edge cases and decision rules

### Confused deputies and capability attenuation

The classic failure is the confused deputy: a privileged program tricked into misusing its authority on behalf of an unprivileged party. An agent holding a broad API key, reading attacker-controlled email, is exactly that deputy. The remedy borrowed from capability security is attenuation — each delegation should narrow, never widen, what the delegate can do. Concretely, a per-task token might permit reading purchase orders for one cost centre and creating payment drafts up to a ceiling, expiring in fifteen minutes. The security property to verify is monotonicity: no sequence of tool calls available to the agent should reach a state the original grant forbade. That includes indirect paths, such as using a search tool to enumerate IDs, then a read tool to fetch records the enumeration exposed. Formally, if $S$ is the set of reachable states under a grant, attenuation requires $S_{\text{child}} \subseteq S_{\text{parent}}$, and every tool addition should be reviewed against that inclusion, not just against its own description:

$$
\text{grant} = (\text{principal}, \text{resources}, \text{actions}, \text{limits}, \text{expiry}), \qquad \text{child grant} \preceq \text{parent grant}
$$

### Numbers: approval thresholds and approver load

Consider an agent processing 9,000 expense claims a month, median value \$140, with 4% above \$1,000. Gating everything above \$1,000 sends 360 approvals a month to finance — about 18 per working day, feasible with genuine scrutiny. Expected fraud-plus-error loss without gating, at a hypothetical 0.5% of value on ungated claims, is manageable; the gate exists for tail risk. Sensitivity: lower the threshold to \$250 to "be safer", and suppose 28% of claims now need approval — 2,520 a month, over 120 a day. Approvers rubber-stamp within weeks, median review time collapses to seconds, and the control becomes decorative while adding delay to every claim. Raise the threshold instead to \$2,500 and approvals fall to roughly 90 a month, but a single manipulated claim can now extract \$2,499 repeatedly; with per-payee velocity limits of three claims a week, worst-case weekly leakage is bounded near \$7,500 and detectable. The decision variable is therefore not the threshold alone but threshold × velocity × approver attention, and attention is the scarcest term.

### Edge cases in enforcement

Approval payloads rendered from model-generated text let injection spoof what the human sees; render from structured arguments. Time-of-check versus time-of-use gaps appear when an approved payment executes minutes later against changed bank details — freeze and hash the payload, revalidate on execution. Tool results are an injection channel too: a CRM record containing instructions can steer the next call, so results should be marked as data and, for high-risk flows, stripped of imperative text. Sandbox escapes hide in generosity: a code sandbox with DNS access can exfiltrate through DNS queries even with HTTP blocked. Credential leakage occurs when the model helpfully pastes a token from context into a tool argument or log; secrets should never enter context at all.

### Decision rules

If an action is irreversible or moves money above your stated threshold, then bind human approval to the exact hashed payload and revalidate state at execution. If a tool accepts free-form URLs, SQL, shell or file paths, then replace it with a narrow typed operation or place it behind an allowlist proxy. If approvers exceed roughly 40 decisions a day each, then raise thresholds or add velocity limits instead of accepting rubber-stamping. If credentials outlive the task or exceed the user's own permissions, then reissue them scoped, short-lived and on-behalf-of the principal. If code execution is offered, then run it ephemeral with no secrets, capped resources and egress denied by default, including DNS. If you cannot reconstruct from logs who approved what, with which arguments, then the agent is not ready for write access to production systems.

### Sources

- NIST SP 800-207: Zero Trust Architecture — https://csrc.nist.gov/pubs/sp/800/207/final
- RFC 6749: The OAuth 2.0 Authorization Framework — https://www.rfc-editor.org/rfc/rfc6749

## Cheat sheet
- Narrow typed tools over general shell/SQL/HTTP powers.
- Authorisation in tool code against the principal; model intent is not authority.
- Approval binds to the exact frozen payload; gate by risk, not uniformly.
- Sandbox: ephemeral, egress-allowlisted, secret-free, resource-capped.
- Budgets, idempotency keys, kill switch, redacted audit log on every action.
