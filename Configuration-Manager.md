# Configuration Manager

**Source file:** `common/YAMLBackedConfigurationService.py`
**Interface:** `common/ConfigurationService.py`

## Overview

The Configuration Manager provides centralized, file-backed access to all
system-wide settings. It implements the `ConfigurationService` abstract
interface with a **YAML-file-backed** strategy that gives scientists a
human-editable config file while keeping the codebase free of hardcoded
constants.

**See also:** [Configuration Keys](<Configuration-Keys>) for the full key
registry.

## Architecture

```mermaid
classDiagram
    class ConfigurationService {
        <<abstract>>
        +get(key, default) Any
        +set(key, value) None
        +get_description(key) Optional~str~
        +get_int(key, default, minimum, maximum) int
        +get_float(key, default, minimum, maximum) float
        +get_bool(key, default) bool
    }
    class YAMLBackedConfigurationService {
        -Path _yaml_path
        -Dict _store
        -Dict _type_registry
        -Lock _lock
        +get(key, default) Any
        +set(key, value) None
        +get_description(key) Optional~str~
        +get_metadata() Dict
    }
    class MockConfigurationService {
        <<test>>
        -Dict _store
        +get(key, default) Any
        +set(key, value) None
        +get_description(key) Optional~str~
    }

    ConfigurationService <|-- YAMLBackedConfigurationService
    ConfigurationService <|.. MockConfigurationService
```

`YAMLBackedConfigurationService` is the production implementation used by
`MainViewModel`. `MockConfigurationService` lives in the **test tree**
(`tests/mock_configuration_service.py`) and provides an isolated, in-memory
config store for unit tests.

## Config File Resolution

On first access, the service looks for an existing YAML file in platform-specific
locations. The first file found is used; if none exist, the first candidate path
is used to create a new file bootstrapped from bundled defaults.

**Unix search order:**

1. `$HOME/mlccd_viz.yaml`
2. `$XDG_CONFIG_HOME/mlccd_viz.yaml` (defaults to `~/.config/`)
3. `$PWD/mlccd_viz.yaml`

**Windows search order:**

1. `%APPDATA%/mlccd_viz.yaml`
2. `$PWD/mlccd_viz.yaml`

## Structured `defaults.yaml`

The bundled file at `src/le_beta_vis/config/defaults.yaml` is a **structured
metadata registry**. Each key carries its type, default value, and a
human-readable description:

```yaml
gui:raw_analysis:vis_range_min:
  type: float
  default: 0.0
  description: >-
    Lower bound (in keV) for visualization thresholding.
    Values below this are clipped.
```

This file serves three purposes:

1. **Runtime defaults** -- when no user config exists, the service extracts
   `{key: default}` pairs and writes a flat YAML file.
2. **Per-key descriptions** -- `get_description(key)` returns a single key's
   human-readable description (or `None` for unknown keys).
3. **Full metadata** -- `get_metadata()` returns the complete metadata dict
   (type, default, description) for every key, intended for a Configuration UI.
4. **Wiki sync** -- the [Configuration Keys](<Configuration-Keys>) page is
   derived from this file.

The user's config file (`~/mlccd_viz.yaml`) stays **flat** (`key: value`).

## Lazy Loading

The YAML file is loaded on the first call to `get()` or `set()`, not at
construction time. This avoids disk I/O during import and lets tests pass a
`tmp_path` without side effects.

```mermaid
sequenceDiagram
    participant Caller
    participant Svc as YAMLBackedConfigurationService
    participant Disk as mlccd_viz.yaml
    participant Defaults as config/defaults.yaml

    Caller->>Svc: get("gui:raw_analysis:default_colormap")
    alt _store is None (first access)
        alt file exists
            Svc->>Disk: yaml.safe_load()
            Disk-->>Svc: dict
        else file missing
            Svc->>Defaults: _load_bundled_defaults()
            Defaults-->>Svc: flat dict
            Svc->>Disk: yaml.safe_dump()
        end
    end
    Svc-->>Caller: "viridis"
```

