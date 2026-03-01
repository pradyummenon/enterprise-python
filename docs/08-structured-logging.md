# Structured Logging

Structured logging replaces free-form text messages with key-value events that
machines can parse, filter, and aggregate. This chapter covers how to set up
`structlog` in a Python application, choose the right log levels, attach
correlation IDs, and establish naming conventions.

---

## Why Structured Logging

Traditional logging produces strings. Structured logging produces events with
typed fields.

```python
# Unstructured -- a string that requires regex to parse
print(f"Processing order {order_id} for customer {customer_id}")

# Structured -- a key-value event that tools can filter and aggregate
logger.info("order.processing", order_id=order_id, customer_id=customer_id)
```

The structured version:

- **Is machine-parseable.** Log aggregators (Datadog, Loki, CloudWatch) can
  index `order_id` and `customer_id` as searchable fields without custom
  parsing rules.
- **Is grep-able.** `grep "order.processing" | jq .order_id` works
  immediately.
- **Supports correlation.** Attach a `correlation_id` once and every log line
  in that request carries it, making distributed tracing possible.
- **Separates event identity from event data.** The event name
  `order.processing` is stable across releases. The data fields can evolve
  without breaking dashboards.

---

## structlog Setup

`structlog` uses a processor pipeline. Each processor transforms the event
dictionary before the final renderer serializes it.

```python
# infrastructure/logging_setup.py
import structlog


def configure_logging(json_output: bool = False) -> None:
    """Configure structlog for the application.

    Args:
        json_output: True for production (JSON lines), False for development
                     (colored console output).
    """
    shared_processors: list[structlog.types.Processor] = [
        structlog.contextvars.merge_contextvars,
        structlog.stdlib.add_log_level,
        structlog.processors.TimeStamper(fmt="iso"),
        structlog.processors.StackInfoRenderer(),
    ]

    if json_output:
        processors = [
            *shared_processors,
            structlog.processors.JSONRenderer(),
        ]
    else:
        processors = [
            *shared_processors,
            structlog.dev.ConsoleRenderer(),
        ]

    level = structlog.stdlib.NAME_TO_LEVEL["info" if json_output else "debug"]

    structlog.configure(
        processors=processors,
        wrapper_class=structlog.make_filtering_bound_logger(level),
        context_class=dict,
        logger_factory=structlog.PrintLoggerFactory(),
        cache_logger_on_first_use=True,
    )
```

What each processor does:

| Processor                    | Purpose                                           |
|------------------------------|---------------------------------------------------|
| `merge_contextvars`          | Pulls in context-local variables (correlation IDs) |
| `add_log_level`              | Adds `"level": "info"` to every event             |
| `TimeStamper(fmt="iso")`     | Adds ISO 8601 timestamp                           |
| `StackInfoRenderer`          | Renders stack traces when `stack_info=True`        |
| `JSONRenderer`               | Serializes event dict to a JSON string (prod)     |
| `ConsoleRenderer`            | Colorized human-readable output (dev)             |

Call `configure_logging()` once at application startup, before any logger is
used:

```python
# cli.py
from infrastructure.logging_setup import configure_logging

def main() -> None:
    config = load_config(Path("config.toml"))
    configure_logging(json_output=config.log_level != "DEBUG")
    # ... rest of startup
```

---

## Getting a Logger

```python
import structlog

logger = structlog.get_logger(__name__)
```

Use `__name__` so the module path appears in log output. This makes it
trivial to trace which file produced a given log line.

```python
# In application/use_cases.py
logger = structlog.get_logger(__name__)

class IngestUseCase:
    async def execute(self, doc: Document) -> IngestResult:
        logger.info("ingest.started", doc_id=doc.doc_id)
        # ...
        logger.info("ingest.completed", doc_id=doc.doc_id, entity_count=count)
```

---

## Dev vs Production Output

The same log call produces different output depending on the renderer.

Log call:

```python
logger.info("pipeline.completed", doc_id="d-42", latency_ms=142, entities=7)
```

**Development** (`ConsoleRenderer`):

```
2025-03-15T10:23:45Z [info     ] pipeline.completed    doc_id=d-42 entities=7 latency_ms=142
```

Colored, aligned, human-readable. Timestamps, level, event name, and fields
are visually distinct.

**Production** (`JSONRenderer`):

```json
{"event": "pipeline.completed", "level": "info", "timestamp": "2025-03-15T10:23:45.123456Z", "doc_id": "d-42", "latency_ms": 142, "entities": 7}
```

One JSON object per line. Every field is a key in the JSON object, ready for
ingestion by any log aggregator.

---

## Log Levels Used Correctly

Each level has a specific purpose. Misusing levels makes dashboards noisy
and alerts meaningless.

### DEBUG

Internal state useful during development. Loop iterations, variable dumps,
cache hit/miss details.

```python
logger.debug("cache.lookup", key=cache_key, hit=True)
logger.debug("batch.item_processed", index=i, total=len(items))
```

Filtered out in production by setting the minimum level to INFO.

### INFO

Business events that operators want to see in production. The normal flow of
the application.

```python
logger.info("order.created", order_id=order_id, item_count=3)
logger.info("sync.completed", source="inventory", records_synced=1042)
logger.info("user.registered", user_id=user_id, plan="enterprise")
```

### WARNING

Recoverable issues that deserve attention but do not require immediate action.

```python
logger.warning("retry.triggered", attempt=2, max_attempts=5, service="payments")
logger.warning("cache.miss", key=cache_key, fallback="database")
logger.warning("rate_limit.approaching", current=980, limit=1000, window="1m")
```

