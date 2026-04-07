# Progress Overlays

## ProgressOverlay Base Class

`ProgressOverlay` (`widgets/ProgressOverlay.py`) is the reusable base
for all modal progress indicators.  It covers its parent widget with a
semi-transparent scrim, centers a frosted-glass card, and blocks all
input to the content underneath.

**Features:**
- **Title** — configurable header text
- **Spinner** — `ArcSpinner` for indeterminate operations
- **Progress bar** — auto-switches from spinner on first `setProgress()` call
- **Message** — optional text below the spinner (hidden when empty)
- **Accessory slot** — `_accessoryLayout()` returns a `QVBoxLayout`
  for subclass controls (e.g. Cancel button)

**Colors** are defined in `theme.ProgressOverlayColors`.

```mermaid
classDiagram
    class ProgressOverlay {
        +showOverlay()
        +hideOverlay()
        +setProgress(value: float)
        +setMessage(text: str)
        #_accessoryLayout() QVBoxLayout
    }
    class ClusteringProgressOverlay {
        +cancelRequested Signal
    }
    ProgressOverlay <|-- ClusteringProgressOverlay
```

## ClusteringProgressOverlay

Extends `ProgressOverlay` with a Cancel button in the accessory slot.
The `cancelRequested` signal is emitted when the button is clicked.

### Overview

The `ClusteringProgressOverlay` supports two display modes:

- **Indeterminate (spinner)**: Default mode. An `ArcSpinner` animates while the extractor backend does not report progress.
- **Determinate (progress bar)**: Activated automatically when the backend reports progress via `progress_callback`. The spinner is hidden and a `QProgressBar` fills from 0% to 100%.

Only `GeneralClusterExtractor` reports progress (it iterates all labeled clusters). The other backends complete in a single monolithic call and do not report progress.

## Interface

`ClusterExtractor.extract()` accepts an optional `progress_callback: Optional[Callable[[float], None]]` parameter. Backends that support progress call it with a float in `[0.0, 1.0]` from the worker thread.

## Sequence Diagram

```mermaid
sequenceDiagram
    participant User
    participant RawDataView
    participant RawDataViewModel
    participant ClusterExtractor
    participant ClusteringProgressOverlay

    User->>RawDataView: Click "Run Extraction"
    RawDataView->>RawDataViewModel: triggerClustering()
    RawDataViewModel->>RawDataViewModel: _clusteringProgress = 0.0
    RawDataViewModel->>RawDataViewModel: state = RUNNING
    RawDataViewModel-->>RawDataView: clustering_state_changed
    RawDataView->>ClusteringProgressOverlay: showOverlay() [spinner mode]
    RawDataViewModel->>ClusterExtractor: extract(data, bbox, callback, progress_callback)

    loop For each cluster label
        ClusterExtractor->>RawDataViewModel: progress_callback(label_idx / total)
        RawDataViewModel->>RawDataViewModel: _clusteringProgress = value
        RawDataViewModel-->>RawDataView: clustering_progress callback
        RawDataView->>ClusteringProgressOverlay: setProgress(value)
        Note over ClusteringProgressOverlay: First call hides spinner, shows progress bar
    end

    ClusterExtractor->>RawDataViewModel: callback(results)
    RawDataViewModel->>RawDataViewModel: state = IDLE
    RawDataViewModel-->>RawDataView: clustering_state_changed
    RawDataView->>ClusteringProgressOverlay: hideOverlay()
```

## ArcSpinner Widget

`ArcSpinner` (in `src/le_beta_vis/frontend/widgets/ArcSpinner.py`) is a standalone reusable widget extracted from the overlay. It draws a rotating 270-degree arc at 30 fps.
