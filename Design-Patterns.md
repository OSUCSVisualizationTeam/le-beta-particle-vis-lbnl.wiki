# Design Patterns Reference

This document pairs each major feature area with the design patterns that structure it. The goal is to give contributors a fast orientation to the architectural decisions without reading every file. Patterns are named using the canonical GoF or POSA vocabulary where applicable.

---

## 1. MVVM Architecture (project-wide)

**Pattern: Model-View-ViewModel · Observer (callback registries) · Thread Affinity Enforcement**

All interactive screens follow MVVM. ViewModels are **pure Python** — no `QObject`, no `QPixmap` — so they run in headless CI. Views bind to ViewModels through named callback registries (`add_*_callback` / `_notify_*`) that the ViewModel fires when state changes. Because ViewModel callbacks can fire from background threads, Views never call Qt APIs directly inside a callback; instead they use one of two sanctioned thread-marshalling idioms:

- **Zero-arg callbacks**: `lambda: QMetaObject.invokeMethod(self, "slotName", Qt.AutoConnection)` with a pending-state attribute as the data transfer buffer.
- **Parameterized callbacks**: a class-level `Signal` whose `.emit` is registered as the callback — `Signal.emit` always queues correctly across threads regardless of thread affinity.

Key files:
- `src/le_beta_vis/frontend/viewmodels/` — all ViewModel classes
- `src/le_beta_vis/frontend/views/` and `src/le_beta_vis/frontend/widgets/` — all Views

---

## 2. Asynchronous Thumbnail Loading

**Pattern: Strategy · Thread Pool · Read-Through Cache · Idle-Timer Eviction**

`ThumbnailLoaderService` (`common/ThumbnailLoaderService.py`) is an abstract interface (Strategy) that decouples callers from any rendering or caching mechanism. The production implementation, `PrefetchingThumbnailLoaderService` (`common/PrefetchingThumbnailLoaderService.py`), uses a `ThreadPoolExecutor` to generate thumbnails off-thread and stores results in an in-memory dict keyed by cluster id. A secondary cache holds the last-opened FITS HDU set so multiple clusters from the same file share one disk read. A `threading.Timer` fires after a configurable idle period to evict the FITS cache and release memory when no thumbnails have been requested recently.

Key files:
- `src/le_beta_vis/common/ThumbnailLoaderService.py`
- `src/le_beta_vis/common/PrefetchingThumbnailLoaderService.py`

---

## 3. Event Bus (Pub/Sub)

**Pattern: Observer / Event Bus · Active Object · Bounded Buffer (producer-consumer)**

The event bus delivers `EventEnvelope` messages from any backend component to any frontend subscriber. `EventHandler` (`common/EventHandler.py`) is the Observable: it lazily spawns one `EventDispatchQueue` worker thread per unique event name the first time a subscriber registers for that name, so handlers for different events execute in parallel without head-of-line blocking. Each `EventDispatchQueue` (`common/EventDispatchQueue.py`) wraps a bounded `queue.Queue` with a configurable overflow policy (`DROP_OLDEST`, `DROP_NEWEST`, `BLOCK`), a coalesce window, and a trailing-edge throttle. `CallbackRegistry` (`common/CallbackRegistry.py`) is the thread-safe subscriber map; it returns copy-on-read snapshots so dispatch threads never hold the lock while invoking callbacks.

Key files:
- `src/le_beta_vis/common/EventHandlerInterface.py`
- `src/le_beta_vis/common/EventHandler.py`
- `src/le_beta_vis/common/EventDispatchQueue.py`
- `src/le_beta_vis/common/CallbackRegistry.py`

---

## 4. ZMQ Messaging Adapter Layer

**Pattern: Adapter · Proxy · Active Object · Decorator**

Four classes adapt raw ZMQ sockets to domain interfaces:

