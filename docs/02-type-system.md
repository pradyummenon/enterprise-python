# Type System

Python without types is a scripting language. Python with types is a systems language
that happens to have pleasant syntax. The difference between the two is whether you
catch a bug at 2pm in your editor or at 2am in production.

This document covers how to use Python's type system effectively under `mypy --strict`.

---

## The Case for Mypy Strict

Here is what strict mode buys you:

1. **Bugs caught before runtime.** A function returns `None` when you expected a `str`?
   Mypy catches it. You refactored a method signature but missed a caller? Mypy catches it.
2. **Self-documenting code.** Type annotations are documentation that the compiler verifies.
   They never go stale.
3. **Safe refactoring.** Rename a field, change a return type, remove a parameter. Mypy
   tells you every callsite that needs updating. Across the entire codebase. Instantly.

Without strict mode, teams gradually accumulate `Any` types until mypy is checking nothing.
Strict mode makes the default restrictive and forces you to explicitly opt out when needed.

---

## Start Every File with Future Annotations

```python
from __future__ import annotations
```

Put this at the top of every Python file. It enables PEP 563 deferred evaluation of
annotations, which gives you three things:

1. **Forward references work.** You can reference a class before it is defined.
2. **Cleaner syntax.** Use `list[str]` instead of `List[str]` even on Python 3.9.
3. **Faster imports.** Annotations are stored as strings and only evaluated when needed.

```python
from __future__ import annotations

from dataclasses import dataclass


@dataclass(frozen=True)
class TreeNode:
    value: str
    children: list[TreeNode]  # Forward reference -- works because of __future__
```

Without the import, that `list[TreeNode]` would fail because `TreeNode` is not yet
defined when the class body is executed.

---

## Basic Annotations

Every function gets annotated. Every variable that is not obvious from context gets
annotated.

Good:

```python
from __future__ import annotations


def calculate_total(prices: list[int], tax_rate: float) -> int:
    subtotal = sum(prices)
    tax = int(subtotal * tax_rate)
    return subtotal + tax


def find_user(user_id: str, active_only: bool = True) -> User | None:
    """Return the user or None if not found."""
    ...
```

Bad:

```python
def calculate_total(prices, tax_rate):
    subtotal = sum(prices)
    tax = int(subtotal * tax_rate)
    return subtotal + tax


def find_user(user_id, active_only=True):
    ...
```

The bad version tells you nothing about what goes in or comes out. You have to read the
implementation to understand the contract. With 200 functions in a codebase, that does
not scale.

Rules of thumb:

- **Function parameters**: always annotated.
- **Return types**: always annotated.
- **Local variables**: annotate when the type is not obvious from the right-hand side.
- **Class attributes**: always annotated (dataclasses enforce this).

```python
# Type is obvious -- no annotation needed
name = "default"
count = 0
items = []

# Type is not obvious -- annotate
config: dict[str, str] = load_config(path)
result: ProcessingResult = await pipeline.run(data)
```

---

## Literal Types

When a parameter accepts a fixed set of string values, use `Literal` instead of `str`.

```python
from __future__ import annotations

from typing import Literal


def create_client(
    provider: Literal["openai", "anthropic", "local"] = "openai",
    timeout: int = 30,
) -> APIClient:
    if provider == "openai":
        return OpenAIClient(timeout=timeout)
    elif provider == "anthropic":
        return AnthropicClient(timeout=timeout)
    else:
        return LocalClient(timeout=timeout)
```

Why not an enum? Use `Literal` when:

- The values are configuration strings, not domain concepts.
- You do not need methods or behavior on the values.
- The caller should pass plain strings, not import an enum.

Use an enum when the values represent a domain concept with behavior (see the domain
modeling document).

Mypy will catch invalid values at the callsite:

```python
client = create_client(provider="azure")  # mypy error: "azure" is not in Literal[...]
```

---

## TypeVar for Generics

When a function works with any type and the return type depends on the input type, use
`TypeVar`.

```python
from __future__ import annotations

from typing import TypeVar
from collections.abc import Awaitable, Callable

T = TypeVar("T")


async def with_retry(func: Callable[..., Awaitable[T]], *args: object) -> T:
    """Call an async function with retry logic. Return type matches the function's type."""
    last_error: Exception | None = None
    for attempt in range(3):
        try:
            return await func(*args)
        except Exception as exc:
            last_error = exc
    raise RuntimeError("All retries exhausted") from last_error
```

Without `TypeVar`, the return type would be `Any` or you would have to write a separate
wrapper for every function signature. `TypeVar` tells mypy: "whatever type `func` returns,
that is what `with_retry` returns."

```python
# mypy knows this returns Order because fetch_order returns Order
order = await with_retry(fetch_order, "order-123")

# mypy knows this returns list[Product]
products = await with_retry(search_products, "widget")
```

---

## Protocol Classes

Protocols define structural typing -- Python's version of interfaces. A class satisfies
a Protocol if it has the right methods, even without explicit inheritance.

```python
from __future__ import annotations

from typing import Protocol


class Repository(Protocol):
    """Any class with these methods satisfies this protocol."""

    async def save(self, entity: Entity) -> None: ...

    async def find_by_id(self, entity_id: str) -> Entity | None: ...

    async def find_all(self, limit: int = 100) -> list[Entity]: ...
```

An implementation does not need to reference `Repository` at all:

```python
class PostgresRepository:
    """This satisfies Repository because it has the right method signatures."""

    async def save(self, entity: Entity) -> None:
        await self._pool.execute(...)

    async def find_by_id(self, entity_id: str) -> Entity | None:
        row = await self._pool.fetchrow(...)
        return Entity.from_row(row) if row else None

    async def find_all(self, limit: int = 100) -> list[Entity]:
        rows = await self._pool.fetch(...)
        return [Entity.from_row(r) for r in rows]
```

