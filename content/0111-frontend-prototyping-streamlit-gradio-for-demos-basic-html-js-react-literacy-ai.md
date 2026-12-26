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

## Cheat sheet

- Match fidelity to the question; prototype to learn, not to impress.
- Streamlit = Python data/chat demos; Gradio = model I/O demos; React = production.
- Literacy: DOM, events, fetch, streaming render, components/state/props.
- AI generators accelerate scaffolding; review security and quality like untrusted code.
- Prototype with real latency and error states, or the learning is fiction.
- Explicit harden-or-rebuild decision before real users arrive.
