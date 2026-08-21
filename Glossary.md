_Owner: OSU Visualization Team | Last updated: 2026-05-10 | Status: Draft_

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
| **CNN / NRG / BDT Classifiers** | The three per-cluster tritium classifiers backing [Classification Design](Classification-Design): CNN is a raw-pixel Keras model; NRG is an Energy-Flow (Particle Flow Network) model over per-pixel energy+position point clouds — "energy-based," per `Cluster.py`'s own docstring; BDT is a `sklearn.GradientBoostingClassifier` over `[clusterEnergy, sigmaX, sigmaY]`, explicitly *not* a reproduction of a lab model since `mlccd_models` ships no boosted-tree implementation. |
| **Classifier Backend** | The config-selected (`classifier:service_backend`) implementation swapped via `ClassifierServiceFactory`: `mock` (randomized scores) vs `lbnl_tritium` (real inference). |
| **Meta Sidecar (`*.meta.json`)** | Companion file shipped alongside a trained classifier weights artifact, recording the exact training-time preprocessing parameters so inference reconstructs identical preprocessing instead of drifting from what the weights were actually trained with. |
| **Unavailable Model** | A per-model failure state (`ClassifierService.unavailable_models()`) where a model failed to load; classifying a cluster against it returns `score=None` rather than raising, isolating one bad model from the rest of the pipeline. |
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
| **Filter Card** | One row in the [Filter Pipeline Panel](Front-Design-Interactive-Filter-Stack) representing a single filter entry: caption strip (grabber + filter name + enabled toggle + delete) over a body of read-only parameter pills. |
| **Filter Parameter Popover** | Modeless frameless `QFrame` parented to the main window, opened from a parameter-pill click. Hosts the slider+spinbox / spinbox / combobox editor for one parameter and drives live preview via `FilterStackViewModel.set_filter_parameter`. Deliberately not `Qt.Popup` — see [ADR-0007](Architecture-Decision-Records-(ADRs)#ADR-0007). |
| **Filter Pipeline Panel** | The Qt panel hosted in the Vis tab of the Raw Data View's right sidebar — the visible surface of the [Interactive Filter Stack](Front-Design-Interactive-Filter-Stack). Class `FilterPipelinePanelView`. |
| **Filter Registry** | Catalog of available `FilterSpec` instances the Add Filter menu enumerates. First cut: hardcoded `BUILTIN_FILTERS` constant in `common/FilterRegistry.py`. Future: discoverable from a shared library. |
| **Filter Stack** | The ordered list of `FilterStackEntry` instances owned by `FilterStackViewModel`. The render pipeline reads its enabled subset (`active_filters`) at render time. |
| **FilterSpec / ParameterSpec** | Declarative metadata for a filter type and its parameters (`common/FilterSpec.py`). Each filter class exposes its `FilterSpec` as the class attribute `SPEC`. The IFS UI reads `SPEC` to render labels, pick editor widgets, and clamp values — no UI hardcodes per-filter knowledge. |
| **Interactive Filter Stack (IFS)** | The runtime-editable, composable chain of `VizFilter` transformations applied between Scale and Colormap in the Raw Data View render pipeline. See [feature page](Front-Design-Interactive-Filter-Stack). |
| **Mosaic View** | UI pattern displaying multiple HDUs (quadrants) simultaneously. |
| **MVVM** | Model-View-ViewModel; design pattern separating UI from logic and data. |
| **Pedestal Subtraction** | Removing baseline noise (bias frame) from raw data. |
| **Segmentation** | Partitioning an image into segments to identify individual events. |
| **Signal/Slot** | Qt communication mechanism for handling user interactions and async results. |


