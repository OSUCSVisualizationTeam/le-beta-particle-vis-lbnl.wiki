# Export for Training

**Issue:** [#195](https://github.com/OSUCSVisualizationTeam/le-beta-particle-vis-lbnl/issues/195)
**Source files:**
- `frontend/views/raw_data_view/_RawClusterLabelingDialog.py`
- `frontend/viewmodels/RawClusterLabelingViewModel.py`

## Overview

Scientists can select one or more clusters in `ClusteredEventWidget`, click
**Export for Training**, assign a ground-truth `ParticleType` label to each
cluster, and submit them directly to EPS. Each stored record carries the
scientist's label from creation — no second call to `update_classification`
is required.

## Actors

| Actor | Responsibility |
|---|---|
| `ClusteredEventWidget` | Emits `exportRequested` when the button is clicked |
| `ClusterAnalysisViewModel` | Calls the injected `_export_handler` with the selected `ClusteredEventInfo` list |
| `RawDataView` | Owns the export handler closure; resolves `fits_id`; creates `RawClusterLabelingViewModel` and `_RawClusterLabelingDialog`; removes exported clusters from the list on dialog acceptance |
| `RawClusterLabelingViewModel` | Pure-Python VM; owns per-cluster label state; drives async EPS submission |
| `_RawClusterLabelingDialog` | Two-page Qt dialog (FORM → SPINNER); surfaces outcomes via `QMessageBox` |
| `ZMQBasedEventRepository` | Resolves `fits_id` by filename and auto-registers new FITS files; stores cluster records |

## Full Sequence

```mermaid
sequenceDiagram
    participant W as ClusteredEventWidget
    participant CA as ClusterAnalysisViewModel
    participant RV as RawDataView
    participant LVM as RawClusterLabelingViewModel
    participant D as _RawClusterLabelingDialog
    participant Repo as ZMQBasedEventRepository
    participant EPS as EventPersistenceService

    W->>CA: exportRequested → exportSelectedCluster()
    CA->>RV: _export_handler(clusters)
    RV->>LVM: new(clusters, repository, physics, fits_info_provider)
    RV->>D: new(vm, parent=window())
    D-->>RV: exec() [blocks Qt event loop]
    Note over D: Scientist assigns labels per row<br/>"Add to Training Set" enables on first label

    D->>LVM: submit()
    LVM->>LVM: Phase → SUBMITTING (notify)
    D->>D: _onPhaseChanged() → show spinner

    LVM->>LVM: _run_submission() [background thread]
    LVM->>Repo: fits_info_provider() [query or register FITS]
    Repo->>EPS: query_fits_sync(FitsQueryFilter(filename=...))
    alt FITS already registered
        EPS-->>Repo: EPSFitsRecord(fits_id=N)
    else FITS not in DB
        Repo->>EPS: store_fits_sync(FitsStoreRequest(...))
        EPS-->>Repo: fits_id=N
    end

    loop for each labeled cluster
        LVM->>Repo: store_cluster(ClusterStoreRequest)
        Repo->>EPS: REQ → {Action: Storage, ...}
        EPS-->>Repo: {result: success, cluster_id: M}
    end

    LVM->>LVM: Phase → DONE (notify)
    D->>D: _onPhaseChanged() → QMessageBox.information
    D-->>RV: accept()
    RV->>CA: removeClustersByIndices(indices)
```

## Phase State Machine

```
IDLE ──submit()──► SUBMITTING ──all stored OK──► DONE ──► QMessageBox.information → accept()
                       │
                  0 stored / exception
                       │
                       ▼
                     ERROR ──► QMessageBox.critical → reject()
```

Partial success (some clusters stored, some not) always ends as `DONE`. `ERROR`
fires only when every labeled cluster fails or an exception propagates out of
`_run_submission`. In both `DONE` and `ERROR` the dialog closes after the
scientist dismisses the message box.

## Dialog Layout (FORM page)

```
_RawClusterLabelingDialog (max height 500 px)
+── QStackedWidget
│   +── page 0 — FORM
│   │   +── Callout (green-tinted info box)
│   │   +── "Label all:" QComboBox  (ParticleType symbols)
│   │   +── QScrollArea
│   │       └── per cluster row:
│   │           +── 64×64 thumbnail (EnergyClusterWidget / Viridis)
│   │           +── σx  σy  px  /  energy keV
│   │           +── "Label:" QComboBox
│   +── page 1 — SPINNER
│       +── ArcSpinner  +  "Submitting…"
+── Button row
    +── [Cancel]  [Add to Training Set]  (disabled until ≥1 label set)
```

`QMessageBox.information` / `QMessageBox.critical` appear on top of the dialog
and replace the former result page entirely. The dialog closes immediately after
the box is dismissed.

## Button Gating

`_submitBtn` ("Add to Training Set") is disabled at construction and refreshed
after every label change via `RawClusterLabelingViewModel.has_any_label`:

```python
@property
def has_any_label(self) -> bool:
    return any(
        self._labels.get(i, ParticleType.UNCLASSIFIED) != ParticleType.UNCLASSIFIED
        for i in range(len(self._clusters))
    )
```

`_onRowLabelChanged` and `_onLabelAllChanged` both call `_refreshSubmitButton()`
after updating the VM.

## FITS Id Resolution

`fits_info_provider` runs on the submission background thread (called lazily
from `_run_submission`). It resolves the EPS database primary key for the
currently loaded FITS file:

1. Query EPS by filename — if a record exists, use its `fits_id`.
2. If not found, read metadata from `RawDataViewModel.active_capture_info()`
   (min, max, date, exposure) and call `store_fits_sync` to auto-register the
   file, then use the returned id.
3. Any failure (no file loaded, EPS down) raises `RuntimeError`, which
   `_run_submission`'s `except Exception` catches and surfaces as `Phase.ERROR`.

This handles FITS files from external labs that have never passed through the
ingest pipeline.

## `RawClusterLabelingViewModel` API

| Member | Description |
|---|---|
| `clusters` | The `ClusteredEventInfo` list offered for labeling |
| `phase` | Current `Phase` enum value |
| `stored_count` | Number of clusters successfully persisted |
| `error_message` | Set on `Phase.ERROR`; `None` otherwise |
| `has_any_label` | `True` when ≥ 1 cluster has a non-UNCLASSIFIED label |
| `label_for(index)` | Current `ParticleType` for a row |
| `energy_kev(index)` | Cluster energy in keV via `PhysicsConversionManager` |
| `set_label(index, pt)` | Set a single row's label |
| `set_all_labels(pt)` | Set every row to the same label |
| `submit()` | Transitions to SUBMITTING and starts the background thread |
| `add_phase_changed_callback(cb)` | Observer for phase transitions |

## Pixel Data

`ClusterStoreRequest.data` is always `None`. Raw pixel arrays are never stored in
the EPS database to avoid disk bloat; `hdu_id`, `fits_id`, and `bounding_box` are
sufficient for the UI to rehydrate pixel data from the original FITS file via
`ThumbnailLoaderService`.

## Related Pages

- [Raw Data View](Front-Design-Raw-Data-View) — host view and export handler
- [Clustered Event Widget](Front-Design-Clustered-Event-Widget) — triggers the flow
- [ZMQ Event Repository](Front-Design-ZMQ-Event-Repository) — FITS registration and cluster storage