| Class | Pattern | Role |
|---|---|---|
| `ZMQEventHandlerClient` | **Adapter / Proxy** | Wraps a thread-safe `zmq.PUB` socket behind the `EventHandlerClient` ABC; drops messages on `EAGAIN` to prevent producer back-pressure. |
| `ZMQEventHandlerSource` | **Active Object** | Owns a daemon recv thread that polls a `zmq.SUB` socket and forwards deserialized envelopes to `EventHandler.dispatch`; reconnects with exponential backoff on failure. |
| `ZMQBasedEventRepository` | **Proxy** | Implements the `EventRepository` ABC by opening a fresh `zmq.REQ` socket per call (REQ/REP state-machine safety) on a short-lived daemon thread. |
| `ZMQEventLoggingHandler` | **Decorator / Adapter** | Subclasses `logging.Handler`; each `emit(record)` converts a `LogRecord` to an `EventEnvelope`, bridging Python's logging subsystem onto the ZMQ event bus without changing any call site. |

Key files:
- `src/le_beta_vis/common/ZMQEventHandlerClient.py`
- `src/le_beta_vis/common/ZMQEventHandlerSource.py`
- `src/le_beta_vis/common/ZMQBasedEventRepository.py`
- `src/le_beta_vis/common/ZMQEventLoggingHandler.py`

---

## 5. Cluster Extraction

**Pattern: Strategy · Factory Function · Background Thread with Progress Callback**

`ClusterExtractor` (`common/ClusterExtractor.py`) is an ABC with a single async `extract` method. Three concrete strategies cover different detection requirements:

- `GeneralClusterExtractor` — domain-agnostic, uses `scipy.ndimage.label`.
- `LBNLClassicalClusterExtractor` — iteratively removes the brightest cluster using `mlccd_diffusion.cluster_sigma`.
- `LBNLOptimizedClusterExtractor` — single-pass label enumeration, no `mlccd_diffusion` dependency.

Each runs on a daemon thread and accepts an optional progress callback. `ClusterExtractorFactory` (`common/ClusterExtractorFactory.py`) reads a config key and constructs the matching concrete type, returning the ABC so callers never reference the concrete class.

Key files:
- `src/le_beta_vis/common/ClusterExtractor.py`
- `src/le_beta_vis/common/GeneralClusterExtractor.py`
- `src/le_beta_vis/common/LBNLClassicalClusterExtractor.py`
- `src/le_beta_vis/common/LBNLOptimizedClusterExtractor.py`
- `src/le_beta_vis/common/ClusterExtractorFactory.py`

---

## 6. Interactive Filter Stack

**Pattern: Strategy · Pipeline (Chain of Responsibility) · Registry · Descriptor**

Each visualization filter is a `UniformVizFilter` subclass (`common/filter_pipeline/VizFilter.py`) that implements a single `filter(data) -> data` Strategy. The filters are composable: the `FilterStackViewModel` (`frontend/viewmodels/FilterStackViewModel.py`) maintains an ordered list of active filter entries with pinned structural guards at both ends; every mutation fires `stack_changed_callbacks` so the render pipeline re-runs automatically.

`FilterSpec` and `ParameterSpec` (`common/filter_pipeline/FilterSpec.py`) are frozen **Descriptor** dataclasses carrying declarative metadata (type id, display name, parameter bounds, widget kind) that the UI reads to render generic editor controls without a hard-coded switch statement. `FilterRegistry` (`common/filter_pipeline/FilterRegistry.py`) is a static catalog (`BUILTIN_FILTERS`) from which the Add-Filter menu and ViewModel seeding draw.

Filter presets are serialized to `.rcfilt` files by `FilterPresetService` (`frontend/viewmodels/FilterPresetService.py`), which validates against a schema derived at runtime from the registry — so new filters are automatically valid without schema changes.

Key files:
- `src/le_beta_vis/common/filter_pipeline/VizFilter.py`
- `src/le_beta_vis/common/filter_pipeline/FilterSpec.py`
- `src/le_beta_vis/common/filter_pipeline/FilterRegistry.py`
- `src/le_beta_vis/frontend/viewmodels/FilterStackViewModel.py`
- `src/le_beta_vis/frontend/viewmodels/FilterPresetService.py`

---

## 7. FITS Rendering Pipeline

**Pattern: Template Method · Pipeline (staged transformation) · Off-Screen Rendering**

