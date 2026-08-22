_Owner: OSU Visualization Team | Last updated: 2026-08-22 | Status: Active_

# Event Persistence Service

Server side of the pattern documented from the client's view in [ZMQ Event Repository](<Front-Design-ZMQ-Event-Repository>). Wire-level JSON request/response shapes are the source of truth in [API Spec](<API Spec>) and are not repeated here; this page covers the server's architecture, lifecycle, and SQL usage. Table/column definitions live in [MySQL Schema & ERD](<Data-Model-MySQL-Schema>) — this page covers when and why each stored procedure gets called, not its SQL contract.

## Why it exists

The Event Persistence Service (EPS) is the only component in the system that holds a MySQL connection. Every other process — the interactive GUI and the unattended file-ingestion pipeline — talks to MySQL exclusively through EPS's ZMQ REQ/REP sockets, so schema changes, connection pooling, and query logic all live in one place.

## Components

| Class / function | File | Purpose |
|---|---|---|
| `EventPersistence` | `backend/EventPersistenceService.py` | The EPS itself — owns the MySQL connection and the ZMQ Reactor loop |
| `paged_retrieve_clusters` | `backend/PagedClusterRetrieval.py` | Bounded, paginated cluster `SELECT` for the `PagedRetrieval` action |
| `bulk_insert_clusters` | `backend/BulkClusterInsert.py` | Multi-row `INSERT` (with per-row fallback) for the `BulkStorage` action |
| `ClusterStorageBuffer` / `InMemoryClusterStorageBuffer` | `backend/ClusterStorageBuffer.py`, `backend/InMemoryClusterStorageBuffer.py` | Client-side capacity-bounded buffer that accumulates clusters before flushing to `BulkStorage` — used by the ingestion pipeline, not by EPS itself |
| `EPSRunner` | `backend/EPSRunner.py` | Runs `EventPersistence` on a daemon thread; wires log forwarding and startup signals |
| `ServicesManager` | `backend/ServicesManager.py` | Facade that starts/stops `EPSRunner` and `PollingRunner` together |
| `EPSDataClasses` | `common/EPSDataClasses.py` | Frozen dataclass DTOs for EPS requests/responses (shared with the client side) |
| `EPSStartupSignals` | `common/EPSStartupSignals.py` | Publishes `eps.startup.status` readiness envelopes on their own PUB socket |

### Class diagram

```mermaid
classDiagram
    class EventPersistence {
        -conn
        -ConfigurationService config
        -EPSStartupSignals _startup_signals
        +initialize_server()
        +db_connect()
        +cluster_event(request, socket)
        +fits_event(request, socket)
        +store_fits(request) int
        +store_cluster(request) int
        +retrieve_fits(filter) dict
        +retrieve_clusters(filter) dict
        +retrieve_recent_clusters(filter) dict
        +classify_cluster(request) dict
        +bulk_store_clusters(request) BulkInsertClustersResponse
        +paged_retrieve_clusters(filter) PagedRetrieveClustersResponse
    }

    class EPSRunner {
        -Thread thread
        -bool running
        -EPSStartupSignals _startup_signals
        +start()
        +run()
        +stop()
        +is_running() bool
    }

    class ServicesManager {
        -EPSRunner EPS
        -PollingRunner Polling
        +start_all()
        +stop_all()
        +restart()
    }

    class EPSStartupSignals {
        -ZMQEventHandlerClient _client
        +publish_status(db_connected, sockets_bound)
        +close()
    }

    class PagedClusterRetrieval {
        +paged_retrieve_clusters(conn, filter, default_limit, max_limit)
    }

    class BulkClusterInsert {
        +bulk_insert_clusters(conn, clusters)
    }

    ServicesManager *-- EPSRunner
    EPSRunner --> EventPersistence : constructs on daemon thread
    EPSRunner *-- EPSStartupSignals
    EventPersistence --> EPSStartupSignals : publish_status()
    EventPersistence ..> PagedClusterRetrieval : delegates PagedRetrieval
    EventPersistence ..> BulkClusterInsert : delegates BulkStorage
```

## The Reactor loop

`EventPersistence.initialize_server()` binds three ZMQ `REP` sockets — `eps:fits_ipc`, `eps:cluster_ipc`, `eps:command_ipc` — and runs a single-threaded `zmq.Poller` loop over all three. Each poll cycle (100ms timeout) checks which sockets are ready, dispatches the payload to `cluster_event()`, `fits_event()`, or the inline command handler, and replies before the next iteration. There is no thread pool and no per-request thread — every stored-procedure call and every `SELECT` runs to completion on this one loop before the next request is even read off the socket.

This is deliberate: MySQL transactions and connection state are not thread-safe to share, and a single-threaded Reactor means there's never a second in-flight query racing the first. The tradeoff is that one slow query blocks every other client — see [Configuration Keys](<Configuration-Keys>)'s `eps:timeout_ms` for how callers bound their wait.

### A representative round-trip (single-cluster Storage)

```mermaid
sequenceDiagram
    participant Client as Caller<br/>(RawDataView / FileProcessing)
    participant Sock as cluster_ipc (REP)
    participant EPS as EventPersistence
    participant DB as MySQL

    Client->>Sock: REQ {"Action": "Storage", ...}
    Sock-->>EPS: recv_json() via zmq.Poller
    EPS->>EPS: cluster_event() → _handle_storage()
    EPS->>EPS: ClusterStoreRequest.from_eps_dict(request)
    EPS->>DB: cursor.callproc("insert_cluster", proc_args)
    DB-->>EPS: out_clusterID
    EPS->>DB: commit()
    EPS-->>Sock: {"result": "success", "cluster_id": N}
    Sock-->>Client: REP
```

