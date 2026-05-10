_Owner: OSU Visualization Team | Last updated: 2026-01-09 | Status: Draft_

# Glossary

## Purpose
Project-specific terms and abbreviations.

| Term | Meaning |
|------|---------|
| **ADU (Analog-Digital Unit)** | The raw arbitrary value each pixel has in an HDU |
| **Annotation Overlay** | A zero-fill, colored-border rectangle drawn on the HUD layer to annotate a region of scientific interest on the FITS image. Represented by the `AnnotationOverlay` domain class (`common/AnnotationOverlay.py`) whose primary property is a `BoundingBox` in source-scene (FITS pixel) coordinates. Additional display fields (label, per-overlay color, confidence) may be added to `AnnotationOverlay` without changing the HUD API. First consumer: cluster selection highlighting (issue #152). |
| **Asynchronous Execution** | Running long tasks (image processing) in background threads to keep the UI responsive. |
| **CCD (Charge-Coupled Device)** | High-precision imaging sensor converting particle energy into pixel charge. |
| **Classification** | Assigning a label (e.g., "tritium", "muon") to an event using ML models. |
| **Cluster / Event** | A connected group of pixels above a noise threshold, treated as a single particle interaction. |
| **Cluster Card** | Per-cluster PNG produced by the export pipeline: plot panel, colorbar, metadata panel, and title for one cluster. Packaged under `cluster_cards/<id>.png` inside the export zip. |
| **Compton Electron** | Background event from gamma ray scattering, producing a "squiggly" track. |
| **Connected Components** | "Classical" algorithm finding contiguous regions of pixels sharing a property. |
| **Data Curation** | Manual review and labeling of events to create training datasets. |
| **FITS** | Flexible Image Transport System; standard format for the raw CCD data. |
| **HDBSCAN** | Hierarchical Density-Based Spatial Clustering; used for discovery in noisy data. |
| **HDU (Header/Data Unit)** | Block in a FITS file; typically represents a distinct CCD exposure/quadrant. |
| **HDR (High-Dynamic-Range)** | Floating-point pixel values representing a wide spectrum of energy (vs 8-bit images). |
| **Ingress** | The process of receiving raw FITS files into the automated analysis workflow. |
| **LUT (Lookup Table)** | A precomputed 256×3 uint8 array mapping a normalized scalar in `[0, 1]` to an RGB colour, used to colourise cluster heatmaps and histogram bars without invoking a full plotting library. |
| **Model Drift** | Degradation of ML performance over time as live data diverges from training data. |
| **Mosaic View** | UI pattern displaying multiple HDUs (quadrants) simultaneously. |
| **MVVM** | Model-View-ViewModel; design pattern separating UI from logic and data. |
| **Pedestal Subtraction** | Removing baseline noise (bias frame) from raw data. |
| **Segmentation** | Partitioning an image into segments to identify individual events. |
| **Signal/Slot** | Qt communication mechanism for handling user interactions and async results. |


