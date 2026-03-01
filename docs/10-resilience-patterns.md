# Resilience Patterns

External services fail. Networks drop packets. Databases run out of
connections. Resilience patterns do not prevent failures -- they contain them.
The goal is to keep your application functional (possibly degraded) when a
dependency is down, and to recover automatically when it comes back.

Three patterns form the core: circuit breakers, retries with backoff, and
timeouts. Each solves a different problem. Together, they make the difference
between a cascade of 500 errors and a graceful degradation.

---

## The three-state circuit breaker

A circuit breaker tracks failures to an external dependency and short-circuits
calls when the dependency is unhealthy. This prevents your application from
piling up requests against a dead service, exhausting connection pools, and
making the failure worse.

The state machine has three states:

```
CLOSED  --[failures >= threshold]--> OPEN
OPEN    --[timeout elapsed]-------> HALF_OPEN
HALF_OPEN --[success]-------------> CLOSED
HALF_OPEN --[failure]-------------> OPEN
```

**CLOSED** is the normal operating state. Calls pass through. Failures are
counted. When the failure count reaches the threshold, the circuit opens.

**OPEN** means the dependency is considered down. All calls fail immediately
with a `ServiceUnavailableError` without touching the network. After a recovery
timeout elapses, the circuit transitions to half-open.

**HALF_OPEN** is the probe state. A single call is allowed through. If it
succeeds, the circuit closes and normal operation resumes. If it fails, the
circuit opens again.

---

## Full circuit breaker implementation

```python
import asyncio
import time
from collections.abc import Awaitable, Callable
from enum import Enum
from typing import TypeVar

T = TypeVar("T")


class CircuitState(Enum):
    CLOSED = "closed"
    OPEN = "open"
    HALF_OPEN = "half_open"


class CircuitBreaker:
    """Three-state circuit breaker for async callables."""

    def __init__(
        self,
        name: str,
        failure_threshold: int = 5,
        recovery_timeout: float = 60.0,
    ) -> None:
        self._name = name
        self._failure_threshold = failure_threshold
        self._recovery_timeout = recovery_timeout
        self._state = CircuitState.CLOSED
        self._failure_count = 0
        self._opened_at: float = 0.0
        self._lock = asyncio.Lock()

    @property
    def state(self) -> CircuitState:
        return self._state

    async def call(
        self, func: Callable[..., Awaitable[T]], *args: object, **kwargs: object
    ) -> T:
        async with self._lock:
            if self._state == CircuitState.OPEN:
                if time.monotonic() - self._opened_at >= self._recovery_timeout:
                    self._state = CircuitState.HALF_OPEN
                    logger.info(
                        "circuit_breaker.half_open",
                        circuit=self._name,
                    )
                else:
                    raise ServiceUnavailableError(
                        f"Circuit '{self._name}' is OPEN"
                    )

        try:
            result = await func(*args, **kwargs)
            await self._on_success()
            return result
        except Exception as exc:
            await self._on_failure(exc)
            raise

    async def _on_success(self) -> None:
        async with self._lock:
            if self._state == CircuitState.HALF_OPEN:
                logger.info(
                    "circuit_breaker.closed",
                    circuit=self._name,
                )
            self._state = CircuitState.CLOSED
            self._failure_count = 0

    async def _on_failure(self, exc: Exception) -> None:
        async with self._lock:
            self._failure_count += 1
            if self._failure_count >= self._failure_threshold:
                self._state = CircuitState.OPEN
                self._opened_at = time.monotonic()
                logger.error(
                    "circuit_breaker.opened",
                    circuit=self._name,
                    threshold=self._failure_threshold,
                    last_error=str(exc),
                )
```

Usage:

```python
breaker = CircuitBreaker(name="inventory-api", failure_threshold=5, recovery_timeout=30.0)

async def get_inventory(item_id: str) -> Inventory:
    return await breaker.call(inventory_client.fetch, item_id)
```