`Fits2QPixmapConverter` (`frontend/fitsconverters/interface.py`) is an ABC that defines a five-step conversion protocol (Clip → Scale → Normalize → Colorize → Buffer) as abstract methods — a **Template Method** that all converters follow. `FastPixmapConverter` implements it with per-cluster auto-stretch for mosaic thumbnails; `OpenCVBasedConverter` applies a false-color LUT via OpenCV.

The interactive render path uses a two-stage **Pipeline**: `FilterStage` applies the active `FilterStack` (ADU→keV, user filters, scale preset, window normalization) and `ColormapStage` maps the `[0, 1]` result to RGB via `ColormapLUT`. The entire pipeline runs on a background render thread; the View receives a `numpy uint8` buffer and constructs a `QPixmap` only after marshalling to the main thread — the core **Off-Screen Rendering** strategy that keeps the UI responsive during heavy FITS files.

Key files:
- `src/le_beta_vis/frontend/fitsconverters/interface.py`
- `src/le_beta_vis/frontend/fitsconverters/RenderPipeline.py`
- `src/le_beta_vis/frontend/fitsconverters/fast.py`

---

## 8. Export Pipeline

**Pattern: Orchestrator / Sequential Pipeline · Producer-Consumer · Template Method · Strategy**

`HistoricalExportService` (`frontend/export/HistoricalExportService.py`) orchestrates a four-step sequential pipeline on a daemon thread: gather clusters from the repository → hydrate FITS pixel data → write the HDF5 archive → render and zip cluster-card PNGs. Each step returns a boolean gate; failure at any step short-circuits the pipeline and notifies the ViewModel via callbacks.

The PNG rendering step uses a **Producer-Consumer** pipeline: a `ThreadPoolExecutor` renders PNG files in parallel and feeds a `queue.Queue`; a single `ClusterCardZipWriter` daemon thread drains the queue and writes to the ZipFile, avoiding contention on the archive. Cooperative cancellation propagates through a `CancelToken` passed into each stage.

`ClusterExportService` (`frontend/export/ClusterExportService.py`) is a **Template Method** ABC that fixes the card layout sequence (title → plot → colorbar → metadata → save) while allowing subclasses to override individual panels. `ExportStorageService` (`frontend/export/ExportStorageService.py`) is a **Strategy** ABC for the HDF5 format, with `H5ExportStorageService` as the concrete implementation using a `.partial` → atomic rename write pattern.

Key files:
- `src/le_beta_vis/frontend/export/HistoricalExportService.py`
- `src/le_beta_vis/frontend/export/ClusterCardRenderPipeline.py`
- `src/le_beta_vis/frontend/export/ClusterExportService.py`
- `src/le_beta_vis/frontend/export/ExportStorageService.py`
- `src/le_beta_vis/frontend/export/H5ExportStorageService.py`

---

## 9. Live Mode Streaming

**Pattern: Strategy (pluggable source) · Observer · Double-Buffer / Partitioned Queue · Cache-Aside**

Live Mode displays a continuously advancing grid of the most recent detected clusters. The cluster supply is abstracted behind `ClusterProvider` (`common/ClusterProvider.py`) — a Strategy ABC with a single `fetch(count)` method. `FreshClusterProvider` subscribes to the `EventHandler` event bus (Observer) and buffers incoming live events in a bounded `deque`. `FallbackClusterProvider` pages through EPS historical records with a walking offset cursor, wrapping on exhaustion so the grid stays full during quiet periods.

`IncomingDataQueue` (`frontend/livemode/IncomingDataQueue.py`) is a **Partitioned Queue**: a fixed-capacity slot array divided by a pointer into a fresh section (front) and a fallback section (back), maintaining the invariant that live clusters always precede historical ones without needing two separate queues.

`LiveModeViewModel` keeps a single-entry `_hdu_cache` keyed by `(filename, hdu_id)` (**Cache-Aside**) so the FITS frame for the featured cluster is not reloaded on every animation tick.

Key files:
- `src/le_beta_vis/common/ClusterProvider.py`
- `src/le_beta_vis/frontend/livemode/FreshClusterProvider.py`
- `src/le_beta_vis/frontend/livemode/FallbackClusterProvider.py`
- `src/le_beta_vis/frontend/livemode/IncomingDataQueue.py`
- `src/le_beta_vis/frontend/livemode/LiveModeViewModel.py`

