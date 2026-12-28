---
title: Opaque-agent delegation design
group: Latest — Dec 2026 update
order: 306
---
# Opaque-agent delegation design

## Definition

Opaque-agent delegation means handing another agent an outcome to achieve — a goal, constraints and an expected artifact — without sharing your prompts, memory, tools, chain-of-thought or internal state, and without receiving theirs. The delegate is a black box behind a contract: you specify inputs, success criteria and budget; it returns a result you verify before acting on. A2A is built on exactly this premise, in contrast to frameworks where agents share a context window and effectively co-author one reasoning trace.

## Intuition

Hiring a translator is opaque delegation: you send the document, deadline and glossary, and you check the returned translation. You do not sit inside their head, lend them your notebook, or let them read your diary "for context." Sharing everything feels collaborative but creates coupling: their prompt injection becomes your prompt injection, their memory leak becomes yours, and neither side can change internals without breaking the other. Opacity is what lets two teams — or two vendors — improve independently.

## How it works / Formal theory

A delegation packet contains five things: the objective in outcome terms ("produce a reconciliation report for March, discrepancies > ₹10,000 flagged"), the minimum data required, explicit constraints (deadline, budget, data-handling rules, what must not be done), the artifact schema expected back, and how success will be checked. Data minimisation is a design step, not a courtesy: every field sent is a field that can leak, be logged by a third party, or be memorised into another tenant's context.

Verification is the other half. Because you cannot inspect reasoning, you verify the artifact: schema validation, deterministic checks (totals recompute, citations resolve, dates in range), an eval or rubric score, and provenance metadata (which agent, which taskId, when). Only after verification does the result enter your own state or trigger side effects.

```text
delegate(objective, minimal_data, constraints, schema, budget)
  -> artifact
accept iff schema_valid(artifact)
        AND deterministic_checks(artifact) pass
        AND rubric_score(artifact) >= threshold
        AND cost <= budget AND latency <= deadline
else: reject / retry with feedback / escalate — never silently use
```

Budget the boundary: tokens, wall-clock, money and number of clarification rounds. An opaque delegate that can ask unlimited follow-ups or run unbounded tools converts your fixed-price subtask into an open-ended liability.

## Diagram

```text
+--------------------------------------------------------------------+
| Opaque-agent delegation design                                     |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 1. Send outcomes + constraints + schema                            |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 2. Minimise data: every field sent is a field that can leak        |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 3. Verify artifacts deterministically before any side effect       |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 4. Bound budget, deadline and clarification rounds in the contract |
+--------------------------------------------------------------------+
```


## Worked example

Hypothetical: your support agent delegates "draft a refund decision" to a specialist agent run by another team. You send the order summary, policy version and refund cap — not the full chat history with the customer's address and payment hints. The delegate returns a structured artifact: decision, amount, policy clause cited, confidence. Your harness checks amount ≤ cap, clause exists in the cited policy version, and decision ∈ {approve, deny, escalate}. In a trial of 200 cases (hypothetical), 6 artifacts fail schema or clause checks and are routed to humans; the other 194 proceed. Without verification, those 6 — including one citing a repealed clause — would have moved money.

## Comparisons & trade-offs

| Style | Coupling | Debuggability | Security surface | Best for |
| --- | --- | --- | --- | --- |
| Opaque delegation (A2A-style) | Low; contract only | Artifact-level; internals hidden | Small, minimised payloads | Cross-team/vendor, regulated data |
| Shared-context multi-agent | High; common prompt/memory | Full trace visible | Injection propagates freely | One team, one codebase, prototypes |
| Direct tool call (MCP-style) | Medium; schema-bound | Deterministic inputs/outputs | Tool permissions | Known operations, no judgement needed |
| Human handoff | Low | Human explains | Human judgement | High stakes, ambiguous criteria |

## Failure modes & traps

- **Context dumping:** sending the whole conversation "so it has everything" leaks PII and anchors the delegate on irrelevant or poisoned content.
- **Trusting fluent artifacts:** a well-formatted report can contain invented numbers; unverified acceptance is the classic opaque-delegation failure.
- **Underspecified success:** "research competitors" with no schema or criteria returns unusable prose and no way to reject it objectively.
- **No budget or deadline:** the delegate loops, and you discover the cost on the invoice.
- **Acting before verifying:** wiring the artifact straight into a payment or email tool removes the only checkpoint opacity allows.
- **Leaking through feedback:** retry messages that reveal your full internal state gradually dissolve the boundary.

## Interview follow-ups

**Q1. What context do you send an opaque agent?** The minimum sufficient for the outcome: objective, relevant data extracts, constraints, output schema. If a field would embarrass you in their logs, it does not go.

**Q2. How do you trust a result you cannot inspect?** You do not trust; you verify — schema, recomputed totals, resolvable citations, rubric evals, and sampling human review to calibrate the automated checks.

**Q3. When is opacity the wrong choice?** When tight iterative co-reasoning is the point — pair-programming-style tasks inside one trust boundary — or when latency budget cannot afford serialised handoffs.

