# HDU Visualization HUD

**Issue:** [#79](https://github.com/OSUCSVisualizationTeam/le-beta-particle-vis-lbnl/issues/79)
**Source files:**
`widgets/HDUVisualizationWidget.py`, `widgets/HDUVisualizationHUDWidget.py`,
`widgets/_HUDBoxSelectionItem.py`, `widgets/_HUDMagnifierBorderItem.py`,
`widgets/_HUDAnnotationOverlaysItem.py`,
`widgets/CaptureGraphicsView.py`, `views/RawDataView.py`,
`common/AnnotationOverlay.py`

## Overview

The HDU visualization area in `RawDataView` is split into two layers:

- `CaptureGraphicsView` — renders the main FITS pixmap and scales with zoom.
- `HDUVisualizationHUDWidget` — a transparent `QGraphicsView` stacked on top
  whose scene lives in widget (screen) pixels, so its contents stay at a
  fixed visual size no matter how far the user zooms in or out.

`HDUVisualizationWidget` is the container that stacks these two views over
each other inside a small `_StackHost` child and keeps them in sync with the
surrounding toolbar and status bar.

Items that render in the HUD layer:

- `_HUDBoxSelectionItem` — ROI rectangle and the "W × H" size label.
- `_HUDMagnifierBorderItem` — magnifier border, value panel (Min/Max/Val/
  Zoom), and hint lines.
- `_HUDAnnotationOverlaysItem` — zero or more annotation overlay rectangles
  (yellow border, no fill) driven by a list of `AnnotationOverlay` objects
  in source-scene coordinates.

The magnified pixmap region of the magnifier still renders in the main
scene via `MagnifierGraphicsItem` — only its chrome is lifted to the HUD.

## Reprojection flow

`HDUVisualizationHUDWidget` listens for `CaptureGraphicsView.viewportChanged`,
which fires on `setTransform`, `scrollContentsBy`, and `resizeEvent`. On
every notification the HUD reprojects the stored source-scene geometry to
widget space via `mapFromScene` and updates each HUD item's widget rect.

```mermaid
sequenceDiagram
    participant User
    participant CGV as CaptureGraphicsView
    participant HUD as HDUVisualizationHUDWidget
    participant Item as _HUDBoxSelectionItem

    User->>CGV: zoomIn / pan / resize
    CGV->>CGV: setTransform / scrollContentsBy / resizeEvent
    CGV-->>HUD: viewportChanged
    HUD->>HUD: _syncSceneRect()
    HUD->>HUD: mapSceneRectToWidget(roiSceneRect)
    HUD->>Item: setWidgetRect(widgetRect, "W x H")
    Item-->>User: Repaint at constant pen / font
```

## ROI wiring

```mermaid
sequenceDiagram
    participant VM as RawDataViewModel
    participant RDV as RawDataView
    participant HUD as HDUVisualizationHUDWidget
    participant Item as _HUDBoxSelectionItem

    VM-->>RDV: roi_changed callback
    RDV->>HUD: setBoxSelectionSceneRect(rect)
    HUD->>HUD: _reprojectBoxSelection()
    HUD->>Item: setWidgetRect(widgetRect, "W x H")
```

## Magnifier wiring

```mermaid
sequenceDiagram
    participant VM as RawDataViewModel
    participant RDV as RawDataView
    participant MGI as MagnifierGraphicsItem
    participant HUD as HDUVisualizationHUDWidget
    participant Item as _HUDMagnifierBorderItem

    VM-->>RDV: magnifier_position_changed
    RDV->>MGI: setPixelPos(row, col)
    RDV->>HUD: refreshMagnifier()
    HUD->>MGI: computeCurrentFigures()
    MGI-->>HUD: (min, max, central)
    HUD->>Item: setState(widgetRect, unit, mag, figures, hints)
```

`bindMagnifier` is called once at view construction so the HUD can read
`pos`, `displaySize`, `unitLabel`, `hintLines`, and `magnificationFactor`
directly from the scene-side magnifier during reprojection.

## Annotation Overlay wiring

```mermaid
sequenceDiagram
    participant Caller
    participant HUD as HDUVisualizationHUDWidget
    participant Item as _HUDAnnotationOverlaysItem

    Caller->>HUD: setAnnotationOverlays([AnnotationOverlay(bb)])
    HUD->>HUD: _reprojectAnnotationOverlays()
    HUD->>HUD: mapSceneRectToWidget(QRectF from bb)
    HUD->>Item: setWidgetRects([widgetRect, ...])
    Item-->>Caller: Repaint — yellow border at constant pen width
```

On every viewport change `_onViewportChanged` calls `_reprojectAnnotationOverlays`
so overlays track correctly across zoom and pan without any intervention from the
caller.

## Zoom-invariance rules

- HUD items set pens and fonts in widget pixels; they never apply the
  source-view transform.
- The HUD's own scene rect is resynced to the source view's viewport size
  on every viewport change so HUD coordinates stay 1:1 with screen pixels.
- Source-scene rectangles kept by the HUD (ROI rect, magnifier display
  rect) are projected at every viewport change.
