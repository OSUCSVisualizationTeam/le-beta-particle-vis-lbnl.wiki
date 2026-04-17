# Live Mode Screensaver

_Owner: Juan Guerrero | Date: 2026-04-13 | Issue: #34_

## Overview

The Live Mode Screensaver is a fullscreen, non-interactive display that
shows incoming classified beta-particle clusters as an animated grid.
It serves as a kiosk/presentation mode for LBNL demonstrations.

The feature follows the MVVM pattern: a pure-Python `LiveModeViewModel`
manages state and subscribes to the `EventHandler` pub/sub system, while
`LiveModeView` (a `QDialog`) renders the UI.

## Architecture

### Module structure

```
src/le_beta_vis/frontend/livemode/
  __init__.py
  LiveModeViewModel.py            # Pure Python ViewModel (no Qt)
  LiveModeView.py                 # Fullscreen QDialog (shell)
  IncomingDataQueue.py            # Thread-safe bounded queue with partition pointer
  FreshClusterProvider.py         # Live event → Cluster adapter (EventHandler subscription)
  FallbackClusterProvider.py      # EPS database → Cluster adapter (EventRepository)
  widgets/
    __init__.py
    FeaturedClusterWidget.py               # Left panel: featured image, gradient, stats, histogram
    DetectedClusterCollectionWidget.py     # Right panel: animated snake-path grid
    _ScaleGradientWidget.py                # Vertical colormap gradient bar (package-internal)

src/le_beta_vis/common/
  ClusterProvider.py              # ClusterProvider ABC + NoOpClusterProvider
```

### Dependencies

- `ClusterProvider` (ABC, `src/le_beta_vis/common/ClusterProvider.py`)
- `FreshClusterProvider` (live event adapter, owns EventHandler subscription)
- `FallbackClusterProvider` (EPS database adapter, wraps EventRepository)
- `IncomingDataQueue` (unified bounded queue)
- `FeaturedClusterWidget` (left panel widget, owns featured rendering)
- `DetectedClusterCollectionWidget` (right panel widget, owns grid animation)
- `ClusterDetailWidget` (shared with Historical Inspector, used by FeaturedClusterWidget)
- `EnergyClusterWidget` (featured cluster rendering, used by FeaturedClusterWidget)
- `InteractiveHistogramWidget` (energy histogram, used by FeaturedClusterWidget)
- `EventHandler` + `EventEnvelope` (pub/sub system)
- `EventRepository` (fallback data source)
- `ThumbnailLoaderService` (async FITS pixel data extraction)

## Data Flow

### Pipeline overview

The cluster display pipeline uses a single `IncomingDataQueue` fed by
two `ClusterProvider` implementations. Fresh clusters (from live events)
take priority; fallback clusters (from the EPS database) backfill empty
slots to keep the grid full at all times.

```mermaid
sequenceDiagram
    participant EPS as EPS / push_clusters.py
    participant ZMQ as ZMQEventHandlerSource
    participant EH as EventHandler
    participant FP as FreshClusterProvider
    participant FB as FallbackClusterProvider
    participant Q as IncomingDataQueue
    participant VM as LiveModeViewModel
    participant TLS as ThumbnailLoaderService
    participant View as LiveModeView
    participant Grid as DetectedClusterCollectionWidget

    Note over VM: activate()
    VM->>FP: activate() (subscribe to EventHandler)
    VM->>FB: fetch(capacity) via daemon thread
    FB->>Q: append_fallback(clusters)
    Q-->>VM: grid_changed callback
    VM-->>View: grid_changed → populate grid

    EPS->>ZMQ: cluster.classified (ZMQ PUB)
    ZMQ->>EH: EventEnvelope
    EH->>FP: callback (bg thread)
    FP->>FP: _cluster_from_payload → Cluster(data=None)
    FP->>FP: buffer in internal deque

    loop Every advance_interval_ms
        View->>VM: advance() → count (0 or 1)
        VM->>Q: dequeue_front() → featured cluster
        VM-->>View: featured_changed callback
        View->>View: renderFeaturedPanel(cluster)
        VM->>FP: fetch(capacity) → fresh clusters
        VM->>Q: insert_fresh(fresh)
        VM->>TLS: request_cluster_data(cluster) for data=None clusters
        TLS-->>VM: _on_cluster_data_loaded (bg thread)
        VM-->>View: grid_changed callback
        VM->>FB: _schedule_refill(slots_needed) via daemon
        FB->>Q: append_fallback(clusters)
        View->>Grid: animateAdvance(grid, count=1)
    end
```

