# Live Mode Screensaver

_Owner: Juan Guerrero | Date: 2026-05-19 | Issues: #34, #182, #184, #183_

## Overview

The Live Mode Screensaver is a fullscreen display that shows incoming
classified beta-particle clusters as an animated grid alongside a detail
panel for the featured cluster. It serves as a kiosk/presentation mode
for LBNL demonstrations.

The left panel includes a sensor location minimap that shows where on the
CCD the featured cluster landed. Scientists can pause the animation, pin
a cluster of interest, navigate to the Historical inspector, or export the
current frame — all without leaving Live Mode.

The feature follows the MVVM pattern: a pure-Python `LiveModeViewModel`
manages state and subscribes to the `EventHandler` pub/sub system, while
`LiveModeView` (a `QDialog`) renders the UI.

## Architecture

### Module structure

```
src/le_beta_vis/frontend/livemode/
  __init__.py
  LiveModeViewModel.py            # Pure Python ViewModel (no Qt)
  LiveModeView.py                 # Fullscreen QDialog (shell)
  IncomingDataQueue.py            # Thread-safe bounded queue with partition pointer
  FreshClusterProvider.py         # Live event → Cluster adapter (EventHandler subscription)
  FallbackClusterProvider.py      # EPS database → Cluster adapter (EventRepository)
  widgets/
    __init__.py
    FeaturedClusterWidget.py               # Left panel: top-row controls, image, stats, histogram, minimap
    DetectedClusterCollectionWidget.py     # Right panel: animated snake-path grid
    ClusterLocationMapWidget.py            # Sensor location minimap (HDU frame + bbox overlay)
    _LiveModeControlStrip.py               # Exit / Pause / Save Frame button strip
    _PinningMiniToolbar.py                 # Pin / Details mini toolbar
    _ScaleGradientWidget.py                # Vertical colormap gradient bar (package-internal)
    _ThumbnailCell.py                      # Single grid cell with badge compositing
    _utils.py                              # livemode_icon_size() shared helper

src/le_beta_vis/common/
  ClusterProvider.py              # ClusterProvider ABC + NoOpClusterProvider
```

### Dependencies

- `ClusterProvider` (ABC, `src/le_beta_vis/common/ClusterProvider.py`)
- `FreshClusterProvider` (live event adapter, owns EventHandler subscription)
- `FallbackClusterProvider` (EPS database adapter, wraps EventRepository)
- `IncomingDataQueue` (unified bounded queue)
- `FeaturedClusterWidget` (left panel widget, owns featured rendering)
- `DetectedClusterCollectionWidget` (right panel widget, owns grid animation)
- `ClusterLocationMapWidget` (sensor location minimap, shows HDU frame + cluster bbox)
- `_LiveModeControlStrip` (Exit, Pause/Play, Save Frame buttons)
- `_PinningMiniToolbar` (pin/details mini toolbar, two-state)
- `ClusterDetailWidget` (shared with Historical Inspector, used by FeaturedClusterWidget)
- `EnergyClusterWidget` (featured cluster rendering, used by FeaturedClusterWidget)
- `InteractiveHistogramWidget` (energy histogram, used by FeaturedClusterWidget)
- `EventHandler` + `EventEnvelope` (pub/sub system)
- `EventRepository` (fallback data source)
- `ThumbnailLoaderService` (async FITS pixel data + HDU frame extraction)
- `HistoricalExportViewModel` (Save Frame delegate, accessed via `MainWindow.historicalView`)
- `ClusterQueryFilter` (builds the `fits_id` filter for Save Frame export)

## Data Flow

### Pipeline overview

The cluster display pipeline uses a single `IncomingDataQueue` fed by
two `ClusterProvider` implementations. Fresh clusters (from live events)
take priority; fallback clusters (from the EPS database) backfill empty
slots to keep the grid full at all times.

