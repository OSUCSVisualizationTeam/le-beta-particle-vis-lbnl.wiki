_Owner: OSU Visualization Team | Last updated: 2026-01-09 | Status: Draft_

# System Design (with diagrams)

> The big picture: main parts, how they talk, data flow, key assumptions.

## Big picture

The system is a modular, service-oriented desktop application separating automated data processing from interactive analysis.

### Components
-   **Interactive Raw Data Analysis Application:** Desktop GUI for manual discovery, filtering, and FITS inspection.
-   **Historical Event Analysis Application:** Desktop GUI for monitoring live results and querying the database.
-   **Unattended Ingress & Processing Pipeline:** Background service that detects, segments, and classifies new FITS files.
-   **Event Persistence Service:** MySQL database storing classified events and raw data references.
-   **Configuration Management:** Redis/MySQL service for centralized, schema-validated settings.
-   **Results Export & Reporting:** Shared service for generating CSV/Plots.

### Data Flow

#### 1. Unattended Path (High-Precision & Notification)
1.  **Ingress:** Pipeline detects new FITS file.
2.  **Process:** Segmentation (Clustering) -> ML Classification.
3.  **Persist:** Results written to MySQL.
4.  **Signal:** Pipeline publishes "Completion Signal" (Event ID) to Redis.
5.  **Monitor:** GUI (Live Mode) receives signal, fetches data from MySQL, and updates dashboard.

#### 2. Interactive Path (Human-in-the-Loop)
1.  **Load:** User opens raw FITS file in GUI.
2.  **Explore:** User navigates Mosaic View and applies non-destructive Filter Stack.
3.  **Analyze:** User runs asynchronous clustering on ROI.
4.  **Curate:** User inspects cluster, verifies label, and exports to Model Management service.

## Communication Architecture
-   **Data Coupling (MySQL):** GUI and Pipeline share a Data Contract via the database.
-   **Signal Coupling (Redis Pub/Sub):** "Fire and forget" notifications for real-time updates.
-   **Configuration Coupling:** Unified hierarchical key structure (Global, Pipeline, GUI).

## Diagram

![System Architecture](architecture_uml.png)

## Key assumptions
-   **Data Contract:** `CCDData` class (from LBNL) is the standard for data structures.
-   **Hardware:** Pipeline DB runs on a server (Linux); GUI runs on a standard desktop (Mac/Win/Linux); Ingress Polling runs behind application.
-   **Network:** GUI has connectivity to Redis and MySQL services.


