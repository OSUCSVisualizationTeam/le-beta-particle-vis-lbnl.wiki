# Raw Data View

**Package:** `frontend/views/raw_data_view/`
**ViewModel:** `frontend/viewmodels/RawDataViewModel.py`

## Overview

`RawDataView` is the central interactive surface of the **Raw Data Analysis**
tab. It hosts the FITS image canvas, the tools that operate on it (ROI box
select, magnifier, zoom), the energy-range slider, and a tabbed right sidebar
that exposes visualization, clustering, and ROI analysis controls.

This page is the **map**. Each individual feature has its own design page —
follow the cross-links below for the details.

![Annotated layout](raw-data-layout-annotated.png)

## Package Layout

`RawDataView` lives in its own package to keep the three layout areas and their
private supporting widgets isolated. The public import path is unchanged:

```
frontend/views/raw_data_view/
  __init__.py                      ← re-exports RawDataView
  RawDataView.py                   ← orchestrator (~180 lines)
  _LeftToolbarView.py              ← left bar: VerticalRangeControl
  _CenterImageAreaView.py          ← image canvas, tools, overlays
  _RightSidebarView.py             ← tab widget (Vis / Clustering / ROI Info)
  _ROIInfoWidget.py                ← ROI stats + energy histogram
  _RawDataManipulationToolbar.py   ← zoom/tool toolbar strip
  _RawDataViewStyle.py             ← QSS constants
  _RawClusterLabelingDialog.py     ← export-for-training label + submit dialog
  _AnnotationDetailDialog.py       ← persistent-annotation click detail + export dialog
```

All files prefixed with `_` are package-private — import only from within
`raw_data_view/`. External code imports `RawDataView` via
`frontend.views.raw_data_view` or `frontend.views`.

## Layout

```
+--------------------------------------------------------------+
| MosaicView (HDU strip — hidden when only 1 HDU)              |
+------+-------------------------------------+-----------------+
| Left | Top toolbar: [Box] [Mag] | [+] [1x] [-]              |
| bar  +-------------------------------------+ Right Sidebar  |
|      |                                     |  (300 px)      |
|  V   |                                     | +------------+ |
|  R   |          CaptureGraphicsView        | | Vis | Clu | |
|  C   |          (FITS image, ROI rect,     | | ster| ROI | |
|      |           magnifier overlay)        | |     | Info| |
|      |                                     | +------------+ |
|      |                                     | tab content    |
+------+-------------------------------------+-----------------+
| Status bar:  X: col  Y: row  Value: keV       hint right    |
+--------------------------------------------------------------+
```

| Region | Class | Purpose |
|---|---|---|
| Top strip | `MosaicView` | HDU thumbnail navigation — see [Mosaic View](Front-Design-Mosaic-View) |
| Left bar (100 px) | `_LeftToolbarView` | Energy threshold slider (`VerticalRangeControl`) — see [Vertical Range Control](Front-Design-Vertical-Range-Control) |
| Center | `_CenterImageAreaView` | Image canvas, toolbar strip, overlays, status bar |
| Right sidebar (300 px) | `_RightSidebarView` | Three tabs: Vis, Clustering, ROI Info |

## Sub-View Responsibilities

### `_LeftToolbarView`
Owns the `VerticalRangeControl` instance (`rangeControl`). Connects its
`rangeChanged` signal directly to `viewModel.setVisualizationRange`.
`RawDataView` reads `rangeControl` to sync display state on image changes.

### `_CenterImageAreaView`
Control surface for the center panel. Owns the toolbar
(`_RawDataManipulationToolbar`), the status bar (pixel hover readout + tool
hints), the `ClusteringProgressOverlay`, and the routing of ROI / cluster
annotation overlays onto the HUD. Hosts one `HDUVisualizationView` in the
middle of its vertical stack — that inner view owns the actual rendering
surface.

Binds to ViewModel callbacks for active tool (hint label + `clearPointerHover`),
pointer hover (status bar), ROI changes, cluster selection, and clustering
state / progress / error. Connects to the inner view's re-emitted
`boxSelectionCompleted` / `boxSelectClicked` signals to route ROI events.

