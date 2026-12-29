---
title: 'Downvote-driven shadow replay and incident-memory poisoning: evaluating agents when nobody labels'
group: Latest — Dec 2026 update
order: 513
---
# Downvote-driven shadow replay and incident-memory poisoning: evaluating agents when nobody labels

> Incident / RCA agents (2026)

## Definition

Shadow replay is evaluating a candidate incident agent by re-running it against past incidents with the clock pinned to incident time — only data available at that moment, no lookahead — and grading its hypothesis against known truth. Khoj.AI's evaluation, per the Meesho blog, is built from a downvote-derived truth set, replays candidates in shadow before shipping, uses an LLM judge that sees tool signatures rather than tool results, and scores expired or unavailable data as inconclusive rather than wrong. The labelling problem underneath is brutal: engineers rarely rate investigations (one vendor reports about 2% rated), postmortems cover only big incidents, and telemetry retention expires. Memory poisoning is the twin risk: incident memory ranked by feedback can reinforce its own wrong conclusions — a hallucinated fix, credited when an error went silent on its own, then cited as precedent across recurrences, as Cleric's resolution-monitor post describes in instructive detail. Evaluation design and memory hygiene are one system: the same labels that grade the agent also teach it.

> Evidence note: built from the Meesho Khoj.AI engineering blog (primary source) plus public LinkedIn posts paraphrased 2026-12-29. Accuracy, MTTR and hours-saved figures are author/vendor-reported and are **not comparable** across systems — ground truth, alert mix, lab vs production, and diagnosis vs remediation all differ. Worked examples are hypothetical unless a source is named.

## Intuition

You cannot improve what you cannot grade, and incident agents resist grading. Ground truth arrives late, partially, or never; the data needed to replay an incident rots on retention schedules; and the agent's own memory contaminates future evidence if wrong conclusions are stored as fact. Shadow replay answers the grading half: freeze the world at incident time, run the candidate, compare its ranked hypotheses with the confirmed cause, and count inconclusive honestly when data has expired instead of manufacturing failures or successes. Leakage control is the discipline inside the discipline — services must not log the injected fault, decoy deployments must exist so change-first cannot cheat, evidence windows must end at decision time. Memory hygiene answers the teaching half: vote-weighted ranking with downvoted entries flagged and re-verified, batched writes instead of instant self-teaching, evidence attached per entry, recurrence-based confidence decay, and a hard rule that silence is not a fix — a resolution counts only when the change that fixed it was observed.

## How it works / Formal framework

- **Build truth from multiple weak labellers.** Downvotes/upvotes, postmortem-confirmed causes, outcome monitoring (was the proposed fix the applied fix, did the issue resolve and stay resolved), sampled expert review. Each labeller's bias is documented; none carries the eval alone.
- **Replay with the clock pinned.** Candidate agents see only data available at incident time: telemetry snapshots or retention-aware queries, change timeline truncated, memory as of that date. Expired data scores inconclusive and is reported as coverage loss, not error.
- **Control leakage and decoys.** Remove fault-injection artefacts from logs, include decoy deployments and unrelated changes, restrict evidence to the incident window. An eval the agent can cheat teaches you nothing except that it can cheat.
- **Grade diagnosis and remediation separately.** Correct root cause with an unacceptable fix is a partial success with different risk. Report both rates, plus abstention quality: abstaining on unknowable incidents is correct behaviour, not failure.
- **Defend memory against itself.** Feedback-weighted ranking (vote above similarity above recency), downvoted memories flagged and re-verified before reuse, batched memory writes with evidence per entry, user edit/delete, confidence decay on recurrence after a claimed fix.

The quantitative spine of the decision is:

$$\text{replay score}=\frac{\text{correct}}{\text{correct}+\text{wrong}}\qquad\text{coverage}=\frac{\text{correct}+\text{wrong}}{\text{all replayed}},\quad\text{inconclusive reported separately}$$

Two numbers, always together: accuracy on gradeable incidents and coverage of the replay set. Reporting accuracy while inconclusive cases quietly grow is how evals lie; a candidate that improves accuracy by making more cases inconclusive has improved nothing.

## Diagram

```text
Past incidents + truth labels (votes, postmortems, outcomes)
        |
        v
Clock pinned to incident time, leakage removed
        |
        v
Candidate agent investigates in shadow
        |
        v
Judge grades diagnosis and fix separately
        |
        v
Memory writes batched, evidence attached, decay on recurrence
```

## Worked example

