# Hexagonal Architecture

Hexagonal architecture (also called ports and adapters) organizes code so the
domain logic sits at the center with no knowledge of databases, APIs, or
frameworks. External systems connect through ports (protocols) and adapters
(concrete implementations). This chapter shows how to structure a Python
project using this pattern.

---

## The Hexagonal Model

```
                    +--------------------------+
                    |       Entry Points       |
                    |   (CLI, API, Workers)    |
                    +----------||--------------+
                               ||
                    +----------||--------------+
                    |     Application Layer    |
                    |      (Use Cases)         |
                    +----------||--------------+
                               ||
          +--------------------||-------------------+
          |                                         |
          |              Domain Layer               |
          |     (Models, Errors, Protocols/Ports)   |
          |                                         |
          +----||---------------------||-----------+
               ||                     ||
    +----------||---------+  +--------||-----------+
    |  Infrastructure     |  |  Infrastructure     |
    |  Adapter: Database  |  |  Adapter: API Client |
    +---------------------+  +---------------------+
```

The domain defines *ports* -- protocol classes that describe what capabilities
it needs. Infrastructure provides *adapters* -- concrete classes that satisfy
those ports. The application layer orchestrates domain logic through the
ports, never touching adapters directly.

---

## The Four Layers

### Domain (`domain/`)

Models, errors, and service protocols. This layer has zero external
dependencies. It imports only the Python standard library.

```python
# domain/models.py
from dataclasses import dataclass


@dataclass(frozen=True)
class Document:
    doc_id: str
    title: str
    content: str


@dataclass(frozen=True)
class IngestResult:
    doc_id: str
    entity_count: int
```

```python
# domain/errors.py
class AppError(Exception):
    """Base error for all application-specific exceptions."""


class StorageError(AppError):
    """Raised when a storage operation fails."""


class ExtractionError(AppError):
    """Raised when entity extraction fails."""


class ConfigError(AppError):
    """Raised when configuration is invalid or missing."""
```

```python
# domain/services.py
from typing import Protocol

from domain.models import Document, Entity, ExtractionResult


class DocumentStore(Protocol):
    async def save(self, doc: Document) -> None: ...
    async def find(self, doc_id: str) -> Document | None: ...
    async def find_batch(self, doc_ids: list[str]) -> list[Document]: ...


class EntityExtractor(Protocol):
    async def extract(self, content: str) -> ExtractionResult: ...
```

The protocols are the *ports*. They declare what the domain needs without
saying how.

### Application (`application/`)

Use cases that orchestrate domain logic through protocols. This layer depends
only on `domain/`.

```python
# application/use_cases.py
import structlog

from domain.models import Document, IngestResult
from domain.services import DocumentStore, EntityExtractor

logger = structlog.get_logger(__name__)


class IngestUseCase:
    def __init__(
        self,
        store: DocumentStore,
        extractor: EntityExtractor,
    ) -> None:
        self._store = store
        self._extractor = extractor

    async def execute(self, doc: Document) -> IngestResult:
        logger.info(
            "ingest.started",
            doc_id=doc.doc_id,
            title=doc.title,
        )
        result = await self._extractor.extract(doc.content)
        await self._store.save(doc)
        logger.info(
            "ingest.completed",
            doc_id=doc.doc_id,
            entity_count=len(result.entities),
        )
        return IngestResult(
            doc_id=doc.doc_id,
            entity_count=len(result.entities),
        )
```

Notice that `IngestUseCase` never imports a database driver or an HTTP client.
It works entirely through the protocols defined in the domain layer.

### Infrastructure (`infrastructure/`)

Concrete adapters that implement the domain ports. This layer depends on
`domain/` and on third-party libraries (database drivers, HTTP clients, SDK
packages).

