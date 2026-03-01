# Domain Modeling

Domain models are the core of your application. They represent the business concepts your
system operates on. Get them right and everything else -- APIs, storage, processing -- falls
into place. Get them wrong and you fight your own code for the life of the project.

The single most important rule: domain models are immutable. This document shows you how
and why.

---

## Why Frozen Dataclasses

A frozen dataclass is immutable after creation. You cannot change its attributes. This
constraint gives you three things:

1. **No accidental mutation.** When you pass an order to a function, the function cannot
   silently change the status. If it needs a different status, it must create a new order.
   The original is untouched.
2. **Hashable by default.** Frozen dataclasses can be used in sets and as dictionary keys,
   which matters for deduplication and caching.
3. **Thread-safe.** Immutable objects can be shared across threads and async tasks without
   locks.

```python
from __future__ import annotations

from dataclasses import dataclass
from datetime import datetime


@dataclass(frozen=True)
class OrderItem:
    product_id: str
    product_name: str
    quantity: int
    unit_price_cents: int

    @property
    def subtotal_cents(self) -> int:
        return self.quantity * self.unit_price_cents


@dataclass(frozen=True)
class Order:
    order_id: str
    customer_id: str
    items: tuple[OrderItem, ...]
    total_cents: int
    status: OrderStatus
    created_at: datetime
```

Try to mutate it and Python raises an error immediately:

```python
order = Order(
    order_id="ord-001",
    customer_id="cust-42",
    items=(OrderItem("p-1", "Widget", 2, 1500),),
    total_cents=3000,
    status=OrderStatus.PENDING,
    created_at=datetime.now(),
)

order.status = OrderStatus.CONFIRMED  # FrozenInstanceError
```

To change state, create a new instance:

```python
from dataclasses import replace

confirmed_order = replace(order, status=OrderStatus.CONFIRMED)
```

`replace()` creates a shallow copy with the specified fields changed. The original `order`
is untouched. Both objects can exist simultaneously, which is useful for audit trails and
event sourcing.

---

## Computed Properties on Frozen Models

Frozen dataclasses support `@property` for derived values. These are computed on access,
not stored, so they do not violate immutability.

```python
from __future__ import annotations

from dataclasses import dataclass


@dataclass(frozen=True)
class Product:
    name: str
    description: str
    category: str
    price_cents: int

    @property
    def display_name(self) -> str:
        return self.name.lower().strip()

    @property
    def search_text(self) -> str:
        return f"{self.name}: {self.description}"

    @property
    def price_dollars(self) -> float:
        return self.price_cents / 100.0
```

Use properties for:

- **Formatting** -- `display_name`, `price_dollars`.
- **Derived data** -- `search_text` that combines multiple fields.
- **Validation queries** -- `is_available`, `is_expired`.

```python
@dataclass(frozen=True)
class Subscription:
    plan: str
    start_date: datetime
    end_date: datetime

    @property
    def is_active(self) -> bool:
        return self.end_date > datetime.now()

    @property
    def days_remaining(self) -> int:
        delta = self.end_date - datetime.now()
        return max(0, delta.days)
```

Do not put expensive computation in properties. If a property queries a database or calls
an external service, it belongs in a service method, not on the model.

---

## StrEnum for Type-Safe Enumerations

`StrEnum` (Python 3.11+, or from `enum` backport) gives you string enums that serialize
naturally to JSON and compare directly with strings.

```python
from __future__ import annotations

from enum import StrEnum


class OrderStatus(StrEnum):
    PENDING = "PENDING"
    CONFIRMED = "CONFIRMED"
    SHIPPED = "SHIPPED"
    DELIVERED = "DELIVERED"
    CANCELLED = "CANCELLED"

    @classmethod
    def from_external(cls, value: str) -> OrderStatus:
        """Parse external values into a status, defaulting to PENDING for unknowns."""
        try:
            return cls(value.upper())
        except ValueError:
            return cls.PENDING


class Priority(StrEnum):
    LOW = "LOW"
    MEDIUM = "MEDIUM"
    HIGH = "HIGH"
    CRITICAL = "CRITICAL"
```

Why `StrEnum` over plain strings:

