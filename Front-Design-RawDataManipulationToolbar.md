# RawDataManipulationToolbar

**Issues:** [#40](https://github.com/OSUCSVisualizationTeam/le-beta-particle-vis-lbnl/issues/40)
**Source files:** `widgets/RawDataManipulationToolbar.py`, `views/RawDataView.py`,
`viewmodels/RawDataViewModel.py`

## Overview

`RawDataManipulationToolbar` is a `QFrame` widget that owns the horizontal toolbar
at the top of the Raw Data Analysis view. It is the sole consumer of the
`active_tool_changed` and `active_hdu_changed` ViewModel callbacks for toolbar-state
purposes.

Responsibilities:

- **Tool selection** — exclusive button group for Box Select (ROI) and Magnifier tools.
- **Zoom controls** — Zoom In (+), Reset (1x), Zoom Out (-) buttons.
- **HDU indicator** — `selectedHDULabel` (`QLabel`) at the right edge showing the
  active HDU as `"HDU N"`. Blank when no file is loaded.

`RawDataView` only interacts with the toolbar through two entry points:

| Method | Called by |
|---|---|
| `setZoomControlsEnabled(bool)` | `RawDataView.updateZoom()` during a zoom transform |
| `setEnabled(bool)` | `RawDataView._setInteractionEnabled()` during clustering |

## Constructor

```python
RawDataManipulationToolbar(viewModel: RawDataViewModel)
```

Builds the UI and binds ViewModel callbacks in the constructor. No post-construction
wiring is required from the parent view.

## Callback binding

```mermaid
sequenceDiagram
    participant VM as RawDataViewModel
    participant TB as RawDataManipulationToolbar
    participant User

    User->>VM: setActiveTool(MAGNIFIER)
    VM->>VM: _notify_active_tool_changed()
    VM-->>TB: on_active_tool_changed (AutoConnection)
    TB->>TB: _updateToolButtons()
    TB->>TB: btnMagnifier.setChecked(True)
    TB->>TB: btnBoxSelect.setChecked(False)
```

```mermaid
sequenceDiagram
    participant File as FITS file
    participant VM as RawDataViewModel
    participant MVM as MosaicViewModel
    participant TB as RawDataManipulationToolbar

    File->>VM: loadFile(path)
    VM->>MVM: setCaptures(captures)
    MVM->>MVM: _selectedIndex = 0
    MVM-->>VM: selection_changed(0)
    VM->>VM: setActiveHDU(0)
    VM->>VM: _notify_active_hdu_changed()
    VM-->>TB: on_active_hdu_changed (AutoConnection)
    TB->>TB: _updateHDULabel()
    TB->>TB: selectedHDULabel.setText("HDU 0")
```

## HDU label rules

- Blank (`""`) when `RawDataViewModel.activeHDULabel` returns `None`
  (no file loaded or `_activeIndex == -1`).
- Displays `"HDU N"` (zero-based) matching the format used by `ThumbnailButton`
  in `MosaicView`.
- Updated automatically on file load (first HDU selected) and on every
  thumbnail click in `MosaicView`.
