# Interactive Filter Stack

**Package:** `frontend/views/raw_data_view/filter_pipeline_panel/`
**ViewModel:** `frontend/viewmodels/FilterStackViewModel.py`
**Branch / issue:** `feat/interactive_filter_stack` / [#31](https://github.com/OSUCSVisualizationTeam/le-beta-particle-vis-lbnl/issues/31)
**ADRs:** [ADR-0006](Architecture-Decision-Records-(ADRs)#ADR-0006), [ADR-0007](Architecture-Decision-Records-(ADRs)#ADR-0007)

## Overview

The **Interactive Filter Stack (IFS)** is the runtime-editable chain of `VizFilter` transformations that drives the Raw Data View render pipeline. Scientists can add filters, reorder them, toggle individual filters on or off, edit their parameters with live preview, and delete them — all from a sidebar panel inside the Raw Data View's **Vis** tab.

The chain is the whole pipeline. ADU→keV conversion, the scaling preset (Linear/Log/Sqrt), and the visualization window (vmin/vmax + normalization to `[0, 1]`) are themselves filters that ship as **pinned structural cards**; the colormap is a pinned card at the bottom of the panel. User filters live in the open middle region between ADU→keV and the scale preset, so they operate in keV with physically meaningful parameter values.

Issue #31 originally asked for a single Gaussian Blur control. The shipped design is broader: a composable chain that other filter types (and eventually user-authored Python filters) can join via the `FilterSpec` metadata pattern. Gaussian Blur is the first concrete user-facing filter; the **Filter Registry** is the seam through which more filters arrive.

ADR-0006 captured the structural seams that landed first (`RenderPipeline`, `FilterStackViewModel`, the `HDUVisualizationView` surface split). ADR-0007 captures the UI design decisions that this page documents.

## Architecture

### Data Model

```mermaid
classDiagram
    class RawDataViewModel {
        +FilterStackViewModel filterStackViewModel
    }
    class FilterStackViewModel {
        -List~FilterStackEntry~ _entries
        +apply_preset(entries)
        +add_filter(filt)
        +set_pinned_parameter(type_id, name, value)
    }
    class FilterStackEntry {
        +UniformVizFilter filter
        +bool enabled
        +bool pinned
        +str id
    }
    class FilterSpec {
        +str type_id
        +str display_name
        +List~ParameterSpec~ parameters
        +bool pinned
    }
    class UniformVizFilter {
        <<abstract>>
        +FilterSpec SPEC
        +filter(matrix) ndarray
    }
    RawDataViewModel --> FilterStackViewModel
    FilterStackViewModel "1" *-- "*" FilterStackEntry
    FilterStackEntry --> UniformVizFilter
    UniformVizFilter --> FilterSpec : SPEC
```

### Pipeline Render Order

```mermaid
flowchart LR
    ADU["ADU → keV\n―pinned―"]
    USER["user filters\n0 or more"]
    SCALE["Scaling Mode\n―pinned―"]
    WINDOW["Display Range\n―pinned―"]
    CMAP["ColormapStage\nRGB out"]
    ADU --> USER --> SCALE --> WINDOW --> CMAP
```

### UI Component Hierarchy

```mermaid
graph TD
    Panel["FilterPipelinePanelView\nright sidebar · Vis tab"]
    Scroll["scrollable area"]
    EntryView["_FilterStackEntryView × N\npinned variant: no toggle or delete"]
    Caption["caption strip\n_DragHandle · name · _IconToggle · delete"]
    Body["parameters body\nFlowLayout of clickable pills"]
    Popover["_FilterParameterPopover\nshared instance · parented to MainWindow"]
    DropTarget["_DropTargetContainer\nscroll inner · accepts mime drops"]
    ColormapCard["Colormap pinned card\nterminal · 0–1 → RGB · QComboBox"]
    AddBtn["Add Filter button\nmenu over FilterRegistry.addable_specs()"]

    Panel --> Scroll
    Panel --> Popover
    Panel --> DropTarget
    Panel --> ColormapCard
    Panel --> AddBtn
    Scroll --> EntryView
    EntryView --> Caption
    EntryView --> Body
```

Three components have **no precedent elsewhere in the codebase** — the IFS UI established them:

- **SVG icon loader** (`frontend/icons.py`) — first use of `QSvgRenderer` in the project. The loader supports fill recolouring so neutral Material Symbols icons tint at the call site.
- **Drag-and-drop reorder** (`_DragHandle` + `_DropTargetContainer`) — first use of `QDrag` / `setAcceptDrops` in the project.
- **Modeless live-preview popover** (`_FilterParameterPopover`) — first modeless dialog-like surface in the project.

## Pinned Structural Filters

The pipeline shape is no longer `ScaleStage → FilterStage → ColormapStage`. `ScaleStage` was deleted; its responsibilities were split into three composable filters that live in the stack as **pinned** entries:

| Pinned filter | Position | Responsibility |
|---------------|----------|----------------|
| `UniformFilter.ADUtoKeV` | First (index 0) | Multiplies raw ADU by the keV conversion factor sourced from `PhysicsConversionManager`. |
| `UniformFilter.ScalePreset` | Second-to-last | Applies `Linear` / `Log` / `Sqrt` to the post-filter buffer. Non-linear modes clamp negatives to zero. |
| `UniformFilter.Window` | Last filter | Clips to `[vmin, vmax]` and normalizes to `[0, 1]`. Owns the **LUT input contract** the colormap depends on. |
| Colormap pinned card | Terminal (after Window) | `[0, 1] → RGB` via `ColormapStage`. Not a `UniformVizFilter` (the output is RGB, not float). Represented as a card-styled `QComboBox` at the bottom of the panel; backed directly by `RawDataViewModel.setColormap`. |

`FilterStackViewModel` seeds the three filter cards at construction in canonical order. They cannot be removed, toggled off, or reordered by the user; their parameters can still be edited (Mode on ScalePreset; vmin/vmax on Window). New user filters added via `add_filter` insert at `_first_trailing_pinned_index()` so they always land in the keV-domain region between ADU→keV and ScalePreset.

VerticalRangeControl's vmin/vmax edits route through `FilterStackViewModel.set_pinned_parameter("window", …)` so the Window pill and the side control are bidirectionally synced. When the Window popover is open during a slider drag, `FilterPipelinePanelView._syncOpenPopover()` pushes the new value into the popover's editor with signals blocked — no feedback loop.

## Data Flow

```mermaid
sequenceDiagram
    participant U as User
    participant Panel as FilterPipelinePanelView
    participant Card as _FilterStackEntryView
    participant Pop as _FilterParameterPopover
    participant VM as FilterStackViewModel
    participant RVM as RawDataViewModel
    participant Pipe as RenderPipeline

    U->>Panel: click "Add Filter" → Gaussian Blur
    Panel->>VM: add_filter(UniformFilter.Gaussian())
    VM-->>Panel: stack_changed
    Panel->>Panel: _rebuild() — creates a _FilterStackEntryView
    VM-->>RVM: stack_changed → _request_render
    RVM->>Pipe: render(viz_data) with active_filters=[Gaussian]
    Pipe-->>RVM: RGB buffer
    RVM-->>HDUView: image_changed

    U->>Card: click σ pill
    Card-->>Panel: parameterClicked(entry_id, "sigma", pill_widget)
    Panel->>Pop: show_for(spec, current_value, pill_widget)
    U->>Pop: drag slider (continuous)
    Pop-->>Panel: valueChanged(new_sigma) (continuous)
    Panel->>VM: set_filter_parameter(idx, "sigma", new_sigma)
    VM-->>RVM: stack_changed → _request_render
    Note over Panel,VM: rebuild fires — pill text updates live
    Note over Pop: Popover parented to MainWindow, survives entry rebuild
```

## Filter Card Anatomy

Each card has two zones with distinct backgrounds:

| Zone | Background | Contents |
|------|-----------|----------|
| Caption strip | `FilterPipelinePanelColors.CARD_HEADER_BACKGROUND` (dark) | Grabber icon · Filter name (`spec.display_name`) · Enabled toggle · Delete button |
| Parameters body | `FilterPipelinePanelColors.CARD_BODY_BACKGROUND` (light) | `FlowLayout` of clickable parameter pills, e.g. `σ: 1.5` |

**Pinned variant.** When `entry.pinned` is `True`, the caption strip swaps the interactive `_DragHandle` for a static `QLabel` rendered with the disabled-grabber color and a `"Pinned — required by the pipeline"` tooltip. The enabled toggle and delete button are omitted entirely. The parameters body is unchanged — pinned filters' parameters are edited through the same pill → popover flow.

The caption strip uses the Greek glyph (`σ`) from `ParameterSpec.label`, not a hardcoded UI string — when the Filter Registry / shared-library path lands, labels come from the library and the panel renders them unchanged.

The grabber icon is a `_DragHandle` (subclass of `QLabel`) that initiates `QDrag` operations. The enabled toggle is `_IconToggle` from `widgets/_IconToggle.py`, a small custom widget that paints `toggle_off.svg` / `toggle_on.svg` (recoloured green when on) — preferred over `QCheckBox` because Cocoa-style checkbox sub-elements render differently than Linux/Windows even under Fusion (ADR-0007). Delete is a `QToolButton` showing `delete.svg` recoloured `#900B09`; click opens a `QMessageBox.question` confirming removal.

Parameter pills are `_ClickableLabel` instances — QLabel doesn't expose a click signal natively, so a small subclass adds one. Clicking a pill opens the popover anchored to that pill.

## Parameter Popover

`_FilterParameterPopover` is a `QFrame` parented to the host top-level window (intentionally **not** a `Qt.Popup` top-level — see ADR-0007 for the macOS-safety rationale). One popover instance is created lazily on first parameter click and reused across edits.

### Editor selection from `ParameterSpec`

The popover picks the editor widget by inspecting the spec, not by reading a widget-type field. The metadata describes the **value**, not the **widget**:

| Spec shape | Editor |
|------------|--------|
| `FLOAT` with `min_value` + `max_value` set | Slider (1000 steps) + `QDoubleSpinBox` composite, synced via `blockSignals` guards (mirrors `VerticalRangeControl`) |
| `FLOAT` unbounded | `QLineEdit` with `QDoubleValidator` (scientific-notation accepting — `1.5e-3` etc.) |
| `INT` with bounds | `QSpinBox` |
| `INT` unbounded | `QLineEdit` with `QIntValidator` |
| `ENUM` | `QComboBox` populated from `enum_values` |

`ParameterSpec.ui_hint` (an `UIHint` enum: `AUTO` / `SLIDER_ONLY` / `SPINBOX_ONLY` / `COMPOSE`) is the escape hatch when the auto-pick is wrong. Default is `AUTO` for all current filters.

Decimals in the spinbox are derived from `ParameterSpec.step` via `decimal.Decimal(str(step)).as_tuple().exponent` so `step=0.1` produces a single-decimal spinbox and `step=0.001` produces three.

### Dismissal

`Qt.Popup` would auto-dismiss on focus loss but has macOS-specific behaviour around Spaces and the Dock that we don't want to ship into a science workflow. Instead, the popover handles dismissal explicitly:

- **Esc key** — `keyPressEvent`
- **Click outside** — an event filter installed on `QApplication.instance()` while the popover is visible, removed on hide; mouse-press positions outside the popover's local rect trigger `hide_popover()` without consuming the click (so the new target still receives it)
- **Focus loss** — implicit via the same event filter behaviour

### Positioning

`show_for(spec, current_value, anchor_widget)` anchors the popover below the supplied widget (typically the clicked pill). The position is computed in three steps:

1. `anchor.mapToGlobal(QPoint(0,0))` → screen-global anchor position
2. Default target: `(anchor.left, anchor.bottom + 4)` in global coordinates
3. Flip left if `target.x + popover.width > screen.right`; flip up if `target.y + popover.height > screen.bottom`; convert to parent-local coords for the final `move()`

The anchor is read only at `show_for` time; the popover does **not** hold a reference to the anchor widget afterwards. This makes the popover robust to entry-view rebuilds — when `set_filter_parameter` fires a `stack_changed` callback and the entry views are destroyed and recreated, the popover stays alive (it's parented to the main window) and the now-destroyed anchor doesn't matter.

## Drag-Reorder

The grabber icon at the left of each card is a `_DragHandle`. On left-press it records the press position; on `mouseMoveEvent`, when the Manhattan distance exceeds `QApplication.startDragDistance()`, it starts a `QDrag` carrying the entry's UUID via a private mime type `application/x-lbnlvis-filter-entry-id`.

`Qt.MoveAction` is set explicitly on the drag — macOS otherwise shows a green `+` "copy" badge cursor which reads as wrong for an internal reorder.

The drop target is `_DropTargetContainer`, a private subclass of `QWidget` that hosts the scroll area's inner widget. Its `dragEnterEvent` accepts only the IFS mime type; `dragMoveEvent` forwards the cursor position to the panel; `dropEvent` extracts the entry id and invokes the reorder.

```mermaid
sequenceDiagram
    participant U as User
    participant DH as _DragHandle
    participant DT as _DropTargetContainer
    participant Panel as FilterPipelinePanelView
    participant VM as FilterStackViewModel

    U->>DH: press + drag from grabber
    DH->>DH: QDrag(Qt.MoveAction) with entry.id
    U-->>DT: cursor over scroll inner
    DT->>Panel: _onDragMove(pos)
    Panel->>Panel: compute insertion gap, show drop indicator line
    U->>DT: release on gap
    DT->>Panel: _onDrop(entry_id, pos)
    Panel->>VM: move_filter_by_id(entry_id, to_index)
    VM-->>Panel: stack_changed → _rebuild
```

### Drop indicator

A 2px-tall `QFrame.HLine` painted with `#4FC3F7` (the project accent), parented to the scroll inner. Positioned at the visual gap (between adjacent entry views, or above the first / below the last). Hidden when not dragging.

Owned drop-indicator visuals are used instead of any system-supplied feedback so the drag UX is identical across Linux, macOS, and Windows. macOS in particular has subtle differences in drop-target highlighting that we avoid by drawing our own.

### Index translation

`FilterStackViewModel.move_filter` is a pop-then-insert operation; when dragging downward (`from_index < gap`), removing the source entry shifts every entry below up by one, so the target `to_index = gap - 1`. When dragging upward (`from_index >= gap`), no shift; `to_index = gap`. The panel handles this translation before calling `vm.move_filter_by_id(entry_id, to_index)`.

### Widget lifetime during exec()

`QDrag.exec()` blocks the calling `_DragHandle` until the drop is processed. Because the drop handler calls `vm.move_filter_by_id`, which fires `stack_changed` and rebuilds every entry view, the source card — and its `_DragHandle` — can be destroyed *while* `exec()` is still blocking. Execution then resumes on a `self` whose C++ object no longer exists, so the lines after `exec()` are guarded with `shiboken6.isValid(self)` and return early if the handle is gone (issue #203). `tests/test_DragHandleLifetimeUI.py` reproduces the deletion-mid-exec race by deleting the handle from a monkeypatched `QDrag.exec`.

## Add Filter Menu

The Add Filter button (`QPushButton.setMenu(QMenu)`) enumerates `FilterRegistry.addable_specs()` — the non-pinned subset of `BUILTIN_FILTERS`. Pinned structural filters are seeded by `FilterStackViewModel` and never user-addable, so they are excluded from the menu. Each entry becomes a menu action: clicking it instantiates `spec.filter_class()` (which uses the constructor's defaults) and `vm.add_filter(filter)` inserts it in the open middle region of the stack (before `ScalePreset`).

A disabled "More filters coming soon" action is appended after a separator — a hype placeholder for the future shared-library work. It is non-interactive but visible, signalling that the menu will grow.

## FilterSpec Metadata

`common/FilterSpec.py` defines the declarative metadata pattern used throughout the IFS:

```python
@dataclass(frozen=True)
class FilterSpec:
    type_id: str                  # stable id, e.g. "gaussian_blur"
    display_name: str             # "Gaussian Blur"
    parameters: list[ParameterSpec]
    filter_class: type            # the UniformVizFilter subclass

@dataclass(frozen=True)
class ParameterSpec:
    name: str                     # internal: "sigma"
    label: str                    # display: "σ"
    type: ParameterType           # FLOAT / INT / ENUM
    min_value, max_value, step    # optional bounds
    default                       # initial value
    scale: str                    # linear / log / exp
    units, ui_hint                # optional refinements
    enum_values                   # optional, ENUM only
    # plus a .clamp(value) method
```

Each filter class exposes its spec as the class attribute `FilterClass.SPEC`. For Gaussian:

```python
UniformFilter.Gaussian.SPEC = FilterSpec(
    type_id="gaussian_blur",
    display_name="Gaussian Blur",
    parameters=[ParameterSpec(name="sigma", label="σ", ...)],
    filter_class=UniformFilter.Gaussian,
)
```

The UI never hardcodes per-filter knowledge — labels, bounds, and editor selection all derive from the spec. Adding a new filter is a metadata declaration plus a constructor.

## Filter Registry (built-ins; future shared-library work)

`common/FilterRegistry.py` exports:

```python
BUILTIN_FILTERS: list[FilterSpec] = [
    UniformFilter.SubstituteOutOfRange.SPEC,  # Clip to Range
    UniformFilter.Gaussian.SPEC,              # Gaussian Blur
    UniformFilter.Add.SPEC,                   # Offset
    UniformFilter.SubstituteInRange.SPEC,     # Replace In Range
    UniformFilter.ScalarMultiply.SPEC,        # Scale
    UniformFilter.ADUtoKeV.SPEC,              # pinned, position 0
    UniformFilter.ScalePreset.SPEC,           # pinned, second-to-last
    UniformFilter.Window.SPEC,                # pinned, last filter
]

def addable_specs() -> list[FilterSpec]:    # excludes pinned
def pinned_specs() -> list[FilterSpec]:     # canonical pipeline order
```

The `pinned` flag on `FilterSpec` is what splits the registry into the two halves. The UI calls `addable_specs()` for the Add Filter menu; `FilterStackViewModel` calls `pinned_specs()` (implicitly, via direct construction) to seed the structural cards.

This module is the natural extension point. When the shared-library / discovery work lands (currently deferred per the side-chat tracked in project memory `project_filter_registry_side_chat.md`), `BUILTIN_FILTERS` either grows to include discovered filters, or this constant is replaced by a `discover()` function returning the same `list[FilterSpec]` shape. The UI does not change.

## Configuration Keys

Pinned filters are seeded from existing configuration keys at `RawDataViewModel` construction time (`_seed_pinned_filter_state`):

| Key | Default | Seeds |
|-----|---------|-------|
| `global:physics:kev_conversion` | `1.02857e-5` | `UniformFilter.ADUtoKeV.factor` |
| `gui:raw_analysis:default_scaling_function` | `linear` | `UniformFilter.ScalePreset.mode` |
| `gui:raw_analysis:vis_range_min` | `0.0` | `UniformFilter.Window.vmin` |
| `gui:raw_analysis:vis_range_max` | `20.0` | `UniformFilter.Window.vmax` |
| `gui:raw_analysis:default_colormap` | `viridis` | `RawDataViewModel._colormap` (drives the terminal Colormap card) |
| `gui:raw_analysis:filter_gaussian_sigma` | `1.5` | Default `σ` for newly-added Gaussian Blur filters (via SPEC default) |

Changes to the seed keys take effect at the next VM construction (typically the next application launch). VerticalRangeControl and the popover edits write directly to the live pinned filter instances and bypass the config.

See [Configuration Keys](Configuration-Keys) for the full table.

## macOS Notes

Both physicist users (Dr. Rofors, Dr. Heller) run macOS. The IFS UI ships three patterns with no prior macOS exposure in this project, and the design choices below were made specifically for macOS robustness:

- **Popover is a `QFrame` parented to the main window**, never a `Qt.Popup` top-level. Qt.Popup on macOS interacts unpredictably with Spaces and the Dock; the parented-child approach has the same dismissal semantics implemented explicitly without those quirks. ADR-0007 captures the rationale.
- **`Qt.MoveAction` is explicit** on every drag. Default move/copy semantics on macOS render a green `+` badge cursor that reads as "copy this filter", which is wrong.
- **Drop indicator is owned** rather than relying on system drag visuals — macOS' system drop targeting is subtly different from Linux/Windows.
- **Toggle widget is custom**. Even under Fusion style, Cocoa-style checkbox sub-elements render differently on macOS. Custom painting via SVG icons makes the toggle pixel-identical across platforms.
- **Fusion style propagates** from the parent `_RightSidebarView` (`_RightSidebarView.py:29`); the IFS panel inherits it for sliders, spinboxes, scrollbar, and pushbuttons — keeping the panel visually consistent with the rest of the right sidebar.

Manual macOS verification before each release is tracked in [issue #200](https://github.com/OSUCSVisualizationTeam/le-beta-particle-vis-lbnl/issues/200), which carries a self-contained checklist for popover, drag-reorder, toggle widget, Add Filter menu, delete confirmation, empty state, and general behaviour.

## Preset Persistence

Users can save the complete filter stack to a `.rcfilt` file and reload it later via **File → Export Filter Preset…** / **File → Import Filter Preset…**.

### File Format

`.rcfilt` is a UTF-8 JSON document validated at load time against a JSON Schema (draft-07) generated at runtime from `BUILTIN_FILTERS`:

```json
{
    "schema_version": "1.0",
    "annotation": "Gaussian Blur (σ=2.5); Display Range (Min=0, Max=4)",
    "filters": [
        { "type_id": "builtin.adu_to_kev",   "pinned": true,  "enabled": true, "parameters": {} },
        { "type_id": "builtin.gaussian_blur", "pinned": false, "enabled": true, "parameters": {"sigma": 2.5} },
        { "type_id": "builtin.scale_preset",  "pinned": true,  "enabled": true, "parameters": {"mode": "linear"} },
        { "type_id": "builtin.window",        "pinned": true,  "enabled": true, "parameters": {"vmin": 0.0, "vmax": 4.0} }
    ]
}
```

Key conventions:
- `type_id` uses a `builtin.` namespace prefix so future plugin filters can coexist without clashing.
- The ADU→keV conversion factor is **not persisted** — it has no `ParameterSpec` and is treated as an instrument calibration constant seeded from config, not from a preset.
- `annotation` is optional and free-form; it is auto-composed from the enabled filter stack at save time but the user can edit it.
- Unknown `type_id` values (rogue or future-version filters) fail schema validation at load time before any mutation occurs.

### Components

| Component | File | Role |
|---|---|---|
| `FilterPresetService` | `frontend/viewmodels/FilterPresetService.py` | Schema gen, serialize, deserialize, save, load, `compose_annotation` |
| `_SaveFilterPresetDialog` | `filter_pipeline_panel/_SaveFilterPresetDialog.py` | Annotation-entry dialog shown at save time |
| `FilterStackViewModel.apply_preset` | `frontend/viewmodels/FilterStackViewModel.py` | Applies a deserialized entry list to the live stack in one callback batch |

### Sequence — Export

```mermaid
sequenceDiagram
    participant U as User
    participant MW as MainWindow
    participant FD as QFileDialog
    participant AD as _SaveFilterPresetDialog
    participant SVC as FilterPresetService

    U->>MW: File → Export Filter Preset…
    MW->>FD: getSaveFileName(.rcfilt)
    FD-->>MW: path
    MW->>SVC: compose_annotation(entries)
    SVC-->>MW: annotation string
    MW->>AD: exec() with pre-filled annotation
    AD-->>MW: Accepted + annotation text
    MW->>SVC: save_preset(path, entries, annotation)
    SVC->>SVC: serialize_stack() + jsonschema.validate()
    SVC-->>MW: (file written or ValidationError)
```

### Sequence — Import

```mermaid
sequenceDiagram
    participant U as User
    participant MW as MainWindow
    participant FD as QFileDialog
    participant SVC as FilterPresetService
    participant VM as FilterStackViewModel

    U->>MW: File → Import Filter Preset…
    MW->>FD: getOpenFileName(.rcfilt)
    FD-->>MW: path
    MW->>SVC: load_preset(path)
    SVC->>SVC: json.load + jsonschema.validate + deserialize_stack
    SVC-->>MW: (entries, annotation) or raises
    MW->>VM: apply_preset(entries)
    VM->>VM: update pinned params, replace user filters, notify once
```

### Schema Versioning

- **Additive change** (new filter added to `BUILTIN_FILTERS`): schema auto-regenerates; existing `.rcfilt` files remain valid.
- **Breaking change** (parameter renamed or removed): bump `schema_version` to `"2.0"` and add a migration function keyed by the old version. Files with an unknown version fail schema validation.

## Related Pages

- [Raw Data View](Front-Design-Raw-Data-View) — the parent view; the IFS lives in the Vis tab of its right sidebar
- [Colormapping](Front-Design-Colormapping) — the colormap kernel that runs after the filter stack
- [Vertical Range Control](Front-Design-Vertical-Range-Control) — the slider+spinbox composite pattern the parameter popover mirrors
- [Architecture Decision Records](Architecture-Decision-Records-(ADRs)) — ADR-0006 (groundwork) and ADR-0007 (UI design decisions)
- [Configuration Keys](Configuration-Keys) — the IFS-related key `gui:raw_analysis:filter_gaussian_sigma`
- [Licenses & Credits](Licenses-&-Credits) — Material Symbols icon attribution
