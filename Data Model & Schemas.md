_Owner: OSU Visualization Team | Last updated: 2026-01-09 | Status: Draft_

# Data Model & Schemas

## Entities (Event Persistence Service)

The MySQL database connects real-time processing with historical analysis.

### `fits_files`
Stores raw file metadata.
-   **date:** Date of retrieval.
-   **data:** Raw binary data (or path/header if size constrained).
-   **exposureTime:** Duration of CCD exposure (from EXPTIME header).

### `clusters`
Stores isolated event data.
-   **fitsFile:** FK reference to source file.
-   **data:** Binary blob of the pixel energy array (numpy save).
-   **totalEnergy:** Sum of pixel values.
-   **sigmaX / sigmaY:** Standard deviation of energy distribution.
-   **classificationCNN:** Confidence score from CNN model.
-   **classificationNRG:** Confidence score from Energyflow model.
-   **classificationBDT:** Confidence score from Boosted Decision Tree.

### `tritium_candidates`
High-confidence subset (e.g., > 0.75 probability).
-   **clusterID:** FK reference to `clusters`.

## Configuration Schema
Configuration uses a hierarchical namespace key-value structure, validated by JSON Schema.

-   **global:** (e.g., `global:db:connection_string`, `global:redis:host`)
-   **pipeline:** (Settings for unattended processing)
-   **gui:** (e.g., `gui:raw_analysis:default_colormap`, `gui:export:default_path`)

## Core Object Model
-   **CCDData:** The foundational class from LBNL codebase.
-   **CCDCaptureModel:** GUI-specific subclass supporting lazy loading and MVVM binding.


