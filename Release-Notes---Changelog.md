_Owner: OSU Visualization Team | Last updated: 2026-01-27 | Status: Draft_

# Release Notes / Changelog

## Entries
### Phase I — Fall 2025 (Completed)
-   **Highlights:**
    -   Completed technology spikes (OpenCV, PySide6).
    -   Prototyped `CCDCaptureModel` and `CCDCaptureWidget` for HDR FITS rendering.
    -   Finalized System Architecture and Design Document.
    -   Established data compatibility with LBNL `CCDData`.

### Phase II — Winter 2026 (In Progress)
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