The `_lock` is an `asyncio.Lock`, not a threading lock. It serializes state
transitions so two concurrent calls cannot both move the circuit from half-open
to closed at the same time. The lock is only held during state checks and
updates, not during the actual call.

`time.monotonic()` is used instead of `time.time()` because it is immune to
clock adjustments. The recovery timeout needs a steady clock, not wall time.

---

## Tenacity for retries

Retries compensate for transient failures -- network blips, rate limits, brief
outages. The key is exponential backoff: each retry waits longer than the last,
giving the failing service time to recover.

```python
from tenacity import (
    retry,
    retry_if_exception_type,
    stop_after_attempt,
    wait_exponential,
)


@retry(
    retry=retry_if_exception_type(RetryableError),
    wait=wait_exponential(multiplier=1, min=2, max=60),
    stop=stop_after_attempt(4),
    reraise=True,
)
async def call_external_api(request: Request) -> Response:
    async with httpx.AsyncClient(timeout=10.0) as client:
        response = await client.post(url, json=request.to_dict())
        if response.status_code == 429:
            raise RateLimitError("Rate limited by upstream")
        if response.status_code >= 500:
            raise ServiceUnavailableError(f"Upstream returned {response.status_code}")
        response.raise_for_status()
        return Response.from_dict(response.json())
```

Breaking down the parameters:

- **`retry=retry_if_exception_type(RetryableError)`** -- only retry exceptions
  that inherit from `RetryableError`. A `ConfigError` or `ValidationError`
  should not be retried because the same input will produce the same failure.

- **`wait=wait_exponential(multiplier=1, min=2, max=60)`** -- wait 2 seconds
  before the first retry, then 4, then 8, capped at 60 seconds. The
  `multiplier` scales the base. This prevents thundering herds where all
  clients retry at the same instant.

- **`stop=stop_after_attempt(4)`** -- give up after 4 total attempts (1 initial
  + 3 retries). Retrying forever is a resource leak.

- **`reraise=True`** -- when all retries are exhausted, raise the last
  exception instead of wrapping it in a `tenacity.RetryError`. This keeps the
  exception hierarchy clean for callers.

---

## RetryableError as a marker class

Not all errors are retryable. A missing configuration value will fail every
time. A malformed request will fail every time. Only transient errors should
trigger retries.

Use an exception hierarchy to mark which errors are retryable:

```python
class AppError(Exception):
    """Base exception for the application."""


class RetryableError(AppError):
    """Base for errors that are worth retrying."""


class RateLimitError(RetryableError):
    """Upstream rate limited us -- retry after backoff."""


class ServiceUnavailableError(RetryableError):
    """Upstream is down -- retry after backoff."""


class TransientConnectionError(RetryableError):
    """Network blip -- retry immediately or after short backoff."""


class ConfigError(AppError):
    """Configuration is invalid -- retrying will not help."""


class ValidationError(AppError):
    """Input is invalid -- retrying will not help."""
```

`ConfigError` and `ValidationError` inherit from `AppError`, not
`RetryableError`. The tenacity decorator checks `isinstance(exc, RetryableError)`.
If the exception is not a subclass, tenacity re-raises immediately without
retrying.

This is a simple, explicit mechanism. Looking at the class hierarchy tells you
exactly which errors trigger retries and which do not.

---

## Timeouts on every external call

Every call to an external system needs a timeout. Without one, a stalled
dependency can hold your connection open indefinitely, exhausting your
connection pool and cascading the failure to your callers.

```python
async with httpx.AsyncClient(
    timeout=httpx.Timeout(connect=5.0, read=30.0, write=10.0, pool=5.0)
) as client:
    response = await client.get(url)
```

The `httpx.Timeout` object lets you set granular timeouts:

- **`connect`** -- how long to wait for a TCP connection. If the service is
  unreachable, fail fast (5 seconds).
- **`read`** -- how long to wait for response data after the connection is
  established. This is the main timeout (30 seconds for large responses).
- **`write`** -- how long to wait for the request body to be sent.
- **`pool`** -- how long to wait for a connection from the pool.

For simpler cases:

