_Owner: OSU Visualization Team | Last updated: 2026-01-09 | Status: Draft_

# Data Model & Schemas

## Entities (Event Persistence Service)

The MySQL database connects real-time processing with historical analysis.

### `fits_files`
Stores raw file metadata.
-   **date:** Date of retrieval.
-   **filename:** Filename of FITS 
-   **data:** Raw binary data (or path/header if size constrained).
-   **exposureTime:** Duration of CCD exposure (from EXPTIME header).

### `clusters`
Stores isolated event data.
-   **fitsFile:** FK reference to source file.
-   **hduID:** HDU that cluster is in
-   **data:** Binary blob of the pixel energy array (numpy save).
-   **box_top:** Top coordinate of bounding box around cluster.
-   **box_left:** Left coordinate of bounding box around cluster.
-   **box_bottom:** Bottom coordinate of bounding box around cluster.
-   **box_right:** Right coordinate of bounding box around cluster.
-   **totalEnergy:** Sum of pixel values.
-   **sigmaX / sigmaY:** Standard deviation of energy distribution.
-   **classification:** Classification of cluster
-   **pixelCount:** Total number of pixels in the cluster.

## Configuration Schema
Configuration uses a hierarchical namespace key-value structure, validated by JSON Schema.

-   **global:** (e.g., `global:db:connection_string`, `global:physics:kev_conversion`)
-   **pipeline:** (Settings for unattended processing)
-   **gui:** (e.g., `gui:raw_analysis:default_colormap`, `gui:export:default_path`)
-   **eps:** EPS endpoints

## Core Object Model
-   **CCDData:** The foundational class from LBNL codebase.
-   **CCDCaptureModel:** GUI-specific subclass supporting lazy loading and MVVM binding.


