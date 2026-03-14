# Event Grid & Detail Inspector

The Historical Analysis tab provides a two-panel layout for browsing
and inspecting classified particle events.

## Architecture

- **EventGridWidget** — `QListView` in icon mode with kinetic scrolling
  and configurable column constraints; orchestrates `_EventItemDelegate`
  but holds no business state (all event/selection state lives in
  `HistoricalViewModel`)
- **_EventItemDelegate** (`widgets/_event_item_delegate.py`) — internal
  `QStyledItemDelegate` responsible solely for painting: background,
  thumbnail, particle/confidence badges, and energy label. Extracted
  into its own module to keep paint logic separate from grid
  orchestration. Also owns the `CLUSTER_ROLE` and `THUMBNAIL_ROLE`
  constants
- **HistoricalEventInspector** — View (`QScrollArea`) displaying
  an `EnergyClusterWidget` thumbnail, rich-text detail label, and
  async histogram
- **HistoricalEventInspectorViewModel** — Pure Python VM that
  formats cluster data into HTML and manages display settings
  (threshold, keV toggle)
- **EnergyClusterWidget** — Reusable `QLabel` subclass for the
  ndarray → QPixmap conversion pipeline (see
  [energy-cluster-widget.md](<Front-Design-Energy-Cluster-Widget>))
- **HistoricalViewModel** — Pure Python ViewModel managing event
  list, selection, loading state, and configuration properties
- **HistogramRenderer** — ABC in `common/` with
  `MatplotlibHistogramRenderer` (production) and
  `MockHistogramRenderer` (testing)

## Layout

```
HistoricalView (QWidget)
├── Header bar (mode label, count, Load button)
└── QSplitter (horizontal, 60/40)
    ├── EventGridWidget (dark: #2d2d2d)
    │   └── QListView (IconMode, Adjust resize, kinetic scroll)
    │       └── _EventItemDelegate
    │           ├── Thumbnail (EnergyClusterWidget.to_pixmap)
    │           ├── Particle badge (top-left)
    │           ├── Confidence badge (top-right)
    │           └── Energy label (keV via PhysicsConversionManager)
    └── HistoricalEventInspector (light: #f0f0f0)
        ├── Top section (QHBoxLayout, spacing=16px)
        │   ├── Left: EnergyClusterWidget (256×256, fixed width)
        │   └── Right: QLabel (rich text, word wrap, stretch=1)
        │       └── VM.formatDetailHtml() output
        │       (particle, CNN/NRG/BDT, metadata in single HTML)
        ├── "Energy Distribution" header
        └── Histogram QLabel (proportional resize, min 200px)
```

## Data Flow — Event Loading

```mermaid
sequenceDiagram
    participant User
    participant View as HistoricalView
    participant VM as HistoricalViewModel
    participant Repo as EventRepository

    User->>View: Click "Load Events"
    View->>VM: loadEvents()
    VM->>VM: _setLoading(True)
    VM-->>View: loading_changed(True)
    View->>View: Disable button, show "Loading..."
    VM->>Repo: fetch_events()
    Repo-->>VM: List[Cluster]
    VM->>VM: Auto-select index 0 (if events exist)
    VM->>VM: _setLoading(False)
    VM-->>View: loading_changed(False)
    VM-->>View: events_changed()
    View->>View: _updateEvents() → grid.setEvents()
    VM-->>View: selected_event_changed()
    View->>View: _updateSelection() → inspector.setEvent()
```

## Data Flow — Event Selection & Detail Rendering

```mermaid
sequenceDiagram
    participant User
    participant Grid as EventGridWidget
    participant View as HistoricalView
    participant VM as HistoricalViewModel
    participant Inspector as HistoricalEventInspector
    participant IVM as InspectorViewModel
    participant ECW as EnergyClusterWidget
    participant Thread as Background Thread

    User->>Grid: Click grid item
    Grid-->>View: eventSelected(index)
    View->>VM: selectEvent(index)
    VM-->>View: selected_event_changed()
    View->>Grid: setSelectedIndex(index)
    View->>Inspector: setEvent(cluster)
    Inspector->>IVM: setEvent(cluster)
    Inspector->>ECW: setCluster(data, colormap)
    Inspector->>IVM: formatDetailHtml(cluster)
    IVM-->>Inspector: HTML string
    Inspector->>Inspector: _detailLabel.setText(html)
    Inspector->>Inspector: _requestHistogram(cluster)
    Inspector->>Thread: Enqueue (data, generation, w, h)
    Thread->>IVM: renderer.render_energy_histogram()
    IVM-->>Thread: PNG bytes
    Thread->>Inspector: invokeMethod(_applyHistogram, generation)
    Inspector->>Inspector: Load PNG → setPixmap()
```

## Async Histogram Rendering

The histogram uses a `HistogramRenderer` service rendered on a
**daemon background thread** to prevent blocking rapid selection
changes.

1. `setEvent()` increments a generation counter and enqueues the
   cluster data
2. Background thread dequeues, calls
   `renderer.render_energy_histogram()` to produce PNG bytes
3. Result is stored in `_pending_histogram_bytes` and marshalled
   back via `QMetaObject.invokeMethod` with `Qt.QueuedConnection`
   and only an `int` generation counter (avoids Q_ARG metatype bug)
4. `_applyHistogram` compares the generation — stale results are
   discarded

The histogram resizes both width and height proportionally:
`_histogramHeight()` computes 40% of the widget height with a
minimum of 200px.

## Kinetic Scrolling

The event grid uses `QScroller` with `LeftMouseButtonGesture` for
touch-friendly kinetic scrolling, matching the MosaicView pattern.
Overshoot is disabled on both axes.

## Particle Type Badges

The `ParticleType` enum defines known particle types with Unicode
symbols for direct use in QLabel and QPainter text:

| Type | Symbol | Badge Color |
|------|--------|-------------|
| Tritium | ³H | Green `#2ecc71` |
| Muon | μ | Blue `#3498db` |
| Compton Electron | e⁻ | Orange `#e67e22` |
| Gamma | γ | Purple `#9b59b6` |
| Alpha | α | Red `#e74c3c` |
| Unclassified | ? | Gray `#95a5a6` |

`classify_particle()` derives the type from ML confidence scores.
Currently only tritium models exist (CNN, NRG, BDT); when multi-class
models are added, only this function needs updating. The classification
threshold is configurable via `gui:historical:classification_threshold`.

## Configuration Keys

| Key | Type | Default | Purpose |
|-----|------|---------|---------|
| `gui:historical:grid_item_width` | Int | 140 | Grid cell width |
| `gui:historical:grid_item_height` | Int | 160 | Grid cell height |
| `gui:historical:classification_threshold` | Float | 0.75 | Min confidence for positive classification |
| `gui:historical:grid_default_columns` | Int | 2 | Default visible columns in grid |
| `gui:historical:grid_max_columns` | Int | 3 | Maximum visible columns in grid |
| `gui:inspector:histogram_bins` | Int | 50 | Histogram bin count |
| `gui:raw_analysis:display_energy_in_kev` | Bool | true | Energy in keV vs ADU |
