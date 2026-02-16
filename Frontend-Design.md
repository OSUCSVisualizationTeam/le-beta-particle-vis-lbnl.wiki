# Frontend Documentation

The frontend follows an **MVVM** (Model-View-ViewModel) architecture.
ViewModels are pure Python classes that expose state via callbacks, keeping all
business logic testable without a display server. PySide6 Views observe those
callbacks and marshal updates to the Qt main thread with
`QMetaObject.invokeMethod`.

| Document | Description |
|---|---|
| [Mosaic View](<Front-Design-Mosaic-View>) | HDU thumbnail strip navigation |
| [Colormapping](<Front-Design-Colormapping>) | FITS-to-RGB rendering pipeline |
| [Pointer Tool](<Front-Design-Pointer-Tool>) | Pan & pixel inspection |
| [Magnifier Tool](<Front-Design-Magnifier-Tool>) | Raw pixel magnification overlay |
| [Zoom Controls](<Front-Design-Zoom-Controls>) | Scale in / out / reset |
| [Box Select Tool](<Front-Design-Box-Select-Tool>) | ROI rectangle drawing & cursor behaviour |
| [Vertical Range Control](<Front-Design-Vertical-Range-Control>) | Unified energy threshold slider |
| [Cluster Extraction](<Front-Design-Cluster-Extraction>) | ROI-based async cluster extraction with progress overlay |
| [ViewModel Interactions](<Front-Design-ViewModel-Interactions>) | MVVM coordination, async rendering, and placeholder code |

**See also:** [Configuration Keys](<Configuration-Keys.md>) for the full
configuration key registry.