```mermaid
sequenceDiagram
    participant EPS as EPS / push_clusters.py
    participant ZMQ as ZMQEventHandlerSource
    participant EH as EventHandler
    participant FP as FreshClusterProvider
    participant FB as FallbackClusterProvider
    participant Q as IncomingDataQueue
    participant VM as LiveModeViewModel
    participant TLS as ThumbnailLoaderService
    participant View as LiveModeView
    participant Grid as DetectedClusterCollectionWidget

    Note over VM: activate()
    VM->>FP: activate() (subscribe to EventHandler)
    VM->>FB: fetch(capacity) via daemon thread
    FB->>Q: append_fallback(clusters)
    Q-->>VM: grid_changed callback
    VM-->>View: grid_changed → populate grid

    EPS->>ZMQ: cluster.classified (ZMQ PUB)
    ZMQ->>EH: EventEnvelope
    EH->>FP: callback (bg thread)
    FP->>FP: _cluster_from_payload → Cluster(data=None)
    FP->>FP: buffer in internal deque

    loop Every advance_interval_ms
        View->>VM: advance() → count (0 or 1)
        VM->>Q: dequeue_front() → featured cluster
        VM-->>View: featured_changed callback
        View->>View: renderFeaturedPanel(cluster)
        VM->>FP: fetch(capacity) → fresh clusters
        VM->>Q: insert_fresh(fresh)
        VM->>TLS: request_cluster_data(cluster) for data=None clusters
        TLS-->>VM: _on_cluster_data_loaded (bg thread)
        VM-->>View: grid_changed callback
        VM->>FB: _schedule_refill(slots_needed) via daemon
        FB->>Q: append_fallback(clusters)
        View->>Grid: animateAdvance(grid, count=1)
    end
```

### IncomingDataQueue

A thread-safe bounded queue with a partition pointer separating fresh
clusters from fallback clusters:

```
[fresh_0, ..., fresh_n-1 | pointer | fallback_0, ..., fallback_m-1, None, ...]
 ←── fresh section ──→              ←── fallback section ──→         ←─ empty ─→
```

- **Capacity** = `rows × cols` (fixed at construction)
- Slots `0..pointer-1` = fresh clusters (from live events)
- Slots `pointer..` = fallback clusters (from EPS) or `None` (empty)
- `dequeue_front()` removes slot[0] for the featured panel, shifts left
- `insert_fresh()` inserts at the pointer, pushes fallback right
- `append_fallback()` fills `None` slots from pointer onward (cross-thread safe)

### FreshClusterProvider

Owns the EventHandler subscription for `cluster.classified` events.
The callback creates `Cluster` objects with `data=None` (metadata only:
sigma, energy, classification, fits_id, cluster_id). Real pixel data is
loaded asynchronously by the ViewModel via `ThumbnailLoaderService`.

Internal buffer: `collections.deque(maxlen=2000)` fed by the EventHandler
worker thread. `fetch(count)` drains the buffer FIFO on the main thread.

### FallbackClusterProvider

Wraps `EventRepository.query_recent_clusters_sync()`, which returns
clusters newest-first via server-side `ORDER BY date DESC` with
`LIMIT/OFFSET` paging. The provider walks a cursor across successive
`fetch(count)` calls so repeated pulls do not return the same rows,
and wraps the cursor to `0` once the backend is exhausted. The sync
variant is used because the provider is only called from daemon
threads — bouncing through an async callback would serve no purpose.

### Async pixel-data loading

Fresh clusters arrive with `data=None`. Since the payload carries
`fits_id` and `cluster_id`, the ViewModel uses
`ThumbnailLoaderService.request_cluster_data()` to extract real pixel
data from the originating FITS HDU asynchronously. The callback sets
`cluster.data` (GIL-atomic) and fires `grid_changed` so cells re-render
with real pixel content.

Fallback clusters from the EPS already have `data` populated — no
async loading needed.

## Snake-Path Grid

Thumbnails are arranged in a snake path:

```
Row 0: L -> R   (0,0), (0,1), ..., (0, cols-1)
Row 1: R -> L   (1, cols-1), (1, cols-2), ..., (1, 0)
Row 2: L -> R   ...
```

On each advance tick, the ViewModel dequeues exactly one cluster from
the front of the queue for the featured panel. All available fresh
clusters are then inserted into the queue, displacing fallback data
at the tail. This produces a steady one-per-tick featured rotation
regardless of event throughput.

### Dynamic Cell Sizing

Cell size is computed from the grid widget's available space:

```
cell_w = (available_width - (cols - 1) * spacing) // cols
cell_h = (available_height - (rows - 1) * spacing) // rows
cell_size = min(cell_w, cell_h)   # always square
```

### Cross-Cluster Spatial Scale (`target_side`)

