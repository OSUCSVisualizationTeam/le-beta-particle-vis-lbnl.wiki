_Owner: OSU Visualization Team | Last updated: 2026-01-09 | Status: Draft_

# Decision Log (short design notes)

## Decision entries

### **Date:** 2025-10-22 (approx)
-   **Question:** Which GUI framework to use?
-   **Options considered:** A) PyQt6, B) PySide6
-   **Decision:** PySide6
-   **Why:** PySide6 is licensed under LGPL, allowing dynamic linking in proprietary applications without copyleft constraints (unlike PyQt6's GPL). This gives LBNL flexibility.

### **Date:** 2025-11-23
-   **Question:** How to handle heavy processing (clustering) in the GUI?
-   **Options considered:** A) Run in main thread, B) Separate process, C) Asynchronous Worker Threads
-   **Decision:** Asynchronous Worker Threads
-   **Why:** Ensures the UI remains fluid and responsive ("Human-in-the-loop") while expensive algorithms run.

### **Date:** 2025-11-23
-   **Question:** How to couple the GUI and Unattended Pipeline?
-   **Options considered:** A) Direct API calls, B) Shared Database + Redis Signals
-   **Decision:** Shared Database + Redis Pub/Sub ("Signal Coupling")
-   **Why:** Decouples the high-uptime ingestion from the human-driven analysis. Allows the pipeline to "fire and forget" notifications; GUI failure doesn't block ingestion.

### **Date:** 2025-11-23
-   **Question:** How to store configuration?
-   **Decision:** Hybrid: Redis (Cache/Notify) + MySQL/File (Durable)
-   **Why:** Combines the low latency required for real-time processing with the auditability and persistence required for scientific reproducibility.


