# InteractiveHistogramWidget

A reusable pyqtgraph-based histogram widget with hover-to-inspect tooltips.

## Purpose

Replaces the static matplotlib PNG + `QLabel` approach used previously by
`ROIInfoWidget` and `HistoricalEventInspector`. Provides native Qt rendering
via `pyqtgraph.PlotWidget` + `BarGraphItem`, eliminating the need for background
threads, generation counters, and resize debouncing.

## Data Flow

```mermaid
sequenceDiagram
    participant Consumer as ROIInfoWidget / Inspector
    participant Model as HistogramDataModel
    participant Widget as InteractiveHistogramWidget
    participant PG as pyqtgraph PlotWidget

    Consumer->>Model: from_pixel_data(data, bins, x_label, colormap)
    Model-->>Consumer: HistogramDataModel (or None)
    Consumer->>Widget: setData(model)
    Widget->>PG: Clear old BarGraphItem
    Widget->>Widget: _buildBrushes(model)
    Widget->>PG: Add new BarGraphItem
```

## Hover Behaviour

Mouse movement over the plot fires `scene().sigMouseMoved`, throttled to 60 fps
via `pyqtgraph.SignalProxy`. On each event:

1. Map scene position to data coordinates via `ViewBox.mapSceneToView()`
2. Find the bin index with `np.searchsorted(bin_edges, x_val) - 1`
3. Check cursor is within the bar height (`0 <= y <= count`)
4. Show a styled `QLabel` overlay with count and energy range

## Colormap Bridging

When `HistogramDataModel.colormap` is set (e.g. `"viridis"`), each bar gets
a unique colour via:

```python
cmap = pg.colormap.get(name, source="matplotlib")
colors = cmap.mapToQColor(normed_centers)
```

Falls back to the default solid colour (`#3498db`) when the colormap is `None`
or not found.

## Theme Support

The widget defaults to a light theme (`_AXIS_FG` for text/ticks). Callers
can switch to a dark appearance via `setTheme(bg_color, fg_color)`:

- Stores `self._current_fg` (replaces all `_AXIS_FG` usage in bar/axis rendering)
- Updates `PlotWidget` background, axis pens, text pens, and tick pens
- Refreshes bars immediately if a model is loaded

Consumers that never call `setTheme()` are unaffected — the default
light theme is preserved.

## Integration Points

| Consumer | How it builds the model | Theme |
|----------|------------------------|-------|
| `ROIInfoWidget` | `RawDataViewModel.selectedRoiRawData` + keV conversion + colormap | Default (light) |
| `HistoricalEventInspector` | `Cluster.data` + `PhysicsConversionManager.adu_to_kev()` | Default (light) |
| `LiveModeView` | `Cluster.data` + `adu_to_kev()` + colormap | Dark (`#111111` bg, `#dddddd` fg) |
