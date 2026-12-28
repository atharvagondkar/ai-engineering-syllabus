---
title: Backend with FastAPI (endpoints, validation with Pydantic, async basics, streaming responses)
group: TRACK C — AI Engineering (builder track)
order: 110
---
# Backend with FastAPI (endpoints, validation with Pydantic, async basics, streaming responses)

> C1. Software engineering foundations [P1/L3]

## Definition

FastAPI is a Python web framework for building APIs with type-hint-driven validation and automatic documentation. Endpoints are functions mapped to routes and HTTP methods; Pydantic models declare request/response schemas that validate and serialise data at the boundary; async/await support lets one process handle many concurrent I/O-bound requests — exactly the profile of LLM calls; streaming responses deliver tokens incrementally, typically via Server-Sent Events, so users see output as it generates. It is the default backend choice for AI services in Python.

## Intuition

An AI backend mostly waits: waiting for model APIs, vector stores, tools. Blocking a thread per waiting request wastes the machine; async lets one process juggle hundreds of in-flight calls. Meanwhile the boundary is hostile — user input, model output, tool results all arrive malformed eventually — so schema validation at the door converts chaos into clean 422 errors. Streaming completes the picture: a 20-second generation feels instant if tokens start flowing in 800 ms.

## How it works / Formal theory

Declare models, then endpoints. FastAPI parses path/query/body against type hints and Pydantic models, rejects invalid input with structured errors, and generates OpenAPI docs from the same declarations — one source of truth.

```python
from fastapi import FastAPI
from pydantic import BaseModel, Field

app = FastAPI()

class ChatRequest(BaseModel):
    message: str = Field(min_length=1, max_length=8000)
    session_id: str
    temperature: float = Field(default=0.2, ge=0.0, le=2.0)

class ChatResponse(BaseModel):
    reply: str
    tokens_used: int

@app.post("/chat", response_model=ChatResponse)
async def chat(req: ChatRequest) -> ChatResponse:
    reply, tokens = await call_model(req.message, req.temperature)
    return ChatResponse(reply=reply, tokens_used=tokens)
```

Async basics: `async def` endpoints run on an event loop; `await` yields control during I/O so other requests proceed. The cardinal sin is blocking the loop — synchronous CPU work or blocking library calls inside async endpoints stall every request; offload CPU work to processes/threads and use async clients for HTTP and databases. Concurrency limits, timeouts, and backpressure protect downstream model quotas.

Streaming: return a StreamingResponse yielding chunks as the model generates, formatted as Server-Sent Events (`data: {...}\n\n`) for browser EventSource compatibility, or newline-delimited JSON for API clients. Handle client disconnects by cancelling generation — otherwise you pay for tokens nobody reads. Production concerns complete the picture: dependency injection for auth and database sessions, middleware for request ids/logging/CORS, structured error responses, health endpoints, and running under Uvicorn/Gunicorn workers behind a load balancer.

## Diagram

```text
+---------------------+
| HTTP request        |
+---------------------+
           |
           v
+---------------------+
| FastAPI route       |
+---------------------+
           |
           v
+---------------------+
| Pydantic validation |
+---------------------+
           |
           v
+---------------------+
| Async model call    |
+---------------------+
           |
           v
+---------------------+
| Streamed response   |
+---------------------+
```

## Worked example

Hypothetical: a chat endpoint initially synchronous, one thread per request, full-response only. At 50 concurrent users, threads exhaust during model calls and p95 latency hits 30 s; users stare at spinners. Refactor: async endpoint with an async model client, Pydantic validation rejecting oversized inputs before they cost tokens, SSE streaming of tokens, per-user rate limiting via dependency, and disconnect cancellation. Hypothetical result: same instance serves 300 concurrent streams, time-to-first-token p95 of 900 ms, and token waste from abandoned requests down 70%. No model change — the backend shape was the product problem.

## Comparisons & trade-offs

| Choice | Strength | Weakness |
|---|---|---|
| FastAPI async endpoints | High I/O concurrency, validation, docs | Blocking-call pitfalls; async discipline required |
| Flask-style sync endpoints | Simple mental model | Thread-per-request ceiling for LLM latency |
| Streaming (SSE) | Perceived latency collapses; progressive UX | Connection management, partial-output handling |
| Full response only | Simple clients, cacheable | Users wait for complete generation |
| Pydantic validation | Boundary safety, self-documenting | Schema design effort upfront |
| Raw dict handling | Fast to write | Malformed data propagates deep before failing |

## Failure modes & traps

- Blocking the event loop: sync HTTP calls, time.sleep, or heavy CPU in async endpoints freezing all requests. Async clients; offload CPU work.
- No input validation limits: megabyte prompts and unbounded parameters converting directly into token bills. Field constraints and payload caps.
- Streaming without disconnect handling: generating full responses for closed tabs; cost with no reader. Cancel on disconnect.
- Missing timeouts on downstream calls: hung model API hanging your workers. Timeouts and circuit breakers per dependency.
- Error responses leaking internals: stack traces and provider errors returned to clients. Structured errors, logged detail server-side.
- Auth as afterthought: endpoints shipped open because the demo needed it. Dependency-injected auth from the first route.

## Interview follow-ups

**Q1. Why async for AI backends?** Requests are I/O-bound waiting on model/tool APIs; async concurrency handles hundreds of in-flight calls per process where threads exhaust.

