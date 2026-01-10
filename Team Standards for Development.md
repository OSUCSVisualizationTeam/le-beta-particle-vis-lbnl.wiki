_Owner: OSU Visualization Team | Last updated: 2026-01-09 | Status: Draft_

# Team Standards for Development

## Coding Standards
-   **Language:** Python 3.
-   **Framework:** PySide6 (LGPL) for GUI.
-   **Architecture:** Model-View-ViewModel (MVVM) pattern to separate logic from UI.
-   **Data Structures:** Inherit from LBNL's `CCDData` class for data models.
-   **Style:** Follow standard Python PEP-8 conventions (implied).

## Testing Plan
-   **Unit Testing:** Each module/class tested in isolation.
-   **Integration Testing:** Verify GUI, Pipeline, and Persistence Service interaction.
-   **UAT:** LBNL stakeholders validate scientific accuracy.

## CI/CD & Deployment
-   **Pipeline:** Backend services (Ingress/Processing) dockerized for consistency.
-   **Packaging:** Desktop GUI packaged as standalone application (e.g., PyInstaller).


