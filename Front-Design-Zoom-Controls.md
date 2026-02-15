# Zoom Controls

**Issue:** [#44](https://github.com/OSUCSVisualizationTeam/le-beta-particle-vis-lbnl/issues/44)
**Source files:** `viewmodels/RawDataViewModel.py`, `views/RawDataView.py`

## Overview

Three buttons in the left toolbar control the scale of the graphics view:
**Zoom In** (`+`), **Reset Zoom** (`1x`), and **Zoom Out** (`-`). The scale
is clamped to `[0.1, 1000.0]`.

## Interaction Flow

```mermaid
sequenceDiagram
    participant User
    participant RDV as RawDataView
    participant VM as RawDataViewModel
    participant CGV as CaptureGraphicsView

    User->>RDV: Click Zoom In button
    RDV->>VM: zoomIn()
    VM->>VM: scale *= zoom_step_factor (1.2)
    VM->>VM: Clamp to [0.1, 1000.0]
    VM->>VM: _notify_scale_changed()
    VM-->>RDV: scale_changed callback
    Note over RDV: QMetaObject.invokeMethod (thread-safe)
    RDV->>RDV: updateZoom()
    RDV->>RDV: Set WaitCursor, disable zoom buttons
    RDV->>CGV: setTransform(QTransform().scale(s, s))
    RDV->>RDV: Re-enable buttons, restore cursor
```

`zoomOut()` divides by the step factor. `resetZoom()` sets the scale back to
`1.0`.

## UX Feedback

During the transform update, `RawDataView.updateZoom()` sets an override
`WaitCursor` and disables the three zoom buttons to prevent rapid re-entry.
Both are restored once the transform is applied.

## Configuration Keys

| Key | Type | Default | Description |
|---|---|---|---|
| `gui:raw_analysis:zoom_step_factor` | Float | `1.2` | Multiplier per zoom step |
