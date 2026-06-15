# Python Typer CLI Refactoring — register(app) Pattern

## Problem

A 5,550-line Typer CLI file with 48 commands. All commands are decorated with
`@app.command()` at module level. Splitting into separate files causes circular
imports because command modules need helpers from `cli.py`, and `cli.py` must
import the command modules to register them.

## Solution: register(app) Pattern

Each command module defines a `register(app)` function. Lazy imports inside the
function avoid circular dependencies. Works because `register()` is called
AFTER `cli.py` is fully loaded.

### Step 1: Extract shared helpers

Move helper functions from `cli.py` into `_helpers.py`:

```python
# sb/_helpers.py
"""Shared helper functions extracted to avoid circular imports."""
def _backup_db(db_path, max_backups=7): ...
def _resolve_backtest_data_path(sources): ...
def _require_non_empty_text(value, field_name): ...
```

### Step 2: Create command modules

```python
# sb/commands/maintenance.py
import typer

def register(app):
    """Register all maintenance commands on the Typer app."""
    # LAZY imports — only execute when register() is called
    from sb.cli import console, _DEFAULT_SOURCES
    from sb._helpers import _backup_db, _cleanup_old_studies
    
    @app.command()
    def maintain(output: str = typer.Option(...)):
        ...
    
    @app.command()
    def inspect(algo_name: str = typer.Argument(...)):
        ...
```

### Step 3: Wire up in cli.py

```python
# sb/cli.py (bottom of file)
from sb.commands.maintenance import register as _register_maintenance
from sb.commands.core import register as _register_core
# ... other modules ...

_register_maintenance(app)
_register_core(app)
# ... other registrations ...
```

## Why This Works

1. **No circular imports**: Command modules don't import from cli.py at module
   level. They only import inside `register()` which runs after cli.py is loaded.
2. **Flat CLI structure**: Commands stay flat (`sb.py maintain`), not nested
   (`sb.py maintenance maintain`). Unlike `app.add_typer()` which creates subcommands.
3. **Lazy imports**: Each `register()` function imports only what it needs.

## Common Pitfalls

### 1. @app.command at module level inside command file
```python
# WRONG — app not defined at module level
@app.command()
def maintain(): ...

# RIGHT — inside register()
def register(app):
    @app.command()
    def maintain(): ...
```

### 2. Indentation errors when extracting
When copying command code from cli.py into register(), every line must be
indented by 4 spaces. Missing indentation = module-level decorators that fail.

### 3. Missing imports
Commands that worked in cli.py (global imports) fail in command modules
because imports are scoped to register(). Add ALL needed imports:

```python
def register(app):
    from dataclasses import dataclass
    from datetime import datetime
    from pathlib import Path
    from rich.table import Table
    from sb.memory.db import BuilderDB
    # ... everything the commands need
```

### 4. from __future__ must be first
When adding `import pytest` to test files that already have
`from __future__ import annotations`, place it AFTER:

```python
from __future__ import annotations
import pytest  # ← AFTER __future__
```

### 5. Duplicate commands from overlapping extraction boundaries
When extracting commands, verify boundaries. Overlapping sections create
duplicate commands (57 instead of 48). Acceptable for first pass, clean later.

## Results

- **cli.py**: 5,550 → 350 lines (94% reduction)
- **6 command modules**: core, analysis, maintenance, zeit_atr, zone_level
- **Tests**: 481 passed (same as before refactoring)
- **No CLI changes**: All commands work identically

## Files Created

```
sb/
├── cli.py              # 350 lines — helpers + register calls only
├── _helpers.py         # Shared helper functions
└── commands/
    ├── __init__.py
    ├── core.py         # build, batch, registry, export, validate
    ├── analysis.py     # export-trades, diagnose, suggest, analyse, parallel
    ├── maintenance.py  # maintain, inspect, lock/unlock/status
    ├── zeit_atr.py     # zeit-performance, zeit-phasen, zeit-fenster, atr-stats
    └── zone_level.py   # zone_stats, level_*, fvg_*, entry-stats (23 commands)
```
