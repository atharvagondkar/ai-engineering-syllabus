---
title: Frontend prototyping (Streamlit/Gradio for demos, basic HTML/JS/React literacy, AI prototyping tools — v0/Lovable/Bolt/Cursor-style workflows and their limits)
group: TRACK C — AI Engineering (builder track)
order: 111
---
# Frontend prototyping (Streamlit/Gradio for demos, basic HTML/JS/React literacy, AI prototyping tools — v0/Lovable/Bolt/Cursor-style workflows and their limits)

> C1. Software engineering foundations [P1/L3]

## Definition

Frontend prototyping is building just enough interface to test an AI idea with real users: Streamlit or Gradio apps written entirely in Python for demos and internal tools; basic HTML/CSS/JavaScript and React literacy to read, tweak, and collaborate on real frontends; and AI prototyping tools in the v0/Lovable/Bolt/Cursor style that generate interface code from prompts. The skill is matching fidelity to the question being asked — and knowing each tool's limits before prototype code becomes accidental production.

## Intuition

AI ideas die in slide decks and live in interaction: latency, streaming, error states, and trust cues only become visible when someone uses the thing. A prototype's job is to buy that learning cheaply. Streamlit buys it in an afternoon of Python; a generated React app buys a realistic product feel; neither buys production qualities — auth, scale, accessibility, maintainability — and confusing demo polish with readiness is the classic trap.

## How it works / Formal theory

Streamlit model: a Python script reruns top-to-bottom on each interaction, widgets are function calls, session state persists per user. Superb for data/AI demos — chat interfaces, file upload, charts, parameter sliders — with st.chat_message and streaming support. Limits: rerun model fights complex state, custom design is constrained, multi-user production concerns (auth, concurrency, performance) are yours to solve.

Gradio model: wrap a Python function in input/output components, get a shareable demo and an API endpoint automatically. Ideal for model demos — image in, prediction out — and quick stakeholder links. Similar production limits.

HTML/JS/React literacy: understand DOM, events, fetch calls to your FastAPI backend, component/state/props thinking, and how streaming responses render token by token. Literacy, not mastery: enough to modify generated code, debug a broken fetch, and speak precisely with frontend engineers.

```text
fidelity ladder: notebook output -> Streamlit/Gradio demo -> generated React prototype
                 -> production frontend (auth, a11y, tests, design system)
rule: prototype answers a question; production serves users — budget and judge accordingly
```

AI prototyping tools generate plausible full-stack code fast, shifting effort to specification and review. Their limits: generated auth/data handling may be insecure, code quality varies, complex state and edge cases break, and the output still needs tests, security review, and ownership. Treat generated prototypes as disposable scaffolding unless deliberately hardened.

## Diagram