## Type Registry & Coercion

The in-memory type registry starts **empty** and self-populates lazily.
Since `yaml.safe_load()` already returns native Python types (int, float,
bool, str), the registry's only role is coercing values that were hand-edited
as quoted strings back to the expected type.

**Registration happens on:**

- `get(key, default)` when the key is missing -- the type is inferred from
  `default`.
- `set(key, value)` when the key has no registry entry -- the type is inferred
  from `value`.

**Coercion rules:**

| Registry type | Input        | Output         |
|:------------- |:------------ |:-------------- |
| `bool`        | `"true"`     | `True`         |
| `bool`        | `"false"`    | `False`        |
| `int`         | `"8080"`     | `8080`         |
| `float`       | `"2.7"`      | `2.7`          |
| `str`         | any          | `str(value)`   |
| *(no entry)*  | any          | returned as-is |

Enum values (e.g., `str` Enum) are normalized to their `.value` before
storage so `yaml.safe_dump()` can serialize them.

## Typed Getters

`ConfigurationService` provides three **concrete** convenience methods that
delegate to `get()` and handle type coercion and optional clamping.  Because
they are concrete, every subclass (`YAMLBacked`, `Mock`, `RedisBacked`)
inherits them automatically.

| Method | Return type | Extras |
|:-------|:-----------|:-------|
| `get_int(key, default, *, minimum, maximum)` | `int` | Clamps to `[minimum, maximum]` when provided |
| `get_float(key, default, *, minimum, maximum)` | `float` | Clamps to `[minimum, maximum]` when provided |
| `get_bool(key, default)` | `bool` | Simple `bool()` coercion |

```python
# Before — manual cast + clamp
max_workers = max(2, int(cfg.get("gui:historical:thumbnail_max_workers", 2)))

# After — self-documenting
max_workers = cfg.get_int("gui:historical:thumbnail_max_workers", 2, minimum=2)
```

## Thread Safety

All `get()` and `set()` operations are protected by a `threading.Lock`.
Multiple threads (e.g., the render worker and the main thread) can safely
read and write configuration without races.

## Usage

```python
from le_beta_vis.common import YAMLBackedConfigurationService

config = YAMLBackedConfigurationService()

# Read with a default (auto-registers the type)
sigma = config.get("gui:raw_analysis:filter_gaussian_sigma", 1.5)

# Write
config.set("gui:raw_analysis:default_colormap", "plasma")

# Single key description
desc = config.get_description("gui:raw_analysis:filter_gaussian_sigma")
# -> "Standard deviation for the Gaussian smoothing filter..."

# Full metadata dict for a config UI
meta = config.get_metadata()
# meta["gui:raw_analysis:vis_range_min"]["description"] -> "Lower bound..."
```

### In tests

Use `tmp_path` to isolate YAML-backed tests, or use `MockConfigurationService`
for fast in-memory tests:

```python
# YAML-backed (integration-style)
def test_example(tmp_path):
    svc = YAMLBackedConfigurationService(yaml_path=tmp_path / "cfg.yaml")
    svc.set("key", 42)
    assert svc.get("key") == 42

# Mock (unit tests) — import from the test tree
from mock_configuration_service import MockConfigurationService
```

## Adding New Keys

1. Add the entry to `src/le_beta_vis/config/defaults.yaml` with `type`,
   `default`, and `description`.
2. Sync `wiki/Configuration-Keys.md` to match.
3. Use `config.get("your:new:key", default_value)` in code -- the type
   registry will auto-populate.

## Legacy Implementations

| Class | Location | Status |
|:--- |:--- |:--- |
| `MockConfigurationService` | `tests/mock_configuration_service.py` | Test-only. In-memory dict with hardcoded defaults. `get_description()` returns `None`. |
| `RedisBackedConfigurationService` | `common/RedisBackedConfigurationService.py` | Deprecated. `__init__()` raises `NotImplementedError`. `get_description()` returns `None`. |