Unlike the Historical event grid — where each thumbnail auto-fills
its cell — the Live Mode grid preserves **relative spatial scale
across clusters within the same repaint**. A 5×5 cluster sitting
next to a 40×40 cluster must read as visibly smaller, not be
inflated to look the same size.

`populate()` implements this by:

1. Computing `target_side = max(bbox.h, bbox.w) for cluster in grid`
   via `_computeCommonBboxSide(grid)`.
2. Passing that value through to
   `EnergyClusterWidget.to_pixmap(..., target_side=target_side)`,
   which forwards to `generate_cluster_thumbnail(..., pad_to_square=True,
   target_side=target_side)`.
3. The thumbnail generator zero-pads each cluster's energy buffer up
   to a `target_side × target_side` canvas (cluster centred), then
   the colormap renders the padded pixels at its zero-value shade.
4. That square canvas is then scaled to `cell_size × cell_size` for
   display.

Consequence: when one cluster has a large bbox (e.g. a long streak
artefact), every smaller cluster in the same repaint occupies only
`max(data.shape) / target_side` of its cell's linear extent. The
remaining area is **not** padding around the pixmap — the pixmap
fills the cell — it is the colormap's zero shade rendered onto the
zero-padded surround. Badges (see *Cluster thumbnail badges* below)
anchor to the cell rectangle, not to the cluster signal's
sub-rect, so on small clusters the corner/bottom badges will sit on
this zero-shade surround rather than over the cluster pixels. This
is the accepted trade-off for preserving relative spatial scale.

`_computeCommonBboxSide` returns `None` when the grid has no
cluster data (idle/cold start), in which case `_pad_to_square`
falls back to each cluster's own `max(h, w)` and clusters fill
their cells individually — there is no "reference" cluster yet.

### Vertical Centering

The grid is vertically centered within the right panel. A top offset
is computed as `max(0, (height - used_height) // 2)` and applied to
all snake-path positions.

### Empty Cell Rendering

Empty cells render the colormap's zero value (dark purple for Inferno)
instead of uninitialized pixels. A single zero-value pixmap is
pre-computed per `populate()` call via `EnergyClusterWidget.to_pixmap()`
on a `np.zeros((1,1))` array and shared across all empty cells.

### Animation

Each `_ThumbnailCell` (a `QLabel`) is animated with
`QPropertyAnimation` on its `pos` property. All animations are
grouped in a `QParallelAnimationGroup` with `QEasingCurve.InOutQuad`.
The advance always shifts by exactly 1 position.
See ADR-0004 for the decision rationale.

### Cluster thumbnail badges

`_ThumbnailCell` (now in its own module
`widgets/_ThumbnailCell.py`) composites up to three rounded
badges over the rendered cluster pixmap:

- **Top-left** — particle symbol (`ParticleType.symbol`,
  e.g. `³H`, `μ`, `e⁻`, `γ`, `α`, `?`).
- **Top-right** — confidence as `XX%`. Background follows the
  same threshold palette as the historical grid (`>= 0.75` green,
  `>= 0.5` orange, else gray).
- **Bottom-center** — energy in keV (always shown).

Gating rules:

| Condition | Particle badge | Confidence badge | keV badge |
|-----------|---------------|------------------|-----------|
| Empty cell (no `cluster.data`) | hidden | hidden | hidden |
| `cell_size < gui:livemode:badges:min_cell_size_px` | hidden | hidden | hidden |
| `gui:livemode:badges:classifiers_enabled = false` | hidden | hidden | shown |
| `classify_particle(...)` confidence `<= 0` | hidden | hidden | shown |
| Otherwise | shown | shown | shown |

Compositing happens on a separate transparent `QPixmap`, then a
second `QPainter` pass draws the overlay on top of the cluster
pixmap. The cluster scaling path in
`EnergyClusterWidget.to_pixmap(...)` — including the shared
`target_side` bbox-share that preserves relative spatial scale
(see *Cross-Cluster Spatial Scale* above) — is untouched. Badges
are anchored to the **cell rectangle**, not to the cluster signal's
sub-rect inside the padded canvas. When the current repaint
contains a single dominant-bbox cluster, smaller clusters' badges
will visually sit on the colormap zero-shade surround rather than
over the cluster pixels — this is the accepted trade-off for the
cross-cluster scale invariant.

