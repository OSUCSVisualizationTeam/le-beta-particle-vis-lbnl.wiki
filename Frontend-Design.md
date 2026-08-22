# Frontend Documentation

The frontend follows an **MVVM** (Model-View-ViewModel) architecture.
ViewModels are pure Python classes that expose state via callbacks, keeping all
business logic testable without a display server. PySide6 Views observe those
callbacks and marshal updates to the Qt main thread with
`QMetaObject.invokeMethod`.

### Application Shell

| Document | Description |
|---|---|
| [Main Window](<Front-Design-Main-Window>) | `QMainWindow` shell: tab widget, menu bar, status bar, and ViewModel construction |
| [Status Bar](<Front-Design-Status-Bar>) | App-wide severity-styled message and multi-token progress surface |
| [Settings Dialog](<Front-Design-Settings-Dialog>) | Configuration editor with pending-edit lifecycle and text filtering |
| [About Dialog](<Front-Design-About-Dialog>) | Application metadata dialog |
| [Theme Manager](<Front-Design-Theme-Manager>) | QSS stylesheet loading, directory layout, and OS light/dark detection |
| [Live Mode Screensaver](<Front-Design-LiveModeScreensaver>) | Fullscreen animated cluster display |

### Raw Data Analysis — Navigation & Visualization

| Document | Description |
|---|---|
| [Raw Data View](<Front-Design-Raw-Data-View>) | Layout map, sidebar tabs, and cross-links to every Raw Data feature |
| [Mosaic View](<Front-Design-Mosaic-View>) | HDU thumbnail strip navigation |
| [Zoom Controls](<Front-Design-Zoom-Controls>) | Scale in / out / reset |
| [Box Select Tool](<Front-Design-Box-Select-Tool>) | ROI rectangle drawing and cursor behaviour |
| [Magnifier Tool](<Front-Design-Magnifier-Tool>) | Raw pixel magnification overlay |
| [Colormapping](<Front-Design-Colormapping>) | FITS-to-RGB rendering pipeline |
| [Vertical Range Control](<Front-Design-Vertical-Range-Control>) | Unified energy threshold slider |
| [Interactive Filter Stack](<Front-Design-Interactive-Filter-Stack>) | Runtime-editable filter chain with preset save/load (.rcfilt) |
| [RawData Manipulation Toolbar](<Front-Design-RawDataManipulationToolbar>) | Tool-select and zoom buttons toolbar at the top of the view |
| [HDU Visualization HUD](<Front-Design-HDU-Visualization-HUD>) | Transparent overlay layer for ROI rectangle, magnifier chrome, and annotation overlays |
| [Raw Data Annotations](<Front-Design-Raw-Data-Annotations>) | Persistent cluster annotation overlays with classification badges (issue #69) |

### Raw Data Analysis — Extraction & Analysis

| Document | Description |
|---|---|
| [Cluster Extraction](<Front-Design-Cluster-Extraction>) | ROI-based async cluster extraction with progress overlay |
| [Clustering Progress](<Front-Design-Clustering-Progress>) | Clustering progress tracking overlay |
| [Clustered Event Widget](<Front-Design-Clustered-Event-Widget>) | Cluster result listing with selection and action placeholders |
| [ROI Energy Histogram](<Front-Design-ROI-Energy-Histogram>) | Tabbed sidebar with async ROI energy histogram and cluster analysis |
| [Export for Training](<Front-Design-Export-For-Training>) | Label selected clusters with particle type and submit to EPS in one flow |
| [LBNL Tritium Classification](<Front-Design-Tritium-Classification>) | CNN/NRG/BDT classification dialog, wired to real trained models (issue #54) |

### Historical Analysis

| Document | Description |
|---|---|
| [Event Grid & Inspector](<Front-Design-Event-Grid-Inspector>) | Historical event browser grid with detail inspector panel |
| [Historical Filter Bar](<Front-Design-Historical-Filter-Bar>) | Filter toolbar for historical events |

### Shared Components & Infrastructure

| Document | Description |
|---|---|
| [Energy Cluster Widget](<Front-Design-Energy-Cluster-Widget>) | Reusable QLabel for cluster thumbnails |
| [Interactive Histogram Widget](<Front-Design-Interactive-Histogram-Widget>) | Reusable pyqtgraph-based histogram |
| [Prefetching Thumbnail Loader](<Front-Design-Prefetching-Thumbnail-Loader>) | Async thumbnail generation with FITS HDU caching |
| [ZMQ Event Repository](<Front-Design-ZMQ-Event-Repository>) | ZMQ client for communicating with the Event Persistence Service |
| [EventHandler](<Front-Design-EventHandler>) | ZMQ push messaging infrastructure |
| [ViewModel Interactions](<Front-Design-ViewModel-Interactions>) | MVVM coordination, async rendering, and placeholder code |
| [IPC Fallback Dialog](<Front-Design-IPC-Fallback-Dialog>) | `tcp://` fallback for `ipc://` sockets when unsupported (Windows) |
| [Startup Readiness](<Front-Design-Startup-Readiness>) | Splash screen gated on real EPS/database readiness signals |

**See also:** [Configuration Manager](<Configuration-Manager>) for the YAML-backed
service architecture, and [Configuration Keys](<Configuration-Keys>) for the full
key registry.
