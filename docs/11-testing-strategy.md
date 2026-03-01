# Testing Strategy

Tests are the only proof that your code works. Not the type system. Not code
review. Not your confidence after writing it. Tests.

This document covers how to structure tests in a Python project, which patterns
to use, and which pitfalls to avoid.

---

## The test pyramid

The test pyramid is a ratio, not a religion. The idea is simple: fast tests
at the bottom, slow tests at the top, and more of the former than the latter.

```
         /  E2E  \          ~10%   slow, brittle, expensive
        /----------\
       / Integration \      ~20%   moderate speed, real dependencies
      /----------------\
     /      Unit        \   ~70%   fast, isolated, deterministic
    /____________________\
```

**Unit tests** (70%) test a single function or class in isolation. Dependencies
are mocked. These run in milliseconds. You should have hundreds of them.

**Integration tests** (20%) test the interaction between your code and a real
dependency -- a database, a message queue, an HTTP API. These use test
containers or in-memory substitutes. They run in seconds.

**End-to-end tests** (10%) test the full application from the outside. An HTTP
request hits the API, flows through the stack, touches the database, and
returns a response. These are slow, brittle, and expensive. Write as few as
you need to verify the critical paths.

Why this ratio matters: if your test suite is 80% integration tests, it takes
10 minutes to run. Developers stop running tests locally. CI becomes a
bottleneck. A fast unit test suite (under 30 seconds) keeps the feedback loop
tight.

---

## Project layout

```
tests/
  conftest.py              # shared fixtures, used by all test modules
  unit/
    conftest.py            # unit-specific fixtures if needed
    test_models.py
    test_services.py
    test_factories.py
  integration/
    conftest.py            # container setup, database connections
    test_database.py
    test_api.py
```

The top-level `conftest.py` holds fixtures shared across unit and integration
tests -- sample entities, mock factories, configuration builders. Each
subdirectory can have its own `conftest.py` for fixtures specific to that
test category.

The split between `unit/` and `integration/` lets you run them separately:

```bash
# fast feedback during development
pytest tests/unit/ -x -q

# full suite before pushing
pytest tests/ -v
```

---

## conftest.py patterns

Shared fixtures live in `conftest.py`. They are automatically discovered by
pytest -- no imports needed.

### Domain objects

```python
@pytest.fixture
def sample_entity() -> Entity:
    return Entity(
        name="Test Entity",
        entity_type=EntityType.CONCEPT,
        description="A test entity for unit tests",
        source="test.txt [chunk 1/1]",
    )
```

### Mock dependencies

```python
@pytest.fixture
def mock_store() -> AsyncMock:
    store = AsyncMock(spec=DataStore)
    store.save_batch.return_value = 5
    store.search.return_value = []
    return store
```

The `spec=DataStore` argument constrains the mock. If you call a method that
does not exist on `DataStore`, the mock raises `AttributeError`. This catches
typos and interface drift at test time instead of production.

### Composite fixtures

Fixtures can depend on other fixtures:

```python
@pytest.fixture
def service(mock_store: AsyncMock, mock_processor: AsyncMock) -> ItemService:
    return ItemService(store=mock_store, processor=mock_processor)
```

Pytest resolves the dependency graph automatically. `mock_store` and
`mock_processor` are created first, then injected into `service`.

---

## AsyncMock with spec for typed mocks

When mocking async interfaces, `AsyncMock` makes the mock awaitable.
Combining it with `spec` gives you type safety:

```python
mock = AsyncMock(spec=EntityExtractor)
mock.extract.return_value = ExtractionResult(entities=[], relationships=[])

# This works -- extract is a real method on EntityExtractor
result = await mock.extract(text)

# This raises AttributeError -- no such method on EntityExtractor
await mock.nonexistent_method()
```

Without `spec`, the mock happily accepts any attribute access. With `spec`,
it mirrors the real interface. This is especially valuable when refactoring --
if you rename a method on the real class, every mock with `spec` will break
in the test suite, telling you exactly which tests need updating.

---

