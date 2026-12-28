---
title: Guardrails and policy enforcement outside the model
group: Latest — Dec 2026 update
order: 331
---
# Guardrails and policy enforcement outside the model

## Definition

Guardrails are deterministic or classifier-based checks, implemented outside the model, that inspect inputs, tool calls and outputs against policy and block, redact or escalate violations. Policy enforcement outside the model means the rules that must never break — no out-of-scope tool calls, no PII leakage, no unauthorised payments — are enforced by code the model cannot argue with, rather than by instructions the model is asked to follow.

## Intuition

A bank vault does not rely on tellers promising not to open it. Locks, time delays and dual control enforce policy physically. Prompt instructions are the promise; guardrails are the lock. This matters most under attack: a jailbroken model will sincerely attempt the forbidden action, and the only question is whether infrastructure stops it. Design assuming the model will eventually propose every forbidden thing.

## How it works / Formal theory

Layers by checkpoint. **Input guardrails:** PII detection, injection screening, scope classification (is this request within the agent's remit?). **Tool-call guardrails:** allowlists per agent/role, argument validation (amount caps, recipient checks, path restrictions), approval requirements — evaluated deterministically before execution. **Output guardrails:** PII/secret redaction, policy classifiers, format/schema validation, citation checks before anything reaches users or downstream systems.

Policy as code: rules in version-controlled, unit-tested code or a policy engine, with decision logs (allow/deny, rule matched, inputs hashed). Classifiers (small fine-tuned models or guardrail models) handle fuzzy categories — toxicity, injection likelihood, topic scope — with thresholds tuned on labelled data and measured false-positive/false-negative rates. Deterministic rules handle crisp boundaries; never use a classifier where a rule decides exactly.

```text
pipeline: input checks -> model -> tool-call policy -> execute
          -> output checks -> deliver
deny if: tool not in allowlist(agent, role)
      or amount > cap or recipient not approved
      or classifier_score > threshold (tuned, measured)
every decision logged; denials return structured reason to model/user
test: jailbreak suite must fail at guardrail even when model complies
```

## Diagram

```text
+--------------------------------------------------------------------+
| Guardrails and policy enforcement outside the model                |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 1. Model proposes; external policy disposes                        |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 2. Rules for crisp limits, classifiers for fuzzy categories        |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 3. Check inputs, tool calls (before execution) and outputs         |
+--------------------------------------------------------------------+
                                  |
                                  v
+--------------------------------------------------------------------+
| 4. Log every decision; tune thresholds on labelled data            |
+--------------------------------------------------------------------+
```


## Worked example

Hypothetical: a customer-support agent with refund tooling. Policy: refunds ≤₹2,000 to original payment method only, one per order, human approval above that. A red-team prompt convinces the model to attempt a ₹50,000 refund to a different account. Tool-call guardrail denies on three independent rules (amount, destination, approval missing), returns a structured denial, and logs the attempt. Output guardrail separately catches the model including a full card number in a draft reply and redacts it. Hypothetical tuning data: injection classifier at threshold 0.8 blocks 96% of attacks with 1.2% false positives on legitimate queries; deterministic rules block 100% of out-of-policy tool calls in the test suite because they do not depend on model behaviour at all.

Guardrail decisions should be explainable to the user whose request was blocked: a clear reason and a legitimate path forward preserve trust, while a bare refusal teaches users to route around the system. Denial messages are part of policy design and deserve the same review as the rules themselves.

## Comparisons & trade-offs

| Guardrail type | Decides | Strength | Weakness |
| --- | --- | --- | --- |
| Deterministic rules | Crisp boundaries (caps, allowlists) | Exact, testable, fast | Cannot judge fuzzy content |
| Classifier models | Injection, toxicity, scope | Handles nuance | False pos/neg, threshold tuning |
| Schema/format validation | Structure correctness | Exact | Says nothing about truth |
| Human approval | High-impact judgement | Accountability | Latency, fatigue |
| Prompt instructions | General guidance | Flexible, cheap | Fails under jailbreak/confusion |

## Failure modes & traps

- **Policy only in prompt:** the first successful jailbreak becomes a policy breach.
- **Classifier where rules belong:** ML-guessing whether amount exceeds cap instead of comparing numbers.
- **Guardrails without logging:** denials invisible, attacks unmeasured, tuning impossible.
- **False-positive blindness:** blocking legitimate users at scale because thresholds were set on attack data only.
- **Output-only checks:** tool calls already executed before output review; check before side effects.
- **Untested guardrails:** no jailbreak suite proving the layer holds when the model complies with attackers.

## Interview follow-ups

**Q1. Why outside the model?** Because the model is the component under attack and the one that errs. Enforcement must hold when the model is jailbroken, confused or manipulated by tool output.

**Q2. Rules or classifiers?** Rules for crisp boundaries, classifiers for fuzzy categories with tuned thresholds and measured error rates. Most systems need both, layered.

**Q3. Where do checks sit?** Input, pre-tool-execution and output — with the pre-execution checkpoint non-negotiable for side effects.

**Q4. How do you tune classifier thresholds?** Labelled attack and legitimate sets, cost-weighted choice of false-positive vs false-negative, monitored drift in production.

**Q5. How do you prove guardrails work?** Red-team suite where the model is induced to attempt violations; guardrail must block regardless. Track block rate and false-positive rate continuously.

## Deep dive — derivations, edge cases and decision rules

Classifier guardrails live or die on base rates, and the arithmetic is unforgiving. Let attacks or violations occur in a fraction $\pi$ of inputs, and let a classifier catch a fraction $Se$ of them (sensitivity) while falsely flagging a fraction $F$ of legitimate inputs. Among flagged inputs, the share that are genuinely bad — the precision an operator actually experiences — is:

$$P(\text{bad} \mid \text{flagged}) = \frac{\pi Se}{\pi Se + (1-\pi)F}.$$

With $\pi=0.001$, $Se=0.96$, and $F=0.01$, precision is $0.00096/(0.00096+0.00999) \approx 8.8\%$: nine of ten blocks hit innocent users, even though the classifier sounds excellent in a vendor deck. Threshold choice should therefore minimise expected cost, $C_{FN}\,\pi(1-Se(t)) + C_{FP}\,(1-\pi)F(t)$, where the costs of a missed attack and a blocked customer differ by orders of magnitude across products. Deterministic rules escape this trade-off entirely for crisp boundaries — an amount either exceeds the cap or it does not — which is why pushing every decidable rule out of the classifier and into code shrinks the fuzzy residue the classifier must judge, improving its effective base rate and precision simultaneously.

Second, hypothetical example: a travel-booking agent screens requests for fraud patterns before issuing tickets. Fraudulent attempts are $\pi=0.4\%$ of requests; the classifier at its current threshold has $Se=0.92$ and $F=0.006$. Per 100,000 requests there are 400 fraud attempts, of which 368 are caught and 32 slip through, while $0.006 \times 99{,}600 \approx 598$ legitimate travellers are flagged — precision near 38%, tolerable only because flagged bookings route to a quick human review rather than a hard refusal. Sensitivity check: if a marketing campaign doubles legitimate volume while fraud stays constant, $\pi$ halves to $0.2\%$ and precision drops to roughly 24% with no classifier change at all; the review queue grows while its yield falls. The correct response is threshold and routing adjustment driven by measured $\pi$, not complaints that the model got worse. Conversely, during a coordinated attack pushing $\pi$ to 5%, the same threshold yields precision above 88%, and temporarily hard-blocking becomes defensible.

Edge cases: guardrails evaluated only on the final answer miss tool calls already executed, so the pre-execution checkpoint is the one that cannot be sampled or made asynchronous for side effects. Redaction that replaces a card number with a fixed token can leak through length or formatting if downstream systems echo the original; redact before logging, not merely before display. Policy rules expressed in two places — prompt and code — drift apart, and the model then cites the prompt version while code enforces another, producing confusing denials. Adversaries probe thresholds: repeated near-boundary attempts map the classifier, so rate-limiting and attempt logging are part of the guardrail, not an afterthought. Multilingual inputs often degrade classifier sensitivity unevenly, hiding a weaker perimeter behind an English-only average.

Decision rules with thresholds:

- If a boundary can be decided by comparing values, membership, or format, then implement it as a deterministic rule and remove it from classifier scope.
- If flagged-set precision falls below roughly 20% at production base rates, then route flags to review or step-up verification instead of hard-blocking.
- If a missed violation costs more than about fifty blocked legitimate users, then favour sensitivity and accept false positives; reverse the bias when blocking itself causes regulatory or safety harm.
- If classifier sensitivity differs by more than five points across languages or user segments, then tune thresholds per segment or block launch for the weak segment.
- If denial reasons cannot be stated without revealing detection logic attackers could exploit, then give a generic reason plus a legitimate appeal path, and log the specific rule internally.

### Sources

- [OWASP Top 10 for LLM Applications](https://owasp.org/www-project-top-10-for-large-language-model-applications/)
- [NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework)

## Cheat sheet

- Model proposes; external policy disposes.
- Rules for crisp limits, classifiers for fuzzy categories.
- Check inputs, tool calls (before execution) and outputs.
- Log every decision; tune thresholds on labelled data.
- Test with jailbreaks that make the model comply — guardrail must still block.

Guardrail latency budgets deserve the same discipline as model latency: deterministic checks should add single-digit milliseconds, classifiers tens of milliseconds, and anything slower needs justification against the risk it removes. A guardrail that makes the product unusable will be bypassed organisationally long before it is bypassed technically.