---

## 10. Backend Service Orchestration

**Pattern: Facade · Active Object**

`ServicesManager` (`backend/ServicesManager.py`) is a **Facade** that owns one `EPSRunner` and one `PollingRunner` and exposes a single `start_all` / `stop_all` / `restart` surface, hiding daemon thread orchestration and ZMQ socket lifecycle from the rest of the application.

`EPSRunner` and `PollingRunner` are **Active Objects**: each encapsulates a service (EPS database server, file-ingest polling thread) on a dedicated daemon thread and manages its lifecycle (`start`, `stop`, `is_running`). `EPSRunner` additionally wires `ZMQEventLoggingHandler` to Python's root logger on startup so all backend log records flow onto the event bus.

Key files:
- `src/le_beta_vis/backend/ServicesManager.py`
- `src/le_beta_vis/backend/EPSRunner.py`
- `src/le_beta_vis/backend/PollingRunner.py`

---

## 11. Event Persistence Service — Reactor

**Pattern: Reactor (I/O demultiplexing)**

`EventPersistenceService` (`backend/EventPersistenceService.py`) runs a single-threaded event loop using `zmq.Poller` to multiplex three ZMQ REP sockets (FITS metadata, cluster storage, command channel) without spawning additional threads. Each poll cycle dispatches the ready socket's payload to its handler method, which executes MySQL stored procedures and replies in the same cycle. This is the **Reactor** pattern: a single demultiplexing loop routes I/O events to registered handlers, keeping the server single-threaded and deadlock-free.

Key file:
- `src/le_beta_vis/backend/EventPersistenceService.py`

**Full design:** [Backend-Design-Event-Persistence-Service](<Backend-Design-Event-Persistence-Service>)

---

## 12. File Ingest Pipeline

**Pattern: Observer (Watchdog) · Producer-Consumer Queue · Linear Pipeline**

`InitializePolling` (`backend/InitializePolling.py`) uses the `watchdog` library's **Observer** pattern: a `watchdog.events.FileSystemEventHandler` subclass reacts to `on_created` filesystem events and pushes new file paths onto a `queue.Queue`. `PollingThread` drains that queue on a separate worker thread, forming a **Producer-Consumer** pipeline driven by filesystem events rather than polling intervals.

For each file dequeued, `FileProcessing.process_file` (`backend/FileProcessing.py`) executes a **Linear Pipeline**: load FITS → store file metadata to EPS → iterate HDUs → threshold and label pixels → compute diffusion sigma → classify (CNN/NRG/BDT, batched per HDU — see §19 below) → store each cluster to EPS with per-model scores in one round-trip. Failure at any step logs a warning and continues to the next file rather than stopping the pipeline.

Key files:
- `src/le_beta_vis/backend/InitializePolling.py`
- `src/le_beta_vis/backend/FileProcessing.py`

**Full design:** [Backend-Design-File-Ingestion](<Backend-Design-File-Ingestion>)

---

## 13. Configuration Management

**Pattern: Strategy · Lazy Initialization · Write-Through Cache · Prototype**

`ConfigurationService` (`common/ConfigurationService.py`) is an ABC (Strategy) with typed getters (`get_int`, `get_float`, `get_str`, `get_bool`). `YAMLBackedConfigurationService` (`common/YAMLBackedConfigurationService.py`) implements it with **Lazy Initialization**: the user YAML file is only loaded on the first access. Any key missing from the user file is seeded from `config/defaults.yaml` (**Prototype** — the defaults file acts as the authoritative template for new installations) and immediately persisted (**Write-Through Cache**), so the user file always reflects the full key set after the first run.

Key files:
- `src/le_beta_vis/common/ConfigurationService.py`
- `src/le_beta_vis/common/YAMLBackedConfigurationService.py`
- `src/le_beta_vis/config/defaults.yaml`

---

## 14. Physics Unit Conversion

**Pattern: Strategy · Single Responsibility (centralized conversion)**

