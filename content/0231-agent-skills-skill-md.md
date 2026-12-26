---
title: Agent Skills (SKILL.md)
group: Latest — Dec 2026 update
order: 231
---
# Agent Skills (SKILL.md)

> L1. Agent runtime & harness engineering (2026)

## Definition

An Agent Skill is a packaged unit of procedural knowledge for an agent: a folder containing a `SKILL.md` file with YAML frontmatter (name, description) and Markdown instructions, optionally plus scripts, reference documents, and templates. The host agent sees only the name and description of every installed skill at startup; when a task matches a description, it loads the full instructions — and only then any bundled resources. Anthropic introduced the format for Claude in 2025; the same pattern has since spread to other coding and general agents.

## Intuition

A system prompt that contains everything the agent might ever need — PDF handling, spreadsheet conventions, your deployment runbook, your brand voice — is bloated, expensive, and self-contradictory. Skills apply the library principle: keep a catalogue card (the description) always visible, fetch the book only when relevant. The description is therefore the most important line in the package: it is the trigger. A skill that never triggers is dead weight; a skill that triggers on everything is a system prompt with extra steps.

## How it works / Formal theory

Progressive disclosure has three levels. Level 1, metadata: name + description, roughly 50–100 tokens per skill, always in context. Level 2, instructions: the `SKILL.md` body, ideally under ~5,000 tokens, loaded on trigger. Level 3, resources: scripts and reference files loaded or executed only as the instructions direct — a script's code need not enter context at all if the agent just runs it and reads the output.

```
my-skill/
  SKILL.md          # frontmatter: name, description; body: procedure
  scripts/fill.py   # executed, not read into context
  reference/api.md  # read only when SKILL.md points to it
```

The context arithmetic is the point. Hypothetical: 40 skills × 80 tokens of metadata = 3,200 tokens resident. Stuffing all 40 bodies (avg 3,000 tokens) into the system prompt = 120,000 tokens on every request, most of it irrelevant, plus degraded instruction-following from sheer volume. With disclosure, a task pays 3,200 + one body ≈ 6,200 tokens.

Good skill authoring is mostly trigger engineering and procedure writing. The description should state what the skill does and when to use it, including phrases a user might actually say ("use when the user mentions invoices, billing PDFs, or payment terms"). The body should be imperative and checkable: steps, decision rules, output format, and explicit "do not" lines for known failure paths. Deterministic work belongs in scripts — if the procedure says "compute totals", ship `scripts/totals.py` rather than trusting mental arithmetic. Skills are versioned like code: they live in git, changes get reviewed, and a skill change is a behaviour change that deserves evals.

Skill evaluation has two layers: trigger accuracy (does it load on the right tasks and stay quiet on near-miss tasks?) and task outcome (with the skill loaded, does the agent complete golden tasks better than without?). A skill that improves outcomes but triggers on 30% of unrelated tasks is a net liability.

## Diagram

```text
  skill package (folder):
    SKILL.md   frontmatter {name, description} + instructions
    scripts/   optional executable helpers
    refs/      optional reference docs, loaded on demand
  host: sees name+description always; loads full skill only when
  relevant (progressive disclosure saves context)
```

## Worked example

Hypothetical: a finance-ops team packages "invoice-extraction". Description: "Extract line items, tax, and totals from supplier invoice PDFs into the AP spreadsheet. Use whenever the user uploads an invoice or asks about payables." Body: 1) run `scripts/parse_pdf.py`, 2) map fields to the template columns, 3) validate: line items must sum to subtotal ±0.01, tax rate must be in {0, 5, 12, 18, 28}%, 4) flag mismatches in a Review sheet rather than guessing, 5) never overwrite existing rows. Eval: 30 golden invoices, trigger test on 20 near-miss prompts ("summarise this contract" must not trigger). Result before skill: 82% field accuracy, totals often hand-computed wrong. After: 96% accuracy, arithmetic errors near zero because the script computes. The gain came from the script and validation rules, not from eloquent prose.

## Comparisons & trade-offs

| Mechanism | Loaded when | Best for | Weakness |
|---|---|---|---|
| System prompt | Always | Identity, global rules, safety | Bloat, contradiction, cost per request |
| Skill (SKILL.md) | On trigger match | Procedures, domain playbooks | Trigger misses; description quality is critical |
| MCP tool | Called by model | Live data and actions | No procedural guidance by itself |
| RAG over docs | On retrieval | Large factual corpora | Retrieves facts, not vetted procedures |
| Fine-tuning | Baked into weights | Style, format at scale | Slow to update, opaque, costly to redo |
| AGENTS.md / project rules | Per repository | Repo conventions | Scoped to one codebase |

## Failure modes & traps

- Vague descriptions ("helps with documents") that trigger randomly or never. Write the description last, from the user's likely phrasing, and test near-misses.
- Mega-skills: one 15,000-token body covering five procedures. Split; disclosure only helps if units are small and single-purpose.
- Procedures that describe goals instead of steps ("ensure accuracy") with no checkable rule or script. The model fills the gap with improvisation.
- Skills that contradict each other or the system prompt; when two trigger, behaviour is a coin flip. Audit overlaps when adding a skill.
- Unreviewed third-party skills: a skill is instructions the agent will follow, and bundled scripts execute. Treat installing one like installing code — read it, pin a version, sandbox scripts.
- No evals, so a "small wording tweak" silently breaks triggering. Keep a trigger test set and a golden task set per skill.

## Interview follow-ups

**Q1. Skill vs MCP server — when each?** MCP gives capabilities (tools, data); a skill gives procedure (how and when to use capabilities, in what order, with what checks). They compose: a skill often orchestrates MCP tools.

**Q2. How do you debug a skill that never triggers?** Inspect the description against real user phrasings, check whether a competing skill's description matches better, and run a trigger eval set of positive and near-miss prompts rather than guessing.

**Q3. Why put logic in scripts instead of instructions?** Deterministic steps — arithmetic, parsing, format conversion — are exactly where models err and code does not. Scripts also keep tokens out of context: run them, read compact output.

**Q4. How do you version and roll out skill changes?** Git-version the folder, run trigger + outcome evals in CI, canary to a subset of users, and keep the previous version installable for rollback.

**Q5. What is the security model?** Skills are trusted instructions plus executable code. Review before install, least-privilege credentials for scripts, no secrets in the folder, and treat skill content from untrusted sources as prompt injection with a file extension.

## Cheat sheet

- Three levels: metadata always (~50–100 tokens), body on trigger (<~5k tokens), resources on demand.
- Description = trigger; write it from user phrasing, test near-miss prompts.
- Deterministic steps go in scripts; body holds steps, rules, checks, output format.
- Eval both triggering and task outcome; version in git like code.
- Installing a skill = installing code + instructions. Review and pin.
