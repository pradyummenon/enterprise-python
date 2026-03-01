# Project Setup

Every enterprise Python project starts with the same question: how do you set up a codebase
that 12 engineers can work on without stepping on each other? The answer is boring:
deterministic builds, strict linting, enforced types, and a layout that makes wrong imports
impossible.

This document covers the foundation. Get this right once and never think about it again.

---

## Why pyproject.toml

Before PEP 621, Python projects scattered configuration across `setup.py`, `setup.cfg`,
`requirements.txt`, `MANIFEST.in`, and tool-specific files like `.flake8` or `mypy.ini`.
That era is over.

`pyproject.toml` is the single source of truth for your project metadata, dependencies,
build system, and tool configuration. One file. No ambiguity.

Here is a complete, production-ready `pyproject.toml`:

```toml
[build-system]
requires = ["hatchling"]
build-backend = "hatchling.build"

[project]
name = "orderservice"
version = "0.1.0"
description = "Order processing service"
requires-python = ">=3.10"
authors = [
    { name = "Your Name", email = "you@example.com" },
]

dependencies = [
    "pydantic>=2.0,<3.0",
    "structlog>=24.0.0,<25.0",
    "tenacity>=8.0.0,<10.0",
    "httpx>=0.27.0,<1.0",
    "fastapi>=0.110.0,<1.0",
    "uvicorn>=0.27.0,<1.0",
]

[project.optional-dependencies]
dev = [
    "pytest>=8.0.0,<9.0",
    "pytest-asyncio>=0.23.0,<1.0",
    "pytest-cov>=4.0.0,<6.0",
    "ruff>=0.3.0,<1.0",
    "mypy>=1.8.0,<2.0",
]

[project.scripts]
orderservice = "orderservice.main:main"

[tool.hatch.build.targets.wheel]
packages = ["src/orderservice"]
```

Key decisions baked in here:

- **Version pinning with upper bounds.** `pydantic>=2.0,<3.0` means you opt into patches
  and minor versions but never get broken by a major release you did not audit.
- **Separate dev dependencies.** Production images never carry pytest or ruff.
- **Hatchling as build backend.** Lightweight, fast, and it respects the `src/` layout
  without fighting you.
- **Entry point via `[project.scripts]`.** After `uv sync`, running `orderservice` on the
  command line invokes `src/orderservice/main.py:main()`.

---

## uv as Package Manager

pip is fine for scripts. For a team, you need deterministic installs. `uv` gives you:

- **Speed.** Resolves and installs dependencies 10-100x faster than pip.
- **Lockfile.** `uv.lock` pins every transitive dependency to an exact version.
- **Reproducibility.** `uv sync` on CI produces the exact same environment as your laptop.

The workflow:

```bash
# Initialize a new project (creates pyproject.toml + uv.lock)
uv init orderservice

# Add a dependency
uv add pydantic

# Add a dev dependency
uv add --dev pytest ruff mypy

# Install everything from the lockfile
uv sync

# Update the lockfile after editing pyproject.toml manually
uv lock

# Run a command inside the managed environment
uv run pytest
uv run mypy src/
```

The lockfile (`uv.lock`) goes into version control. The virtual environment (`.venv/`) does
not. Add `.venv/` to your `.gitignore`.

---

## Ruff Configuration

Ruff replaces flake8, isort, pyupgrade, and a dozen other tools. One linter, one formatter,
sub-second execution.

Add this to your `pyproject.toml`:

```toml
[tool.ruff]
target-version = "py310"
line-length = 100

[tool.ruff.lint]
select = ["E", "F", "I", "N", "W", "UP", "B", "SIM", "RUF"]
```

What each rule category catches:

| Code | Category          | What It Catches                                                  |
|------|-------------------|------------------------------------------------------------------|
| `E`  | pycodestyle       | Whitespace errors, indentation, line length                      |
| `F`  | pyflakes          | Unused imports, undefined names, redefined variables             |
| `I`  | isort             | Import ordering and grouping                                     |
| `N`  | pep8-naming       | Naming conventions (classes CamelCase, functions snake_case)     |
| `W`  | pycodestyle warns | Trailing whitespace, blank lines                                 |
| `UP` | pyupgrade         | Suggests modern Python syntax (e.g., `dict` over `typing.Dict`) |
| `B`  | bugbear           | Likely bugs and design problems (mutable default args, etc.)     |
| `SIM`| simplify          | Unnecessary `else` after `return`, collapsible `if` statements   |
| `RUF`| ruff-specific     | Ruff's own rules for common anti-patterns                        |

Run it:

