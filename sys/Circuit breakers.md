# Circuit breakers for LLM providers

`Module 1: Foundations, Integration & Resilience` · `≈14 min` · `3 new-concept checks` · `3 reviews`

> **💬 Coach**
>
> Today's new concept is the circuit breaker, the layer that sits **outside** the retry policy you learned on Tuesday: retries ride out a blip within one request, the breaker stops every request from rediscovering an outage. Watch which errors it counts, because that draws directly on Tuesday's retryable vs non-retryable split. Project structure and clean code come back at recall level from new angles (a batch pipeline, and what DRY actually means), and retries returns as an apply question on retry stacking.

---

## 📖 Lesson

*Read first · ≈8 min*

### The problem

An insurer's contact-centre copilot ran on one Azure OpenAI deployment, with a second provider configured as fallback. One afternoon the primary region degraded for 25 minutes: requests did not fail, they hung. Each call waited the full 60-second timeout, then the retry policy tried again, and only after the retries were exhausted did the request reach the fallback. Agents on live calls waited over a minute for every suggestion, and the worker pool filled with stuck requests, so even screens that never touched the LLM, such as policy lookup, slowed down.

The retries were correct and the fallback worked. What was missing was memory. Every request rediscovered, slowly and expensively, that the provider was down. A circuit breaker would have noticed after five failures, sent every later request straight to the fallback in milliseconds, and checked the primary again every 30 seconds.

### The idea

A circuit breaker remembers recent failures for one dependency and, once they cross a threshold, stops calling it for a while. The AI guideline asks you to "add circuit breaker pattern to fail fast when LLM provider is consistently unavailable" (Provider Integration 6) and spells out the rule: **open after N consecutive failures, half-open after cooldown period** (Error Handling 3). The standard Code Generator asks for the same on all external service calls, naming **Polly, resilience4j and pybreaker** (Cloud-Native 12).

The mental model is the trip switch in your fuse box. Retries are you flicking a light switch a couple of times when the bulb flickers. The breaker is the trip switch: when the circuit is clearly faulty it cuts power for everyone at once, so nothing keeps drawing current into the fault, and later someone tries it once to see if the fault has cleared.

### How it works

1. **Three states.** *Closed*: calls flow normally and failures are counted. *Open*: calls are rejected immediately with your own `CircuitOpenError`, so the fallback or graceful-degradation path runs without any network call. *Half-open*: after the cooldown, one probe request is let through. Success closes the circuit; failure opens it again for another cooldown.
2. **Decide what trips it.** The guideline's rule is N consecutive failures. Count only signals that mean "provider down": 5xx and overloaded responses, timeouts, connection resets. A 429 means you are calling too fast, which backoff with `Retry-After` handles. A 400 context-length or content-filter error and a 401 come from a provider that answered, and need a different fix (a 401 alerts ops). For high traffic, an error-rate window (for example, more than half of the calls in the last 30 seconds failed, with a minimum call count) catches partial outages that never produce N failures in a row. resilience4j and Polly offer both styles.
3. **One breaker per provider + model.** A GPT-5.5 deployment that is overloaded should not block GPT-5.4-mini classification or the embedding endpoint. Key breakers like `azure-openai:gpt-5.5`, `bedrock:claude`, matching the model roles in your config.
4. **The breaker sits outside the retry loop.** Check the breaker first; if it is open, skip the retries entirely. If it is closed, run the retry policy from `llm/retry` and record one outcome per request. A breaker inside the loop counts every attempt, trips three to four times too early, and makes an open circuit cost a full backoff schedule.
5. **Choose a cooldown and where the state lives.** The guideline leaves N and the cooldown to you; 5 failures and 30 seconds are common starting points, tuned from incident data. In-memory state per replica is simplest. Shared state (pybreaker can store state in Redis) makes all replicas trip together but puts Redis on the request path.
6. **Make it visible.** Emit state changes as a metric (for example `llm_circuit_state{provider, model}`), log them with the trace ID, alert on open, and report breaker state on the health endpoint (Error Handling 10). LiteLLM's Router has a similar idea built in: it puts a failing deployment into cooldown and routes to the others.

