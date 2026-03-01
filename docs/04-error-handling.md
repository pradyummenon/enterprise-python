# Error Handling

Errors are not exceptional. They are a regular part of program execution. Networks fail.
Users send garbage. Databases go down. The question is not whether errors happen, but
whether your code handles them in a way that is debuggable, recoverable, and consistent.

This document covers how to build an error hierarchy that scales from a single module
to a multi-team codebase.

---

## The Base Exception Pattern

Every project gets one root exception. Every application-specific error inherits from it.
This lets you catch all known errors in one place while still letting truly unexpected
errors (like `MemoryError` or `KeyboardInterrupt`) propagate normally.

```python
from __future__ import annotations


class AppError(Exception):
    """Base exception for all application errors.

    Catch this to handle any expected error from the application.
    Do not catch this to swallow errors silently -- always log or re-raise.
    """
```

That is the entire class. No extra fields, no magic. Just a common ancestor.

The benefit shows up at the API boundary:

```python
try:
    result = await process_order(order_id)
except AppError as exc:
    # All known application errors -- log and return appropriate HTTP status
    logger.warning("Application error", error=str(exc), order_id=order_id)
    return error_response(exc)
# Unknown errors propagate up and trigger a 500 + alert
```

---

## Domain-Specific Exceptions

Each logical layer of your application gets its own exception class. This makes it
possible to handle failures from different subsystems differently.

```python
from __future__ import annotations


class AppError(Exception):
    """Base exception for all application errors."""


class ValidationError(AppError):
    """Input data is malformed or violates business rules."""


class ExtractionError(AppError):
    """Failed to extract or parse data from an external source."""


class StorageError(AppError):
    """Failed to read from or write to a storage backend."""


class ConfigError(AppError):
    """Application configuration is missing or invalid."""


class ServiceError(AppError):
    """An external service call failed."""
```

Each exception communicates where the failure originated. When you see `StorageError` in
a log, you know the problem is in the persistence layer. When you see `ValidationError`,
you know the input was bad. No need to read the stack trace to understand the category.

Put all exceptions in a single `errors.py` module in your domain package:

```
src/orderservice/domain/errors.py
```

Every module in your application imports from this one file. No scattered exception classes.

---

## Hierarchical Exceptions

When a layer has multiple failure modes, create sub-categories:

```python
from __future__ import annotations


class StorageError(AppError):
    """Base for all storage-related failures."""


class ConnectionError(StorageError):
    """Could not connect to the storage backend."""


class QueryError(StorageError):
    """The query was malformed or returned an unexpected result."""


class IntegrityError(StorageError):
    """A uniqueness or constraint violation occurred."""
```

This hierarchy lets callers choose their granularity:

```python
# Catch all storage errors
try:
    await repo.save(order)
except StorageError:
    logger.error("Storage failure", order_id=order.order_id)
    raise

# Or handle specific cases
try:
    await repo.save(order)
except IntegrityError:
    logger.warning("Duplicate order", order_id=order.order_id)
    return await repo.find_by_id(order.order_id)
except ConnectionError:
    logger.error("Database unreachable")
    raise
```

Keep the hierarchy shallow. Two levels (category + specific) is usually enough. Three
levels deep means your abstraction is leaking implementation details.

---

## RetryableError as a Marker

Some errors are transient. A rate limit will lift. A service will come back. A network
blip will resolve. Mark these errors so retry logic can identify them automatically.

```python
from __future__ import annotations


class RetryableError(AppError):
    """Marker base for errors that can be retried with backoff.

    Subclass this for any error where retrying the same operation
    has a reasonable chance of succeeding.
    """


class RateLimitError(RetryableError):
    """The external service is rate-limiting our requests."""


class ServiceUnavailableError(RetryableError):
    """The external service is temporarily down."""


class TimeoutError(RetryableError):
    """The operation timed out but may succeed on retry."""
```

Wire it into tenacity:

```python
from tenacity import retry, retry_if_exception_type, stop_after_attempt, wait_exponential


@retry(
    retry=retry_if_exception_type(RetryableError),
    stop=stop_after_attempt(3),
    wait=wait_exponential(multiplier=1, min=1, max=30),
)
async def fetch_data(client: HTTPClient, url: str) -> dict[str, object]:
    try:
        response = await client.get(url)
        return response.json()
    except httpx.HTTPStatusError as exc:
        if exc.response.status_code == 429:
            raise RateLimitError(f"Rate limited by {url}") from exc
        if exc.response.status_code >= 500:
            raise ServiceUnavailableError(f"Server error from {url}") from exc
        raise ServiceError(f"HTTP {exc.response.status_code} from {url}") from exc
```