Exact request/response JSON shapes for every action (`Storage`, `Retrieval`, `RecentRetrieval`, `UpdateClassification`, `PagedRetrieval`, `BulkStorage` on `cluster_ipc`; `Storage`, `Retrieval`, `Clusters` on `fits_ipc`; `Kill`/`Stop`/`Start` on `command_ipc`) are documented in [API Spec](<API Spec>) — not duplicated here.

## Lifecycle

```mermaid
sequenceDiagram
    participant SM as ServicesManager
    participant Runner as EPSRunner
    participant EPS as EventPersistence
    participant Sig as EPSStartupSignals

    SM->>Runner: start()
    Runner->>Runner: threading.Thread(run, daemon=True).start()
    Runner->>EPS: EventPersistence(startup_signals=Sig)
    EPS->>EPS: db_connect() — retries up to eps:db_connect_retry_max_attempts
    EPS->>EPS: initialize_server() — bind fits_ipc, cluster_ipc, command_ipc
    EPS->>Sig: publish_status(db_connected, sockets_bound=True)
    Note over Sig: Re-broadcast every eps:startup_status_broadcast_interval_ms<br/>for eps:startup_status_broadcast_window_ms — mitigates the<br/>pub/sub "slow joiner" race for a late-connecting subscriber
    EPS->>EPS: enter zmq.Poller loop
```

`db_connect()` retries with a fixed backoff (`eps:db_connect_retry_backoff_ms`) up to `eps:db_connect_retry_max_attempts` times, publishing a status envelope on each failed attempt when `startup_signals` is injected — this is what lets a splash screen show retry progress instead of a blank wait. If every attempt fails, EPS still starts serving with `self.conn = None`; each request method reconnects on demand (`if not self.conn: self.conn = self.db_connect()`). See [Startup Readiness](<Front-Design-Startup-Readiness>) for the frontend side of this handshake.

`EPSRunner` additionally wires `ZMQEventLoggingHandler` onto Python's root logger at construction, so every backend log record flows onto the shared event bus — see [EventHandler](<Front-Design-EventHandler>).

## Persistence semantics

| EPS action | Handler method | SQL used |
|---|---|---|
| `cluster_ipc` / `Storage` | `store_cluster()` | `insert_cluster` procedure |
| `cluster_ipc` / `BulkStorage` | `bulk_store_clusters()` → `BulkClusterInsert.bulk_insert_clusters()` | Raw multi-row `INSERT` — **bypasses `insert_cluster`**, see Known risk below |
| `cluster_ipc` / `Retrieval` | `retrieve_clusters()` | `SELECT ... JOIN fits_files ... LIMIT 2000` (hardcoded cap, not configurable) |
| `cluster_ipc` / `RecentRetrieval` | `retrieve_recent_clusters()` | `SELECT ... ORDER BY fits_files.date DESC LIMIT %s OFFSET %s` |
| `cluster_ipc` / `PagedRetrieval` | `paged_retrieve_clusters()` → `PagedClusterRetrieval.paged_retrieve_clusters()` | `SELECT ... LIMIT %s OFFSET %s`, bounded by `eps:retrieval_limit_default`/`eps:retrieval_limit_max` |
| `cluster_ipc` / `UpdateClassification` | `classify_cluster()` | `insert_classifications` procedure |
| `fits_ipc` / `Storage` | `store_fits()` | `insert_fits` procedure |
| `fits_ipc` / `Retrieval`, `Clusters` | `retrieve_fits()` (+ `retrieve_clusters()` for `Clusters`) | Plain `SELECT` on `fits_files` |

A freshly-extracted `Cluster` is always written via `store_cluster`/`bulk_store_clusters` with its classification already set in the same round-trip — `UpdateClassification`/`insert_classifications` exists only to retroactively relabel a cluster that was previously stored without one (see `FileProcessing.py`'s single-pass convention, [Design Patterns](<Design-Patterns>) §20).

## Known risk: `BulkClusterInsert` column drift

`bulk_insert_clusters()` and its per-row fallback both build their `INSERT` from `CLUSTER_INSERT_COLUMNS`, a hand-maintained tuple in `BulkClusterInsert.py` — they never call `insert_cluster`. Both bulk-path branches build from the same constant, so the two bulk-path variants can't drift from *each other*, but nothing checks that constant against the actual `clusters` table defined in `eventPersistence.sql` (see [MySQL Schema & ERD](<Data-Model-MySQL-Schema>)). A column added to one and not the other fails at runtime — a `KeyError` in `_row_values()` if the table gained a column `BulkClusterInsert.py` doesn't know about, or a MySQL error if the reverse happens.

**Suggested mitigation (not implemented):** a test that introspects `INFORMATION_SCHEMA.COLUMNS` for `clusters` (excluding `clusterID`, which is `AUTO_INCREMENT` and correctly absent from the INSERT) and asserts it matches `CLUSTER_INSERT_COLUMNS` exactly, so a schema change without a matching code change fails CI instead of production.

## See also

- [ZMQ Event Repository](<Front-Design-ZMQ-Event-Repository>) — the client side of this same protocol.
- [Backend Design](<Backend-Design>) — how EPS fits alongside the file-ingestion pipeline and classifier server.
- [File Ingestion](<Backend-Design-File-Ingestion>) — the pipeline that drives most of EPS's write traffic.