`PhysicsConversionManager` (`common/PhysicsConversionManager.py`) is an ABC with `adu_to_kev()`, `kev_to_adu()`, and threshold helpers. The concrete `PhysicsConversionManagerImpl` reads calibration constants from `ConfigurationService`, keeping them tunable per detector without touching any formula. All ADU↔keV conversions in the codebase route through this interface — no component stores a raw conversion factor and multiplies inline.

Key file:
- `src/le_beta_vis/common/PhysicsConversionManager.py`

---

## 15. Colormap LUT

**Pattern: Flyweight · `@lru_cache` (lazy shared instance)**

`colormap_lut` (`common/ColormapLUT.py`) builds a 256-entry RGB lookup table for each `Colormap` enum member and caches the result with `@lru_cache`. Every caller that requests the same colormap receives the identical `numpy` array object — a **Flyweight** — so LUT construction cost is paid once per process lifetime regardless of how many thumbnails or render passes request it.

Key file:
- `src/le_beta_vis/common/ColormapLUT.py`

---

## 16. Classifier ZMQ Server

**Pattern: Reactor · Strategy Dispatch**

`ZMQBasedClassifierServer` (`backend/ZMQBasedClassifierService.py`) mirrors the EPS Reactor: a `zmq.Poller` loop multiplexes a classifier REP socket and a command REP socket on one thread. Classifier requests are routed by a `model` field value (`CNN`, `NRG`, `BDT`) to the matching method on the injected `ClassifierService` **Strategy**, so the server logic is independent of the underlying ML framework.

Key file:
- `src/le_beta_vis/backend/ZMQBasedClassifierService.py`

---

## 17. Null Object / Test Doubles

**Pattern: Null Object · Test Double (Mock/Stub)**

Every major service ABC ships with one or two companion implementations that satisfy the interface contract without external dependencies, enabling headless CI and UI development against synthetic data:

| Class | Pattern | Purpose |
|---|---|---|
| `NoOpEventRepository` | **Null Object** | Returns empty results; logs a warning per call. Safe drop-in when EPS is unavailable. |
| `MockEventRepository` | **Test Double** | Returns pre-seeded synthetic `Cluster` objects with Gaussian pixel blobs; supports filtered and paginated queries. |
| `MockClassifierService` | **Test Double / Stub** | Returns randomized classification scores with a simulated delay, for UI development without a live ML backend. |
| `MockClusterExtractor` | **Test Double / Stub** | Simulates async extraction with `threading.Timer`, returning a single trivial cluster after a configurable delay. |

Key files:
- `src/le_beta_vis/common/NoOpEventRepository.py`
- `src/le_beta_vis/common/MockEventRepository.py`
- `src/le_beta_vis/common/MockClassifierService.py`
- `src/le_beta_vis/common/MockClusterExtractor.py`

---

## 18. Histogram Data Model

**Pattern: Value Object · Factory Method**

`HistogramDataModel` (`common/HistogramDataModel.py`) is an immutable frozen dataclass carrying histogram state (bins, counts, range). `HistogramDataModel.from_pixel_data` is a **Factory Method** that computes `numpy.histogram` and returns a fully initialized instance, making construction safe and separating the domain computation from the display layer that renders it.

Key file:
- `src/le_beta_vis/common/HistogramDataModel.py`

---

## 19. LBNL Tritium Classifier Backend

**Pattern: Strategy · Factory Function · Sidecar (companion metadata) · Bounded Thread Pool**

`ClassifierService` (`common/ClassifierService.py`) is a **Strategy** ABC; `ClassifierServiceFactory` (`common/ClassifierServiceFactory.py`) is a config-driven **Factory Function** that switches between `MockClassifierService` (randomized scores) and `LBNLTritiumClassifierService` (real CNN/NRG/BDT inference) based on `classifier:service_backend` — mirroring `ClusterExtractorFactory` (§5).

Each trained-weights artifact ships with a **Sidecar**: a `*.meta.json` companion file (`cnn.meta.json`, `nrg.meta.json`) recording the exact training-time preprocessing parameters (pixel-normalization ceiling, energy threshold, architecture dimensions). Inference reconstructs preprocessing from the sidecar rather than a runtime config key, so a given weights file can never silently drift from what it was actually trained with.

