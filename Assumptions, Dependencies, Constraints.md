_Owner: OSU Visualization Team | Last updated: 2026-01-09 | Status: Draft_

# Assumptions, Dependencies, Constraints

## Dependencies

### System Software
-   **Python 3:** Core language.
-   **PySide6:** GUI framework (LGPL licensed).
-   **NumPy:** Numerical calculations.
-   **AstroPy:** FITS file parsing.
-   **Pandas:** Tabular data handling.
-   **PyQtGraph:** Interactive plotting.
-   **Matplotlib:** Static plot export.
-   **OpenCV:** High-performance visualization/rendering.
-   **MySQL & PyMySQL:** Database and client.
-   **Redis:** Cache and Pub/Sub signaling.
-   **Docker:** Containerization for backend services.

### Data
-   **Raw Data:** FITS Format (approx 27MB/file).
-   **ML Models:** Pre-trained Keras models.

## Constraints
-   **Licensing:** Use PySide6 instead of PyQt6 to avoid GPL copyleft (allows proprietary linking).
-   **Hardware:**
    -   GUI must run on standard Desktop/Laptop (Win/Mac/Linux).
    -   Pipeline designed for Linux Server (optional GPU).
-   **Compatibility:** Must maintain `CCDData` class contract to interface with existing LBNL research code.


