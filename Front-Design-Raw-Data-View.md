# Raw Data View

**View:** `frontend/views/RawDataView.py`
**ViewModel:** `frontend/viewmodels/RawDataViewModel.py`
**Style:** `frontend/views/_RawDataViewStyle.py`

## Overview

`RawDataView` is the central interactive surface of the **Raw Data Analysis**
tab. It hosts the FITS image canvas, the tools that operate on it (ROI box
select, magnifier, zoom), the energy-range slider, and a tabbed right sidebar
that exposes visualization, clustering, and ROI analysis controls.

This page is the **map**. Each individual feature has its own design page —
follow the cross-links below for the details.

![Annotated layout](raw-data-layout-annotated.png)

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

| Region | Widget | Purpose |
|---|---|---|
| Top strip | `MosaicView` | HDU thumbnail navigation — see [Mosaic View](Front-Design-Mosaic-View) |
| Left bar (100 px) | `VerticalRangeControl` | Energy threshold slider + colormap legend — see [Vertical Range Control](Front-Design-Vertical-Range-Control) |
| Top toolbar (46 px) | `QToolButton`s | Box select, magnifier, zoom in / 1× / zoom out |
| Center | `CaptureGraphicsView` | The image canvas — hosts the rendered FITS pixmap, the ROI rectangle, and the magnifier overlay |
| Right sidebar (300 px) | `QTabWidget` | Three tabs: Vis, Clustering, ROI Info |
| Status bar | `QLabel`s | Pointer X/Y/keV readout (left) + tool hint (right) |

## Right Sidebar Tabs

The tab order is fixed and the indices are captured at construction:

| Index | Title | Content | Driven by |
|---|---|---|---|
| 0 | **Vis** | Scaling function selector + colormap selector + filtering pipeline placeholder | `_buildVisualizationTab` |
| 1 | **Clustering** | `ClusterAnalysisView` — see [Cluster Extraction](Front-Design-Cluster-Extraction) and [Clustered Event Widget](Front-Design-Clustered-Event-Widget) | `_buildClusteringTab` |
| 2 | **ROI Info** | `ROIInfoWidget` — see [ROI Energy Histogram](Front-Design-ROI-Energy-Histogram) | `_buildRoiInfoTab` |

