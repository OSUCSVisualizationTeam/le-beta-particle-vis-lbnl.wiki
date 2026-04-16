# ViewModel Interactions

**Source files:** `viewmodels/MainViewModel.py`, `viewmodels/RawDataViewModel.py`,
`viewmodels/MosaicViewModel.py`, `viewmodels/ClusterAnalysisViewModel.py`,
`viewmodels/HistoricalViewModel.py`, `viewmodels/HistoricalFilterBarViewModel.py`,
`viewmodels/HistoricalEventInspectorViewModel.py`, `viewmodels/SettingsViewModel.py`,
`livemode/LiveModeViewModel.py`, `MainWindow.py`, `views/RawDataView.py`,
`views/HistoricalView.py`, `livemode/LiveModeView.py`

## Overview

This document describes how ViewModels compose, communicate, and coordinate
asynchronous rendering in the MVVM architecture.

## Ownership Hierarchy

```mermaid
classDiagram
    class MainViewModel {
        +ConfigurationService configService
        +EventHandlerInterface eventHandler
        +ZMQEventHandlerSource eventSource
        +bool isLiveMode
        +shutdown()
    }
    class RawDataViewModel {
        +MosaicViewModel mosaicViewModel
        +ClusterAnalysisViewModel clusterAnalysisViewModel
        +OpenCVBasedConverter converter
        +ActiveTool activeTool
        +loadFile(path)
        +setActiveHDU(index)
    }
    class ClusterAnalysisViewModel {
        +triggerClustering()
        +cancelClustering()
        +selectCluster(index)
    }
    class MosaicViewModel {
        +FastPixmapConverter converter
        +setCaptures(captures)
        +selectIndex(index)
    }
    class HistoricalViewModel {
        +List~Cluster~ events
        +int selectedIndex
        +loadEvents()
        +selectEvent(index)
    }
    class HistoricalFilterBarViewModel {
        +build_filter() ClusterQueryFilter
        +apply()
        +reset()
    }
    class HistoricalEventInspectorViewModel {
        +setEvent(cluster)
        +formatClusterData(cluster) ClusterDisplayData
    }
    class LiveModeViewModel {
        +activate()
        +deactivate()
        +advance() int
    }

    MainViewModel --> RawDataViewModel : configService
    MainViewModel --> HistoricalViewModel : configService + repo + thumbs
    RawDataViewModel --> MosaicViewModel : owns
    RawDataViewModel --> ClusterAnalysisViewModel : owns
    HistoricalView --> HistoricalFilterBarViewModel : creates
    HistoricalView --> HistoricalEventInspectorViewModel : creates
    LiveModeView --> HistoricalEventInspectorViewModel : creates
    MainWindow ..> LiveModeViewModel : creates on demand
```

`MainViewModel` owns the `YAMLBackedConfigurationService` (the central source
of truth — see [Configuration Manager](<Configuration-Manager>)) and the
event infrastructure (`EventHandler` + `ZMQEventHandlerSource`).
`MainWindow` creates child ViewModels and passes `configService` to each.
`RawDataViewModel` internally creates and owns `MosaicViewModel` and
`ClusterAnalysisViewModel`. `HistoricalView` creates its own
`HistoricalFilterBarViewModel` and `HistoricalEventInspectorViewModel`.
`LiveModeView` creates a separate `HistoricalEventInspectorViewModel`
for the featured cluster panel. `LiveModeViewModel` is ephemeral — created
fresh each time Live Mode is entered from the View menu.

## File Open Sequence

```mermaid
sequenceDiagram
    participant MW as MainWindow
    participant VM as RawDataViewModel
    participant Model as CCDCaptureModel
    participant MVM as MosaicViewModel
    participant Conv as OpenCVBasedConverter
    participant View as RawDataView

    MW->>MW: QFileDialog.getOpenFileName()
    MW->>VM: loadFile(filePath)
    VM->>Model: CCDCaptureModel.load(path)
    Model-->>VM: List[CCDCaptureModel]
    VM->>VM: _notify_file_loaded()
    VM->>MVM: setCaptures(captures)
    MVM->>MVM: Generate thumbnails
    MVM->>MVM: _notify_thumbnails_changed()
    MVM->>MVM: _notify_selection_changed(0)
    MVM-->>VM: selection_changed callback
    VM->>VM: setActiveHDU(0)
    VM->>VM: _request_render()
    Note over VM: Background daemon thread
    VM->>Conv: convert(data * kevFactor, colormap, vrange)
    Conv-->>VM: RGB buffer
    VM->>VM: _notify_image_changed()
    VM-->>View: image_changed callback
    Note over View: QMetaObject.invokeMethod
    View->>View: updateImage()
```