```python
# infrastructure/database.py
import asyncpg
import structlog

from domain.models import Document
from domain.errors import StorageError

logger = structlog.get_logger(__name__)


class PostgresDocumentStore:
    def __init__(self, connection_string: str) -> None:
        self._conn_str = connection_string
        self._pool: asyncpg.Pool | None = None

    async def _get_pool(self) -> asyncpg.Pool:
        if self._pool is None:
            self._pool = await asyncpg.create_pool(self._conn_str)
        return self._pool

    async def save(self, doc: Document) -> None:
        pool = await self._get_pool()
        try:
            await pool.execute(
                "INSERT INTO documents (doc_id, title, content) VALUES ($1, $2, $3)",
                doc.doc_id,
                doc.title,
                doc.content,
            )
        except asyncpg.PostgresError as exc:
            raise StorageError(f"Failed to save document {doc.doc_id}") from exc

    async def find(self, doc_id: str) -> Document | None:
        pool = await self._get_pool()
        row = await pool.fetchrow(
            "SELECT doc_id, title, content FROM documents WHERE doc_id = $1",
            doc_id,
        )
        if row is None:
            return None
        return Document(
            doc_id=row["doc_id"],
            title=row["title"],
            content=row["content"],
        )

    async def find_batch(self, doc_ids: list[str]) -> list[Document]:
        pool = await self._get_pool()
        rows = await pool.fetch(
            "SELECT doc_id, title, content FROM documents WHERE doc_id = ANY($1)",
            doc_ids,
        )
        return [
            Document(doc_id=r["doc_id"], title=r["title"], content=r["content"])
            for r in rows
        ]
```

`PostgresDocumentStore` never inherits from `DocumentStore`. It satisfies the
protocol through structural subtyping -- it has `save`, `find`, and
`find_batch` methods with matching signatures. The type checker confirms
compatibility without runtime registration.

```python
# infrastructure/api_client.py
import httpx
import structlog

from domain.models import ExtractionResult, Entity
from domain.errors import ExtractionError

logger = structlog.get_logger(__name__)


class RemoteExtractor:
    def __init__(self, base_url: str, api_key: str) -> None:
        self._base_url = base_url
        self._api_key = api_key

    async def extract(self, content: str) -> ExtractionResult:
        async with httpx.AsyncClient() as client:
            try:
                response = await client.post(
                    f"{self._base_url}/extract",
                    json={"content": content},
                    headers={"Authorization": f"Bearer {self._api_key}"},
                    timeout=30.0,
                )
                response.raise_for_status()
            except httpx.HTTPError as exc:
                raise ExtractionError("Remote extraction failed") from exc

        data = response.json()
        entities = [
            Entity(entity_id=e["id"], name=e["name"], category=e["category"])
            for e in data["entities"]
        ]
        return ExtractionResult(entities=entities)
```

### Interface (CLI / API)

The entry point is the *composition root*. It is the only place where
infrastructure and application layers meet. It creates concrete adapters,
injects them into use cases, and starts the program.

```python
# cli.py
import asyncio
from pathlib import Path

from application.config import load_config
from application.use_cases import IngestUseCase
from infrastructure.database import PostgresDocumentStore
from infrastructure.api_client import RemoteExtractor
from domain.models import Document


async def main() -> None:
    config = load_config(Path("config.toml"))

    # Wire adapters to use cases
    store = PostgresDocumentStore(connection_string=config.database.uri)
    extractor = RemoteExtractor(
        base_url=config.extractor.base_url,
        api_key=config.extractor.api_key,
    )
    use_case = IngestUseCase(store=store, extractor=extractor)

    # Execute
    doc = Document(doc_id="d-1", title="Sample", content="Some text to process.")
    result = await use_case.execute(doc)
    print(f"Ingested {result.entity_count} entities for {result.doc_id}")


if __name__ == "__main__":
    asyncio.run(main())
```

---

## Import Rules

The dependency arrows must always point inward, toward the domain.

```
domain/          -> (nothing external)
application/     -> domain/
infrastructure/  -> domain/ + third-party libraries
cli.py / api/    -> application/ + infrastructure/ (wiring only)
```

Expanded:

