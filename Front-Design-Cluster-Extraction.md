# Cluster Extraction

**Issue:** [#33](https://github.com/OSUCSVisualizationTeam/le-beta-particle-vis-lbnl/issues/33)
**Source files:** `widgets/ClusteringProgressOverlay.py`, `viewmodels/RawDataViewModel.py`, `views/RawDataView.py`, `common/ClusterExtractor.py`, `common/Cluster.py`, `common/MockClusterExtractor.py`, `common/LBNLClassicalClusterExtractor.py`, `common/LBNLOptimizedClusterExtractor.py`, `common/GeneralClusterExtractor.py`, `common/ClusterExtractorFactory.py`, `common/RoiRect.py`, `common/BoundingBox.py`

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

## Error Handling & Timeout

All extraction backends wrap their worker logic in a `try/except` block. If
an unhandled exception occurs on the background thread, the extractor logs
the traceback and invokes the callback with an empty list, ensuring the
ViewModel never gets stuck in the `RUNNING` state.

The ViewModel starts a **timeout watchdog** (`threading.Timer`) each time
extraction is triggered. If the extractor does not call back within the
configured limit, the watchdog:

1. Cancels the extractor via `cancel()`.
2. Transitions the state to `IDLE`.
3. Fires the `clustering_error` callbacks with a descriptive message.

The View listens for error callbacks and shows a `QMessageBox.warning`
dialog, marshalling the call to the main thread via `QMetaObject.invokeMethod`.

```mermaid
sequenceDiagram
    participant VM as RawDataViewModel
    participant Timer as Timeout Timer
    participant CE as ClusterExtractor
    participant RDV as RawDataView

    VM->>Timer: start(timeout_seconds)
    VM->>CE: extract(data, bbox, callback)
    activate Timer

    alt Extraction completes in time
        CE-->>VM: callback(results)
        VM->>Timer: cancel()
        deactivate Timer
    else Timeout fires
        Timer-->>VM: _on_clustering_timeout()
        VM->>CE: cancel()
        VM->>VM: state = IDLE, set error message
        VM-->>RDV: clustering_error callback
        RDV->>RDV: QMessageBox.warning(error)
    end
```

### Non-square ROI data

`cluster_sigma` internally creates coordinate meshgrids with `indexing='ij'`,
producing grids of shape `(ypixels, xpixels)` but the image data has shape
`(xpixels, ypixels)`. For square arrays this is harmless; for non-square
arrays the shapes fail to broadcast. The `LBNLClassicalClusterExtractor`
works around this by zero-padding non-square data to a square array before
calling `cluster_sigma`. The padding zeros are below threshold and carry no
weight, so sigma, energy, and pixel count values are unaffected.

## ClusterExtractor Interface

The `ClusterExtractor` ABC (`common/ClusterExtractor.py`) defines the contract
that any extraction backend must implement:

| Method | Signature | Description |
|---|---|---|
| `extract()` | `(data: np.ndarray, bounding_box: BoundingBox, callback: Callable[[List[ClusteredEventInfo]], None], energyMinimum: Optional[float], energyMaximum: Optional[float], progress_callback: Optional[Callable[[float], None]]) -> None` | Starts an asynchronous extraction. Must run work **off the calling thread** and invoke `callback` with results on completion. `energyMinimum`/`energyMaximum` allow callers to filter pixels outside an energy range. `progress_callback` receives a float in `[0.0, 1.0]` as clusters are processed. |
| `cancel()` | `() -> None` | Cancels any in-progress extraction. After `cancel()` returns, the previously supplied callback must **not** be invoked. |

Implementations are injected into `RawDataViewModel` at construction time, so
swapping the mock for a real extractor requires changing only the wiring in
`MainWindow`.

## Data Structures

### ClusteredEventInfo (`common/ClusterExtractor.py`)

Represents a single detected cluster within the ROI.

| Field | Type | Default | Description |
|---|---|---|---|
| `boundingBox` | `BoundingBox` | — | Spatial extents of the cluster |
| `data` | `np.ndarray` | — | 2-D array of clustered energy values |
| `centerX` | `int` | — | Column of the maximum-energy pixel |
| `centerY` | `int` | — | Row of the maximum-energy pixel |
| `sigmaX` | `float` | `0.0` | Gaussian spread along the x-axis |
| `sigmaY` | `float` | `0.0` | Gaussian spread along the y-axis |
| `energy` | `float` | `0.0` | Total energy of the cluster (ADU) |
| `pixelCount` | `int` | `0` | Number of pixels in the cluster |

### Cluster (`common/Cluster.py`)

Extends `ClusteredEventInfo` with persistence and classification metadata
for the backend pipeline. This is a **pure data model** — persistence
methods (MySQL, HTTP) remain in `backend/FileProcessing.py`.

| Field | Type | Default | Description |
|---|---|---|---|
| *(inherits all ClusteredEventInfo fields)* | | | |
| `fitsId` | `Optional[int]` | `None` | Foreign key to the originating FITS capture |
| `clusterId` | `Optional[int]` | `None` | Unique cluster identifier within the capture |
| `cnnClassification` | `int` | `0` | CNN classification label |
| `nrgClassification` | `int` | `0` | Energy-based classification label |
| `bdtClassification` | `int` | `0` | BDT classification label |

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
implementation used during development.

**Behaviour:**

1. `extract()` spawns a `threading.Timer` (daemon thread) with a configurable
   delay (default 0.25 s).
2. When the timer fires, `_finish()` locates the pixel with the highest energy
   via `np.argmax` / `np.unravel_index` and wraps the entire input region in a
   single `ClusteredEventInfo`.
3. The callback is invoked with a one-element result list.

**Cancellation:** Setting `_cancelled = True` prevents the callback from firing,
and `timer.cancel()` stops the pending timer if it has not yet triggered.

## Backends

The active backend is selected via the `gui:raw_analysis:cluster_extractor_method`
config key and instantiated by the factory in `ClusterExtractorFactory.py`.
The default is `lbnl_optimized`; `lbnl_classical` is unreliable on real data
(see issue #247) and, while still selectable, is no longer recommended.

| Backend | Class | Method string | Output | Description |
|---|---|---|---|---|
| Mock | `MockClusterExtractor` | `mock` | Single event wrapping the entire ROI | Development stub with a configurable delay |
| LBNL Classical | `LBNLClassicalClusterExtractor` | `lbnl_classical` | All qualifying clusters (brightest first) | Tritium-detection specific. Iteratively calls `mlccd_diffusion.help_functions.cluster_sigma`, extracts the brightest cluster, zeros it, and repeats until no signal remains. Populates `sigmaX`, `sigmaY`, `energy`, `pixelCount`. Reports progress. **Not the default** — see issue #247: known to be slow and, prior to its fix, under-detect real clusters. |
| LBNL Optimized | `LBNLOptimizedClusterExtractor` | `lbnl_optimized` | All qualifying clusters | Tritium-detection specific. Original ported algorithm from `FileProcessing.py:cluster_fits`. Labels once, iterates all labels whose energy >= 1.0 keV. Populates `energy`, `pixelCount`. Reports progress. Default backend. |
| General | `GeneralClusterExtractor` | `general` | All qualifying clusters | Domain-agnostic multi-cluster extractor. Uses `scipy.ndimage.find_objects` for efficient per-cluster slicing. Applies filters: min 5 pixels, min 1 keV energy, and optional `energyMinimum`/`energyMaximum` params. No `mlccd_diffusion` dependency. |

### LBNL Classical — Iterative Zero-and-Re-explore

The Classical extractor iteratively discovers clusters by calling
`cluster_sigma` on progressively zeroed data. After each cluster is found
or discarded, its pixels are removed (set to zero) using the label mask so
subsequent iterations move on. Two independent safeguards prevent infinite
looping:

1. **Iteration cap** — the initial `label(data > threshold)` returns
   `num_features`; the loop runs at most that many times, since every
   iteration retires exactly one label (whether it produced a result or
   was discarded).
2. **No-signal termination** — the loop stops when re-labeling the working
   data finds no above-threshold pixels at all (`num_features == 0` or the
   brightest-label lookup returns `None`).

`cluster_sigma` returning `energy == 0` means only that the brightest
*remaining* cluster has fewer than `min_pixels_in_cluster` (5) pixels — a
hot pixel or noise speck. That cluster is discarded (not added to results)
but is still zeroed out, and extraction continues to the next-brightest
cluster. (Prior to issue #247's fix, `energy == 0` was misread as "no
signal left in the frame" and aborted the rest of the scan — the root
cause of that issue's under-detection and row-truncation symptoms.)

Zeroing uses the full label mask (all pixels belonging to the cluster), not
the 10x10 display bounding box. This guarantees complete removal even when
the labeled region extends beyond the display box.

```mermaid
sequenceDiagram
    participant CE as LBNLClassicalExtractor
    participant CS as cluster_sigma

    CE->>CE: label(data > threshold) → num_features
    loop iteration ≤ num_features
        CE->>CS: cluster_sigma(working_data)
        CS-->>CE: sigma_x, sigma_y, energy
        CE->>CE: re-label, find brightest
        alt no above-threshold pixels remain
            CE->>CE: break
        end
        alt energy == 0 (cluster too small)
            CE->>CE: discard (do not append)
        else
            CE->>CE: build event, append
        end
        CE->>CE: zero label mask in working_data
        CE->>CE: report progress
    end
    CE->>CE: callback(results)
```

Even after this fix, each iteration still calls the vendored `cluster_sigma`,
which internally re-labels and `argmax`s the entire frame — the algorithm
remains `O(num_clusters × frame_size)` and can be slow on very dense frames.
This is why `lbnl_optimized` (single labeling pass, no per-cluster vendored
call) is the default rather than `lbnl_classical`.

### Progress Reporting

Both LBNL backends report extraction progress through an optional
`progress_callback` parameter on `extract()`. The callback receives a float
in `[0.0, 1.0]` representing the fraction of clusters processed.

- **Classical**: progress = `(iteration + 1) / num_features` per iteration,
  with a final `1.0` after the loop.
- **Optimized**: progress = `(i + 1) / total_qualifying` per label.

The `ClusteringProgressOverlay` displays this as a progress bar beneath the
spinner. When `progress_callback` is `None`, the overlay falls back to the
indeterminate spinner animation.

### Backend Thread Lifecycle

All backends follow the same asynchronous pattern. Work runs on a daemon thread
and the `_cancelled` flag is checked at key points to support cooperative
cancellation.

```mermaid
sequenceDiagram
    participant Caller as RawDataViewModel
    participant Ext as ClusterExtractor
    participant Thread as Worker Thread

    Caller->>Ext: extract(data, bbox, callback)
    Ext->>Ext: _cancelled = False
    Ext->>Thread: start daemon thread (_run)
    activate Thread
    Thread->>Thread: label(data > threshold)
    Thread->>Thread: check _cancelled
    alt cancelled
        Thread-->>Thread: return (no callback)
    else not cancelled
        Thread->>Thread: find clusters & build results
        Thread->>Thread: check _cancelled
        Thread->>Caller: callback(results)
    end
    deactivate Thread

    note over Caller,Thread: Cancellation path
    Caller->>Ext: cancel()
    Ext->>Ext: _cancelled = True
```

## Configuration Keys

| Key | Type | Default | Description |
|---|---|---|---|
| `gui:raw_analysis:clustering_threshold` | Float | `4.0` | Sigma multiplier for the extraction threshold (`sigma * ped_width`) |
| `gui:raw_analysis:cluster_extractor_method` | Enum (Str) | `lbnl_optimized` | Backend algorithm. Values: `mock`, `lbnl_classical`, `lbnl_optimized`, `general`. Legacy value `optimal_classical` is accepted for backward compatibility. |
| `gui:raw_analysis:clustering_timeout_seconds` | Integer | `300` | Maximum time (in seconds) before a running extraction is aborted with a warning |
| `global:physics:ped_width` | Integer | `1400` | Pedestal width (background noise level in ADU) |
| `global:physics:kev_conversion` | Float | `1.02857e-5` | ADU-to-keV conversion factor |
