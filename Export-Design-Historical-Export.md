# Export Design: Historical Export Pipeline (#56)

The Historical Export pipeline spans two packages: `HistoricalExportViewModel` (in `le_beta_vis.frontend`) coordinates user interaction and progress, while the service layer (`le_beta_vis.export`) performs all disk I/O and rendering headlessly on a daemon thread.

**Package boundary:**

| Component | Package |
| :--- | :--- |
| `HistoricalExportViewModel` | `le_beta_vis.frontend.viewmodels` |
| `HistoricalExportService`, `H5ExportStorageService`, `DirectPNGClusterExportService`, `ClusterCardRenderPipeline`, `ExportStorageService`, `ClusterExportService` | `le_beta_vis.export` |

The pipeline exports filtered historical clusters to a self-describing HDF5 file and an optional ZIP archive of per-cluster PNG "Cluster Cards."

## Responsibilities

- Snapshot provenance (app version, calibration factors, filter JSON, hostname/user, FITS header attrs) at export start.
- Spawn a `HistoricalExportService` worker thread, forward progress into `MainWindowStatusViewModel.begin_progress` / `update_progress` / `end_progress`, and register a cancel callback.
- Toggle `HistoricalFilterBarViewModel.set_export_running(True/False)` so the filter bar locks its inputs and repaints the Save button red as Cancel.
- Delete the partial `.h5` plus the `images/` side directory if the user cancels.

## Save button gating

`HistoricalExportViewModel.gating_reason()` disables Save whenever the current filtered result count is 0 or 1 — exporting a single cluster (or nothing) isn't a meaningful "Save" action. `HistoricalView._updateEvents()` calls `set_result_count(len(events))` then re-checks gating on every events-changed callback, so the button tracks the live filter result count rather than the time preset/window (removed once paged retrieval made unbounded exports safe — see Pipeline stages below).

## Collaborators

| Collaborator | Role |
| :--- | :--- |
| `ExportStorageService` / `H5ExportStorageService` | Writes `/clusters` compound dataset, `/images/<cluster_id>` float arrays, `/export_info` attrs. |
| `ClusterExportService` / `DirectPNGClusterExportService` | Renders one PNG per cluster directly with numpy + Pillow (no matplotlib figure), using absolute HDU coords and a keV colorbar. |
| `ClusterCardRenderPipeline` | Runs `DirectPNGClusterExportService` in a `ThreadPoolExecutor` and streams results to a `ZipFile` via a dedicated writer thread. |
| `HistoricalExportService` | Orchestrates query → FITS hydration → HDF5 → Cluster Card ZIP on a daemon thread; owns the `CancelToken`. |
| `EventRepository.fetch_clusters_sync` | Source of clusters matching the `ClusterQueryFilter`; called in a loop, paging at `eps:retrieval_limit_max`, until a short page signals exhaustion. |
| `PhysicsConversionManager` | Single source of truth for ADU → keV — injected into `H5ExportStorageService`, `HistoricalExportService`, and the renderer context. No caller multiplies by a raw factor. |
| `Colormap` (`common/Colormap.py`) | Enum passed to the renderer. The VM coerces the config string at read time; unknown values log a WARNING and fall back to `Colormap.VIRIDIS`. |
| `ClusterMetadataLabels` | Pre-translated labels built by the View via `tr()` and passed down through `ClusterExportContext`. The renderer paints the structured `ClusterExportMetadata` produced by the ABC's `build_metadata` helper; cluster id appears only in the figure title, never repeated in the metadata panel. |
| `MainWindowStatusViewModel` | Progress + cancel button in the global status bar. |
| `HistoricalFilterBarViewModel` | Export-lock flag drives input disabling in `HistoricalFilterBar`. |

### Metadata labels

Because the service layer stays headless (no Qt imports), it cannot call
`tr()` itself. The View owns localization and constructs a frozen
`ClusterMetadataLabels` dataclass of pre-translated strings (energy,
pixels, σx/σy, full width x/y, energy per pixel, peak xy, selection, keV
unit, colorbar, x-axis, y-axis) on every Save click. The ViewModel
forwards the labels verbatim into `ExportRequest.labels`, which the
`HistoricalExportService` hands down into the renderer's
`ClusterExportContext`. A `ClusterMetadataLabels.default_english()`
fallback exists for tests and headless entry points that have no View.
This mirrors the `ActionableEvent` precedent: services emit structured
data, the frontend applies `tr()`.

