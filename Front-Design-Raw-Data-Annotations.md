# Raw Data Persistent Cluster Annotations

**Issue:** [#69](https://github.com/OSUCSVisualizationTeam/le-beta-particle-vis-lbnl/issues/69)
**Source files:**
- `frontend/viewmodels/RawDataAnnotationsViewModel.py`
- `frontend/viewmodels/RawDataViewModel.py`
- `frontend/views/raw_data_view/RawDataView.py`
- `frontend/views/raw_data_view/_CenterImageAreaView.py`
- `frontend/views/raw_data_view/_AnnotationDetailDialog.py`
- `frontend/services/RawClusterExportService.py`
- `common/AnnotationOverlay.py`
- `common/ParticleType.py`

## Overview

When a FITS file loaded into Raw Data Analysis has already been through the
ingestion pipeline (a record exists in EPS's `fits_files` table), every
persisted cluster for the active HDU renders as a permanent bounding-box
annotation on the HUD — distinct from, and never cleared by, the removable
ROI/selection overlays already on screen (see
[HDU Visualization HUD](Front-Design-HDU-Visualization-HUD)). Hovering an
annotation shows its classification in the status bar; clicking it opens a
read-only detail dialog with an Export-to-h5 action.

## Actors

| Actor | Responsibility |
|---|---|
| `RawDataViewModel` | Owns `annotationsViewModel`; triggers `refresh()` on file-load and active-HDU-change |
| `RawDataAnnotationsViewModel` | Pure-Python VM; owns the annotation list, visibility filtering, and hit-testing; EPS access is injected via handler setters, never owned directly |
| `RawDataView` | Owns the `EventRepository`; implements the fits-lookup and cluster-fetch handlers; hydrates pixel data from the in-memory active HDU array |
| `_CenterImageAreaView` | Combines persistent and selection overlays onto the HUD; hit-tests hover/click against `annotationsViewModel`; opens `_AnnotationDetailDialog` |
| `_AnnotationDetailDialog` | Read-only cluster inspector (image + `ClusterDetailWidget`); Close and Export actions |
| `RawClusterExportService` | Background-thread single-cluster HDF5 export, reusing `H5ExportStorageService` |

## Full Sequence

```mermaid
sequenceDiagram
    participant User
    participant RDVM as RawDataViewModel
    participant RDV as RawDataView
    participant AVM as RawDataAnnotationsViewModel
    participant Repo as EventRepository
    participant CIAV as _CenterImageAreaView
    participant D as _AnnotationDetailDialog
    participant ExpSvc as RawClusterExportService

    User->>RDVM: loadFile(path) / setActiveHDU(i)
    RDVM->>AVM: refresh(fits_path, hdu_index)
    AVM->>AVM: clear stale annotations (sync, notify)
    AVM->>RDV: fitsLookupHandler(fits_path) [background thread]
    RDV->>Repo: query_fits_sync(FitsQueryFilter(filename=...))
    alt file ingested
        Repo-->>RDV: fits_id
        RDV-->>AVM: fits_id
        AVM->>RDV: clusterFetchHandler(fits_id, hdu_index)
        RDV->>Repo: fetch_clusters_sync(ClusterQueryFilter(fits_id, hdu_id))
        Repo-->>RDV: clusters (no pixel data)
        RDV->>RDV: hydrate cluster.data from activeRawData[bbox]
        RDV-->>AVM: hydrated clusters
        AVM->>AVM: _annotations = clusters (notify)
    else file not ingested
        Repo-->>RDV: []
        RDV-->>AVM: None
        Note over AVM: annotations stay empty
    end

    AVM-->>CIAV: annotations_changed (AutoConnection)
    CIAV->>AVM: visibleAnnotations
    CIAV->>CIAV: _persistentOverlays = [...]
    CIAV->>CIAV: _pushAnnotationOverlays()

    User->>CIAV: hover (row, col)
    CIAV->>AVM: hitTest(row, col)
    alt hit
        AVM-->>CIAV: cluster
        CIAV->>CIAV: classify_particle(cluster, threshold)
        CIAV-->>User: status bar shows particle type + scores
    end

    User->>CIAV: click (row, col)
    CIAV->>AVM: hitTest(row, col)
    AVM-->>CIAV: cluster
    CIAV->>D: new(cluster, physics, threshold, colormap)
    D-->>User: exec() [shows image + CNN/NRG/BDT scores]

    User->>D: Export
    D->>ExpSvc: export_cluster(cluster, path, physics, on_complete, on_error)
    ExpSvc->>ExpSvc: H5ExportStorageService.write(...) [background thread]
    ExpSvc-->>D: on_complete(path) via Signal.emit
    D-->>User: QMessageBox.information (dialog stays open)

    User->>D: Close
    D-->>CIAV: reject()
```

## Visibility Filtering

`RawDataAnnotationsViewModel.visibleAnnotations` applies
`classify_particle(cluster, threshold)` (see
[ParticleType](Front-Design-Event-Grid-Inspector#particle-type-badges)) to every fetched
cluster. When `gui:raw_analysis:show_low_confidence_annotations` is
`false`, clusters whose best score across CNN/NRG/BDT is below
`gui:raw_analysis:annotation_classification_threshold` (default `0.5`) are
hidden from both the HUD overlay and hit-testing (hover/click pass through
to the plain pixel readout / ROI logic underneath). See
[Configuration Keys](Configuration-Keys).

## Overlay Coexistence

See the ["Combining persistent and selection overlay sources"](Front-Design-HDU-Visualization-HUD#combining-persistent-and-selection-overlay-sources)
section of the HUD design doc — persistent (this feature) and selection
(issue #152) overlays are independent lists combined by
`_CenterImageAreaView._pushAnnotationOverlays()`, so neither clears the
other.

## Handler Injection

`RawDataAnnotationsViewModel` never imports `EventRepository` — it stays a
pure-Python VM by accepting two injected callables, mirroring
`ClusterAnalysisViewModel.setExportHandler`/`setClassifyHandler`:

| Handler | Signature | Wired by |
|---|---|---|
| `setFitsLookupHandler` | `(fits_path: str) -> Optional[int]` | `RawDataView`, wraps `query_fits_sync` |
| `setClusterFetchHandler` | `(fits_id: int, hdu_index: int) -> List[Cluster]` | `RawDataView`, wraps `fetch_clusters_sync` + pixel hydration |

Both are wired in `RawDataView.bindViewModel()`, guarded by
`if self._repository is not None:`. Pixel data is hydrated by slicing
`RawDataViewModel.activeRawData` with each cluster's bounding box rather
than re-reading the FITS file from disk, since Raw Data Analysis already
holds it in memory.

## Export

The dialog's Export button does **not** reuse
`HistoricalExportViewModel.export()` — that method has a hard dependency
on a Historical-view-only filter-bar state object. Instead
`RawClusterExportService.export_cluster()` calls
`H5ExportStorageService.write()` directly with a single-element cluster
list, producing the same `CLUSTER_COLUMNS`/`/images/<id>` layout as
today's Historical export (see
[Export for Training](Front-Design-Export-For-Training) for the sibling
single-cluster-flow precedent). `ExportProvenance.machine_id` is supplied
by the shared `machine_id()` helper in `export/ExportStorageService.py`
(extracted from `HistoricalExportViewModel`, which is now its second
consumer).

## Related Pages

- [HDU Visualization HUD](Front-Design-HDU-Visualization-HUD) — HUD layer and overlay reprojection
- [Raw Data View](Front-Design-Raw-Data-View) — host view
- [Export for Training](Front-Design-Export-For-Training) — sibling single-cluster export flow
- [Configuration Keys](Configuration-Keys) — `show_low_confidence_annotations`, `annotation_classification_threshold`