**Q4. How do you handle a delegate that needs clarification?** Bounded input-required rounds with specific questions; if it still cannot proceed, it returns a partial artifact plus what is missing, rather than guessing.

**Q5. Who is accountable for a bad artifact?** The delegating system that acted on it. Opacity transfers execution, not responsibility, which is why verification and audit logs sit on your side.

## Deep dive — derivations, edge cases and decision rules

### Verification converts trust into a measurable false-accept rate

Opacity means you cannot inspect the delegate's reasoning, so the quality of the delegation is exactly the quality of your acceptance test. Suppose a delegate produces a defective artifact with probability $q$, and your verification pipeline — schema checks, deterministic recomputation, rubric scoring — catches a defect with probability $d$, independently of defect type. The false-accept rate is $q(1-d)$, and the expected loss per task is $q(1-d)L$ for loss $L$ per bad acceptance, against verification cost $v$ plus false-reject cost: good artifacts rejected with probability $f$ and rerouted to humans at cost $H$. Delegation beats doing the work yourself at cost $C$ when

$$v + q(1-d)L + (1-q)fH \;<\; C.$$

Each term suggests a different investment. Raising $d$ through deterministic checks (totals recompute, citations resolve, dates in range, amounts within caps) is usually cheaper than raising rubric quality, because deterministic checks have $f \approx 0$. Rubric judges raise $d$ for semantic defects but also raise $f$, and their errors correlate with the delegate's when both use similar models — independence is the hidden assumption, and a judge from the same model family reviewing the same phrasing often shares the blind spot that produced the defect.

### A second quantified example (hypothetical)

Hypothetical: a logistics firm delegates customs-document drafting to an external agent at a fee equivalent to 300 rupees per shipment, versus 900 rupees of in-house analyst time. In a 1,000-shipment trial, 7% of drafts contain a material error ($q = 0.07$); deterministic checks on tariff codes, weights, and declared values catch 80% of those ($d = 0.8$), leaving a false-accept rate of 1.4%. If an undetected error costs on average 12,000 rupees in penalties and rework, expected loss is $0.014 \times 12{,}000 = 168$ rupees per shipment; verification costs 60 rupees and false rejects send 3% to analysts at 900 rupees, adding 27. Total expected cost is about $300 + 60 + 168 + 27 = 555$ rupees, comfortably below 900. Sensitivity check: if the delegate's error rate doubles to 14% after a regulation change — precisely when its training data goes stale — expected loss doubles to 336 and total cost reaches 723, still viable but with margin halved; if $d$ simultaneously drops to 0.5 because new tariff codes break the deterministic checks, expected loss hits 840 and delegation becomes more expensive than in-house work. The trigger to suspend delegation is therefore a joint move in $q$ and $d$, which only shows up if both are measured continuously on sampled human review.

### How opaque delegation fails quietly

The dangerous failures are silent successes: artifacts that pass schema and rubric checks while being wrong in ways your checks do not cover, such as a reconciliation that balances because two errors cancel, or a summary that omits the one clause that mattered. Specification gaming follows: once the delegate optimises for your rubric, rubric score and true quality decouple, and rising scores can accompany falling accuracy. Context starvation is the mirror failure — minimising data so aggressively that the delegate must guess at missing constraints, then blaming the delegate for guesses your packet forced. There is also a coupling trap in "helpful" transparency: asking the delegate to return its reasoning invites you to trust fluent rationales, which correlate weakly with correctness and reintroduce the shared-context coupling opacity was meant to remove.

### Decision rules

- If a check can be made deterministic, then implement it before adding any model-based judge; it raises $d$ without raising $f$.
- If $q(1-d)L$ exceeds the fee saving versus in-house work, then suspend delegation for that task type until $q$ or $d$ measurably improves.
- If a field does not change the delegate's decision in ablation tests, then remove it from the packet, however convenient it is to send the whole record.
- If an artifact triggers an irreversible side effect, then require a second, independent verification path or human approval regardless of rubric score.

### Sources

- [A2A Protocol specification](https://a2a-protocol.org/dev/specification/)
- [A2A project repository](https://github.com/a2aproject/A2A)

## Cheat sheet

- Send outcomes + constraints + schema; keep prompts, memory and tools private.
- Minimise data: every field sent is a field that can leak.
- Verify artifacts deterministically before any side effect.
- Bound budget, deadline and clarification rounds in the contract.
- Opacity = independent evolution + smaller blast radius, paid for with verification work.

## Primary sources & fact-check

- [A2A Protocol specification (v1.0.0; `spec/a2a.proto` is the normative data model)](https://a2a-protocol.org/dev/specification/)
- [A2A Protocol — Agent Discovery / Agent Card](https://a2a-protocol.org/latest/topics/agent-discovery/)

*Checked 2026-12-26 against the primary source(s) above; vendor/protocol names, defaults and deprecations change — re-verify before relying on them in a design or interview answer.*
