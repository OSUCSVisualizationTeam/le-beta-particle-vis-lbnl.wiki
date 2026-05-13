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
| `ClusterAnalysisView` | Wires `ClusteredEventWidget.exportRequested` to `ClusterAnalysisViewModel.exportSelectedCluster`; the ViewModel does not hold a direct reference to the widget |
| `ClusterAnalysisViewModel` | Calls the injected `_export_handler` with the selected `ClusteredEventInfo` list |
| `RawDataView` | Owns the export handler closure; resolves `fits_id` and `hdu_id`; creates `RawClusterLabelingViewModel` and `_RawClusterLabelingDialog`; removes exported clusters from the list on dialog acceptance |
| `RawClusterLabelingViewModel` | Pure-Python VM; owns per-cluster label state; drives async EPS submission |
| `_RawClusterLabelingDialog` | Two-page Qt dialog (FORM → SPINNER); surfaces outcomes via `QMessageBox` |
| `ZMQBasedEventRepository` | Resolves `fits_id` by filename and auto-registers new FITS files; stores cluster records |

## Full Sequence

```mermaid
sequenceDiagram
    participant W as ClusteredEventWidget
    participant CAView as ClusterAnalysisView
    participant CA as ClusterAnalysisViewModel
    participant RV as RawDataView
    participant LVM as RawClusterLabelingViewModel
    participant D as _RawClusterLabelingDialog
    participant Repo as ZMQBasedEventRepository
    participant EPS as EventPersistenceService

    W->>CAView: exportRequested (Qt signal)
    CAView->>CA: exportSelectedCluster()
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

```mermaid
stateDiagram-v2
    [*] --> IDLE
    IDLE --> SUBMITTING : submit()
    SUBMITTING --> DONE : at least one cluster stored
    SUBMITTING --> ERROR : all submissions failed or exception
    DONE --> [*] : QMessageBox.information then accept()
    ERROR --> [*] : QMessageBox.critical then reject()
```

Partial success (some clusters stored, some not) always ends as `DONE`. `ERROR`
fires only when `count == 0` (every labeled cluster failed) or an exception
propagates out of `_run_submission`. In `DONE` the dialog calls `accept()`; in
`ERROR` it calls `reject()` — the difference matters to `RawDataView`, which
only removes clusters from the list on `QDialog.Accepted`.

## Dialog Layout (FORM page)

```mermaid
graph TD
    Dialog["_RawClusterLabelingDialog\nmax height 500 px"]
    Stack["QStackedWidget"]
    Form["page 0 — FORM"]
    Spinner["page 1 — SPINNER"]
    Callout["Callout\ngreen-tinted info box"]
    LabelAll["Label all: QComboBox\nParticleType symbols"]
    Scroll["QScrollArea"]
    Row["per-cluster row"]
    Thumb["64x64 thumbnail\nEnergyClusterWidget / Viridis"]
    Stats["stats QLabel: sigmaX sigmaY px\nenergy QLabel: keV value"]
    RowLabel["Label: QComboBox"]
    Arc["ArcSpinner + Submitting label"]
    Buttons["Button row\nCancel | Add to Training Set\ndisabled until 1+ label set"]

    Dialog --> Stack
    Dialog --> Buttons
    Stack --> Form
    Stack --> Spinner
    Form --> Callout
    Form --> LabelAll
    Form --> Scroll
    Scroll --> Row
    Row --> Thumb
    Row --> Stats
    Row --> RowLabel
    Spinner --> Arc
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
from `_run_submission`). It returns `Tuple[int, int]` — `(fits_id, hdu_id)` —
where `hdu_id` comes from `RawDataViewModel.activeIndex`. Both values are
passed into every `ClusterStoreRequest`. The provider resolves `fits_id` as
follows:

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
| `remove_phase_changed_callback(cb)` | Remove a previously registered phase observer |

## Pixel Data

`ClusterStoreRequest.data` is always `None`. Raw pixel arrays are never stored in
the EPS database to avoid disk bloat; `hdu_id`, `fits_id`, and `bounding_box` are
sufficient for the UI to rehydrate pixel data from the original FITS file via
`ThumbnailLoaderService`.

## Related Pages

- [Raw Data View](Front-Design-Raw-Data-View) — host view and export handler
- [Clustered Event Widget](Front-Design-Clustered-Event-Widget) — triggers the flow
- [ZMQ Event Repository](Front-Design-ZMQ-Event-Repository) — FITS registration and cluster storage
