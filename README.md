# Enterprise Python

A developer's field guide to building production-grade Python software.

This is not a language tutorial. It assumes you can already write Python and want to level up to code that survives production: well-typed, observable, testable, and resilient.

Every pattern here is drawn from real projects -- a knowledge graph CLI tool and a multi-tier evidence retrieval API. The code examples are generic, but the lessons are battle-tested.

## Reading Order

The documents are grouped into three tiers. Read them in order if you're starting fresh, or jump to what you need.

### Foundation

| # | Document | What You'll Learn |
|---|----------|-------------------|
| 01 | [Project Setup](docs/01-project-setup.md) | pyproject.toml, uv, ruff, mypy strict, src layout |
| 02 | [Type System](docs/02-type-system.md) | Making mypy strict your ally, not your enemy |
| 03 | [Domain Modeling](docs/03-domain-modeling.md) | Frozen dataclasses, StrEnum, Pydantic models |
| 04 | [Error Handling](docs/04-error-handling.md) | Exception hierarchies, chaining, retryable markers |

### Architecture

| # | Document | What You'll Learn |
|---|----------|-------------------|
| 05 | [Dependency Injection](docs/05-dependency-injection.md) | Protocols, factories, composition without frameworks |
| 06 | [Hexagonal Architecture](docs/06-hexagonal-architecture.md) | Ports and adapters, layer boundaries, import rules |
| 07 | [Configuration](docs/07-configuration.md) | TOML files vs environment variables, startup validation |
| 08 | [Structured Logging](docs/08-structured-logging.md) | structlog, correlation IDs, JSON output |

### Advanced

| # | Document | What You'll Learn |
|---|----------|-------------------|
| 09 | [Async Patterns](docs/09-async-patterns.md) | asyncio.gather, to_thread, wait_for, context managers |
| 10 | [Resilience Patterns](docs/10-resilience-patterns.md) | Circuit breakers, retries with tenacity, timeouts |
| 11 | [Testing Strategy](docs/11-testing-strategy.md) | Test pyramid, fixtures, testcontainers, mocking |
| 12 | [FastAPI Patterns](docs/12-fastapi-patterns.md) | App factory, middleware, router composition, DI wiring |

## Philosophy

- **Practical over theoretical** -- every concept has a code example you can adapt
- **Opinionated** -- one recommended way per problem, not a survey of options
- **Production-grade** -- patterns that work at scale, not just in tutorials
- **Incremental** -- each document builds on the ones before it