Functions that depend on the protocol work with any implementation:

```python
async def process_batch(repo: Repository, entity_ids: list[str]) -> int:
    """Works with PostgresRepository, InMemoryRepository, or any future implementation."""
    count = 0
    for entity_id in entity_ids:
        entity = await repo.find_by_id(entity_id)
        if entity is not None:
            await process(entity)
            count += 1
    return count
```

Protocols are covered in depth in the dependency inversion document. The key point here
is that they are the primary tool for defining contracts between layers.

---

## TYPE_CHECKING Guard

When you need a type for annotations but importing it at runtime would create a circular
import, use the `TYPE_CHECKING` guard:

```python
from __future__ import annotations

from typing import TYPE_CHECKING

if TYPE_CHECKING:
    from myapp.domain.models import Order
    from myapp.ports.repositories import OrderRepository


class OrderService:
    def __init__(self, repo: OrderRepository) -> None:
        self._repo = repo

    async def get_order(self, order_id: str) -> Order | None:
        return await self._repo.find_by_id(order_id)
```

`TYPE_CHECKING` is `False` at runtime and `True` when mypy analyzes the code. The import
inside the `if` block only runs during type checking, so it never triggers circular import
errors at runtime.

This pattern is essential in layered architectures where:

- The service layer references domain models for type hints.
- The domain layer should not import from the service layer.
- But type annotations need both directions during static analysis.

Rules for `TYPE_CHECKING`:

- Always pair it with `from __future__ import annotations` (so annotations are strings at
  runtime and do not need the actual class object).
- Only use it for type annotations, never for runtime logic.
- If you need the class at runtime, fix the circular dependency instead of using this guard.

---

## Union Types with | Syntax

Python 3.10 introduced the `|` operator for union types. Use it instead of `Union`.

```python
from __future__ import annotations


def parse_value(raw: str | bytes | None) -> str:
    """Accept string, bytes, or None. Always return a string."""
    if raw is None:
        return ""
    if isinstance(raw, bytes):
        return raw.decode("utf-8")
    return raw


def fetch_config(key: str) -> str | int | float:
    """Config values can be strings, ints, or floats."""
    value = _config_store[key]
    return value
```

The `|` syntax also works in `isinstance` checks (Python 3.10+):

```python
if isinstance(value, str | int):
    process(value)
```

For optional values, `str | None` replaces `Optional[str]`. The explicit form is clearer
about what is happening -- this is a string or it is None.

---

## Common Mypy Errors and Fixes

### Error: Incompatible return value type

```python
# Error: Incompatible return value type (got "str | None", expected "str")
def get_name(user: User) -> str:
    return user.name  # user.name is str | None
```

Fix: handle the `None` case.

```python
def get_name(user: User) -> str:
    if user.name is None:
        return "Unknown"
    return user.name
```

### Error: Item "None" of "X | None" has no attribute "y"

```python
# Error: Item "None" of "Order | None" has no attribute "total_cents"
order = await repo.find_by_id("order-123")
total = order.total_cents  # order might be None
```

Fix: check for None first.

```python
order = await repo.find_by_id("order-123")
if order is None:
    raise OrderNotFoundError(f"Order order-123 not found")
total = order.total_cents  # mypy now knows order is Order, not None
```

### Error: Missing return statement

```python
# Error: Missing return statement
def classify(value: int) -> str:
    if value > 0:
        return "positive"
    elif value < 0:
        return "negative"
    # What about value == 0?
```

Fix: cover all branches.

```python
def classify(value: int) -> str:
    if value > 0:
        return "positive"
    elif value < 0:
        return "negative"
    return "zero"
```

### Error: Argument of type "list[Dog]" cannot be assigned to "list[Animal]"

```python
# Error: lists are invariant
def feed_animals(animals: list[Animal]) -> None: ...

dogs: list[Dog] = [Dog("Rex")]
feed_animals(dogs)  # Error even though Dog is a subclass of Animal
```

Fix: use `Sequence` (which is covariant) if you only read from the collection.

```python
from collections.abc import Sequence

def feed_animals(animals: Sequence[Animal]) -> None: ...

dogs: list[Dog] = [Dog("Rex")]
feed_animals(dogs)  # Works -- Sequence is covariant
```

### Error: Need type annotation for variable

```python
# Error: Need type annotation for "items"
items = []
```

Fix: annotate empty collections.

```python
items: list[Order] = []
mapping: dict[str, int] = {}
```

---

## When Any Is Acceptable

`Any` is a type-system escape hatch. It disables type checking for everything it touches.
Use it only when you have no other option, and always leave a comment explaining why.

**Acceptable uses:**

```python
from typing import Any


# Interfacing with an untyped third-party library that has no stubs
def parse_document(raw: Any) -> Document:  # noqa: ANN401 -- library returns untyped dict
    return Document(
        title=raw["title"],
        body=raw["body"],
    )


# Truly dynamic data where the shape is unknown at compile time
def handle_webhook(payload: dict[str, Any]) -> None:  # webhook schema varies by provider
    event_type = payload.get("type", "unknown")
    ...
```

**Not acceptable:**

```python
# Lazy -- the actual type is known
def process(data: Any) -> Any:  # what does this function do? nobody knows
    return data["result"]

# Masking a design problem -- fix the interface instead
def save(entity: Any) -> None:
    ...
```

When you encounter `Any` in a codebase, treat it as tech debt. Every `Any` is a place
where mypy cannot help you, which means it is a place where bugs hide.
