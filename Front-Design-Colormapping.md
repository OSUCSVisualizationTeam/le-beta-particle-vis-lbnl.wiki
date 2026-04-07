# Colormapping

**Issue:** [#29](https://github.com/OSUCSVisualizationTeam/le-beta-particle-vis-lbnl/issues/29)
**Source files:** `fitsconverters/interface.py`, `fitsconverters/opencv.py`, `fitsconverters/fast.py`, `fitsconverters/colormaps.py`

## Overview

Two converter implementations extend the `Fits2QPixmapConverter` abstract base
class.  `OpenCVBasedConverter` produces full-color RGB buffers for the main Raw
Data View, while `FastPixmapConverter` produces grayscale buffers optimized for
mosaic thumbnails.

## 5-Step Pipeline

All converters follow the same abstract pipeline defined in
`Fits2QPixmapConverter`:

```mermaid
graph LR
    A[Clip] --> B[Scale] --> C[Normalize] --> D[Colorize] --> E[Buffer]
```

| Step | Method | Description |
|---|---|---|
| Clip | `_clip()` | Clamp values to `[vmin, vmax]` |
| Scale | `_scale()` | Apply LOG, SQRT, or LINEAR transform |
| Normalize | `_normalize()` | Map to `0-255 uint8` |
| Colorize | `_colorize()` | Apply false-color via `cv2.applyColorMap` (OpenCV) or identity (Fast) |
| Buffer | `_to_buffer()` | Return contiguous `uint8` array |

## Rendering Sequence

```mermaid
sequenceDiagram
    participant Worker as RawDataViewModel (render thread)
    participant Conv as OpenCVBasedConverter
    participant View as RawDataView

    Worker->>Conv: convert(data * kevFactor, colormap, vrange, scaling)
    Conv->>Conv: _clip(vmin, vmax)
    Conv->>Conv: _scale(scaling, max_val)
    Conv->>Conv: _normalize(max_val)
    Conv->>Conv: _colorize(colormap)
    Note right of Conv: Lazy import cv2
    Conv->>Conv: _to_buffer()
    Conv-->>Worker: RGB uint8 buffer
    Worker->>Worker: _notify_image_changed()
    Worker-->>View: image_changed callback
    View->>View: QImage(Format_RGB888) -> QPixmap
```

## Converters

| Converter | Output | Colorize | Use Case |
|---|---|---|---|
| `OpenCVBasedConverter` | RGB | `cv2.applyColorMap` + BGR-to-RGB | Main image in Raw Data View |
| `FastPixmapConverter` | Grayscale | Identity (no color) | Mosaic thumbnails |

`FastPixmapConverter` ignores the `vmax` from the range and uses the data's
local maximum, giving thumbnails auto-leveled contrast.

## Colormaps

The `Colormap` enum exposes nine values:

`VIRIDIS` | `PLASMA` | `INFERNO` | `MAGMA` | `JET` | `BONE` | `HOT` | `COOL` | `GRAYSCALE`

`get_cv2_colormap_id()` and `generate_gradient_pixmap()` both use **lazy
`import cv2`** so the module can be imported in headless CI without OpenCV
installed.

### Grayscale Mode

When `Colormap.GRAYSCALE` is selected, `OpenCVBasedConverter._colorize()` skips
`cv2.applyColorMap` and returns an RGB array where R=G=B equals the normalized
uint8 value. The output shape remains `(H, W, 3)` so the View's
`QImage.Format_RGB888` path is unaffected. Similarly, `generate_gradient_array()`
produces a white-to-black gradient without importing cv2.

## Scaling Functions

The `ScalingFunction` enum (`interface.py`):

| Value | Transform |
|---|---|
| `LINEAR` | `x / max` |
| `LOG` | `log1p(x) / log1p(max)` |
| `SQRT` | `sqrt(x) / sqrt(max)` |

## Scaling Selector

The active scaling function is controlled from the UI via the Scaling dropdown
in the Visualization tab. It is stored in `RawDataViewModel._scalingFunction`
and passed to `converter.convert()` on every render.

```mermaid
sequenceDiagram
    participant View as RawDataView
    participant VM as RawDataViewModel
    participant Conv as OpenCVBasedConverter

    View->>VM: setScalingFunction("log")
    VM->>VM: _scalingFunction = LOG
    VM->>VM: _request_render()
    VM->>Conv: convert(data, cmap, vrange, scaling=LOG)
    Conv->>Conv: _scale(LOG, max_val)
    Conv-->>VM: RGB buffer
    VM->>VM: _notify_image_changed()
    VM-->>View: image_changed callback
```

## Gradient Generation

### `generate_gradient_array(name, vmin_ratio=0.0, vmax_ratio=1.0, width=20, height=256)`

Pure NumPy + cv2 function that returns an `(height, width, 3)` RGB `uint8`
array. The full colormap is compressed into the `[vmin_ratio, vmax_ratio]`
band. Rows outside the band are filled with the respective end-cap color.

- **Degenerate case:** when `vmin_ratio ≈ vmax_ratio`, the entire array is
  filled with the single color at that ratio.
- Ratios are clamped to `[0, 1]` and swapped if inverted.

### `generate_gradient_pixmap(name, vmin_ratio=0.0, vmax_ratio=1.0, width=20, height=256)`

Delegates to `generate_gradient_array` for the pixel data, then wraps the
result in a `QPixmap` (PySide6 imported lazily). Used by
`VerticalRangeControl`'s `GradientBar` to render the legend alongside the
range slider.

## Configuration Keys

| Key | Type | Default | Description |
|---|---|---|---|
| `gui:raw_analysis:default_colormap` | String | `viridis` | Initial colormap for the main view |
| `gui:raw_analysis:default_scaling_function` | Enum (Str) | `linear` | Transfer function for main Raw Data View |
| `gui:raw_analysis:vis_range_min` | Float | `0.0` | Lower keV threshold |
| `gui:raw_analysis:vis_range_max` | Float | `20.0` | Upper keV threshold |
| `global:physics:kev_conversion` | Float | `1.02857e-5` | ADU-to-keV conversion factor |
