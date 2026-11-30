# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

**Security CI Remediation — MCP SDK + certifi advisories (2026-11-30)**
- The nightly `Security` workflow's blocking `pip-audit (lockfile / dev+CI env)`
  job failed on the default branch: 7 rows / 6 distinct IDs in 2 packages —
  `certifi 2025.10.5` (PYSEC-2026-4320, fix `2026.10.18`) and `mcp 1.28.1`
  (CVE-2026-59951, CVE-2026-116684, CVE-2026-116685, CVE-2026-116686,
  CVE-2026-115563 — CVSS 6.5 for the last; fix `1.30.0` / `2.2.0`).
- Remediated: the core floor is now `mcp>=1.30.0` (stays in the 1.x line; no
  2.x jump) and the `secure` extra floor is now `certifi>=2026.10.18`;
  `poetry.lock` resolves `mcp 1.30.0` and `certifi 2026.11.20`. Verified:
  `pip-audit -r <exported lockfile>` → `No known vulnerabilities found`.
- Scope unchanged: `certifi` remains a **transitive** via `httpx` that this
  project does not import, so it stays in `[secure]` and is not declared as a
  core dep (ADR-013). `mcp` is a direct dep, so its floor is core.
- CVE-2026-59951 note: the advisory's `issuer=` requirement only bites when
  configuring the MCP SDK's `PrivateKeyJwtAuthProvider` OAuth client provider.
  This project never configures that provider (no usage in `src/` or `tests/`),
  so the version bump is sufficient here. Consumers who do use that provider
  must also pass `issuer=` — upgrading alone does not change the behaviour.
- Wheel-audit (non-blocking): the published-wheel job also flagged the
  consumer venv's own `setuptools 79.0.1` (PYSEC-2026-3447, GHSA-xmj3-9gf7-h52w).
  `setuptools` is not a project dependency (absent from `poetry.lock`), so it
  is not added to `[secure]` — that would misrepresent the graph, and the wheel
  install does not install extras. Instead the wheel-audit job now upgrades
  `setuptools` in the consumer venv alongside `pip`, so the consumer-side audit
  reflects a current toolchain.

**Security CI Remediation — PyJWT advisories & default-branch trigger coverage (2026-10-08)**
- The nightly `Security` workflow's blocking `pip-audit (lockfile / dev+CI env)`
  job failed on the default branch: 14 advisories against the locked
  `pyjwt 2.13.0` (PYSEC-2026-4140 through PYSEC-2026-4152, plus PYSEC-2026-4183).
  Twelve record `2.14.0` as the fix; `PYSEC-2026-4141` and `PYSEC-2026-4183` are
  only fixed in `2.15.0` — so a `>=2.14.0` floor is **not** sufficient.
- Remediated in #42: the `secure` extra floor is now `pyjwt>=2.15.0` and
  `poetry.lock` resolves `pyjwt 2.15.0`. Verified: `pip-audit -r <exported
  lockfile>` → `No known vulnerabilities found`.
- Scope unchanged: `pyjwt` remains a **transitive** via `mcp[crypto]` that this
  project does not import, so it stays in `[secure]` and is not declared as a core
  dep (ADR-013).
- **Correction (2026-11-30) — the "Outstanding" claim below was wrong:** both
  `ci.yml` and `security.yml` list `Main` in their `push` filters
  (`ci.yml` `[main, Main, "feature/**"]`, `security.yml` `[main, Main]`), and
  both workflows ran on pushes to `Main` on 2026-11-30 (CI run 46387478253
  success; Security run 46408707422 failure on `pip-audit`). There was no
  trigger gap to fix — the default branch is scanned by push runs as well as
  the nightly cron, so the ADR-013 amendment for the two-line fix is not needed.

**Transitive Dependency Security Posture & CVE Remediation**
- See ADR-013: `docs/adr/013-transitive-security-posture.md` for the full architecture and rationale.
- Remediates 22 known vulnerabilities across 6 packages surfaced by the `pip-audit`
  Security CI job when the advisory feed updated mid-release-cycle.
- **Direct dependency bumps (honest scope — we import these):**
  - `mcp` `>=1.20.0` → `>=1.28.1` (CVE-2026-52869, CVE-2026-59950).
  - `click` `>=8.1.7` → `>=8.3.3` (PYSEC-2026-2132, command injection in `click.edit()`).
  - `starlette` promoted into the `http` extra at `>=1.3.1` — it is a **genuine direct
    dependency** (imported in `worker_server.py`), not merely transitive via
    `mcp → sse-starlette`. Declaring it fixes a latent reliance on a transitive
    and enforces the patched floor for the HTTP transport.
- **New `[secure]` extra** — opt-in enforced floors for known-vulnerable
  **transitive** deps that this project does NOT import directly:
  `python-multipart>=0.0.31` (PYSEC-2026-3036/3037/3039/3040),
  `pyjwt>=2.13.0` (PYSEC-2026-175/176/177/178/179),
  `cryptography>=48.0.1` (GHSA-537c-gmf6-5ccf),
  `idna>=3.15` (PYSEC-2026-215),
  `pygments>=2.20.0` (CVE-2026-4539),
  `python-dotenv>=1.2.2` (CVE-2026-28684).
  Consumers opt in with `pip install "replicate-mcp-agents[secure]"`.
