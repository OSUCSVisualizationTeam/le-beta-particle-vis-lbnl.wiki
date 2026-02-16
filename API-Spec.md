_Owner: OSU Visualization Team | Last updated: 2026-01-09 | Status: Draft_

# API Spec

## Configuration Service
Centralized REST API for managing system parameters.

### `GET /config/{namespace}/{key}`
-   **Purpose:** Retrieve a specific configuration value.
-   **Example:** `GET /config/gui/default_colormap`
-   **Response:** `{"value": "viridis", "version": 12}`

### `PUT /config/{namespace}/{key}`
-   **Purpose:** Update a configuration value (triggers validation and Redis notification).
-   **Request:** `{"value": 1.5}`
-   **Response:** `{"status": "committed", "version": 13}`

## Model & Training Data Management
Internal API for the "Human-in-the-loop" workflow.

### `POST /classifyall`
-   **Purpose:** Send a manually selected cluster array to a specific model for immediate classification.
-   **Request:** `{"id": "CNN", "data": [[...], [...]]}`
-   **Response:** `{"CNN": "0.5", "NRG": 0.85, "BDT": 0.75}`

### `POST /classify`
-   **Purpose:** Send a manually selected cluster array to a specific model for immediate classification.
-   **Request:** `{"model": "CNN", "data": [[...], [...]]}`
-   **Response:** `{"classification": "tritium", "confidence": 0.85}`

### `POST /curate`
-   **Purpose:** Export a verified event to the training dataset.
-   **Request:** `{"cluster_id": 12345, "label": "muon", "notes": "Edge case"}`


