# ZMQ-Backed Event Repository

Concrete `EventRepository` implementation that communicates with Troy's Event Persistence Service (EPS) over ZMQ IPC sockets.

## Architecture

`ZMQBasedEventRepository` sits between the frontend ViewModels and the EPS backend. It translates domain operations (`fetch_events`, `query_clusters`, `store_cluster`) into the EPS JSON protocol and maps responses back to `Cluster` domain objects.

### Components

| Class | File | Purpose |
|-------|------|---------|
| `EPSDataClasses` | `common/EPSDataClasses.py` | Frozen dataclass DTOs for EPS requests/responses |
| `ZMQBasedEventRepository` | `common/ZMQBasedEventRepository.py` | ZMQ REQ client implementing `EventRepository` |
| `NoOpEventRepository` | `common/NoOpEventRepository.py` | Fallback when EPS is unavailable |

### Configuration Keys

| Key | Default | Description |
|-----|---------|-------------|
| `eps:cluster_ipc` | `ipc:///tmp/EPCCluster.ipc` | Cluster socket address |
| `eps:fits_ipc` | `ipc:///tmp/EPCFits.ipc` | FITS socket address |
| `eps:timeout_ms` | `5000` | ZMQ operation timeout |

## Sequence Diagrams

### Cluster Query (HistoricalViewModel.loadEvents)

```mermaid
sequenceDiagram
    participant HVM as HistoricalViewModel
    participant Repo as ZMQBasedEventRepository
    participant EPS as EventPersistenceService

    HVM->>HVM: setQueryFilter(ClusterQueryFilter)
    HVM->>HVM: loadEvents()
    HVM->>Repo: query_clusters(filter)
    Repo->>Repo: filter.to_eps_dict()
    Repo->>EPS: REQ socket → {"Action": "Retrieval", ...}
    EPS-->>Repo: {"result": "success", "clusters": [...]}
    Repo->>Repo: EPSClusterRecord.from_eps_dict()
    Repo->>Repo: _map_to_cluster() → Cluster
    Repo-->>HVM: List[Cluster]
    HVM->>HVM: _notify_events_changed()
```

### Cluster Storage

```mermaid
sequenceDiagram
    participant VM as ViewModel
    participant Repo as ZMQBasedEventRepository
    participant EPS as EventPersistenceService

    VM->>Repo: store_cluster(ClusterStoreRequest)
    Repo->>Repo: request.to_eps_dict()
    Repo->>EPS: REQ → {"Action": "Storage", ...}
    EPS-->>Repo: {"result": "success", "cluster_id": 42}
    Repo-->>VM: 42
```

### FITS Registration (`store_fits_sync`)

When a FITS file is not yet in the EPS database (e.g. files from external labs),
`RawDataView._onExportRequested` calls `store_fits_sync` to register it before
submitting cluster records.

```mermaid
sequenceDiagram
    participant RV as RawDataView (bg thread)
    participant Repo as ZMQBasedEventRepository
    participant EPS as EventPersistenceService

    RV->>Repo: query_fits_sync(FitsQueryFilter(filename=...))
    EPS-->>Repo: [] (not found)
    RV->>Repo: store_fits_sync(FitsStoreRequest(filename, date, min, max, exposure_time))
    Repo->>Repo: request.to_eps_dict()
    Repo->>EPS: REQ fits socket → {"Action": "Storage", ...}
    EPS-->>Repo: {"result": "success", "fits_id": 7}
    Repo-->>RV: 7
```

### EPS Unavailable (Fallback)

```mermaid
sequenceDiagram
    participant HVM as HistoricalViewModel
    participant Repo as NoOpEventRepository

    HVM->>Repo: query_clusters(filter)
    Repo->>Repo: log warning
    Repo-->>HVM: []
```

## Data Mapping

The EPS response has gaps compared to the frontend `Cluster` model. The repository fills them:

| Frontend Field | EPS Source | Workaround |
|---------------|------------|------------|
| `boundingBox` | Not in response | Synthesized from `data` shape |
| `centerX/Y` | Not in response | Brightest pixel via `np.argmax` |
| `cnn/nrg/bdtClassification` | Single `classification` string | Default to `0.0` |
| `data` shape | No shape metadata | Square-root reshape, fallback to 1-row |