### Logging

`HistoricalExportService` exposes a module-level logger and also hands
`self._logger.getChild("storage")` into `H5ExportStorageService` and
`self._logger.getChild("png")` into `DirectPNGClusterExportService`
— log lines carry the orchestrator → service chain so an export failure
is traceable by hierarchy.

## Sequence

```mermaid
sequenceDiagram
    actor User
    participant FB as HistoricalFilterBar
    participant HV as HistoricalView
    participant EVM as HistoricalExportViewModel
    participant ES as HistoricalExportService
    participant Repo as EventRepository
    participant H5 as H5ExportStorageService
    participant PNG as DirectPNGClusterExportService
    participant SVM as MainWindowStatusViewModel
    participant FBVM as HistoricalFilterBarViewModel

    User->>FB: click Save
    FB->>HV: saveClicked
    HV->>HV: ExportOptionsDialog.ask()
    HV->>HV: QFileDialog.getSaveFileName
    HV->>HV: build ClusterMetadataLabels via tr()
    HV->>EVM: export(out_path, filter, selection_summary, labels, include_pngs)
    EVM->>FBVM: set_export_running(True)
    EVM->>SVM: begin_progress("Exporting…", cancelable=True)
    SVM-->>EVM: token
    EVM->>SVM: add_cancel_callback(token, cancel)
    EVM->>ES: run_async(filter, out_path, provenance, on_progress)
    activate ES
    loop until short page
        ES->>Repo: fetch_clusters_sync(filter, limit, offset)
        Repo-->>ES: page of clusters
    end
    ES->>H5: write(.h5.partial, clusters, provenance, token)
    loop per cluster (optional ZIP)
        ES->>PNG: export(cluster, cluster_cards/<id>.png, colormap)
        ES-->>EVM: on_progress(stage, done, total)
        EVM->>SVM: update_progress(token, done, total)
    end
    ES->>ES: rename .partial → final
    deactivate ES
    ES-->>EVM: completed
    EVM->>SVM: end_progress(token)
    EVM->>FBVM: set_export_running(False)

    alt User cancels mid-export
        User->>SVM: click Cancel
        SVM-->>EVM: cancel callback
        EVM->>ES: cancel_token.cancel()
        ES->>ES: unlink .partial + images/
        ES-->>EVM: cancelled
        EVM->>SVM: end_progress(token)
        EVM->>FBVM: set_export_running(False)
    end
```

## Pipeline stages

| Stage | Key | Progress weight | Work |
| :--- | :--- | :--- | :--- |
| `query` | indeterminate | — | `EventRepository.fetch_clusters_sync` looped across pages until exhausted |
| `fits` | 0–70% | 0.70 | `ThumbnailLoaderService.request_cluster_data` fan-out; all requests submitted before waiting |
| `h5` | 70–80% | 0.10 | `H5ExportStorageService.write` → `.h5.partial` then atomic rename |
| `png` | 80–100% | 0.20 | `ClusterCardRenderPipeline` (ThreadPoolExecutor + ZipFile writer thread) |

## Threading model

- `HistoricalExportService.run_async` returns a `threading.Thread(daemon=True)`. All disk I/O, HDF5 writes, and PNG rendering happen off the main thread.
- `ClusterCardRenderPipeline` uses a `ThreadPoolExecutor` (2–16 workers) as producer and a dedicated `ClusterCardZipWriter` daemon thread as consumer, communicating via `queue.Queue`.
- The only objects touched on both threads are the `CancelToken` (`threading.Event`) and the `on_progress` callback, which must marshal back onto the Qt main thread using `Qt.AutoConnection` semantics per project convention.
- No `QApplication` dependency — the ViewModel and all services are pure Python and unit-tested headlessly.

## Placeholder references

- `H5ExportStorageService._resolve_per_model_label` — returns `ParticleType.UNCLASSIFIED.name` today; upgraded once **#36** (Troy's classifier) emits per-model labels.
- `LiveModeViewModel.saveCurrentFrame` — wiring is in place; the Live Mode control-strip button that calls it ships in **#183**.