### ERROR

Failures that require human attention. Something is broken and the system
cannot self-heal.

```python
logger.error("payment.failed", order_id=order_id, error=str(exc))
logger.error("database.connection_lost", host=db_host, retry_in_seconds=30)
logger.error("data.corruption_detected", table="orders", row_id=row_id)
```

A good rule of thumb: if an ERROR log fires, someone should look at it within
the hour. If nobody would, it is a WARNING.

---

## Correlation IDs

In a web service, every request should carry a unique correlation ID that
appears in every log line produced during that request. This makes it possible
to trace a single request across multiple log lines, services, and async
tasks.

```python
# api/middleware.py
import structlog
from uuid import uuid4
from starlette.middleware.base import BaseHTTPMiddleware
from starlette.requests import Request
from starlette.responses import Response


class CorrelationMiddleware(BaseHTTPMiddleware):
    async def dispatch(self, request: Request, call_next) -> Response:
        # Clear any leftover context from previous requests
        structlog.contextvars.clear_contextvars()

        # Use incoming header or generate a new ID
        correlation_id = request.headers.get(
            "X-Correlation-ID",
            str(uuid4()),
        )
        structlog.contextvars.bind_contextvars(
            correlation_id=correlation_id,
        )

        response = await call_next(request)
        response.headers["X-Correlation-ID"] = correlation_id
        return response
```

After this middleware runs, every `logger.info(...)` call in the request
handler, use case, and adapter automatically includes `correlation_id` in the
output -- without passing it as a parameter.

```json
{"event": "ingest.started", "correlation_id": "a1b2c3d4-...", "doc_id": "d-42", ...}
{"event": "database.query", "correlation_id": "a1b2c3d4-...", "table": "documents", ...}
{"event": "ingest.completed", "correlation_id": "a1b2c3d4-...", "entity_count": 7, ...}
```

For CLI tools that do not use HTTP middleware, bind the correlation ID at the
start of each job:

```python
import structlog
from uuid import uuid4


def run_job(job_id: str) -> None:
    structlog.contextvars.clear_contextvars()
    structlog.contextvars.bind_contextvars(
        correlation_id=str(uuid4()),
        job_id=job_id,
    )
    logger.info("job.started")
    # ... all subsequent log calls include correlation_id and job_id
    logger.info("job.completed")
```

---

## Event Naming Convention

Use a two-part `module.action` format for event names. This makes filtering
and dashboarding consistent.

```python
# Good -- consistent, filterable
logger.info("pipeline.started", doc_id=doc_id)
logger.info("pipeline.completed", doc_id=doc_id, latency_ms=142)
logger.warning("circuit_breaker.opened", circuit="payment_service")
logger.warning("config.insecure_permissions", path="/etc/app/config.toml")
logger.error("database.connection_failed", host="db.internal", port=5432)
```

```python
# Bad -- inconsistent, hard to filter
logger.info("Started processing the pipeline")
logger.info("Done!")
logger.warning("WARNING: circuit breaker opened for payments")
```

Rules:

1. **Lowercase with underscores.** `circuit_breaker.opened`, not
   `CircuitBreaker.Opened`.
2. **Two parts: noun.verb (past tense or state).** `pipeline.started`,
   `cache.expired`, `order.created`.
3. **No dynamic data in the event name.** Put IDs and values in keyword
   arguments, not in the event string.
4. **Keep event names stable.** They are the primary key for dashboards and
   alerts. Renaming an event name breaks monitoring.

---

## What to Log vs What Not to Log

### Always log

- **Correlation IDs.** Every request, job, or task gets one.
- **Latency.** How long did the operation take in milliseconds.
- **Counts.** How many records processed, entities extracted, retries
  attempted.
- **Business events.** Order created, user registered, sync completed.
- **Error context.** The exception type, relevant IDs, what was being
  attempted.
- **Configuration at startup.** Log the effective config (with secrets
  redacted) so operators can verify what is running.

```python
logger.info(
    "pipeline.completed",
    doc_id=doc_id,
    entity_count=result.entity_count,
    latency_ms=round(elapsed * 1000),
)
```

### Never log

- **Passwords.** Not even hashed ones.
- **API keys and tokens.** Not even partially masked ones like `sk-...abc`.
- **Personally identifiable information (PII).** Email addresses, phone
  numbers, physical addresses. If you must reference a user, use an opaque
  user ID.
- **Request/response bodies containing sensitive data.** Log a summary (status
  code, content length) instead.
- **Full SQL queries with parameter values.** Log the query template and
  parameter count, not the values.

```python
# Good -- logs structure, not content
logger.info(
    "database.query_executed",
    query_template="SELECT ... FROM users WHERE id = $1",
    param_count=1,
    latency_ms=12,
)

# Bad -- leaks PII
logger.info(
    "database.query_executed",
    query="SELECT * FROM users WHERE email = 'alice@example.com'",
)
```

A practical approach for startup config logging:

```python
def log_config(config: AppConfig) -> None:
    """Log effective configuration with secrets redacted."""
    logger.info(
        "config.loaded",
        database_uri=config.database.uri,
        database_user=config.database.username,
        # password deliberately omitted
        provider=config.provider,
        log_level=config.log_level,
        api_key_set=bool(config.api_key),  # boolean, not the actual key
    )
```

This gives operators enough information to diagnose misconfiguration without
exposing secrets in the log stream.