## Synchronous vs asynchronous access

All repository methods expose an asynchronous callback/on-error shape
that posts the work to a daemon thread. `callback`/`on_error` themselves
fire from that daemon thread, not the Qt main thread — see "Dispatcher:
cross-thread callback marshal" below. Several operations also expose
synchronous siblings for callers already running on a dedicated worker thread:

| Sync method | Caller | Socket |
|---|---|---|
| `query_recent_clusters_sync` | Live Mode `FallbackClusterProvider` | Cluster |
| `query_fits_sync(FitsQueryFilter)` | `RawDataView` export handler (bg thread) | FITS |
| `store_fits_sync(FitsStoreRequest)` | `RawDataView` export handler (bg thread) | FITS |

`query_fits_sync` and `store_fits_sync` are declared on the abstract
`EventRepository` interface (raising `NotImplementedError`) and implemented in
`ZMQBasedEventRepository`. Prefer the async variants from any UI or ViewModel
code that runs on the main thread.

`NoOpEventRepository` provides safe-fallback semantics: when EPS is
unavailable, async methods invoke `callback([])` (no `on_error`) so
the UI renders an empty state rather than surfacing an error toast.
`update_classification` is the exception — it calls `on_error`
because there is no sensible "no-op success" for a write.

## Dispatcher: cross-thread callback marshal

`ZMQBasedEventRepository._run_async` runs `function()` on a plain
`threading.Thread`, then hands the result to `callback`/`on_error` — but
those calls are routed through an injectable `Dispatcher`
(`Callable[[Callable[[], None]], None]`, defined in `EventRepository.py`)
rather than invoked directly. The constructor defaults `dispatcher` to
`lambda fn: fn()` (inline call — used by tests and headless consumers, and
matches pre-existing behavior for `MockEventRepository`/`NoOpEventRepository`).

`MainViewModel` supplies the real Qt-seam dispatcher: a `Signal(object)`
connected `Qt.AutoConnection` to a slot that runs the callable. Per the
project's cross-thread callback convention, `Signal.emit()` always queues
correctly regardless of thread affinity — unlike `QTimer.singleShot`, which
requires a running Qt event loop on the *calling* thread and would silently
never fire when invoked from `_run_async`'s worker thread.

Post-condition: every `EventRepository` callback/`on_error` invocation lands
on the Qt main thread by construction, not by convention. This closes the
gap that made `HistoricalViewModel`'s `RLock` load-bearing on every observer
correctly wrapping its own callback registration in
`QMetaObject.invokeMethod(..., Qt.AutoConnection)` (issue #181).

```mermaid
sequenceDiagram
    participant Worker as ZMQ worker thread
    participant Repo as ZMQBasedEventRepository
    participant MVM as MainViewModel (Qt main thread)
    participant HVM as HistoricalViewModel

    HVM->>Repo: fetch_clusters(..., callback, on_error)
    Repo->>Worker: threading.Thread(async_wrapper).start()
    Worker->>Worker: result = function()
    Worker->>MVM: dispatch(lambda: callback(result))
    Note over Worker,MVM: Signal(object).emit() — Qt.AutoConnection queues<br/>onto MainViewModel's thread regardless of caller
    MVM->>MVM: _runDispatched(fn) on Qt main thread
    MVM->>HVM: callback(result)
    HVM->>HVM: _notify_events_changed() / _notify_selected_event_changed()
```

Live/manual verification: `tests/test_live_eventrepository_dispatcher.py`
drives this exact wiring (a standalone `Signal`/`Qt.AutoConnection`
dispatcher mirroring `MainViewModel`'s) against a real `QCoreApplication`
event loop and asserts the callback's thread identity. See "Live/manual-verification
tests" in `Team Standards for Development.md`.

## Error Handling

- ZMQ errors: logged as warning, returns `[]`/`None`/`False`
- EPS failure response: logged as warning, returns empty
- Invalid JSON: logged as warning, returns empty
- Fresh `zmq.REQ` socket per request with `LINGER=0` for clean teardown