| Source layer        | Allowed imports                       | Forbidden imports           |
|---------------------|---------------------------------------|-----------------------------|
| `domain/`           | standard library                      | application, infrastructure |
| `application/`      | `domain/`                             | infrastructure              |
| `infrastructure/`   | `domain/`, third-party packages       | application                 |
| `cli.py` / `api/`   | `application/`, `infrastructure/`     | direct domain manipulation  |

The entry point can import from both application and infrastructure, but only
to *wire things together*. It should not contain business logic.

Enforce this in CI with `import-linter`:

```ini
# .importlinter
[importlinter]
root_package = myapp

[importlinter:contract:1]
name = Domain is independent
type = forbidden
source_modules = myapp.domain
forbidden_modules = myapp.application
    myapp.infrastructure

[importlinter:contract:2]
name = Application does not import infrastructure
type = forbidden
source_modules = myapp.application
forbidden_modules = myapp.infrastructure
```

---

## The Project Directory Tree

```
src/myapp/
    __init__.py
    domain/
        __init__.py
        models.py          # Dataclasses, value objects
        errors.py          # Exception hierarchy
        services.py        # Protocol definitions (ports)
    application/
        __init__.py
        use_cases.py       # Business logic orchestration
        factories.py       # Dependency creation
        config.py          # Configuration loading
    infrastructure/
        __init__.py
        database.py        # Database adapter
        api_client.py      # External API adapter
        search_engine.py   # Search backend adapter
        logging_setup.py   # structlog configuration
    api/
        __init__.py
        routes.py          # FastAPI route handlers
        middleware.py       # Request/response middleware
        dependencies.py    # FastAPI Depends() wiring
    cli.py                 # CLI entry point
```

Each directory is a Python package with an `__init__.py`. The `__init__.py`
files should be empty or contain only `__all__` definitions -- no logic.

---

## When Hexagonal Is Overkill

Hexagonal architecture adds indirection. For some projects, that indirection
costs more than it saves.

**Skip hexagonal when:**

- The project is a one-off script or data pipeline with a single external
  dependency.
- There is no realistic chance of swapping the database or API provider.
- The entire codebase fits in a single file under 300 lines.
- The project is a prototype that will be rewritten in a different language.

**Use hexagonal when:**

- You have two or more swappable external dependencies (database, message
  queue, API provider, search engine).
- You need to test business logic without standing up infrastructure.
- Multiple teams contribute to different layers.
- The project will live in production for more than six months.

The threshold is practical: **if you have more than one external dependency
that you want to mock in tests or swap in production, hexagonal pays for
itself.**

A quick decision tree:

```
Is the project a one-off script?
  YES -> flat module, no layers
  NO  -> continue

Does it have >1 external dependency you might swap?
  NO  -> simple package structure, no formal layers
  YES -> hexagonal architecture

Will it run in production for >6 months?
  NO  -> keep it simple, refactor later if needed
  YES -> hexagonal from the start
```

Even when you skip the full hexagonal structure, keep one habit: **define
your external dependencies as protocols in the same module where you use
them.** This makes it trivial to upgrade to full hexagonal later without
rewriting business logic.

```python
# simple_app.py -- not hexagonal, but protocol-ready
from typing import Protocol


class Storage(Protocol):
    def save(self, key: str, value: str) -> None: ...
    def load(self, key: str) -> str | None: ...


class FileStorage:
    def __init__(self, directory: str) -> None:
        self._dir = directory

    def save(self, key: str, value: str) -> None:
        Path(self._dir, key).write_text(value)

    def load(self, key: str) -> str | None:
        path = Path(self._dir, key)
        return path.read_text() if path.exists() else None


def process(storage: Storage) -> None:
    data = storage.load("input")
    if data is not None:
        storage.save("output", data.upper())
```

This single-file layout uses a protocol for `Storage`. When the project grows,
extracting `Storage` into `domain/services.py` and `FileStorage` into
`infrastructure/file_storage.py` is a mechanical refactor with no logic
changes.
