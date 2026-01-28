_Owner: OSU Visualization Team | Last updated: 2026-01-27 | Status: Active_

# UI / UX

## Wireframes
*(Refer to `img/` references in Design Doc)*

### 1. Interactive Raw Data Analysis
-   **Mosaic View:** Top strip displaying thumbnails of all file extensions (HDUs).
    -   *Enhanced:* Thumbnails adapt dynamically to the sensor's aspect ratio.
    -   *Enhanced:* Auto-hides for single-HDU files to maximize screen space.
    -   *Enhanced:* Displays "HDU X" overlay labels for quick identification.
-   **Main Canvas:** High-dynamic-range visualization with pan/zoom (OpenCV-powered False Color).
-   **Left Toolbar (Expanded):** 100px wide area containing:
    -   **Tools:** Pointer, Magnifier, Selection Box, Zoom In/Out.
    -   **Unified Range Control:** A vertical widget combining the Colormap Legend (Gradient) with a Range Slider and SpinBoxes for precise thresholding.
-   **Right Sidebar:** Controls for "Interactive Filter Stack" (Pedestal, Gaussian) and "Cluster Extraction".
-   **Menu Bar:** Global "File" and "View" menus for file operations and mode switching.

### 2. Historical Event Analysis (Live Mode)
-   **Event Browser:** Grid of event thumbnails with Metadata Badges (Type, Confidence).
-   **Live Indicator:** Visual pulse showing connection to Redis pipeline signals.
-   **Query Controls:** Filters for Date, Classification Type, and Confidence.
-   **Detail View:** Larger rendering of selected event with colormap and stats.

## Interaction Patterns
-   **Non-Destructive Filtering:** Filters apply to the display pipeline, not the raw data.
-   **Lazy Loading:** Mosaic thumbnails load first; full float data loads only on selection.
-   **Select & Curate:** Click-to-select cluster -> "Export for Training" action.
-   **Unified Thresholding:** Adjusting the range slider updates both the Main View and the Mosaic Thumbnails instantly.

## Accessibility / UX Goals
-   **Visual Distinction:** Use of Colormaps (Viridis/Jet) to distinguish energy levels in HDR data.
-   **Visibility:** "Logarithmic" scaling option for thumbnails to ensure faint particle tracks are visible against noise.
-   **Feedback:** Progress indicators for async operations (clustering).
-   **Precision:** Editable SpinBoxes for thresholding to handle the large dynamic range (0-1M keV) where sliders are too coarse.