## `pytest.mark.parametrize` for input variations

When a function should handle multiple inputs, parametrize instead of writing
separate test functions:

```python
@pytest.mark.parametrize("input_val,expected", [
    ("PERSON", EntityType.PERSON),
    ("person", EntityType.PERSON),
    ("Person", EntityType.PERSON),
    ("unknown_value", EntityType.CONCEPT),
    ("", EntityType.CONCEPT),
])
def test_entity_type_parsing(input_val: str, expected: EntityType) -> None:
    assert EntityType.from_external(input_val) == expected
```

Five test cases, one function. Each parameterized case shows up as a separate
test in the output:

```
test_entity_type_parsing[PERSON-EntityType.PERSON] PASSED
test_entity_type_parsing[person-EntityType.PERSON] PASSED
test_entity_type_parsing[unknown_value-EntityType.CONCEPT] PASSED
```

Use parametrize for:
- Boundary values (empty string, None, max length)
- Case sensitivity
- Valid and invalid inputs
- Different enum variants

Do not use parametrize when the test logic differs between cases. If you need
different assertions or setup for each case, write separate test functions.

---

## Testing error paths

Happy paths are easy to test and easy to get right. Error paths are where bugs
hide. Every exception your code raises should have a test that triggers it.

```python
def test_config_validation_rejects_missing_key() -> None:
    config = AppConfig(provider="openai", api_key="")

    with pytest.raises(ConfigError, match="api_key is not set"):
        validate_config(config)
```

The `match` parameter checks the exception message against a regex. This
verifies that the right error is raised for the right reason, not just that
some exception was thrown.

For async error paths:

```python
async def test_should_raise_timeout_when_pipeline_exceeds_limit() -> None:
    slow_processor = AsyncMock()
    slow_processor.process.side_effect = asyncio.TimeoutError()
    pipeline = Pipeline(processor=slow_processor, timeout=1.0)

    with pytest.raises(PipelineTimeoutError):
        await pipeline.execute(sample_request)
```

---

## `monkeypatch` for environment variables

`monkeypatch` is pytest's built-in way to temporarily modify environment
variables, attributes, and dictionary items. Changes are automatically
reverted after the test.

```python
def test_config_reads_from_env(monkeypatch: pytest.MonkeyPatch) -> None:
    monkeypatch.setenv("APP_DB_URI", "bolt://custom:7687")

    config = DatabaseConfig()

    assert config.uri == "bolt://custom:7687"
```

```python
def test_config_falls_back_to_default(monkeypatch: pytest.MonkeyPatch) -> None:
    monkeypatch.delenv("APP_DB_URI", raising=False)

    config = DatabaseConfig()

    assert config.uri == "bolt://localhost:7687"
```

`monkeypatch` is superior to setting `os.environ` directly because it
guarantees cleanup. If the test fails halfway through, the environment variable
is still restored. No shared mutable state between tests.

---

## Integration testing with Testcontainers

Testcontainers spins up real services in Docker for integration tests. No more
mocking the database -- test against the real thing.

```python
@pytest.fixture(scope="module")
def postgres_container():
    from testcontainers.postgres import PostgresContainer

    with PostgresContainer("postgres:16") as pg:
        yield pg
```

The `scope="module"` means the container is created once per test module and
shared across all tests in that module. This is a deliberate trade-off: faster
than per-test containers, but requires cleanup between tests.

```python
@pytest.fixture
def db_url(postgres_container) -> str:
    return postgres_container.get_connection_url()


@pytest.fixture
async def db_session(db_url: str):
    engine = create_async_engine(db_url)
    async with AsyncSession(engine) as session:
        yield session


@pytest.fixture(autouse=True)
async def clean_db(db_session):
    yield
    await db_session.execute(text("DELETE FROM entities"))
    await db_session.commit()
```

The `clean_db` fixture runs after every test (`autouse=True`) and deletes all
data. This ensures test isolation -- each test starts with a clean database.

Note: use `scope="module"` for the container but `scope="function"` for async
fixtures. Session-scoped async fixtures cause deadlocks with `pytest-asyncio`.