```text
+----------------------------+
| Prototype fidelity         |
+----------------------------+
               |
               v
+- [Streamlit/Gradio demo]
+- [Generated React prototype]
`- [Production frontend + auth]
```

## Worked example

Hypothetical: validating an AI meeting-notes assistant. Day one: Gradio demo — upload audio, get transcript and summary — tested with five colleagues; learning: summary quality fine, speaker attribution is the pain. Week two: Streamlit app with editable transcript, action-item checkboxes, and export; tested with a pilot team; learning: editing flow matters more than summary length. Only then does the team invest in a React frontend against the FastAPI backend, carrying validated interaction patterns and discarding prototype code. Hypothetical cost of learning: days. The counterfactual — building the production frontend first — would have spent weeks polishing the wrong surface.

## Comparisons & trade-offs

| Tool | Speed to demo | Realism | Limits |
|---|---|---|---|
| Streamlit | Hours, pure Python | Functional, data-rich | Rerun model, design constraints, scale/auth |
| Gradio | Minutes for model I/O | Focused demo + API | Narrow interaction patterns |
| AI generators (v0/Lovable/Bolt-style) | Minutes–hours, full-stack look | Product-like UI | Security/quality variance, ownership debt |
| Hand-built React | Days–weeks | Production-grade | Slow for exploration |
| Notebook only | Instant | No user interaction | Cannot test UX, latency, trust |

## Failure modes & traps

- Prototype promoted to production by inertia: demo auth, no rate limits, secrets in code, now serving real users. Decide explicitly: harden or rebuild.
- Polishing before validating: pixel-perfect UI around an unproven model behaviour. Fidelity follows the question.
- Generated code trusted blindly: AI-written auth, SQL, and payment flows with subtle flaws. Review like any untrusted contribution.
- Ignoring streaming and latency states: prototype with instant mock responses hiding 15-second real waits. Prototype with real model calls and loading/error states.
- No accessibility or mobile check: demo works on the builder's laptop only. Even prototypes meet real users on real devices.
- State bugs in Streamlit reruns: interactions resetting inputs; learn session state early or the demo misleads.

## Interview follow-ups

**Q1. Streamlit versus Gradio versus React — when each?** Gradio for model I/O demos, Streamlit for data/chat internal tools, React when production UX, auth, and scale are the point.

**Q2. What frontend literacy does an AI engineer need?** HTML/CSS/JS basics, fetch and streaming consumption, React component/state concepts — enough to build, tweak, and collaborate, not necessarily to specialise.

**Q3. Limits of AI prototyping generators?** Security and quality variance, weak complex-state handling, and ownership debt; generated code needs review, tests, and a hardening decision.

**Q4. How do you keep prototypes honest?** Real model calls with real latency, error and empty states, representative data, and a stated question the prototype must answer.

**Q5. When do you throw prototype code away?** When production requirements — auth, scale, accessibility, maintainability — exceed what hardening the prototype can credibly deliver; keep the learning, rebuild the surface.

## Deep dive — derivations, edge cases and decision rules

The mechanism that governs a Streamlit prototype is not the widget library but the rerun contract: an interaction re-executes the script from the top, ordinary local variables are rebuilt, and only session state, cached values, and external storage survive. Model one interaction as $T_{interaction}=T_{script}+T_{model}+T_{render}$, where $T_{script}$ is all Python executed before and after the model call on that rerun. If a data load, dataframe filter, or prompt assembly sits above the chat box, it is paid again on every submission unless it is cached or moved behind a form. Gradio inverts the emphasis: a function maps declared inputs to declared outputs, so the unit of reuse is the event handler rather than the whole page. A React prototype makes state explicit in components and effects, which costs more code but lets one panel update without re-deriving its neighbours. These are not cosmetic differences; they decide where accidental work accumulates as the demo grows.

Concurrency follows from the same accounting. By Little's law, mean in-flight requests $L=\lambda W$ for arrival rate $\lambda$ and mean residence time $W$. Streaming changes perceived latency without changing total generation time: if time to first token is $0.8$ s and tokens then arrive steadily for $12$ s, the user can judge relevance almost immediately, whereas a blocking response exposes the full $12.8$ s as dead time. A useful prototype therefore budgets separately for time to first token, inter-token gaps, and completion, because each produces a different complaint and a different fix.

$$
L = \lambda W, \qquad T_{perceived} \approx T_{first\ token} + \alpha\,T_{remaining},\quad 0 \le \alpha < 1
$$

Hypothetical sensitivity check: suppose a Streamlit review tool reruns $350$ ms of uncached filtering plus a $6$ s model call, and $30$ pilot users each submit twice per minute, so $\lambda=1$ request/s and $W\approx6.35$ s, giving about $6.4$ requests in flight on average. Caching the filter to $20$ ms barely moves concurrency, because the model dominates $W$; it does, however, remove a visible stutter on every widget change. Now suppose the same team adds a synchronous $4$ s document parse inside the rerun for each submission. Residence time rises to roughly $10.35$ s and in-flight work to about $10.4$ requests, while users who only changed a dropdown may also trigger parsing they never asked for. The lesson is quantitative: optimise the term that dominates the budget you care about, and isolate expensive work behind an explicit action, a cache keyed by file hash, or a background job.

Edge cases cluster around state identity. Two browser tabs are two sessions, a refresh can discard session state, and a widget whose key changes is effectively a new widget with a fresh value. File uploads can be reprocessed on unrelated reruns, chat history stored only in session state vanishes when the session ends, and a shared mutable object in a cache can leak one user's edits into another's view if the cache scope is wrong. Generated React code has parallel traps: effects that fetch twice in development strict mode, stale closures capturing an old prompt, API keys placed in client-visible environment variables, and optimistic UI that shows an answer the server later rejects. Accessibility failures are also functional failures in a pilot: a demo that cannot be operated by keyboard or read by a screen reader excludes exactly the users whose feedback may matter.

Decision rules: use Gradio when the question is whether one model transformation is good enough and the input-output shape is stable; use Streamlit when the question involves exploring data, parameters, or a chat flow in Python and the audience is internal; move to React when the prototype needs durable accounts, fine-grained interaction, offline behaviour, a design system, or more than a handful of concurrent external users. Treat any prototype that touches real personal data, payments, or irreversible actions as production for security purposes regardless of its label. Set a kill criterion before building, such as task success, edit distance on generated drafts, or time saved per case, and record the threshold that would justify hardening versus rebuilding. If the team cannot name the decision the prototype informs, reduce fidelity until it can.

### Sources
- Streamlit, Session State architecture: https://docs.streamlit.io/develop/concepts/architecture/session-state
- Gradio documentation: https://www.gradio.app/docs

## Cheat sheet

- Match fidelity to the question; prototype to learn, not to impress.
- Streamlit = Python data/chat demos; Gradio = model I/O demos; React = production.
- Literacy: DOM, events, fetch, streaming render, components/state/props.
- AI generators accelerate scaffolding; review security and quality like untrusted code.
- Prototype with real latency and error states, or the learning is fiction.
- Explicit harden-or-rebuild decision before real users arrive.
