See also spec.md for more detailed specifications.

# Project Structure

The project follows a structured layout that mirrors code output paths in the prompts directory:

## Directory Layout
```
pdd-manager-2026/
├── src/                          # Python source code
│   ├── __init__.py
│   ├── models.py                 # Re-exports from core.models
│   ├── cli.py                    # Main CLI entry point
│   ├── core/                     # Core backend modules
│   │   ├── __init__.py
│   │   ├── models.py             # Data structures (Pydantic models)
│   │   ├── asset_manager.py      # File system and config management
│   │   ├── execution_controller.py  # Process execution and monitoring
│   │   ├── job_manager.py        # Job type handlers and execution
│   │   ├── planner.py            # Dependency analysis and action planning
│   │   └── queue_manager.py      # Task queue orchestration
│   ├── ui/                       # TUI frontend modules
│   │   ├── __init__.py
│   │   ├── animations.py         # Spinners, throbbers, status indicators
│   │   ├── keybindings.py        # Emacs-style keyboard navigation
│   │   ├── widgets.py            # Reusable UI components
│   │   ├── screens.py            # Screen definitions
│   │   └── app.py                # Main Textual application
│   └── integration_tests/        # Integration test suite
│       ├── __init__.py
│       ├── conftest.py           # Shared fixtures
│       └── test_level_*.py       # L1-L11 integration tests
├── tests/                        # Unit tests (flat, prefixed by module path)
│   ├── test_models.py            # Tests for src/models.py
│   ├── test_cli.py               # Tests for src/cli.py
│   ├── test_core_*.py            # Tests for src/core/*.py modules
│   └── test_ui_*.py              # Tests for src/ui/*.py modules
├── prompts/                      # PDD prompts (mirrors src/ structure)
│   ├── cli_Python.prompt         # Prompt for src/cli.py
│   ├── core/                     # Prompts for src/core/ modules
│   │   ├── models_Python.prompt
│   │   ├── asset_manager_Python.prompt
│   │   ├── execution_controller_Python.prompt
│   │   ├── job_manager_Python.prompt
│   │   ├── planner_Python.prompt
│   │   └── queue_manager_Python.prompt
│   ├── ui/                       # Prompts for src/ui/ modules
│   │   ├── tui_animations_Python.prompt
│   │   ├── tui_keybindings_Python.prompt
│   │   ├── tui_widgets_Python.prompt
│   │   ├── tui_screens_Python.prompt
│   │   └── tui_app_Python.prompt
│   └── integration_tests/        # Prompts for integration tests
│       ├── conftest_Python.prompt
│       └── test_level_*_Python.prompt
├── examples/                     # Example code snippets for prompts
├── context/                      # Context files for prompts
├── architecture.json             # Module interfaces and dependencies
├── prd.md                        # Product requirements document
├── pyproject.toml                # Python package configuration
├── Makefile                      # Build and development commands
└── README.md                     # Project documentation
```

## Naming Conventions

- **Source code**: `src/<module>.py` or `src/<subdir>/<module>.py`
- **Prompts**: `prompts/<subdir>/<module>_<Language>.prompt` (mirrors src/ path)
- **Unit tests**: `tests/test_<subdir>_<module>.py` (flat, path encoded in name)
- **Integration tests**: `src/integration_tests/test_level_<N>.py`

# overall considerations
- should support multiple concurrent pdd command executions with adaptive scaling that targets configurable utilization; scaling decisions (scale_up, scale_down, maintain) should be observable for monitoring and debugging
- queued tasks should be deletable (removed from queue before execution, with subscriber notification) and individually runnable out of order (immediate execution bypassing the worker pool)
- the appropriate below components should monitor live task status and bubble that up through appropriate interafaces / interface options, so that users of these components can show live status of tasks
- each python component should have it's own command line interface embedded, exposing all the functions in a way convenient for humans, as well as scripts - for testing, occasional direct manipulation, and production use from other interfaces such as a future vscode extension, future automation scripts, etc.
- must be installable by pip, uv, for production release but also a developer install, so must have project.toml, requirements.txt, the correct folder structure, etc.

# Job managers
- each job manager is responsible for a single type of job, typically a pdd command execution, such as generate, example, test, update, change, bug, fix, verify - all the pdd commands
- flexible design to handle future pdd commands & modifications
- handles assembling the arguments for the pdd command, using the asset manager to get the target location of each asset or source location of a dependency
- handles composition of the pdd commandline, including the initial directory to execute the command in (typically the root of the repo)
- uses execution controller to execute the pdd command
- provides an interface to retrieve full information about the job: asset/depenency (paths and short devunit name), commandline, working directory, environment variables, exit status, stdout, stderr, hash, file size, and date/time UTC of output and log files
- can serialize its state to json for storage in queue history (by queue manager)
- handles updating the state of the job
- handles capture of the hash, file size, and date/time UTC of the task's output files, for exchange with the asset manager (for storage) and planner for updating the plan
- handles capture of the hash, file size, and date/time UTC of the task's log files


