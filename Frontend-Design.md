# Frontend Documentation

The frontend follows an **MVVM** (Model-View-ViewModel) architecture.
ViewModels are pure Python classes that expose state via callbacks, keeping all
business logic testable without a display server. PySide6 Views observe those
callbacks and marshal updates to the Qt main thread with
`QMetaObject.invokeMethod`.

| Document | Description |
|---|---|
| [Raw Data View](<Front-Design-Raw-Data-View>) | Overview of the Raw Data Analysis tab — layout map, sidebar tabs, and cross-links to every feature |
| [Mosaic View](<Front-Design-Mosaic-View>) | HDU thumbnail strip navigation |
| [Colormapping](<Front-Design-Colormapping>) | FITS-to-RGB rendering pipeline |
| [Magnifier Tool](<Front-Design-Magnifier-Tool>) | Raw pixel magnification overlay |
| [Zoom Controls](<Front-Design-Zoom-Controls>) | Scale in / out / reset |
| [Box Select Tool](<Front-Design-Box-Select-Tool>) | ROI rectangle drawing & cursor behaviour |
| [Vertical Range Control](<Front-Design-Vertical-Range-Control>) | Unified energy threshold slider |
| [Cluster Extraction](<Front-Design-Cluster-Extraction>) | ROI-based async cluster extraction with progress overlay |
| [Clustered Event Widget](<Front-Design-Clustered-Event-Widget>) | Cluster result listing with selection and action placeholders |
| [ROI Energy Histogram](<Front-Design-ROI-Energy-Histogram>) | Tabbed sidebar with async ROI energy histogram and cluster analysis |
| [Event Grid & Inspector](<Front-Design-Event-Grid-Inspector>) | Historical event browser grid with detail inspector panel |
| [Historical Filter Bar](<Front-Design-Historical-Filter-Bar>) | Filter toolbar for historical events |
| [Clustering Progress](<Front-Design-Clustering-Progress>) | Clustering progress tracking overlay |
| [Energy Cluster Widget](<Front-Design-Energy-Cluster-Widget>) | Reusable QLabel for thumbnails |
| [Interactive Histogram Widget](<Front-Design-Interactive-Histogram-Widget>) | Reusable pyqtgraph-based histogram |
| [ZMQ Event Repository](<Front-Design-ZMQ-Event-Repository>) | ZMQ client to communicate with Event Persistence Service |
| [Settings Dialog](<Front-Design-Settings-Dialog>) | Configuration editor with pending-edit lifecycle and text filtering |
| [Interactive Filter Stack](<Front-Design-Interactive-Filter-Stack>) | Runtime-editable filter chain panel in the Raw Data View's Vis tab |
| [Live Mode Screensaver](<Front-Design-LiveModeScreensaver>) | Fullscreen animated cluster display |
| [About Dialog](<Front-Design-About-Dialog>) | Application metadata dialog |
| [EventHandler](<Front-Design-EventHandler>) | ZMQ push messaging infrastructure |
| [Prefetching Thumbnail Loader](<Front-Design-Prefetching-Thumbnail-Loader>) | Async thumbnail generation with FITS HDU caching |
| [ViewModel Interactions](<Front-Design-ViewModel-Interactions>) | MVVM coordination, async rendering, and placeholder code |

**See also:** [Configuration Manager](<Configuration-Manager>) for the YAML-backed
service architecture, and [Configuration Keys](<Configuration-Keys>) for the full
key registry.