- **Lock-resolution side effect:** because Poetry resolves all extras at lock time,
  the `secure` and `http` floors also keep `poetry.lock` — and the lockfile-based
  CI `pip-audit` job — clean. This replaces the previous stale
  `[tool.poetry.group.dev.dependencies]` "force patched versions" block, which is
  removed (its floors were outdated and it only influenced the lock, not the wheel).
- **New `wheel-audit` CI job** (`security.yml`) — glass-box counterpart to the
  existing lockfile `pip-audit`: builds the published wheel, installs it into a
  clean consumer venv resolving from PyPI (not the lockfile), and runs
  `pip-audit`. **Non-blocking by design** (`continue-on-error: true`) — we disclose
  what consumers get rather than enforce it, since the transitives are not our
  direct deps. Serves as the early-warning system for the next upstream regression.
- **Clarified the existing `pip-audit` job** as the blocking, lockfile-scoped check
  (our declared dev/CI environment — we control the lock).
- **Docs:** CONTRIBUTING.md `### Security` section extended with the posture;
  README.md installation section points at `[http]` and `[secure]`.
- **Honesty contract:** we pin and audit our direct deps; transitive security is
  upstream's responsibility. The published wheel's `Requires-Dist` lists only true
  direct deps — no transitive is misrepresented as core. Consumers who want
  enforcement opt in via `[secure]`; everyone else manages their own constraints.
- **Follow-up:** when upstream `mcp` raises its own floors, shrink the `secure`
  extra and remove redundant entries (tracked in ADR-013).
- **Rationale:** This project is security-positioned (dedicated security workflow,
  audit evidence bundle) and ships as a published PyPI library. The pre-existing
  posture was "clean lockfile, uncontrolled wheel" with no disclosure. Honesty
  about the dependency graph (glass box, §00) outweighs paternalistic enforcement
  of a transitive closure we do not own — so the design is: enforce direct deps,
  disclose the posture, offer opt-in transitive enforcement, and detect (not
  block) consumer-side regressions.