# Execution Controller
- handles a single task execution, typically from the queue manager
- supports, linux, linux variants, macos
- able to initiate, kill and clean up, restart, and pause/resume execution of tasks
- handles capture of stdout, stderr, and exit status of the task
- able to determin the present state of a running task (running, paused, killed, cleaned up, restarted, completed, failed) 
  - within running, able to determine if sleeping vs. active, using system resources, such cpu utilization, changes in memeory utilization, disk I/O, network I/O - can use a tool like strace, and/or in linux other tools or /sys or /proc, etc.



# Planner
- scans the project tree to determine the state of each asset
- determines which assets are actionable or require action (dependencies were updated, or came into existence))
- the main & most important interface: `get_all_pending_actions()` writes a plan for the next batch of actionable assets - for each asset, its dependencies, the pdd action to take, a 1-2 sentence explanation in english of why it needs to be done
- dependency metata data should be the hash, file size, and date/time UTC of each depenency when the asset itself was last updated; any dependency whose hash, date, or size changes from that which was stored for the asset, is considered to be a dependency changed since the last time the asset was generated or updated
- store dependency metadata in a tree that mimicks the directory tree of the prompts directory or directories within the repo
- inter-dev-unit dependencies are discovered by first getting available assets from placement policy, then checking all includes named in the prompt for the dev unit
- additional dependency rules for test, example, and code - follow requirements for  pdd commandline manual modes (non-github url invocations)


# Asset Manager
- understands the content of the project repo
- locates and provides target locations of assets of each type in the repo, with pluggable placement policies
- responsible for storage and retrieval of all asset metadata; provides an interface such that other dev units can contribute metadata to be stored
- policy types can be provided via a configuration file or command-line options
- the default policy "pdd-default-policy" type is pdd configuration rules, which is a precendence order among command-line options, environment variables, and the .pddrc configuration file (see the pdd README file)
  - the set of available dev units is defined by all prompts discovered using the environment variables and .pddrc file
- secondary policy "pdd-manager-policy"
  - potentially mulitple separate component root trees under project root, each with their own tree of prompts, code, examples, tests, and architecture - the names on disk for these are configurable (.pddm.conf)
  - each component tree can be independently managed by pdd manager (for now, by running pddm from within that root)
  - each component tree can have its own pdd configuration rules (.pddm.conf)
  - or else, project root may be the component root tree for a single component (whole project)
  - for any such tree, default configuration values are:
    - prompts/ directory contains all prompts for that component; other asset types in follow structure of prompts/ tree
    - dist/ holds generated code (follows structure or prompts/ tree)
    - test/ holds generated tests (follows structure of prompts/ tree)
    - examples/ holds generated examples (follows structure of prompts/ tree)
    - context/ holds test.prompt, context.prompt,  example.prompt, and any other user-specified includables (for example preamble.prompt) as they choose
  - the set of all dev units is defined by all prompts discovered under the prompts tree(s), according to the configured prompts root
  - architecture file is also configurable in .pddm.conf (default "architecture.json")
-  holds / stores paths to archtecture.jason, prd file, other assets the user specifies for inputs to archtiecture.json generation
    

# README
- should be a detailed description of the pdd manager, including installation instructions, configuration options, and usage examples
- should include detailed description of the archtitecture, code modules, interfaces, their usage, etc.

# Keyboard Navigation
- must support emacs-style navigation keys throughout all text input and navigation contexts
- screens using M-v (Alt+v) for page up must use 'q' for back/quit instead of escape, because terminals send ESC+v for Alt+v and ESC would trigger back before the alt combo is recognized
- line navigation:
  - C-p / up arrow: move up one line (previous item in lists/trees)
  - C-n / down arrow: move down one line (next item in lists/trees)
- character navigation:
  - C-b / left arrow: move left one character (cursor movement in text and lists)
  - C-f / right arrow: move right one character (cursor movement in text and lists)
- word navigation:
  - M-b / C-left: move left one word
  - M-f / C-right: move right one word
- line position:
  - C-a / Home: move to beginning of line (first item in lists/trees)
  - C-e / End: move to end of line (last item in lists/trees)
