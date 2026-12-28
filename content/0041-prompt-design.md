---
title: Prompt design
group: TRACK B — AI foundations, LLMs, RAG, agents & evals
order: 41
---
# Prompt design

> B4. Prompt and context engineering [P0/L2, P1/L3]

## Definition
Prompt design is the deliberate construction of instructions, context, examples, and output specification given to a language model so that it performs a task reliably. It includes role and task framing, constraints, few-shot exemplars, reasoning scaffolds, and formatting rules. A prompt is a program written in natural language: versioned, tested, and measured like code, even though its execution is probabilistic.

## Intuition
Think of briefing a capable new hire who is fast, literal, and has no memory of your company. Vague briefs produce plausible but wrong work; a good brief states the goal, the audience, what to avoid, an example of good output, and the exact format to return. Most prompt failures are briefing failures: the model filled an ambiguity you did not notice you left.

## How it works / Formal theory
A robust prompt has separable parts: system instruction (role, policy, tone), task instruction (verb, input, success criteria), context (documents, data, definitions), exemplars (input–output pairs showing edge cases), constraints (length, forbidden content, refusal rules), and output schema. Order matters: models attend strongly to beginnings and ends; put critical constraints early and repeat the output format last. Few-shot examples typically help most on format and label-boundary decisions; 2–8 diverse examples beat 20 similar ones. Chain-of-thought style instructions ("work through criteria before deciding") improve multi-step tasks but cost tokens and can leak reasoning into user-visible output, so separate reasoning from final answer fields.

```
P(correct) rises with: unambiguous task + representative exemplars + explicit schema
falls with: conflicting instructions, irrelevant context, underspecified edge cases
iterate: change one variable, run eval set, compare slice scores
```

Specify behaviour for missing information ("if the date is absent, output null, do not infer"), for out-of-scope input (refusal text), and for uncertainty (flag rather than guess). Use delimiters (XML tags, markdown fences) so user content cannot masquerade as instruction. Keep prompts as short as reliability allows: every extra instruction is a chance for conflict.

## Diagram

```text
+-----------------------------+
| Task spec                   |
+-----------------------------+
               |
               v
+-----------------------------+
| Draft prompt + exemplars    |
+-----------------------------+
               |
               v
+-----------------------------+
| Run eval set                |
+-----------------------------+
               |
               v
+-----------------------------+
| Inspect failures by slice   |
+-----------------------------+
               |
               v
+-----------------------------+
| Revise one variable, repeat |
+-----------------------------+
               |
             <-- repeat until stop condition / budget
```

## Worked example
Hypothetical: a ticket-classification prompt saying "classify this ticket" scores 71% on 400 labelled tickets. Adding the label definitions with boundary rules ("billing = money movement; account = access/profile") lifts it to 79%. Adding six exemplars including two hard negatives reaches 85%. Adding "output only the label" removes parse failures worth another 3 points, to 88%. Each change was tested alone on the same set; the exemplar step, not wording polish, delivered the largest gain.

## Comparisons & trade-offs
| Technique | Helps when | Cost/risk |
|---|---|---|
| Zero-shot instruction | Task is common, format simple | Ambiguity on label boundaries |
| Few-shot exemplars | Format/boundary subtle | Tokens, example bias |
| Reasoning scaffold | Multi-step logic, maths | Latency, verbose output |
| Role framing | Tone/domain register | Can trigger stereotyped content |
| Explicit schema | Machine-consumed output | Rigidity if schema incomplete |
| Negative instructions | Known failure to avoid | Models sometimes do the named thing |

## Failure modes & traps
- Stacking contradictory instructions from different authors ("be brief" plus "explain fully") with no priority.
- Exemplars all from one class or style, biasing predictions toward it.
- Asking for JSON in prose instead of using schema enforcement where available.
- Burying the actual question after 10,000 tokens of context; restate it at the end.
- Prompt tuned on five hand-picked examples and declared done; measure on a labelled set.
- Letting user text sit undelimited next to instructions, inviting injection.
- Over-specifying tone while leaving the decision rule vague — polish on the wrong axis.

## Practical playbook
Develop prompts against a small labelled set from day one, even 50–100 cases, and keep a failure log categorised by cause: ambiguous instruction, missing definition, format drift, reasoning error, or knowledge gap. Each category has a different fix, and the log stops you applying wording tweaks to knowledge problems that need retrieval. When iterating, save every candidate version with its score; prompt development without records degenerates into folklore about which phrasing "felt better".

Write instructions in the positive where possible — state what to do, with the forbidden behaviour named only when it is a known failure. Put definitions before the task that uses them, and keep terminology consistent: if the label is "escalate" in the instruction, do not call it "flag for review" in an exemplar. For multilingual input, state whether to answer in the user's language and test code-switched examples explicitly. Finally, test adversarial and degenerate inputs as part of prompt QA: empty input, input that is itself an instruction, extremely long input, and input in the wrong domain. A prompt is finished when its failure behaviour is specified and measured, not when its happy path reads well.

