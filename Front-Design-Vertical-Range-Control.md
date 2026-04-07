# Vertical Range Control

**Issue:** [#46](https://github.com/OSUCSVisualizationTeam/le-beta-particle-vis-lbnl/issues/46)
(consolidates [#45](https://github.com/OSUCSVisualizationTeam/le-beta-particle-vis-lbnl/issues/45)
and [#30](https://github.com/OSUCSVisualizationTeam/le-beta-particle-vis-lbnl/issues/30))
**Source files:** `widgets/VerticalRangeControl.py`, `fitsconverters/colormaps.py`

## Overview

A unified vertical widget combining a dual-handle range slider with a colormap
gradient legend. It controls the keV visualization range for the active HDU in
the Raw Data View.

## Layout

```
  Max: 20.0 keV      <- lblAbsMax
  [  spinMax  ]       <- QDoubleSpinBox (upper bound)
  +----------+
  | gradient | slider <- GradientBar + QRangeSlider (stacked)
  | bar      |           via QStackedLayout (StackAll)
  +----------+
  [  spinMin  ]       <- QDoubleSpinBox (lower bound)
  Min: 0.0 keV       <- lblAbsMin
```

The `GradientBar` renders a vertical colormap ramp via
`generate_gradient_pixmap()`. The `QRangeSlider` from `superqt` overlays it
with a transparent background.

## Slider Change Flow

```mermaid
sequenceDiagram
    participant Slider as QRangeSlider
    participant VRC as VerticalRangeControl
    participant GB as GradientBar
    participant RDV as RawDataView
    participant VM as RawDataViewModel

    Slider->>VRC: valueChanged(lo_int, hi_int)
    VRC->>VRC: _onSliderChanged()
    VRC->>VRC: Convert ints to floats (_from_slider)
    VRC->>VRC: Block spinbox signals
    VRC->>VRC: Sync spinbox values
    VRC->>VRC: Unblock spinbox signals
    VRC->>GB: updateRatios(vmin_ratio, vmax_ratio)
    GB->>GB: _updatePixmap()
    VRC-->>RDV: rangeChanged(vmin, vmax) signal
    RDV->>VM: setVisualizationRange(vmin, vmax)
    VM->>VM: _request_render()
```

## Spinbox Change Flow

```mermaid
sequenceDiagram
    participant SpinBox as QDoubleSpinBox
    participant VRC as VerticalRangeControl
    participant GB as GradientBar
    participant RDV as RawDataView
    participant VM as RawDataViewModel

    SpinBox->>VRC: editingFinished
    VRC->>VRC: _onSpinBoxChanged()
    VRC->>VRC: Swap if min > max
    VRC->>VRC: Block slider signals
    VRC->>VRC: Sync slider positions (_to_slider)
    VRC->>VRC: Unblock slider signals
    VRC->>GB: updateRatios(vmin_ratio, vmax_ratio)
    GB->>GB: _updatePixmap()
    VRC-->>RDV: rangeChanged(vmin, vmax) signal
    RDV->>VM: setVisualizationRange(vmin, vmax)
    VM->>VM: _request_render()
```

## Signal Blocking

Both `_onSliderChanged` and `_onSpinBoxChanged` block the other widget's
signals before syncing its value. This prevents feedback loops where a slider
change triggers a spinbox update which re-triggers the slider. The public
`setValues(vmin, vmax)` method blocks signals on **all** child widgets so that
programmatic updates (e.g., from `updateImage`) never emit `rangeChanged`.

## Float-to-Integer Slider Mapping

The `QRangeSlider` operates on integers. `VerticalRangeControl` maps between
floats and integer slider positions using 1000 discrete steps (configurable):

- **`_to_slider(val)`**: `int((val - abs_min) / (abs_max - abs_min) * steps)`
- **`_from_slider(val)`**: `abs_min + (val / steps) * (abs_max - abs_min)`

## Tooltip

An event filter on the slider intercepts `MouseMove` events. It computes the
float keV value from the cursor's vertical position and shows a styled HTML
tooltip via `QToolTip.showText()`.

The tooltip stylesheet is **not** defined locally — both the HTML span used
by `_getTooltipText` and the `QToolTip { ... }` rule embedded in the
`AUTO_RANGE_BUTTON` stylesheet pull from `theme.TooltipStyle`:

| Constant | Use |
|---|---|
| `TooltipStyle.BODY` | Property body, embedded in HTML `<span style='…'>` wrappers and inside `QToolTip { … }` rules |
| `TooltipStyle.QSS` | Convenience full rule (`QToolTip { BODY }`) for direct insertion into widget stylesheets |

Centralizing here ensures the toolbar buttons in `RawDataView` (which used
to render bold tooltips because they inherited their parent's
`font-weight: bold`) match the auto-range button's clean style. A future
issue will move all of this into a single global QSS sheet — until then,
`TooltipStyle` is the single source of truth.

## Dynamic Gradient Compression

**Issue:** [#90](https://github.com/OSUCSVisualizationTeam/le-beta-particle-vis-lbnl/issues/90)

The `GradientBar` compresses the full colormap between the two slider handles.
Regions above the upper handle are filled with the top-end color; regions below
the lower handle are filled with the bottom-end color.

`VerticalRangeControl._updateGradientRatios()` converts the current spinbox
values to 0-1 ratios relative to the absolute range and calls
`GradientBar.updateRatios(vmin_ratio, vmax_ratio)`.  This helper is invoked
from `_onSliderChanged`, `_onSpinBoxChanged`, and `setValues` so the gradient
stays in sync with every user or programmatic change.

Under the hood, `GradientBar._updatePixmap()` delegates to
`generate_gradient_pixmap()` which in turn calls `generate_gradient_array()`
(pure NumPy + cv2, no Qt) — see [colormapping.md](<Front-Design-Colormapping>) for details.

## Configuration Keys

| Key | Type | Default | Description |
|---|---|---|---|
| `gui:raw_analysis:vis_range_min` | Float | `0.0` | Default lower keV threshold |
| `gui:raw_analysis:vis_range_max` | Float | `20.0` | Default upper keV threshold |
