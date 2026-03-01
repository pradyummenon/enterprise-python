# Async Patterns

Python's `asyncio` is not threading. It is cooperative multitasking on a single
thread. The event loop runs coroutines one at a time -- when a coroutine hits
`await`, it yields control back to the loop, which picks up another coroutine
that is ready. Nothing runs in parallel. Everything runs concurrently.

This distinction matters because it means you get concurrency without locks
(mostly), but one blocking call can stall your entire application.

---

## `asyncio.run()` -- one entry point, at the top

There should be exactly one call to `asyncio.run()` in your program. It creates
the event loop, runs your top-level coroutine, and tears everything down when
it finishes. Do not call it from inside an async function. Do not create multiple
event loops.

```python
# cli.py
import asyncio

async def main() -> None:
    async with create_store(config) as store:
        result = await process(store, data)
        display(result)

if __name__ == "__main__":
    asyncio.run(main())
```

Everything else flows from this single entry point. Your `main()` coroutine sets
up resources, runs the application logic, and cleans up. The `async with` block
guarantees teardown even on exceptions.

---

## `asyncio.gather()` -- concurrent fan-out

When you have multiple independent operations, `gather()` runs them concurrently
and collects the results in order.

```python
async def fetch_all(ids: list[str]) -> list[Result]:
    tasks = [fetch_one(id) for id in ids]
    return await asyncio.gather(*tasks)
```

If any task raises, `gather()` cancels the remaining tasks and re-raises the
first exception. For fault-tolerant fan-out, use `return_exceptions=True`:

```python
async def fetch_all_tolerant(ids: list[str]) -> list[Result]:
    tasks = [fetch_one(id) for id in ids]
    results = await asyncio.gather(*tasks, return_exceptions=True)

    successes: list[Result] = []
    for i, result in enumerate(results):
        if isinstance(result, BaseException):
            logger.warning("fetch failed for id=%s: %s", ids[i], result)
        else:
            successes.append(result)
    return successes
```

With `return_exceptions=True`, exceptions are returned as values in the results
list instead of being raised. You inspect each result and handle failures
individually. This is the pattern you want when partial results are acceptable.

---

## `asyncio.to_thread()` -- bridging sync and async

Not every library has an async API. Database drivers, file parsers, legacy
clients -- many are synchronous. Calling them directly inside an async function
blocks the event loop and kills your concurrency.

`asyncio.to_thread()` runs a synchronous function in a thread pool, returning
an awaitable that resolves when the function completes. The event loop stays
free to handle other coroutines while the blocking call runs in a background
thread.

```python
async def query_database(self, query: str) -> list[Record]:
    try:
        return await asyncio.to_thread(self._sync_client.execute, query)
    except Exception as exc:
        logger.warning("Database query failed: %s", exc)
        return []
```

This is the correct escape hatch for sync I/O. It does introduce threading, so
the sync function must be thread-safe. Most database clients and HTTP libraries
are, but check the docs if you are unsure.

---

## `asyncio.wait_for()` -- timeout enforcement

Every external call needs a timeout. `wait_for()` wraps a coroutine with a
deadline. If the coroutine does not complete within the timeout, it is cancelled
and `asyncio.TimeoutError` is raised.

```python
async def execute(self, request: Request) -> Response:
    try:
        return await asyncio.wait_for(
            self._run_pipeline(request),
            timeout=self._timeout,
        )
    except asyncio.TimeoutError:
        raise PipelineTimeoutError(self._timeout)
```

Convert the low-level `asyncio.TimeoutError` into a domain-specific exception.
Callers should not need to know that timeouts are implemented via asyncio
internals -- they should catch `PipelineTimeoutError` and handle it at the
application layer.

The timeout value should come from configuration, not be hardcoded. What is
acceptable for a batch job (120 seconds) is unacceptable for an API endpoint
(10 seconds).

---

## Async context managers -- resource lifecycle

Async context managers handle the setup and teardown of resources that require
awaiting. Connection pools, HTTP sessions, database clients -- anything that
needs an async close.

```python
class DatabaseClient:
    def __init__(self, uri: str) -> None:
        self._uri = uri
        self._pool: ConnectionPool | None = None

    async def __aenter__(self) -> "DatabaseClient":
        self._pool = await create_pool(self._uri)
        return self

    async def __aexit__(self, *args: object) -> None:
        if self._pool is not None:
            await self._pool.close()

    async def query(self, sql: str) -> list[Row]:
        if self._pool is None:
            raise RuntimeError("Client not initialized -- use 'async with'")
        return await self._pool.fetch(sql)
```

Usage:

```python
async with DatabaseClient(uri) as db:
    rows = await db.query("SELECT id, name FROM items WHERE active = true")
```

