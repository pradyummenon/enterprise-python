# Configuration

Every application needs configuration: database URIs, API keys, feature flags,
timeouts. This chapter covers two approaches -- frozen dataclasses with TOML
for CLI tools, and Pydantic BaseSettings with environment variables for web
services. Both enforce immutability, validation, and fail-fast behavior.

---

## Approach 1: Frozen Dataclasses + TOML

Best for CLI tools and batch processors where users edit a config file by
hand.

### Defining the config

```python
# application/config.py
from dataclasses import dataclass, field
from pathlib import Path


@dataclass(frozen=True)
class DatabaseConfig:
    uri: str = "bolt://localhost:7687"
    username: str = "admin"
    password: str = ""


@dataclass(frozen=True)
class RetryConfig:
    max_attempts: int = 3
    backoff_seconds: float = 1.0


@dataclass(frozen=True)
class AppConfig:
    database: DatabaseConfig = field(default_factory=DatabaseConfig)
    retry: RetryConfig = field(default_factory=RetryConfig)
    log_level: str = "INFO"
    provider: str = "local"
    api_key: str = ""
    model_path: str = ""
```

`frozen=True` makes every config object immutable after creation. No code can
accidentally mutate a timeout or swap a database URI mid-request. If something
tries, it gets a `FrozenInstanceError`.

### Loading from TOML

Python 3.11+ includes `tomllib` in the standard library. No third-party
dependency needed.

```python
# application/config.py (continued)
import tomllib


def load_config(path: Path) -> AppConfig:
    if not path.exists():
        raise FileNotFoundError(f"Config file not found: {path}")

    with path.open("rb") as f:
        data = tomllib.load(f)

    return AppConfig(
        database=DatabaseConfig(**data.get("database", {})),
        retry=RetryConfig(**data.get("retry", {})),
        log_level=data.get("log_level", "INFO"),
        provider=data.get("provider", "local"),
        api_key=data.get("api_key", ""),
        model_path=data.get("model_path", ""),
    )
```

The corresponding TOML file:

```toml
# config.toml
log_level = "DEBUG"
provider = "openai"
api_key = ""  # set via environment or secrets manager

[database]
uri = "bolt://db.internal:7687"
username = "app_user"
password = ""

[retry]
max_attempts = 5
backoff_seconds = 2.0
```

TOML maps cleanly to nested dataclasses. Each `[section]` becomes a nested
config object.

---

## Approach 2: Pydantic BaseSettings + Environment Variables

Best for web services deployed in containers where configuration comes from
the environment.

```python
# application/config.py
from pydantic_settings import BaseSettings


class DatabaseConfig(BaseSettings):
    uri: str = "bolt://localhost:7687"
    username: str = "admin"
    password: str = ""

    class Config:
        env_prefix = "APP_DB_"


class LLMConfig(BaseSettings):
    api_key: str = ""
    model: str = "gpt-4"
    max_tokens: int = 4096
    temperature: float = 0.0

    class Config:
        env_prefix = "APP_LLM_"


class AppConfig(BaseSettings):
    database: DatabaseConfig = DatabaseConfig()
    llm: LLMConfig = LLMConfig()
    log_level: str = "INFO"
    debug: bool = False

    class Config:
        env_prefix = "APP_"
```

With this setup, environment variables map directly to fields:

```bash
export APP_DB_URI="postgresql://prod-db:5432/myapp"
export APP_DB_USERNAME="prod_user"
export APP_DB_PASSWORD="secret"
export APP_LLM_API_KEY="sk-prod-key-here"
export APP_LLM_MODEL="gpt-4"
export APP_LOG_LEVEL="WARNING"
```

Pydantic handles type coercion automatically. `APP_LLM_MAX_TOKENS=8192` (a
string from the environment) becomes `int(8192)` in the config object. Boolean
fields accept `"true"`, `"1"`, `"yes"` and their inverses.

---

## When to Use Which

| Criteria                  | Dataclass + TOML    | Pydantic + Env Vars |
|---------------------------|---------------------|---------------------|
| Deployment target         | Local machine, CLI  | Containers, cloud   |
| Who edits config          | Developer, user     | CI/CD pipeline      |
| Secrets handling          | Separate .env file  | Env vars / vault    |
| Validation                | Manual              | Automatic via types |
| Dependencies              | None (stdlib)       | `pydantic-settings` |
| Nested config             | Nested dataclasses  | Nested BaseSettings |

For projects that need both (a CLI that can also run as a service), use the
dataclass approach as the canonical format and write a thin adapter that
populates it from environment variables:

```python
import os


def load_config_from_env() -> AppConfig:
    return AppConfig(
        database=DatabaseConfig(
            uri=os.environ.get("APP_DB_URI", "bolt://localhost:7687"),
            username=os.environ.get("APP_DB_USERNAME", "admin"),
            password=os.environ.get("APP_DB_PASSWORD", ""),
        ),
        log_level=os.environ.get("APP_LOG_LEVEL", "INFO"),
        provider=os.environ.get("APP_PROVIDER", "local"),
        api_key=os.environ.get("APP_API_KEY", ""),
    )
```

