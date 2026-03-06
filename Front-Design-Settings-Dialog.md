# Settings Dialog

**View:** `frontend/widgets/SettingsDialog.py`
**ViewModel:** `frontend/viewmodels/SettingsViewModel.py`

## Overview

The Settings Dialog exposes every configuration key registered in
`defaults.yaml` through a modal dialog. Keys are grouped by namespace,
rendered with type-dispatched input widgets, and support text filtering.
Edits are staged in the ViewModel as *pending* changes and only written to
disk when the user confirms via **Apply**.

## Architecture

```mermaid
classDiagram
    class SettingsViewModel {
        -ConfigurationService _config
        -Dict _metadata
        -Dict _current_values
        -Dict _pending
        -str _filter_text
        +filtered_grouped_settings() GroupedSettings
        +get_current_value(key) Any
        +has_pending_changes bool
        +set_pending(key, value) None
        +apply() None
        +cancel() None
        +restore_defaults() None
        +filter(text) None
    }
    class SettingsDialog {
        -SettingsViewModel _vm
        -QLineEdit _filterEdit
        -QScrollArea _scrollArea
        -_buildSettings() None
        -_createInputWidget(key, type_str, value, choices) QWidget
    }
    class ConfigurationService {
        <<abstract>>
    }

    SettingsDialog --> SettingsViewModel
    SettingsViewModel --> ConfigurationService
```

## Type-Dispatched Widgets

| `type` in metadata | Widget | Notes |
|:---|:---|:---|
| `bool` | `QCheckBox` | Toggled state maps directly to `set_pending` |
| `int` | `QSpinBox` | Range -999 999 to 999 999 |
| `float` | `QDoubleSpinBox` | 4 decimal places |
| `enum` | `QComboBox` | Populated from `choices` in metadata |
| `directory_path` | `QLineEdit` + Browse | Opens `QFileDialog.getExistingDirectory` |
| `file_path` | `QLineEdit` + Browse | Opens `QFileDialog.getOpenFileName` |
| `str` (default) | `QLineEdit` | Password keys use `EchoMode.Password` |

## Apply Flow

```mermaid
sequenceDiagram
    participant User
    participant Dialog as SettingsDialog
    participant VM as SettingsViewModel
    participant Cfg as ConfigurationService

    User->>Dialog: edits a field
    Dialog->>VM: set_pending(key, value)

    User->>Dialog: clicks Apply
    Dialog->>Dialog: QMessageBox confirmation
    alt User confirms
        Dialog->>VM: apply()
        loop each pending key
            VM->>Cfg: set(key, value)
        end
        VM->>VM: _reload_values()
        VM-->>Dialog: values_changed callback
        Dialog->>Dialog: accept()
    else User cancels
        Dialog-->>Dialog: no-op
    end
```

## Filter Flow

```mermaid
sequenceDiagram
    participant User
    participant Dialog as SettingsDialog
    participant VM as SettingsViewModel

    User->>Dialog: types in filter box
    Dialog->>Dialog: QTimer.singleShot (200 ms debounce)
    Dialog->>VM: filter(text)
    VM-->>Dialog: pending_changed callback
    Dialog->>Dialog: _buildSettings() rebuilds scroll area
```

Filtering matches against the raw key, display label, and description
(case-insensitive).

## Restore Defaults

```mermaid
sequenceDiagram
    participant User
    participant Dialog as SettingsDialog
    participant VM as SettingsViewModel
    participant Cfg as ConfigurationService

    User->>Dialog: clicks Restore Defaults
    Dialog->>Dialog: QMessageBox warning
    alt User confirms
        Dialog->>VM: restore_defaults()
        VM->>Cfg: reset_to_defaults()
        VM->>VM: clear pending, _reload_values()
        VM-->>Dialog: values_changed callback
        Dialog->>Dialog: _buildSettings()
    end
```

## Key Design Decisions

- **Pending-edit pattern** -- the ViewModel never writes to
  `ConfigurationService` until `apply()` is called, so Cancel is
  always safe.
- **No Qt in the ViewModel** -- `SettingsViewModel` is pure Python with
  callback lists, keeping it testable in headless CI.
- **Debounced filter** -- a 200 ms `QTimer.singleShot` prevents
  rebuilding the widget tree on every keystroke.