### In code

```python
# llm/circuit_breaker.py
"""One breaker per provider+model: fail fast while that provider is down."""
import time

from llm.errors import CircuitOpenError, ProviderTimeoutError, ProviderUnavailableError

TRIP_ERRORS = (ProviderUnavailableError, ProviderTimeoutError)  # 5xx, timeouts, resets


class CircuitBreaker:
    def __init__(self, name: str, failure_threshold: int = 5, cooldown_seconds: float = 30.0):
        self.name = name  # e.g. "azure-openai:gpt-5.5"
        self.failure_threshold = failure_threshold
        self.cooldown_seconds = cooldown_seconds
        self._state, self._failures, self._opened_at, self._probing = "closed", 0, 0.0, False

    def before_call(self) -> None:
        """Raise CircuitOpenError instead of calling a provider that is down."""
        if self._state == "open" and time.monotonic() - self._opened_at >= self.cooldown_seconds:
            self._state, self._probing = "half_open", False
        if self._state == "open" or (self._state == "half_open" and self._probing):
            raise CircuitOpenError(self.name)  # no network call: fallback.py takes over
        if self._state == "half_open":
            self._probing = True  # exactly one probe request goes through

    def record_success(self) -> None:
        self._state, self._failures, self._probing = "closed", 0, False

    def record_failure(self, error: Exception) -> None:
        if not isinstance(error, TRIP_ERRORS):
            return self.record_success()  # 429, 400, 401: the provider answered, so it is up
        self._failures += 1
        if self._state == "half_open" or self._failures >= self.failure_threshold:
            self._state, self._opened_at, self._probing = "open", time.monotonic(), False
# Caller (llm/llm_client.py): before_call(), then llm/retry.call_with_retry(), then record once per request.
```

*A minimal per provider+model breaker: closed, open, half-open with one probe, tripped only by provider-down errors.*

### Where it applies

> **Chat copilot**  
> When the primary model's breaker is open, route straight to the fallback provider or a cached answer. p99 latency stays close to the fallback's normal latency instead of timeout plus retries.

> **RAG pipeline**  
> Give the reranker and the self-hosted embedding server their own breakers. If the reranker's circuit is open, return results in vector-search order and log the degradation, rather than failing the whole answer.

> **Agents with tools**  
> Wrap each external tool API in a breaker. An open circuit returns a clear "tool unavailable" result to the agent, which then stops or asks for help instead of retrying in its loop or inventing a result.

> **Batch pipeline on an internal model server**  
> When the breaker opens, pause the queue consumer and leave items in the queue. The struggling model server gets room to recover, and nothing burns retries or lands in the dead letter queue for an outage that will pass.

### Trade-offs

The breaker trades a few correct calls for speed and protection during real outages. The choices are what trips it, where its state lives and how long it stays open.

| Approach | Strengths | Costs | Choose when |
|---|---|---|---|
| **Retries and timeouts only, no breaker** | Fewest moving parts | Every request in an outage pays timeout plus retries; worker pools fill; the struggling provider keeps receiving load | Low traffic internal tools where a slow failure is acceptable |
| **N consecutive failures, in-memory per replica** | Simple, matches the guideline, no new dependency | Each replica must see its own N failures; misses partial outages where some calls still succeed | Default for most services with a handful of replicas |
| **Error-rate window with a minimum call count** | Catches partial outages and brownouts | More settings to tune; can false-trip on bursty traffic if the minimum is too low | High traffic services where providers degrade rather than fail outright |
| **Shared state in Redis** | All replicas trip and recover together; one probe for the cluster | Redis is now on the hot path and needs its own fallback; more code | Many replicas, expensive failures (long timeouts), Redis already run as critical infrastructure |

**✅ Use it when**

