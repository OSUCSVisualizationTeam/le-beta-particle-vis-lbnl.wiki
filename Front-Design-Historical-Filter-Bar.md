# Historical Filter Bar

The Historical Analysis tab includes a compact filter toolbar that
lets scientists constrain event queries by time range, energy,
pixel count, and other criteria before loading results.

## Architecture

- **HistoricalFilterBarViewModel** — Pure Python VM (no Qt) that
  holds filter field state (including date range), converts keV↔ADU,
  and fires callbacks when the user applies or resets filters
- **HistoricalFilterBar** — `QWidget` toolbar with inline controls
  for the most common filters (time, energy, pixels), mode/count
  labels, plus an Advanced button
- **HistoricalAdvancedFilterDialog** — `QDialog` with a
  `QFormLayout` exposing all `ClusterQueryFilter` fields and
  `QDateTimeEdit` controls for start/end dates
- **HistoricalView** — Wires the filter bar VM's `filter_applied`
  callback to `HistoricalViewModel.setQueryFilter()` +
  `loadEvents()`, and writes mode/count into the filter bar labels

## Layout

```
HistoricalView (QWidget, QVBoxLayout)
├── HistoricalFilterBar (#000000)
│   ├── Mode label ("Historical" / "LIVE MONITORING")
│   ├── Time combo (24h, 3d, 7d, 30d)
│   ├── Min Energy spinbox (keV or ADU)
│   ├── Min Pixels spinbox
│   ├── ---stretch---
│   ├── "Advanced…" button → opens dialog
│   ├── "Apply" button (blue #0078d7)
│   └── Count label ("5 events")
└── QSplitter (horizontal)
    ├── EventGridWidget (dark: #2d2d2d)
    └── HistoricalEventInspector (light: #f0f0f0)
```

## Data Flow — Apply Filter

```mermaid
sequenceDiagram
    participant User
    participant Bar as HistoricalFilterBar
    participant FBVM as FilterBarViewModel
    participant View as HistoricalView
    participant HVM as HistoricalViewModel
    participant Repo as EventRepository

    User->>Bar: Click "Apply"
    Bar->>Bar: _pushToViewModel()
    Bar->>FBVM: apply()
    FBVM->>FBVM: build_filter() [keV→ADU]
    FBVM-->>View: filter_applied(ClusterQueryFilter)
    View->>View: _onFilterApplied() → store filter
    View->>View: invokeMethod(_applyPendingFilter, AutoConnection)
    View->>HVM: setQueryFilter(filter)
    View->>HVM: loadEvents()
    HVM->>Repo: query_clusters(filter)
    Repo-->>HVM: List[Cluster]
    HVM-->>View: events_changed()
    View->>View: _updateEvents() → grid.setEvents()
```

## Data Flow — Advanced Dialog

```mermaid
sequenceDiagram
    participant User
    participant Bar as HistoricalFilterBar
    participant Dlg as AdvancedFilterDialog
    participant FBVM as FilterBarViewModel
    participant View as HistoricalView

    User->>Bar: Click "Advanced…"
    Bar->>Bar: _pushToViewModel()
    Bar->>Dlg: exec()
    Dlg->>Dlg: _syncFromViewModel()
    User->>Dlg: Adjust fields, click "Apply"
    Dlg->>FBVM: _pushToViewModel()
    Dlg->>FBVM: apply()
    FBVM-->>View: filter_applied(ClusterQueryFilter)
    Dlg->>Dlg: accept() / close
    Bar->>Bar: _syncFromViewModel()
```

## Date Range

The Advanced Filter Dialog includes `QDateTimeEdit` controls for
start and end dates. When the user selects a time preset (24h, 3d,
7d, 30d), the date edits auto-fill via
`HistoricalFilterBarViewModel.compute_dates_for_preset()`:

```mermaid
sequenceDiagram
    participant User
    participant Dlg as AdvancedFilterDialog
    participant FBVM as FilterBarViewModel

    User->>Dlg: Select preset "7d"
    Dlg->>FBVM: compute_dates_for_preset("7d")
    FBVM-->>Dlg: (now - 168h, now)
    Dlg->>Dlg: Update Start/End QDateTimeEdit
    User->>Dlg: (optionally) adjust dates manually
    User->>Dlg: Click "Apply"
    Dlg->>FBVM: start_datetime = startEdit.toPython()
    Dlg->>FBVM: end_datetime = endEdit.toPython()
```

The dates are stored in the ViewModel but **not yet sent to the
EPS** — `ClusterQueryFilter` does not have date fields. See the
TODO in `EPSDataClasses.py` for the wiring plan.

## Energy Conversion

The filter bar stores energy values in **display units** (keV when
`display_energy_in_kev` is True, ADU otherwise). On `build_filter()`,
keV values are converted back to ADU:

```
adu = kev / physicsManager.kev_conversion_factor
```

This keeps the conversion contained in `HistoricalFilterBarViewModel`
and uses `PhysicsConversionManager.kev_conversion_factor` per the
project convention.

## Time Preset

`_PRESET_TO_HOURS` maps each preset key to hours:

| Key | Hours |
|-----|-------|
| `24h` | 24 |
| `3d` | 72 |
| `7d` | 168 |
| `30d` | 720 |

## Configuration Keys

| Key | Type | Default | Purpose |
|-----|------|---------|---------|
| `gui:historical:default_query_hours` | Int | 24 | Default time preset |
| `gui:raw_analysis:display_energy_in_kev` | Bool | true | Energy unit (keV vs ADU) |
