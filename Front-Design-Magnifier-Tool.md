# Magnifier Tool

**Issue:** [#42](https://github.com/OSUCSVisualizationTeam/le-beta-particle-vis-lbnl/issues/42)
**Source files:** `widgets/MagnifierGraphicsItem.py`, `widgets/_HUDMagnifierBorderItem.py`, `widgets/CaptureGraphicsView.py`, `viewmodels/RawDataViewModel.py`

## Overview

The Magnifier renders an enlarged view of a small pixel region. The
magnified pixmap region renders in the main scene via `MagnifierGraphicsItem`
and zooms with the view, while the border, value panel (Min/Max/Val/Zoom),
and hint lines render in the HUD layer via `_HUDMagnifierBorderItem` so
they stay at constant screen size. See [HDU Visualization HUD](Front-Design-HDU-Visualization-HUD.md).

## Position Tracking

```mermaid
sequenceDiagram
    participant CGV as CaptureGraphicsView
    participant RDV as RawDataView
    participant VM as RawDataViewModel
    participant MGI as MagnifierGraphicsItem

    CGV->>CGV: mouseMoveEvent -> pixelHovered(row, col)
    CGV-->>RDV: pixelHovered signal
    RDV->>VM: setMagnifierPosition(row, col)
    VM->>VM: Clamp to image bounds
    VM->>VM: _notify_magnifier_position_changed()
    VM-->>RDV: magnifier_position_changed callback
    RDV->>MGI: setPixelPos(row, col)
    Note over MGI: Crops source region, repaints
```

## Magnification Control

```mermaid
sequenceDiagram
    participant CGV as CaptureGraphicsView
    participant VM as RawDataViewModel
    participant RDV as RawDataView
    participant MGI as MagnifierGraphicsItem

    CGV->>CGV: Scroll wheel or +/- key
    CGV-->>RDV: magnificationDeltaRequested(+1 or -1)
    RDV->>VM: adjustMagnification(delta)
    VM->>VM: factor += delta * step, clamp [min, max]
    VM->>VM: _notify_magnifier_state_changed()
    VM-->>RDV: magnifier_state_changed callback
    RDV->>MGI: setMagnificationFactor(factor)
```

## Arrow Key Nudging

Arrow keys emit `pixelNudgeRequested(drow, dcol)` from `CaptureGraphicsView`.
`RawDataView` forwards this to `viewModel.moveMagnifier(drow, dcol)`, which
offsets the current position by `delta * magnifier_move_step` and fires the
position-changed callback.

## Display Layout

The overlay consists of two adjacent areas:

```
+---------------------+------------------+
|                     | Min:  0.012 keV  |
|   Magnified Image   | Max:  1.340 keV  |
|   (127 x 127 px)    | Val:  0.530 keV  |
|                     | Zoom: 3.0x       |
|                     | Arrow keys: move |
|                     | Scroll: zoom     |
+---------------------+------------------+
```

- **Left:** A square showing the cropped and upscaled source region. Blue 2 px
  border. The effective source side is `displaySize / magnificationFactor`
  (minimum 9 px).
- **Right:** Translucent black panel with Min, Max, Central values, and Zoom
  factor formatted in scientific notation with the configured unit label
  (`keV`). The zoom label updates in real-time as the magnification changes.
  Optional hint lines appear below in gray.

## Source Data Pipeline

After each render cycle, `RawDataView.updateImage()` calls
`magnifierItem.setSourceData(pixmap, rawData, conversionFunc)` so the
magnifier always operates on the latest rendered pixmap and raw numpy array.

## Z-Order

The `MagnifierGraphicsItem` sits at z-value **100** (topmost overlay).
`BoxSelectionGraphicsItem` sits at **50**.

## Configuration Keys

| Key | Type | Default | Description |
|---|---|---|---|
| `gui:raw_analysis:magnifier_display_size` | Integer | `127` | Side length of the square overlay |
| `gui:raw_analysis:magnifier_default_factor` | Float | `3.0` | Initial magnification factor |
| `gui:raw_analysis:magnifier_min_factor` | Float | `1.0` | Minimum magnification |
| `gui:raw_analysis:magnifier_max_factor` | Float | `100.0` | Maximum magnification |
| `gui:raw_analysis:magnifier_factor_step` | Float | `0.5` | Delta per scroll tick or key press |
| `gui:raw_analysis:magnifier_move_step` | Integer | `1` | Arrow key pixel step |
| `gui:raw_analysis:show_tool_hints` | Boolean | `true` | Show hint lines below value labels |
