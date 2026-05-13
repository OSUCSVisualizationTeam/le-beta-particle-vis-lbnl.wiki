_Owner: OSU Visualization Team | Last updated: 2026-04-25 | Status: Active_

# System Design (with diagrams)

> The big picture: main parts, how they talk, data flow, key assumptions.

## Big picture

The system is a modular, service-oriented desktop application separating automated data processing from interactive analysis.

### Components
-   **Interactive Raw Data Analysis Application:** Tab-based desktop GUI for manual discovery, filtering, and FITS inspection. Includes Mosaic View for HDU navigation, ROI selection, async cluster extraction, and energy histogram analysis.
-   **Historical Event Analysis Application:** Tab-based desktop GUI for monitoring live results and querying classified events. Features EventGridWidget with thumbnail badges, detail Inspector panel, and filter bar for querying by particle type, confidence, and date range.
-   **Unattended Ingress & Processing Pipeline:** Background daemon that detects new FITS files (watchdog observer), segments (clustering), and classifies them via ML models (CNN, NRG, BDT).
-   **Event Persistence Service (EPS):** ZMQ IPC server on `/tmp/EPCCluster.ipc` and `/tmp/EPCFits.ipc` providing REQ/REP access to the MySQL database. Only EPS connects to MySQL directly.
-   **Configuration Management:** `YAMLBackedConfigurationService` reads user overrides from `~/mlccd_viz.yaml` with bundled defaults from `config/defaults.yaml`. A `RedisBackedConfigurationService` exists but is deprecated.
-   **Results Export & Reporting:** (`le_beta_vis.export` package) Headless, threaded pipeline that exports filtered historical clusters to a self-describing HDF5 file plus an optional ZIP archive of per-cluster PNG "Cluster Cards." Orchestrated by `HistoricalExportService`; storage written by `H5ExportStorageService`; cards rendered by `DirectPNGClusterExportService` (Pillow, no matplotlib). See [Export Design](<Export-Design>).

### Data Flow

#### 1. Unattended Path (High-Precision & Notification)
1.  **Ingress:** Pipeline detects new FITS file via watchdog observer.
2.  **Process:** Segmentation (Clustering) -> ML Classification (CNN, NRG, BDT).
3.  **Persist:** Pipeline stores classified clusters via ZMQ REQ to EPS. EPS writes to MySQL.
4.  **Monitor:** GUI (Live Mode) polls EPS via `ZMQBasedEventRepository.query_clusters()` and updates dashboard.

#### 2. Interactive Path (Human-in-the-Loop)
1.  **Load:** User opens raw FITS file in GUI.
2.  **Explore:** User navigates Mosaic View and applies a non-destructive Filter Stack; optionally loads a saved filter preset from a `.rcfilt` file (File → Import Filter Preset…).
3.  **Analyze:** User runs asynchronous clustering on ROI.
4.  **Curate:** User inspects cluster, verifies label, and stores via `EventRepository.store_cluster()` -> ZMQ REQ -> EPS -> MySQL.
5.  **Save Preset (optional):** User exports the current filter stack to a `.rcfilt` file (File → Export Filter Preset…) for reuse in future sessions or sharing with other lab users.

## Communication Architecture
-   **ZMQ IPC (primary):** All GUI-to-Backend and Pipeline-to-Backend communication uses ZMQ REQ/REP over Unix domain sockets (`/tmp/EPCCluster.ipc`, `/tmp/EPCFits.ipc`). The GUI never connects to MySQL directly.
-   **Data Contract (MySQL, EPS-internal):** Only EPS holds a MySQL connection. Clients interact through ZMQ messages that map to database operations.
-   **Configuration (local file):** Each process loads its own `YAMLBackedConfigurationService` instance from `~/mlccd_viz.yaml` and bundled `config/defaults.yaml`. There is no network-based configuration service at runtime.

## Diagrams

### System Container

