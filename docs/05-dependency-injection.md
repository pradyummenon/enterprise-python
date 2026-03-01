# Dependency Injection

Dependency injection is the practice of passing collaborators into an object
rather than letting the object create them. In Python, `Protocol` from the
`typing` module gives us a way to define the *shape* of a dependency without
forcing inheritance. This chapter covers how to define protocols, wire them
together, and reap the testing benefits.

---

## Why Protocol over ABC

Python's `ABC` requires inheritance. Every concrete class must explicitly
subclass the abstract base, which creates coupling between the domain
definition and every implementation.

`Protocol` uses *structural subtyping* -- the static-typing equivalent of duck
typing. If an object has the right methods with the right signatures, it
satisfies the protocol. No inheritance needed.

Side-by-side comparison:

```python
from abc import ABC, abstractmethod
from typing import Protocol

from domain.models import Entity


# --- ABC approach: requires inheritance ---

class AbstractRepository(ABC):
    @abstractmethod
    async def save(self, entity: Entity) -> None: ...

class SqlRepository(AbstractRepository):  # must inherit
    async def save(self, entity: Entity) -> None:
        # write to SQL database
        ...


# --- Protocol approach: structural subtyping ---

class Repository(Protocol):
    async def save(self, entity: Entity) -> None: ...

class SqlRepository:  # no inheritance needed, just match the shape
    async def save(self, entity: Entity) -> None:
        # write to SQL database
        ...
```

The protocol version has two advantages:

1. **No import coupling.** `SqlRepository` does not need to import
   `Repository`. The infrastructure layer never reaches into the domain layer
   to grab a base class.
2. **Third-party compatibility.** If a library already exposes a class with a
   matching `save` method, it satisfies the protocol with zero glue code.

Use `ABC` only when you need shared implementation (template method pattern).
For contracts, prefer `Protocol`.

---

## Defining Protocols in the Domain Layer

Protocols belong in the domain layer because they describe *what the domain
needs*, not *how infrastructure provides it*. Each protocol is a port in
hexagonal architecture terms.

```python
# domain/services.py
from typing import Protocol

from domain.models import TextChunk, ExtractionResult, Entity


class EntityExtractor(Protocol):
    """Extracts structured entities from raw text."""

    async def extract(self, chunk: TextChunk) -> ExtractionResult: ...


class EmbeddingGenerator(Protocol):
    """Generates vector embeddings for text inputs."""

    async def embed(self, texts: list[str]) -> list[tuple[float, ...]]: ...

    @property
    def dimensions(self) -> int: ...


class DataStore(Protocol):
    """Persistent storage for domain entities."""

    async def save_batch(self, items: list[Entity]) -> int: ...
    async def search(self, query: str, limit: int) -> list[Entity]: ...
    async def close(self) -> None: ...
    async def __aenter__(self) -> "DataStore": ...
    async def __aexit__(self, *args: object) -> None: ...
```

Key points:

- Protocols can include `@property` declarations. The concrete class must
  expose a matching property (or attribute).
- Protocols can include async context manager dunder methods. This lets the
  application layer use `async with store:` without knowing the concrete type.
- Every protocol method has a return type annotation. This is not optional --
  it is what makes static type checkers useful.

---

## `@runtime_checkable`

By default, `isinstance(obj, SomeProtocol)` raises a `TypeError`. If you need
runtime checks -- for example, in a plugin system or registry -- decorate the
protocol with `@runtime_checkable`:

```python
from typing import Protocol, runtime_checkable


@runtime_checkable
class Notifier(Protocol):
    def notify(self, message: str) -> None: ...


def register(service: object) -> None:
    if isinstance(service, Notifier):
        service.notify("Service registered")
```

Caveats:

- `@runtime_checkable` only checks method *existence*, not signatures. A class
  with `def notify(self)` (missing the `message` parameter) passes
  `isinstance` but fails at call time.
- Use it sparingly. Static type checking catches most mismatches at
  development time. Reserve runtime checks for dynamic plugin loading or
  service discovery.

---

## Factory Functions

Factory functions are the simplest form of dependency injection in Python.
They read configuration, pick the right concrete class, and return an instance
typed as the protocol.

```python
# application/factories.py
from domain.services import EntityExtractor
from infrastructure.openai_extractor import OpenAIExtractor
from infrastructure.local_extractor import LocalExtractor
from application.config import AppConfig, ConfigError


def create_extractor(config: AppConfig) -> EntityExtractor:
    if config.provider == "openai":
        return OpenAIExtractor(api_key=config.openai_api_key)
    if config.provider == "local":
        return LocalExtractor(model_path=config.model_path)
    raise ConfigError(f"Unknown provider: {config.provider}")
```

The return type is `EntityExtractor` (the protocol), not `OpenAIExtractor` or
`LocalExtractor`. This means:

- Callers depend on the protocol, not the concrete class.
- Swapping implementations is a one-line config change.
- The type checker enforces that every returned object satisfies the protocol.

Factory functions live in the application layer because they need to import
both domain protocols and infrastructure adapters.

---

## `lru_cache(maxsize=1)` for Singleton DI

In frameworks like FastAPI, you often need a single instance of a service
shared across request handlers. `lru_cache(maxsize=1)` gives you a
thread-safe, lazy singleton without a framework-specific container.

