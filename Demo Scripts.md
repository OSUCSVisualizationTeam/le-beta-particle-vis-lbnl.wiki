# Demo Scripts

## Purpose
Step-by-step flows for sprint demos and the final presentation; double as acceptance tests.

## Sprint demo — Phase II Start
**Goal:** Demonstrate FITS loading and basic visualization.

### Steps
1.  **Launch Application:** Run the desktop client.
2.  **Load File:** Select `sample_data.fits` via the File Menu.
3.  **Verify Mosaic:** Confirm that valid quadrants (extensions) appear in the top strip.
4.  **Inspect:** Click Quadrant 0. Verify the main canvas displays the image.
5.  **Adjust Levels:** Drag the histogram slider to adjust min/max levels. Verify "clamping" behavior (brightest pixels stay bright).

### Acceptance checks
- [ ] Application starts without errors.
- [ ] FITS headers are parsed correctly.
- [ ] Image renders with correct colormap (default: viridis).