Hypothetical worked example (illustrative numbers only). A team replays 200 past incidents against a candidate agent version. Naive scoring says 84% accuracy. Honest scoring decomposes it: 150 incidents gradeable, 126 correct (84% of gradeable), 50 inconclusive because log retention expired — coverage 75%, and the inconclusive set skews old and severe, exactly where confidence matters. Diagnosis-plus-acceptable-fix is 61%, not 84%. Three 'correct' verdicts turn out to cite a memory entry from an incident whose claimed fix was never observed — the error had gone silent on its own, the monitor credited the agent's suggestion, and the entry had since been retrieved five times. Fixes follow the framework: inconclusive and coverage reported beside accuracy, diagnosis and remediation split, memory writes batched with observed-change requirement, that entry quarantined and re-verified, recurrence decay added. The next candidate scores lower on the headline and higher on every number that predicts on-call trust — which is the point of an eval that cannot be gamed by its own bookkeeping.

## Comparisons & trade-offs

| Approach | Strength | Weakness | When it wins |
|---|---|---|---|
| Downvote truth set + shadow replay (Khoj-style) | Grades on real incidents, catches regressions pre-ship | Sparse votes; retention limits coverage | In-house agents with alert-thread feedback |
| Outcome/resolution monitoring (Cleric-style) | Labels without asking engineers | Silence-is-not-a-fix failure needs observed-change rule | When rating rates are near zero |
| Public benchmarks (ORCA-bench, OpenRCA) | Independent, comparable, vague-prompt realism | Not your alert mix or catalogue | Vendor comparison and sanity floor |
| Lab fault injection | Perfect ground truth, decoys controllable | Leakage risk; lab distribution differs from production | Regression suites, paired with replay |

No single labeller is sufficient, and that is the design conclusion, not a counsel of despair. Votes are sparse and biased, outcomes can lie by silence, benchmarks are someone else's incidents, lab injections leak. Triangulated — with coverage, inconclusive and diagnosis/fix splits reported — they bound the truth tightly enough to ship or block a candidate with a straight face.

## Failure modes & traps

- Scoring expired-data replays as wrong (punishing the agent for retention) or silently dropping them (inflating accuracy). Inconclusive is its own reported category.
- Lookahead leakage: memory, postmortems or telemetry from after the incident visible during replay.
- Memory that writes instantly and ranks by similarity alone, so a wrong conclusion becomes precedent before anyone votes.
- Crediting fixes when errors go silent without observing the change; recurrence then 'confirms' a hallucinated fix.
- One blended accuracy hiding the diagnosis/remediation split and the abstention rate.

## Interview follow-ups

**1. Engineers rate 2% of investigations. How do you evaluate?**
Triangulate: sparse votes, outcome monitoring with observed-change requirement, postmortem truth for severe incidents, sampled expert review, and shadow replay — reporting coverage and inconclusive beside accuracy.

**2. How do you prevent replay leakage?**
Pin the clock: truncate telemetry, changes and memory at decision time; strip fault-injection artefacts; add decoy deployments; audit a sample of replays by hand for lookahead.

**3. Your memory system keeps citing a fix that never worked. What went wrong?**
Silence credited as resolution, instant self-teaching writes, similarity-only ranking. Require observed change, batch writes with evidence, flag downvoted entries, decay confidence on recurrence.

**4. Diagnosis 93%, diagnosis-plus-fix 42% — what do you ship?**
Diagnosis with propose-only remediation. The split tells you investigation is trustworthy and action is not yet; autonomy follows the fix rate per action class, not the diagnosis rate.

**5. What does the LLM judge see, and why?**
Tool signatures and the hypothesis trail rather than full tool results, per Khoj's design — grading reasoning quality without letting voluminous evidence or outcome knowledge leak into the grade; calibrate against human-labelled samples.

## Mastery check

- Build a replay eval with pinned clock, leakage controls, decoys and inconclusive accounting.
- Triangulate truth from votes, outcomes, postmortems and sampled review with biases documented.
- Split diagnosis, remediation and abstention scores; report coverage beside accuracy.
- Implement memory defences: vote-weighted ranking, batched evidence-backed writes, recurrence decay.

## Sources

- Meesho engineering blog (primary): Khoj.AI downvote truth set, shadow replay, judge design, inconclusive scoring, memory ranking — https://www.meesho.io/blog/from-hypothesis-to-answer-how-we-took-khoj-ai-to-80-accuracy
- Khushal Kumar, seed explainer post on Khoj.AI — https://lnkd.in/p/dtut_Run
- Abhilash Reddy Somigari, Rootline eval honesty: leakage, decoys, diagnosis vs fix split (lab results) — https://www.linkedin.com/posts/abhilashreddysomigari_aiengineering-agenticai-sre-share-7535515676816367616-fXRu
- Bharath B. (Relvy), harness effect on OpenRCA and memory guardrails (author-reported) — https://www.linkedin.com/posts/bharathpbhat_root-cause-analysis-is-a-hard-problem-for-activity-7437569396291629056-faug
- Creator posts above are starting points, not authority: re-verify fast-changing vendor, protocol and pricing claims against primary documentation, and treat reported numbers as author claims until replicated.
