# ROI Energy Histogram

The right sidebar in **RawDataView** uses a tabbed layout below the filtering
section. The two tabs are:

| Tab | Widget | Purpose |
|-----|--------|---------|
| **Clustering** | `ClusterAnalysisView` | Sigma threshold, Run Extraction button, and clustered event results list |
| **ROI Info** | `ROIInfoWidget` | Statistics and energy histogram for the active ROI |

## ClusterAnalysisView

Extracted from the former `_addExtractionSection()` and `_addInspectorSection()`
methods in `RawDataView`. Uses `ClusterAnalysisViewModel`, a pure-Python facade
that delegates all clustering state to `RawDataViewModel`.

The extraction controls use a horizontal layout (label + spinbox + button in one
row) to save vertical space.

```mermaid
sequenceDiagram
    participant User
    participant ClusterAnalysisView as ClusterAnalysisView
    participant ClusterAnalysisVM as ClusterAnalysisViewModel
    participant RawDataVM as RawDataViewModel
    participant Extractor as ClusterExtractor

    User->>ClusterAnalysisView: Click "Run Extraction"
    ClusterAnalysisView->>ClusterAnalysisVM: triggerClustering()
    ClusterAnalysisVM->>RawDataVM: triggerClustering()
    RawDataVM->>Extractor: extract(data, bbox, callback)
    Extractor-->>RawDataVM: _on_clustering_success(results)
    RawDataVM-->>ClusterAnalysisView: clustering_completed callback
    ClusterAnalysisView->>ClusterAnalysisView: _updateClusteringResults()
```

## ROIInfoWidget — Statistics & Histogram

`ROIInfoWidget` displays two sections for the active ROI:

1. **Statistics** — computed by `ROIStatistics.from_roi_data()` over non-zero
   pixels: min/max energy with ROI and absolute coordinates, mean, σ, and
   pixel counts.
2. **Histogram** — `InteractiveHistogramWidget` (pyqtgraph) with hover tooltips.
   keV conversion uses `PhysicsConversionManager.adu_to_kev()`.

```mermaid
sequenceDiagram
    participant User
    participant RawDataView
    participant RawDataVM as RawDataViewModel
    participant ROIInfoWidget
    participant ROIStatistics
    participant PhysicsMgr as PhysicsConversionManager
    participant HistogramWidget as InteractiveHistogramWidget

    User->>RawDataView: Draw box selection
    RawDataView->>RawDataVM: addRoi(top, left, bottom, right)
    RawDataVM-->>ROIInfoWidget: roi_changed callback
    ROIInfoWidget->>ROIInfoWidget: _scheduleRender()

    ROIInfoWidget->>ROIStatistics: from_roi_data(data, bbox, physics)
    ROIStatistics->>PhysicsMgr: adu_to_kev(min/max/mean/sigma)
    ROIStatistics-->>ROIInfoWidget: ROIStatistics instance
    ROIInfoWidget->>ROIInfoWidget: _populateStatLabels(stats)

    ROIInfoWidget->>PhysicsMgr: adu_to_kev(data)
    ROIInfoWidget->>HistogramWidget: setData(model)

```

Key behaviours:

- **Synchronous rendering** — `HistogramDataModel.from_pixel_data()` computes
  `numpy.histogram` and `InteractiveHistogramWidget.setData()` updates the bars
  directly on the main thread.
- **`AutoConnection` callbacks** — `_onRoiChanged`/`_onImageChanged` use
  `QMetaObject.invokeMethod` with `Qt.AutoConnection` since they can fire from
  background threads.
- **Hover tooltips** — cursor position is mapped to a bin via `np.searchsorted`;
  a styled `QLabel` overlay shows the count and energy range.
- **Colormap support** — when `cluster_thumbnail_use_colormap` is enabled, bars
  are coloured using the active colormap via pyqtgraph's matplotlib bridge.
- **keV conversion** — when `display_energy_in_kev` is enabled, raw ADU values
  are converted via `PhysicsConversionManager.adu_to_kev()` before building the
  histogram model.
- **ROIStatistics** — frozen `@dataclass` with a `from_roi_data()` static factory
  that uses `PhysicsConversionManager.adu_to_kev()` for all keV conversions.
  Statistics are computed over non-zero pixels only.

## Configuration Keys

| Key | Default | Description |
|-----|---------|-------------|
| `gui:raw_analysis:cluster_thumbnail_use_colormap` | `true` | Colour histogram bars and cluster thumbnails with the active colormap |
| `gui:raw_analysis:display_energy_in_kev` | `true` | Display energy axis in keV instead of ADU |
