# Interactive Filter Stack

**Package:** `frontend/views/raw_data_view/filter_pipeline_panel/`
**ViewModel:** `frontend/viewmodels/FilterStackViewModel.py`
**Branch / issue:** `feat/interactive_filter_stack` / [#31](https://github.com/OSUCSVisualizationTeam/le-beta-particle-vis-lbnl/issues/31)
**ADRs:** [ADR-0006](Architecture-Decision-Records-(ADRs)#ADR-0006), [ADR-0007](Architecture-Decision-Records-(ADRs)#ADR-0007)

## Overview

The **Interactive Filter Stack (IFS)** is the runtime-editable chain of `VizFilter` transformations applied between the Scale and Colormap stages of the Raw Data View render pipeline. Scientists can add filters, reorder them, toggle individual filters on or off, edit their parameters with live preview, and delete them — all from a sidebar panel inside the Raw Data View's **Vis** tab.

Issue #31 originally asked for a single Gaussian Blur control. The shipped design is broader: a composable chain that other filter types (and eventually user-authored Python filters) can join via the `FilterSpec` metadata pattern. Gaussian Blur is the first concrete filter; the **Filter Registry** is the seam through which more filters arrive.

ADR-0006 captured the structural seams that landed first (`RenderPipeline`, `FilterStackViewModel`, the `HDUVisualizationView` surface split). ADR-0007 captures the UI design decisions that this page documents.

## Architecture

```
RawDataViewModel
  └── filterStackViewModel : FilterStackViewModel        ← ordered list of FilterStackEntry
        └── entries[].filter : UniformVizFilter (e.g. UniformFilter.Gaussian)
                          .SPEC : FilterSpec             ← declarative metadata

FilterPipelinePanelView (right sidebar, Vis tab)
  ├── title + scrollable area
  │     ├── empty state label
  │     └── _FilterStackEntryView × N
  │           ├── caption strip
  │           │     ├── _DragHandle (grabber)
  │           │     ├── filter name
  │           │     ├── _IconToggle (enabled)
  │           │     └── delete QToolButton
  │           └── parameters body (FlowLayout of clickable pills)
  ├── _FilterParameterPopover (one shared, parented to main window)
  ├── _DropTargetContainer (the scroll inner widget; accepts entry-id drops)
  └── bottom bar: Add Filter button (menu over FilterRegistry.BUILTIN_FILTERS)
                  + "N/M filters applied" counter
```

Three components have **no precedent elsewhere in the codebase** — the IFS UI established them:

- **SVG icon loader** (`frontend/icons.py`) — first use of `QSvgRenderer` in the project. The loader supports fill recolouring so neutral Material Symbols icons tint at the call site.
- **Drag-and-drop reorder** (`_DragHandle` + `_DropTargetContainer`) — first use of `QDrag` / `setAcceptDrops` in the project.
- **Modeless live-preview popover** (`_FilterParameterPopover`) — first modeless dialog-like surface in the project.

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
    Note over Panel,VM: rebuild fires; pill text updates with new σ.<br/>Popover survives because it's parented to the<br/>main window, not the destroyed entry view.
```

## Filter Card Anatomy

Each card has two zones with distinct backgrounds:

| Zone | Background | Contents |
|------|-----------|----------|
| Caption strip | `FilterPipelinePanelColors.CARD_HEADER_BACKGROUND` (dark) | Grabber icon · Filter name (`spec.display_name`) · Enabled toggle · Delete button |
| Parameters body | `FilterPipelinePanelColors.CARD_BODY_BACKGROUND` (light) | `FlowLayout` of read-only parameter pills, e.g. `σ: 1.5` |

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

## Add Filter Menu

The Add Filter button (`QPushButton.setMenu(QMenu)`) enumerates `BUILTIN_FILTERS` from `common/FilterRegistry.py`. Each entry becomes a menu action: clicking it instantiates `spec.filter_class()` (which uses the constructor's defaults) and appends it via `vm.add_filter(filter)`.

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

`common/FilterRegistry.py` exports a single constant:

```python
BUILTIN_FILTERS: list[FilterSpec] = [UniformFilter.Gaussian.SPEC]
```

This module is the natural extension point. When the shared-library / discovery work lands (currently deferred per the side-chat tracked in project memory `project_filter_registry_side_chat.md`), `BUILTIN_FILTERS` either grows to include discovered filters, or this constant is replaced by a `discover()` function returning the same `list[FilterSpec]` shape. The UI does not change.

## Configuration Keys

| Key | Default | Purpose |
|-----|---------|---------|
| `gui:raw_analysis:filter_gaussian_sigma` | `1.5` | Default `σ` for newly-added Gaussian Blur filters. (Consumed by `UniformFilter.Gaussian.__init__` via the SPEC default.) |

See [Configuration Keys](Configuration-Keys) for the full table.

## macOS Notes

Both physicist users (Dr. Rofors, Dr. Heller) run macOS. The IFS UI ships three patterns with no prior macOS exposure in this project, and the design choices below were made specifically for macOS robustness:

- **Popover is a `QFrame` parented to the main window**, never a `Qt.Popup` top-level. Qt.Popup on macOS interacts unpredictably with Spaces and the Dock; the parented-child approach has the same dismissal semantics implemented explicitly without those quirks. ADR-0007 captures the rationale.
- **`Qt.MoveAction` is explicit** on every drag. Default move/copy semantics on macOS render a green `+` badge cursor that reads as "copy this filter", which is wrong.
- **Drop indicator is owned** rather than relying on system drag visuals — macOS' system drop targeting is subtly different from Linux/Windows.
- **Toggle widget is custom**. Even under Fusion style, Cocoa-style checkbox sub-elements render differently on macOS. Custom painting via SVG icons makes the toggle pixel-identical across platforms.
- **Fusion style propagates** from the parent `_RightSidebarView` (`_RightSidebarView.py:29`); the IFS panel inherits it for sliders, spinboxes, scrollbar, and pushbuttons — keeping the panel visually consistent with the rest of the right sidebar.

Manual macOS verification before each release is tracked in [issue #200](https://github.com/OSUCSVisualizationTeam/le-beta-particle-vis-lbnl/issues/200), which carries a self-contained checklist for popover, drag-reorder, toggle widget, Add Filter menu, delete confirmation, empty state, and general behaviour.

## Related Pages

- [Raw Data View](Front-Design-Raw-Data-View) — the parent view; the IFS lives in the Vis tab of its right sidebar
- [Colormapping](Front-Design-Colormapping) — the colormap kernel that runs after the filter stack
- [Vertical Range Control](Front-Design-Vertical-Range-Control) — the slider+spinbox composite pattern the parameter popover mirrors
- [Architecture Decision Records](Architecture-Decision-Records-(ADRs)) — ADR-0006 (groundwork) and ADR-0007 (UI design decisions)
- [Configuration Keys](Configuration-Keys) — the IFS-related key `gui:raw_analysis:filter_gaussian_sigma`
- [Licenses & Credits](Licenses-&-Credits) — Material Symbols icon attribution