The retry decorator only retries `RetryableError` and its subclasses. A `ValidationError`
or `ConfigError` passes straight through -- retrying bad input or missing config is
pointless.

This pattern scales well. When you add a new retryable failure mode, just subclass
`RetryableError`. Every function using `retry_if_exception_type(RetryableError)` picks
it up automatically.

---

## Exception Chaining with from

When you catch one exception and raise another, always use `from` to chain them.
The original exception becomes the `__cause__` of the new one, preserving the full
stack trace.

```python
from __future__ import annotations

import httpx


async def fetch_order(client: httpx.AsyncClient, order_id: str) -> dict[str, object]:
    url = f"https://api.example.com/orders/{order_id}"
    try:
        response = await client.get(url)
        response.raise_for_status()
        return response.json()
    except httpx.HTTPStatusError as exc:
        raise StorageError(
            f"Failed to fetch order {order_id}: HTTP {exc.response.status_code}"
        ) from exc
    except httpx.ConnectError as exc:
        raise ConnectionError(
            f"Cannot reach order service at {url}"
        ) from exc
```

Without `from exc`, the original error is lost:

```
# Bad -- original error is gone
StorageError: Failed to fetch order ord-123: HTTP 500

# Good -- original error is preserved
StorageError: Failed to fetch order ord-123: HTTP 500
  The above exception was the direct cause of the following exception:
httpx.HTTPStatusError: Server error '500 Internal Server Error' for url ...
```

The chained traceback is invaluable for debugging. You see both what your application
reported (`StorageError`) and what actually went wrong (`httpx.HTTPStatusError` with the
full URL and status code).

Rules:

- **Always `from exc`** when wrapping a caught exception in a new one.
- **Never `from None`** unless you deliberately want to suppress the original chain (rare).
- **The wrapped exception should add context**, not just repeat the original message.

---

## Guard Clauses

Guard clauses validate preconditions at the top of a function and fail fast with clear
error messages. The happy path continues below without nesting.

```python
from __future__ import annotations


def process_order(data: dict[str, object]) -> Order:
    if not data:
        raise ValidationError("Order data cannot be empty")

    if "customer_id" not in data:
        raise ValidationError("Missing required field: customer_id")

    if "items" not in data:
        raise ValidationError("Missing required field: items")

    items = data["items"]
    if not isinstance(items, list) or len(items) == 0:
        raise ValidationError("Order must contain at least one item")

    # Happy path -- all preconditions met
    return Order(
        order_id=generate_id(),
        customer_id=str(data["customer_id"]),
        items=tuple(parse_item(item) for item in items),
        status=OrderStatus.PENDING,
    )
```

Compare with the nested alternative:

```python
# Bad -- deeply nested, hard to follow
def process_order(data: dict[str, object]) -> Order:
    if data:
        if "customer_id" in data:
            if "items" in data:
                items = data["items"]
                if isinstance(items, list) and len(items) > 0:
                    return Order(...)
                else:
                    raise ValidationError("Order must contain at least one item")
            else:
                raise ValidationError("Missing required field: items")
        else:
            raise ValidationError("Missing required field: customer_id")
    else:
        raise ValidationError("Order data cannot be empty")
```

The guard clause version reads top to bottom: check, check, check, then do the work.
The nested version buries the happy path inside four levels of indentation.

---

## Never Bare except Exception

Catching `Exception` without re-raising swallows every error silently. Bugs become
invisible. Production breaks in ways you cannot diagnose.

```python
# Bad -- silently swallows everything
try:
    result = await process(data)
except Exception:
    pass
```

This hides:
- Programming errors (TypeError, AttributeError, KeyError)
- Infrastructure failures (ConnectionError, TimeoutError)
- Business logic bugs (wrong calculations, invalid state transitions)

If you need to catch broadly, always log and re-raise:

```python
# Acceptable -- catch, log, re-raise
try:
    result = await process(data)
except Exception:
    logger.exception("Unexpected error in process")
    raise
```

Or catch, log, and raise a domain-specific error:

```python
# Also acceptable -- wrap in a domain error
try:
    result = await external_service.call(payload)
except Exception as exc:
    logger.exception("External service call failed", payload_id=payload.id)
    raise ServiceError(f"Unexpected failure calling external service") from exc
```

The only time bare `except Exception: pass` is justified is in cleanup code where
you genuinely cannot do anything about the error and the original error is more
important:

```python
try:
    await primary_operation()
finally:
    try:
        await cleanup()
    except Exception:
        logger.warning("Cleanup failed, but primary operation result takes priority")
```