- A fallback provider, smaller model, cached answer or clear degraded message exists to send traffic to
- Failures are slow (timeouts) or expensive, so failing fast saves real time and money
- Many requests share the same dependency, so one request's discovery can spare the rest

**⚠️ Think twice when**

- Tripping on 429s or on 400 and 401 errors: those are pacing or request problems, not an unavailable provider
- One global breaker for every provider and model
- There is nowhere to fail over to and nobody is alerted, so an open circuit just turns into silent errors

### Pitfalls

- **Counting the wrong errors**: a burst of 429s at peak hour trips a breaker that counts everything, and the whole app moves to the fallback while the primary is healthy. Rate limits belong to backoff and the retry budget.
- **Breaker inside the retry loop**: each attempt counts as a failure, so one bad request can trip the circuit, and an open circuit still costs the user the full 1s/2s/4s schedule.
- **One breaker for everything**: a single key for "the LLM" lets an outage on one model or region block healthy ones. Key by provider and model.
- **Silent open circuits**: without a metric, a log line and an alert on state changes, ops learn about the outage from users, and nobody notices a breaker stuck open after a bad config change.

### Architect's lens

**Ask the client**

- Is a second provider, region or smaller model approved for failover, including for your data residency and compliance rules?
- What should a user see while the primary is down: a fallback model's answer, a cached answer, or a clear "assistant unavailable" message?
- How many replicas will run, and is Redis or a similar store already operated as critical infrastructure?
- Who is alerted when a breaker opens, and does time spent on the fallback count against an SLA with your business users?

**Line for the solution design**

> *Every provider and model pair has its own circuit breaker in llm/, checked before the retry policy: it opens after 5 consecutive 5xx or timeout failures, fails fast to the fallback path while open, lets one half-open probe through after a 30-second cooldown, and publishes its state as a metric, an alert and part of the /health response.*

### Connects to

- **Retries with exponential backoff & jitter**: Retries handle a blip within one request; the breaker sits outside them and handles an outage across all requests.
- **Provider abstraction & config-driven models**: The adapter's own error types (ProviderTimeoutError, RateLimitError) are what let the breaker decide what counts as "provider down" for every vendor.
- **Fallbacks, multi-provider routing & graceful degradation**: Next: an open circuit is only useful if there is a fallback provider, cached answer or degraded message to send traffic to.
- **LLM metrics, dashboards, alerting & cost attribution**: Breaker state changes are a key metric and alert for LLM operations.

### Key takeaways

1. A breaker fails fast while a provider is consistently unavailable: closed, open after N consecutive failures, half-open probe after a cooldown.
2. Trip only on provider-down signals (5xx, timeouts, resets), keep one breaker per provider + model, and check it before the retry loop.
3. An open circuit must lead somewhere: a fallback or degraded answer for users, and a metric and alert for ops.

### From the source

`AI Code Generator: LLM Provider Integration 6` · `AI Code Generator: Error Handling 3` · `Code Generator: Cloud-Native 12`

---

## ✍️ Checks with answers

*Answer on the page first if you want the spaced repetition to count. This copy shows the answers.*

### Q1. Circuit breakers for LLM providers

*New concept · Level 1 · Recall*

Both guidelines ask for circuit breakers: the AI guideline in Provider Integration 6 and Error Handling 3, the standard Code Generator in Cloud-Native 12. What does the AI guideline say the breaker does?

- ⬜ **A.** It retries each failed call up to 3 times at 1s, 2s and 4s, then stays open until an engineer resets it manually
- ✅ **B. It opens after N consecutive failures so calls fail fast, then goes half-open after a cooldown period to test whether the provider has recovered** ← correct answer
- ⬜ **C.** It opens when a single user exceeds 10 requests per minute, and closes again when that user's rate limit window resets
- ⬜ **D.** It opens when one request exceeds the 30-60 second timeout and sends all later traffic to the fallback provider for the rest of the day