Each badge has a 1 px dark border (`LiveModeBadgeColors.BORDER`).
Badge foreground text is chosen at draw time by
`_pickBadgeFg(bg)`, which computes the WCAG 2.1 relative
luminance of the background and returns whichever of black
(`TEXT_DARK`) or white (`TEXT_LIGHT`) yields the higher contrast
ratio. The `tests/test_thumbnail_cell_badge_logic.py` suite
asserts every palette entry clears AA (≥ 4.5 : 1).

```mermaid
sequenceDiagram
    autonumber
    participant V as DetectedClusterCollectionWidget
    participant VM as LiveModeViewModel
    participant C as _ThumbnailCell
    participant ECW as EnergyClusterWidget

    V->>VM: badges_classifiers_enabled
    V->>VM: badges_min_cell_size_px
    V->>VM: physics
    loop for each cell
        V->>C: setClusterPixmap(cluster, …, physics, flags)
        C->>ECW: to_pixmap(data, colormap, cell_size, target_side)
        ECW-->>C: cluster_pm
        alt cell_size >= min and physics not None
            C->>C: _addBadges(cluster_pm, cluster, physics, enabled)
            C-->>C: composited_pm
        end
        C->>C: setPixmap(...)
    end
```

## Sensor Location Minimap

`ClusterLocationMapWidget` (in `widgets/ClusterLocationMapWidget.py`) renders
the parent HDU full frame as a log-scaled grayscale image and draws a colored
bounding-box rectangle at the cluster's location, giving scientists an
immediate visual cue for where on the CCD sensor the featured event landed.

### HDU frame loading

`LiveModeViewModel.load_hdu_for_cluster(cluster)` drives async loading:

- Maintains a single-entry cache `_hdu_cache: (filename, hdu_id, frame)`.
  A cache hit fires all registered callbacks immediately on the calling
  thread. A miss delegates to `ThumbnailLoaderService.request_hdu_frame()`
  which extracts the full HDU array in a background thread.
- `FeaturedClusterWidget` registers `_hduFrameReady.emit` — a class-level
  `Signal(object, object)` — as the callback. Because `Signal.emit()` always
  queues correctly across thread boundaries, no explicit
  `QMetaObject.invokeMethod` is needed.

```mermaid
sequenceDiagram
    participant FCW as FeaturedClusterWidget
    participant VM as LiveModeViewModel
    participant TLS as ThumbnailLoaderService
    participant Map as ClusterLocationMapWidget

    FCW->>VM: load_hdu_for_cluster(cluster)
    alt cache hit (same filename + hdu_id)
        VM-->>FCW: _hduFrameReady.emit(frame, bbox)
    else cache miss
        VM->>TLS: request_hdu_frame(filename, hdu_id, cb)
        TLS-->>VM: cb(frame) [bg thread]
        VM-->>FCW: _hduFrameReady.emit(frame, bbox)
    end
    FCW->>Map: set_hdu_frame(frame, bbox)
```

### Coordinate mapping

CCD row indices are inverted relative to screen y-coordinates:
`bbox.bottom` (lower row index) maps to screen-top; `bbox.top` (higher
row index) maps to screen-bottom. `ClusterLocationMapWidget._draw_bbox`
applies this inversion when converting HDU pixel coordinates to widget
coordinates. Border color is `ClusterLocationMapColors.BORDER`.

## Left Panel (`FeaturedClusterWidget`)

Width is fixed at `max(300, screen_width × left_panel_width_pct)`.
Implemented in `widgets/FeaturedClusterWidget.py`.

The stylesheet uses a `#FeaturedClusterWidget` ID selector (not a bare
`background-color`) so the dark panel color does not cascade to child
widgets such as the control strip buttons.

From top to bottom:

1. **Top row** (`QHBoxLayout`) — three widgets side by side:
   - `_PinningMiniToolbar` (left) — pin / details mini toolbar
   - Title label "Live mode" (center, `stretch=1`) — white, bold
   - `_LiveModeControlStrip` (right) — Exit / Pause / Save Frame buttons
2. Featured cluster image (`EnergyClusterWidget`) + colormap gradient bar
   (`_ScaleGradientWidget`, 60 px wide) side by side
3. Cluster stats (`ClusterDetailWidget` with `show_filename=False`,
   `stretch=0`)
4. Energy histogram (`InteractiveHistogramWidget`) — dark theme, `stretch=1`,
   minimum height `gui:livemode:histogram_min_height_pct × screen_height`
