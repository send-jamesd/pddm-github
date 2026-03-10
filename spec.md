# PDD Manager (pddm) — Comprehensive Specification

> This document specifies every behavior of the pddm system in sufficient detail for a human or LLM to reproduce it faithfully from scratch. It supersedes `prd.md` which captures high-level requirements but not implementation-level contracts.

---

## Table of Contents

1. [System Overview](#1-system-overview)
2. [Architecture & Module Dependency Graph](#2-architecture--module-dependency-graph)
3. [Data Models (models.py)](#3-data-models)
4. [Asset Manager (asset_manager.py)](#4-asset-manager)
5. [Execution Controller (execution_controller.py)](#5-execution-controller)
6. [Dev Unit Manager (dev_unit_manager.py)](#6-dev-unit-manager)
7. [Job Manager (job_manager.py)](#7-job-manager)
8. [Planner (planner.py)](#8-planner)
9. [Queue Manager (queue_manager.py)](#9-queue-manager)
10. [CLI (cli.py)](#10-cli)
11. [TUI Architecture](#11-tui-architecture)
12. [PDD CLI Contracts](#12-pdd-cli-contracts)
13. [Configuration & State Files](#13-configuration--state-files)
14. [Error Handling & Edge Cases](#14-error-handling--edge-cases)

---

## 1. System Overview

pddm (PDD Manager) is a CLI/TUI tool that orchestrates Prompt-Driven Development workflows. It:

- **Discovers** project assets (prompts, code, tests, examples) on disk
- **Tracks dependencies** between assets, including inter-unit dependencies via `<include>` tags
- **Detects staleness** by comparing current file state against stored metadata snapshots
- **Plans actions** (generate, test, example) for stale/missing assets in topological order
- **Executes** PDD CLI commands (`pdd generate`, `pdd test`, etc.) as subprocesses
- **Manages** a concurrent worker pool with adaptive scaling and rate limiting
- **Provides** a rich TUI (Textual) for interactive workflow management, and a headless CLI for CI/CD

### Technology Stack

- **Python 3.12+**
- **Pydantic 2.0+** — all data models
- **Click** — CLI framework (main CLI + per-module CLIs)
- **Textual / Rich** — TUI framework
- **psutil** — process monitoring and resource stats
- **PyYAML** — configuration parsing
- **httpx** — HTTP client (for future use)
- **z3-solver** — formal verification in tests (optional)
- **asyncio** — concurrent queue execution (process-level parallelism via subprocesses, not threads)

### Package Structure

```
src/pddm/
├── __init__.py              # Empty package marker
├── models.py                # Re-exports from core.models
├── cli.py                   # Top-level CLI entry point
├── core/
│   ├── __init__.py          # Re-exports key classes
│   ├── models.py            # All Pydantic models and enums
│   ├── asset_manager.py     # Filesystem discovery, config, path resolution
│   ├── dev_unit_manager.py  # Dependency graph, staleness, dev unit grouping
│   ├── execution_controller.py  # Process lifecycle management
│   ├── job_manager.py       # PDD command assembly and execution
│   ├── planner.py           # Action planning and scheduling
│   └── queue_manager.py     # Async worker pool orchestration
└── ui/
    ├── __init__.py
    ├── tui_animations.py    # Spinner, throbber, logo animations
    ├── tui_app.py           # Main Textual App
    ├── tui_keybindings.py   # Emacs-style key bindings
    ├── tui_screens.py       # All screen definitions
    └── tui_widgets.py       # Reusable widget components
```

---

## 2. Architecture & Module Dependency Graph

Layers from bottom (no deps) to top (most deps):

```
Layer 0: models.py                          (pure data, no deps)
Layer 1: execution_controller.py            (psutil, subprocess)
Layer 2: asset_manager.py                   (models, pdd CLI libs)
Layer 3: dev_unit_manager.py                (models, asset_manager)
Layer 4: job_manager.py                     (models, asset_manager, execution_controller)
Layer 5: planner.py                         (models, asset_manager, dev_unit_manager)
Layer 6: queue_manager.py                   (models, asset_manager, job_manager, planner, execution_controller)
Layer 7: cli.py                             (asset_manager, tui_app)
Layer 8: tui_app.py                         (all screens, widgets, queue_manager, asset_manager)
```

Each core module has an embedded Click CLI accessible via `python -m pddm.core.<module>`.

---

## 3. Data Models

All models are defined in `src/pddm/core/models.py` and re-exported via `src/pddm/models.py`.

### 3.1 Enums

#### `JobState(str, Enum)`
Lifecycle states for tasks/jobs:
- `QUEUED` = "queued" — waiting in queue
- `RUNNING` = "running" — actively executing
- `PAUSED` = "paused" — suspended via SIGSTOP
- `KILLED` = "killed" — terminated via SIGTERM/SIGKILL
- `CLEANED_UP` = "cleaned_up" — resources released after kill
- `RESTARTED` = "restarted" — killed and restarted
- `COMPLETED` = "completed" — exited successfully (exit_code == 0)
- `FAILED` = "failed" — exited with error (exit_code != 0)
- `SLEEPING` = "sleeping" — running but idle (heuristic: <1% CPU, minimal I/O)
- `UNKNOWN` = "unknown" — state cannot be determined

#### `AssetType(str, Enum)`
File classification:
- `PROMPT` = "prompt" — `.prompt` files (source of truth)
- `CODE` = "code" — generated source files
- `TEST` = "test" — generated unit tests
- `EXAMPLE` = "example" — generated usage examples
- `ARCHITECTURE` = "architecture" — `architecture.json`
- `PRD` = "prd" — product requirements documents
- `CONFIG` = "config" — `.pddrc`, configuration files
- `UNKNOWN` = "unknown" — unclassified files

#### `AssetStatus(str, Enum)`
- `UP_TO_DATE` = "up_to_date" — all dependencies match stored metadata
- `STALE` = "stale" — one or more dependencies changed since last generation
- `MISSING` = "missing" — expected file does not exist on disk
- `ORPHANED` = "orphaned" — generated file with no corresponding prompt

#### `ProcessState(str, Enum)`
OS-level process state granularity:
- `RUNNING_ACTIVE` — CPU > 0, actively processing
- `RUNNING_SLEEPING` — running but idle (detected by heuristic)
- `PAUSED` — suspended (SIGSTOP)
- `KILLED`, `CLEANED_UP`, `COMPLETED`, `FAILED`, `UNKNOWN`

### 3.2 Core Models

#### `Asset(BaseModel)`
```python
path: Path                          # Absolute filesystem path
asset_type: AssetType = UNKNOWN     # Classification
is_directory: bool = False
last_modified: Optional[datetime]   # File mtime
content_hash: Optional[str]         # SHA-256 hex digest
file_size: Optional[int]            # Bytes
status: AssetStatus = UP_TO_DATE
metadata: Dict[str, Any] = {}       # Arbitrary key-value storage
```

#### `Task(BaseModel)`
```python
id: UUID = Field(default_factory=uuid4)
job_type: str                       # "generate", "test", "example", etc.
asset_path: Path                    # Target asset path
command: List[str]                  # Full command line
cwd: Path                          # Working directory
status: JobState = QUEUED
dependencies: List[Path] = []      # Dependency paths
exit_code: Optional[int]
started_at: Optional[datetime]
completed_at: Optional[datetime]
```

#### `Job(BaseModel)`
```python
id: UUID = Field(default_factory=uuid4)
task: Task
pid: Optional[int]                  # OS process ID
stdout_path: Optional[Path]         # Log file for stdout
stderr_path: Optional[Path]         # Log file for stderr
env_vars: Dict[str, str] = {}      # Environment variables
created_at: datetime = now(UTC)
```

#### `JobResult(BaseModel)`
```python
job_id: UUID
success: bool
exit_code: int
duration_seconds: float
output_hash: Optional[str]         # SHA-256 of output file
output_size: Optional[int]         # Bytes of output file
log_hash: Optional[str]            # SHA-256 of stdout log
log_file_size: Optional[int]       # Bytes of stdout log
```

#### `JobInfo(BaseModel)`
Aggregated display model combining Job + JobResult fields plus:
```python
devunit_name: Optional[str]        # e.g. "models" (from prompt basename)
command_line: str                   # Joined command string
working_directory: Path
```

### 3.3 Queue/Status Models

#### `TaskStatus(BaseModel)`
Lightweight model for pub-sub UI updates:
```python
job_id: UUID
state: JobState
asset_name: str                    # basename for display
asset_path: Optional[Path]
progress: str                      # "Running", "Queued", "Exit: 0"
started_at: Optional[datetime]
```

#### `JobHistoryRecord(BaseModel)`
Persisted to `.pdd/history.json`:
```python
job_id: UUID
asset_path: Path
job_type: str
command: List[str]
exit_code: int
success: bool
duration_seconds: float
output_hash: Optional[str]
output_size: Optional[int]
started_at: datetime
completed_at: datetime
```

#### `ResourceStats(BaseModel)`
```python
cpu_percent: float
memory_bytes: int
disk_read_bytes: int = 0
disk_write_bytes: int = 0
net_sent_bytes: int = 0
net_recv_bytes: int = 0
status: str                        # psutil status string
create_time: Optional[float]       # Unix epoch
```

### 3.4 Scaling Models

#### `ScalingConfig(BaseModel)`
```python
target_utilization: float = 0.7    # Target resource utilization (0.0-1.0)
min_workers: int = 1
max_workers: Optional[int] = None  # None = cpu_count()
api_rate_limit: Optional[int] = None  # Max API calls per minute
```

#### `ScalingStatus(BaseModel)`
```python
active_workers: int
utilization: float                 # Current resource utilization
pending_tasks: int
api_calls_remaining: int           # -1 if no limit
scaling_decision: str              # "scale_up", "scale_down", "maintain"
```

### 3.5 Planner Models

#### `DependencyMetadata(BaseModel)`
Snapshot of a dependency at generation time:
```python
path: Path
asset_type: AssetType
content_hash: Optional[str]
file_size: Optional[int]
timestamp: Optional[datetime]
```

#### `PlannedAction(BaseModel)`
```python
target_asset: Asset                # The asset to generate/update
input_dependencies: List[Asset]    # ALL required inputs
action: str                        # "generate", "test", "example"
explanation: str                   # Human-readable reason
priority: int = 0                  # Higher = more urgent (MISSING=10, STALE=5)
```

#### `ActionPlan(BaseModel)`
```python
created_at: datetime
actions: List[PlannedAction]
stale_count: int = 0
missing_count: int = 0
```

### 3.6 Configuration Models

#### `PlacementConfig(BaseModel)`
```python
policy: str = "default"                 # "default" or "pddm"
prompt_root: str = "prompts"            # Where to discover prompts
code_root: str = "src"                  # Where generated code goes
test_root: str = "tests"               # Where generated tests go
example_root: str = "examples"          # Where generated examples go
test_prefix: str = "test_"             # Prefix for test filenames
example_suffix: str = "_example"        # Suffix for example filenames
template: Optional[str] = None         # Technology template preset
```

#### `MigrationConfig(BaseModel)`
```python
use_git_mv: bool = True                # Use git mv for file moves
```

#### `PddmConfig(BaseModel)`
Loaded from `.pddm.conf` (YAML format).
```python
placement: PlacementConfig = PlacementConfig()
migration: MigrationConfig = MigrationConfig()
```

#### `PddConfig(BaseModel)`
Loaded from `.pddrc` (JSON). Used only for PDD CLI behavioral
settings (model, strength, budget). Placement decisions are NOT
derived from `.pddrc`.
```python
version: str = "1.0"
contexts: Dict[str, ContextConfig] = {} # Behavioral settings only
project_root: Optional[Path]
```

#### `ProjectFiles(BaseModel)`
```python
architecture_json: Optional[Path]
prd_file: Optional[Path]
additional_inputs: List[Path] = []
```

### 3.6.1 Compliance & Migration Models

#### `ViolationSeverity(str, Enum)`
- `ERROR` = "error" — blocks generation, must resolve
- `WARNING` = "warning" — generation proceeds but result may be wrong
- `INFO` = "info" — informational, no action required

#### `Violation(BaseModel)`
```python
severity: ViolationSeverity
category: str                           # e.g. "collision", "misplaced", "orphaned"
message: str                            # Human-readable description
affected_paths: List[Path]
unit_ids: List[str]                     # Opaque IDs of affected units
remediation: Optional[Remediation]
```

#### `Remediation(BaseModel)`
```python
description: str                        # Human-readable fix explanation
actions: List[FileAction]
auto_fixable: bool                      # Can pddm fix without human input?
```

#### `FileAction(BaseModel)`
```python
action: str                             # "move", "rename", "delete", "create_dir"
source: Optional[Path]
destination: Optional[Path]
```

#### `AssetPaths(BaseModel)`
```python
prompt: Path                            # Path relative to project root
code: Path
test: Path
example: Path
unit_id: str                            # Opaque identifier
unit_name: str                          # Human-readable display name
language: str                           # e.g. "Python", "TypeScript"
extension: str                          # e.g. ".py", ".ts"
```

#### `MigrationPlan(BaseModel)`
```python
moves: List[FileMove]
metadata_updates: List[MetadataUpdate]
include_updates: List[IncludeRefUpdate]
warnings: List[str]
```

#### `FileMove(BaseModel)`
```python
source: Path
destination: Path
asset_type: str                         # "code", "test", "example", "prompt"
unit_id: str
exists_at_dest: bool
```

#### `MetadataUpdate(BaseModel)`
```python
old_key: str
new_key: str
unit_id: str
```

#### `IncludeRefUpdate(BaseModel)`
```python
prompt_path: Path                       # Prompt containing the reference
old_ref: str                            # Current include path
new_ref: str                            # Updated include path
unit_id: str
```

### 3.7 Dev Unit Model

#### `DevUnit(BaseModel)`
```python
id: str                                # Opaque unique identifier (hash)
name: str                              # Human-readable display name, may not be unique
prompt_asset: Optional[Asset]
code_asset: Optional[Asset]
test_asset: Optional[Asset]
example_asset: Optional[Asset]
status: str = "missing"                # "complete", "partial", "missing"
dependencies: List[str] = []           # Opaque IDs of units this depends on
dependents: List[str] = []             # Opaque IDs of units that depend on this
metadata: Dict[str, Any] = {}
```

**Identity**: `id` is an opaque identifier assigned by the placement
policy. It must never be interpreted as a path, filename, or any
structured data. Mapping between `id` and asset paths goes through
explicit policy methods. `name` is for display only.

### 3.8 Serialization Contracts

All models use `model_config = ConfigDict(arbitrary_types_allowed=True)`. Path fields are serialized as strings in JSON. datetime fields use ISO 8601 format. UUID fields serialize as strings.

### 3.9 Embedded CLI

`python -m pddm.core.models` provides:
- `list [--category CAT]` — list model names filtered by category
- `schema MODEL_NAME` — print JSON schema
- `validate MODEL_NAME JSON_DATA` — validate JSON against model
- `example MODEL_NAME` — generate example instance
- `convert --from FMT --to FMT DATA` — JSON<->YAML conversion
- `enums` — list all enums with values

---

## 4. Asset Manager

File: `src/pddm/core/asset_manager.py`

### 4.1 Purpose

Central authority for:
- Discovering all project assets on disk
- Loading and merging configuration from `.pddrc`
- Resolving output paths for generated assets (pluggable placement policies)
- Storing/retrieving per-asset metadata
- Discovering component root trees

### 4.2 Class: `AssetManager`

#### Constructor
```python
AssetManager(root_path: Optional[Path] = None)
```
If `root_path` is None, auto-detects by walking up from CWD looking for `.pddrc`, `.git`, or `prompts/` directory.

#### Caching
Five internal caches, all cleared by `clear_cache()`:
- `_config_cache` — parsed PddConfig
- `_asset_cache` — list of discovered Assets
- `_project_files_cache` — ProjectFiles
- `_component_roots_cache` — list of ComponentRoots
- `_policy_cache` — active PlacementPolicy instance

### 4.3 Asset Discovery

#### `locate_assets(root=None, use_cache=True) -> List[Asset]`

Recursively walks the filesystem from `root_path` (default: project root). For each file:

1. Skips hidden directories (`.git`, `.pdd`, `__pycache__`, `node_modules`, `.venv`)
2. Classifies using `_get_asset_type(path)`:
   - `.prompt` suffix → `PROMPT`
   - `architecture.json` → `ARCHITECTURE`
   - `prd.md` → `PRD`
   - `.pddrc` → `CONFIG`
   - Otherwise: uses `pdd.get_language(extension)` to check if it's a recognized programming language, then checks parent directory name:
     - Under `test*/` → `TEST`
     - Under `example*/` → `EXAMPLE`
     - Otherwise → `CODE`
   - Unrecognized extension → `UNKNOWN`
3. Computes `content_hash` (SHA-256), `file_size`, `last_modified` from disk
4. Returns list of `Asset` objects

### 4.4 Configuration

#### `get_config() -> PddConfig`

Loads configuration with precedence: CLI flags > environment variables > `.pddrc` > defaults.

The `.pddrc` file is JSON (despite the name suggesting YAML). Located at `root_path/.pddrc`.

### 4.5 Placement Policies

#### Design

See `docs/placement_policy_design.md` for the full design document.

The placement policy is the authoritative source for:
- **Asset placement**: Where generated files go on disk
- **Unit identity**: Opaque IDs derived from code-relative paths
- **Reverse lookup**: Any asset path → owning unit
- **Validation**: Detecting collisions, misplacements, orphans
- **Migration**: Computing diffs when configuration changes

#### ABC: `PlacementPolicy`

All policies inherit from an ABC that provides structural mirroring
as the default implementation. All methods are overrideable.

```python
class PlacementPolicy(ABC):
    def get_asset_path(self, unit_id: str, asset_type: str) -> Path
    def get_target_path(self, source_path: Path, target_type: str) -> Path
    def get_unit_id(self, path: Path) -> str           # Returns OPAQUE ID
    def get_unit_name(self, path: Path) -> str          # Display name
    def get_unit_paths_by_id(self, unit_id: str) -> AssetPaths
    def get_unit_paths(self, path: Path) -> AssetPaths
    def get_roots(self) -> Dict[str, Path]
    def validate_config(self) -> List[Violation]
    def validate_placement(self, prompt_paths: List[Path]) -> List[Violation]
    def compute_placement_map(self, prompt_paths: List[Path]) -> Dict[Path, AssetPaths]
```

**Unit IDs are opaque**: Generated as deterministic short hashes
of the code file path relative to `code_root`. Must never be
interpreted as paths or filenames. Mapping between IDs and paths
goes through explicit policy methods only.

#### Two Shipped Policies

**"default"** — User-configurable structural mirroring.
Configured via `.pddm.conf`:
```yaml
placement:
  policy: "default"
  prompt_root: "prompts"
  code_root: "src"
  test_root: "tests"
  example_root: "examples"
  test_prefix: "test_"
  example_suffix: "_example"
```

**"pddm"** — Opinionated, fixed roots: `prompts/` → `dist/`,
`test/`, `context/examples/`. This is what pddm itself uses.

Both enforce structural mirroring: `{prompt_root}/X/Y_Lang.prompt`
→ `{code_root}/X/Y.{ext}`, `{test_root}/X/{test_prefix}Y.{ext}`,
`{example_root}/X/Y{example_suffix}.{ext}`.

#### Path Conventions

All paths in pddm interfaces are **relative to project root**.
Absolute paths are used only for pdd CLI command invocations
(assembled in JobManager).

#### `get_target_path(source_path, target_type) -> Path`

Convenience method: resolves any asset path to the path for a
different asset type in the same unit. Equivalent to
`get_asset_path(get_unit_id(source_path), target_type)`.

#### Compliance API (on AssetManager)

```python
def get_compliance_report(self) -> ComplianceReport
def get_migration_plan(self, new_config: PddmConfig) -> MigrationPlan
def execute_migration(self, plan: MigrationPlan) -> MigrationResult
def get_unit_violations(self, unit_id: str) -> List[Violation]
def get_unit_id_for_path(self, path: Path) -> Optional[str]  # O(1) reverse lookup
```

### 4.6 Metadata Storage

#### `store_metadata(asset_path: Path, metadata: Dict, merge: bool = True)`

Persists metadata as JSON under `.pdd/metadata/`. Path structure mirrors the relative path of the asset from project root.

- `merge=True` (default): merges new keys into existing metadata
- `merge=False`: replaces entirely
- Writes atomically via temp file + rename

#### `get_metadata(asset_path: Path) -> Optional[Dict]`

Reads stored metadata JSON, returns None if not found.

### 4.7 Component Roots

#### `get_component_roots() -> List[ComponentRoot]`

Walks the directory tree looking for directories that contain a `prompts/` subdirectory. For each, creates a `ComponentRoot` with standard subdirectories (`prompts/`, `dist/`, `test/`, `examples/`, `context/`).

### 4.8 Compliance Validation

#### Violation Taxonomy

| Severity | Categories |
|----------|-----------|
| ERROR (blocks generation) | `collision`, `id_collision`, `missing_root`, `invalid_config`, `overlapping_roots`, `language_case_conflict` |
| WARNING (proceeds with caveats) | `misplaced_asset`, `duplicate_asset`, `name_collision` |
| INFO | `orphaned_asset`, `orphaned_metadata` |

#### Compliance Check Points

| Event | Validation scope |
|-------|-----------------|
| Full scan (startup, refresh, branch switch) | `validate_config` + `validate_placement` + disk comparison |
| File change (watcher, post-generation) | Incremental: affected units only |
| Config change (`.pddm.conf` edited) | Full recompute → migration preview |
| Pre-generation | Single unit: check for ERROR violations |
| Policy switch | Full diff → migration plan |

Violations are cached in memory, not persisted to disk.

### 4.9 Migration

Triggered when the placement map changes (config edit, policy
switch, directory restructuring).

1. **Prerequisite**: Clean git working tree (overridable)
2. **Preview**: Compute diff, show move list and include ref updates
3. **Confirm**: User must approve
4. **Execute**: `git mv` by default (configurable), update include
   refs in prompts, re-key metadata, full re-validation
5. **Rollback**: All-or-nothing at filesystem level

See `docs/placement_policy_design.md` sections 6 and 10 for
full migration and remediation details.

### 4.10 Embedded CLI

Commands: `locate`, `config`, `target`, `roots`, `files`, `policy`.

### 4.11 Dependencies on PDD CLI

**Critical dependency**: `pdd.get_extension` and `pdd.get_language` functions.

These are imported from the `pdd` package:
```python
from pdd.get_extension import get_extension  # language_name -> file extension
from pdd.get_language import get_language     # file extension -> language_name
```

Both functions read `PDD_PATH/data/language_format.csv`. The `PDD_PATH` environment variable must point to the pdd installation directory. `_ensure_pdd_path()` sets this automatically by locating the `pdd` package via `importlib`.

---

## 5. Execution Controller

File: `src/pddm/core/execution_controller.py`

### 5.1 Purpose

Low-level process management: spawn, monitor, pause, resume, kill, restart, and cleanup OS processes. No PDD-specific logic.

### 5.2 Functions

#### `execute_task(command, cwd, env=None, stdout_path=None, stderr_path=None) -> int`

Spawns a subprocess with:
- `start_new_session=True` (Linux/macOS) for process group isolation
- stdout/stderr redirected to files if paths provided
- Returns PID immediately (non-blocking)

#### `get_process_stats(pid) -> Optional[ResourceStats]`

Gathers resource statistics via `psutil.Process`:
- `cpu_percent` (non-blocking snapshot)
- `memory_info().rss` for memory bytes
- Disk I/O: from `/proc/<pid>/io` on Linux, `psutil.Process.io_counters()` elsewhere
- Network I/O: from `/proc/<pid>/net/dev` on Linux
- Process status string from psutil

Returns None if process doesn't exist.

#### `get_process_state(pid) -> ProcessState`

Maps psutil process status to `ProcessState`:
- `psutil.STATUS_RUNNING` or `STATUS_DISK_SLEEP` → checks sleep detector → `RUNNING_ACTIVE` or `RUNNING_SLEEPING`
- `psutil.STATUS_STOPPED` or `STATUS_TRACING_STOP` → `PAUSED`
- `psutil.STATUS_ZOMBIE` → `COMPLETED`
- Process not found → `COMPLETED`

#### Sleep Detection (`_SleepDetector`)

Sliding window (default 3 samples) heuristic:
- CPU < 1% across all samples
- Disk I/O delta < 4096 bytes across consecutive samples
- Network I/O delta < 1024 bytes across consecutive samples

If all conditions met → process is sleeping.

#### `kill_task(pid, force=False) -> bool`

- `force=False`: sends SIGTERM
- `force=True`: sends SIGKILL
- Returns True if signal sent successfully

#### `pause_task(pid) -> bool`

Calls `psutil.Process(pid).suspend()` (SIGSTOP).

#### `resume_task(pid) -> bool`

Calls `psutil.Process(pid).resume()` (SIGCONT).

#### `cleanup_task(pid) -> Tuple[bool, Optional[int]]`

1. Sends SIGTERM
2. Waits up to 3 seconds for exit
3. If still alive, sends SIGKILL
4. Returns `(success, exit_code)`

#### `restart_task(pid, command, cwd, env=None) -> int`

1. Calls `cleanup_task(pid)` to stop old process
2. Calls `execute_task(command, cwd, env)` to start new one
3. Returns new PID

### 5.3 Platform Notes

- `/proc` filesystem access is Linux-only; falls back to psutil on macOS
- Signal handling (SIGSTOP/SIGCONT) is Unix-only; Windows not supported
- A module-level `_sleep_detector` with `window_size=5` is used by `get_process_state`

### 5.4 Embedded CLI

Commands: `execute`, `stats`, `state`, `pause`, `resume`, `kill`, `cleanup`, `monitor`, `list`.

---

## 6. Dev Unit Manager

File: `src/pddm/core/dev_unit_manager.py`

### 6.1 Purpose

The domain-model authority for dev units. Responsibilities:
- Building the dependency graph from project assets
- Evaluating asset staleness with recursive checking
- Discovering and grouping assets into logical dev units
- Managing per-asset dependency metadata

### 6.2 Additional Models (defined in this file)

#### `DependencyRecord(BaseModel)`
```python
path: Path
asset_type: AssetType
content_hash: Optional[str]
file_size: Optional[int]
timestamp: Optional[datetime]
interface_hash: Optional[str] = None   # Reserved for future use
```

#### `AssetMetadata(BaseModel)`
```python
asset_path: Path
asset_type: AssetType
last_generated: Optional[float]
dependencies: List[DependencyRecord]
self_content_hash: Optional[str]    # SHA-256 of the asset file at save time
self_file_size: Optional[int]       # Size in bytes at save time
self_mtime: Optional[float]         # Modification time at save time
```

### 6.3 Class: `DependencyGraph`

A directed acyclic graph with:
- `nodes: Dict[Path, Asset]` — all known assets
- `edges: Dict[Path, Set[Path]]` — forward edges (dependency → dependent)
- `reverse_edges: Dict[Path, Set[Path]]` — reverse edges (dependent → dependencies)

#### Methods

| Method | Returns | Description |
|---|---|---|
| `add_node(asset)` | None | Adds asset to graph, initializes edge sets |
| `add_edge(from_path, to_path)` | None | Directed edge: `from` is a dependency OF `to` |
| `get_dependencies(path)` | Set[Path] | Direct inputs of this asset (reverse edges) |
| `get_dependents(path)` | Set[Path] | Assets that depend on this one (forward edges) |
| `detect_cycles()` | Optional[List[Path]] | DFS cycle detection; returns cycle path or None |
| `topological_sort()` | List[Asset] | Dependencies-first ordering |

### 6.4 Class: `DevUnitManager`

#### Constructor
```python
DevUnitManager(asset_manager: AssetManager)
```

#### Caching

**Instance-level** (reset on `clear_cache()`):
- `_graph: Optional[DependencyGraph]` — cached dependency graph
- `_file_mtimes: Dict[Path, float]` — tracked file modification times
- `_metadata_cache: Dict[Path, AssetMetadata]` — loaded metadata
- `_units_cache: Optional[List[DevUnit]]` — discovered units
- `_graph_version: int` — monotonically increasing, incremented on rebuild
- `_prompt_census: Optional[Set[Path]]` — cached set of .prompt file paths

**Cache invalidation methods:**
- `clear_cache()` — nuclear reset: clears all instance-level caches, forcing full graph rebuild on next access.
- `invalidate_units_cache()` — lightweight reset: clears only `_units_cache`, `_state_cache`, and `_metadata_cache`. Preserves `_graph`, `_file_mtimes`, `_architecture_specs`, and `_prompt_dirs`, letting `_cache_invalid()` decide whether the graph itself needs rebuilding. Used by the sidecar's `refresh_assets()` to avoid full rebuilds when files outside the dependency graph change.

**Module-level** (survives `DevUnitManager` recreation across `refresh_assets()` calls):
- `_hash_cache: Dict[Path, Tuple[float, int, str]]` — maps resolved path → `(mtime, file_size, sha256_hex)`. Avoids redundant file reads when computing SHA-256 hashes. Guarded by mtime+size: a cache hit is returned only when the file's current `st_mtime` and `st_size` match the cached entry. Populated from two sources:
  1. **Seeded from metadata** — `load_dependency_metadata()` inserts each dependency's `(timestamp, file_size, content_hash)` and the asset's own `(self_mtime, self_file_size, self_content_hash)` via `setdefault` (so a previously-computed current hash is not overwritten by an older metadata value).
  2. **Computed on miss** — `_calculate_hash()` reads the file, computes SHA-256, and inserts the result for future callers.

### 6.5 Dependency Graph Construction

#### `get_dependency_graph(force_rebuild=False) -> DependencyGraph`

Two-pass algorithm:

**Pass 1 — Asset Registration & Intra-Unit Edges:**
1. Calls `asset_manager.locate_assets()` to discover all files
2. Builds `asset_map: Dict[Path, Asset]` (resolved paths)
3. Builds `asset_by_name: Dict[str, Asset]` (basename lookup)
4. For each PROMPT asset:
   a. Adds prompt node to graph
   b. Calls `_create_output_stubs(prompt, graph, asset_map)`:
      - Creates CODE stub: stem = prompt stem without language suffix, extension from `get_extension`
      - Creates TEST stub: uses `get_target_path(prompt, "test")`
      - Creates EXAMPLE stub: uses `get_target_path(prompt, "example")`
      - For existing files, uses actual Asset; for missing files, creates Asset with `status=MISSING`
      - Adds intra-unit edges:
        ```
        prompt → code
        prompt → example
        code → example
        prompt → test
        code → test
        example → test
        ```
5. Adds remaining non-prompt assets as nodes

**Pass 2 — Include Resolution & Inter-Unit Edges:**
1. For each PROMPT asset, reads file content and parses:
   - `<include>path</include>` tags
   - (`<pdd-dependency>` tags may be present in prompts but are pdd CLI metadata — ignored by pddm)
2. For each include path, calls `_resolve_include_path()`:
   - Strategy 1: Relative to prompt's directory
   - Strategy 2: Relative to project root
   - Strategy 3: Existing file at literal path
   - Strategy 4: Filename match in `asset_by_name`
3. Adds include edge: `resolved_asset → this_prompt`
4. **Inter-unit edges**: If the resolved asset is another unit's prompt:
   - Finds that prompt's code and example stubs
   - Adds edges: `dep_code → this_code` and `dep_example → this_code`
   - These edges exist regardless of whether dep_code/dep_example files exist (MISSING stubs)

#### Cache Invalidation

`_cache_invalid() -> bool` returns True if:
1. Any tracked file's mtime changed
2. **Prompt census changed**: the set of `*.prompt` file paths differs from last build (detects new/removed prompts)

When invalid, `get_dependency_graph` rebuilds and increments `_graph_version`.

### 6.6 Staleness Algorithm

#### `get_asset_state(asset, _visited=None, _graph=None) -> Tuple[AssetStatus, str]`

Recursive evaluation with cycle protection:

1. **File missing** → `(MISSING, "File does not exist on disk")`
2. **Prompt** → `(UP_TO_DATE, "Prompts are source files")` (prompts are never stale)
3. **CONFIG/ARCHITECTURE/PRD/UNKNOWN** → `(UP_TO_DATE, "...")`
4. **No stored metadata** → `(STALE, "No generation metadata found (never generated)")`
5. **Dependency count mismatch** → `(STALE, "Dependency structure changed")`
6. **For each recorded dependency**:
   - If dependency file is missing → `(STALE, "Dependency ... is missing")`
   - If hash changed → `(STALE, "Dependency ... was modified")`
   - If mtime changed AND hash changed → `(STALE, "Dependency ... was modified")`
7. **Recursive check** (the key feature): For each dependency that is itself a generated asset (CODE, TEST, EXAMPLE):
   - Recursively calls `get_asset_state(dep_asset, _visited, _graph)` with cycle protection
   - If dependency is STALE or MISSING → `(STALE, "Generated dependency ... is stale")`
8. All checks pass → `(UP_TO_DATE, "All dependencies match stored metadata")`

The `_visited` set prevents infinite recursion in cyclic dependencies.

When `_graph` is provided, `_compute_asset_state` uses it directly instead of calling `get_dependency_graph()`, avoiding redundant `_cache_invalid()` stat syscalls. Callers that evaluate multiple assets in a batch (`get_units()`, `get_stale_assets()`) fetch the graph once and thread it through.

### 6.7 Metadata Management

#### Metadata Formula

`_get_metadata_deps(asset_path, graph) -> List[Path]`:

For **code** assets:
```
metadata_deps = graph.get_dependencies(code) ∪ graph.get_dependencies(prompt)
```
This ensures code's metadata captures both its direct dependencies AND the prompt's dependencies (include targets).

For **test** and **example** assets: just `graph.get_dependencies(asset)` (direct deps only).

#### `save_dependency_metadata(asset, dependencies)`

Creates `AssetMetadata` with `DependencyRecord` for each dependency (capturing current hash, size, mtime). Writes atomically to `.pdd/metadata/<relative_path>.json`.

#### `load_dependency_metadata(asset_path) -> Optional[AssetMetadata]`

Reads from `.pdd/metadata/<relative_path>.json`, caches in `_metadata_cache`. Also seeds `_hash_cache` with each dependency's `(timestamp, file_size, content_hash)` and the asset's own `(self_mtime, self_file_size, self_content_hash)`, so that subsequent `_calculate_hash()` calls can return cached results for unchanged files without reading them from disk.

#### `get_effective_metadata(asset_path) -> Optional[AssetMetadata]`

Returns the graph-computed metadata deps rather than just stored metadata. Used for display/debugging.

### 6.8 Dev Unit Discovery

#### `get_units(force_refresh=False) -> List[DevUnit]`

1. Discovers all prompt assets
2. For each prompt, obtains `unit_id` and `unit_name` from the
   placement policy via `policy.get_unit_id(prompt_path)` and
   `policy.get_unit_name(prompt_path)`
3. Looks up corresponding code, test, example assets via
   `policy.get_unit_paths(prompt_path)`
4. Computes `status`:
   - All 4 assets present → "complete"
   - At least code present → "partial"
   - No code → "missing"
5. Populates `dependencies` and `dependents` using opaque unit IDs
   (resolved via `asset_manager.get_unit_id_for_path()`)

#### Reverse Index Population

During `get_units()`, the AssetManager's reverse index
(`_path_to_unit_id`) is populated. This enables O(1) lookup from
any asset path to its owning unit ID.

#### Removed: `_get_unit_name_from_prompt`

The old `_get_unit_name_from_prompt()` method with its hardcoded
language suffix list is removed. Unit identity is now entirely
owned by the placement policy.

### 6.9 Embedded CLI

Not explicitly defined in dev_unit_manager.py (functionality accessed through planner CLI).

---

## 7. Job Manager

File: `src/pddm/core/job_manager.py`

### 7.1 Purpose

Assembles PDD CLI commands from asset information, executes them synchronously via the execution controller, and captures results.

### 7.2 Handler System

#### `JobTypeHandler` (Protocol)
```python
def validate(asset: Asset) -> bool
def build_command(asset: Asset, dependencies: List[Asset], asset_manager: AssetManager) -> List[str]
def get_output_paths(asset: Asset, asset_manager: AssetManager) -> List[Path]
```

#### `BasePddHandler` (ABC)

Default command building:
```python
["pdd", "--force", self.command_name, str(prompt_path), "--output", str(output_path)]
```

When `force_local=True`:
```python
["pdd", "--force", "--local", self.command_name, ...]
```

#### Built-in Handlers

| Handler | Command | Supported Asset Types | Command Pattern |
|---|---|---|---|
| `GenerateHandler` | generate | PROMPT | `pdd --force generate <prompt> --output <code_path>` |
| `RunTestsHandler` | test | CODE, PROMPT | `pdd --force test <prompt> <code_file> --output <test_path>` |
| `ExampleHandler` | example | PROMPT | `pdd --force example <prompt> <code_file> --output <example_path>` |
| `UpdateHandler` | update | CODE | `pdd --force update <code_file>` |
| `SyncHandler` | sync | PROMPT, CODE | `pdd --force sync <path>` |
| `ChangeHandler` | change | CODE | `pdd change <path>` |
| `BugHandler` | bug | CODE | `pdd bug <path>` |
| `FixHandler` | fix | CODE | `pdd fix <path>` |
| `VerifyHandler` | verify | CODE | `pdd verify <path>` |

### 7.3 Class: `JobManager`

#### Constructor
```python
JobManager(asset_manager: AssetManager, force_local: bool = False)
```
Registers all default handlers.

#### `create_job(job_type, asset, dependencies=None) -> Job`

1. Validates asset against handler
2. Builds command via handler
3. Creates stdout/stderr log paths: `.pdd/logs/<job_id>/stdout.log`, `.pdd/logs/<job_id>/stderr.log`
4. Creates `Task` with command, cwd, and job_type
5. Wraps in `Job` with environment vars (full `os.environ` + `PDD_JOB_ID`)

#### `run_job(job) -> JobResult`

1. Updates `job.task.status = RUNNING`, records `started_at`
2. Calls `execute_task()` to spawn subprocess, stores PID
3. Blocks on `os.waitpid(pid, 0)` until process exits
4. Computes `duration_seconds`
5. Captures output file metadata (hash, size) if output exists
6. Captures log file metadata
7. **Preserves KILLED state**: if `job.task.status == KILLED` (set by QueueManager.kill_task), does not overwrite to COMPLETED/FAILED
8. Returns `JobResult`

### 7.4 Embedded CLI

Commands: `create`, `run`, `info`, `types`, `register`.

---

## 8. Planner

File: `src/pddm/core/planner.py`

### 8.1 Purpose

Thin scheduling facade over DevUnitManager. Converts staleness assessments into executable action plans with topological ordering and readiness filtering.

### 8.2 Class: `Planner`

#### Constructor
```python
Planner(dev_unit_manager: DevUnitManager)
```

Most methods delegate directly to DevUnitManager.

### 8.3 Action Planning

#### `get_all_pending_actions() -> ActionPlan`

1. Gets dependency graph via `dev_unit_manager.get_dependency_graph()`
2. Gets topologically sorted assets
3. For each asset:
   - Skips PROMPT, CONFIG, UNKNOWN, ARCHITECTURE, PRD types
   - Evaluates `get_asset_state(asset)`
   - If STALE or MISSING:
     - Maps asset type to action: CODE→"generate", TEST→"test", EXAMPLE→"example"
     - Priority: MISSING=10, STALE=5
     - Gets input dependencies from graph
     - Creates `PlannedAction` with explanation string
4. Returns `ActionPlan` with stale/missing counts

#### `get_ready_actions(in_flight=None) -> ActionPlan`

Filters `get_all_pending_actions()` to only actions whose dependencies are all satisfied:
- No dependency is a target of another pending action
- No dependency's path is in the `in_flight` set (already executing)

**`in_flight` semantics:** The set must contain only the specific asset
paths of tasks that are actually queued or running — i.e., the exact
`task.asset_path` values.  It must NOT be inflated to include all assets
belonging to the same dev unit.  The planner merges `in_flight` into its
internal `pending` set (`plan_targets | in_flight`) and blocks any action
whose `input_dependencies` overlap with `pending`.  Inflating `in_flight`
to collateral unit assets (e.g., adding an example path when only the code
path is queued) would incorrectly block cross-unit actions whose code
depends on that example via `<include>` edges, even though the example is
satisfied (present and not stale).

The canonical pattern for building `in_flight` is in
`QueueManager.fill_queue()` (section 9.4).

This enables safe parallel execution of independent actions.

### 8.4 Embedded CLI

Commands: `scan`, `next-plan`, `status`, `metadata`, `graph` (outputs DOT format).

---

## 9. Queue Manager

File: `src/pddm/core/queue_manager.py`

### 9.1 Purpose

Async orchestrator managing a concurrent worker pool that executes PDD commands. Handles task queuing, execution, scaling, status publishing, history persistence, and garbage collection.

### 9.2 Class: `QueueManager`

#### Constructor
```python
QueueManager(
    asset_manager: AssetManager,
    job_manager: JobManager,
    planner: Planner,
    gc_max_age_days: int = 14,
    gc_max_runs_per_asset: int = 10
)
```

Loads history from `.pdd/history.json` and runs initial GC.

### 9.3 Task Lifecycle

```
add_task() → QUEUED → _worker_loop picks up → _execute_task → RUNNING → COMPLETED/FAILED
                ↓                                              ↓
           delete_task() → KILLED                         pause_task() → PAUSED → resume_task() → RUNNING
                ↓                                              ↓
           run_task_now() → RUNNING                       kill_task() → KILLED
```

`_execute_task` guards against cancelled tasks: if `_job_states[task.id]` is already
KILLED at entry (set by `delete_task` while the worker was dequeuing), execution is
skipped.

### 9.4 Task Queueing

#### `add_task(task) -> None`

1. Deduplicates by task.id: checks `_active_jobs` and `_queued_tasks`
2. Deduplicates by `(asset_path, job_type)`: prevents the same operation from being queued twice even with different Job objects
3. Sets `task.status = QUEUED`
3. Puts task in `asyncio.Queue`
4. Adds to `_queued_tasks` list (parallel tracking for peek)
5. Notifies subscribers

#### `fill_queue() -> int`

1. Computes `in_flight` set from queued + active `task.asset_path` values
   (one path per task — never inflated to all unit assets; see section 8.3)
2. Runs `planner.get_ready_actions(in_flight)` in a background thread
3. For each planned action, creates a Task and calls `add_task()`
4. Returns count of tasks added

**Server handler note:** The `jobs/ready` JSON-RPC handler mirrors this
logic with two separate filtering mechanisms:
- `in_flight` (passed to planner) — only actual queued asset paths, for
  dependency-aware filtering.
- `in_flight_units` (handler post-filter) — unit names with any in-flight
  job, used to exclude the enqueued unit's own actions from the response.
These are intentionally separate; conflating them (e.g., expanding
`in_flight` to all unit assets) causes cross-unit ready items to vanish.

### 9.5 Task Execution

#### `_execute_task(task) -> None` (internal)

1. Wraps Task in a Job
2. Adds to `_active_jobs` dict
3. Sets state to RUNNING, notifies subscribers
4. Runs `job_manager.run_job(job)` in a background thread (`asyncio.to_thread`)
5. Checks for KILLED state (set by `kill_task` while job was running):
   - If KILLED → keep KILLED state
   - Otherwise → COMPLETED or FAILED based on result.success
6. **Saves post-completion metadata** for successful generate/test/example/generate_prompt:
   - For `generate_prompt`: extracts output path from `--output` flag, rewrites `<include>context/` to configured `example_root`, saves prompt metadata
   - For generate/test/example: clears caches, rebuilds dependency graph, computes metadata deps via `_get_metadata_deps`, saves via `save_dependency_metadata`
7. Appends to history
8. Removes from `_active_jobs`

### 9.6 Worker Pool

#### `_worker_loop()` (internal)

Infinite loop (until stop event):
1. Waits on `asyncio.Queue.get()` with 1-second timeout
2. Removes task from `_queued_tasks` tracking list
3. **Rate limiting**: if `api_rate_limit` configured, waits until sliding window (60s) has capacity
4. Calls `_execute_task(task)`
5. Marks task done on queue

#### `start() -> None`

1. Clears stop event
2. Launches `_resource_monitor()` as background task
3. Launches `_scaling_controller()` as background task
4. Spawns `min_workers` worker tasks

#### `stop(force=False) -> None`

1. Sets stop event
2. Cancels all worker tasks
3. Awaits worker completion
4. Clears worker set

### 9.7 Adaptive Scaling

#### Resource Monitor (`_resource_monitor`)

Every 2 seconds:
- Samples CPU percent and memory percent via psutil
- Stores `max(cpu/100, memory/100)` in `_metrics_history` (deque, maxlen=5)

#### Scaling Controller (`_scaling_controller`)

Every 2 seconds:
- Computes average utilization from metrics history
- **Scale up**: If avg < (target - 0.1) AND queue has pending tasks → `_spawn_worker()`
- **Scale down**: If avg > (target + 0.1) AND workers > min → no-op (relies on natural attrition)
- **Maintain**: Otherwise no action

Scaling decisions exposed via `get_scaling_status().scaling_decision` for observability.

#### Worker Spawning

`_spawn_worker()`: Creates new asyncio task running `_worker_loop()`. Respects `max_workers` limit (defaults to `cpu_count()`).

### 9.8 Task Control

#### `pause_task(job_id) -> bool`

1. Finds job in `_active_jobs`
2. Calls `execution_controller.pause_task(pid)`
3. Sets state to PAUSED
4. Notifies subscribers

#### `resume_task(job_id) -> bool`

Same pattern, calls `resume_task(pid)`, sets state to RUNNING.

#### `kill_task(job_id) -> bool`

**Critical**: Sets `JobState.KILLED` on the job **before** sending the signal. This is because `run_job` is blocked on `os.waitpid` in a background thread — when the signal arrives, `waitpid` returns, and `run_job` checks for the KILLED state to avoid overwriting it with FAILED.

#### `delete_task(task_id) -> bool` (async)

Removes a queued (not-yet-running) task from the queue:
1. Finds task in `_queued_tasks` by ID; returns `False` if not found
2. Removes from `_queued_tasks` tracking list
3. Drains and repopulates `asyncio.Queue`, excluding the target task. Calls
   `task_done()` for the removed item to keep the queue's internal counter accurate.
   The drain-repopulate is synchronous (no await points) so no interleaving.
4. Sets `_job_states[task_id] = KILLED`
5. Fires `_notify_status` with KILLED state so subscribers update immediately

**Worker race guard**: If the worker dequeues a task via `_queue.get()` between the
caller's intent to delete and this method running, `_execute_task` checks
`_job_states` at entry and skips tasks already in KILLED state.

#### `run_task_now(task_id) -> bool` (async)

Removes a queued task and executes it immediately, bypassing the worker pool:
1. Finds task in `_queued_tasks` by ID; returns `False` if not found
2. Removes from `_queued_tasks` and `asyncio.Queue` (same drain pattern as `delete_task`)
3. Launches `asyncio.create_task(_execute_task(task))` for immediate background execution
4. Returns `True` immediately (the RPC call does not block on execution)

Note: The task runs outside the worker pool, so it is not subject to rate limiting
or scaling accounting. This is intentional — `run_task_now` is an explicit user action.

### 9.9 Status Publishing (Pub/Sub)

#### `subscribe_status(callback)`

Registers a `Callable[[TaskStatus], None]`. Called on every state change.

#### `get_queue_status() -> List[TaskStatus]`

Returns combined status of active jobs (with psutil process checking) and queued tasks.

### 9.10 History & Garbage Collection

#### History File

`.pdd/history.json` — JSON array of `JobHistoryRecord` dicts, newest first.

#### `get_done_items() -> List[Dict]`

Merges in-session completed jobs with persisted history. Newest first.

#### Garbage Collection

Two-phase GC runs at init and on `configure_gc()`:
1. **Age cutoff**: Removes entries older than `gc_max_age_days` (default 14)
2. **Per-asset limit**: For each unique `asset_path`, keeps only the most recent `gc_max_runs_per_asset` entries (default 10)

### 9.11 Post-Completion Metadata

#### `_save_post_completion_metadata(task)`

After successful generate/test/example/generate_prompt:
1. Clears DevUnitManager and AssetManager caches
2. For `generate_prompt`:
   a. Extracts actual output path from the `--output` flag in the task command (asset_path may be the input spec path, not the output)
   b. Rewrites `<include>context/` tags to use the configured `example_root` (pdd defaults to `context/` but pddm uses a configurable root)
   c. Saves prompt metadata via `save_prompt_metadata`
3. For generate/test/example:
   a. Rebuilds dependency graph with `force_rebuild=True`
   b. Resolves task's target asset (handles both prompt-path and target-path inputs)
   c. Computes metadata deps via `_get_metadata_deps(target_path, graph)`
   d. Saves via `save_dependency_metadata(target_node, dependencies)`

This is critical for the staleness system to know that an asset is now up-to-date after generation.

---

## 10. CLI

File: `src/pddm/cli.py`

### 10.1 Entry Point

```python
@click.command()
@click.argument("path", default=".", type=click.Path(exists=True))
@click.option("--config", type=click.Path())
@click.option("--headless", is_flag=True)
@click.option("--verbose", is_flag=True)
@click.version_option("0.1.0-dev")
def cli(path, config, headless, verbose):
```

### 10.2 Headless Mode

When `--headless`:
1. Discovers assets via AssetManager
2. Prints summary: count by type, first 10 assets
3. Checks for architecture.json existence
4. Exits

### 10.3 TUI Mode

When not `--headless`:
1. Clears `sys.argv` (prevents Textual from parsing CLI flags)
2. Creates `PDDApp` with `asset_manager`
3. Calls `app.run()`

### 10.4 Logging

- Headless: logs to stderr
- TUI: logs to `pdd.log` file (avoids terminal interference)

---

## 11. TUI Architecture

### 11.1 Animations (`tui_animations.py`)

| Widget | Purpose | Behavior |
|---|---|---|
| `AnimationWidget` | Abstract base | `start()`/`stop()`/`cleanup()` lifecycle |
| `MiniSpinner` | Running indicator | Cycles through braille dot characters at configurable interval |
| `PulseIndicator` | Sleeping/waiting | Pulses a symbol between dim and bright |
| `ColorCyclingText` | Progress text | Cycles text through a color palette |
| `StatusIcon` | State-to-visual | Maps `JobState` to appropriate static icon or animated widget |
| `LogoAnimation` | Welcome screen | Animated 'P' logo display |

### 11.2 Keybindings (`tui_keybindings.py`)

Emacs-style navigation throughout all TUI contexts:

| Binding | Action | Context |
|---|---|---|
| C-p / ↑ | Previous line/item | Lists, trees, tables |
| C-n / ↓ | Next line/item | Lists, trees, tables |
| C-b / ← | Move left | Text, cursor |
| C-f / → | Move right | Text, cursor |
| M-b / C-← | Word left | Text |
| M-f / C-→ | Word right | Text |
| C-a / Home | Beginning of line | Text, lists |
| C-e / End | End of line | Text, lists |
| C-v / PgDn | Page down | All scrollable |
| M-v / PgUp | Page up | All scrollable |
| C-d | Delete char right | Text |
| M-d | Kill word forward | Text |
| C-k | Kill to end of line | Text |
| C-y | Yank (paste) | Text |
| Space | Toggle expand/collapse | Tree views |

**M-v (Alt+v) Handling**: Terminals send ESC followed by 'v' for Alt+v. `FocusableScrollView` tracks the last key — if ESC was the previous key and 'v' arrives, it triggers page-up instead of interpreting ESC as back navigation.

**Design constraint**: Screens using M-v must use 'q' for back/quit instead of ESC.

**Textual command palette**: Disabled (`ENABLE_COMMAND_PALETTE=False`) because C-p is used for previous-item navigation.

### 11.3 Widgets (`tui_widgets.py`)

| Widget | Purpose |
|---|---|
| `FocusableScrollView` | Extends VerticalScroll with focus + emacs bindings + ESC+v tracking |
| `FileViewer` | Syntax-highlighted file viewer with edit mode, save (atomic write), revert, git commit |
| `UnderlineButton` | Minimal button: U+0332 combining low line, `[ Label ]` when focused, transparent bg, 1-cell height |
| `ActionButtonBar` | Context-sensitive PDD action buttons (different buttons for prompt/code/test/example) |
| `StatusSpinner` | Animated status with icon + color-cycling text label |
| `NavigationStrip` | Bottom-of-screen keyboard shortcut guide |
| `MetadataPanel` | Rich Table showing asset key-value metadata |
| `ConfirmDialog` | Modal confirmation dialog using UnderlineButton |

### 11.4 Screens (`tui_screens.py`)

| Screen | Key Features |
|---|---|
| `WelcomeScreen` | Logo animation, witty message, config status, repo summary stats |
| `AssetBrowserScreen` | Tabbed: Asset View (file tree) + Dev Unit View (table). Tab switching auto-focuses navigable widget. Navigation keys auto-focus correct widget from non-navigable widgets. |
| `TaskBrowserScreen` | Queue with live status. Filter modes: All, Active, Actionable (from Planner.get_all_pending_actions with satisfied deps). |
| `AssetDetailsScreen` | Full metadata panel, file viewer, context-appropriate action buttons |
| `DevUnitDetailsScreen` | Shows all 4 components (prompt/code/test/example) with paths and status. Centered action buttons (Sync/Generate/Example/Test). |
| `TaskDetailsScreen` | Full task info, stdout/stderr viewer |
| `BugScreen` / `FixScreen` / `ChangeScreen` | GitHub issue URL input, command execution, status monitoring |
| `SettingsScreen` | Configuration UI |

All screens inherit from `BaseScreen` which uses 'q' for back and provides context-sensitive help.

### 11.5 App (`tui_app.py`)

`PDDApp(App)`:
- Manages screen stack and navigation history
- '/' activates slash command palette for quick screen navigation
- Background worker subscribes to QueueManager for live status updates
- NavigationStrip at bottom of every screen
- Global keyboard shortcuts

---

## 12. PDD CLI Contracts

### 12.1 Python Library Imports

pddm imports these functions from the `pdd` package (must be installed):

```python
from pdd.get_extension import get_extension
# get_extension(language_name: str) -> str
# Maps language name (e.g., "Python") to file extension (e.g., ".py")
# Reads PDD_PATH/data/language_format.csv

from pdd.get_language import get_language
# get_language(extension: str) -> Optional[str]
# Reverse lookup: extension (e.g., ".py") to language name (e.g., "Python")
# Returns None for unrecognized extensions
```

### 12.2 Environment Variable

`PDD_PATH` — Must point to the pdd package installation directory. Set automatically by `_ensure_pdd_path()` using `importlib.util.find_spec('pdd')`.

### 12.3 CLI Commands Invoked as Subprocesses

pddm spawns `pdd` as a subprocess with these command patterns:

| Command | Pattern | Triggered By |
|---|---|---|
| generate | `pdd [--force] [--local] generate <prompt_path> --output <code_path>` | Stale/missing code |
| test | `pdd [--force] [--local] test <prompt_path> <code_path> --output <test_path>` | Stale/missing tests |
| example | `pdd [--force] [--local] example <prompt_path> <code_path> --output <example_path>` | Stale/missing examples |
| update | `pdd [--force] [--local] update <code_path>` | Manual: back-propagate code→prompt |
| sync | `pdd [--force] [--local] sync <path>` | Full workflow |
| change | `pdd change <path>` | GitHub issue feature request |
| bug | `pdd bug <path>` | GitHub issue bug report |
| fix | `pdd fix <path>` | Fix failing tests |
| verify | `pdd verify <path>` | Functional verification |

Flags:
- `--force` — always included (skip fingerprint checks, pddm handles staleness)
- `--local` — when `JobManager.force_local=True` (uses local API keys via LiteLLM)

### 12.4 File Format Contracts

#### `.pddrc` (JSON)

**Note**: pddm reads `.pddrc` for behavioral settings only (model,
budget, etc.). Placement decisions come from `.pddm.conf`. See
section 13.2.

```json
{
  "version": "1.0",
  "contexts": {
    "core": {
      "paths": ["*models*", "*asset_manager*"],
      "defaults": {
        "generate_output_path": "src/core/",
        "test_output_path": "tests/",
        "flatten_test_path": true
      }
    }
  }
}
```

#### `.pdd/metadata/<path>.json`
```json
{
  "asset_path": "src/core/models.py",
  "asset_type": "code",
  "last_generated": "2026-02-15T10:30:00Z",
  "dependencies": [
    {
      "path": "prompts/core/models_Python.prompt",
      "asset_type": "prompt",
      "content_hash": "abc123...",
      "file_size": 1234,
      "timestamp": "2026-02-15T10:29:00Z"
    }
  ]
}
```

#### `.pdd/history.json`
```json
[
  {
    "job_id": "uuid-string",
    "asset_path": "src/core/models.py",
    "job_type": "generate",
    "command": ["pdd", "--force", "generate", "..."],
    "exit_code": 0,
    "success": true,
    "duration_seconds": 12.5,
    "started_at": "2026-02-15T10:30:00Z",
    "completed_at": "2026-02-15T10:30:12Z"
  }
]
```

#### `.pdd/logs/<job_id>/`
```
stdout.log   — captured stdout from pdd command
stderr.log   — captured stderr from pdd command
```

#### Prompt File Tags Parsed by pddm

```xml
<include>path/to/file</include>          — file inclusion dependency
```

Only `<include>` tags are parsed by pddm (in `_process_prompt_includes()`). `<pdd-dependency>` tags may appear in prompts but are pdd CLI metadata and are ignored by pddm.

### 12.5 Prompt Naming Convention

```
<basename>_<Language>.prompt
```
Examples: `models_Python.prompt`, `tui_app_Python.prompt`

The language suffix is stripped to derive the dev unit name: `models`, `tui_app`.

---

## 13. Configuration & State Files

### 13.1 Project Root Detection

AssetManager walks up from CWD looking for (in order):
1. `.pddm.conf` file
2. `.pddrc` file
3. `.git` directory
4. `prompts/` directory

### 13.2 Configuration Files

#### `.pddm.conf` (YAML) — pddm's own configuration

```yaml
placement:
  policy: "default"           # "default" or "pddm"
  prompt_root: "prompts"
  code_root: "src"
  test_root: "tests"
  example_root: "examples"
  test_prefix: "test_"
  example_suffix: "_example"

migration:
  use_git_mv: true
```

Controls placement policy, directory roots, naming conventions,
and migration behavior. This is the primary config file for pddm.

#### `.pddrc` (JSON) — PDD CLI behavioral settings

Used for model/strength/budget/timeout defaults per context.
pddm reads these to pass as CLI flags to pdd commands but does
NOT use them for file placement or unit identity.

### 13.3 State Directories

All state stored under `.pdd/` in project root:
- `.pdd/metadata/` — per-asset dependency metadata JSONs
- `.pdd/history.json` — job execution history
- `.pdd/logs/<job_id>/` — per-job stdout/stderr logs

### 13.4 Configuration Precedence

1. CLI flags (`--config`, `--headless`, `--verbose`)
2. Environment variables (various `PDD_*` prefixes)
3. `.pddm.conf` placement settings
4. `.pddrc` behavioral settings
5. Hardcoded defaults

---

## 14. Error Handling & Edge Cases

### 14.1 Kill-Before-Signal Pattern

When `QueueManager.kill_task()` is called:
1. Sets `JobState.KILLED` on the job
2. Then sends SIGTERM
3. The worker thread (blocked on `os.waitpid`) unblocks
4. `run_job` checks if state is KILLED → preserves it (doesn't overwrite with FAILED)

### 14.2 Atomic Writes

All file writes (metadata, history) use temp-file-then-rename to prevent corruption on crash.

### 14.3 Cache Coherence

After successful task completion, `_save_post_completion_metadata` clears both DevUnitManager and AssetManager caches and rebuilds the dependency graph. This ensures subsequent staleness checks reflect the new state.

### 14.4 Cycle Protection

`get_asset_state` uses a `_visited` set to prevent infinite recursion when checking recursive staleness. If an asset is already in the visited set, it's skipped.

### 14.5 Duplicate Task Prevention

`QueueManager.add_task` checks both `_active_jobs` and `_queued_tasks` by task.id and by `(asset_path, job_type)` before enqueuing. The asset-path check prevents the same operation from being queued twice even when different Job objects (with different UUIDs) are created for the same asset.

### 14.6 Graceful Degradation

- If `pdd` package not installed, `_ensure_pdd_path()` logs a warning
- If metadata file doesn't exist, asset is marked STALE (never generated)
- If process disappears during monitoring, state becomes COMPLETED/FAILED

### 14.7 Known Duplicate Definitions

`ProcessState` and `ResourceStats` are defined in both `models.py` and `execution_controller.py`. The `execution_controller.py` versions are used internally; the `models.py` versions are used by other modules. They have identical structure.

---

## Appendix A: Module-Level CLIs

Every core module has a Click CLI accessible via `if __name__ == "__main__"`:

| Module | Entry Point | Key Commands |
|---|---|---|
| models.py | `python -m pddm.core.models` | list, schema, validate, example, convert, enums |
| asset_manager.py | `python -m pddm.core.asset_manager` | locate, config, target, roots, files, policy |
| execution_controller.py | `python -m pddm.core.execution_controller` | execute, stats, state, pause, resume, kill, cleanup, monitor, list |
| job_manager.py | `python -m pddm.core.job_manager` | create, run, info, types, register |
| planner.py | `python -m pddm.core.planner` | scan, next-plan, status, metadata, graph |

## Appendix B: Dev Unit Dependency Rules

Per-asset dependency edges (strict — edges exist regardless of file existence):

| Asset | Depends On |
|---|---|
| code | prompt |
| example | prompt, code |
| test | prompt, code, example |

Plus include-expanded deps: where prompt is a dependency, its `<include>` targets are also dependencies.

Inter-unit edges: when an include resolves to another unit's prompt, add `dep_code → this_code` and `dep_example → this_code`.
