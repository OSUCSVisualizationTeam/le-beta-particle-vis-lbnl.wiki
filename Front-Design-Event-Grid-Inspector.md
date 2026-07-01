# Event Grid & Detail Inspector

The Historical Analysis tab provides a two-panel layout for browsing
and inspecting classified particle events.

## Architecture

- **EventGridWidget** — Sectioned grid with per-section `QListView`
  widgets inside a `QScrollArea`, kinetic scrolling, configurable
  column constraints, and sticky section headers.  Groups clusters
  by observation date and FITS filename.  Orchestrates its
  collaborators (`_EventItemDelegate`, `_EventGridSectionController`,
  `_StickyHeaderOverlay`, `_VisibleRangeTracker`,
  `_SlidingWindowPager`) but holds no business state (all
  event/selection state lives in `HistoricalViewModel`)
- **_EventGridSectionRow** (`widgets/event_grid/_EventGridSectionRow.py`) —
  the `_SectionRow` dataclass (header widget + list view + model for
  one resident section). Lives in its own module so the Qt-holding
  collaborators below can type-hint it without importing from
  `EventGridWidget.py`
- **_EventGridSectionController** (`widgets/event_grid/_EventGridSectionController.py`) —
  builds, tears down, and sizes per-section widgets, and translates
  their raw Qt signals (header nav buttons, list view clicks) into
  flat-index callbacks. Holds a live reference to `EventGridWidget`'s
  `_sections` list, same ownership pattern as `_SlidingWindowPager`
- **_EventGridSectionGrouping** (`widgets/event_grid/_EventGridSectionGrouping.py`) — Pure Python
  module containing `group_clusters()` and `flat_index_to_section()`.
  No Qt dependency so it can be unit-tested without `QApplication`
- **_EventItemDelegate** (`widgets/event_grid/_EventItemDelegate.py`) — internal
  `QStyledItemDelegate` responsible solely for painting: background,
  thumbnail, particle/confidence badges, and energy label. Extracted
  into its own module to keep paint logic separate from grid
  orchestration. Also owns the `CLUSTER_ROLE` and `THUMBNAIL_ROLE`
  constants
- **_StickyHeaderOverlay** (`widgets/event_grid/_StickyHeaderOverlay.py`) —
  owns the floating section header and its positioning math (active
  section detection, navigation-signal rewiring). Composed into
  `EventGridWidget` with a live reference to its `_sections` list
- **_VisibleRangeTracker** (`widgets/event_grid/_VisibleRangeTracker.py`) —
  owns the leading/trailing debounce timers and the scroll-offset →
  flat-index mapping that drives `visibleRangeChanged`. Composed into
  `EventGridWidget` the same way
- **_SlidingWindowPager** (`widgets/event_grid/_SlidingWindowPager.py`) —
  applies the append/prepend/evict diffs to the resident section
  window (see [Paged Retrieval & Sliding Window](#paged-retrieval--sliding-window)).
  Section construction/removal is delegated to `_EventGridSectionController`
  via injected callables, since that logic also builds the per-row
  Qt widgets the pager has no reason to know how to construct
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
  list, selection, loading state, configuration properties, and a
  bounded bidirectional sliding window of paged clusters (see
  [Paged Retrieval & Sliding Window](#paged-retrieval--sliding-window))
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
    Thread->>Repo: fetch_clusters(filter, limit, offset=0)
    Repo-->>Thread: List[Cluster] (first page only)
    Thread->>VM: _events = first page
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

## Paged Retrieval & Sliding Window

`loadEvents()` fetches only the first page of clusters
(`EventRepository.fetch_clusters(filter, limit, offset=0)`, bounded
by `eps:retrieval_limit_default`). Further pages are fetched on
demand as the user scrolls — there is no "Load More" button; the
grid's existing `visibleRangeChanged` scroll signal drives both
thumbnail prefetch and page fetching.

Every "flat index" used across `HistoricalViewModel`,
`EventGridWidget`, and `ThumbnailLoaderService` is a **stable global
cluster index** — its position in the backend's full ordering, not a
position in whatever page happens to be resident. This is what lets
old pages be evicted without renumbering anything that survives.

`HistoricalViewModel` holds a bounded deque of pages (hardcoded cap:
3 pages — current plus one buffer page on each side). When a forward
or backward fetch grows the window past the cap, the page on the
opposite edge is evicted. If the user scrolls back into an evicted
range, it is treated as a cache miss and re-fetched from EPS — there
is no permanent loss, only an extra round-trip.

`EventGridWidget`'s sections (grouped by date/FITS filename) are
**independent** of EPS page boundaries — a section can straddle a
page edge. Eviction therefore supports partially trimming a section
(advancing its `start_index`/shrinking its `count`) rather than only
removing whole sections; this arithmetic lives in
`_EventGridSectionGrouping.py` (`merge_or_append_sections`,
`merge_or_prepend_sections`, `evict_front_sections`,
`evict_back_sections`) so it is unit-tested without `QApplication`.

Prepending content above the viewport and evicting from the front
both adjust `QScrollArea`'s vertical scrollbar synchronously (by the
exact pixel height added/removed) so the user's visual scroll
position never jumps. Evicting from the back needs no compensation —
it only ever happens once the user has scrolled toward the front, so
the evicted range is already below the viewport.

The grid's event count label reads "N loaded" rather than a total
match count, since the resident window is a subset of the filtered
result set and EPS's paged-retrieval response carries no total-count
field.

```mermaid
sequenceDiagram
    participant User
    participant Grid as EventGridWidget
    participant View as HistoricalView
    participant VM as HistoricalViewModel
    participant Repo as EventRepository

    User->>Grid: Scroll near window's tail
    Grid-->>View: visibleRangeChanged(first, last)
    View->>VM: request_next_page_if_needed(first, last)
    VM->>Repo: fetch_clusters(filter, limit, offset=window_end)
    Repo-->>VM: List[Cluster] (next page)
    VM->>VM: append page; evict front page if window > 3 pages
    VM-->>View: events_appended(chunk)
    View->>Grid: appendEvents(chunk)
    opt window exceeded cap
        VM-->>View: events_evicted(offset, count)
        View->>Grid: evictFront(offset, count)
        Grid->>Grid: scrollbar -= removed_height
    end
```

## Section Header Widget

`EventGridSectionHeaderWidget` (`widgets/event_grid/_EventGridSectionHeaderWidget.py`)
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
| `eps:retrieval_limit_default` | Int | 500 | Page size for the grid's paged cluster fetch (see EPS config docs) |

The sliding window's page cap (3 pages resident) and the forward/
backward fetch-trigger distance (`gui:historical:scroll_prefetch_buffer`,
already used for thumbnail look-ahead) are not separate config keys —
see [Paged Retrieval & Sliding Window](#paged-retrieval--sliding-window).
