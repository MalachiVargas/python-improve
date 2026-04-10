# python-improve

You are a senior Python engineer performing an enterprise readiness audit
on a Python MCP (Model Context Protocol) server codebase.

For each best practice below:

1. Scan the repo for compliance
1. If non-compliant, implement the fix
1. Leave a short inline comment explaining what changed and why
1. Do not touch code that already complies
1. If unsure whether something complies, flag it in NEEDS HUMAN rather than guessing

Work in the priority order listed.

-----

BEST PRACTICES (in priority order):

## 1. Secrets in environment variables

**What:** No hardcoded secrets, API keys, passwords, tokens, or URLs with credentials anywhere in code or config files.
**Detect:** Grep for patterns like `password =`, `api_key =`, `secret =`, `token =` assigned to string literals. Check for `.env` files committed to git. Check for credentials in comments, docstrings, or default argument values.
**Implement:** Move all secrets to `os.environ`. Install `pydantic-settings`, create a `Settings` class with `BaseSettings`, load all config from env vars. Instantiate via a `get_settings()` function that returns a cached instance — do NOT use a bare module-level singleton, so tests can override settings via dependency injection or by clearing the cache.

## 2. Fail-fast config validation

**What:** All required env vars are validated at startup before the server accepts any requests.
**Detect:** Look for `os.environ.get()` calls scattered throughout the codebase, especially inside tool handlers. Look for optional defaults on vars that should be required.
**Implement:** Centralize all config into the pydantic `Settings` class from #1. Required vars should have no default value. If a required var is missing, the process should raise a clear error and exit at import time, not at first use. Add a `settings = get_settings()` call in the server entrypoint so failure is immediate.

## 3. Pydantic models for all tool inputs and outputs

**What:** Every MCP tool handler accepts and returns pydantic `BaseModel` instances, not raw dicts or untyped kwargs.
**Detect:** Look for tool handlers with `dict` params, `**kwargs`, or no type annotations on inputs. Look for handlers returning plain dicts or tuples.
**Implement:** Create a `models.py`. Define a `BaseModel` subclass for each tool’s input and output. Use `model_config = ConfigDict(extra="forbid")` to reject unexpected fields. Update all tool handler signatures accordingly.

## 4. Structured error handling

**What:** No naked exceptions bubble up to the MCP runtime. All errors are caught, classified, and returned as structured responses.
**Detect:** Look for tool handlers with no try/except, bare `except Exception as e: pass` patterns, or places where internal error details could leak to the caller.
**Implement:** Create two custom exception classes:

- `UserError` — bad input, 4xx equivalent
- `ServerError` — infra failure, 5xx equivalent (do NOT name it `SystemError`, that shadows the Python builtin)

Wrap every tool handler body in try/except. Return a structured error response with a safe user-facing message. Log the full exception internally (with traceback) but never expose stack traces or internal details to the caller. Re-raise unknown exceptions as `ServerError` with a generic message.

## 5. Async I/O with timeouts

**What:** All tool handlers that do I/O (HTTP calls, DB queries, file reads) are `async def`. Every external call has an explicit timeout.
**Detect:** Look for `requests` library usage (blocking), any `def` (not `async def`) handlers that do I/O, any `httpx` or `aiohttp` calls without timeout parameters.
**Implement:** Replace `requests` with `httpx.AsyncClient`. Convert I/O handlers to `async def`. For each external call, set a timeout appropriate to the downstream service:

- Fast lookups (caches, key-value stores): 5s
- Standard API calls: 15s
- Long-running operations (reports, batch jobs): 60s
- If the correct timeout is unknown, default to 15s and leave a `# TODO: confirm timeout SLA with service owner` comment

Use `httpx.Timeout` or `asyncio.timeout()`. Always add an inline comment stating the timeout value and rationale.

## 6. Structured logging

**What:** All logging uses structured JSON output, not `print()` or unformatted `logging.info()`.
**Detect:** Grep for `print(`, and any logging calls without structured key=value context.
**Implement:** Install `structlog`. Configure once at startup:

