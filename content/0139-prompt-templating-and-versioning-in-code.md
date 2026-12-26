---
title: Prompt templating and versioning in code
group: TRACK C — AI Engineering (builder track)
order: 139
---
# Prompt templating and versioning in code

> C4. LLM application engineering [P1/L3]

## Definition
Prompt templating separates the fixed instruction text of a prompt from variable inputs, rendering them together through a template engine with defined placeholders. Prompt versioning treats prompts as code artefacts: stored in version control, reviewed, tested against evaluation sets, released deliberately, and rolled back when a change regresses quality. Together they replace the common anti-pattern of prompt strings scattered through a codebase, edited in production, with no record of what changed.

## Intuition
A prompt is behaviour-defining code written in English. Changing one sentence can alter outputs as surely as changing a function, yet teams often edit prompts with less discipline than CSS. Templating makes the variable parts explicit and testable; versioning makes changes attributable. When quality drops on Tuesday, the first question — what changed? — should have a diff, an author, and an evaluation result attached.

## How it works / Formal theory
Templates use placeholders for user input, retrieved context, examples, and formatting instructions, rendered with engines such as Jinja2 or simple format strings, with escaping rules so user content cannot break template structure. Delimiters separate instructions from data, reducing injection confusion. Few-shot examples are part of the template and versioned with it. Each prompt version is identified, logged with every request, and evaluated before release:
```
release_gate: eval_score(new) >= eval_score(current) - tolerance
              and no regression on safety/format suites
```
Evaluation sets cover typical, edge, and adversarial inputs with scored criteria. Rollout mirrors software: staging, canary percentage, full release, rollback. Prompt registries or config services allow changing prompts without redeploying code, but the change still flows through review and evaluation. Model version and prompt version are coupled: a prompt tuned for one model is re-evaluated before use with another.

## Diagram

```text
+-----------------------------+
| Prompt template vN          |
+-----------------------------+
               |
               v
+-----------------------------+
| Render with variables       |
+-----------------------------+
               |
               v
+-----------------------------+
| Eval regression gate        |
+-----------------------------+
               |
               v
+-----------------------------+
| Deploy or roll back version |
+-----------------------------+
               |
             `-- fail / no: block, escalate, or roll back
```

## Worked example
Hypothetical: a classification prompt is edited to add two examples for a confusing category. Offline evaluation on 800 labelled cases shows overall accuracy up 1.2 points, but recall for a rare category drops 9 points — a regression invisible in the headline number. The change is revised to rebalance examples, re-evaluated, and released to 10% of traffic with per-category monitoring before full rollout. Two weeks later a provider model update shifts behaviour; because prompt and model versions are logged per request, the team identifies the affected cohort immediately and rolls back to the pinned model while re-tuning.

## Comparisons & trade-offs
| Practice | Strength | Weakness | Notes |
|---|---|---|---|
| Prompts inline in code | Simple, co-located | Hard to diff, test, or change quickly | Acceptable only for prototypes |
| Templates in repo files | Reviewed, diffed, tested like code | Deploy needed for changes | Solid default |
| Prompt registry/config service | Change without redeploy, A/B tests | Governance must prevent unreviewed edits | Mature teams, many prompts |
| Few-shot examples in template | Strong behaviour steering | Token cost every request | Cache-friendly placement helps |
| Dynamic example selection | Relevant examples per input | Retrieval complexity | Large label spaces |
| Prompt A/B testing | Real-traffic evidence | Needs traffic and guardrails | After offline evaluation passes |

## Failure modes & traps
- **Unescaped user input** breaking template structure or injecting instructions; delimit and sanitise data sections.
- **Editing production prompts directly** with no evaluation, version, or rollback.
- **Evaluating only the average:** category-level regressions hide inside improving means; slice metrics.
- **Prompt–model coupling ignored:** swapping models while keeping prompts tuned for another model's quirks.
- **Template variables silently empty:** missing context renders as blank and the model improvises; fail loudly on missing required variables.
- **Example leakage:** few-shot examples drawn from the evaluation set inflate scores.

## Interview follow-ups
**Q1: Why version prompts like code?** Because they define behaviour; versioning gives attribution, review, evaluation gates, and rollback when quality moves.
**Q2: How do you test a prompt change?** Fixed evaluation set with sliced metrics, comparison against current version, then canary release with monitoring.
**Q3: Where should templates live?** In version control by default; a registry when non-engineers edit or rapid iteration is needed, with the same review discipline.
**Q4: How do you prevent template injection?** Strict placeholder rendering, delimiters around untrusted content, and instructions that data sections are not commands.
**Q5: Prompt works on model A, fails on model B. Process?** Treat prompt+model as a coupled release unit; re-evaluate and re-tune per model, log both versions per request.

## Cheat sheet
- Prompts are code: template, version, review, evaluate, canary, rollback.
- Delimit instructions from untrusted data; fail on missing variables.
- Log prompt version and model version on every request.
- Slice evaluation metrics; averages hide regressions.
- Few-shot examples are part of the versioned artefact.
- Re-evaluate prompts whenever the model changes.

## Practical checklist
Inventory every prompt in the codebase, including system prompts hidden in configuration, and bring them under version control with owners. Build evaluation sets before the next prompt edit, not after an incident forces the issue. Add prompt rendering tests that assert required variables, delimiters, and example counts. Record prompt changes in release notes with their evaluation deltas so quality movements can be traced to specific edits months later.

Small prompt diffs deserve the same respect as small code diffs, because both can move production behaviour overnight.