5. "Sensor Location" label
6. `ClusterLocationMapWidget` — sensor location minimap, minimum height 120 px

## Interactive Controls

### Control Strip (`_LiveModeControlStrip`)

Permanently visible in the left panel top row (right side). Three
icon-only `QToolButton`s using Google Material Symbols SVGs:

| Button | Icon | Action |
|--------|------|--------|
| Exit | `cancel.svg` | Calls `window().reject()` — closes Live Mode |
| Pause / Play | `pause_circle.svg` / `play_circle.svg` | Toggles `vm.toggle_paused()` |
| Save Frame | `save.svg` | Opens `QFileDialog` with suggested name `mlccd_livemode_YYMMDD-HHMMSS.h5`, then calls `vm.request_save_frame(cluster, path)` and closes Live Mode |

Icon size is `max(24, screen_height × gui:livemode:controls:icon_size_pct / 100)` px,
shared with `_PinningMiniToolbar` via `livemode_icon_size(vm)` in `widgets/_utils.py`.

### Pinning Mini Toolbar (`_PinningMiniToolbar`)

Permanently visible in the left panel top row (left side). Two visual
states driven by `vm.pinned_cluster`:

| State | Visible buttons | Action |
|-------|----------------|--------|
| Not pinned | Pin icon (`keep.svg`, default color) | Click → `vm.pin_cluster(current_cluster)` |
| Pinned | Details (`info.svg`) + Active pin (`keep.svg`, accent color) | Details → navigate to Historical; Active pin → `vm.unpin()` |

### Pause / Pin state machine (`LiveModeViewModel`)

| Method | Effect |
|--------|--------|
| `toggle_paused()` | Flips `_paused`; if *unpausing* also clears pin and fires pinned callback |
| `pin_cluster(cluster)` | Sets `_pinned_cluster`; notifies callbacks |
| `unpin()` | Clears `_pinned_cluster`; notifies callbacks |
| `request_open_in_historical(cluster)` | Sets `pending_cluster_for_historical`, clears pin |
| `request_save_frame(cluster, path)` | Sets `pending_save_cluster` + `pending_save_path` |

When paused: `advance()` returns 0, the advance `QTimer` is stopped, and
`DetectedClusterCollectionWidget.pause_animation()` suspends the in-flight
`QParallelAnimationGroup`. Unpausing clears any active pin so featured
rotation resumes on a clean slate.

### Cell click → pin

`_ThumbnailCell.mousePressEvent` calls `event.accept()` (stops bubbling
to `LiveModeView`) then invokes `_on_click(cluster)`.
`DetectedClusterCollectionWidget.set_cell_click_handler` wires these
callbacks at construction time. `LiveModeView._onCellClicked` calls
`vm.pin_cluster(cluster)` and immediately renders the clicked cluster
in the featured panel via `_showClusterInFeaturedPanel`, which bypasses
the pin guard that blocks advance-driven updates.

### Keyboard shortcuts

| Key | Action |
|-----|--------|
| `Space` | `vm.toggle_paused()` |
| `Esc` | `reject()` |
| Any other key | Ignored |

`mousePressEvent` on the dialog background calls `reject()`. Clicks on
buttons or thumbnail cells are consumed by those child widgets and never
reach the dialog.

### Details and Save Frame post-close flow

Both actions store intent on the ViewModel, close the dialog, and let
`MainWindow._handleLiveModePostExit` act after `exec()` returns. This
avoids any cross-boundary callbacks while the fullscreen dialog is alive.

```mermaid
sequenceDiagram
    participant PMT as _PinningMiniToolbar
    participant VM as LiveModeViewModel
    participant LMV as LiveModeView
    participant MW as MainWindow
    participant HVM as HistoricalViewModel

    PMT->>VM: request_open_in_historical(cluster)
    PMT->>LMV: window().reject()
    LMV-->>MW: exec() returns
    MW->>MW: _handleLiveModePostExit(vm)
    MW->>MW: tabs.setCurrentWidget(historicalView)
    MW->>HVM: setQueryFilter(ClusterQueryFilter(cluster_id=N))
    MW->>HVM: loadEvents()
    HVM-->>HVM: _notify_loaded → auto-select index 0
```

