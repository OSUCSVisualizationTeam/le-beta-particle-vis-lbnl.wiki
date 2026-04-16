# EnergyClusterWidget

Reusable `QLabel` subclass that encapsulates the full
ndarray → QImage → QPixmap conversion pipeline for cluster
energy thumbnails.

## API

### Instance usage

```python
widget = EnergyClusterWidget(size=256)
widget.setCluster(cluster.data, colormap)
```

### Static usage (no widget instantiation)

```python
pixmap = EnergyClusterWidget.to_pixmap(data, colormap, size=140)
```

### Hover tooltip (opt-in)

```python
widget = EnergyClusterWidget(size=256, enable_hover_tooltip=True)
widget.set_kev_converter(physicsManager.adu_to_kev)
widget.setCluster(cluster.data, colormap)
```

When `enable_hover_tooltip=True` and a converter has been set, hovering a
data pixel shows a tooltip with that pixel's energy in keV. Hovering a
padded (zero-filled) pixel hides the tooltip. The flag defaults to
`False` so small grid/list thumbnails stay silent.

## Methods

| Method | Kind | Description |
|--------|------|-------------|
| `__init__(size, parent, enable_hover_tooltip)` | Constructor | Fixed-size QLabel; opt-in hover tooltip |
| `setCluster(data, colormap)` | Instance | Renders and sets pixmap |
| `set_kev_converter(converter)` | Instance | Sets ADU→keV callable for tooltip |
| `to_pixmap(data, colormap, size)` | Static | Returns QPixmap |
| `clear()` | Instance | Clears the label |

## Consumers

| Widget | Usage | Hover |
|--------|-------|-------|
| `EventGridWidget` | `to_pixmap()` static in `_make_thumbnail()` | — |
| `ClusteredEventWidget` | Widget instance in `_createThumbnailLabel()` | off |
| `HistoricalEventInspector` | Widget instance for 256×256 detail view | on |
| `FeaturedClusterWidget` (Live Mode) | Widget instance for featured cluster | on |
| `DetectedClusterCollectionWidget` (Live Mode) | `to_pixmap()` static per cell | — |

## Conversion Pipeline

```mermaid
sequenceDiagram
    participant Caller
    participant ECW as EnergyClusterWidget
    participant Gen as generate_cluster_thumbnail
    participant QI as QImage
    participant QP as QPixmap

    Caller->>ECW: to_pixmap(data, colormap, size)
    ECW->>Gen: generate_cluster_thumbnail(data, colormap, pad_to_square=True)
    Gen->>Gen: render buffer (Fast or OpenCV converter)
    Gen->>Gen: pad shorter axis to square with zeros
    Gen-->>ECW: uint8 ndarray (square, 2D or 3D)
    ECW->>QI: QImage(buffer, w, h, format)
    ECW->>QP: QPixmap.fromImage(q_img.copy())
    alt size provided
        ECW->>QP: scaled(size, size, KeepAspectRatio)
    end
    QP-->>Caller: QPixmap
```

## Aspect Ratio Preservation

`to_pixmap` always passes `pad_to_square=True` to `generate_cluster_thumbnail`.
The shorter axis of a non-square cluster (e.g. a `3 × 9` strip) is padded
symmetrically with zeros so the buffer reaching `QImage` is square. Black
is the correct fill colour: both rendering paths (`FastPixmapConverter` and
`OpenCVBasedConverter`) map a zero-energy pixel to black, so padding pixels
are visually indistinguishable from genuine empty cells, and the dark
container background masks any seam.

This means downstream consumers can paint the resulting `QPixmap` into a
square cell without aspect-ratio hints and the cluster still renders
correctly centered, instead of being horizontally or vertically stretched.

## Hover Tooltip Flow

```mermaid
sequenceDiagram
    participant User
    participant ECW as EnergyClusterWidget
    participant Conv as kev_converter
    participant QT as QToolTip

    User->>ECW: mouseMoveEvent(x, y)
    ECW->>ECW: map (x, y) → data (row, col) using padding + scale
    alt inside real data bounds
        ECW->>Conv: adu_to_kev(data[row, col])
        Conv-->>ECW: kev
        ECW->>QT: showText(globalPos, "X.XXX keV")
    else on padded border
        ECW->>QT: hideText()
    end
    User->>ECW: leaveEvent
    ECW->>QT: hideText()
```

The widget's on-screen size is a square of side `_size`, and the pixmap
fills it exactly (source buffer is already padded to square, then scaled
with `KeepAspectRatio`). With `side = max(h, w)` and offsets
`((side - h) // 2, (side - w) // 2)`, the widget coordinate maps back
to a data index by inverse-scaling and subtracting the pad offset. A
result outside `[0, h) × [0, w)` means the cursor is on padding.
