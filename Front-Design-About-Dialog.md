# About Dialog

**View:** `frontend/widgets/AboutDialog.py`
**ViewModel:** `frontend/viewmodels/AboutViewModel.py`

## Overview

The About dialog displays application metadata (name, version, authors,
organization, copyright, and repository link). It is opened from the
Help menu (Linux/Windows) or the application menu (macOS).

## Architecture

```mermaid
classDiagram
    class AboutViewModel {
        +str app_name
        +str version
        +str authors
        +str year
        +str organization
        +str developed_for
        +str repository_url
        +formatted_version() str
        +copyright_line() str
    }
    class AboutDialog {
        -AboutViewModel _vm
        -_initUI()
        -_buildHeader(layout)
        -_buildSeparator(layout)
        -_buildDetails(layout)
        -_buildRepoLink(layout)
        -_buildButtonBox(layout)
    }

    AboutDialog --> AboutViewModel
```

## Interaction Sequence

```mermaid
sequenceDiagram
    participant User
    participant MW as MainWindow
    participant VM as AboutViewModel
    participant D as AboutDialog

    User->>MW: Help → About LE Beta Vis
    MW->>MW: _onShowAbout()
    MW->>VM: AboutViewModel()
    MW->>D: AboutDialog(vm, parent=self)
    MW->>D: exec()
    D->>VM: app_name, formatted_version(), etc.
    D->>D: Render layout
    User->>D: Close
    D->>MW: reject()
```

## Key Design Decisions

- **Pure-Python ViewModel** — `AboutViewModel` has no Qt dependency, so
  it can be tested in headless CI without `QApplication`.
- **Lazy import** — `MainWindow._onShowAbout()` imports the ViewModel
  and Dialog at call time, matching the pattern used by `_onOpenSettings()`.
- **macOS integration** — the About action uses `QAction.MenuRole.AboutRole`
  so macOS places it in the application menu automatically.
- **Frozen-mode icon resolution** — `AboutDialog._resolve_icon_path()`
  checks `sys.frozen` / `sys._MEIPASS` for PyInstaller bundles.