- page navigation:
  - C-v / Page Down: page down
  - M-v / Page Up: page up
- deletion:
  - C-d: delete character right (under cursor)
  - M-d: delete word ahead (to kill ring/clipboard)
  - C-k: delete to end of line (to kill ring/clipboard)
  - C-y: yank (paste) from kill ring/clipboard
- tree view specific:
  - Space: toggle expand/collapse on current tree node
- note: Textual's built-in command palette (C-p) is disabled; C-p is used for previous line/item
- these bindings MUST work in ALL views containing navigable content:
  - file viewer/editor
  - input fields
  - scrollable lists and trees (Asset Browser tree, Dev Unit table, Task Browser list, etc.)
  - any text navigation context
  - every DataTable, Tree, ListView, or similar widget across all screens
- when a screen contains a list/table/tree, the emacs navigation keys must control that widget appropriately for its context (e.g., C-p/C-n for row up/down in tables, node up/down in trees)

# Console UI
- main screens (details for each in section below)
  - Welcome
  - Asset browser (browse repo)
  - Task browser (shows queue)
  - Task Details (shows individual task details)
  - Asset Details (shows individual asset details)
  - Dev Unit Details (shows individual dev unit details)
  - individual Bug, Fix, Change UI screens to enable entering github issue URLs, run the pdd command, check status on the gihub issue
  - configuration / settings
- must have easy unobtrusive navigation controls (perhaps a strip of options at the top or bottom)
- should have "/" slash to activate any of the main screens
- should have context-sensitive help and keyboard guidance & shortcuts everywhere possible, with a 1-line summary of available shortcuts at the bottom of each screen
- should show live status animations where possible (like Claude code) - for example, when running pdd commands, show a small animation indicating progress or the task is running, vs. sleeping, vs. completed, vs. failed, etc. - use textual / Rich for this and make it very small only where appropriate (not overbearing)  Claude code does a good job animating a single charater wide spinner, for example (sometimes more of a throbber instead of spinner).  Claude also cycles colors of the progress word while things are running.  All very nice and desireable.

# UI Styling

## Buttons
- All buttons display underlined text using Unicode U+0332 COMBINING LOW LINE after each character
- Focused button: wrapped with square brackets `[ Label ]`
- Unfocused button: underlined text with spacing to maintain layout consistency
- No borders, transparent background
- All buttons use same text color (no variant-based color differentiation)

## Visual Examples
- Unfocused: `G̲e̲n̲e̲r̲a̲t̲e̲`
- Focused: `[ G̲e̲n̲e̲r̲a̲t̲e̲ ]`

# Welcome
- Show pdd animation (availble in the pdd_cap github.com/promptdriven/pdd_cap repo) of the letter P
- shows a warm / witty hello message
- indicates if configuration is needed
- shows a crisp brief summary of the current state of the repo, including
- puts cursor control on 

# Asset Browser
  - has Asset View and Dev Unit View
  - when switching tabs, focus automatically moves to the primary navigable widget (Tree for Asset View, DataTable for Dev Unit View) so navigation keys work immediately
  - navigation keys (C-p/C-n/C-v/M-v) should work even when focus is on a non-navigable widget like a switch or label, by automatically focusing the correct navigable widget
  - Asset View
    - File-tree browser style.  Allows user to list / expand / collapse directories
    - Can optionally visually drill down in to a directory, and see its contents without parents or siblings
    - For any individual asset (file) recognize and indicate its type (prompt, code, example, test, architecture) on the same row as the file, as well as its status (up to date, outdated, missing, etc.)
    - User can drill into Asset Details for any individual asset (file) metadata, including hash, file size, date/time UTC of output and log files, dependencies etc., and drill into those.  Can View 
    - For any individual asset (file) indicate if it is a dependency of another asset


# Asset Details
- shows all metadata for an asset, including hash, file size, date/time UTC of output and log files, dependencies etc., and drill into those.  Can View the asset in the Asset / File viewer (default to read only)
- Offers only the asset-appropriate buttons to perform pdd actions on the asset (generate, example, test, update, change, bug, fix, verify, etc.)

# Dev Unit Browser
- Dev Unit View
  - Uses the placement policy to discover the set of available dev units
  - Lists all available dev units, grouped by directory, with heading row for each group (directory path from project root)
  - User can drill into Dev Unit Details for any individual dev unit
  - 

# Dev Unit Details
- shows all metadata for a dev unit, including hash, file size, date/time UTC of output and log files, dependencies etc., and drill into those.  Can View the asset in the Asset / - Shows all components of the devunit and their status
- Allow drill into individual components, and view their details in Asset Details
- Offers buttons to perform pdd actions on the dev unit (especially sync, but also generate, example, test, update)



