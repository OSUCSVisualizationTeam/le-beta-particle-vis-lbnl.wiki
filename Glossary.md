_Owner: OSU Visualization Team | Last updated: 2026-01-09 | Status: Draft_

# Glossary

## Purpose
Project-specific terms and abbreviations.

| Term | Meaning |
|------|---------|
| **ADU (Analog-Digital Unit)** | The raw arbitrary value each pixel has in an HDU |
| **Asynchronous Execution** | Running long tasks (image processing) in background threads to keep the UI responsive. |
| **CCD (Charge-Coupled Device)** | High-precision imaging sensor converting particle energy into pixel charge. |
| **Classification** | Assigning a label (e.g., "tritium", "muon") to an event using ML models. |
| **Cluster / Event** | A connected group of pixels above a noise threshold, treated as a single particle interaction. |
| **Compton Electron** | Background event from gamma ray scattering, producing a "squiggly" track. |
| **Connected Components** | "Classical" algorithm finding contiguous regions of pixels sharing a property. |
| **Data Curation** | Manual review and labeling of events to create training datasets. |
| **FITS** | Flexible Image Transport System; standard format for the raw CCD data. |
| **HDBSCAN** | Hierarchical Density-Based Spatial Clustering; used for discovery in noisy data. |
| **HDU (Header/Data Unit)** | Block in a FITS file; typically represents a distinct CCD exposure/quadrant. |
| **HDR (High-Dynamic-Range)** | Floating-point pixel values representing a wide spectrum of energy (vs 8-bit images). |
| **Ingress** | The process of receiving raw FITS files into the automated analysis workflow. |
| **Model Drift** | Degradation of ML performance over time as live data diverges from training data. |
| **Mosaic View** | UI pattern displaying multiple HDUs (quadrants) simultaneously. |
| **MVVM** | Model-View-ViewModel; design pattern separating UI from logic and data. |
| **Pedestal Subtraction** | Removing baseline noise (bias frame) from raw data. |
| **Segmentation** | Partitioning an image into segments to identify individual events. |
| **Signal/Slot** | Qt communication mechanism for handling user interactions and async results. |


