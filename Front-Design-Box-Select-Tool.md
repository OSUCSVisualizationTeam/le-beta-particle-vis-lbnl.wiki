# ROI Tool (Box Select)

**Issue:** [#33](https://github.com/OSUCSVisualizationTeam/le-beta-particle-vis-lbnl/issues/33), [#74](https://github.com/OSUCSVisualizationTeam/le-beta-particle-vis-lbnl/issues/74)
**Source files:** `widgets/CaptureGraphicsView.py`, `widgets/_HUDBoxSelectionItem.py`, `viewmodels/RawDataViewModel.py`, `views/RawDataView.py`, `common/RoiRect.py`

The persistent ROI rectangle and its "W × H" size label now render in the
HUD layer (`_HUDBoxSelectionItem`) to stay at constant screen size across
zoom levels. See [HDU Visualization HUD](Front-Design-HDU-Visualization-HUD.md).

## Overview

The ROI tool is the default interaction tool. It combines four behaviors:

1. **Pan** — left-drag scrolls the viewport (trackpad-friendly default)
2. **ROI selection** — Shift+left-drag draws a rectangular Region of Interest
3. **Hover inspect** — hover (no button) shows pixel coordinates and keV value in the status bar
4. **Scroll-wheel panning** — scroll wheel pans vertically; Shift+scroll pans horizontally

The resulting ROI rectangle feeds into the cluster extraction pipeline, which
runs asynchronous sigma-threshold analysis on the selected region. Only one ROI
is active at a time; drawing a new one replaces the previous selection.

## Cursor Behaviour

| State | Cursor | Trigger |
|---|---|---|
| Idle / hover | `ArrowCursor` | Tool activated, no drag in progress |
| ROI dragging | `SizeAllCursor` | Shift+left mouse button pressed and held |
| Panning | `ClosedHandCursor` | Left mouse button pressed and held (no Shift) |
| Released | `ArrowCursor` | Mouse button released |

## Drawing Interaction (ROI Selection)

```mermaid
sequenceDiagram
    participant User
    participant CGV as CaptureGraphicsView
    participant RDV as RawDataView
    participant VM as RawDataViewModel
    participant BSI as BoxSelectionGraphicsItem

    User->>CGV: mousePressEvent (Shift+left button)
    CGV->>CGV: Store _boxSelectStart, set SizeAllCursor

    loop While dragging
        User->>CGV: mouseMoveEvent
        CGV->>CGV: Update _boxSelectCurrent
        CGV->>CGV: viewport().update() (triggers drawForeground)
        Note over CGV: Rubber-band rectangle rendered
    end

    User->>CGV: mouseReleaseEvent
    CGV->>CGV: Compute top/left/bottom/right from start & end
    CGV->>CGV: Reset drag state, restore OpenHandCursor
    CGV-->>RDV: boxSelectionCompleted(top, left, bottom, right)
    RDV->>VM: clearRois()
    RDV->>VM: addRoi(top, left, bottom, right)
    VM->>VM: _notify_roi_changed()
    VM-->>RDV: roi_changed callback
    RDV->>BSI: setRect(top, left, bottom, right)
    RDV->>RDV: rightSidebarTabs.setCurrentIndex(roiInfoTabIndex)
```

If the drag area is zero-size (Shift+click without dragging), `boxSelectClicked` is
emitted instead.

## ROI Info Tab Auto-Switch

When a Shift+drag commits a new ROI, `RawDataView._onBoxSelectionCompleted`
also switches the right sidebar to the **ROI Info** tab. This is an explicit
user-gesture response: programmatic ROI mutations (e.g. `clearRois` from
elsewhere in the View) do **not** trigger the switch — those flow through
`_updateBoxSelection`, which leaves tab focus alone.

The tab index is captured at construction time:

```python
self._roiInfoTabIndex = self._rightSidebarTabs.addTab(
    self._buildRoiInfoTab(), self.tr("ROI Info")
)
```

Storing the index returned by `addTab` avoids hardcoding a magic number and
keeps the switch resilient if tab order changes in the future.

## Left-Click Pan

```mermaid
sequenceDiagram
    participant User
    participant CGV as CaptureGraphicsView
    participant SB as QScrollBars

    User->>CGV: mousePressEvent (left button, no Shift)
    CGV->>CGV: Store _panStart + _panOrigin, set ClosedHandCursor

    loop While dragging
        User->>CGV: mouseMoveEvent
        CGV->>CGV: Compute delta from _panStart
        CGV->>SB: horizontalScrollBar.setValue(current - dx)
        CGV->>SB: verticalScrollBar.setValue(current - dy)
        CGV->>CGV: Update _panStart
    end

    User->>CGV: mouseReleaseEvent (left button)
    CGV->>CGV: Clear _panStart/_panOrigin, restore OpenHandCursor
    Note over CGV: If mouse moved < 3px from _panOrigin,<br/>emit boxSelectClicked (click-to-dismiss)
```

## Scroll-Wheel Panning

```mermaid
sequenceDiagram
    participant User
    participant CGV as CaptureGraphicsView
    participant SB as QScrollBars

    User->>CGV: wheelEvent (no modifier)
    CGV->>SB: verticalScrollBar.setValue(current - angleDelta.y)

    User->>CGV: wheelEvent (Shift held)
    CGV->>SB: horizontalScrollBar.setValue(current - angleDelta.y)
```

Uses raw `angleDelta` (not normalized to 1/-1) for proportional scroll speed.

## Hover Inspect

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

## Status Bar Hint

When `show_tool_hints` is enabled (default), the status bar displays a right-aligned
hint — "⇧ Shift + drag to select ROI" — while the ROI tool is active. The hint is
hidden when switching to the Magnifier tool or when `show_tool_hints` is disabled.

## Click-to-Dismiss

Clicking inside the graphics view while the ROI tool is active but
*outside* the current ROI dismisses the selection. This works for both
Shift+clicks (zero-area selection) and plain left-clicks (pan that moved < 3px):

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

## Scrollbar Styling

The graphics view uses dark-themed scrollbars (12 px track, rounded handles,
hidden arrow buttons) matching `MosaicView`'s scrollbar style. Styles are
defined in `RawDataView._Style.GRAPHICS_VIEW`.

## Configuration Keys

| Key | Type | Default | Description |
|---|---|---|---|
| `gui:raw_analysis:box_select_color` | String | `#00BFFF` | CSS color for the ROI rectangle border and fill |
| `gui:raw_analysis:box_select_border_width` | Integer | `2` | Border width (px) for the ROI rectangle |
