_Owner: OSU Visualization Team | Last updated: 2026-08-26 | Status: Draft_

# Release Notes / Changelog

## Entries
### Phase I — Fall 2025 (Completed)
-   **Highlights:**
    -   Completed technology spikes (OpenCV, PySide6).
    -   Prototyped `CCDCaptureModel` and `CCDCaptureWidget` for HDR FITS rendering.
    -   Finalized System Architecture and Design Document.
    -   Established data compatibility with LBNL `CCDData`.

### Phase II — Winter 2026 (Completed)
-   **Application Shell & Architecture:**
    -   Implemented the main PySide6 desktop application shell (`MainWindow`) following a strict **MVVM (Model-View-ViewModel)** architecture.
    -   Enforced "Pure Python" ViewModels to enable robust headless unit testing without display server dependencies.
    -   Introduced `ConfigurationService` to centrally manage system constants (e.g., keV conversion factors, default paths).

-   **Raw Data Analysis:**
    -   **Mosaic View:** Implemented a horizontal thumbnail strip for navigating multi-HDU FITS files. Features include auto-scaling for visibility and support for variable aspect-ratio sensors.
    -   **Visualization Pipeline:** Integrated `OpenCV` to render High-Dynamic-Range (HDR) data as false-color heatmaps (Viridis, Jet, etc.).
    -   **Refactoring:** Standardized image conversion logic into a modular `fitsconverters` package with a 5-step pipeline (Clip -> Scale -> Normalize -> Colorize -> Pixmap).

-   **Documentation & Process:**
    -   Added `ConfigurationKeys.md` registry.
    -   Established Architecture Decision Records (ADR-001: Unified Range Control).
    -   Updated CI workflows to support Python 3.10 and headless execution.

-   **Upstream Contributions:**
    -   Submitted [MR #10](https://gitlab.com/lbl-anp/mlccd/mlccd_models/-/merge_requests/10) to LBNL's `mlccd_models` repository to resolve circular imports and fix missing dependencies (`pandas`, `h5py`, `energyflow`, etc.), improving stability for downstream consumers.

### Phase III — Summer 2026 (Completed)
-   **Tritium Classification:**
    -   Added `LBNLTritiumClassifierService` with CNN, NRG, and BDT model backends, selectable via configuration.
    -   Clusters are now classified at FITS ingestion time and stored with real per-model classification scores (previously stored as `NULL`).
    -   The classifier service instance is shared and pre-warmed at startup instead of being constructed per-request in Raw Data Analysis.

-   **Stability:**
    -   Fixed cross-thread Qt crashes affecting Live Mode and Historical thumbnail loading.
    -   Routed `EventRepository` async callbacks through an injectable dispatcher to correct thread marshaling.
    -   Fixed a Windows-only `ipc://` transport fallback issue in ZMQ startup.
    -   Fixed a permanent ingestion hang caused by truncated file reads on slow writes.

-   **Startup Readiness:**
    -   The splash screen now gates on a real Event Persistence Service (EPS) readiness broadcast over a dedicated status channel, rather than assuming immediate availability.

-   **Historical & Raw Data Analysis:**
    -   Added persistent cluster annotations in Raw Data Analysis (#69).
    -   Enabled batched, parallel cluster storage during FITS ingestion for large datasets.
    -   Lifted the time-window restriction on Historical export, enabling unbounded/paginated export.
    -   Indexed cluster filter columns and stabilized retrieval ordering for large result sets.

-   **Infrastructure:**
    -   Retired conda entirely; the project now standardizes on UV for environment and dependency management.
    -   Completed the QSS theming migration for the Historical, Live Mode, and Raw Data Analysis views.