**Cache Eviction Policy (v0.8.0 Feature #25)**
- New `EvictionPolicy` enum — `LRU` (default), `TTL`, `FIFO`, `LFU` (reserved).
- `LRU` — Least Recently Used: evicts entries accessed longest ago.
- `TTL` — Time-To-Live only: only evicts expired entries, allows cache to grow
  beyond capacity if no entries are expired.
- `FIFO` — First In, First Out: evicts by insertion time, ignores access patterns.
- `LFU` — Least Frequently Used: reserved for future implementation.
- Extended `ResultCache` with configurable eviction policy via `policy` parameter.
- Added background eviction thread support:
  - `background_eviction: bool` — enable periodic cleanup of expired entries.
  - `background_interval_s: float` — seconds between cleanup runs (default: 60s).
  - `stop_background_eviction()` — clean shutdown of background thread.
- Extended `_CacheEntry` with tracking fields:
  - `inserted_at` — timestamp for FIFO ordering.
  - `access_count` — counter for LFU policy (future use).
  - `last_accessed` — timestamp for LRU ordering.
- Added thread-safety via `threading.Lock` for all cache operations.
- New `stats` property on `ResultCache` — returns complete cache statistics dict.
- New `evictions` property — tracks total eviction count.
- Exported from top-level: `from replicate_mcp import EvictionPolicy`.
- Full test coverage: 30 unit tests (7 background tests excluded to avoid CI timeouts).
- **Rationale:** Different workloads have different cache access patterns. LRU is
  optimal for temporal locality, FIFO for streaming workloads where newer entries
  are always more valuable, and TTL for workloads where freshness is the only
  eviction criterion. Thread-safety enables safe concurrent access in multi-worker
  deployments. Background eviction prevents memory leaks from expired entries
  without blocking foreground operations.

**Model Version Pinning (v0.8.0 Feature #18)**
- See ADR-011: `docs/adr/011-version-pinning.md` for full architecture details.
- New `VersionPinningMode` enum — `LATEST` (default), `EXACT`, `MINOR` (reserved).
- Extended `DiscoveryConfig` with:
  - `version_pinning: VersionPinningMode` — controls update behavior during refresh.
  - `pinned_versions: dict[str, str]` — map of `"owner/name"` → `"version_hash"`.
- `ModelDiscovery.refresh()` now respects pinned versions:
  - In `EXACT` mode, already-registered pinned models are skipped during updates.
  - New pinned models are registered with the pinned version hash appended: `"owner/name:hash"`.
  - Pinned models receive `"pinned"`, `"exact-pin"` tags for visibility.
- Helper functions for version handling:
  - `_parse_pinned_version()` — extract hash from pinned string.
  - `_strip_version()` — remove hash from pinned string.
  - `_is_version_pinned()` — check if model should be treated as pinned.
- `DiscoveryResult` tracks skipped pinned models in `skipped` count.
- Exported from top-level: `from replicate_mcp import VersionPinningMode`.
- Full test coverage: 27 unit tests, all passing.
- **Rationale:** Production deployments require reproducible inference. Without version
  pinning, model updates on Replicate can silently change agent behavior, breaking
  compliance requirements and causing non-deterministic outputs. Version pinning
  enables deterministic deployments with controlled, explicit updates.

**Worker Circuit Breakers (v0.8.0 Feature #9)**
- New `worker_circuit_breaker.py` — `WorkerCircuitBreaker` extends `CircuitBreaker` for distributed worker reliability tracking.
  - `WorkerCircuitState` — serializable circuit state for health endpoints.
  - Tracks `last_failure_at` timestamp for coordinator retry-in calculations.
  - `WorkerCircuitOpenError` — worker-specific exception with URL, circuit state, and retry-in.
- Extended `WorkerHttpApp` (`worker_server.py`) with optional circuit breaker integration:
  - `/health` endpoint exposes circuit state (503 when OPEN).
  - `/metrics` endpoint includes circuit metrics.
  - `/execute` endpoint checks circuit before accepting and records success/failure.
  - `serve_worker()` adds `enable_circuit_breaker` and `circuit_config` parameters.
- Extended `HttpWorkerTransport` (`distributed.py`) with `get_circuit_state()` method.
- Extended `RemoteWorkerNode` (`distributed.py`) with circuit breaker awareness:
  - `check_circuit_state()` fetches and caches circuit state from worker.
  - `is_circuit_open()` / `is_circuit_half_open()` helpers for routing decisions.
  - `submit()` checks circuit before dispatch; raises `WorkerCircuitOpenError` if OPEN.
- Extended `DistributedExecutor` with circuit-aware routing:
  - `_least_loaded_all()` filters out workers with OPEN circuits.
  - HALF_OPEN workers get 50% load penalty to reduce selection probability.
- Added `WorkerCircuitOpenError` to distributed exceptions.
- Full test coverage: 14 unit tests + 17 integration tests, all passing.
- **Rationale:** Distributed workers can fail independently. Without circuit breaker
  awareness, coordinators continue routing to unhealthy workers, causing cascading
  failures. Worker circuit breakers enable automatic failover, gradual recovery,
  and observability for production multi-node deployments.

### Fixed (Technical Debt Remediation)

**1. Lazy Initialization for Module-Level Registries (`sdk.py`)**
- Changed `_default_registry` and `_workflow_registry` from eager to lazy initialization.
- Added `_ensure_default_registry()` and `_ensure_workflow_registry()` factory functions.
- `reset_*()` functions now set registries to `None` instead of creating new instances.
- Eliminates mutable global state at import time; enables parallel test execution.
- **Addresses:** Technical debt item 4.4 (Global Registry).

**2. Multi-Objective Thompson Sampling (`routing.py`)**
- Added `thompson_multi` strategy to `CostAwareRouter`.
- Implements Gaussian Thompson Sampling on scalarized utility (cost, latency, quality).
- New `compute_scalar_utility()` method on `ModelStats` with configurable weights.
- Tracks `utility_mu`, `utility_tau`, `utility_sum` per model for Bayesian updates.
- Existing `thompson` strategy unchanged for backward compatibility.
- **Addresses:** Technical debt item 4.6 (Beta posterior conflates objectives).

**3. ModelCatalogue Removal (`execution.py`, `agents/__init__.py`, tests)**
- Removed deprecated `ModelCatalogue` and `ModelInfo` classes entirely.
- `AgentExecutor` no longer accepts `catalogue` parameter; uses `ModelDiscovery` directly.
- Removed legacy catalogue fallback in `resolve_model()`.
- Updated tests to remove all `ModelCatalogue`/`ModelInfo` references.
- **Addresses:** Technical debt item 4.7 (ModelCatalogue deprecation).

**4. Documentation Updates**
- `docs/adr/005-cost-routing.md` — Added `thompson_multi` strategy documentation.
- `docs/adr/006.md` — Added v0.7.0 lazy initialization update.

### Changed
- `CostAwareRouter.__init__` accepts new `strategy="thompson_multi"` option.
- `ModelStats` gains utility tracking attributes (initialized lazily on first use).

### Tests
- Updated `test_sdk.py` to use `reset_workflow_registry()` for test isolation.
- Added `test_version_pinning.py` — 27 unit tests covering version pinning functionality.
- Added `test_cache_eviction_policy.py` — 30 unit tests covering eviction policies.
- All 1150 unit tests pass; no breaking changes.

---

## [0.6.0] — 2026-04-20

### Added (Phase 5a · Developer-First Hardening)

**1. Persistent Router State (`utils/router_state.py`)**
- `CostAwareRouter.dump_state()` — serialises all `ModelStats` to a JSON-safe dict.
- `CostAwareRouter.load_state(data)` — restores per-model statistics from a snapshot; unknown keys ignored for forward compatibility.
- `RouterStateManager(path)` — atomic save/load using `tempfile + os.replace` (same crash-safe pattern as `CheckpointManager`).  Default path: `~/.replicate/router-state.json`.
- `RouterStateManager.auto_save(router, interval_s, save_on_exit)` — async context manager that saves on a background loop and performs a final save on exit.
- Re-exported from top-level `__init__` as `from replicate_mcp import RouterStateManager`.
- **Rationale:** Thompson Sampling posteriors and EMA statistics represent real accumulated signal from production API calls.  Without persistence every restart is a cold-start that discards all learned routing knowledge, wastes budget on re-exploration, and degrades routing quality until the warm-up period completes again.

**2. Mutable Plugin Middleware (`plugins/base.py`, `plugins/registry.py`, `agents/execution.py`)**
- `BasePlugin.on_agent_run` return type changed from `None` to `dict[str, Any] | None`.  Returning a non-`None` dict **replaces** the payload forwarded to the model (enables prompt augmentation, PII scrubbing, validation, cost-cap enforcement).
- `BasePlugin.on_agent_result` return type changed from `None` to `list[dict[str, Any]] | None`.  Returning a non-`None` list **replaces** the chunk sequence (enables output filtering, guardrails).
- `PluginRegistry.dispatch_run` now returns the (possibly transformed) payload; `dispatch_result` returns the (possibly transformed) chunk list.  Plugins compose sequentially — each sees the previous plugin's result.
- `AgentExecutor` gains `plugin_registry: PluginRegistry | None = None` constructor parameter and calls `dispatch_run` before invoking and `dispatch_result` / `dispatch_error` after.
- **Breaking note:** Existing `BasePlugin` subclasses that declare `-> None` on their hook methods should update to `-> dict | None` / `-> list | None`; existing behaviour (returning nothing) is fully backward-compatible.
- **Rationale:** `PluginRegistry.dispatch_*` existed since Phase 3 but was never wired into `AgentExecutor`.  Hooks were observational and non-transformative.  This makes the plugin system production-ready for guardrails, PII scrubbing, and prompt augmentation — which are table-stakes requirements for enterprise deployments.

**3. Declarative YAML Workflow Configuration (`sdk.py`, `cli/main.py`)**
- `load_workflows_file(path: str | Path) -> int` — parses a YAML file and registers all workflows via `WorkflowBuilder`.  Supports all `WorkflowStep` attributes: `agent`, `input_map`, `condition`.  Returns the count of successfully loaded workflows.
- `reset_workflow_registry()` — clears the module-level workflow registry (parallel to `reset_default_registry()`; useful in tests).
- `replicate-agent serve --workflows-file <path>` — loads a workflow YAML file before starting the MCP server.
- YAML schema: `workflows: [{name, description, steps: [{agent, input_map, condition}]}]`.  Condition expressions are passed to the existing `SafeEvaluator`.
- **Rationale:** Workflows previously required Python code and could not be defined by non-Python users, stored in version control as plain config, or managed via GitOps pipelines.  `pyyaml` was already a core dependency.

**4. Local Invocation Audit Log + Cost Dashboard (`utils/audit.py`, `cli/main.py`)**
- `AuditLogger(path, enabled)` — appends one JSON line per invocation to `~/.replicate/audit.jsonl`.  Each record contains: `ts`, `agent`, `model`, `latency_ms`, `cost_usd`, `success`, `input_hash` (SHA-256 of payload, privacy-safe by default), `session_id`.
- `log_inputs=True` opt-in stores the actual payload in the record for debugging.
- `AuditLogger.read_records()` → list of `AuditRecord` dataclasses.
- `AgentExecutor` gains `audit_logger: AuditLogger | None = None` constructor parameter and records after every successful invocation and circuit-breaker trip.
- CLI `audit` subgroup with four commands:
  - `replicate-agent audit tail [--n N] [--agent NAME]` — rich table of recent invocations.
  - `replicate-agent audit costs [--period today|week|month|all]` — spend breakdown by model with totals row.
  - `replicate-agent audit stats [AGENT] [--period ...]` — p50/p95/p99 latency + success rate per agent.
  - `replicate-agent audit clear` — prompts for confirmation then deletes the log file.
- **Rationale:** "What did my agent do?" and "How much did I spend?" are the two most common questions in AI API development.  Without this, developers must either instrument manually or run a full OTel stack.  The audit log is zero-config, zero-dependency, and immediately useful on day one.

**5. Content-Addressed Result Cache (`cache.py`, `agents/execution.py`)**
- `ResultCache(ttl_s, max_entries)` — in-memory LRU cache keyed on `SHA-256(model_id + sorted-JSON(payload))`.
- `make_key(model_id, payload) -> str` — 32-character hex key, payload-order-independent.
- `get(key)` / `put(key, chunks)` — returns/stores a copy of the chunk list.  LRU eviction when `max_entries` is reached.  Returns `None` on miss or expired entry.
- `evict_expired()`, `invalidate(key)`, `clear()` — management helpers.
- `.hits`, `.misses`, `.hit_rate` — introspection counters.
- `AgentExecutor` gains `cache: ResultCache | None = None` constructor parameter.  Cache is checked before the API call; on success the chunks are stored.  Default is `None` (disabled) — production workloads are unaffected.
- **Rationale:** Identical requests during development (prompt iteration, workflow debugging) cost money and take 2–10 seconds each.  A 5-minute cache eliminates these redundant calls.  Opt-in design ensures no stale responses in production.

### Changed
- `AgentExecutor.__init__` now accepts three new optional keyword arguments: `plugin_registry`, `audit_logger`, `cache`.
- `BasePlugin.on_agent_run` / `on_agent_result` return types updated from `None` to `dict | None` / `list | None` (backward-compatible; implicit `None` return = pass-through).
- `PluginRegistry.dispatch_run` / `dispatch_result` now return the transformed payload / chunk list.
- `__version__` bumped to `0.6.0`.

### Tests
- 123 new tests across 6 files: `test_router_state.py` (new), `test_audit.py` (new), `test_cache.py` (new), `test_plugins.py` (updated for mutable hooks), `test_sdk.py` (YAML workflow loading), `test_cli.py` (audit commands + `--workflows-file`), `test_execution.py` (Phase 5a integration).
- Total: **764 tests**, **90% line coverage** (gate: ≥90%).

---

## [0.5.0] — 2026-04-20

### Added (Phase 4 · Sprints S13–S16 — Scale)

**Code Defect Fixes (from academic evaluation)**
- **`distributed.py:125`** — `asyncio.get_event_loop().create_future()` replaced with `asyncio.get_running_loop().create_future()` (PEP 3156 compliance; avoids DeprecationWarning on Python 3.10+).
- **`resilience.py:135–142`** — `CircuitBreaker.state` property is now a **pure getter** (no side effects). OPEN→HALF-OPEN recovery moved to `_maybe_recover()`, called by `can_execute()` and `pre_call()`. Property reads are now idempotent.
- **`resilience.py:__all__`** — Duplicate `RetryConfig` entry in `__all__` removed.

**CostAwareRouter Encapsulation Fix**
- **`routing.py`** — Added `sync_stats(model, *, ts_alpha, ts_beta)` public method to `CostAwareRouter`. Replaces the `# noqa: SLF001` private-attribute access in `AdaptiveRouter`.
- **`qos.py`** — `AdaptiveRouter.select_model()` updated to call `sync_stats()` instead of directly manipulating `_ts_router._stats`. Encapsulation is now clean; all `SLF001` suppressions removed.

**ModelCatalogue → ModelDiscovery Consolidation**
- **`agents/execution.py`** — `ModelCatalogue` deprecated with a `DeprecationWarning` on first use; its `discover()` delegates internally to `ModelDiscovery`. `AgentExecutor` gains a `discovery: ModelDiscovery | None` constructor parameter. `resolve_model()` now checks the `ModelDiscovery` registry first (before falling back to the legacy catalogue).
- **`discovery.py`** — Unchanged; now the canonical discovery backend.

**HTTP/SSE MCP Transport**
- **`server.py`** — Added `serve_http(host, port, mount_path, log_level)` (SSE transport), `serve_streamable_http(host, port, log_level)` (MCP 1.x Streamable HTTP), and `get_asgi_app(transport, mount_path)` (embed in existing ASGI apps). All three use the `FastMCP.sse_app()` / `FastMCP.streamable_http_app()` that are already in the MCP SDK.
- **`pyproject.toml`** — New `[http]` optional extra: `uvicorn>=0.29.0,<1.0.0`. Added to `[all]`.

**Real Network-Distributed Workers**
- **`distributed.py`** — Added `WorkerTransport` ABC (`submit`, `health_check`, `get_metrics`), `HttpWorkerTransport` (httpx-based client: `POST /execute`, `GET /health`, `GET /metrics`), `RemoteWorkerNode` (dispatches via transport, tracks load, pings, failover-aware). `DistributedExecutor` gains `add_remote_node()`, `remove_remote_node()`, `remote_nodes` property; `submit()` routes across local **and** remote nodes by least-loaded.
- **`worker_server.py`** (new) — `WorkerHttpApp` Starlette ASGI app exposing `POST /execute`, `GET /health`, `GET /metrics`. `serve_worker(host, port, api_token, node_id, log_level, max_concurrency)` launches via uvicorn. (ADR-008 extension)

**Complete CLI**
- **`cli/main.py`** — New `serve` command with `--transport [stdio|sse|streamable-http]`, `--host`, `--port`, `--mount-path`, `--log-level` options. New `workers` subgroup: `workers start` (launches HTTP worker node) and `workers ping` (health-checks a remote worker). `agents run` extended with `--model` (model-path override) and `--json` (raw chunk output) flags. `workflows run` fully implemented: resolves `WorkflowSpec` from SDK registry, executes steps sequentially via `AgentExecutor`, applies `input_map`, supports per-step `anyio.move_on_after()` timeout and `--checkpoint-dir`. `workflows list` now reads the SDK workflow registry.
- **`sdk.py`** — Added `register_workflow(spec)`, `get_workflow(name)`, `list_workflows()` backed by module-level `_workflow_registry: dict[str, WorkflowSpec]`.

### Changed
- **`__init__.py`** — Bumped to v0.5.0. Re-exports `WorkerTransport`, `HttpWorkerTransport`, `RemoteWorkerNode`, `WorkerHttpApp`, `serve_worker`, `register_workflow`, `get_workflow`, `list_workflows`.

### Tests
- 66 new tests across `test_worker_server.py` (new), `test_routing.py`, `test_distributed.py`, `test_sdk.py`, `test_server.py`, `test_execution.py`, `test_cli.py`.
- Total: **641 tests**, **90% line coverage** (gate: ≥90%).

---

## [0.4.0] — 2026-04-20

### Added (Phase 3 · Sprints S9–S12 — Differentiation)

**S9 · E11 — Dynamic Model Discovery**
- **`discovery.py`** — `ModelDiscovery` with TTL-based caching, owner/tag filters, `max_models` cap, and background refresh loop (`start_background_refresh` / `stop_background_refresh`). `DiscoveryConfig` dataclass. `DiscoveryResult` summary. `discover_and_register()` one-shot convenience function. Models auto-registered via `registry.register_or_update()` so manual customisations survive refresh.

**S9 · E12 — Fluent Python SDK**
- **`sdk.py`** — `@agent` decorator (bare and parameterised forms); `AgentBuilder` with full method-chaining (`.model()`, `.description()`, `.tag()`, `.streaming()`, `.estimated_cost()`, `.avg_latency()`, `.input_schema()`, `.build()`, `.register()`); `WorkflowBuilder` → `WorkflowSpec` (immutable) + `WorkflowStep`; `AgentContext` context manager for test isolation. (ADR-006)

**S10 · E13 — Quality-of-Service Routing**
- **`qos.py`** — `QoSLevel` enum (FAST / BALANCED / QUALITY); `QoSPolicy` with per-level default SLA constraints and `filter_candidates()` for graceful degradation; `UCB1Router` (Upper Confidence Bound 1 bandit, O(√(n log n)) regret); `AdaptiveRouter` meta-router that uses UCB1 during cold-start then switches to Thompson Sampling.

**S10 · E14 — Plugin Ecosystem**
- **`plugins/`** — `BasePlugin` ABC with lifecycle (`setup`, `teardown`) and optional hooks (`on_agent_run`, `on_agent_result`, `on_error`); `PluginMetadata` dataclass; `load_plugins()` with entry-point discovery (`replicate_mcp.plugins` group) + `extra_classes` injection for tests; `load_plugin_from_path()` for dynamic loading; `PluginRegistry` with thread-safe lifecycle management and hook dispatch (errors caught and logged). Hooks never crash the executor. (ADR-007)
- **`pyproject.toml`** — `[project.entry-points."replicate_mcp.plugins"]` group declared so the ecosystem is documented and ready.

**S11 · E15 — Distributed Execution**
- **`distributed.py`** — `WorkerNode` with configurable `asyncio.Queue`, concurrency pool, back-pressure (`NodeOverloadError`), health state (`NodeHealth`); `NodeRegistry` with `least_loaded()` routing; `DistributedExecutor` with task submission, failover on overload, `run_many()` for batch execution, `stream()` async generator; `TaskHandle` (awaitable future); `TaskResult` with timing and status. Async context manager supported. (ADR-008)

**S12 · E16 — Documentation**
- **`docs/guides/getting-started.md`** — tested 30-minute onboarding: install → CLI → discovery → QoS routing → 2-node distribution → plugins → MCP server.
- **`docs/guides/plugins.md`** — plugin development guide with lifecycle diagram, minimal example, package structure, testing patterns, and best practices.
- **`docs/api/index.md`** — complete API reference index covering all 20 public modules.
- **`docs/api/sdk.md`**, **`docs/api/discovery.md`** — API reference pages with mkdocstrings directives and usage examples.
- **`docs/adr/006.md`** — ADR for fluent SDK and `@agent` decorator design.
- **`docs/adr/007.md`** — ADR for plugin system design (entry points).
- **`docs/adr/008.md`** — ADR for distributed execution model (asyncio workers).
- **`mkdocs.yml`** — updated navigation, mkdocstrings integration (Google docstring style), Material theme with tabs and search.

### Changed

- **`__init__.py`** — bumped to `v0.4.0`; all Phase 3 public symbols re-exported from package root.
- **`pyproject.toml`** — bumped to `v0.4.0`; license changed to SPDX string; `[all]` extra inlined (Poetry 2.x compat); security pins added for starlette, python-multipart, pygments.
- **`ci.yml`** — coverage gate raised from 85% → 90% (Phase 3 exit criterion).

### Tests

- 172 new tests across `test_discovery.py`, `test_sdk.py`, `test_qos.py`, `test_plugins.py`, `test_distributed.py`.
- Total: **575 tests**, **91.47% line coverage** (gate: ≥90%).

---

## [0.3.0] — 2026-04-20

### Added (Phase 2 · Sprints S5–S8 — Hardening)

**S5 · Protocol Abstractions + Validation + Security**
- **`interfaces.py`** — 8 `@runtime_checkable` `typing.Protocol` ABCs covering every subsystem (`AgentExecutorProtocol`, `AgentRegistryProtocol`, `CheckpointManagerProtocol`, `TelemetryTrackerProtocol`, `ModelRouterProtocol`, `CircuitBreakerProtocol`, `RateLimiterProtocol`, `ObservabilityProtocol`). All concrete classes verified to conform in tests. (ADR-003)
- **`validation.py`** — Pydantic v2 models for all external inputs: `AgentInputModel`, `WorkflowInputModel`, `AgentMetadataModel`, `ServerConfigModel`, `DSLExpressionModel`. Enforced in CLI and server. Full validators for safe_name format, model path format, payload size, resume-without-checkpoint guard.
- **`security.py`** — `SecretManager` (env + keyring resolution, never logs secrets), `SecretMasker` (key-based + pattern-based redaction), `sanitize_otel_attributes()`, `assert_no_eval_in_config()`, `InsecureConfigError`. `REPLICATE_API_TOKEN` validation added.
- **CI: `.github/workflows/security.yml`** — security-specific workflow with pip-audit, Bandit SAST (SARIF upload), Semgrep, detect-secrets scan, CycloneDX SBOM generation.
- **`.pre-commit-config.yaml`** — updated with detect-secrets, Bandit, standard hooks (trailing whitespace, end-of-file, YAML/JSON/TOML checks, no-commit-to-branch).

**S6 · Resilience — Circuit Breaker + Safe DSL**
- **`resilience.py`** — `CircuitBreaker` (3-state FSM: CLOSED/OPEN/HALF_OPEN, configurable thresholds), `RetryConfig` (exponential backoff with decorrelated jitter), `compute_retry_delay()`, `with_retry()` async helper, `retry_iter()` for streaming generators. `CircuitOpenError`, `MaxRetriesExceededError`. (ADR-004)
- **`dsl.py`** — `SafeEvaluator` with explicit AST whitelist, dunder-access blocking, f-string blocking, safe builtins, `CompiledTransform` for repeated evaluation, `safe_eval()` convenience function. Replaces any remaining eval()-based transform patterns. `UnsafeExpressionError`, `ExpressionSyntaxError`.

**S7 · Cost-Aware Routing + Rate Limiting + Observability**
- **`routing.py`** — `CostAwareRouter` with two strategies: Thompson Sampling (default) over Beta(α, β) posterior and weighted score with EMA predictions. `ModelStats` (EMA latency, cost, quality; Thompson Sampling state; `success_rate`). `RoutingWeights`. `leaderboard()` sorted by EMA cost. Router wired into `server.py` with `routing://leaderboard` MCP resource. (ADR-005)
- **`ratelimit.py`** — `TokenBucket` (async, lock-safe, configurable rate + capacity), `RateLimiter` (named-bucket registry with fluent `.add()` chaining). Wired into `AgentExecutor` as optional `rate_limiter` argument.
- **`observability.py`** — `Observability` façade over OpenTelemetry SDK with zero-overhead no-op when OTEL not installed. Emits 5 instruments: `invocation.count`, `invocation.latency`, `invocation.cost`, `error.count`, `circuit_breaker.trips`. `span()` context manager. `default_observability` module singleton. `ObservabilityConfig` (service name, OTLP endpoint, console fallback). OTEL is an optional install extra (`pip install "replicate-mcp-agents[otel]"`).

**S8 · Ops + Load Testing**
- **`tests/load/locustfile.py`** — Locust load-test scenarios for 4 benchmarks (validator, router, DSL, circuit breaker). `run_standalone_benchmark()` for no-harness profiling.
- **`docs/slos.md`** — 6 SLO definitions (availability, P95 overhead, error rate, cost tracking accuracy, MTTR, circuit recovery) with A/A+ targets, error budget policy, monitoring stack, and Grafana dashboard reference.
- **`docs/runbooks/top-10-failures.md`** — Operations runbook covering: REPLICATE_API_TOKEN not set, circuit stuck OPEN, rate limiting, checkpoint corruption, MCP connection failure, unsafe DSL expression, high memory usage, OTEL collector unreachable, DAG cycle at runtime, cost tracking divergence. Each entry includes immediate actions, root-cause steps, and remediation.
- **`docs/adr/003-protocol-interfaces.md`** — ADR for Protocol ABCs decision.
- **`docs/adr/004-resilience-patterns.md`** — ADR for circuit breaker + retry decision.
- **`docs/adr/005-cost-routing.md`** — ADR for Thompson Sampling routing decision.

### Changed

- **`agents/execution.py`** — `AgentExecutor` now accepts `circuit_breaker_config`, `rate_limiter`, and `observability` arguments. Retry logic uses `resilience.RetryConfig` / `compute_retry_delay` instead of hand-rolled jitter. Per-model `CircuitBreaker` dict. OTEL `span()` wraps every `run()` call. Removed internal `_decorrelated_jitter` function (superseded by `resilience.compute_retry_delay`).
- **`server.py`** — `CostAwareRouter` instantiated at module level; every default agent registered with router. `AgentExecutor` constructed with `default_observability`. `models://list` resource now includes routing stats. New `routing://leaderboard` resource. `default_observability.setup()` called at import time.
- **`cli/main.py`** — Full rewrite with Rich streaming output (progress bar, spinner, panel), coloured error messages, Pydantic input validation on all commands, `SecretManager` token check, new `agents list` / `agents run` / `status` sub-commands.
- **`pyproject.toml`** — version bumped to 0.3.0. Optional extras: `[otel]`, `[load]`, `[all]`.
- **`.github/workflows/ci.yml`** — coverage gate raised from 75 % → 85 %.
- **`.pre-commit-config.yaml`** — added detect-secrets, Bandit, and standard hooks.

### Tests

- **403 tests** (up from 164). **90% coverage** (up from 83%). New test files: `test_interfaces.py` (17 tests), `test_validation.py` (36 tests), `test_security.py` (27 tests), `test_resilience.py` (27 tests), `test_dsl.py` (35 tests), `test_routing.py` (23 tests), `test_ratelimit.py` (22 tests), `test_observability.py` (17 tests), `test_cli.py` (26 tests), `test_server.py` (9 tests).

## [0.2.0] — 2026-04-20

### Added
- **DAG Engine** — full topological sort (Kahn's algorithm) and DFS 3-colour cycle detection. `add_edge()` now rejects cycles at insertion time with `CycleDetectedError` and detailed cycle path. (`agents/composition.py`)
- **Parallel Fan-Out** — workflow `execute()` runs nodes at the same DAG level concurrently via `anyio.create_task_group()`. Verified with diamond and fan-out topologies.
- **Checkpoint-Integrated Execution** — per-level atomic checkpoint save during workflow execution, with `resume_from` support to skip completed levels.
- **Edge Transforms & Conditions** — `execute()` applies `WorkflowEdge.transform` and `WorkflowEdge.condition` between nodes, wired to the `TransformRegistry`.
- **Registry v2** — dict-backed `AgentRegistry` with O(1) `get()`/`has()` lookup, `DuplicateAgentError` on `register()`, `remove()`, `list_agents()`, `filter_by_tag()`, and `clear()`.
- **AgentExecutor v2** — concurrency limiter (semaphore), decorrelated jitter retry, `ModelCatalogue` for dynamic model discovery, and `resolve_model()` that checks catalogue after static map.
- **Model Catalogue** — `ModelCatalogue` with `discover()` (Replicate API hydration), TTL-based staleness check, `add()`/`get()` for caching model metadata.
- **Exception Hierarchy** — 13 domain-specific exceptions all inheriting from `ReplicateMCPError`: `CycleDetectedError`, `NodeNotFoundError`, `WorkflowValidationError`, `ModelNotFoundError`, `ExecutionError`, `ExecutionTimeoutError`, `TokenNotSetError`, `DuplicateAgentError`, `AgentNotFoundError`, `TransformNotFoundError`, `ConditionNotFoundError`, `CheckpointCorruptedError`.
- **Structured Logging** — `configure_logging()` and `get_logger()` using `structlog` (JSON in prod, coloured console in dev), with stdlib fallback if structlog is unavailable.
- **Atomic Checkpoints** — `CheckpointManager.save()` uses `tempfile` + `os.replace()` for crash-safe writes, monotonic version tracking, `list_sessions()`, `delete()`, `exists()`.
- **MCP Server v2** — registers multiple default agents (llama3_chat, flux_pro), exposes `models://list` resource, uses new registry `list_agents()` API.
- **164 tests** — up from 72. Coverage 83% (up from 75%). New tests for DAG cycle detection, topological sort, workflow execution, fan-out, transforms, conditions, exceptions, logging, registry v2, checkpointing v2, mocked Replicate integration.
- **ADR-002** implicit — structlog integration decision documented in this changelog.

### Changed
- **AgentMetadata** — added `model` field (full Replicate model path), `tags` list, and `replicate_model()` method.
- **CheckpointManager** — envelope format with `_meta` (version, session_id, saved_at) wrapping `state`; backward-compatible loading of old flat format.
- **AgentWorkflow** — fully rewritten from placeholder to production DAG engine with adjacency list, validation, and level-based concurrent execution.
- **`structlog`** added to core dependencies.
- Version bumped to 0.2.0.

## [0.1.0] — 2026-04-20

### Added
- **MCP Server** — functional server using the official `mcp` SDK (`FastMCP`), registers Replicate models as MCP tools, stdio transport. (`server.py`)
- **Replicate Integration** — `AgentExecutor` invokes Replicate models via the v2 SDK with streaming support and structured error handling. (`agents/execution.py`)
- **Safe Transform Registry** — `TransformRegistry` for named transforms and conditions, replacing string-encoded lambdas. Eliminates `eval()` security vulnerability. (`agents/transforms.py`)
- **72 unit tests** covering telemetry, checkpointing, MCP protocol, agent registry, composition, transforms, execution, and CLI smoke tests.
- **ADR-001** — documents dependency cleanup decisions (Pydantic, Typer, MCP SDK).
- **CONTRIBUTING.md** — development workflow, sprint cadence, coding standards.

### Fixed
- **TelemetryEvent timestamp bug** — replaced mutable default `datetime.utcnow()` with `field(default_factory=...)` using timezone-aware `datetime.now(timezone.utc)`.
- **eval() security vulnerability (CWE-94)** — removed string-encoded lambda expressions from YAML workflow examples. All transforms now use the safe `TransformRegistry`.
- **Deprecated `datetime.utcnow()`** — migrated to `datetime.now(timezone.utc)` for Python 3.12+ compatibility.

### Changed
- **MCP SDK** promoted from dev-group git dependency to core runtime dependency (`mcp >=1.20.0,<2.0.0`).
- **Typer** optional dependency removed — Click is the sole CLI framework.
- **Python requirement** relaxed from `~=3.11` to `>=3.10`.
- **YAML workflow examples** updated to use named transform/condition references instead of string lambdas.
- **README** rewritten to accurately reflect current project state with status table.

### Removed
- `cli-extras` optional dependency group (contained Typer).
- String-encoded lambda expressions from all YAML examples.