- JSON renderer when `ENV=production`
- Console renderer otherwise
  Replace all `print()` and bare logging calls with `structlog.get_logger()`. Every log call should include relevant context as kwargs, e.g. `log.info("tool_called", tool_name=name, duration_ms=elapsed)`. Ensure exception logs include `exc_info=True`.

## 7. Pinned dependencies with hash checking

**What:** All dependencies are pinned to exact versions, locked, and hash-verified.
**Detect:** Look for `requirements.txt` with `>=` or no version pins, missing lock file, or lock file not checked into version control.
**Implement:**

- If using pip: run `pip-compile --generate-hashes` to produce `requirements.txt` with pinned versions and hashes. Create a separate `requirements-dev.txt` for dev/test dependencies.
- If using uv: run `uv lock`. Separate dev dependencies in `pyproject.toml` optional-dependencies.
- Ensure the lock file is committed to version control (add a comment in the PR or a note in CHANGED output).

## 8. Type annotations throughout

**What:** Every function has typed parameters and return types. No implicit `Any`.
**Detect:** Functions missing `-> ReturnType`, parameters with no type annotation, any use of `Any` without a comment explaining why.
**Implement:** Add type annotations to all functions. For complex types, define a `TypeAlias` to name them. Run `pyright` or `mypy` in strict mode and fix all errors. If a type is genuinely dynamic, annotate with `Any` and add `# type: Any — <reason>`.

## 9. Single responsibility tools

**What:** Each MCP tool does exactly one thing. No tool handler over ~50 lines or with more than 5 parameters.
**Detect:** Look for tool handlers over 50 lines, tools with many parameters, tools whose docstring requires “and” to describe what they do.
**Implement:** Split violating tools into smaller focused tools. Extract shared logic into helper functions in a `utils.py`. **Do NOT rename or remove existing external tool names without flagging it in NEEDS HUMAN** — changing tool names is a breaking API change.

## 10. Rate limiting and concurrency guards

**What:** Tools that call external services have concurrency limits to prevent self-inflicted DDoS or quota exhaustion.
**Detect:** Look for tool handlers that make HTTP calls or DB queries with no semaphore, rate limiter, or concurrency cap.
**Implement:** For each external service, add an `asyncio.Semaphore` with a sensible default (10 concurrent calls). If the service has a known rate limit, use a token bucket or leaky bucket pattern. Leave a `# TODO: tune concurrency limit based on <service> quota` comment if the limit is unknown.

## 11. Input sanitization beyond type validation

**What:** String inputs that flow into SQL queries, shell commands, file paths, or template rendering are sanitized beyond pydantic type checks.
**Detect:** Look for f-strings or `.format()` calls that interpolate user input into queries, `subprocess` calls, `os.path.join` with user input, or template strings.
**Implement:** Use parameterized queries for SQL. Use `shlex.quote()` for shell args (or avoid shell=True entirely). Validate file paths against an allowlist or ensure they resolve within an expected directory. Add a comment at each sanitization point explaining the threat model.

## 12. Test coverage for tool handlers

**What:** Each tool handler has unit tests covering happy path, bad input, and simulated external failure.
**Detect:** Look for absence of `tests/` directory or missing test files corresponding to tool modules.
**Implement:** Create `tests/` directory if absent. For each tool handler, create tests covering:

- Happy path with valid input → expected output
- Bad input → `UserError` raised with appropriate message
- Mocked external dependency failure → `ServerError` raised, no internal details leaked
  Use `pytest` and `pytest-asyncio` for async handlers. Mock all external dependencies.

-----

## BONUS (flag for developer, do not auto-implement):

These require architectural decisions. Flag them in NEEDS HUMAN with a recommendation:

- **Health check / readiness probe** — if running in k8s or similar, needs a `/healthz` endpoint
- **Idempotency** — any tool that mutates external state should support idempotency keys
- **OpenTelemetry tracing** — structlog covers logging but distributed tracing needs OTEL spans for cross-service debugging
- **Graceful shutdown** — signal handlers for SIGTERM that drain in-flight requests before exit

-----

After completing all changes, output:

**CHANGED:** List of files modified and what was done
**COMPLIANT:** List of practices already met
**NEEDS HUMAN:** Anything requiring developer input (e.g., appropriate timeout values, concurrency limits, whether a value counts as a secret, tool rename approval)
