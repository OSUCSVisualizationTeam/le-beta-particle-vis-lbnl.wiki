# Mosaic View

**Issue:** [#21](https://github.com/OSUCSVisualizationTeam/le-beta-particle-vis-lbnl/issues/21)
**Source files:** `viewmodels/MosaicViewModel.py`, `views/MosaicView.py`, `fitsconverters/fast.py`

## Overview

The Mosaic View is a horizontal scrollable strip of HDU thumbnails that acts as
a film-strip navigator. When a FITS file contains multiple HDUs, the strip
appears and lets the user click a thumbnail to switch the active HDU in the Raw
Data View. The strip is hidden when there is only one HDU.

## Interaction Flow

```mermaid
sequenceDiagram
    participant VM as RawDataViewModel
    participant MVM as MosaicViewModel
    participant Conv as FastPixmapConverter
    participant MV as MosaicView

    VM->>MVM: setCaptures(captures)
    loop Each capture
        MVM->>Conv: convert(rawData * kevFactor, VIRIDIS, vrange, LOG)
        Conv-->>MVM: uint8 grayscale buffer
    end
    MVM->>MVM: _notify_thumbnails_changed()
    MVM-->>MV: thumbnails_changed callback
    MV->>MV: refreshThumbnails()
    Note over MV: QToolButtons with icons, "HDU {i}" labels

    MV->>MV: User clicks thumbnail
    MV->>MVM: selectIndex(idx)
    MVM->>MVM: _notify_selection_changed()
    MVM-->>VM: selection_changed callback
    VM->>VM: setActiveHDU(idx)
```

## Thumbnail Generation Pipeline

1. Raw pixel data is multiplied by the keV conversion factor.
2. The result is passed through `FastPixmapConverter`, which clips to the
   visualization range, applies **LOG** scaling (default), normalizes to
   0-255 `uint8`, and skips colorization (grayscale identity).
3. Each buffer is stored in `MosaicViewModel.thumbnails`.
4. `MosaicView.refreshThumbnails()` converts each buffer to a
   `QImage(Format_Grayscale8)`, then to a `QPixmap` set as a `QToolButton`
   icon.

## Visibility Logic

`RawDataView.updateMosaicVisibility()` hides the strip when there is one or
fewer thumbnails and shows it when there are two or more.

## Configuration Keys

| Key | Type | Default | Description |
|---|---|---|---|
| `gui:mosaic:height` | Integer | `130` | Overall strip height in pixels |
| `gui:mosaic:thumbnail_height` | Integer | `100` | Individual thumbnail height |
| `gui:mosaic:scaling_function` | Enum | `log` | Scaling function: `linear`, `log`, `sqrt` |
| `global:physics:kev_conversion` | Float | `1.02857e-5` | ADU-to-keV conversion factor |