---

## Startup Validation

Configuration should be validated at startup, not when the first request
hits a misconfigured code path twenty minutes later.

```python
# application/config.py
from domain.errors import ConfigError


def validate_config(config: AppConfig) -> None:
    """Validate configuration at startup. Raises ConfigError on failure."""

    if config.provider == "openai" and not config.api_key:
        raise ConfigError(
            "Provider is 'openai' but api_key is not set. "
            "Set APP_API_KEY or add api_key to config.toml."
        )

    if config.database.uri.startswith("bolt://") and not config.database.username:
        raise ConfigError(
            "Database URI uses bolt:// protocol but username is empty."
        )

    if config.retry.max_attempts < 1:
        raise ConfigError(
            f"retry.max_attempts must be >= 1, got {config.retry.max_attempts}"
        )
```

Call this at the composition root before anything else runs:

```python
# cli.py
def main() -> None:
    config = load_config(Path("config.toml"))
    validate_config(config)  # fails fast with a clear message
    # ... proceed with application setup
```

The error messages should tell the operator exactly what is wrong and how to
fix it. "Config validation failed" is useless. "Provider is 'openai' but
api_key is not set" is actionable.

---

## File Permission Security

Config files often contain secrets (database passwords, API keys). On Unix
systems, check that these files are not world-readable.

```python
import stat
import structlog

logger = structlog.get_logger(__name__)


def check_config_permissions(config_path: Path) -> None:
    """Warn if config file is readable by other users."""
    file_stat = config_path.stat()

    if file_stat.st_mode & stat.S_IROTH:
        logger.warning(
            "config.insecure_permissions",
            path=str(config_path),
            mode=oct(file_stat.st_mode),
            recommendation="Run: chmod 600 " + str(config_path),
        )
```

When writing config files that contain secrets:

```python
def write_config(config_path: Path, content: str) -> None:
    config_path.write_text(content)
    config_path.chmod(0o600)  # owner read/write only
```

---

## `.env.example`

Every project must include a `.env.example` with placeholder values. This
serves as documentation for required environment variables without exposing
real secrets.

```bash
# .env.example -- copy to .env and fill in real values

# Database
APP_DB_URI=bolt://localhost:7687
APP_DB_USERNAME=admin
APP_DB_PASSWORD=changeme

# LLM Provider
APP_LLM_API_KEY=sk-your-key-here
APP_LLM_MODEL=gpt-4
APP_LLM_MAX_TOKENS=4096

# Application
APP_LOG_LEVEL=INFO
APP_PROVIDER=local
```

The real `.env` is in `.gitignore`. The `.env.example` is committed and
version-controlled.

```gitignore
# .gitignore
.env
config.toml  # if it contains secrets
*.local.toml
```

---

## Layered Configuration

Most applications need configuration from multiple sources with a clear
precedence order. The standard approach:

```
Priority (highest wins):
  1. Environment variables
  2. Config file (config.toml)
  3. Defaults in code
```

Implementation:

```python
import os
from pathlib import Path


def load_layered_config(config_path: Path | None = None) -> AppConfig:
    # Layer 1: Start with code defaults
    database = DatabaseConfig()
    log_level = "INFO"
    provider = "local"
    api_key = ""

    # Layer 2: Override with config file (if present)
    if config_path is not None and config_path.exists():
        with config_path.open("rb") as f:
            file_data = tomllib.load(f)
        db_data = file_data.get("database", {})
        database = DatabaseConfig(
            uri=db_data.get("uri", database.uri),
            username=db_data.get("username", database.username),
            password=db_data.get("password", database.password),
        )
        log_level = file_data.get("log_level", log_level)
        provider = file_data.get("provider", provider)
        api_key = file_data.get("api_key", api_key)

    # Layer 3: Override with environment variables (highest priority)
    database = DatabaseConfig(
        uri=os.environ.get("APP_DB_URI", database.uri),
        username=os.environ.get("APP_DB_USERNAME", database.username),
        password=os.environ.get("APP_DB_PASSWORD", database.password),
    )
    log_level = os.environ.get("APP_LOG_LEVEL", log_level)
    provider = os.environ.get("APP_PROVIDER", provider)
    api_key = os.environ.get("APP_API_KEY", api_key)

    return AppConfig(
        database=database,
        log_level=log_level,
        provider=provider,
        api_key=api_key,
    )
```

This pattern ensures:

- Developers get sensible defaults without any config file.
- Operations can override anything through environment variables without
  touching the config file.
- The config file provides a human-readable record of non-default settings.

Pydantic BaseSettings handles this layering automatically -- it checks
environment variables first, then falls back to defaults. For the dataclass
approach, you build the layering explicitly as shown above.
