# Demo Scripts

## Purpose
Step-by-step flows for sprint demos and the final presentation; double as acceptance tests.

## Sprint Demo 1 — Basic FITS Visualization
**Goal:** Demonstrate FITS loading and basic visualization.

### Steps
1.  **Launch Application:** Run the desktop client (`python run_app.py`).
2.  **Load File:** Select a `.fits` file via `File -> Open...`.
3.  **Verify Mosaic:** Confirm that valid quadrants (extensions) appear in the top thumbnail strip.
4.  **Inspect:** Click a thumbnail. Verify the main canvas displays the corresponding image.
5.  **Adjust Levels:** Use the `VerticalRangeControl` in the left toolbar to adjust min/max keV levels. Verify "clamping" behavior (brightest pixels stay bright when threshold is lowered).

### Acceptance checks
- [ ] Application starts without errors.
- [ ] FITS headers are parsed correctly.
- [ ] Image renders with correct colormap (default: viridis).

---

## Sprint Demo 2 — High-Precision Analysis Tools
**Goal:** Showcase pixel-perfect inspection, ROI selection, and UI mode management.

### Steps
1.  **Load High-Resolution Data:** Open a FITS file with known particle tracks.
2.  **Navigate & Zoom:**
    - Use the **Pointer Tool** (Left Toolbar) to pan around the image.
    - Use the **Zoom Controls** (+ / - / 1x) to navigate to a specific cluster.
    - Observe the **Status Bar** at the bottom for real-time `X, Y, Value (keV)` readouts under the cursor.
3.  **High-Precision Inspection:**
    - Activate the **Magnifier Tool**.
    - Move the magnifier over a particle track.
    - Use **Arrow Keys** to nudge the magnifier pixel-by-pixel for perfect centering.
    - Use the **Scroll Wheel** or **+/- Keys** to adjust magnification.
    - Read the `Min/Max/Central` keV values in the overlay (calculated using the physics conversion factor).
4.  **ROI Definition:**
    - Activate the **Box Select Tool**.
    - Click and drag to draw a rectangle around a region of interest.
    - Verify the **Size Label** (e.g., `150 x 12`) appears correctly below the selection.
5.  **Mode Management (Placeholder Logic):**
    - Switch to the **Historical Analysis** tab.
    - Go to `View -> Switch to Live Mode`.
    - Verify the UI updates its state with a "LIVE MONITORING" indicator (Note: This is currently a UI placeholder for the future Redis integration).

### Acceptance checks
- [ ] Magnifier provides single-pixel movement precision via keyboard.
- [ ] Magnifier readout matches raw data keV values.
- [ ] Box selection allows defining precise rectangular regions with size feedback.
- [ ] Vertical Range Control provides fine-grained thresholding via SpinBoxes.
- [ ] UI remains responsive during background rendering operations.
