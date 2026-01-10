_Owner: OSU Visualization Team | Last updated: 2026-01-09 | Status: Draft_

# UI / UX

## Wireframes
*(Refer to `img/` references in Design Doc)*

### 1. Interactive Raw Data Analysis
-   **Mosaic View:** Top strip displaying thumbnails of all file extensions (HDUs). Allows rapid switching between quadrants.
-   **Main Canvas:** High-dynamic-range visualization with pan/zoom.
-   **Controls:** Sidebar for "Interactive Filter Stack" (Pedestal, Gaussian, etc.) and "Asynchronous Cluster Extraction".
-   **Overlays:** Bounding boxes for detected clusters (Historical or Manual).

### 2. Historical Event Analysis (Live Mode)
-   **Event Browser:** Grid of event thumbnails with Metadata Badges (Type, Confidence).
-   **Live Indicator:** Visual pulse showing connection to Redis pipeline signals.
-   **Query Controls:** Filters for Date, Classification Type, and Confidence.
-   **Detail View:** Larger rendering of selected event with colormap and stats.

## Interaction Patterns
-   **Non-Destructive Filtering:** Filters apply to the display pipeline, not the raw data.
-   **Lazy Loading:** Mosaic thumbnails load first; full float data loads only on selection.
-   **Select & Curate:** Click-to-select cluster -> "Export for Training" action.

## Accessibility / UX Goals
-   **Visual Distinction:** Use of Colormaps (Viridis/Jet) to distinguish energy levels in HDR data.
-   **Feedback:** Progress indicators for async operations (clustering).

