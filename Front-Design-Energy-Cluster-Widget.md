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

## Methods

| Method | Kind | Description |
|--------|------|-------------|
| `__init__(size, parent)` | Constructor | Fixed-size QLabel |
| `setCluster(data, colormap)` | Instance | Renders and sets pixmap |
| `to_pixmap(data, colormap, size)` | Static | Returns QPixmap |
| `clear()` | Instance | Clears the label |

## Consumers

| Widget | Usage |
|--------|-------|
| `EventGridWidget` | `to_pixmap()` static in `_make_thumbnail()` |
| `ClusteredEventWidget` | Widget instance in `_createThumbnailLabel()` |
| `HistoricalEventInspector` | Widget instance for 256×256 detail view |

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