```python
async with httpx.AsyncClient(timeout=10.0) as client:
    response = await client.get(url)
```

This sets all four timeouts to 10 seconds. Good enough for most internal
service calls.

---

## Combining all three -- the layering

The three patterns compose in a specific order. Getting the order wrong defeats
the purpose.

```
timeout wraps everything
  circuit breaker wraps the retry
    retry wraps the actual call
```

From the inside out:

1. **The actual call** makes the network request.
2. **Retry** catches transient failures and retries with backoff.
3. **Circuit breaker** counts failures across multiple callers. When the
   failure rate is too high, it short-circuits all calls, preventing retries
   from piling up against a dead service.
4. **Timeout** is the outer boundary. If the entire sequence (retries included)
   takes too long, cut it off.

```python
breaker = CircuitBreaker(name="order-service", failure_threshold=5, recovery_timeout=30.0)

@retry(
    retry=retry_if_exception_type(RetryableError),
    wait=wait_exponential(multiplier=1, min=2, max=30),
    stop=stop_after_attempt(3),
    reraise=True,
)
async def _call_with_retry(request: Request) -> Response:
    return await breaker.call(order_client.submit, request)

async def submit_order(request: Request) -> Response:
    try:
        return await asyncio.wait_for(_call_with_retry(request), timeout=45.0)
    except asyncio.TimeoutError:
        raise PipelineTimeoutError(timeout=45.0)
```

Why this order matters:

- If retry wraps the circuit breaker, retries happen even when the circuit is
  open (wasting time on immediate failures).
- If timeout wraps only the call (not the retries), three retries with 30-second
  timeouts each could take 90 seconds total. The outer timeout caps the entire
  sequence.

---

## Graceful degradation

When a dependency fails and all retries are exhausted, the question is: what do
you return?

If the failed dependency provides supplementary data (recommendations, analytics,
enrichment), return a degraded response instead of a 500 error.

```python
async def _query_store(self, query: str) -> list[Result]:
    try:
        return await asyncio.to_thread(self._store.search, query)
    except Exception as exc:
        logger.warning(
            "store_query_failed",
            query=query,
            error=str(exc),
        )
        return []  # degrade gracefully
```

The caller gets an empty list, not an exception. The endpoint still returns a
200 response, but with fewer results. The user experience is degraded but not
broken.

More nuanced degradation returns explicit status:

```python
@dataclass(frozen=True)
class SearchResponse:
    results: list[Result]
    degraded: bool = False
    degraded_reason: str | None = None

async def search(self, query: str) -> SearchResponse:
    try:
        results = await self._store.search(query)
        return SearchResponse(results=results)
    except Exception as exc:
        logger.warning("search_degraded", error=str(exc))
        return SearchResponse(
            results=[],
            degraded=True,
            degraded_reason="Search backend unavailable",
        )
```

The `degraded` flag lets the frontend show a banner: "Some results may be
missing." This is honest and actionable.

If the failed dependency is critical (authentication, primary data source),
degradation is not an option -- fail loudly with a clear error.

---

## Logging state transitions

Circuit breaker state changes are operational events. They tell you when a
dependency started failing, when it recovered, and how often it flaps.

```python
logger.info(
    "circuit_breaker.half_open",
    circuit=self._name,
)

logger.info(
    "circuit_breaker.closed",
    circuit=self._name,
)

logger.error(
    "circuit_breaker.opened",
    circuit=self._name,
    threshold=self._failure_threshold,
    last_error=str(exc),
)
```

Use structured logging with consistent event names. This makes it easy to
create dashboards and alerts:

- Alert on `circuit_breaker.opened` -- a dependency is down.
- Track `circuit_breaker.half_open` to `circuit_breaker.closed` transitions
  -- the dependency recovered.
- Count `circuit_breaker.opened` events per hour -- if a circuit flaps
  frequently, the dependency is unstable and needs investigation.

The `circuit` field identifies which dependency is affected. The `threshold`
and `last_error` fields provide context for on-call engineers who will see
this at 3 AM.