> **✅ Correct answer: B**
>
> **Why, and why the other choices are wrong**
>
> Error Handling 3 reads: **open after N consecutive failures, half-open after cooldown period**, and Provider Integration 6 gives the purpose: fail fast when the provider is *consistently* unavailable. The 1s/2s/4s schedule is the retry rule (Error Handling 2); the breaker sits outside it and recovers on its own through the half-open probe, with no manual reset. 10 requests per minute is the per-user rate limit (Guardrails 10), which protects you from abusive users, not from a failing provider. One slow request is not a consistent outage, and a breaker that never probes would keep a recovered provider out all day.

### Q2. Circuit breakers for LLM providers

*New concept · Level 2 · Apply*

A hospital group's discharge-summary assistant has a breaker on its primary model that counts every error. On a busy Monday morning a burst of 429 rate-limit responses trips it, and for 20 minutes clinicians get answers from the weaker fallback model, although the provider's status page shows no incident. What change do you recommend?

- ⬜ **A.** Raise the threshold from 5 to 50 consecutive failures, so short bursts of any error can no longer trip the breaker
- ⬜ **B.** Remove the breaker, because retries with exponential backoff already handle rate limits and timeouts correctly
- ⬜ **C.** Move the breaker inside the retry loop so each attempt is counted, which lets it react faster to real outages
- ✅ **D. Count only 5xx, timeouts and connection failures toward tripping; leave 429s to backoff with Retry-After and the retry budget** ← correct answer

> **✅ Correct answer: D**
>
> **Why, and why the other choices are wrong**
>
> A 429 means **you are calling too fast**, not that the provider is unavailable; Error Handling 1 maps it to exponential backoff and retry-after. The breaker should count only provider-down signals. Raising the threshold to 50 makes the breaker useless in a real outage: 50 timeouts at 60 seconds each is a long time. Removing it brings back the slow-failure problem the breaker solves. Counting each retry attempt makes false trips *more* likely, and an open circuit inside the loop still costs the full backoff schedule.

### Q3. Circuit breakers for LLM providers

*New concept · Level 3 · Trade-off*

A retail client's product search assistant runs on 40 Kubernetes pods. Redis is used only for the semantic cache, and the app is designed to keep working when Redis is down. In past provider outages, calls failed fast with connection errors in under 2 seconds. The platform team wants no new dependency on the request path. Where should breaker state live?

- ✅ **A. In memory on each pod: each pod spends a few fast failures before it trips, and the breaker keeps working even when Redis is down** ← correct answer
- ⬜ **B.** In Redis, shared by all 40 pods, so the whole cluster trips on the same 5 failures and sends a single half-open probe
- ⬜ **C.** In one Redis key covering every provider and model, so any outage moves the whole assistant to the fallback at once
- ⬜ **D.** Nowhere: with failures this fast, the 30-60 second timeouts and 3 retries already protect users well enough

> **✅ Correct answer: A**
>
> **Why, and why the other choices are wrong**
>
> The constraints decide it. Failures are **fast** here, so letting each pod see its own 5 failures costs at most about 200 quick errors cluster-wide, and Redis stays optional as designed. Shared Redis state is a reasonable choice when failures are slow or expensive, but here it adds the hot-path dependency the team ruled out, and an outage of Redis would then also break the breaker. A single key for every provider and model is the "one breaker for everything" pitfall. No breaker means every request still pays three retries with backoff during an outage, about 7 seconds of waiting before the fallback.

### Q4. AI-native project structure & separation of concerns

*Review · Box 1 · Level 1 · Recall*

A legal team wants a nightly batch pipeline that summarises new contracts with GPT-5.5 and writes results to a database. No chat, no tools, no retrieval. A reviewer asks why your repository has no `agents/`, `memory/` or `rag/` folders. Which statement matches the AI guideline's project template and Design Principle 8 (Modularity)?