```mermaid
graph LR
    subgraph Desktop Application
        RawTab["Raw Data Tab"]
        HistTab["Historical Tab"]
        SettingsDlg["Settings Dialog"]
        ConfigSvc["YAMLBackedConfigurationService"]
        PhysMgr["PhysicsConversionManager"]
        ExportSvc["Results Export &<br/>Reporting<br/>(le_beta_vis.export)"]
    end

    subgraph Backend Services
        EPS["Event Persistence Service<br/>(ZMQ IPC)"]
        Pipeline["Ingress & Processing<br/>Pipeline (daemon)"]
    end

    MySQL[(MySQL)]
    YAML[("~/mlccd_viz.yaml<br/>+ config/defaults.yaml")]
    FITS["FITS Watch<br/>Directory"]
    LocalFS[("Local File System<br/>HDF5 / ZIP")]

    RcFilt[(".rcfilt<br/>Filter Presets")]

    RawTab -- "ZMQ REQ<br/>store_cluster" --> EPS
    HistTab -- "ZMQ REQ<br/>query_clusters" --> EPS
    HistTab -- "export request" --> ExportSvc
    Pipeline -- "ZMQ REQ<br/>store results" --> EPS
    EPS -- SQL --> MySQL
    ConfigSvc -- "file read" --> YAML
    Pipeline -- "watchdog" --> FITS
    RawTab -- "file read" --> FITS
    RawTab -- "read / write" --> RcFilt
    ExportSvc -. "FITS pixel read" .-> FITS
    ExportSvc -- "writes" --> LocalFS
```

### Frontend MVVM Components

```mermaid
graph TD
    MainVM["MainViewModel"]

    MainVM --> RawVM["RawDataViewModel"]
    MainVM --> HistVM["HistoricalViewModel"]
    MainVM --> SettingsVM["SettingsViewModel"]
    MainVM --> ConfigAbs
    MainVM --> PhysicsAbs

    RawVM --> MosaicVM["MosaicViewModel"]
    RawVM --> ClusterVM["ClusterAnalysisViewModel"]
    RawVM --> FilterStackVM["FilterStackViewModel"]
    FilterStackVM -. "save / load via" .-> PresetSvc["FilterPresetService\n(.rcfilt)"]

    HistVM --> InspectorVM["InspectorViewModel"]
    HistVM --> FilterBarVM["FilterBarViewModel"]
    HistVM --> ExportVM["HistoricalExportViewModel"]
    HistVM --> EventRepoAbs

    ExportVM -. "orchestrates" .-> ExportPkg["le_beta_vis.export<br/>services"]

    subgraph Services
        ConfigAbs["ConfigurationService"]
        PhysicsAbs["PhysicsConversionManager"]
        EventRepoAbs["EventRepository"]
    end

    ConfigAbs --- YAMLConfig["YAMLBackedConfigurationService"]
    PhysicsAbs --- PhysicsImpl["PhysicsConversionManagerImpl"]
    EventRepoAbs --- ZMQRepo["ZMQBasedEventRepository"]
    EventRepoAbs --- NoOpRepo["NoOpEventRepository"]
    EventRepoAbs --- MockRepo["MockEventRepository"]

    RawView["RawDataView"] -. "observes" .-> RawVM
    HistView["HistoricalView"] -. "observes" .-> HistVM
    SettingsView["SettingsDialog"] -. "observes" .-> SettingsVM
```

## Frontend Architecture

The frontend follows an **MVVM** (Model-View-ViewModel) architecture. ViewModels are pure Python classes that expose state via callbacks, keeping all business logic testable without a display server. PySide6 Views observe those callbacks and marshal updates to the Qt main thread with `QMetaObject.invokeMethod`.

See [Frontend Design](<Frontend-Design>) for the full component table.

**See also:** [Configuration Keys](<Configuration-Keys>) for the full configuration key registry.

## Results Export & Reporting

The `le_beta_vis.export` package is a headless service layer with no Qt dependencies. It is coordinated by `HistoricalExportViewModel` (frontend) but all disk I/O and rendering run on a daemon thread. The pipeline has four stages: cluster query → FITS pixel hydration → HDF5 write → optional Cluster Card ZIP.

See [Export Design](<Export-Design>) for the full component breakdown, threading model, and cancellation flow.

## Key assumptions
-   **Data Models:** `CCDCaptureModel` is the standard for raw FITS ingestion. `CCDData` is only for processed training datasets (`.h5`/`.pkl`). `Cluster` extends `ClusteredEventInfo` with ML classification scores (CNN, NRG, BDT).
-   **Hardware:** EPS + MySQL run on a server (Linux). GUI runs on a standard desktop (Mac/Win/Linux). Pipeline runs as a background daemon alongside EPS.
-   **Network:** GUI requires ZMQ IPC to EPS (Unix domain sockets). No direct GUI-to-MySQL connection. Redis is not required at runtime.
