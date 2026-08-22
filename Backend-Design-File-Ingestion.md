_Owner: OSU Visualization Team | Last updated: 2026-08-22 | Status: Active_

# File Ingestion Pipeline

The unattended path: watches a directory for new FITS files and feeds each one through extraction, classification, and storage without any user interaction. Runs entirely in the backend process, alongside — but independent of — the [Event Persistence Service](<Backend-Design-Event-Persistence-Service>).

For the pattern-catalog framing (Observer/Producer-Consumer/Linear Pipeline), see [Design Patterns](<Design-Patterns>) §12 and §20 — this page covers the concrete components and their wiring, not repeated here.

## Components

| Class / function | File | Purpose |
|---|---|---|
| `PollingThread` | `backend/InitializePolling.py` | Owns the watchdog observer, the file queue, and the ingestion thread pool |
| `EventHandler` (watchdog) | `backend/InitializePolling.py` | **Not** the shared pub/sub `EventHandler` — see naming collision note below |
| `FileWatcher` | `backend/InitializePolling.py` | Wraps a `watchdog.observers.Observer` scheduled on the polling directory |
| `wait_for_file_stable` | `backend/FileStabilityCheck.py` | Polls a file's size until it stops changing, before ingestion begins |
| `PollingRunner` | `backend/PollingRunner.py` | Daemon-thread runner for `PollingThread`, mirrors `EPSRunner` |
| `process_file`, `store_fits`, `cluster_fits` | `backend/FileProcessing.py` | The per-file pipeline: load → store metadata → extract → classify → store clusters |
| `ClusterStorageBuffer` / `InMemoryClusterStorageBuffer` | `backend/ClusterStorageBuffer.py`, `backend/InMemoryClusterStorageBuffer.py` | Capacity-bounded buffer that accumulates clusters before one `BulkStorage` flush |

### ⚠ Naming collision: two unrelated `EventHandler` classes

`backend/InitializePolling.py` defines its own `class EventHandler(FileSystemEventHandler)` — a subclass of `watchdog`'s filesystem-event handler, reacting to `on_created`/`on_moved` by pushing file paths onto a queue. This is a **completely different class** from `common/EventHandler.py`, the shared publish/subscribe bus documented in [EventHandler](<Front-Design-EventHandler>). They share a name by coincidence; grepping the codebase for `EventHandler` will surface both. If you're here for the pub/sub bus, see the other page instead.

## Sequence: file detected → clusters stored

```mermaid
sequenceDiagram
    participant FS as Watched directory
    participant WD as watchdog Observer
    participant EH as EventHandler<br/>(FileSystemEventHandler)
    participant Q as file_queue
    participant Loop as file_uploaded loop
    participant Pool as ThreadPoolExecutor
    participant Stab as wait_for_file_stable
    participant FP as FileProcessing.process_file
    participant Cls as ClassifierService
    participant Buf as ClusterStorageBuffer
    participant EPS as Event Persistence Service

    FS-->>WD: file created / moved
    WD->>EH: on_created(event) / on_moved(event)
    EH->>Q: queue.put(path)
    Loop->>Q: get(timeout=1)
    Loop->>Pool: submit(_wait_and_process, path, ...)
    Pool->>Stab: wait_for_file_stable(path, ...)
    Stab-->>Pool: True (size stopped changing)
    Pool->>FP: process_file(config, path, buffer_factory, classifier_service)
    FP->>FP: CCDCaptureModel.load(file)
    FP->>EPS: REQ fits_ipc {"Action": "Storage", ...}
    EPS-->>FP: {"result": "success", "fits_id": N}
    loop for each HDU
        FP->>FP: _extract_hdu_clusters() — 4σ threshold, scipy.ndimage.label
        FP->>Cls: classify_cnn/nrg/bdt(batch) — one call per model, not per cluster
        Cls-->>FP: per-cluster confidence scores
        FP->>Buf: buffer.add(cluster) — for each cluster
        opt buffer reaches its configured capacity
            Buf->>EPS: REQ cluster_ipc {"Action": "BulkStorage", "clusters": [...]}
            EPS-->>Buf: {"result": "success", "cluster_ids": [...]}
        end
    end
    Note over Buf: Buffer is a context manager —<br/>leaving the with-block flushes any remainder on success
```

A cluster is never stored unclassified and updated later — classification happens in the same pass, before the cluster ever reaches the buffer (ADR-0012, [Design Patterns](<Design-Patterns>) §20). Failure at any step (a bad file, a stability timeout, an EPS round-trip failure) is logged and the pipeline moves on to the next file rather than stopping.

## Lifecycle

```mermaid
sequenceDiagram
    participant SM as ServicesManager
    participant PR as PollingRunner
    participant PT as PollingThread
    participant FW as FileWatcher

    SM->>PT: PollingThread() — constructed in start_all()
    SM->>PR: start(poller=PT)
    PR->>PR: threading.Thread(run, args=(PT,), daemon=True).start()
    PR->>PT: poller() → PollingThread.begin()
    PT->>FW: FileWatcher(handler, polling_location)
    FW->>FW: Observer.schedule() + start()
    PT->>PT: start ingest_thread (file_uploaded loop)
```

`ServicesManager.stop_all()` stops `Polling` before `EPS` — the ingestion pipeline's in-flight EPS round-trips only return promptly while EPS is still alive to reply; stopping EPS first would leave those requests hanging.

## Configuration

All tunables live under `pipeline:ingress:*` — polling location, stability-check interval/timeout, per-file processing timeout, and max concurrent files (thread pool size). See [Configuration Keys](<Configuration-Keys>) for the full list. `eps:cluster_storage_buffer_size` (not under `pipeline:`, since it's an EPS-facing tunable) controls the buffer flush threshold.

## See also

- [Event Persistence Service](<Backend-Design-Event-Persistence-Service>) — the storage side of every `store_fits`/`BulkStorage` call this pipeline makes.
- [Classification Design](<Classification-Design>) — the CNN/NRG/BDT models invoked per HDU.
- [Backend Design](<Backend-Design>) — how this pipeline fits alongside EPS and the classifier server.
