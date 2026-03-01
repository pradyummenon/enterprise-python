# FastAPI Patterns

FastAPI is an async-first web framework built on Starlette and Pydantic. It is
fast, type-safe, and generates OpenAPI docs from your code. But like any
framework, it becomes a mess without structure.

This document covers the patterns that keep FastAPI applications maintainable
at scale: application factories, dependency injection, middleware ordering,
exception handling, and the separation between HTTP concerns and business logic.

---

## Application factory pattern

Never instantiate `FastAPI` at module level and scatter route decorators
across files. Use a factory function that builds and returns the app:

```python
from fastapi import FastAPI
from fastapi.middleware.cors import CORSMiddleware

from app.config import get_config
from app.middleware import CorrelationMiddleware
from app.routers import health_router, items_router
from app.errors import register_exception_handlers


def create_app() -> FastAPI:
    config = get_config()

    app = FastAPI(
        title="My Service API",
        version="1.0.0",
        docs_url="/docs",
    )

    app.add_middleware(
        CORSMiddleware,
        allow_origins=config.cors_origins,
        allow_methods=["*"],
        allow_headers=["*"],
    )
    app.add_middleware(CorrelationMiddleware)

    app.include_router(items_router, prefix="/items", tags=["Items"])
    app.include_router(health_router, prefix="/health", tags=["Health"])

    register_exception_handlers(app)

    return app


app = create_app()
```

Why a factory:

- **Testability.** Each test creates a fresh app instance with test-specific
  configuration. No shared global state between tests.
- **Configuration flexibility.** The factory can accept parameters or read
  from environment variables. Different configs for dev, staging, production.
- **Explicit wiring.** All middleware, routers, and exception handlers are
  registered in one place. You can read the factory and understand the full
  request pipeline.

The last line (`app = create_app()`) is the module-level instance that uvicorn
picks up. This is the only global state in the module.

---

## Middleware ordering

Starlette (and by extension FastAPI) processes middleware in reverse
registration order. The last middleware added is the first to handle the
request. This is counterintuitive but consistent.

Given this registration:

```python
app.add_middleware(CORSMiddleware, ...)
app.add_middleware(CorrelationMiddleware)
```

The request flows like this:

```
Request -> CorrelationMiddleware -> CORSMiddleware -> Route Handler
Route Handler -> CORSMiddleware -> CorrelationMiddleware -> Response
```

`CorrelationMiddleware` was added last, so it runs first. It generates a
correlation ID and binds it to the logging context. Then `CORSMiddleware`
runs and adds CORS headers. Then the route handler processes the request.

On the response path, the order reverses. The route handler's response passes
through `CORSMiddleware` first, then `CorrelationMiddleware`.

If you need middleware A to run before middleware B, add B first, then A.

---

## Correlation ID middleware

Every request gets a unique correlation ID. This ID propagates through logs,
downstream service calls, and error reports. When something goes wrong, you
grep for the correlation ID and see every log line from that request.

```python
from uuid import uuid4

import structlog


class CorrelationMiddleware:
    def __init__(self, app):
        self.app = app

    async def __call__(self, scope, receive, send):
        if scope["type"] == "http":
            structlog.contextvars.clear_contextvars()
            structlog.contextvars.bind_contextvars(
                correlation_id=str(uuid4()),
            )
        await self.app(scope, receive, send)
```

This is an ASGI middleware (raw Starlette style, not the
`BaseHTTPMiddleware` subclass). It clears any stale context variables, binds
a fresh correlation ID, and passes control to the next middleware.

Every `structlog` log call in the request lifecycle automatically includes the
`correlation_id` field. No manual threading of request IDs through function
signatures.

```python
# Anywhere in the request lifecycle:
logger.info("item_created", item_id=item.id)
# Output: {"event": "item_created", "item_id": "abc-123", "correlation_id": "f47ac10b-..."}
```

---

## Router composition

One router per domain. Each router lives in its own module, has its own
dependencies, and knows nothing about other routers.

```python
# routers/items.py
from fastapi import APIRouter, Depends

from app.dependencies import get_pipeline
from app.schemas.requests import CreateItemRequest
from app.schemas.responses import ItemResponse
from app.services.pipeline import Pipeline

router = APIRouter()


@router.post("/", response_model=ItemResponse, status_code=201)
async def create_item(
    request: CreateItemRequest,
    pipeline: Pipeline = Depends(get_pipeline),
) -> ItemResponse:
    result = await pipeline.create(request)
    return ItemResponse.from_domain(result)


@router.get("/{item_id}", response_model=ItemResponse)
async def get_item(
    item_id: str,
    pipeline: Pipeline = Depends(get_pipeline),
) -> ItemResponse:
    result = await pipeline.get(item_id)
    return ItemResponse.from_domain(result)
```