### IncomingDataQueue

A thread-safe bounded queue with a partition pointer separating fresh
clusters from fallback clusters:

```
[fresh_0, ..., fresh_n-1 | pointer | fallback_0, ..., fallback_m-1, None, ...]
 ←── fresh section ──→              ←── fallback section ──→         ←─ empty ─→
```

- **Capacity** = `rows × cols` (fixed at construction)
- Slots `0..pointer-1` = fresh clusters (from live events)
- Slots `pointer..` = fallback clusters (from EPS) or `None` (empty)
- `dequeue_front()` removes slot[0] for the featured panel, shifts left
- `insert_fresh()` inserts at the pointer, pushes fallback right
- `append_fallback()` fills `None` slots from pointer onward (cross-thread safe)

### FreshClusterProvider

Owns the EventHandler subscription for `cluster.classified` events.
The callback creates `Cluster` objects with `data=None` (metadata only:
sigma, energy, classification, fits_id, cluster_id). Real pixel data is
loaded asynchronously by the ViewModel via `ThumbnailLoaderService`.

Internal buffer: `collections.deque(maxlen=2000)` fed by the EventHandler
worker thread. `fetch(count)` drains the buffer FIFO on the main thread.

### FallbackClusterProvider

Wraps `EventRepository.query_recent_clusters_sync()`, which returns
clusters newest-first via server-side `ORDER BY date DESC` with
`LIMIT/OFFSET` paging. The provider walks a cursor across successive
`fetch(count)` calls so repeated pulls do not return the same rows,
and wraps the cursor to `0` once the backend is exhausted. The sync
variant is used because the provider is only called from daemon
threads — bouncing through an async callback would serve no purpose.

### Async pixel-data loading

Fresh clusters arrive with `data=None`. Since the payload carries
`fits_id` and `cluster_id`, the ViewModel uses
`ThumbnailLoaderService.request_cluster_data()` to extract real pixel
data from the originating FITS HDU asynchronously. The callback sets
`cluster.data` (GIL-atomic) and fires `grid_changed` so cells re-render
with real pixel content.

Fallback clusters from the EPS already have `data` populated — no
async loading needed.

## Snake-Path Grid

Thumbnails are arranged in a snake path:

```
Row 0: L -> R   (0,0), (0,1), ..., (0, cols-1)
Row 1: R -> L   (1, cols-1), (1, cols-2), ..., (1, 0)
Row 2: L -> R   ...
```

On each advance tick, the ViewModel dequeues exactly one cluster from
the front of the queue for the featured panel. All available fresh
clusters are then inserted into the queue, displacing fallback data
at the tail. This produces a steady one-per-tick featured rotation
regardless of event throughput.

### Dynamic Cell Sizing

Cell size is computed from the grid widget's available space:

```
cell_w = (available_width - (cols - 1) * spacing) // cols
cell_h = (available_height - (rows - 1) * spacing) // rows
cell_size = min(cell_w, cell_h)   # always square
```

### Vertical Centering

The grid is vertically centered within the right panel. A top offset
is computed as `max(0, (height - used_height) // 2)` and applied to
all snake-path positions.

### Empty Cell Rendering

Empty cells render the colormap's zero value (dark purple for Inferno)
instead of uninitialized pixels. A single zero-value pixmap is
pre-computed per `populate()` call via `EnergyClusterWidget.to_pixmap()`
on a `np.zeros((1,1))` array and shared across all empty cells.

### Animation