Save Frame follows the same pattern: `vm.request_save_frame(cluster, path)`
→ `reject()` → `_handleLiveModePostExit` calls
`historicalView.export_viewmodel.export(path, ClusterQueryFilter(fits_id=cluster.fitsId))`.
Progress is shown in the main window status bar (reusing the existing
export progress API from issue #56).

## Lifecycle

1. User selects View > Enter Screensaver (Ctrl+Shift+S)
2. `MainWindow` creates a fresh `LiveModeViewModel` and `LiveModeView`
3. `LiveModeView.exec()` blocks; dialog shows fullscreen
4. `showEvent` activates the ViewModel:
   - `FreshClusterProvider.activate()` subscribes to `cluster.classified`
   - `_schedule_refill(capacity)` spawns a daemon thread to load initial data from EPS
5. When the initial EPS refill completes, `grid_changed` fires and the
   View populates the grid immediately, then triggers the first
   `advance()` to set the initial featured cluster
6. Advance timer ticks at `advance_interval_ms` — each tick dequeues
   one cluster for featured, inserts fresh events, and backfills from EPS
7. `Space` pauses/unpauses the animation; `Esc` or a click on the right-panel
   background calls `reject()`. Clicks on control strip buttons or thumbnail
   cells are consumed by those child widgets and do not dismiss the dialog.
8. Pinning a cluster locks the featured panel (advance-driven updates are
   suppressed); clicking Details or Save Frame stores intent on the ViewModel
   then calls `reject()`.
9. `hideEvent` deactivates the ViewModel (`FreshClusterProvider.deactivate()`);
   `MainWindow._handleLiveModePostExit` reads any pending intent and acts
   (switches to Historical tab or starts an HDF5 export).

## Configuration Keys

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `gui:livemode:colormap` | Enum | `inferno` | Thumbnail colormap |
| `gui:livemode:grid_rows` | Integer | `25` | Grid rows |
| `gui:livemode:grid_columns` | Integer | `40` | Grid columns |
| `gui:livemode:grid_spacing_px` | Integer | `6` | Cell spacing (min 6) |
| `gui:livemode:advance_interval_ms` | Integer | `3000` | Advance interval |
| `gui:livemode:animation_duration_ms` | Integer | `250` | Animation duration (max 1000) |
| `gui:livemode:left_panel_width_pct` | Float | `0.25` | Left panel width (0.1–0.5) |
| `gui:livemode:histogram_min_height_pct` | Float | `0.10` | Min histogram height (0.05–0.5) |
| `gui:livemode:badges:classifiers_enabled` | Bool | `true` | Show particle + confidence badges on grid thumbnails (keV badge is always shown). |
| `gui:livemode:badges:min_cell_size_px` | Integer | `48` | Minimum rendered cell side below which all badges (including keV) are suppressed. |
| `gui:livemode:controls:enabled` | Bool | `true` | Show the control strip; when false only Esc exits Live Mode. |
| `gui:livemode:controls:icon_size_pct` | Float | `3.0` | Control and toolbar icon size as a percentage of screen height (floor 24 px). Shared by `_LiveModeControlStrip` and `_PinningMiniToolbar` via `livemode_icon_size()`. |
| `gui:livemode:controls:autohide_ms` | Integer | `3000` | Reserved — not currently used. |
| `gui:livemode:controls:background_opacity` | Float | `0.80` | Reserved — not currently used. |
| `gui:livemode:fallback_timeout_s` | Integer | `60` | **Deprecated.** Pipeline refills continuously. |
| `gui:livemode:featured_hold_s` | Integer | `5` | **Deprecated.** Featured rotation driven by `advance_interval_ms`. |

Grid count (`rows * cols`) is validated to be between 20 and 2000.

## Demo Scripts

### Synthetic clusters

`tools/push_clusters.py` publishes synthetic `cluster.classified` events
over ZMQ for testing. It binds a PUB socket; the application's
`ZMQEventHandlerSource` connects as a SUB subscriber.

```bash
uv run python tools/push_clusters.py --count 50 --interval 0.5
```

### Database clusters

`tools/push_clusters_from_db.py` reads real clusters from the EPS
database via `ZMQBasedEventRepository` and publishes them as
`cluster.classified` events. Uses `~/mlccd_viz.yaml` for configuration
by default.

```bash
uv run python tools/push_clusters_from_db.py --count 5000 --interval 0.5
uv run python tools/push_clusters_from_db.py --no-data   # test FITS fallback path
```
