_Owner: OSU Visualization Team | Last updated: 2026-01-09 | Status: Draft_

# Requirements & Scope

> Key project requirements, scope, and risks.

## Condensed requirements

### Functional requirements
1.  **Interactive Raw Data Analysis:** Load FITS files, navigate HDU mosaics, apply non-destructive filters (pedestal, Gaussian), and perform asynchronous clustering.
2.  **Historical Event Analysis:** Query classified events from the database, view thumbnails/metadata, and generate statistical plots.
3.  **Unattended Pipeline:** Watch for new files, segment images, classify events using ML models, and persist results to MySQL.
4.  **Configuration Management:** Centralized settings (Redis/DB) for all services with schema validation and versioning.
5.  **Results Export:** Export event lists, summaries, and plots to CSV/PNG/SVG.

### Non-functional requirements (metrics)
-   **Responsiveness:** GUI must remain fluid (non-blocking) during heavy processing (clustering/loading) using worker threads.
-   **Latency:** Live Mode updates should occur near real-time via Redis signals.
-   **Modularity:** Distinct separation between GUI, Pipeline, and Persistence services.
-   **Compatibility:** Must handle FITS format and integrate with existing LBNL `CCDData` structures.

## Key user stories
-   As a **Scientist**, I want to **apply image filters to raw CCD data**, so that I can **visually identify faint particle tracks that the automated model might miss**.
-   As a **Lab Operator**, I want **the system to process new files automatically in the background**, so that I can **monitor radiation levels in real-time without manual intervention**.
-   As a **Researcher**, I want to **curate and export specific event clusters**, so that I can **retrain the machine learning models to correct for drift**.

## Scope

### In-scope (this term)
-   **Desktop GUI Client:** Python/PySide6 application with Analysis and Historical views.
-   **Unattended Pipeline:** Background service for ingestion and classification.
-   **Persistence Layer:** MySQL database and Redis for signaling.
-   **Configuration Service:** Management of system-wide parameters.

### Out-of-scope
-   Internal implementation or training of the underlying Machine Learning models (provided by LBNL).
-   Justification of the scientific motivations for tritium detection.
-   Operation of the physical CCD hardware (data is consumed via file interface).

## Project risks (high-level)
-   **Data Volume:** High rate of FITS generation filling storage (Mitigation: Data lifecycle/pruning).
-   **Model Drift:** ML accuracy degrading over time (Mitigation: Human-in-the-loop curation).
-   **Dependency Changes:** Changes to LBNL's core `CCDData` class (Mitigation: Integration tests/Pinning).


