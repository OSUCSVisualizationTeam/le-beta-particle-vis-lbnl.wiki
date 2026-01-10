_Owner: OSU Visualization Team | Last updated: 2026-01-09 | Status: Draft_

# FAQ

## General
**Q:** What is the core goal of this project?
**A:** To create an interactive visual analysis tool (GUI) for raw CCD data, bridging the gap between research code and a real-time operational system.

**Q:** Is there an existing GUI?
**A:** No, the lab currently uses Python scripts and Jupyter notebooks. This project builds the GUI from the ground up.

## Data & Physics
**Q:** What is the data acquisition rate?
**A:** Approx. one 27 MB FITS file every 5-10 minutes.

**Q:** Why do FITS files have negative values?
**A:** "Pedestal subtraction" removes baseline noise; random fluctuations can result in slightly negative pixel values.

**Q:** Should FITS quadrants be stitched?
**A:** No. Treat quadrants (extensions) as independent exposures. Typically only the 0th and 3rd contain valid data.

**Q:** How do we convert raw charge to energy?
**A:** Multiply charge values by `1.02857e-5` to get keV.

## Implementation
**Q:** Does the system require a GPU?
**A:** No. The GUI client runs on standard hardware. GPUs are only used for offline model training.

**Q:** Why use `CCDData` class?
**A:** To ensure compatibility with the Lab's existing analysis codebase. Do not "reinvent the wheel."

**Q:** How should visualization handle out-of-range values?
**A:** Values below min should be filtered; values above max should be "clamped" (displayed as max color), not hidden.