```python
# With strings -- typos are silent bugs
order.status = "SHIPED"  # no error, just a wrong value lurking in your database

# With StrEnum -- mypy catches it
order_status = OrderStatus("SHIPED")  # ValueError at runtime
order_status: OrderStatus = "SHIPED"  # mypy error at analysis time
```

The `from_external` classmethod is a defensive boundary. External systems (APIs, databases,
message queues) send strings. This method converts them safely, with a sensible default
instead of an unhandled exception.

Because `StrEnum` values are strings, they work naturally with JSON serialization:

```python
import json

status = OrderStatus.CONFIRMED
json.dumps({"status": status})  # '{"status": "CONFIRMED"}'
```

---

## Tuple Over List for Immutable Collections

A frozen dataclass with a `list` field is not truly immutable. The list itself can be
mutated:

```python
@dataclass(frozen=True)
class Order:
    items: list[OrderItem]  # BUG: list is mutable

order = Order(items=[item_a, item_b])
order.items.append(item_c)  # No error -- you just mutated a "frozen" object
```

Use `tuple` instead:

```python
@dataclass(frozen=True)
class Order:
    items: tuple[OrderItem, ...]  # Immutable -- append() does not exist

order = Order(items=(item_a, item_b))
order.items.append(item_c)  # AttributeError: 'tuple' has no attribute 'append'
```

The `...` in `tuple[OrderItem, ...]` means "a tuple of any length containing OrderItem
objects." Without the `...`, you would need to specify the exact number of elements:
`tuple[OrderItem, OrderItem]` for exactly two.

Other immutable collection patterns:

```python
@dataclass(frozen=True)
class SearchResult:
    query: str
    scores: tuple[float, ...]  # Immutable sequence of floats
    embedding: tuple[float, ...] = ()  # Default to empty tuple
```

---

## Field Default Factory for Mutable Defaults

Python has a well-known gotcha: mutable default arguments are shared across all calls.
Dataclasses protect you by requiring `field(default_factory=...)` for mutable defaults.

```python
from __future__ import annotations

from dataclasses import dataclass, field


@dataclass(frozen=True)
class ProcessingResult:
    entity_id: str
    status: str
    tags: tuple[str, ...] = ()
    metadata: dict[str, str] = field(default_factory=dict)
    errors: list[str] = field(default_factory=list)
```

Without `default_factory`, Python would reuse the same dict/list instance for every
`ProcessingResult`:

```python
# This would be a bug -- every instance shares the same dict
metadata: dict[str, str] = {}  # dataclass rightfully raises TypeError
```

Note the asymmetry: `tuple` can use a direct default `()` because tuples are immutable.
There is no risk of shared mutation. But `dict` and `list` must use `default_factory`
because they are mutable, even inside a frozen dataclass (the dataclass is frozen, but
the dict it holds is not -- frozen only prevents reassignment of the attribute, not
mutation of the value).

If you need a truly immutable mapping, use `types.MappingProxyType` or just accept
the tradeoff and document it.

---

## Pydantic vs Frozen Dataclasses

Both are data containers. They serve different purposes.

**Frozen dataclasses: domain models (internal).**

- No validation overhead. You trust the data because it comes from within your system.
- No serialization magic. You control how data moves between layers.
- Minimal dependencies. Part of the standard library.

```python
from dataclasses import dataclass


@dataclass(frozen=True)
class Order:
    order_id: str
    customer_id: str
    total_cents: int
    status: OrderStatus
```

**Pydantic models: API boundaries (external).**

- Validates incoming data. Rejects malformed requests before they reach your domain.
- Serializes to JSON. Handles the HTTP response format.
- Coerces types. Turns `"42"` into `42` if the field expects an int.

```python
from pydantic import BaseModel, ConfigDict, Field


class OrderItemInput(BaseModel):
    product_id: str
    quantity: int = Field(gt=0)
    unit_price_cents: int = Field(gt=0)


class CreateOrderRequest(BaseModel):
    model_config = ConfigDict(frozen=True)

    customer_id: str
    items: list[OrderItemInput]

    @property
    def total_cents(self) -> int:
        return sum(item.quantity * item.unit_price_cents for item in self.items)
```

The pattern: Pydantic at the edges, dataclasses at the core.