## Observer Pattern

All ViewModels use **callback lists** (plain Python `List[Callable]`) instead
of Qt signals. This keeps ViewModels free of `QObject` dependencies so they can
run in headless CI.

Views register callbacks in `bindViewModel()` and wrap each one with
`QMetaObject.invokeMethod(...)` to ensure the slot executes on the Qt main
thread regardless of which thread fires the callback.

`RawDataView.bindViewModel()` delegates to five focused helpers, each handling
one logical group of bindings:

| Helper | Responsibility |
|---|---|
| `_bindImageCallbacks()` | image render, scale, mosaic visibility, range control init |
| `_bindToolCallbacks()` | active tool, magnifier state/position, pointer hover |
| `_bindGraphicsViewSignals()` | `CaptureGraphicsView` Qt signal connections |
| `_bindRoiCallbacks()` | ROI change + extraction button refresh on ROI/tool change |
| `_bindClusteringCallbacks()` | clustering state/progress/error, cancel, overlay |

Most callbacks use `Qt.QueuedConnection` to defer onto the main thread.
Clustering callbacks use `Qt.AutoConnection` so the overlay shows immediately
when `triggerClustering` runs on the main thread, while still queuing safely
from the extractor background thread.

```python
# Example from _bindImageCallbacks()
def on_image_changed():
    QMetaObject.invokeMethod(self, "updateImage", Qt.QueuedConnection)

viewModel.add_image_changed_callback(on_image_changed)
```

## Async Rendering

`RawDataViewModel` renders on a **background daemon thread** to keep the UI
responsive during FITS-to-RGB conversion.

- `_render_queue`: `queue.Queue(maxsize=1)` -- at most one pending request.
- `_request_render()`: Drains any stale request, then enqueues a new one. This
  **coalesces** rapid updates (e.g., slider dragging) into a single render.
- `_render_worker()`: Daemon thread loop that calls `_render_worker_logic()`.
- `_render_worker_logic()`: Reads the active capture, converts via
  `OpenCVBasedConverter`, stores the buffer, and fires `_notify_image_changed()`.

## Tool State Management

`RawDataViewModel` tracks the active tool via the `ActiveTool` enum:

| Value | Enum |
|---|---|
| `BOX_SELECT` | Default ROI drawing, pan (middle-click) & hover inspect |
| `MAGNIFIER` | Magnified pixel overlay |

The top toolbar in `RawDataView` uses an exclusive `QButtonGroup`. When a
button is checked, it calls `viewModel.setActiveTool(tool)`, which fires
`_notify_active_tool_changed()`. The View slot `_updateActiveTool()` configures
cursor style and mouse tracking on `CaptureGraphicsView`, and toggles the
magnifier overlay's visibility.

`CaptureGraphicsView` routes mouse events conditionally based on which mode
flags (`_magnifierActive`, `_boxSelectActive`) are set.

## Placeholder / Future Code

The following stubs and placeholders exist in the current codebase. They are
wired into the architecture but do not yet perform real work.

### RoiRect.run_clustering()
**File:** `common/RoiRect.py`
No-op stub. Will run cluster extraction within the ROI's bounding box when the
Cluster Extraction pipeline is implemented.

### RegionOfInterest ABC
**File:** `common/RegionOfInterest.py`
Abstract base class with `geometry()`, `set_geometry()`, `extract_raw_data()`,
`extract_rendered_region()`, and `run_clustering()`. Designed for future ROI
shapes beyond rectangles (e.g., polygon, ellipse). Currently only `RoiRect`
implements it.

### Filtering Pipeline (right sidebar)
**File:** `views/RawDataView.py`
A `QGroupBox("Filtering Pipeline")` with a placeholder label
`"(Not implemented yet)"`. Will host interactive `VizFilter` controls
(Gaussian blur, scalar multiply, etc.) once the filter pipeline is wired.

### VizFilter interface
**File:** `common/VizFilter.py`
Three abstract filter interfaces (`UniformVizFilter`, `PerPixelFilter`,
`PerValueFilter`) with concrete implementations under `UniformFilter`
(ScalarMultiply, Add, SubstituteInRange, SubstituteOutOfRange, Gaussian).
These are ready for use but not yet wired into the UI pipeline.

### MainViewModel.isLiveMode
**File:** `viewmodels/MainViewModel.py`
Placeholder `bool` (default `False`) for future app-level state tracking.

### ~~MockConfigurationService~~ (Replaced)
**File:** `common/ConfigurationService.py`
In-memory dictionary with hardcoded defaults. Replaced by
`YAMLBackedConfigurationService` for persistent, file-backed configuration.
See [Configuration Manager](<Configuration-Manager>).
