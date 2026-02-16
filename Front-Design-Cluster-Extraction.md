# Cluster Extraction

**Issue:** [#33](https://github.com/OSUCSVisualizationTeam/le-beta-particle-vis-lbnl/issues/33)
**Source files:** `widgets/ClusteringProgressOverlay.py`, `viewmodels/RawDataViewModel.py`, `views/RawDataView.py`, `common/ClusterExtractor.py`, `common/MockClusterExtractor.py`, `common/RoiRect.py`, `common/BoundingBox.py`

## Overview

Cluster Extraction lets users run sigma-threshold clustering on a selected
region of interest (ROI) drawn with the Box Select tool. The extraction runs
asynchronously so the UI stays responsive, and a progress overlay with a
spinner and Cancel button covers the image area while work is in progress.

## Extraction Flow

```mermaid
sequenceDiagram
    participant User
    participant RDV as RawDataView
    participant VM as RawDataViewModel
    participant CE as ClusterExtractor
    participant Overlay as ClusteringProgressOverlay

    User->>RDV: Draw ROI with Box Select
    RDV->>VM: addRoi(top, left, bottom, right)
    VM->>VM: _notify_roi_changed()
    VM-->>RDV: roi_changed callback
    RDV->>RDV: _refreshExtractionButton (enabled)

    User->>RDV: Click "Run Extraction"
    RDV->>VM: triggerClustering()
    VM->>VM: state = RUNNING, _notify_clustering_state_changed()
    VM-->>RDV: clustering_state_changed callback
    RDV->>Overlay: showOverlay()
    RDV->>RDV: _setInteractionEnabled(false)
    VM->>CE: extract(data, bbox, callback)

    CE-->>VM: _on_clustering_success(results)
    VM->>VM: state = IDLE, _notify callbacks
    VM-->>RDV: clustering_state_changed callback
    RDV->>Overlay: hideOverlay()
    RDV->>RDV: _setInteractionEnabled(true)
```

## Cancellation

```mermaid
sequenceDiagram
    participant User
    participant Overlay as ClusteringProgressOverlay
    participant RDV as RawDataView
    participant VM as RawDataViewModel
    participant CE as ClusterExtractor

    User->>Overlay: Click "Cancel"
    Overlay-->>RDV: cancelRequested signal
    RDV->>VM: cancelClustering()
    VM->>CE: cancel()
    VM->>VM: state = IDLE, _notify_clustering_state_changed()
    VM-->>RDV: clustering_state_changed callback
    RDV->>Overlay: hideOverlay()
    RDV->>RDV: _setInteractionEnabled(true)
```

## Progress Overlay

The `ClusteringProgressOverlay` is a full-size child widget of the center
image container. When shown it:

1. Paints a semi-transparent dark wash over the entire area.
2. Centres a 200 x 160 px translucent white card containing:
   - A bold **"Clustering"** header label.
   - A spinning 270-degree arc indicator (`_ArcSpinner`).
   - A **Cancel** button that emits `cancelRequested`.
3. Intercepts all mouse and keyboard events to prevent interaction with
   underlying controls.

## UI Disable / Enable

While clustering is running, `RawDataView._setInteractionEnabled(False)`
disables both the left toolbar and the right sidebar, preventing tool
switches, zoom changes, or duplicate extraction triggers. Controls are
re-enabled when the state returns to `IDLE`.

## ClusterExtractor Interface

The `ClusterExtractor` ABC (`common/ClusterExtractor.py`) defines the contract
that any extraction backend must implement:

| Method | Signature | Description |
|---|---|---|
| `extract()` | `(data: np.ndarray, bounding_box: BoundingBox, callback: Callable[[List[ClusteredEventInfo]], None], energyMinimum: Optional[float], energyMaximum: Optional[float]) -> None` | Starts an asynchronous extraction. Must run work **off the calling thread** and invoke `callback` with results on completion. `energyMinimum`/`energyMaximum` allow callers to filter pixels outside an energy range. |
| `cancel()` | `() -> None` | Cancels any in-progress extraction. After `cancel()` returns, the previously supplied callback must **not** be invoked. |

Implementations are injected into `RawDataViewModel` at construction time, so
swapping the mock for a real extractor requires changing only the wiring in
`MainWindow`.

## Data Structures

### ClusteredEventInfo (`common/ClusterExtractor.py`)

Represents a single detected cluster within the ROI.

| Field | Type | Description |
|---|---|---|
| `boundingBox` | `BoundingBox` | Spatial extents of the cluster |
| `data` | `np.ndarray` | 2-D array of clustered energy values |
| `centerX` | `int` | Column of the maximum-energy pixel |
| `centerY` | `int` | Row of the maximum-energy pixel |

### BoundingBox (`common/BoundingBox.py`)

Simple value object describing an axis-aligned rectangle.

| Field | Type | Description |
|---|---|---|
| `top` | `int` | Top row (inclusive) |
| `left` | `int` | Left column (inclusive) |
| `bottom` | `int` | Bottom row (exclusive) |
| `right` | `int` | Right column (exclusive) |

The static factory `BoundingBox.unbounded()` returns a sentinel
`(0, 0, -1, -1)` representing an uncropped region.

### RoiRect (`common/RoiRect.py`)

A rectangular Region of Interest that wraps a `BoundingBox` and provides
array-slicing helpers.

| Method | Description |
|---|---|
| `geometry() -> BoundingBox` | Returns the underlying bounding box |
| `set_geometry(top, left, bottom, right)` | Replaces the bounding box |
| `extract_raw_data(source) -> Optional[np.ndarray]` | Crops a 2-D array to the ROI, clamped to source bounds |
| `extract_rendered_region(rendered) -> Optional[np.ndarray]` | Crops an RGB buffer (H, W, C) to the ROI |

Coordinates are clamped to the source array dimensions before slicing, so an
ROI that extends beyond the image edge produces a smaller-than-requested region
rather than an error.

## MockClusterExtractor

`MockClusterExtractor` (`common/MockClusterExtractor.py`) is the reference
implementation used during development. It is injected in `MainWindow` and is
intended to be replaced by a real extraction backend.

**Behaviour:**

1. `extract()` spawns a `threading.Timer` (daemon thread) with a configurable
   delay (default 0.25 s).
2. When the timer fires, `_finish()` locates the pixel with the highest energy
   via `np.argmax` / `np.unravel_index` and wraps the entire input region in a
   single `ClusteredEventInfo`.
3. The callback is invoked with a one-element result list.

**Cancellation:** Setting `_cancelled = True` prevents the callback from firing,
and `timer.cancel()` stops the pending timer if it has not yet triggered.

## Configuration Keys

| Key | Type | Default | Description |
|---|---|---|---|
| `gui:raw_analysis:clustering_threshold` | Float | `4.0` | Sigma threshold for the extraction algorithm |