- ⬜ **A.** Every template folder is part of the standard, so `agents/`, `memory/` and `rag/` should exist as empty stubs until the client needs them
- ⬜ **B.** The AI template applies only to chat and RAG apps; a batch pipeline should follow the standard Code Generator's structure instead
- ✅ **C. Layers exist for concerns that exist: `agents/`, `memory/`, `rag/` are "if applicable"; `config/`, `prompts/`, `llm/`, `guardrails/`, `tests/` apply to all AI apps** ← correct answer
- ⬜ **D.** Folders are optional for batch work, so the prompts, client code and parsing can live together in `utils/` to keep the pipeline small

> **✅ Correct answer: C**
>
> **Why, and why the other choices are wrong**
>
> The template marks `agents/`, `memory/` and `rag/` **(if applicable)** and `embeddings/` **(if using RAG)**; Modularity separates prompts, LLM client, guardrails, RAG and agents *where they exist*. Last time you chose to create every folder as an empty stub. It is tempting because the repository then looks like the full guideline at handover, but an empty folder promises a capability nobody built, has nothing to test and misleads the next team. The AI guideline says not to run the standard generator separately: it already embeds the standard principles. Putting everything in `utils/` loses the `llm/` and `prompts/` seams a batch job still needs.

### Q5. Retries with exponential backoff & jitter

*Review · Box 1 · Level 2 · Apply*

An IT services firm's internal copilot calls models through LiteLLM with 3 retries configured. The provider SDK underneath also has its built-in retries switched on, and the API gateway in front of the service retries 5xx responses 3 times. During a provider incident, requests took minutes and the provider dashboard showed far more calls than user requests. What do you change?

- ✅ **A. Let one layer own retries (`llm/retry`: jittered 1s/2s/4s inside a deadline) and turn off the SDK and gateway retries for LLM calls** ← correct answer
- ⬜ **B.** Keep all three layers but reduce each to 1 retry, so every layer still protects against blips while the total stays manageable
- ⬜ **C.** Keep all three layers and add jitter to each of them, so the retries are spread out and no longer arrive at the provider in waves
- ⬜ **D.** Increase the gateway timeout to 120 seconds so the lower layers have enough time to finish all of their retries before the gateway gives up

> **✅ Correct answer: A**
>
> **Why, and why the other choices are wrong**
>
> This is **retry stacking**: attempts multiply across layers, so 3 layers can turn one request into a dozen or more provider calls and a wait far beyond any deadline. The fix is ownership: one layer, with the guideline's max 3 retries at 1s/2s/4s plus jitter, inside a per-request deadline. One retry per layer still multiplies (2 x 2 x 2 = 8 calls) and no single place sees the deadline. Jitter spreads retries in time but does not reduce how many there are. A longer gateway timeout makes users wait longer for the same storm.

### Q6. Clean code foundations: SOLID, DRY, KISS & conventions

*Review · Box 1 · Level 1 · Recall*

Coding Guideline 8 of the standard Code Generator says "Follow DRY principle". As the principle was originally defined ("every piece of knowledge must have a single, unambiguous, authoritative representation within a system"), what repetition does DRY ask you to remove?

- ⬜ **A.** Any two blocks of code that look alike, which should be merged into one shared helper or base class as soon as the second one appears, whoever owns them
- ⬜ **B.** Repeated calls to the same library function, which should always be wrapped in a project helper so the library is used in exactly one place
- ⬜ **C.** Repeated explanation: method summaries and README text that restate what the code does, since well-named code already documents itself
- ✅ **D. Duplicated knowledge: a rule, value or decision that has more than one source of truth and would have to be changed in several places together** ← correct answer

> **✅ Correct answer: D**
>
> **Why, and why the other choices are wrong**
>
> DRY is about **knowledge**, not text: a token-price table, a PII rule or a model name that lives in two places will drift. Two functions that look alike but serve owners with different reasons to change are not the same knowledge. Last time you chose "DRY takes priority: extract any logic written twice". It is tempting because it reads as strict compliance, but merging look-alike code across owners creates the wrong abstraction that then needs flags or subclasses, against KISS and single responsibility. Wrapping every library call is not required. Guidelines 30 and 33 ask for method summaries and a README, so documentation is not the duplication DRY targets.

