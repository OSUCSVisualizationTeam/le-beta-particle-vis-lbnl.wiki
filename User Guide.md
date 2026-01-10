_Owner: OSU Visualization Team | Last updated: 2026-01-09 | Status: Draft_

# User Guide

## Key Workflows

### 1. Interactive Raw Data Analysis
This mode is for deep, manual inspection of FITS files.
-   **Loading:** Open a FITS file. The **Mosaic View** will show thumbnails of all quadrants.
-   **Navigation:** Click a thumbnail to view the full HDR image. Pan and zoom to inspect details.
-   **Filtering:** Use the **Interactive Filter Stack** to apply Pedestal Subtraction or Gaussian Blur. These are non-destructive (visual only).
-   **Discovery:** Draw a box around a region and run **HDBSCAN** or **Connected Components** to find clusters asynchronously.
-   **Curation:** Click a cluster to inspect its stats (Energy, Sigma). Click "Export" to save it for model training.

### 2. Historical Event Analysis (Live Mode)
This mode monitors the unattended pipeline.
-   **Live Toggle:** Switch "Live Mode" ON to auto-refresh when new events are detected.
-   **Event Browser:** View a grid of recent events with classification badges (e.g., Tritium, Muon).
-   **Querying:** Use filters to find events by Date Range or Confidence Score.
-   **Analysis:** Select an event to see the detailed heatmap. Export summary plots to CSV/PNG.