```python
# API layer -- Pydantic validates the request
@app.post("/orders")
async def create_order(request: CreateOrderRequest) -> OrderResponse:
    # Convert to domain model
    order = Order(
        order_id=generate_id(),
        customer_id=request.customer_id,
        total_cents=request.total_cents,
        status=OrderStatus.PENDING,
    )
    # Domain logic operates on dataclasses
    saved = await order_service.create(order)
    # Convert back to Pydantic for the response
    return OrderResponse.from_domain(saved)
```

---

## Model Composition

Real domain models are composed of smaller models. Build from the bottom up.

```python
from __future__ import annotations

from dataclasses import dataclass, field
from datetime import datetime


@dataclass(frozen=True)
class Address:
    street: str
    city: str
    state: str
    postal_code: str
    country: str = "US"


@dataclass(frozen=True)
class Customer:
    customer_id: str
    name: str
    email: str
    billing_address: Address
    shipping_address: Address | None = None

    @property
    def effective_shipping_address(self) -> Address:
        return self.shipping_address or self.billing_address


@dataclass(frozen=True)
class OrderItem:
    product_id: str
    product_name: str
    quantity: int
    unit_price_cents: int


@dataclass(frozen=True)
class OrderSummary:
    order_id: str
    customer: Customer
    items: tuple[OrderItem, ...]
    status: OrderStatus
    created_at: datetime
    metadata: dict[str, str] = field(default_factory=dict)

    @property
    def total_cents(self) -> int:
        return sum(item.quantity * item.unit_price_cents for item in self.items)

    @property
    def item_count(self) -> int:
        return sum(item.quantity for item in self.items)
```

Composition rules:

- **Small models first.** `Address` and `OrderItem` exist independently before `OrderSummary`
  uses them.
- **No circular references.** If `A` contains `B`, then `B` must not contain `A`. If you
  need bidirectional references, rethink the model boundaries.
- **Flat over nested when possible.** Do not nest four levels deep. If a model has a
  model that has a model that has a model, you probably need to split things into separate
  aggregates.

---

## Pure Domain Functions

Functions that operate on domain models and return new domain models. No I/O. No side
effects. Easy to test, easy to reason about, easy to compose.

```python
from __future__ import annotations


def deduplicate_items(items: list[OrderItem]) -> list[OrderItem]:
    """Remove duplicate items, keeping the one with the higher quantity."""
    seen: dict[str, OrderItem] = {}
    for item in items:
        key = item.product_id
        if key not in seen or item.quantity > seen[key].quantity:
            seen[key] = item
    return list(seen.values())


def apply_discount(order: Order, discount_percent: float) -> Order:
    """Return a new order with the discount applied. Original is untouched."""
    if discount_percent <= 0 or discount_percent > 100:
        return order
    factor = 1 - (discount_percent / 100)
    new_total = int(order.total_cents * factor)
    return replace(order, total_cents=new_total)


def split_by_status(
    orders: list[Order],
) -> dict[OrderStatus, list[Order]]:
    """Group orders by their status."""
    result: dict[OrderStatus, list[Order]] = {}
    for order in orders:
        result.setdefault(order.status, []).append(order)
    return result


def calculate_revenue(orders: list[Order]) -> int:
    """Total revenue in cents from delivered orders only."""
    return sum(
        order.total_cents
        for order in orders
        if order.status == OrderStatus.DELIVERED
    )
```

Testing pure functions is trivial:

```python
def test_deduplicate_keeps_higher_quantity() -> None:
    items = [
        OrderItem("p-1", "Widget", 2, 1000),
        OrderItem("p-1", "Widget", 5, 1000),
        OrderItem("p-2", "Gadget", 1, 2000),
    ]
    result = deduplicate_items(items)
    assert len(result) == 2
    assert result[0].quantity == 5


def test_apply_discount_returns_new_order() -> None:
    order = make_order(total_cents=10000)
    discounted = apply_discount(order, 20.0)
    assert discounted.total_cents == 8000
    assert order.total_cents == 10000  # original unchanged
```

The pattern: domain logic lives in pure functions that take models and return models.
Side effects (database writes, API calls, sending emails) happen in the service layer,
not in the domain layer. This separation makes your business logic portable -- it does
not care whether data comes from Postgres, an in-memory store, or a test fixture.
