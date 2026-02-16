# Box Select Tool

**Issue:** [#33](https://github.com/OSUCSVisualizationTeam/le-beta-particle-vis-lbnl/issues/33)
**Source files:** `widgets/CaptureGraphicsView.py`, `widgets/BoxSelectionGraphicsItem.py`, `viewmodels/RawDataViewModel.py`, `views/RawDataView.py`, `common/RoiRect.py`

## Overview

The Box Select tool lets users draw a rectangular Region of Interest (ROI) on
the capture image. The resulting rectangle feeds into the cluster extraction
pipeline, which runs asynchronous sigma-threshold analysis on the selected
region. Only one ROI is active at a time; drawing a new one replaces the
previous selection.

## Cursor Behaviour

| State | Cursor | Trigger |
|---|---|---|
| Idle | `ArrowCursor` | Tool activated, no drag in progress |
| Dragging | `SizeAllCursor` | Left mouse button pressed and held |
| Released | `ArrowCursor` | Left mouse button released |

## Drawing Interaction

```mermaid
sequenceDiagram
    participant User
    participant CGV as CaptureGraphicsView
    participant RDV as RawDataView
    participant VM as RawDataViewModel
    participant BSI as BoxSelectionGraphicsItem

    User->>CGV: mousePressEvent (left button)
    CGV->>CGV: Store _boxSelectStart, set SizeAllCursor

    loop While dragging
        User->>CGV: mouseMoveEvent
        CGV->>CGV: Update _boxSelectCurrent
        CGV->>CGV: viewport().update() (triggers drawForeground)
        Note over CGV: Rubber-band rectangle rendered
    end

    User->>CGV: mouseReleaseEvent
    CGV->>CGV: Compute top/left/bottom/right from start & end
    CGV->>CGV: Reset drag state, restore ArrowCursor
    CGV-->>RDV: boxSelectionCompleted(top, left, bottom, right)
    RDV->>VM: clearRois()
    RDV->>VM: addRoi(top, left, bottom, right)
    VM->>VM: _notify_roi_changed()
    VM-->>RDV: roi_changed callback
    RDV->>BSI: setRect(top, left, bottom, right)
```

If the drag area is zero-size (click without dragging), `boxSelectClicked` is
emitted instead.

## Click-to-Dismiss

Clicking inside the graphics view while the Box Select tool is active but
*outside* the current ROI dismisses the selection:

1. `CaptureGraphicsView` emits `boxSelectClicked(row, col)`.
2. `RawDataView._onBoxSelectClicked()` checks whether the click is inside the
   last ROI's bounding box.
3. If the click is outside, `viewModel.clearRois()` is called, which fires
   `roi_changed` and causes `BoxSelectionGraphicsItem.clear()`.

## Rubber-Band Overlay

During a drag, `CaptureGraphicsView.drawForeground()` paints a transient
rectangle between `_boxSelectStart` and `_boxSelectCurrent`:

- **Border:** `#00BFFF`, 1.5 px cosmetic pen, `Qt.DashLine`
- **Fill:** White with ~0.1 alpha (`QColor(255, 255, 255, 26)`)

The rectangle is normalized so it renders correctly regardless of drag
direction. It disappears once the mouse is released.

## Persistent Selection (BoxSelectionGraphicsItem)

After the drag completes, a `BoxSelectionGraphicsItem` renders the committed
ROI on the scene:

- **Z-order:** 50 (below the magnifier at 100)
- **Border:** Solid line, configurable color and width
- **Fill:** White with ~0.1 alpha
- **Size label:** A `W x H` tag drawn below the rectangle in a rounded dark
  chip (black at ~78 % opacity, white text, 9 pt sans-serif)

The item is cleared when the user dismisses the ROI or draws a new one.

## Configuration Keys

| Key | Type | Default | Description |
|---|---|---|---|
| `gui:raw_analysis:box_select_color` | String | `#00BFFF` | CSS color for the ROI rectangle border and fill |
| `gui:raw_analysis:box_select_border_width` | Integer | `2` | Border width (px) for the ROI rectangle |