## Interview follow-ups
**Q1: Prompt works in the playground, fails in production. Why?** Distribution shift: real inputs are messier, longer, multilingual; also temperature, model version, and context assembly differ. Reproduce with production traces and eval on them.
**Q2: When do few-shot examples hurt?** When they are unrepresentative or outdated; they anchor format and labels, so stale exemplars teach stale policy. Curate and version them.
**Q3: How do you make output parseable?** Schema-constrained decoding or structured outputs, plus validation and a repair/retry path; prose requests alone give 95–99% parse rates, not 100%.
**Q4: Chain-of-thought always?** No: for classification and extraction it adds cost and latency with little gain; reserve it for genuinely multi-step reasoning.
**Q5: How do you prioritise conflicting instructions?** Instruction hierarchy: system over developer over user over tool output; state precedence explicitly and test conflict cases.

## Deep dive — derivations, edge cases and decision rules

A prompt does not add knowledge to the weights; it changes the conditional distribution from which the next tokens are drawn. Writing the assembled prompt as $x=(s,t,c,e,u)$ for system text, task, context, exemplars and user input, generation samples $y\sim P_\theta(y\mid x)$. Prompt design is therefore experimental control of a conditional distribution, not copywriting. Two prompts with identical intent can yield different error rates because tokenisation, ordering and exemplar labels shift probability mass between competing completions. This explains a frequently missed point: an instruction such as "be careful" has no operational semantics unless it is tied to a checkable behaviour — cite a field, return null when absent, compare two named criteria before labelling. Vague intensifiers mainly change style tokens, whereas decision rules change which answer tokens become probable.

Few-shot exemplars work through at least three channels. They demonstrate the output space, they reveal the labelling boundary, and they induce a prior over labels. The third channel can hurt. If four of six exemplars carry label A, the model may favour A on ambiguous inputs regardless of evidence, a form of majority-label and recency bias documented in calibration studies of in-context learning. A useful mental model separates evidence from prior:

$$P(y\mid x)\propto P(\text{evidence in }u\mid y)\,P_{\text{exemplars}}(y)$$

You cannot read those factors off a hosted model directly, but you can probe them: permute exemplar order, rebalance labels, and replace exemplar content while keeping labels. If accuracy moves materially under permutation, the prompt is exploiting position rather than teaching the boundary, and production inputs will eventually find that instability. The same probe logic applies to instruction placement. Restating the output contract immediately before generation helps because the final tokens condition the first answer token most directly; burying the contract before 8,000 tokens of context invites format drift.

Hypothetical sensitivity analysis: an invoice-field extractor is tested on 600 documents. Zero-shot accuracy is 81.0%. Adding field definitions raises it to 86.5%. Four balanced exemplars, including one credit note with negative totals and one missing purchase-order number returned as null, raise it to 91.2%. Eight exemplars reach only 91.7% while adding 1,900 input tokens per call, and sixteen reach 91.5%, because near-duplicate exemplars crowd out attention and skew the vendor-format prior. Reordering the same four exemplars so the two null cases sit last drops accuracy to 88.9%, with false nulls tripling. The lesson is not "four is magic"; it is that exemplar value saturates quickly, order is a variable to freeze, and hard negatives plus absence cases carry more information than additional typical cases.

Edge cases deserve explicit clauses because models resolve silence by imitation. Negation is fragile: "do not include tax" can still prime tax figures, so state the positive target ("report the pre-tax subtotal only"). Conflicting instructions need a precedence rule inside the prompt only when you control both sides; user-supplied text must be delimited and labelled as data. Underspecified inputs need an abstention path, otherwise the model manufactures a plausible value. Multilingual inputs can silently switch the output language unless the response language is pinned. Long exemplars containing reasoning traces can leak that style into user-visible output, so separate a private criteria field from the final answer field, or drop traces once the label boundary is learned.

Decision rules: start zero-shot with precise definitions; add exemplars only for observed boundary errors, choosing cases that change decisions rather than cases that look representative. Keep label counts near-balanced unless the true base rate is deliberately being encoded and measured. Freeze exemplar order in the versioned prompt and include a permutation test in evaluation. If two prompt variants differ by less than the eval set's noise — roughly $\sqrt{p(1-p)/n}$, about 1.6 percentage points at $p=0.85$, $n=500$ — do not declare a winner; enlarge the set or pick the shorter, clearer prompt. Finally, every prompt change should name the failure slice it targets and the slice it might harm, because gains bought by a stronger prior usually tax the minority class.

### Sources

- Wei et al., "Chain-of-Thought Prompting Elicits Reasoning in Large Language Models" — https://arxiv.org/abs/2201.11903
- Zhao et al., "Calibrate Before Use: Improving Few-Shot Performance of Language Models" — https://arxiv.org/abs/2102.09690

## Cheat sheet
- Parts: role, task, context, exemplars, constraints, schema, refusal rule.
- 2–8 diverse exemplars; include hard negatives and edge cases.
- Delimit untrusted input; restate task/format at the end.
- Change one variable, measure on a labelled set, check slices.
- Specify missing-data and out-of-scope behaviour explicitly.