Each `_ThumbnailCell` (a `QLabel`) is animated with
`QPropertyAnimation` on its `pos` property. All animations are
grouped in a `QParallelAnimationGroup` with `QEasingCurve.InOutQuad`.
The advance always shifts by exactly 1 position.
See ADR-0004 for the decision rationale.

## Left Panel (`FeaturedClusterWidget`)

Width is fixed at 25% of screen width (configurable via
`gui:livemode:left_panel_width_pct`, minimum 300px fallback).
Implemented in `widgets/FeaturedClusterWidget.py`.

From top to bottom:
1. Title label ("Real-time Detection") — white, bold, right-aligned
2. Featured cluster image (`EnergyClusterWidget`) — responsive,
   fills available panel width (square)
3. Colormap gradient bar (`_ScaleGradientWidget`) — QVBoxLayout with
   max QLabel, gradient strip with yellow marker, min QLabel; 60px wide
4. Cluster stats (`ClusterDetailWidget` with `show_filename=False`,
   `stretch=0` so it never squishes the histogram)
5. Energy histogram (`InteractiveHistogramWidget`) — dark theme
   (`#111111` background, `#dddddd` text), `stretch=1`, minimum
   height 10% of screen (configurable via
   `gui:livemode:histogram_min_height_pct`)

## Lifecycle

1. User selects View > Enter Screensaver (Ctrl+Shift+S)
2. `MainWindow` creates a fresh `LiveModeViewModel` and `LiveModeView`
3. `LiveModeView.exec()` blocks; dialog shows fullscreen
4. `showEvent` activates the ViewModel:
   - `FreshClusterProvider.activate()` subscribes to `cluster.classified`
   - `_schedule_refill(capacity)` spawns a daemon thread to load initial data from EPS
5. When the initial EPS refill completes, `grid_changed` fires and the
   View populates the grid immediately, then triggers the first
   `advance()` to set the initial featured cluster
6. Advance timer ticks at `advance_interval_ms` — each tick dequeues
   one cluster for featured, inserts fresh events, and backfills from EPS
7. Any key press or mouse click calls `reject()`, closing the dialog
8. `hideEvent` deactivates the ViewModel (`FreshClusterProvider.deactivate()`)

## Configuration Keys

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `gui:livemode:colormap` | Enum | `inferno` | Thumbnail colormap |
| `gui:livemode:grid_rows` | Integer | `25` | Grid rows |
| `gui:livemode:grid_columns` | Integer | `40` | Grid columns |
| `gui:livemode:grid_spacing_px` | Integer | `6` | Cell spacing (min 6) |
| `gui:livemode:advance_interval_ms` | Integer | `3000` | Advance interval |
| `gui:livemode:animation_duration_ms` | Integer | `250` | Animation duration (max 1000) |
| `gui:livemode:left_panel_width_pct` | Float | `0.25` | Left panel width (0.1–0.5) |
| `gui:livemode:histogram_min_height_pct` | Float | `0.10` | Min histogram height (0.05–0.5) |
| `gui:livemode:fallback_timeout_s` | Integer | `60` | **Deprecated.** Pipeline refills continuously. |
| `gui:livemode:featured_hold_s` | Integer | `5` | **Deprecated.** Featured rotation driven by `advance_interval_ms`. |

Grid count (`rows * cols`) is validated to be between 20 and 2000.

## Demo Scripts

### Synthetic clusters

`tools/push_clusters.py` publishes synthetic `cluster.classified` events
over ZMQ for testing. It binds a PUB socket; the application's
`ZMQEventHandlerSource` connects as a SUB subscriber.

```bash
uv run python tools/push_clusters.py --count 50 --interval 0.5
```

### Database clusters

`tools/push_clusters_from_db.py` reads real clusters from the EPS
database via `ZMQBasedEventRepository` and publishes them as
`cluster.classified` events. Uses `~/mlccd_viz.yaml` for configuration
by default.

```bash
uv run python tools/push_clusters_from_db.py --count 5000 --interval 0.5
uv run python tools/push_clusters_from_db.py --no-data   # test FITS fallback path
```
