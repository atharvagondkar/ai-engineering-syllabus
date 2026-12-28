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

## Deep dive — derivations, edge cases and decision rules

Progressive disclosure is an information-budgeting mechanism disguised as a file format. Let a catalogue contain $N$ skills, each advertising metadata of $m$ tokens, while an activated body costs $b$ tokens and referenced resources cost $r$ tokens when actually opened. Expected context overhead per task is approximately

$$C = Nm + P(\text{trigger})\,b + P(\text{resource needed}\mid\text{trigger})\,r$$

whereas placing every procedure in the system prompt costs roughly $Nb$ on every task. The saving grows with catalogue size, but so does a subtler cost: trigger selection becomes a classification problem over $N$ descriptions, and near-duplicate descriptions raise false-trigger probability. Metadata therefore cannot shrink indefinitely. A description must carry discriminating vocabulary, boundary conditions and negative cues, trading a few dozen tokens against the much larger cost of loading and following the wrong procedure. The optimum is empirical, found by measuring trigger precision and recall on realistic phrasings rather than by admiring brevity.

Inside the body, the mechanism that creates value is usually not prose elegance but delegation to deterministic artefacts. Scripts collapse arithmetic, parsing and formatting into code whose behaviour can be unit-tested; reference files hold volatile facts that would stale inside instructions; checklists convert tacit quality bars into verifiable predicates. A skill that merely restates what a competent model would improvise adds trigger risk without adding capability. Conversely, a skill encoding an organisation's exact template, approval order and exception handling captures knowledge the model cannot infer, which is where the format earns its keep.

Consider a hypothetical legal-operations library with 65 skills, metadata averaging 85 tokens, bodies averaging 2,800 tokens, and one skill triggering on 70% of tasks. Metadata overhead is $65 \times 85 = 5{,}525$ tokens per task, plus expected body cost $0.7 \times 2800 = 1{,}960$, totalling about 7,485 tokens. Sensitivity check: doubling the catalogue to 130 skills raises metadata alone to 11,050 tokens, at which point catalogue organisation, namespacing or retrieval over descriptions becomes necessary. If instead descriptions are trimmed to 45 tokens each at the original size, overhead falls by 2,600 tokens per task, but suppose trigger precision drops from 94% to 86%; on 10,000 tasks that is 800 additional wrong-procedure activations, likely swamping token savings through rework. Cheap metadata that misleads is expensive.

Edge cases arise at boundaries between skills. Two skills may legitimately match a compound request, requiring composition order rather than winner-takes-all. A script may depend on a package version absent in one host, so compatibility notes and graceful failure messages matter. Reference files can contradict the body after partial updates, leaving the model to arbitrate silently. User phrasing in another language may miss English trigger vocabulary entirely. Bundled scripts from third parties execute with the agent's privileges, turning a documentation artefact into a supply-chain decision.

Govern the catalogue with measurable rules. If trigger precision on a held-out phrasing set falls below 90%, then rewrite descriptions with explicit exclusions before adding more skills. If a body exceeds roughly 5,000 tokens, then split it or move detail into referenced files loaded on demand. If a step involves exact arithmetic, parsing or file transformation, then implement it as a tested script rather than instructing the model to be careful. If two skills trigger together in more than 5% of sampled tasks, then define precedence or merge their overlapping portion. If a skill has not triggered correctly in production for a full review cycle, then retire or re-scope it; dormant metadata still taxes every task.

### Sources
- Agent Skills Specification: https://agentskills.io/specification
- Anthropic, Agent Skills Repository: https://github.com/anthropics/skills

## Cheat sheet

- Three levels: metadata always (~50–100 tokens), body on trigger (<~5k tokens), resources on demand.
- Description = trigger; write it from user phrasing, test near-miss prompts.
- Deterministic steps go in scripts; body holds steps, rules, checks, output format.
- Eval both triggering and task outcome; version in git like code.
- Installing a skill = installing code + instructions. Review and pin.