# File viewer (default to read only)
- A simple full-screen overlay file viewer, with syntax highlighting, and the ability to edit and save the file - mimmicks nano text editor
- Offers only the asset-appropriate buttons to perform pdd actions on the asset (generate, example, test, update, change, bug, fix, verify, etc.)
- Read mode uses FocusableScrollView (extends VerticalScroll) for keyboard-navigable scrolling
- FocusableScrollView implements ESC+v tracking for M-v (Alt+v) page up since terminals send ESC followed by 'v'
- Keyboard navigation in read mode: ↑/↓/C-p/C-n for line scroll, PgUp/PgDn/C-v/M-v for page scroll

  - 
# Task Browser
  - Shows all tasks in the queue, with their status (running, paused, killed, cleaned up, restarted, completed, failed, sleeping)
  - (user-selectable) shows recently completed tasks and/or all from the stored history for browsing
  - Filter options:
    - All: shows all tasks in queue and history
    - Active: shows only currently running/queued tasks
    - Actionable: shows tasks from Planner.get_all_pending_actions() where all dependencies are satisfied and ready to execute
  - Scrollable list of tasks, one task per row
  -

# Asset / File viewer
  - large text area for viewing file contents
  - user can edit, with syntax highlighting, and save changes, and confirmation (keep original allow reverting, offer to commit changes?)
  - provide only the asset-appropriate buttons for common pdd actions: generate, example, test, update, change, bug, fix, verify, etc.

# Integration Testing Strategy

The project uses a cumulative integration testing approach with 11 levels. Each level tests the integration of one additional module with all modules from previous levels. Tests use real file I/O and process execution with minimal mocking.

## Test Infrastructure
- **conftest.py**: Shared pytest fixtures for all integration tests
  - `temp_project_dir`: Creates temporary directory with .pddrc and architecture.json
  - `sample_assets`: Creates sample Asset instances for testing
  - `integration_config`: Returns test PddConfig instance
  - Helper functions: `create_sample_prompt_file`, `create_sample_py_file`, `wait_for_process`
  - Pytest markers: `integration`, `integration_l1` through `integration_l11`
- **Location**: All integration tests in `src/integration_tests/`

## Test Levels (Cumulative)

### Level 1: Models (Foundation)
- Tests: `test_level_1.py`
- Modules: models.py only
- Validates: Model instantiation, JSON serialization, enum values, UUID generation, Path/datetime handling

### Level 2: File System + Process
- Tests: `test_level_2.py`
- Adds: asset_manager, execution_controller
- Validates: Asset discovery, config loading, target path resolution, process execution, resource monitoring

### Level 3: Job Execution
- Tests: `test_level_3.py`
- Adds: job_manager
- Validates: Job creation, execution flow, job type handlers, JobInfo capture, stdout/stderr capture

### Level 4: Planning
- Tests: `test_level_4.py`
- Adds: planner
- Validates: Dependency detection, staleness identification, ActionPlan generation, multi-input dependencies

### Level 5: Queue Orchestration (Backend Complete)
- Tests: `test_level_5.py`
- Adds: queue_manager
- Validates: Job queuing, parallel execution, dependency ordering, state management, history persistence

### Level 6: UI Animations
- Tests: `test_level_6.py`
- Adds: tui_animations
- Validates: Animation with real JobState values, progress rendering, backend-to-UI data flow

### Level 7: UI Widgets
- Tests: `test_level_7.py`
- Adds: tui_widgets
- Validates: Job list widget, widget-animation integration, widget updates with changing data

### Level 8: UI Screens
- Tests: `test_level_8.py`
- Adds: tui_screens
- Validates: Queue screen, detail screen, screen navigation, screen refresh with backend changes

### Level 9: TUI Application
- Tests: `test_level_9.py`
- Adds: tui_app
- Validates: App initialization, screen management, event loop, backend coordination, live updates

### Level 10: CLI Integration
- Tests: `test_level_10.py`
- Adds: cli
- Validates: CLI command execution, CLI-to-TUI transition, configuration handling, error handling

### Level 11: End-to-End Workflows
- Tests: `test_level_11.py`
- Modules: All (complete system)
- Validates: Full PDD workflow (generate→example→test→sync), incremental development, parallel execution, error recovery, scaling

## Testing Principles
- Each level depends on all lower levels passing
- Tests use real file system operations in temp directories
- Process execution tests use fast commands (avoid long sleeps)
- UI tests run headless (no actual terminal required)
- Tests clean up resources after completion
  