**Q2. What does Pydantic buy you?** Declarative schemas validating/serialising at the boundary, structured 422 errors, and OpenAPI docs generated from the same models.

**Q3. How do you stream LLM tokens?** StreamingResponse with SSE or NDJSON chunks as generated, flush per chunk, cancel generation on client disconnect.

**Q4. What blocks an event loop and how do you avoid it?** Synchronous I/O and CPU work inside async code; use async clients, run CPU work in processes, and profile when latency spikes under load.

**Q5. Production checklist for a FastAPI AI service?** Auth dependency, rate limits, timeouts, structured logging with request ids, health endpoints, worker scaling, and graceful shutdown draining streams.


## Deep dive — derivations, edge cases and decision rules

Async concurrency obeys Little's law: the number of requests in flight $L$ equals arrival rate $\lambda$ times mean time in system $W$. An AI endpoint receiving 50 requests per second whose model calls take 4 seconds on average necessarily holds about 200 requests in flight; a thread-per-request design needs 200 threads (plus headroom for latency tails), while one event-loop process holds the same 200 as suspended coroutines costing kilobytes each. The corollary is the blocking rule quantified: a single synchronous call that blocks the loop for $b$ milliseconds caps that worker's throughput at $1000/b$ requests per second regardless of how async everything else is, because during the block no other coroutine runs — a 50 ms blocking database call limits a worker to 20 requests per second and adds up to 50 ms of queueing delay to every concurrent stream's next token. Worker count then scales with CPU cores for the non-waiting fraction, while concurrency per worker is bounded by downstream quotas and memory, enforced with semaphores so a traffic spike queues at your boundary instead of stampeding the model provider into 429s that retry logic amplifies.

Streaming changes the latency that matters. Perceived latency tracks time-to-first-token, while total generation time governs cost and connection occupancy; a response streaming for 20 seconds holds a connection, a semaphore slot, and a provider concurrency slot for all 20 seconds, so capacity planning must use full stream duration in Little's law even though users feel only the first-token delay. Backpressure runs both ways: a slow client that stops reading must pause or cancel generation, or buffers grow unboundedly in your process while you pay for tokens nobody receives.

$$L = \lambda W, \qquad \text{throughput per worker} \le \frac{1000}{b_{\text{ms}}} \ \text{if the loop blocks for } b \text{ ms per request}$$

Hypothetical sensitivity analysis: a chat service targets 300 concurrent streams, mean stream duration 12 seconds, so sustainable arrival rate is $300/12 = 25$ new requests per second. If a prompt change doubles mean output length and duration rises to 24 seconds at the same concurrency cap, sustainable arrivals halve to about 12.5 per second — a capacity incident caused by a quality change, invisible to CPU dashboards because the process is mostly waiting. Sensitivity to blocking is sharper: adding one synchronous 30 ms logging or token-counting call per request caps each worker near 33 requests per second of completions and, worse, stalls token delivery for all in-flight streams in 30 ms quanta; moving that call to a thread pool or making it async restores the loop. Sensitivity to validation limits is economic: capping input at 8,000 characters versus 100,000 bounds worst-case token spend per request by more than twelve times, which is why Pydantic field constraints are a cost control, not merely input hygiene.

Edge cases: client disconnect during streaming must cancel the upstream model call, and cancellation must propagate through every awaited layer — a swallowed `CancelledError` in a retry wrapper keeps generation (and billing) running for a closed tab. Pydantic's default coercion is permissive (the string "3" becomes the integer 3), which is friendly for query parameters and dangerous for strict contracts; strict mode exists for boundaries where silent coercion hides client bugs. Response models filter output fields, protecting against leaking internal fields, but only if every endpoint declares one — a single endpoint returning a raw dict bypasses the filter. Dependencies with `yield` run cleanup after the response, and with streaming responses that cleanup waits until the stream finishes, so database sessions held by a dependency stay checked out for the whole generation unless deliberately released earlier. Graceful shutdown must drain in-flight streams or explicitly terminate them, or deploys sever answers mid-sentence.

Decision rules: make every I/O call in an async endpoint async, offload CPU work to processes, and profile the loop for blocking when latency spikes under load rather than guessing; set explicit concurrency semaphores per downstream dependency, sized from provider quotas, with queueing timeouts that fail fast instead of stacking; validate and bound every input field, declare response models on all endpoints, and put auth in a dependency applied from the first route; stream with Server-Sent Events for browsers, flush per chunk, send periodic heartbeats so proxies do not kill idle-looking connections, and cancel generation on disconnect; and size workers from measured $L = \lambda W$ with headroom for latency tails, behind health endpoints that report readiness only when dependencies are reachable.

### Sources

- FastAPI documentation, "Concurrency and async / await" — https://fastapi.tiangolo.com/async/
- Pydantic documentation — https://docs.pydantic.dev/latest/

## Cheat sheet

- Pydantic models at every boundary; constraints cap cost and abuse.
- Async for I/O concurrency; never block the event loop.
- SSE streaming for tokens; cancel on disconnect.
- Timeouts, rate limits, auth via dependencies from day one.
- OpenAPI docs generated from schemas — keep them truthful.
- Uvicorn workers behind a load balancer; health endpoints for orchestration.