The `__aenter__` method creates the pool and returns the client. The
`__aexit__` method closes the pool, even if the block raises an exception.
This is the same deterministic cleanup guarantee as synchronous `with` blocks,
extended to async resources.

For simpler cases, `contextlib.asynccontextmanager` avoids the class
boilerplate:

```python
from contextlib import asynccontextmanager
from collections.abc import AsyncIterator

@asynccontextmanager
async def open_session(config: SessionConfig) -> AsyncIterator[Session]:
    session = await Session.connect(config)
    try:
        yield session
    finally:
        await session.close()
```

---

## The cardinal sin: sync I/O inside async functions

This is the single most common mistake in async Python. A synchronous blocking
call inside an async function blocks the entire event loop. Every other
coroutine waiting to run is stalled until the blocking call returns.

```python
# WRONG -- blocks the entire event loop
async def bad_fetch(url: str) -> str:
    return requests.get(url).text  # blocks!
```

While `requests.get()` waits for the network response, the event loop cannot
run any other coroutines. If you have 100 concurrent requests, they all wait
in line behind this one blocking call.

```python
# RIGHT -- use an async HTTP client
async def good_fetch(url: str) -> str:
    async with httpx.AsyncClient() as client:
        response = await client.get(url)
        return response.text
```

`httpx.AsyncClient` uses non-blocking I/O. When it awaits the network response,
the event loop runs other coroutines. This is the entire point of async.

If you must use a sync library, wrap it with `asyncio.to_thread()`:

```python
# ACCEPTABLE -- offloads to thread pool
async def bridged_fetch(url: str) -> str:
    return await asyncio.to_thread(requests.get, url)
```

This is not as efficient as a native async client, but it does not block the
event loop.

---

## Semaphores -- concurrency limiting

Unbounded concurrency is a denial-of-service attack on your own dependencies.
If you fire 10,000 concurrent requests at an external API, you will get rate
limited, overwhelm connection pools, or crash downstream services.

`asyncio.Semaphore` limits how many coroutines can enter a block concurrently:

```python
sem = asyncio.Semaphore(10)

async def rate_limited_fetch(url: str) -> str:
    async with sem:
        return await fetch(url)
```

At most 10 coroutines will be inside the `async with sem` block at any time.
Additional coroutines wait until a slot opens up.

Use this pattern when calling external APIs, database connections, or any
resource with a concurrency limit. The semaphore value should match the capacity
of the downstream system, not the number of tasks you want to run.

A more complete example with `gather()`:

```python
async def fetch_batch(urls: list[str], max_concurrent: int = 10) -> list[str]:
    sem = asyncio.Semaphore(max_concurrent)

    async def _limited(url: str) -> str:
        async with sem:
            async with httpx.AsyncClient() as client:
                response = await client.get(url)
                return response.text

    return await asyncio.gather(*[_limited(url) for url in urls])
```

---

## Common pitfalls

### Session-scoped async fixtures cause deadlocks

If you use `pytest-asyncio` with `scope="session"` fixtures, you will hit
deadlocks. The session fixture runs on one event loop, but each test function
may get its own loop. The fixture's coroutine blocks waiting for a loop that
is no longer running.

```python
# WRONG -- deadlocks under pytest-asyncio
@pytest.fixture(scope="session")
async def db_pool():
    pool = await create_pool(uri)
    yield pool
    await pool.close()

# RIGHT -- use function scope for async fixtures
@pytest.fixture(scope="function")
async def db_pool():
    pool = await create_pool(uri)
    yield pool
    await pool.close()
```

Use `scope="function"` for async fixtures. The overhead of creating and
destroying the resource per test is worth avoiding the deadlock.

### Forgetting to await a coroutine

```python
# WRONG -- result is a coroutine object, not the actual value
result = fetch_data(item_id)

# RIGHT
result = await fetch_data(item_id)
```

Python will emit a `RuntimeWarning: coroutine 'fetch_data' was never awaited`
warning, but only at garbage collection time. Enable `-W error::RuntimeWarning`
in your test runner to turn these into hard failures.

### Fire-and-forget tasks that get garbage collected

```python
# WRONG -- task may be garbage collected before it completes
async def handle_event(event: Event) -> None:
    asyncio.create_task(process_in_background(event))
```

The task is not referenced anywhere. If the garbage collector runs before the
task completes, the task is cancelled silently.

```python
# RIGHT -- hold a reference to the task
class EventProcessor:
    def __init__(self) -> None:
        self._background_tasks: set[asyncio.Task] = set()

    async def handle_event(self, event: Event) -> None:
        task = asyncio.create_task(process_in_background(event))
        self._background_tasks.add(task)
        task.add_done_callback(self._background_tasks.discard)
```

Keep a set of active tasks and let them remove themselves via a done callback.
This guarantees the task lives until it completes or is explicitly cancelled.
