_Owner: OSU Visualization Team | Last updated: 2026-03-07 | Status: Draft_

# User Guide

> **Alpha Software — Phase 3 (Spring Term 2026)**
> This application is under active development. Some features described in this guide are placeholders or require backend components that may not yet be deployed at the time of writing. Sections marked with a callout block indicate functionality owned by the backend team.

## Introduction

The **LE Beta Particle Visualization** application is a desktop tool built for physicists working with low-energy beta particle data collected by Charge-Coupled Device (CCD) sensors at Lawrence Berkeley National Laboratory (LBNL). It provides two complementary modes of analysis:

1. **Raw Data Analysis** — Load and interactively inspect Flexible Image Transport System (FITS) files captured by the CCD. Apply energy thresholding, explore pixel-level detail with the magnifier, select Regions of Interest (ROI), and extract particle clusters for classification and training data export.

2. **Historical Event Analysis** — Browse previously classified events stored in the Event Persistence Service (EPS). Filter by time range, energy, classification confidence, and other parameters. Inspect individual events with a detail panel showing model scores and energy histograms.

This guide walks you through environment setup, launching the application, using both analysis modes, configuring settings, and basic troubleshooting. For term definitions, see the [Glossary](#glossary) at the end of this document or the full [Glossary](<Glossary>) wiki page.

![Application overview](application-overview.png)

---

## Preparing the Environment

### Installing Anaconda

The application uses Anaconda to manage its Python environment. Install Anaconda for your operating system:

- **macOS**: Download the graphical installer from the [Anaconda macOS documentation](https://docs.anaconda.com/anaconda/install/mac-os/).
- **Windows**: Download the graphical installer from the [Anaconda Windows documentation](https://docs.anaconda.com/anaconda/install/windows/).
- **Ubuntu / Debian**:
  ```bash
  wget https://repo.anaconda.com/archive/Anaconda3-2024.10-1-Linux-x86_64.sh
  bash Anaconda3-2024.10-1-Linux-x86_64.sh
  ```
- **Fedora / RHEL**:
  ```bash
  wget https://repo.anaconda.com/archive/Anaconda3-2024.10-1-Linux-x86_64.sh
  bash Anaconda3-2024.10-1-Linux-x86_64.sh
  ```

After installation, restart your terminal so that the `conda` command is available.

### Cloning the Repository

```bash
git clone https://github.com/OSUCSVisualizationTeam/le-beta-particle-vis-lbnl.git
cd le-beta-particle-vis-lbnl
```

### Backend Environment Setup

To initialize the MySQL database that is utilized by the Event Persistence Service and backend, you will need to compose the Docker container either locally or on a dedicated server.

### Database Setup

Under the database-docker directory in the project, add a new file named .env and insert the following:
```
DB_ROOT_PASSWORD=PasswordOfYourChoice
```

Now with Docker installed, under the database-docker directory:
```bash
docker-compose up -d
```
This will initialize the MySQL Docker container running on the MySQL port with the root password matching what is in the .env file. 
The DDL eventPersistence.sql file under init-scripts will run automatically to ensure all relevant tables and procedures the program needs are instantiated and running. 

### Frontend Environment Setup

From the repository root, create and activate the conda environment:

```bash
conda env create -f environment.yml
conda activate mlccd_viz
```

**Note on `mlccd_models`:** The environment depends on the `mlccd_models` package hosted on a private GitLab repository. If the installation fails on this dependency, contact the project lead for access credentials.

**Configuration file:** On first launch, the application automatically creates a configuration file at `~/mlccd_viz.yaml` (Unix) or `%APPDATA%\mlccd_viz.yaml` (Windows). You do not need to create this file manually. See the [Settings](#settings) section for details.

### Setting Up the Data Pipeline

The application includes a **File Ingest** service that watches a directory for new FITS files, processes them through the classification pipeline, and stores the results in the Event Persistence Service. This service starts automatically with the application but requires a valid watch directory.

The key `pipeline:ingress:polling_location` controls which directory the File Ingest service monitors. The default points to a Google Drive path that may not exist on your system. To configure it:

1. Launch the application and open **File > Settings** (Windows/Linux) or **Preferences** (macOS).
2. In the filter bar at the top of the Settings dialog, type **polling**.
3. The `pipeline:ingress:polling_location` key appears under the **pipeline > ingress** group. It shows a text field with a **Browse** button.
4. Click **Browse** and select the directory where your FITS files will be delivered (e.g., a shared network folder, a local acquisition output path, or a Google Drive sync folder).
5. Click **Apply** and confirm the save dialog.
6. **Restart the application.** The File Ingest service reads the configured path only at startup — changes made while running are not picked up until the next launch.

<!-- TODO: add screenshot: polling-location-settings.png -->

> **Note:** If the configured path does not exist at startup, the application logs an error and the File Ingest service does not monitor for new files. Check your terminal for:
> ```
> Configured File Ingest path does not exist. Change in configuration and restart.
> ```

---

## Starting the Frontend Application

Activate the environment and launch:

```bash
conda activate mlccd_viz
python run_app.py
```

The main window opens with two tabs: **Raw Data Analysis** and **Historical Analysis**.

![Main window at launch](main-window-launch.png)

### Menu Bar

The menu bar provides access to the core actions:

| Menu | Item | Shortcut | Description |
|------|------|----------|-------------|
| **File** | Open... | `Ctrl+O` | Open a FITS file for raw data analysis |
| **File** | Settings | _(none)_ | Open the settings dialog (Windows/Linux) |
| **File** | Preferences | `Ctrl+,` | Open the settings dialog (macOS) |
| **File** | Exit | `Ctrl+Q` | Close the application |
| **View** | Live Mode | `Ctrl+Shift+S` | Open the fullscreen Live Mode cluster visualization |
| **Help** | About LE Beta Vis | _(none)_ | Show application version and metadata |

On macOS, the Settings action appears as **Preferences** under the application menu, following macOS conventions.

---

## Raw Data Analysis

The Raw Data Analysis tab is for interactive, manual inspection of FITS files from the CCD sensor.

### Loading a FITS File

1. Select **File > Open...** (or press `Ctrl+O`).
2. Choose a `.fits` file in the file dialog.
3. The application automatically switches to the **Raw Data Analysis** tab and renders the image.

If the FITS file contains multiple Header Data Units (HDU), a **mosaic strip** appears at the top showing thumbnails of all HDUs. Click any thumbnail to switch to that HDU. Single-HDU files hide the mosaic strip.

<!-- ![Raw data loaded](raw-data-loaded.png) -->

![Mosaic strip for multi-HDU files](mosaic-strip.png)

### Understanding the Layout

The Raw Data Analysis tab is organized into four zones:

1. **Mosaic Strip** (top) — Thumbnails of all HDUs in the current FITS file. Only visible for multi-HDU files.
2. **Top Toolbar** — Tool selection buttons (ROI, Magnifier) and zoom controls (+, 1x, -).
3. **Left Toolbar** — The energy thresholding control (VerticalRangeControl). Appears after a file is loaded.
4. **Center Area** — The main image canvas. Pan and interact with tools here.
5. **Right Sidebar** — Visualization settings (colormap), filtering pipeline, and tabbed panels for Clustering and ROI Info.

![Raw data layout](raw-data-layout-annotated.png)

### Tools

The top toolbar provides two interactive tools, selectable via toggle buttons. Only one tool is active at a time.

#### ROI / Box Select Tool

The **ROI tool** (default) lets you select a rectangular Region of Interest on the image.

- **Pan**: Left-click and drag on the image.
- **Select ROI**: Hold `Shift` and drag to draw a selection rectangle. A dashed border with corner handles marks the selected region.
- **Dismiss ROI**: Click anywhere outside the selection rectangle.
- When an ROI is active, the **ROI Info** tab in the right sidebar populates with statistics about the selected region.
- The ROI is required for cluster extraction (see [Cluster Extraction](#cluster-extraction)).

![ROI selection](roi-selection.png)

#### Magnifier Tool

The **Magnifier tool** provides pixel-level inspection with a 127x127 pixel overlay centered on the cursor.

- **Activate**: Click the magnifier button in the top toolbar.
- **Move**: Hover over the image. The magnifier follows the cursor.
- **Fine movement**: Use arrow keys to nudge the magnifier by 1 pixel.
- **Zoom**: Scroll the mouse wheel to increase or decrease magnification (range: 1x to 100x, step: 0.5x).
- The magnifier overlay displays the minimum, maximum, and center pixel values in keV.
- Hint text at the bottom of the overlay reminds you of the keyboard shortcuts.

![Magnifier tool](magnifier-tool.png)

#### Zoom Controls

Three buttons in the top toolbar control the image zoom level:

| Button | Action | Details |
|--------|--------|---------|
| **+** | Zoom in | Multiplies scale by 1.2x |
| **1x** | Reset zoom | Returns to 1:1 pixel mapping |
| **-** | Zoom out | Divides scale by 1.2x |

The zoom range is 0.1x to 1000x. The zoom step factor is configurable via `gui:raw_analysis:zoom_step_factor`.

### Energy Thresholding

<table>
<tr valign="top">
<td width="100" style="border: none; border-collapse: collapse;">
<img src="vertical-range-control.png" alt="Energy thresholding control">
</td>
<td>

The **VerticalRangeControl** on the left toolbar sets the visible energy range. It consists of:

- **Top spinbox** — The upper energy threshold (keV).
- **Dual-handle vertical slider** — Drag the top or bottom handle to adjust the range.
- **Gradient bar** — Displays the active colormap compressed between the two handles. The gradient visually represents how the energy range maps to color.
- **Bottom spinbox** — The lower energy threshold (keV).
- **Tooltip** — Hover anywhere on the slider to see the energy value in keV at that position.

Pixels with energy values outside the selected range are clipped (appear as the minimum or maximum color in the colormap). Adjusting the range re-renders the image in real time.

The absolute range labels at the top and bottom show the full data range of the loaded image.

</td>
</tr>
</table>

### Colormaps

The **Colormap** dropdown in the right sidebar's Visualization section lets you change the false-color palette applied to the image. Eight colormaps are available:

| Colormap | Description |
|----------|-------------|
| **viridis** (default) | Perceptually uniform, yellow-green-blue |
| **plasma** | Perceptually uniform, yellow-magenta-blue |
| **inferno** | Perceptually uniform, yellow-red-black |
| **magma** | Perceptually uniform, yellow-magenta-black |
| **jet** | Classic rainbow (less perceptually uniform) |
| **bone** | Grayscale with blue tint |
| **hot** | Black-red-yellow-white heat scale |
| **cool** | Cyan-magenta gradient |

The default colormap is configurable via `gui:raw_analysis:default_colormap`.

### Cluster Extraction

Cluster extraction identifies particle events within a selected region. It requires an active ROI (drawn with the Box Select tool).

1. **Draw an ROI** using `Shift+drag` with the Box Select tool.
2. In the right sidebar, open the **Clustering** tab.
3. Set the **sigma (σ) threshold** — the signal-to-noise ratio used to distinguish events from background noise. The default is 4.0.
4. Click **Run Extraction**.

A progress overlay appears over the image area with a spinner and a cancel button. The overlay blocks interaction with the image and tools until extraction completes or is cancelled.

Once extraction finishes, the results list in the Clustering tab shows each detected cluster with:

- A **48x48 thumbnail** rendered with the active colormap.
- **Geometry**: bounding box coordinates and center position.
- **Energy**: total energy in keV (or ADU, depending on settings).
- **σ values**: sigma X and sigma Y.
- **Pixel count**: number of pixels in the cluster.

Switch to the **ROI Info** tab to see aggregate statistics about the selected region, including an interactive energy histogram with hover tooltips showing bin values.

Two additional buttons appear on each cluster result:

- **Classify** — Runs the selected cluster through the classification model. _(Requires model weights; not yet available.)_
- **Export for Training** — Exports the cluster data for model training and data curation to address model drift. _(Placeholder; requires backend integration.)_

![Clustering results](clustering-results.png)

### Cluster Extraction Methods

Four extraction backends are available, configurable via `gui:raw_analysis:cluster_extractor_method`:

| Method | Key | Description |
|--------|-----|-------------|
| **LBNL Classical** | `lbnl_classical` | Iterative sigma-threshold algorithm optimized for tritium events. Outputs a fixed 10x10 matrix per cluster. Default method. |
| **LBNL Optimized** | `lbnl_optimized` | Performance-optimized variant of the classical algorithm. |
| **General** | `general` | Domain-agnostic connected-component extraction. No fixed output size — useful for non-tritium particles (muons, Compton electrons, etc.). |
| **Mock** | `mock` | Returns the entire ROI as a single cluster after a short delay. Useful for UI development and testing. |

The extraction timeout defaults to 300 seconds (`gui:raw_analysis:clustering_timeout_seconds`). A warning dialog appears if the extraction exceeds this limit.

---

## Historical Event Analysis

The Historical Event Analysis tab lets you browse and inspect particle events that have been classified by the backend pipeline and stored in the Event Persistence Service.

### Event Persistence Service

The Historical Analysis mode requires a running Event Persistence Service (EPS). The frontend communicates with the EPS via ZMQ IPC sockets (configurable via `eps:cluster_ipc`, `eps:fits_ipc`, `eps:command_ipc`).

The EPS and File Ingest service run automatically at application start and exit gracefully when the application is closed. 

If the EPS is unreachable (Most likely due to unreachable configured endpoints on different platforms), the frontend falls back to a `NoOpEventRepository`. The timeout for ZMQ operations is 5000 ms by default (`eps:timeout_ms`).


### Quick Filter Bar

The filter bar at the top of the Historical Analysis tab provides inline access to common filters:

| Control | Description |
|---------|-------------|
| **Time** dropdown | Preset time ranges: Last 24 hours, Last 3 days, Last 7 days, Last 30 days, Custom |
| **Min Energy** spinbox | Minimum total energy filter (keV). Set to 0 / "Any" to disable. |
| **Min Pixels** spinbox | Minimum pixel count filter. Set to 0 / "Any" to disable. |
| **Reset** button | Clears all filters to defaults |
| **Advanced...** button | Opens the full Advanced Filter Dialog |
| **Apply** button | Executes the query with current filters |
| **Event count** label | Shows the number of events matching the current filter |

Selecting "Custom" in the Time dropdown automatically opens the Advanced Filter Dialog.

### Advanced Filter Dialog

The Advanced Filter Dialog exposes every field in the cluster query filter:

| Field | Type | Description |
|-------|------|-------------|
| **Time Range** | Dropdown | Preset time range (same as Quick Filter) |
| **Start / End** | Date-time pickers | Custom date-time range |
| **Cluster ID** | Integer | Filter by specific cluster ID (0 = Any) |
| **FITS ID** | Integer | Filter by originating FITS file ID (0 = Any) |
| **HDU ID** | Integer | Filter by HDU index (0 = Any) |
| **Min σ_x** | Float | Minimum sigma X value (0 = Any) |
| **Min σ_y** | Float | Minimum sigma Y value (0 = Any) |
| **Min Energy** | Float | Minimum total energy in keV (0 = Any) |
| **Min Pixels** | Integer | Minimum pixel count (0 = Any) |
| **Classification** | Dropdown | Filter by classification result |

- **Reset** returns all fields to their defaults.
- **Apply** saves the filter values and triggers a new query.

![Advanced filter dialog](advanced-filter-dialog.png)

### Event Grid

The left panel of the Historical Analysis tab displays a scrollable grid of event thumbnails. Each thumbnail includes:

- **Particle symbol badge** (top-left corner) — Indicates the classified particle type based on the highest model confidence score above the classification threshold (default 0.75):

| Symbol | Particle | Badge Color |
|--------|----------|-------------|
| ³H | Tritium | Green |
| μ | Muon | Blue |
| e⁻ | Compton electron | Orange |
| γ | Gamma | Purple |
| α | Alpha | Red |
| ? | Unclassified | Gray |

- **Confidence percentage** (top-right corner) — The highest classification confidence as a percentage.
- **Energy label** (bottom) — Total energy of the cluster.

Click any thumbnail to select it and load its details in the Event Inspector.

![Historical event grid](historical-grid.png)

### Event Inspector

The right panel shows detailed information about the selected event:

- **256x256 thumbnail** — High-resolution rendering of the cluster data.
- **Classification scores** — All three model scores are displayed:
  - **CNN** — Convolutional Neural Network score
  - **NRG** — Energy-based model score
  - **BDT** — Boosted Decision Tree score
- **Classification threshold** — Scores at or above 0.75 (configurable via `gui:historical:classification_threshold`) are considered positive classifications.
- **Metadata** — Timestamps, FITS ID, cluster ID, pixel count, sigma X/Y, and energy statistics.
- **Energy Distribution histogram** — An interactive histogram of pixel energies with hover tooltips. The histogram uses 50 bins by default (`gui:inspector:histogram_bins`).

![Event inspector](event-inspector.png)

### Live Mode

Live Mode is a fullscreen, non-interactive visualization of incoming classified beta-particle clusters as they arrive from the backend pipeline.

1. Select **View > Live Mode** from the menu bar (or press `Ctrl+Shift+S`).
2. A fullscreen dialog opens with a featured cluster detail panel on the left and an animated snake-path thumbnail grid of recent detections on the right.
3. Press any key or click anywhere to dismiss and return to the main window.

Live Mode requires a running Event Persistence Service. If no live clusters are available, it falls back to recent persisted events.

---

## Settings

### Opening the Settings Dialog

- **macOS**: Select the application menu > **Preferences** (or press `Ctrl+,`).
- **Windows / Linux**: Select **File > Settings**.

### Using the Settings Dialog

The Settings dialog displays all configuration keys grouped by namespace (e.g., `gui`, `eps`, `global`). Within each namespace, keys are organized into sub-groups (e.g., `raw_analysis`, `historical`, `window`).

Each setting shows a type-appropriate input widget:

| Type | Widget |
|------|--------|
| `str` | Text field |
| `int` | Integer spin box |
| `float` | Decimal spin box |
| `bool` | Checkbox |
| `enum` | Dropdown selector |
| `file_path` | Text field with Browse button |
| `directory_path` | Text field with Browse button |

**Search**: Type in the filter bar at the top to narrow the displayed settings. The search updates after a 200 ms debounce delay. Click **Clear** to remove the filter.

**Actions**:

| Button | Description |
|--------|-------------|
| **Apply** | Saves all pending changes to the configuration file. A confirmation dialog appears before saving. |
| **Cancel** | Discards all pending changes and closes the dialog. |
| **Restore Defaults** | Resets ALL settings to their default values. A warning dialog appears because this action cannot be undone. |

![Settings dialog](settings-dialog.png)

### Configuration File

The application stores settings in a YAML file:

- **Unix (macOS, Linux)**: `~/mlccd_viz.yaml`
- **Windows**: `%APPDATA%\mlccd_viz.yaml`

The file uses a flat `key: value` format:

```yaml
gui:raw_analysis:default_colormap: plasma
gui:raw_analysis:clustering_threshold: 5.0
gui:historical:classification_threshold: 0.75
```

If you delete this file, the application recreates it from defaults on the next launch.

For a complete list of all configuration keys, their types, defaults, and descriptions, see the [Configuration Keys](<Configuration-Keys>) wiki page. For details on how the configuration system works internally, see the [Configuration Manager](<Configuration-Manager>) wiki page.

---

## Keyboard Shortcuts

| Shortcut | Action |
|----------|--------|
| `Ctrl+O` | Open a FITS file |
| `Ctrl+,` | Open Settings / Preferences (macOS) |
| `Ctrl+Q` | Exit the application |
| `Shift+drag` | Draw an ROI (Box Select tool active) |
| Click outside ROI | Dismiss the ROI |
| Scroll wheel | Adjust magnifier zoom (Magnifier tool active) |
| Arrow keys | Nudge magnifier position by 1 pixel |
| `Ctrl+Shift+S` | Enter Live Mode |

---

## Troubleshooting

### The Historical Analysis tab shows no events


The most common cause is that the Event Persistence Service (EPS) is not running. Check your terminal for messages like:
```
NoOpEventRepository: no EPS connection available
```
This means the frontend could not connect to the EPS and fell back to a no-op repository.

Additional checks:

- Verify that the `eps:cluster_ipc`, `eps:fits_ipc`, and `eps:command_ipc` configuration keys point to the correct ZMQ endpoints.
- These endpoints should follow the defaults (i.e. ipc:///tmp/EPCFits.ipc) on Linux and MacOS, ipc://EPCFits.ipc on Windows (Remove /tmp/).
- The database connection settings will need to be adjusted for any changes to the Docker .env password. 
- Ensure the database is accessible and contains classified events (from frontend storage, or from the file ingest automatically saving them).
- Try increasing `eps:timeout_ms` if you suspect network latency.

### Settings are behaving unexpectedly

1. Open the Settings dialog and click **Restore Defaults** to reset all values.
2. If that does not help, close the application, delete the configuration file (`~/mlccd_viz.yaml` on Unix, `%APPDATA%\mlccd_viz.yaml` on Windows), and restart. The file is recreated from built-in defaults.

### No image appears after loading a FITS file

1. **Verify the file format** — Ensure the file is a valid FITS file (`.fits` extension, standard FITS headers).
2. **Check the terminal** — The application logs rendering exceptions to the terminal. Look for error messages after loading the file.
3. **Adjust the energy range** — The VerticalRangeControl on the left toolbar may be set to a range that excludes all pixel values. Try resetting by dragging both handles to the extremes.
4. **Reset zoom** — Click the **1x** button in the top toolbar to return to 1:1 zoom.

### Features that require additional components

Some features require components that may not be installed or running:

| Feature | Required Component | Status |
|---------|--------------------|--------|
| Classification (Classify button) | ML model weights (`mlccd_models`) | Not yet bundled |
| Export for Training | Backend export endpoint | Placeholder |
| Live Mode | Event Persistence Service | Requires running EPS |
| Historical Event Analysis | Event Persistence Service | Requires running EPS |

---

## Known Limitations

- **Non-square ROIs** are internally zero-padded to a square matrix for the LBNL classical extractor (10x10 output).
- **Filtering Pipeline** in the Raw Data Analysis right sidebar is not yet implemented (planned for a future phase).
- **Classification models** are not bundled with the application. The current models are tritium-focused.
- **Export for Training** is a placeholder — the backend integration is not yet complete.
- **Single ROI only** — Only one ROI can be active at a time. Drawing a new ROI replaces the previous one.
- **Clustering timeout** defaults to 300 seconds. Large ROIs on high-resolution images may require increasing this value via `gui:raw_analysis:clustering_timeout_seconds`.
- **Live Mode auto-refresh** may increase CPU usage when the advance interval is set very low. The default of 3000 ms advances the featured cluster grid every 3 seconds; this is configurable via `gui:livemode:advance_interval_ms`.

---

## Glossary

| Term | Definition |
|------|------------|
| **FITS** | Flexible Image Transport System — the standard file format for astronomical and scientific image data. |
| **HDU** | Header Data Unit — a self-contained segment within a FITS file, consisting of a header and data block. A single FITS file may contain multiple HDUs. |
| **ADU** | Analog-to-Digital Unit — the raw numerical value recorded by the CCD sensor for each pixel. |
| **keV** | Kiloelectronvolt — a unit of energy. The application converts raw ADU values to keV using a hardware-specific conversion factor. |
| **ROI** | Region of Interest — a rectangular area selected on the image for analysis. |
| **Cluster / Event** | A group of adjacent pixels identified as a single particle interaction. Also referred to as an "event" in the Historical Analysis context. |
| **CCD** | Charge-Coupled Device — the sensor that captures the image data. |
| **EPS** | Event Persistence Service — the backend service that stores and serves classified events. |
| **σ (sigma)** | Standard deviation — used as a threshold multiplier to distinguish signal from background noise in cluster extraction. |

For a more comprehensive glossary, see the [Glossary](<Glossary>) wiki page.