```bash
# Check for violations
ruff check src/ tests/

# Auto-fix what can be fixed
ruff check --fix src/ tests/

# Format code (replaces black)
ruff format src/ tests/
```

---

## Mypy Strict Mode

Type checking is not optional in enterprise Python. Add this to `pyproject.toml`:

```toml
[tool.mypy]
python_version = "3.10"
strict = true
warn_return_any = true
warn_unused_configs = true
```

`strict = true` enables all of these at once:

- `disallow_any_generics` -- no bare `list`, must be `list[str]`
- `disallow_untyped_defs` -- every function needs type annotations
- `disallow_untyped_calls` -- cannot call untyped functions from typed code
- `no_implicit_optional` -- `None` must be explicit in `str | None`
- `check_untyped_defs` -- type-check function bodies even if not annotated
- `warn_redundant_casts` -- flags unnecessary `cast()` calls

Run it:

```bash
mypy src/
```

If a third-party library has no type stubs, add an override in `pyproject.toml`:

```toml
[[tool.mypy.overrides]]
module = "some_untyped_library.*"
ignore_missing_imports = true
```

---

## Pytest Configuration

```toml
[tool.pytest.ini_options]
testpaths = ["tests"]
asyncio_mode = "auto"
```

`asyncio_mode = "auto"` means any test function defined with `async def` is automatically
run as an asyncio coroutine. No need to decorate every test with `@pytest.mark.asyncio`.

```python
# This just works with asyncio_mode = "auto"
async def test_order_creation() -> None:
    order = await create_order(customer_id="cust-001", items=["item-1"])
    assert order.status == OrderStatus.PENDING
```

Run with coverage:

```bash
pytest --cov=orderservice --cov-report=term-missing tests/
```

---

## The src/ Layout

Use this layout:

```
orderservice/
    src/
        orderservice/
            __init__.py
            main.py
    tests/
        __init__.py
        test_main.py
    pyproject.toml
```

Do not use this layout:

```
orderservice/
    orderservice/
        __init__.py
        main.py
    tests/
        test_main.py
    pyproject.toml
```

The difference matters. Without `src/`, Python can import your package from the project root
even if it is not installed. This hides missing dependencies. Your tests pass locally, then
fail in CI because some transitive import was never declared in `pyproject.toml`.

With `src/`, you must install the package (`uv sync` handles this) before imports work.
If a dependency is missing from `pyproject.toml`, the import fails immediately. You find
the bug in development, not in production.

---

## Makefile

A Makefile gives every developer the same commands regardless of what tools are installed
globally. Copy this verbatim:

```makefile
.PHONY: install lint format test typecheck all

install:
	uv sync

lint:
	uv run ruff check src/ tests/

format:
	uv run ruff format src/ tests/
	uv run ruff check --fix src/ tests/

test:
	uv run pytest --cov=orderservice --cov-report=term-missing tests/

typecheck:
	uv run mypy src/

all: format lint typecheck test
```

Usage:

```bash
make install    # set up the environment
make lint       # check for violations
make format     # auto-format everything
make test       # run tests with coverage
make typecheck  # run mypy
make all        # format, lint, typecheck, test -- in that order
```

---

## Recommended Project Structure

Here is the full directory tree for a well-organized enterprise Python project:

```
orderservice/
    src/
        orderservice/
            __init__.py
            main.py
            config.py
            domain/
                __init__.py
                models.py
                errors.py
            ports/
                __init__.py
                repositories.py
                services.py
            adapters/
                __init__.py
                database.py
                http_client.py
            api/
                __init__.py
                routes.py
                schemas.py
    tests/
        __init__.py
        conftest.py
        domain/
            __init__.py
            test_models.py
        adapters/
            __init__.py
            test_database.py
        api/
            __init__.py
            test_routes.py
    docs/
        architecture/
        concepts/
        diagrams/
    pyproject.toml
    uv.lock
    Makefile
    README.md
    .gitignore
```

Key conventions:

- **`domain/`** holds models and business logic. No imports from adapters or infrastructure.
- **`ports/`** defines interfaces (Protocol classes) that the domain depends on.
- **`adapters/`** implements those interfaces with real infrastructure (databases, HTTP, etc.).
- **`api/`** is the HTTP layer. It imports from domain and ports, wires in adapters.
- **`tests/`** mirrors the `src/` structure. Every module has a corresponding test module.
- **`docs/`** holds architecture decision records, concept deep-dives, and diagrams.

This layout enforces the dependency rule: domain depends on nothing, everything else depends
on domain. Violations show up as import errors, not as subtle bugs six months later.
