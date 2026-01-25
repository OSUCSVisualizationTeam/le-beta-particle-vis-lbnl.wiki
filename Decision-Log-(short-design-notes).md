_Owner: OSU Visualization Team | Last updated: 2026-01-25 | Status: Draft_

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

### **Date:** 2026-01-18
  1. Testing Strategy: "Headless" Logic Over GUI Testing
   * Decision: We explicitly chose not to test UI components (Widgets) or use QTest/xvfb in the Continuous Integration (CI) environment.
   * Reasoning: Testing code that requires a display server (like X11) makes the CI pipeline heavy, slow, and prone to flakiness. By decoupling logic from the GUI, we ensure the
     build remains fast and reliable.

  2. ViewModel Architecture: Pure Python vs. QObject
   * Decision: We refactored RawDataViewModel to be a pure Python class instead of inheriting from QObject. We replaced Qt Signals with a lightweight Python callback/observer
     pattern.
   * Reasoning: Inheriting from QObject or using QPixmap creates a hard dependency on the Qt Event Loop and system graphics libraries. This caused segmentation faults in the CI
     environment. Making the ViewModel "pure" allows us to unit test the business logic (state management, file loading) without instantiating a QApplication.

  3. Data Ingestion: Custom Model vs. Lab's CCDData
   * Decision: We stuck with our custom CCDCaptureModel for raw data ingestion instead of reusing the lab's mlccd_models.CCDData class.
   * Reasoning: Our investigation revealed that the lab's CCDData class is strictly designed for processed training data (.h5 or .pkl) and explicitly errors out on FITS files. We
     need a dedicated loader for the raw microscope output.

  4. Visualization Strategy: Interface Delegation
   * Decision: We created an abstract interface Fits2QPixmapConverter and a temporary NoOpConverter instead of implementing the full OpenCV logic immediately.
   * Reasoning: This separates the responsibility of "how to display data" from "managing the data." It also honors the team boundaries (this task is assigned to Nick) while
     allowing us to build the rest of the application shell without blocking.

  5. Configuration: Interface-First
   * Decision: We implemented a ConfigurationService interface (and a Mock) rather than hardcoding values or waiting for the full Redis implementation.
   * Reasoning: This enforces the "Single Source of Truth" principle immediately. It prevents technical debt (magic numbers scattered in code) and ensures the application is ready
     for the real Configuration Manager drop-in later without refactoring.

  6. Internationalization (i18n)
   * Decision: We wrapped all user-facing strings in self.tr().
   * Reasoning: While not an immediate requirement, doing this during initial development ("The Qt Way") costs almost nothing and avoids a massive, error-prone "string hunt"
     refactor in the future if the lab requires multi-language support.

  7. Layout & Navigation
   * Decision: We moved the "Open File" control from the specific View to a global Menu Bar in MainWindow.
   * Reasoning: This adheres to standard desktop application UX patterns. Global actions (like opening a file) belong in the application shell, while the Views should focus on
     displaying and manipulating that loaded data.

### **Date:** 2026-01-25
  1. Python Version Normalization
   * Decision: Adopt Python 3.10 as the project-wide standard.
   * Reasoning: Normalizing to Python 3.10 aligns the development environment with LBNL's codebase and ensures full compatibility with their provided libraries (e.g., `mlccd_models`). This standard is reflected in the updated `environment.yml` and the GitHub actions workflow.

