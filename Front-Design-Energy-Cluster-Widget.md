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
    ECW->>Gen: generate_cluster_thumbnail(data, colormap)
    Gen-->>ECW: uint8 ndarray (2D or 3D)
    ECW->>QI: QImage(buffer, w, h, format)
    ECW->>QP: QPixmap.fromImage(q_img.copy())
    alt size provided
        ECW->>QP: scaled(size, size, KeepAspectRatio)
    end
    QP-->>Caller: QPixmap
```
