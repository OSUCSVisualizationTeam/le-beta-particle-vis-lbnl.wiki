# Theme Manager

**Issue:** [#28](https://github.com/OSUCSVisualizationTeam/le-beta-particle-vis-lbnl/issues/28), [#94](https://github.com/OSUCSVisualizationTeam/le-beta-particle-vis-lbnl/issues/94)
**Source files:** `common/ThemeManager.py`, `resources/qss/`, `app.py`

## Overview

Widget styling used to be scattered across inline `setStyleSheet()` calls
and per-widget local `_Style` classes interpolating `theme.py` color
constants. This is replaced with a single app-wide QSS stylesheet, loaded
once at startup and resolved per the host OS's light/dark color scheme.

## Directory layout

```
resources/qss/
  base.qss              # theme-invariant rules (e.g. QToolTip)
  dark/
    core.qss            # right sidebar chrome
    controls.qss        # shared button/input/score-badge vocabulary
    dialogs.qss          # SettingsDialog, ExportOptionsDialog, AboutDialog
    app_shell.qss         # MainWindow status bar / progress rows
  light/
    (same filenames, light-appropriate values)
```

`ThemeManager` globs the resolved theme directory alphabetically, so adding
a new `.qss` file under `dark/`/`light/` is picked up automatically with no
`ThemeManager` code change.

## Loading sequence

```mermaid
sequenceDiagram
    participant App as app.main()
    participant TM as ThemeManager
    participant OS as QGuiApplication.styleHints()
    participant QApp as QApplication

    App->>TM: ThemeManager().load_stylesheet(QSS_DIR)
    TM->>OS: colorScheme()
    OS-->>TM: Dark / Light / Unknown
    TM->>TM: resolve_color_scheme() (Unknown/error -> Dark)
    TM->>TM: stylesheet_paths() = [base.qss, *sorted(theme_dir.glob("*.qss"))]
    TM-->>App: concatenated stylesheet string
    App->>QApp: setStyleSheet(sheet)
    App->>App: construct MainWindow()
```

Applied before `MainWindow()` is constructed, so every widget built
afterward inherits the sheet from birth.

## Migration mechanics

Three techniques replace "give every widget an objectName":

1. **Custom class names are valid QSS type selectors.** PySide6 preserves
   a Python subclass's name as its Qt meta-object class name, so
   `SettingsDialog { background-color: #2d2d2d; }` targets that dialog
   without any `setObjectName()` call.
2. **Shared control vocabulary via Qt dynamic properties**
   (`controls.qss`): global rules for `QComboBox`/`QSpinBox`/`QDoubleSpinBox`/
   `QDateTimeEdit`/`QLineEdit` (verified identical colors everywhere they
   already appear), and opt-in `QPushButton[styleRole="primary"|"secondary"|"destructive"]`
   / `QLabel[scoreLevel="good"|"medium"|"low"]` roles. No bare `QPushButton`
   default exists — two buttons in `ClusteredEventWidget.py` are
   deliberately left with the native OS look, and a global default would
   silently reskin them.
3. **Descendant-of-custom-class selectors** for widgets needing a look
   distinct from the global default only within one dialog (e.g.
   `SettingsDialog QGroupBox` vs. the sidebar's borderless `QGroupBox`).

For widgets built in a loop with more than one visual role sharing the same
Qt type (e.g. `SettingsDialog`'s field-name vs. field-description labels),
a Qt dynamic property is set once at construction
(`label.setProperty("class", "settingFieldName")`) and matched with an
attribute selector. All properties added by this migration are set once at
construction and never mutated afterward — the one exception is
`MainWindow`'s status message label, whose severity color changes after
construction and is deliberately kept as a direct `setStyleSheet()` call
rather than a property (a mutated dynamic property needs an explicit
`style().unpolish()`/`polish()` repaint that buys nothing for a single
widget).

## `ThemeManager` design

`ThemeManager.resolve_color_scheme()` isolates the one call that requires a
live `QApplication` (`QGuiApplication.styleHints().colorScheme()`) behind an
injectable `color_scheme_provider`, so the rest of the class — path
resolution, fallback behavior, file concatenation — is unit-tested without
Qt (`tests/test_ThemeManager.py`). `UNKNOWN`/provider-exception falls back
to `DARK` to match the app's pre-existing shipped look. An `override`
constructor parameter exists for a future config-driven force-light/dark
key, not wired to a config key yet.

`darkdetect` was considered and rejected: `Qt.ColorScheme` is native since
Qt 6.5 (installed PySide6 is 6.11), so a third-party dependency would be an
untested hedge for a codepath that already works.

## Out of scope

- The 41 `QColor(`-consuming `paintEvent`/`QPainter` call sites across the
  app (thumbnail overlays, icon generation, pyqtgraph plot coloring) —
  never QSS-styleable; `theme.py` remains their source of truth.
- Live OS-theme-change hot-switching while the app runs — `ThemeManager`
  resolves once at startup.
- `TooltipStyle.BODY`'s HTML-span consumers (`EnergyClusterWidget.py`,
  `VerticalRangeControl.py`) — `QToolTip.showText()` renders literal HTML,
  not a cascaded stylesheet.
- The remaining ~21-file inline-style migration across Raw Data Analysis
  ([#220](https://github.com/OSUCSVisualizationTeam/le-beta-particle-vis-lbnl/issues/220)),
  Historical Event Analysis
  ([#221](https://github.com/OSUCSVisualizationTeam/le-beta-particle-vis-lbnl/issues/221)),
  and Live Mode
  ([#222](https://github.com/OSUCSVisualizationTeam/le-beta-particle-vis-lbnl/issues/222))
  — tracked in 3 separate GitHub issues rather than done in one PR.
