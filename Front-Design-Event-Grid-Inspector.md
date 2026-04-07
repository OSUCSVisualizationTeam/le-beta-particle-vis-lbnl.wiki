# Event Grid & Detail Inspector

The Historical Analysis tab provides a two-panel layout for browsing
and inspecting classified particle events.

## Architecture

- **EventGridWidget** — Sectioned grid with per-section `QListView`
  widgets inside a `QScrollArea`, kinetic scrolling, configurable
  column constraints, and sticky section headers.  Groups clusters
  by observation date and FITS filename.  Orchestrates
  `_EventItemDelegate` but holds no business state (all
  event/selection state lives in `HistoricalViewModel`)
- **_EventGridSectionGrouping** (`widgets/_EventGridSectionGrouping.py`) — Pure Python
  module containing `group_clusters()` and `flat_index_to_section()`.
  No Qt dependency so it can be unit-tested without `QApplication`
- **_EventItemDelegate** (`widgets/_EventItemDelegate.py`) — internal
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
    │   ├── QScrollArea (kinetic scroll, vbar zero-width)
    │   │   └── QWidget (content)
    │   │       └── QVBoxLayout (spacing=0)
    │   │            ├── EventGridSectionHeaderWidget [▲ | date + filename (wrap) | ▼]
    │   │            ├── QListView (section 0, IconMode, fixed height)
    │   │            │   └── _EventItemDelegate
    │   │            │       ├── Thumbnail
    │   │            │       ├── Particle badge (top-left)
    │   │            │       ├── Confidence badge (top-right)
    │   │            │       └── Energy label (keV via PhysicsConversionManager)
    │   │            ├── EventGridSectionHeaderWidget [section header]
    │   │            ├── QListView (section 1, ...)
    │   │            └── ...
    │   └── EventGridSectionHeaderWidget (_stickyOverlay, floating, z-above scroll area)
    └── HistoricalEventInspector (light: #f0f0f0)
        ├── Top section (QHBoxLayout, spacing=16px)
        │   ├── Left: EnergyClusterWidget (256×256, fixed width)
        │   └── Right: QLabel (rich text, word wrap, stretch=1)
        │       └── VM.formatDetailHtml() output
        │       (particle, CNN/NRG/BDT, metadata in single HTML)
        ├── "Energy Distribution" header
        └── Histogram QLabel (proportional resize, min 200px)
```

## Data Flow — Event Loading (Async)

Event loading runs on a background thread to avoid blocking the UI.
The `ProgressOverlay` covers the view during the fetch.

```mermaid
sequenceDiagram
    participant User
    participant View as HistoricalView
    participant Overlay as ProgressOverlay
    participant VM as HistoricalViewModel
    participant Thread as Background Thread
    participant Repo as EventRepository

    User->>View: Click "Apply"
    View->>VM: loadEvents()
    VM->>VM: _setLoading(True) [main thread]
    VM-->>View: loading_changed(True)
    View->>Overlay: showOverlay() [spinner]
    View->>View: Disable Apply button
    VM->>Thread: spawn _fetch_events_worker
    Thread->>Repo: fetch_events() / query_clusters()
    Repo-->>Thread: List[Cluster]
    Thread->>VM: _events = result
    Thread->>VM: _setLoading(False)
    VM-->>View: loading_changed(False) [via Qt.AutoConnection]
    View->>Overlay: hideOverlay()
    VM-->>View: events_changed()
    View->>View: _updateEvents() → grid.setEvents()
    VM-->>View: selected_event_changed()
    View->>View: _updateSelection() → inspector.setEvent()
```

On error, the background thread fires `load_error` callback and the
View displays a `QMessageBox.warning`. Loading state is always cleared.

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

## Section Grouping

When a query spans multiple dates or FITS files, the event grid groups
thumbnails into sections.  Each section has a header showing the
observation date (truncated to day) and the source FITS filename.

- **Grouping logic** lives in `_EventGridSectionGrouping.py` (pure Python,
  no Qt).  `group_clusters()` uses `itertools.groupby` to collapse
  consecutive clusters with the same `(date[:10], basename(fitsFilename))`
  key.
- **Index mapping** — `flat_index_to_section()` translates flat event
  indices (used by the ViewModel) into `(section_index, local_index)`
  pairs for the per-section models.
- **Sticky headers** — A single `EventGridSectionHeaderWidget` overlay pins
  the active section header to the top of the scroll area.  When the
  next section header approaches, the overlay is pushed upward (no
  stacking).  If all sections fit on screen, no pinning occurs.

```mermaid
sequenceDiagram
    participant VM as HistoricalViewModel
    participant View as HistoricalView
    participant Grid as EventGridWidget
    participant Group as _section_grouping

    VM-->>View: events_changed()
    View->>Grid: setEvents(List[Cluster])
    Grid->>Group: group_clusters(clusters)
    Group-->>Grid: List[SectionInfo]
    Grid->>Grid: Create per-section EventGridSectionHeaderWidget + QListView
    Grid->>Grid: _updateStickyOverlay()
```

## Section Header Widget

`EventGridSectionHeaderWidget` (`widgets/_EventGridSectionHeaderWidget.py`)
is a three-column composite `QWidget` with `QHBoxLayout`:

```
┌──────┬──────────────────────────┬──────┐
│  ▲   │   Date (locale format)   │  ▼   │
│ prev │   Filename (wrap 2 lines)│ next │
└──────┴──────────────────────────┴──────┘
```

- **Previous button** (▲) — `QToolButton`, fixed 28×28px. Scrolls to
  the previous section. Disabled when at the first section.
- **Center area** — `QVBoxLayout` with two `QLabel` children:
  - **Date label** — Bold 12px, locale-formatted via
    `QLocale().toString(QDate, ShortFormat)`. Falls back to raw string.
  - **File label** — 10px dimmer text, word-wrapped with a max height
    of two lines. No elision.
- **Next button** (▼) — `QToolButton`, fixed 28×28px. Scrolls to
  the next section. Disabled when at the last section.

**Signals:**
- `navigatePrevious` — emitted when ▲ is clicked
- `navigateNext` — emitted when ▼ is clicked
- `navigateToSelf` — emitted when center text area is clicked

**Public API:**
- `setNavigationState(has_previous, has_next)` — enables/disables
  the nav buttons based on section position

All labels and the widget itself set `minimumWidth(0)` to prevent
the header from stretching the parent `QVBoxLayout` beyond the
configured column constraints. The sticky overlay and each inline
section header are both `EventGridSectionHeaderWidget` instances.
The header height is auto-detected from the widget's `sizeHint()`
after the first layout pass (`_afterLayout`).

```mermaid
sequenceDiagram
    participant User
    participant Header as EventGridSectionHeaderWidget
    participant Grid as EventGridWidget
    participant Scroll as QScrollArea

    User->>Header: Click ▼ (next)
    Header-->>Grid: navigateNext signal
    Grid->>Grid: _scrollToSection(current + 1)
    Grid->>Scroll: verticalScrollBar().setValue(header_y)
    Scroll->>Grid: valueChanged → _updateStickyOverlay
    Grid->>Grid: _positionOverlay → _reconnectOverlaySignals
```

## Kinetic Scrolling

The event grid uses `QScroller` with `LeftMouseButtonGesture` for
touch-friendly kinetic scrolling on the outer `QScrollArea` viewport.
Per-section `QListView` widgets have their own scrollbars hidden; all
vertical scrolling is handled by the outer scroll area.
Overshoot is disabled on both axes.

The scroll area's vertical scrollbar policy is `ScrollBarAlwaysOn`
with zero width (`setFixedWidth(0)`).  This is required because
`QScrollArea` (unlike `QAbstractItemView`) does not override
`QScrollPrepareEvent` to report content size when the scrollbar
policy is `AlwaysOff`, which would prevent `QScroller` from
determining a scrollable range.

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
| `gui:historical:grid_section_header_height` | Int | 48 | Section header height hint (px, actual height auto-detected from widget layout) |
| `gui:inspector:histogram_bins` | Int | 50 | Histogram bin count |
| `gui:raw_analysis:display_energy_in_kev` | Bool | true | Energy in keV vs ADU |