The router handles HTTP concerns: URL paths, status codes, request parsing,
response serialization. Business logic lives in the pipeline. The route
function is a thin adapter between HTTP and the domain layer.

```python
# routers/health.py
from fastapi import APIRouter

router = APIRouter()


@router.get("/")
async def health_check() -> dict[str, str]:
    return {"status": "healthy"}
```

Routers are composed in the application factory:

```python
app.include_router(items_router, prefix="/items", tags=["Items"])
app.include_router(health_router, prefix="/health", tags=["Health"])
```

The `prefix` avoids repeating `/items` in every route definition. The `tags`
group endpoints in the generated OpenAPI documentation.

---

## Dependency injection with `Depends`

FastAPI's `Depends` is its dependency injection mechanism. It resolves
dependencies at request time, creating the object graph your route handler
needs.

```python
# dependencies.py
from functools import lru_cache

from app.config import get_config
from app.services.pipeline import Pipeline
from app.services.store import create_store
from app.services.processor import create_processor


@lru_cache(maxsize=1)
def get_pipeline() -> Pipeline:
    config = get_config()
    store = create_store(config)
    processor = create_processor(config)
    return Pipeline(store=store, processor=processor, timeout=config.timeout)
```

`@lru_cache(maxsize=1)` ensures the pipeline is created once and reused across
requests. This is the singleton pattern without a global variable.

Route handlers declare their dependencies as parameters:

```python
@router.post("/")
async def create_item(
    request: CreateItemRequest,
    pipeline: Pipeline = Depends(get_pipeline),
) -> ItemResponse:
    result = await pipeline.create(request)
    return ItemResponse.from_domain(result)
```

For testing, override the dependency:

```python
from unittest.mock import AsyncMock

def test_create_item(client: TestClient) -> None:
    mock_pipeline = AsyncMock(spec=Pipeline)
    mock_pipeline.create.return_value = Item(id="1", name="Test", created_at=now)

    app.dependency_overrides[get_pipeline] = lambda: mock_pipeline

    response = client.post("/items/", json={"name": "Test", "description": "A test item"})

    assert response.status_code == 201
    app.dependency_overrides.clear()
```

`dependency_overrides` is a dictionary on the app instance. It replaces the
real dependency function with a test double. Clean up with `.clear()` after
each test, or use a fixture.

---

## Exception handler registration

Centralize exception handling in a single function. Each exception type maps
to an HTTP status code and response format.

```python
from fastapi import FastAPI
from fastapi.responses import JSONResponse

from app.errors import AppError, PipelineTimeoutError, ValidationError


def register_exception_handlers(app: FastAPI) -> None:

    @app.exception_handler(ValidationError)
    async def handle_validation(request, exc):
        return JSONResponse(
            status_code=422,
            content={"detail": str(exc), "error_type": "validation_error"},
        )

    @app.exception_handler(PipelineTimeoutError)
    async def handle_timeout(request, exc):
        return JSONResponse(
            status_code=504,
            content={"detail": "Request timed out", "error_type": "timeout"},
        )

    @app.exception_handler(AppError)
    async def handle_app_error(request, exc):
        return JSONResponse(
            status_code=500,
            content={"detail": str(exc), "error_type": "internal_error"},
        )
```

Order matters. FastAPI checks handlers from most specific to least specific
based on the exception class hierarchy. `ValidationError` (a subclass of
`AppError`) is checked before `AppError`.

The route handler does not catch exceptions. It raises them, and the exception
handler translates them to HTTP responses. This keeps route handlers clean and
gives you a single place to change error response format.

Every response includes an `error_type` field. This lets API consumers
programmatically distinguish between error categories without parsing the
detail message.

---

## Pipeline orchestration

Complex endpoints should not contain business logic directly. They delegate
to a pipeline that orchestrates the workflow.

```python
import asyncio

from app.errors import PipelineTimeoutError


class Pipeline:
    def __init__(
        self,
        store: DataStore,
        processor: DataProcessor,
        timeout: float = 10.0,
    ) -> None:
        self._store = store
        self._processor = processor
        self._timeout = timeout

    async def execute(self, request: ProcessRequest) -> ProcessResponse:
        try:
            return await asyncio.wait_for(
                self._run(request),
                timeout=self._timeout,
            )
        except asyncio.TimeoutError:
            raise PipelineTimeoutError(self._timeout)

    async def _run(self, request: ProcessRequest) -> ProcessResponse:
        data = await self._store.fetch(request.id)
        processed = await self._processor.process(data)
        return ProcessResponse(result=processed)
```