Also hit-tests hover/click against `RawDataAnnotationsViewModel` — persistent,
EPS-backed classification annotations for the loaded FITS file — appending
classification text to the status bar on hover and opening
`_AnnotationDetailDialog` on click. See
[Raw Data Persistent Cluster Annotations](Front-Design-Raw-Data-Annotations)
for the full flow.

Emits `roiSelected(top, left, bottom, right)` when a Shift+drag box selection
completes so the orchestrator can instruct the right sidebar to focus the ROI
tab — this is the only inter-area signal.

### `HDUVisualizationView`
Visualization surface lifted out of `_CenterImageAreaView` so the file name
matches its responsibility. Owns the `QGraphicsScene`, `CaptureGraphicsView`,
`QGraphicsPixmapItem`, `MagnifierGraphicsItem`, zoom transform, and the
HUD overlay (`HDUVisualizationHUDWidget`) stacked on top. Binds image-changed,
scale-changed, magnifier state/position, and active-tool callbacks itself.

Re-emits `boxSelectionCompleted`, `boxSelectClicked`, and `pixelHovered` from
the inner `CaptureGraphicsView` so the parent control surface can route ROI
events without reaching into private members. The HUD widget is exposed as a
public `hudWidget` property so the control surface can drive ROI and cluster
annotation overlays on it.

Lives in `frontend/widgets/HDUVisualizationView.py` because it's
visualization-side infrastructure that is conceptually reusable, not specific
to the raw-data-view package.

### `_RightSidebarView`
Owns the `QTabWidget` with three tabs. Tab index for ROI Info is stored
internally; call `focusRoiTab()` to switch to it. Owns the colormap and
scaling selectors (wired to the ViewModel directly).

### `RawDataView` (orchestrator)
- Creates and lays out the three sub-views.
- Wires `_centerArea.roiSelected` → `_rightSidebar.focusRoiTab()`.
- Manages `VerticalRangeControl` sync (range, colormap) on each image change.
- Manages clustering state → disable left toolbar and right sidebar.
- Manages `openClusterForAnalysis` / `_consumePendingClusterFocus` for the
  "Open in Raw Data" flow from the Historical view.

## Construction Sequence

```mermaid
sequenceDiagram
    participant MW as MainWindow
    participant RDV as RawDataView
    participant LT as _LeftToolbarView
    participant CA as _CenterImageAreaView
    participant RS as _RightSidebarView
    participant VM as RawDataViewModel

    MW->>RDV: __init__(viewModel)
    RDV->>RDV: initUI() → _setupMosaicView() + _setupMainBody()
    RDV->>LT: _LeftToolbarView(viewModel)
    RDV->>CA: _CenterImageAreaView(viewModel)
    Note over CA: constructs HDUVisualizationView,<br/>binds tool-hint / pointer-hover /<br/>ROI / cluster / clustering callbacks
    Note over CA: HDUVisualizationView binds<br/>image / scale / magnifier / tool callbacks
    RDV->>RS: _RightSidebarView(viewModel)
    RDV->>RDV: wire roiSelected → focusRoiTab
    RDV->>RDV: bindViewModel()
    RDV->>VM: add_image_changed_callback (range + pending focus)
    RDV->>VM: add_clustering_state_changed_callback
```

## ROI Info Tab Auto-Switch

When the user commits a new ROI via Shift+drag, the inner `HDUVisualizationView`
re-emits the `CaptureGraphicsView`'s box-selection signal, the control-surface
`_CenterImageAreaView` routes it through `clearRois() + addRoi()`, and
`RawDataView` forwards `roiSelected` to `_RightSidebarView.focusRoiTab()`:

```mermaid
sequenceDiagram
    participant User
    participant CGV as CaptureGraphicsView
    participant HV as HDUVisualizationView
    participant CA as _CenterImageAreaView
    participant RDV as RawDataView
    participant RS as _RightSidebarView

    User->>CGV: Shift+drag, mouseRelease
    CGV-->>HV: boxSelectionCompleted(top, left, bottom, right)
    HV-->>CA: boxSelectionCompleted (re-emit)
    CA->>CA: clearRois() + addRoi()
    CA-->>RDV: roiSelected(top, left, bottom, right)
    RDV->>RS: focusRoiTab()
```

