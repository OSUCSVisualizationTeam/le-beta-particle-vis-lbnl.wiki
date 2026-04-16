_Owner: OSU Visualization Team | Last updated: 2026-01-25 | Status: Accepted_

# Architecture Decision Records (ADRs)

- **ADR ID:** ADR-0001
- **Date:** 2026-01-25
- **Owner:** Juan Guerrero
- **Context:** The initial design placed a horizontal range slider in the Right Sidebar for thresholding. This sidebar is narrow (~300px), providing insufficient physical resolution for high-dynamic-range data (0-1M keV). Additionally, the Colormap Legend was separated from the control, wasting space and disconnecting the visual reference from the interaction.
- **Decision:** We will consolidate the Range Slider and Colormap Legend into a **Unified Vertical Control** in the **Left Toolbar**. The Left Toolbar width will increase to 100px. The control will feature editable SpinBoxes at the top/bottom for precision, flanking a vertical gradient bar with overlaid slider handles.
- **Consequences:** 
    *   **Pros:** Significantly improved slider precision (longer track), better UX by visually linking color to value, and freed-up space in the Right Sidebar.
    *   **Cons:** Reduces horizontal image space by 50px (negligible). Requires implementing a custom composite widget.
-------------------------------------------------------------------------------------------------------------------------------------------
- **ADR ID:** ADR-0002
- **Date:** 2026-01-31
- **Owner:** Troy Rice
- **Context:** The initial configuration service design had a database connection string, but no values for username or password. It also did not include a pipeline configuration value for the directory or location to poll for new files generated.
- **Decision:** We will add in three keys to the configuration service, global:db:username, global:db:password, and pipeline:ingress:polling_location to allow for easily configurable values for each documented in the wiki. 
- **Consequences:** 
    *   **Pros:** Ease of modification and retrievability of key database login values and ingress pipeline polling locations. 
    *   **Cons:** Added security functionality needed to protect database login and details. 
-------------------------------------------------------------------------------------------------------------------------------------------
- **ADR ID:** ADR-0003
- **Date:** 2026-02-12
- **Owner:** Juan Guerrero
- **Context:** Issue #42 suggested using arrow keys for adjusting magnification factor. However, during implementation, it was determined that "pixel-perfect inspection" (the tool's primary goal) is difficult using only mouse movement, especially for high-resolution CCD data where single-pixel precision is required to read specific keV values.
- **Decision:**
    - **Arrow Keys:** Reassigned to **Fine Positioning (Nudging)**. Each press moves the magnifier center by one raw pixel (configurable via `magnifier_move_step`).
    - **Magnification Factor:** Exclusively controlled by the **Scroll Wheel** and **+/- keys**.
    - **On-Screen Hints:** Added an optional overlay within the magnifier to display these shortcuts, ensuring discoverability without requiring external documentation.
- **Consequences:**
    - **Pros:** Users can precisely target a single pixel for energy analysis; significantly improved precision compared to mouse-only movement.
    - **Cons:** Deviates from the initial ticket's suggested mapping for arrow keys.
-------------------------------------------------------------------------------------------------------------------------------------------
- **ADR ID:** ADR-0004
- **Date:** 2026-04-12
- **Owner:** Juan Guerrero
- **Context:** The Live Mode screensaver (Issue #34) requires smooth displacement animation for ~1000 thumbnail cells arranged in a snake-path grid. Two approaches were evaluated: (1) Manim — a professional mathematical animation engine; (2) PySide6's built-in `QPropertyAnimation` + `QParallelAnimationGroup`.
- **Decision:** Use PySide6 native animation (`QPropertyAnimation` on each cell's `pos` property, grouped in `QParallelAnimationGroup` with `QEasingCurve.InOutQuad`). Duration is configurable via `gui:livemode:animation_duration_ms` (default 400ms, max 1000ms).
- **Rejected Alternative:** Manim is a heavyweight dependency (~350MB installed footprint including LaTeX, Cairo, and FFmpeg). It renders to video frames, not interactive Qt widgets, and would require a custom `QThread`-based frame delivery pipeline to display inside the application. This adds significant complexity for an animation that is fundamentally a simple position shift of existing widgets.
- **Consequences:**
    - **Pros:** Zero new dependencies; integrates directly with the Qt event loop; smooth easing curves provided out of the box; configurable duration; animation can be stopped/started cleanly during the screensaver lifecycle.
    - **Cons:** No physics-based or GPU-accelerated effects. Acceptable for ~38px cells at 400ms duration. If future requirements call for particle trails or 3D effects, revisit with `QOpenGLWidget`.