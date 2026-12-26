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

## Cheat sheet
- Parts: role, task, context, exemplars, constraints, schema, refusal rule.
- 2–8 diverse exemplars; include hard negatives and edge cases.
- Delimit untrusted input; restate task/format at the end.
- Change one variable, measure on a labelled set, check slices.
- Specify missing-data and out-of-scope behaviour explicitly.
