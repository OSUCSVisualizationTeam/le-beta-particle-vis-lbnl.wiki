# Frontend Documentation

The frontend follows an **MVVM** (Model-View-ViewModel) architecture.
ViewModels are pure Python classes that expose state via callbacks, keeping all
business logic testable without a display server. PySide6 Views observe those
callbacks and marshal updates to the Qt main thread with
`QMetaObject.invokeMethod`.

| Document | Description |
|---|---|
| [Mosaic View](Front-Design-Mosaic-View.md) | HDU thumbnail strip navigation |
| [Colormapping](Front-Design-Colormapping.md) | FITS-to-RGB rendering pipeline |
| [Pointer Tool](Front-Design-Pointer-Tool.md) | Pan & pixel inspection |
| [Magnifier Tool](Front-Design-Magnifier-Tool.md) | Raw pixel magnification overlay |
| [Zoom Controls](Front-Design-Zoom-Controls.md) | Scale in / out / reset |
| [Vertical Range Control](Front-Design-Vertical-Range-Control.md) | Unified energy threshold slider |
| [ViewModel Interactions](Front-Design-ViewModel-Interactions.md) | MVVM coordination, async rendering, and placeholder code |

**See also:** [Configuration Keys](Configuration-Keys.md) for the full
configuration key registry.