```python
from functools import lru_cache

from application.config import load_config
from application.factories import create_store, create_extractor
from application.pipeline import Pipeline


@lru_cache(maxsize=1)
def get_config() -> AppConfig:
    return load_config(Path("config.toml"))


@lru_cache(maxsize=1)
def get_pipeline() -> Pipeline:
    config = get_config()
    store = create_store(config)
    extractor = create_extractor(config)
    return Pipeline(store=store, extractor=extractor)
```

FastAPI dependency injection integrates naturally:

```python
from fastapi import Depends

@app.post("/ingest")
async def ingest(
    payload: IngestRequest,
    pipeline: Pipeline = Depends(get_pipeline),
) -> IngestResponse:
    result = await pipeline.run(payload.document)
    return IngestResponse(entity_count=result.entity_count)
```

The first call creates the pipeline. Every subsequent call returns the cached
instance. No global mutable state, no framework lock-in.

---

## Constructor Injection

Every dependency is passed through `__init__`. No hidden `import` inside
methods, no module-level singletons, no service locator pattern.

```python
class Pipeline:
    def __init__(
        self,
        store: DataStore,
        extractor: EntityExtractor,
        embedder: EmbeddingGenerator | None = None,
        timeout: float = 10.0,
    ) -> None:
        self._store = store
        self._extractor = extractor
        self._embedder = embedder
        self._timeout = timeout

    async def run(self, document: Document) -> PipelineResult:
        entities = await self._extractor.extract(document.content)
        if self._embedder is not None:
            embeddings = await self._embedder.embed(
                [e.text for e in entities]
            )
        count = await self._store.save_batch(entities)
        return PipelineResult(saved=count)
```

Rules for constructor injection:

1. **Required dependencies are positional or keyword-only.** Do not give them
   defaults.
2. **Optional dependencies default to `None`.** Check before use.
3. **Configuration scalars (timeouts, retries) are separate from
   collaborators.** They come last.
4. **Store dependencies as private attributes.** Prefix with `_` to signal
   they are internal.

---

## The Import Direction Rule

The single most important rule in a well-structured Python project: **domain
never imports infrastructure.**

```
Allowed import directions:

  cli.py / api/
      |
      v
  application/
      |
      v
  domain/

  infrastructure/
      |
      v
  domain/
```

Spelled out:

| Layer            | Can import from                    | Cannot import from       |
|------------------|------------------------------------|--------------------------|
| `domain/`        | standard library only              | application, infrastructure, api |
| `application/`   | `domain/`                          | infrastructure, api      |
| `infrastructure/`| `domain/`, third-party libraries   | application, api         |
| `cli.py` / `api/`| `application/`, `infrastructure/`  | (wiring only)            |

The entry point (`cli.py` or the FastAPI app) is the only place where
infrastructure and application meet. It creates concrete adapters, injects
them into use cases, and starts the program. This is the *composition root*.

A quick way to enforce this: run `import-linter` in CI:

```ini
# .importlinter
[importlinter]
root_package = myapp

[importlinter:contract:domain-independence]
name = Domain has no infrastructure imports
type = forbidden
source_modules =
    myapp.domain
forbidden_modules =
    myapp.infrastructure
    myapp.application
```

---

## Testing Benefit

When every dependency is a protocol injected through the constructor, testing
becomes straightforward. Replace real implementations with `AsyncMock` or
hand-rolled fakes.

```python
import pytest
from unittest.mock import AsyncMock

from domain.models import Entity
from domain.services import DataStore
from application.pipeline import Pipeline


def sample_entity() -> Entity:
    return Entity(entity_id="e-1", name="sample", category="test")


@pytest.fixture
def mock_store() -> AsyncMock:
    store = AsyncMock(spec=DataStore)
    store.save_batch.return_value = 5
    store.search.return_value = [sample_entity()]
    return store


@pytest.fixture
def mock_extractor() -> AsyncMock:
    extractor = AsyncMock()
    extractor.extract.return_value = [sample_entity()]
    return extractor


@pytest.fixture
def pipeline(mock_store: AsyncMock, mock_extractor: AsyncMock) -> Pipeline:
    return Pipeline(store=mock_store, extractor=mock_extractor)


async def test_pipeline_saves_extracted_entities(
    pipeline: Pipeline,
    mock_store: AsyncMock,
) -> None:
    result = await pipeline.run(Document(doc_id="d-1", title="t", content="c"))

    assert result.saved == 5
    mock_store.save_batch.assert_called_once()
```

No database. No network. No API keys. The test runs in microseconds and
verifies behavior, not wiring.

For more complex scenarios, write a fake instead of a mock:

```python
class InMemoryStore:
    def __init__(self) -> None:
        self._items: list[Entity] = []

    async def save_batch(self, items: list[Entity]) -> int:
        self._items.extend(items)
        return len(items)

    async def search(self, query: str, limit: int) -> list[Entity]:
        return [e for e in self._items if query in e.name][:limit]
```

`InMemoryStore` satisfies the `DataStore` protocol without inheriting from
anything. The type checker confirms this statically. No registration, no
container configuration -- just matching method signatures.