The pipeline is a plain Python class. It has no knowledge of HTTP, FastAPI,
or request/response objects. It takes domain objects in and returns domain
objects out. This makes it testable without an HTTP client:

```python
async def test_pipeline_returns_processed_result() -> None:
    mock_store = AsyncMock(spec=DataStore)
    mock_store.fetch.return_value = RawData(content="test")

    mock_processor = AsyncMock(spec=DataProcessor)
    mock_processor.process.return_value = ProcessedData(summary="result")

    pipeline = Pipeline(store=mock_store, processor=mock_processor)

    result = await pipeline.execute(ProcessRequest(id="item-1"))

    assert result.result.summary == "result"
```

The timeout is configurable and wraps the entire pipeline execution. If the
store is slow, the processor is slow, or the combination exceeds the timeout,
the pipeline raises `PipelineTimeoutError` -- which the exception handler
translates to a 504 response.

---

## Request/response schema separation

Separate your input schemas (what the client sends) from your output schemas
(what the client receives). They evolve at different rates and serve different
purposes.

```python
# schemas/requests.py
from pydantic import BaseModel


class CreateItemRequest(BaseModel):
    name: str
    description: str
    tags: list[str] = []


class UpdateItemRequest(BaseModel):
    name: str | None = None
    description: str | None = None
    tags: list[str] | None = None
```

```python
# schemas/responses.py
from datetime import datetime

from pydantic import BaseModel

from app.domain.models import Item


class ItemResponse(BaseModel):
    item_id: str
    name: str
    created_at: datetime

    @classmethod
    def from_domain(cls, item: Item) -> "ItemResponse":
        return cls(
            item_id=item.id,
            name=item.name,
            created_at=item.created_at,
        )


class ItemListResponse(BaseModel):
    items: list[ItemResponse]
    total: int
    cursor: str | None = None
```

The `from_domain` classmethod is the translation layer between your internal
domain model and the API contract. The domain model might have fields that
should never be exposed (internal IDs, audit metadata). The response schema
is the public contract.

Why separate files:

- **Requests** define what you accept. Validation rules, required fields,
  defaults.
- **Responses** define what you return. Computed fields, formatted dates,
  nested objects.
- **Domain models** are internal. They can change without breaking the API
  as long as the `from_domain` translation is updated.

---

## Testing FastAPI apps

Use `TestClient` for synchronous tests. It runs the ASGI app in a thread
and provides a `requests`-like interface.

```python
import pytest
from fastapi.testclient import TestClient

from app.main import create_app


@pytest.fixture
def client() -> TestClient:
    app = create_app()
    return TestClient(app)


def test_health_check(client: TestClient) -> None:
    response = client.get("/health/")
    assert response.status_code == 200
    assert response.json() == {"status": "healthy"}
```

The factory pattern pays off here. Each test gets a fresh app instance. No
shared state, no order-dependent failures.

For testing with dependency overrides:

```python
from unittest.mock import AsyncMock

from app.dependencies import get_pipeline
from app.domain.models import Item


@pytest.fixture
def client_with_mock_pipeline() -> TestClient:
    app = create_app()

    mock_pipeline = AsyncMock(spec=Pipeline)
    mock_pipeline.get.return_value = Item(
        id="item-1",
        name="Test Item",
        created_at=datetime(2025, 1, 1),
    )

    app.dependency_overrides[get_pipeline] = lambda: mock_pipeline

    return TestClient(app)


def test_get_item_returns_item(client_with_mock_pipeline: TestClient) -> None:
    response = client_with_mock_pipeline.get("/items/item-1")

    assert response.status_code == 200
    body = response.json()
    assert body["item_id"] == "item-1"
    assert body["name"] == "Test Item"
```

For testing error responses:

```python
def test_returns_504_on_pipeline_timeout(client: TestClient) -> None:
    app = create_app()

    mock_pipeline = AsyncMock(spec=Pipeline)
    mock_pipeline.execute.side_effect = PipelineTimeoutError(10.0)

    app.dependency_overrides[get_pipeline] = lambda: mock_pipeline
    test_client = TestClient(app)

    response = test_client.post(
        "/items/",
        json={"name": "Test", "description": "Timeout test"},
    )

    assert response.status_code == 504
    assert response.json()["error_type"] == "timeout"
```

The test verifies the full path: the route handler calls the pipeline, the
pipeline raises `PipelineTimeoutError`, the exception handler catches it and
returns a 504 response with the correct body. No mocking of HTTP internals.
No testing implementation details. Just input, output, and behavior.