## Render Pipeline

The Raw Data View renders via a composable `RenderPipeline`
(`frontend/fitsconverters/RenderPipeline.py`) constructed per frame inside
`RawDataViewModel._render_worker_logic`. Stages run in order on the background
render thread:

```
FITS raw data (ADU)
  → PhysicsConversionManager.adu_to_kev
  → ScaleStage(scaling, vrange)        # clip + shift + scale → [0, 1]
  → FilterStage(active_filters)        # Interactive Filter Stack
  → ColormapStage(colormap, enabled)   # delegates to OpenCVBasedConverter
  → RGB uint8 buffer
```

The filter chain is the **Interactive Filter Stack** (issue #31). At render
time the worker reads `RawDataViewModel.filterStackViewModel.active_filters` —
the enabled subset of the stack, in render order. Disabled entries stay in
the stack at their position so toggling preserves order. With an empty chain
the pipeline is byte-identical to the pre-pipeline `OpenCVBasedConverter.convert`
output (covered by `test_render_pipeline_empty_filter_chain_matches_legacy_converter`).

`ColormapStage` delegates to a shared `OpenCVBasedConverter` instance owned by
`RawDataViewModel._converter` so the colormap kernel stays aligned with
cluster-thumbnail rendering (`generate_cluster_thumbnail` in `cluster_thumbnail.py`
keeps its existing direct call). When the colormap is disabled (post-#31, when
the toggle UI ships) the stage min/max-normalises post-filter values to a
3-channel grayscale ramp instead.

```mermaid
sequenceDiagram
    participant VM as RawDataViewModel
    participant RP as RenderPipeline
    participant SS as ScaleStage
    participant FS as FilterStage
    participant CS as ColormapStage
    participant CV as OpenCVBasedConverter

    VM->>VM: _render_worker_logic (background thread)
    VM->>VM: physics.adu_to_kev(raw)
    VM->>RP: RenderPipeline(scaling, vrange, active_filters,<br/>colormap, converter=self._converter)
    VM->>RP: render(viz_data)
    RP->>SS: apply(viz_data)
    SS-->>RP: scaled_data ∈ [0, 1]
    RP->>FS: apply(scaled_data)
    FS-->>RP: filtered_data
    RP->>CS: apply(filtered_data)
    CS->>CV: convert(filtered, colormap, (0, 1), LINEAR)
    CV-->>CS: RGB uint8 buffer
    CS-->>RP: buffer
    RP-->>VM: buffer
    VM->>VM: _current_buffer = buffer
    VM-->>VM: _notify_image_changed (queued)
```

### `FilterStackViewModel`

`frontend/viewmodels/FilterStackViewModel.py` — pure-Python sub-VM, no Qt.
Owns an ordered list of `FilterStackEntry(filter: UniformVizFilter, enabled: bool)`.
Public API: `entries`, `active_filters`, `add_filter`, `remove_filter`,
`move_filter`, `set_filter_enabled`, `clear`, `add_stack_changed_callback`.
Mutations fire the registered callbacks; `RawDataViewModel` wires this to
`_request_render` so visual updates follow filter edits automatically.

`UniformVizFilter` (and the concrete `UniformFilter.Gaussian`) already exist
in `common/VizFilter.py` from the project's early POC — the pipeline plugs
those in directly. Issue #31's Gaussian Blur work becomes a UI-binding task:
add a sidebar control that calls `add_filter(UniformFilter.Gaussian(sigma))`
and `set_filter_enabled` against the existing VM.

## Open-in-Raw-Data Flow

`openClusterForAnalysis(fitsPath, hdu_id, roi)` is the entry point from
`HistoricalView`. It loads the file and stashes a pending ROI+pan. After the
render thread fires an image-changed callback, `_consumePendingClusterFocus`
runs on the main thread to add the ROI and pan `CaptureGraphicsView` to the
ROI centre:

```mermaid
sequenceDiagram
    participant HV as HistoricalView
    participant RDV as RawDataView
    participant VM as RawDataViewModel
    participant CA as _CenterImageAreaView

    HV->>RDV: openClusterForAnalysis(path, hdu_id, roi)
    RDV->>VM: resetZoom() + clearRois() + loadFile()
    Note over RDV: _pendingClusterFocus stashed
    VM-->>RDV: image_changed (render thread)
    RDV->>RDV: _consumePendingClusterFocus (main thread, QueuedConnection)
    RDV->>VM: addRoi(top, left, bottom, right)
    RDV->>CA: centerOn(cx, cy)
```

## Status Bar

A `QLabel` on the left of `_CenterImageAreaView` shows the pointer's row,
column, and converted keV value. A right-aligned label shows context-sensitive
hints — e.g. "⇧ Shift + drag to select ROI" while the ROI tool is active.
Hints are gated by the `show_tool_hints` config key and hidden when the
magnifier is active.

## Right Sidebar Tabs

| Index | Title | Content |
|---|---|---|
| 0 | **Vis** | Scaling + colormap selectors, [Interactive Filter Stack](Front-Design-Interactive-Filter-Stack) panel |
| 1 | **Clustering** | `ClusterAnalysisView` — see [Cluster Extraction](Front-Design-Cluster-Extraction) |
| 2 | **ROI Info** | `_ROIInfoWidget` — see [ROI Energy Histogram](Front-Design-ROI-Energy-Histogram) |

## Top Toolbar

See [Raw Data Manipulation Toolbar](Front-Design-RawDataManipulationToolbar).
The toolbar is owned by `_CenterImageAreaView` and implemented in
`_RawDataManipulationToolbar`.

## Cluster Labeling for Training

Scientists select clusters in `ClusteredEventWidget`, click **Export for
Training**, assign a ground-truth `ParticleType` label to each, and submit to
EPS. `RawDataView._onExportRequested` owns the handler closure: it resolves the
`fits_id` by querying EPS by filename (auto-registering the file if it has
never been ingested), constructs `RawClusterLabelingViewModel`, and opens
`_RawClusterLabelingDialog`. On acceptance it removes the exported clusters from
the analysis list.

See [Export for Training](Front-Design-Export-For-Training) for the full
sequence diagram, phase state machine, button gating rules, and FITS id
resolution flow.

`RawDataViewModel` exposes `fits_path: Optional[str]` (set on each `loadFile`
call) and `active_capture_info() -> Optional[CCDCaptureModel.Info]` so the
export handler can read FITS metadata for auto-registration without re-opening
the file.

## Related Pages

- [Main Window](Front-Design-Main-Window) — owns and constructs the View
- [Raw Data Persistent Cluster Annotations](Front-Design-Raw-Data-Annotations) — EPS-backed annotation overlays, hover/click, detail dialog
- [Mosaic View](Front-Design-Mosaic-View) — HDU strip
- [Box Select Tool](Front-Design-Box-Select-Tool) — ROI drawing + click-to-dismiss
- [Magnifier Tool](Front-Design-Magnifier-Tool) — pixel inspector overlay
- [Zoom Controls](Front-Design-Zoom-Controls) — `+` / `1×` / `−`
- [Vertical Range Control](Front-Design-Vertical-Range-Control) — energy threshold slider
- [Colormapping](Front-Design-Colormapping) — colormap kernel that the `ColormapStage` delegates to
- [Cluster Extraction](Front-Design-Cluster-Extraction) — async clustering driven from the ROI
- [Clustered Event Widget](Front-Design-Clustered-Event-Widget) — the cluster results list
- [Export for Training](Front-Design-Export-For-Training) — labeling dialog and async submission
- [Clustering Progress](Front-Design-Clustering-Progress) — overlay during long extractions
- [ROI Energy Histogram](Front-Design-ROI-Energy-Histogram) — the ROI Info tab content
- [ViewModel Interactions](Front-Design-ViewModel-Interactions) — MVVM threading rules
