_Owner: OSU Visualization Team | Last updated: 2026-01-28 | Status: Draft_

# Release Plan & Notes (milestones/demos)

> For each milestone: what’s new, how to try it, and known issues. Helps you plan demos, communicate change, and track progress over the term.

## Milestones

### Milestone 1: Foundation & Independent Verticals (Sprint 1)
**What’s new**
-   **Configuration Service:** Implementation of Redis-backed configuration with local file persistence. Defines `global`, `pipeline`, and `gui` namespaces.
-   **Database Schema:** MySQL schema deployment for `fits_files` and `clusters` tables.
-   **Unattended Ingress:** File watcher service to detect and log new FITS files.
-   **FITS Loading:** `CCDCaptureModel` implementation using AstroPy to parse multi-HDU files.
-   **GUI Framework:** Main Window shell and "Mosaic View" strip for displaying FITS quadrants.

**How to try it**
1.  Launch the desktop application.
2.  Open a sample multi-HDU FITS file via the File menu.
3.  Verify that the "Mosaic View" correctly parses and displays thumbnails for each valid quadrant.
4.  Check configuration logs to ensure the service is reading from the correct namespace.

**Known issues**
-   No actual image processing or classification logic is active yet.
-   Database connectivity is established but not yet populated with live pipeline data.

### Milestone 2: Processing Logic & Data Visualization (Sprint 2)
**What’s new**
-   **Segmentation:** "Classical Connected Components" algorithm implementation.
-   **Classification:** Integration of Keras ML models to classify detected clusters.
-   **Raw Image View:** Core visualization utilizing OpenCV-to-QPixmap rendering (with Zoom/Pan).
-   **Historical Interface:** Grid view and sidebar for querying and displaying database results.
-   **Async Infrastructure:** Worker threads to prevent GUI freezing during heavy loads.

**How to try it**
1.  Place a FITS file into the watched ingress directory.
2.  Verify in the database (or logs) that the pipeline segmented and classified the file.
3.  In the GUI, load a raw file and inspect the High-Dynamic-Range image in the main view.
4.  Open the Historical View and verify that the grid populates with the mocked or processed data.

**Known issues**
-   "Live Mode" auto-refresh is not yet connected (requires Sprint 3 integration).
-   Advanced custom filters are not yet available in the UI.

### Milestone 3: Final "Alpha" Release (Sprint 3)
**What’s new**
-   **Live Monitoring:** Full integration of Redis "Completion Signals" to auto-refresh the Historical Dashboard.
-   **Results Export:** Service to export event lists to CSV and plots/thumbnails to PNG.
-   **Curation API:** Backend API to receive specific Cluster IDs for future model retraining.
-   **Interactive Filter Controls:** UI sliders and toggles for the filter stack (e.g., Pedestal, Gaussian).

**How to try it**
1.  Open **View > Live Mode** (or press `Ctrl+Shift+S`) to view incoming classified clusters as they arrive.
2.  Drop a new FITS file into the ingress folder.
3.  Observe the Live Mode display update with newly classified clusters.
4.  Return to the main window and select an interesting event cluster, then use the "Export" feature to save its data.

**Known issues**
-   **No Retraining GUI:** The interface for model retraining is API-only; no graphical controls exist yet.
-   **Local Only:** Deployment is restricted to local execution (client/server on same machine/LAN).
-   **No Auth:** User authentication and RBAC are excluded from this release.

## Demo readiness checklist (per milestone)
- [ ] Tests passing
- [ ] Demo script updated: [Demo Scripts](<Demo Scripts>)
- [ ] Release notes updated: [Release Notes / Changelog](<Release Notes - Changelog>)