---

## respx for mocking HTTP calls

`respx` is the `httpx` equivalent of `responses` for `requests`. It intercepts
HTTP calls made by `httpx` clients and returns predefined responses.

```python
import httpx
import respx


@pytest.fixture
def mock_api():
    with respx.mock:
        respx.get("https://api.example.com/data").mock(
            return_value=httpx.Response(200, json={"result": "ok"})
        )
        yield


async def test_client_returns_parsed_response(mock_api) -> None:
    client = ApiClient(base_url="https://api.example.com")

    result = await client.fetch_data()

    assert result == {"result": "ok"}
```

Mock error responses to test error handling:

```python
@pytest.fixture
def mock_api_failure():
    with respx.mock:
        respx.get("https://api.example.com/data").mock(
            return_value=httpx.Response(503, json={"error": "service unavailable"})
        )
        yield


async def test_client_raises_on_server_error(mock_api_failure) -> None:
    client = ApiClient(base_url="https://api.example.com")

    with pytest.raises(ServiceUnavailableError):
        await client.fetch_data()
```

`respx.mock` as a context manager ensures that any unmocked HTTP call raises
an error. This prevents tests from accidentally making real network requests.

---

## Test naming convention

Test names should read like specifications. The pattern
`test_should_<expected>_when_<condition>` makes the expected behavior and
triggering condition explicit:

```python
def test_should_return_empty_list_when_no_entities_found() -> None:
    store = InMemoryStore(data=[])
    result = store.search("nonexistent")
    assert result == []


def test_should_raise_config_error_when_api_key_missing() -> None:
    config = AppConfig(provider="openai", api_key="")
    with pytest.raises(ConfigError, match="api_key is not set"):
        validate_config(config)


async def test_should_retry_on_transient_error() -> None:
    client = AsyncMock(spec=HttpClient)
    client.get.side_effect = [TransientConnectionError(), httpx.Response(200)]
    service = DataService(client=client)

    result = await service.fetch("item-1")

    assert client.get.call_count == 2


def test_should_default_to_concept_type_when_input_unrecognized() -> None:
    assert EntityType.from_external("garbage") == EntityType.CONCEPT
```

When a test fails, the name tells you what broke without reading the test body.
`FAILED test_should_return_empty_list_when_no_entities_found` is immediately
actionable. `FAILED test_search_3` is not.

---

## Common pitfalls

### Session-scoped async fixtures cause deadlocks

This comes up repeatedly because the failure mode is silent. The test suite
hangs. No error message. No traceback.

```python
# WRONG -- will deadlock under pytest-asyncio
@pytest.fixture(scope="session")
async def shared_pool():
    pool = await create_pool(uri)
    yield pool
    await pool.close()
```

Use `scope="function"` for all async fixtures. If you need a shared resource
(like a Testcontainer), make the container synchronous (`scope="module"`) and
create async connections per test.

### Mocking the thing being tested

```python
# WRONG -- this tests nothing
def test_service_processes_data() -> None:
    service = AsyncMock(spec=DataService)
    service.process.return_value = Result(status="ok")

    result = await service.process(data)

    assert result.status == "ok"  # you just tested your mock
```

Mock the dependencies, not the subject under test:

```python
# RIGHT -- real service, mock dependency
def test_service_processes_data() -> None:
    mock_store = AsyncMock(spec=DataStore)
    mock_store.fetch.return_value = raw_data
    service = DataService(store=mock_store)

    result = await service.process(data)

    assert result.status == "ok"
```

### Shared mutable state between tests

```python
# WRONG -- tests pollute each other
_cache: dict[str, str] = {}

def test_cache_stores_value() -> None:
    _cache["key"] = "value"
    assert _cache["key"] == "value"

def test_cache_is_empty() -> None:
    assert len(_cache) == 0  # FAILS -- previous test left data
```

Each test must be independent. Use fixtures that create fresh state, and
tear down after each test. If you must use module-level state, reset it in
a fixture with `autouse=True`.