Even then, log it. Never silently discard errors.

---

## Mapping Exceptions to HTTP Status Codes

At the API boundary, application exceptions need to become HTTP responses. Use FastAPI's
exception handler system to centralize this mapping.

```python
from __future__ import annotations

from fastapi import FastAPI, Request
from fastapi.responses import JSONResponse


def register_exception_handlers(app: FastAPI) -> None:
    """Register all exception-to-HTTP-status mappings."""

    @app.exception_handler(ValidationError)
    async def handle_validation(request: Request, exc: ValidationError) -> JSONResponse:
        return JSONResponse(
            status_code=422,
            content={"error": "validation_error", "detail": str(exc)},
        )

    @app.exception_handler(RateLimitError)
    async def handle_rate_limit(request: Request, exc: RateLimitError) -> JSONResponse:
        return JSONResponse(
            status_code=429,
            content={"error": "rate_limited", "detail": str(exc)},
            headers={"Retry-After": "30"},
        )

    @app.exception_handler(StorageError)
    async def handle_storage(request: Request, exc: StorageError) -> JSONResponse:
        return JSONResponse(
            status_code=502,
            content={"error": "storage_error", "detail": "A storage operation failed"},
        )

    @app.exception_handler(ConfigError)
    async def handle_config(request: Request, exc: ConfigError) -> JSONResponse:
        return JSONResponse(
            status_code=500,
            content={"error": "configuration_error", "detail": "Service misconfigured"},
        )

    @app.exception_handler(AppError)
    async def handle_app_error(request: Request, exc: AppError) -> JSONResponse:
        return JSONResponse(
            status_code=500,
            content={"error": "internal_error", "detail": "An unexpected error occurred"},
        )
```

Key decisions in this mapping:

| Exception             | HTTP Status | Rationale                                        |
|-----------------------|-------------|--------------------------------------------------|
| `ValidationError`     | 422         | Client sent invalid data                         |
| `RateLimitError`      | 429         | Upstream rate limit, client should back off       |
| `StorageError`        | 502         | Our dependency (database/service) failed          |
| `ConfigError`         | 500         | Our fault -- the service is misconfigured         |
| `AppError` (catch-all)| 500         | Unknown application error, needs investigation    |

Notice that `StorageError` returns a generic message, not `str(exc)`. Internal errors
should not leak implementation details (database names, query text, connection strings)
to the client. Log the full error server-side; return a safe summary to the caller.

Register the handlers at application startup:

```python
def create_app() -> FastAPI:
    app = FastAPI(title="Order Service")
    register_exception_handlers(app)
    app.include_router(order_router)
    return app
```

This centralizes all error-to-HTTP mapping in one place. Individual route handlers never
need to catch `AppError` -- they just let exceptions propagate, and the handler translates
them into the right HTTP response.

---

## Putting It All Together

Here is how the error hierarchy looks for a typical service:

```
AppError
    ValidationError
    ConfigError
    ExtractionError
    ServiceError
    StorageError
        ConnectionError
        QueryError
        IntegrityError
    RetryableError
        RateLimitError
        ServiceUnavailableError
        TimeoutError
```

And here is how a complete request flows through the error handling:

```python
from __future__ import annotations

import structlog

logger = structlog.get_logger()


async def create_order(request: CreateOrderRequest) -> Order:
    """
    Errors propagate naturally:
    - ValidationError -> 422 (guard clauses catch bad input)
    - RateLimitError -> 429 (tenacity exhausts retries, error propagates)
    - StorageError -> 502 (database failure)
    - AppError -> 500 (catch-all for anything unexpected but known)
    - Exception -> 500 (truly unexpected -- FastAPI default handler)
    """
    # Guard clauses -- ValidationError if input is bad
    if not request.items:
        raise ValidationError("Order must contain at least one item")

    # Domain logic -- pure, no exceptions expected
    order = Order(
        order_id=generate_id(),
        customer_id=request.customer_id,
        items=tuple(map(to_order_item, request.items)),
        total_cents=request.total_cents,
        status=OrderStatus.PENDING,
        created_at=datetime.now(),
    )

    # Storage -- may raise StorageError or its subclasses
    await order_repo.save(order)

    # External notification -- may raise RetryableError after retries exhausted
    await notify_warehouse(order)

    logger.info("Order created", order_id=order.order_id, total=order.total_cents)
    return order
```

No `try/except` in the business logic. Exceptions propagate up to the registered handlers,
which translate them into HTTP responses. The function reads like a description of what
it does, not a maze of error handling branches.