`LBNLTritiumClassifierService` routes all model inference through one shared `ThreadPoolExecutor` (`classifier:inference_workers`, default 1) owned by the service instance — a **Bounded Thread Pool** that decouples ML inference concurrency from both file-ingestion concurrency (`pipeline:ingress:max_concurrent_files`) and the interactive dialog's calls, so every caller of one service instance is throttled uniformly.

Key files:
- `src/le_beta_vis/common/ClassifierService.py`
- `src/le_beta_vis/common/ClassifierServiceFactory.py`
- `src/le_beta_vis/common/LBNLTritiumClassifierService.py`
- `src/le_beta_vis/common/MockClassifierService.py`

---

## 20. Batched Classification in the File Ingest Pipeline

**Pattern: Scatter-Gather (batched inference)** — extends §12 File Ingest Pipeline

`FileProcessing.cluster_fits()` collects every cluster detected in one HDU into a list, then calls `classify_cnn`/`classify_nrg`/`classify_bdt` once each against the whole list — one `model.predict()` per model, not per cluster (**Gather**) — before scattering the returned per-cluster scores back onto each `Cluster` object and deriving the aggregate `ParticleType` label. Classification happens in this same single pass, before any cluster reaches `ClusterStorageBuffer` — single-pass, not retroactive (ADR-0012): a cluster is never stored unclassified and updated later via `update_classification`.

Key file:
- `src/le_beta_vis/backend/FileProcessing.py`

---

## Pattern Summary Index

| Pattern | Where used |
|---|---|
| Model-View-ViewModel (MVVM) | All frontend screens |
| Observer / Callback Registry | All ViewModel→View bindings; EventHandler |
| Strategy (ABC + concrete variants) | ThumbnailLoaderService, ClusterExtractor, ClassifierService, ConfigurationService, PhysicsConversionManager, ExportStorageService, ClusterProvider, VizFilter |
| Thread Pool | PrefetchingThumbnailLoaderService, ClusterCardRenderPipeline, LBNLTritiumClassifierService (bounded inference pool) |
| Active Object | EventDispatchQueue, ZMQEventHandlerSource, EPSRunner, PollingRunner |
| Reactor (zmq.Poller loop) | EventPersistenceService, ZMQBasedClassifierServer |
| Pipeline / Chain of Stages | RenderPipeline, HistoricalExportService, FileProcessing |
| Producer-Consumer (Bounded Queue) | EventDispatchQueue, ClusterCardRenderPipeline, InitializePolling |
| Template Method | Fits2QPixmapConverter, ClusterExportService |
| Adapter | ZMQEventHandlerClient/Source, ZMQBasedEventRepository, ZMQEventLoggingHandler |
| Facade | ServicesManager |
| Factory Function | ClusterExtractorFactory, ClassifierServiceFactory |
| Registry / Catalog | FilterRegistry, ActionRegistry |
| Descriptor (metadata-driven UI) | FilterSpec / ParameterSpec |
| Flyweight + lru_cache | ColormapLUT |
| Read-Through Cache + Idle Eviction | PrefetchingThumbnailLoaderService (FITS HDU cache) |
| Lazy Init + Write-Through Cache | YAMLBackedConfigurationService |
| Prototype (seed from defaults) | YAMLBackedConfigurationService / defaults.yaml |
| Double-Buffer / Partitioned Queue | IncomingDataQueue (Live Mode) |
| Cache-Aside | LiveModeViewModel (FITS HDU single-entry cache) |
| Thread Affinity Enforcement | All Views (QMetaObject.invokeMethod / Signal.emit idioms) |
| Null Object | NoOpEventRepository |
| Test Double / Mock | MockEventRepository, MockClassifierService, MockClusterExtractor |
| Value Object / Factory Method | HistogramDataModel, EventEnvelope |
| Observer (Watchdog) | InitializePolling (filesystem events) |
| Sidecar (companion metadata) | LBNLTritiumClassifierService (`*.meta.json`) |
| Scatter-Gather (batched inference) | FileProcessing.cluster_fits() |