The ROI Info tab index is stored in `self._roiInfoTabIndex` (the value
returned by `addTab`) so the View can switch to it without hardcoding `2`.
See [ROI auto-switch](#roi-info-tab-auto-switch) below.

## Top Toolbar

The top toolbar holds two button groups separated by a vertical divider.

### Tool group (mutually exclusive)

| Button | Tooltip | ViewModel call |
|---|---|---|
| Box Select | "Region Of Interest" | `setActiveTool(BOX_SELECT)` |
| Magnifier | "Magnifier: Inspect pixels in detail" | `setActiveTool(MAGNIFIER)` |

Both are checkable and live in the same `QButtonGroup`. See
[Box Select Tool](Front-Design-Box-Select-Tool) and
[Magnifier Tool](Front-Design-Magnifier-Tool) for the per-tool behaviour.

### Zoom group

| Button | Tooltip | ViewModel call |
|---|---|---|
| `+` | "Zoom In" | `zoomIn()` |
| `1x` | "Reset Zoom (1:1)" | `resetZoom()` |
| `−` | "Zoom Out" | `zoomOut()` |

See [Zoom Controls](Front-Design-Zoom-Controls).

### Toolbar Tooltip Style

The toolbar buttons set `font-weight: bold` on themselves so the `+`/`1×`/`−`
glyphs render heavy. Without an override, Qt would inherit that bold weight
into the `QToolTip` popup as well. Each button stylesheet in
`_RawDataViewStyle._Style` therefore composes its `QToolButton { … }` rule
with `theme.TooltipStyle.QSS`, which scopes a `font-weight: normal` (plus
the standard background/border) inside a `QToolTip { … }` block. The result
matches the auto-range button tooltip in
[Vertical Range Control](Front-Design-Vertical-Range-Control). See
`theme.TooltipStyle` for the canonical definition.

## Construction Sequence

```mermaid
sequenceDiagram
    participant MW as MainWindow
    participant RDV as RawDataView
    participant VM as RawDataViewModel
    participant CGV as CaptureGraphicsView
    participant VRC as VerticalRangeControl

    MW->>RDV: __init__(viewModel)
    RDV->>RDV: initUI()
    RDV->>RDV: _setupMosaicView()
    RDV->>RDV: _setupMainBody()
    RDV->>RDV: _setupLeftToolbar()
    RDV->>VRC: VerticalRangeControl(0.0, 1.0)
    RDV->>RDV: _setupCenterImageArea()
    RDV->>CGV: CaptureGraphicsView()
    RDV->>RDV: _setupRightSidebar()
    RDV->>RDV: _setupRightSidebarTabs()
    Note over RDV: Vis (0), Clustering (1),<br/>ROI Info (_roiInfoTabIndex)
    RDV->>RDV: bindViewModel()
    RDV->>VM: add_*_callback for image,<br/>scale, tool, magnifier,<br/>hover, ROI, clustering
```

`bindViewModel()` is split into focused helpers:

| Helper | Wires |
|---|---|
| `_bindImageCallbacks` | `image_changed`, `scale_changed`, mosaic visibility, range control init |
| `_bindToolCallbacks` | `active_tool_changed`, magnifier state/position, pointer hover |
| `_bindGraphicsViewSignals` | `boxSelectionCompleted`, `boxSelectClicked`, `pixelHovered`, `mouseLeft` |
| `_bindRoiCallbacks` | `roi_changed` → `_updateBoxSelection` |
| `_bindClusteringOverlayCallbacks` | clustering progress/state → overlay |

All ViewModel callbacks marshal to the main thread via
`QMetaObject.invokeMethod`. See
[ViewModel Interactions](Front-Design-ViewModel-Interactions) for the
threading rules.

## ROI Info Tab Auto-Switch

When the user commits a new ROI via Shift+drag,
`_onBoxSelectionCompleted` switches the right sidebar to the **ROI Info**
tab so the freshly populated histogram and stats are visible without an
extra click:

```mermaid
sequenceDiagram
    participant User
    participant CGV as CaptureGraphicsView
    participant RDV as RawDataView
    participant VM as RawDataViewModel
    participant Tabs as rightSidebarTabs

    User->>CGV: Shift+drag, mouseRelease
    CGV-->>RDV: boxSelectionCompleted(top, left, bottom, right)
    RDV->>VM: clearRois()
    RDV->>VM: addRoi(top, left, bottom, right)
    RDV->>Tabs: setCurrentIndex(_roiInfoTabIndex)
```

This is intentionally scoped to the **gesture** path. Programmatic ROI
mutations (e.g. a `clearRois` triggered by click-to-dismiss) flow through
`_updateBoxSelection` instead and leave tab focus alone — the user only
gets a tab switch when they explicitly drew something.

## Status Bar

A `QLabel` on the left shows the pointer's row, column, and converted keV
value (via `PhysicsConversionManager.adu_to_kev`). A right-aligned label
shows context-sensitive hints — e.g. "⇧ Shift + drag to select ROI" while
the ROI tool is active. Hints are gated by the `show_tool_hints` config
key and hidden when the magnifier is active.

## Related Pages

- [Main Window](Front-Design-Main-Window) — owns and constructs the View
- [Mosaic View](Front-Design-Mosaic-View) — HDU strip
- [Box Select Tool](Front-Design-Box-Select-Tool) — ROI drawing + click-to-dismiss
- [Magnifier Tool](Front-Design-Magnifier-Tool) — pixel inspector overlay
- [Zoom Controls](Front-Design-Zoom-Controls) — `+` / `1×` / `−`
- [Vertical Range Control](Front-Design-Vertical-Range-Control) — energy threshold slider
- [Colormapping](Front-Design-Colormapping) — render pipeline behind the canvas
- [Cluster Extraction](Front-Design-Cluster-Extraction) — async clustering driven from the ROI
- [Clustered Event Widget](Front-Design-Clustered-Event-Widget) — the cluster results list
- [Clustering Progress](Front-Design-Clustering-Progress) — overlay during long extractions
- [ROI Energy Histogram](Front-Design-ROI-Energy-Histogram) — the ROI Info tab content
- [ViewModel Interactions](Front-Design-ViewModel-Interactions) — MVVM threading rules
