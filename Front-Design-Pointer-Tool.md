# Pointer Tool

**Issue:** [#41](https://github.com/OSUCSVisualizationTeam/le-beta-particle-vis-lbnl/issues/41)
**Source files:** `widgets/CaptureGraphicsView.py`, `viewmodels/RawDataViewModel.py`, `views/RawDataView.py`

## Overview

The Pointer is the default interaction tool. It provides two behaviors:
**pan** (click-drag to scroll the viewport) and **inspect** (hover to see
pixel coordinates and keV value in the status bar).

## Pan

```mermaid
sequenceDiagram
    participant User
    participant CGV as CaptureGraphicsView
    participant SB as QScrollBars

    User->>CGV: mousePressEvent (left button)
    CGV->>CGV: Store _panStart, set ClosedHandCursor

    loop While dragging
        User->>CGV: mouseMoveEvent
        CGV->>CGV: Compute delta from _panStart
        CGV->>SB: horizontalScrollBar.setValue(current - dx)
        CGV->>SB: verticalScrollBar.setValue(current - dy)
        CGV->>CGV: Update _panStart
    end

    User->>CGV: mouseReleaseEvent
    CGV->>CGV: Clear _panStart, restore CrossCursor
```

## Inspect (Pixel Hover)

```mermaid
sequenceDiagram
    participant CGV as CaptureGraphicsView
    participant RDV as RawDataView
    participant VM as RawDataViewModel

    CGV->>CGV: mouseMoveEvent (no drag)
    CGV->>CGV: mapToScene -> pixelHovered(row, col)
    CGV-->>RDV: pixelHovered signal
    RDV->>VM: setPointerHoverPosition(row, col)
    VM->>VM: Clamp to image bounds
    VM->>VM: _notify_pointer_hover_changed()
    VM-->>RDV: pointer_hover_changed callback
    RDV->>RDV: _updatePointerStatus()
    Note over RDV: Status label: "X: col  Y: row  Value: keV keV"
```

## Mouse Leave

When the cursor exits the graphics view, `CaptureGraphicsView` emits the
`mouseLeft` signal. `RawDataView` connects this directly to
`viewModel.clearPointerHover()`, which sets the hover position to `None` and
clears the status label.

## Configuration Keys

No keys are specific to this tool. The keV value displayed in the status bar
uses `global:physics:kev_conversion` (default `1.02857e-5`).
