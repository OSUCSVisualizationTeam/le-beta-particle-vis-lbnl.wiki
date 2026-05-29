_Owner: OSU Visualization Team | Last updated: 2026-05-27 | Status: Draft_

# User Guide

> **Spring Term 2026**
> This application is under active development. Sections marked with a callout block indicate functionality that depends on backend components (Event Persistence Service, Classifier Service) that may require additional setup.

## Introduction

The **LE Beta Particle Visualization** application is a desktop tool built for physicists working with low-energy beta particle data collected by Charge-Coupled Device (CCD) sensors at Lawrence Berkeley National Laboratory (LBNL). It provides two complementary modes of analysis:

1. **Raw Data Analysis** — Load and interactively inspect Flexible Image Transport System (FITS) files captured by the CCD. Apply energy thresholding, explore pixel-level detail with the magnifier, select Regions of Interest (ROI), and extract particle clusters for classification and training data export.

2. **Historical Event Analysis** — Browse previously classified events stored in the Event Persistence Service (EPS). Filter by time range, energy, classification confidence, and other parameters. Inspect individual events with a detail panel showing model scores and energy histograms.

This guide walks you through environment setup, launching the application, using both analysis modes, configuring settings, and basic troubleshooting. For term definitions, see the [Glossary](#glossary) at the end of this document or the full [Glossary](<Glossary>) wiki page.

![Application overview](application-overview.png)

---

## Preparing the Environment

> **Choose your installation path:**
> - **End user (pre-built installer)** — download a release package for your platform from the [Releases](https://github.com/OSUCSVisualizationTeam/le-beta-particle-vis-lbnl/releases) page, install it, then skip ahead to [Backend Services Setup](#backend-services-setup).
> - **Developer (build from source)** — follow all sections below in order.

### Installing the Application (pre-built)

Download the appropriate release package from the [Releases](https://github.com/OSUCSVisualizationTeam/le-beta-particle-vis-lbnl/releases) page. Files are named `LBNLVis-<platform>-<arch>-<version>.<ext>`.

**macOS (DMG)**

1. Download `LBNLVis-macOS-arm64-<version>.dmg` (Apple Silicon) or `LBNLVis-macOS-x86_64-<version>.dmg` (Intel).
2. Open the DMG and drag **LE Beta Particle Visualization** to your Applications folder.
3. On first launch, right-click the app and choose **Open** to bypass the macOS Gatekeeper warning about an unnotarized app.

**Linux (AppImage)**

1. Download `LBNLVis-Linux-x86_64-<version>.AppImage`.
2. Make it executable and run it:
   ```bash
   chmod +x LBNLVis-Linux-x86_64-<version>.AppImage
   ./LBNLVis-Linux-x86_64-<version>.AppImage
   ```
   No installation step is required. FUSE must be available on your system; on Ubuntu 22.04+ you may need `sudo apt install libfuse2`.

**Windows (Installer)**

1. Download `LBNLVis-Windows-x64-<version>-Setup.exe`.
2. Run the installer. It registers the application under **Add/Remove Programs** and creates a desktop shortcut.

Once installed, skip to [Backend Services Setup](#backend-services-setup).

---

### Developer Setup — Installing UV

> The following sections are only required when building the application from source. Skip them if you installed a pre-built package above.

The application uses [uv](https://docs.astral.sh/uv/) to manage its Python environment and dependencies. Install it with the standalone installer:

- **macOS / Linux**:
  ```bash
  curl -LsSf https://astral.sh/uv/install.sh | sh
  ```
- **Windows** (PowerShell):
  ```powershell
  powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
  ```

After installation, restart your terminal so that the `uv` command is available. For alternative installation methods, see the [uv documentation](https://docs.astral.sh/uv/getting-started/installation/).

### Cloning the Repository

```bash
git clone https://github.com/OSUCSVisualizationTeam/le-beta-particle-vis-lbnl.git
cd le-beta-particle-vis-lbnl
```

### Frontend Environment Setup

From the repository root, install all dependencies with uv:

```bash
uv sync
```

uv creates an isolated virtual environment automatically (`.venv/`) and pins all versions from `uv.lock`. No activation step is needed — all commands below use `uv run` to run inside the environment.

**Note on `mlccd_models`:** The environment depends on the `mlccd_models` package hosted on a private GitLab repository. If `uv sync` fails on this dependency, contact the project lead for access credentials.

---

### Backend Services Setup

> This section applies to **all installation methods**. The pre-built packages bundle both the frontend and the backend Python services (Event Persistence Service, File Ingest pipeline, Classifier service). These services start automatically when the application launches. The **only external dependency is the MySQL database**, which is not bundled and must be started separately with Docker.

> ⚠️ **Classification model weights are not bundled.**
> The Classifier service code ships with the application, but the trained model weight files (`mlccd_models`) are maintained separately and are **not included** in any release package. The **Classify** button and dialog are always available, but classification will not produce results until the weight files are installed and the Classifier service is pointed to them. Contact the project lead for access to the weight files.

**Configuration file:** On first launch, the application automatically creates a configuration file at `~/mlccd_viz.yaml` (Unix) or `%APPDATA%\mlccd_viz.yaml` (Windows). You do not need to create this file manually. See the [Settings](#settings) section for details.

Without the MySQL database running, the application still launches and Raw Data Analysis works fully. Historical Analysis, Live Mode, and the File Ingest pipeline will show no data (the frontend falls back to a no-op mode gracefully).

**Starting the database:**

You need Docker and Docker Compose. The database configuration lives in the `database-docker/` directory of the repository. If you installed the pre-built package and do not have the repository, clone it — you only need this directory and do not need to build anything:

```bash
git clone https://github.com/OSUCSVisualizationTeam/le-beta-particle-vis-lbnl.git
```

Under the `database-docker` directory, create a `.env` file:
```
DB_ROOT_PASSWORD=PasswordOfYourChoice
```

Then start the container from that directory:
```bash
docker-compose up -d
```

This starts MySQL and automatically runs `init-scripts/eventPersistence.sql` to create all required tables and procedures. The password you set here must match the `eps:db_password` configuration key in the application.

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

**Pre-built installer:** Launch **LE Beta Particle Visualization** from your Applications folder (macOS), application menu (Linux), or Start Menu / desktop shortcut (Windows).

**Source build:** From the repository root:

```bash
uv run lbnlvis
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
| **File** | Export Filter Preset... | `Ctrl+Shift+E` | Save the current Raw Data filter stack to a `.rcfilt` file |
| **File** | Import Filter Preset... | `Ctrl+Shift+I` | Load a previously saved filter stack from a `.rcfilt` file |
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
5. **Right Sidebar** — Three tabs: **Vis** (Interactive Filter Stack with the colormap dropdown at the bottom), **Clustering** (extraction controls and results), and **ROI Info** (statistics for the selected region).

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

### Interactive Filter Stack

The **Interactive Filter Stack (IFS)** is the composable rendering pipeline that transforms raw pixel data from ADU values to the final colored image. It lives in the right sidebar → **Vis** tab and lets you add, reorder, enable/disable, and parameterize filters live, with the image updating after each change.

<!-- TODO: Consider removal ![IFS panel in the Vis tab](ifs-panel.png) -->
<table>
<tr valign="top">
<td width="300" style="border: none; border-collapse: collapse;">
<img src="ifs-filter-popover.png" alt="Interactive Filter Stack">
</td>
<td>
#### Pinned Structural Filters

Four filters are always present and cannot be removed or reordered:

| Card | Position | Purpose |
|------|----------|---------|
| **ADU → keV** | First | Converts raw pixel counts to keV using sensor calibration. All user filters operate on keV values. |
| **Scaling Mode** | Second-to-last | Applies Linear, Log, or Sqrt scale to the image buffer. |
| **Display Range** | Last | Sets the visible intensity window (vmin / vmax). Bidirectionally linked to the VerticalRangeControl slider on the left toolbar. |
| **Colormap** | Terminal | Applies the false-color palette. See [Colormaps](#colormaps) for available options. |

</td>
</tr>
</table>


#### Adding a Filter

1. Click the **Add Filter** button at the top of the Vis tab.
2. Choose a filter type from the dropdown menu.

Available user-addable filters:

| Filter | Description |
|--------|-------------|
| **Gaussian Blur** | Applies a Gaussian spatial blur. Parameter: `sigma` (standard deviation in pixels). |
| **Clip to Range** | Clamps all values to a `[min, max]` interval. |
| **Offset** | Adds a constant offset to every pixel value. |
| **Replace In Range** | Substitutes pixels within a value range with a constant. |
| **Scale** | Multiplies every pixel by a constant factor. |

New filters insert between the ADU → keV card and the Scaling Mode card, so they always operate in the keV domain.

#### Filter Card Anatomy

Each filter card shows:
- **Enable/disable toggle** (left) — unchecking the toggle skips that filter in the pipeline without deleting it.
- **Filter name + parameter pills** (center) — each pill displays a parameter name and its current value.
- **Drag handle ≡** (right) — drag to reorder user filters. Pinned cards cannot be moved.
- **✕ delete button** — removes user-added filters. Not shown on pinned cards.

#### Editing Parameters

Click any **parameter pill** to open a live-preview popover. Changes apply immediately to the image while the popover is open. Press Enter or click elsewhere to close.

<!-- ![](ifs-filter-popover.png) -->

#### Filter Presets

Save and restore the entire filter stack (all user-added filters and their parameters) as a `.rcfilt` file:

- **Save preset**: **File > Export Filter Preset...** (`Ctrl+Shift+E`) — opens a dialog to add a note, then saves to the chosen path.
- **Load preset**: **File > Import Filter Preset...** (`Ctrl+Shift+I`) — replaces the current user filters with those from the file. Pinned structural filters are not affected.

---

### Colormaps

The colormap is the **terminal pinned card** at the bottom of the Interactive Filter Stack panel (right sidebar → **Vis** tab). It is always present and cannot be removed or reordered. A dropdown lets you select from eight palettes:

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

The default colormap is configurable via `gui:raw_analysis:default_colormap`. See [Interactive Filter Stack](#interactive-filter-stack) for full details on the Vis tab panel.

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

- **Classify** — Opens the [Classify Clusters](#classify-clusters) dialog to run CNN, NRG, and BDT models on the selected cluster. Requires a running Classifier service; see [Features requiring additional components](#features-that-require-additional-components).
- **Export for Training** — Opens the [Export for Training](#export-for-training) labeling dialog to assign a ground-truth particle type and submit the cluster directly to the Event Persistence Service training set.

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

### Classify Clusters

The **Classify** button on each cluster result opens a three-page dialog that runs the three classification models on the selected cluster.

> ⚠️ **Classification model weights are not bundled with the application.**
> The dialog and Classifier service code are always present, but the trained weight files (`mlccd_models`) must be installed separately before classification produces results. Without them, the in-flight page will time out or return an error. See [Backend Services Setup](#backend-services-setup) and contact the project lead for the weight files.

1. **Pre-flight page** — Shows the cluster thumbnail alongside σx, σy, pixel count, and energy. Click **Classify** to start.
2. **In-flight page** — Animated spinner while the CNN, NRG, and BDT models run on a background thread.
3. **Results page** — Displays per-model confidence scores for each cluster:
   - Scores **≥ 75%** are shown in green (positive classification)
   - Scores **50–74%** are shown in yellow (borderline)
   - Scores **< 50%** are shown in gray (no classification)
   - The inferred particle type badge is shown alongside the scores

After closing the dialog, the cluster list updates to reflect the new badges.

<!-- TODO: capture screenshot: classify-dialog-pre.png -->
![](classify-dialog-pre.png)
<!-- TODO: capture screenshot: classify-dialog-results.png -->
![](classify-dialog-results.png)

### Export for Training

The **Export for Training** button sends selected clusters to the Event Persistence Service with scientist-assigned ground-truth labels. These labeled records feed future model training and support addressing model drift.

> **Requires a running Event Persistence Service.** Clusters with no label assigned ("?") are not submitted.

1. Select one or more clusters in the Clustering tab.
2. Click **Export for Training** → the labeling dialog opens.
3. **Labeling page**:
   - Each cluster row shows a 64×64 thumbnail, σ values, pixel count, and energy.
   - Choose a **particle type label** from the dropdown on each row: ³H, μ, e⁻, γ, α, or ? (unset).
   - Use **Label all** at the top to apply the same label to every row at once.
4. The **Add to Training Set** button enables once at least one non-? label is assigned.
5. Click **Add to Training Set** → a spinner appears while records are submitted.
6. A confirmation dialog reports how many clusters were stored successfully. The dialog closes and those clusters are removed from the extraction list.

![](export-training-dialog.png)

---

## Historical Event Analysis

The Historical Event Analysis tab lets you browse and inspect particle events that have been classified by the backend pipeline and stored in the Event Persistence Service.

### Event Persistence Service

The Event Persistence Service (EPS) is bundled with the application and starts automatically at launch — no separate installation is required. The frontend communicates with it via ZMQ IPC sockets (configurable via `eps:cluster_ipc`, `eps:fits_ipc`, `eps:command_ipc`). The EPS and File Ingest service exit gracefully when the application is closed.

The EPS requires a running MySQL database to store and retrieve events. Without it, the frontend falls back to a `NoOpEventRepository` and Historical Analysis shows no data. See [Backend Services Setup](#backend-services-setup) for database setup instructions.

If the EPS is unreachable (most likely due to mismatched ZMQ endpoint configuration across platforms), the timeout is 5000 ms by default (`eps:timeout_ms`).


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
| **Save** button | Exports the currently filtered events to an HDF5 file. **Disabled** when the time preset is "All time" or the time window exceeds the configured maximum. See [Exporting Historical Data](#exporting-historical-data). |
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
- **Open in Raw Data Analysis** button — Loads the cluster's original FITS file in the Raw Data Analysis tab, selects the correct HDU, and centers the view on the cluster. This button is enabled only when the cluster has an associated FITS file path; it is grayed out for clusters ingested without file metadata.

![](event-inspector-open-button.png)

![Event inspector](event-inspector.png)

### Exporting Historical Data

The **Save** button in the Historical Analysis filter bar exports the currently filtered set of events to a self-describing HDF5 file (`.h5`). An optional ZIP archive of per-cluster PNG "Cluster Cards" can be included.

> ⚠️ **The Save button is disabled in two cases:**
>
> 1. **The time preset is "All time"** — you must select a specific time window (e.g., Last 7 days or Custom) before the button becomes active.
> 2. **The custom time window exceeds the configured maximum** (`gui:export:max_time_window_days`, default 30 days) — the tooltip on the disabled button reports the exact violation.
>
> Hover over the grayed-out Save button to read the exact reason in the tooltip.
>
> **Need to export a wider window right now?** You can self-serve by setting `gui:export:max_time_window_days` to a very large value (e.g., 3650 for 10 years) in **File > Settings**. Be aware that exporting very large windows can cause slow response times or an out-of-memory crash depending on how many events match the filter. Restore the value to 30 once you are done.

![Historical filter bar with Save enabled](historical-filter-bar-save-enabled.png)

![Historical filter bar with Save disabled (All time preset)](historical-filter-bar-save-disabled.png)

**Export steps:**

1. Apply a time-windowed filter in the filter bar (select a preset other than "All time").
2. Click **Apply** to load matching events.
3. Click **Save** — the Export Options dialog appears. Choose whether to include PNG Cluster Cards alongside the HDF5 file.
4. Choose an output filename in the file dialog. The default name is `mlccd-export-YYYYMMDD-HHMMSS.h5`.
5. A progress bar appears in the status bar at the bottom of the window. Click **Cancel** in the status bar to abort; any partial output is deleted automatically.

![Export options dialog](export-options-dialog.png)

**While an export is running**, the Save button changes to **Cancel** (highlighted in red) and all filter controls are locked.

**HDF5 file structure:**

| Path | Contents |
|------|----------|
| `/clusters` | Tabular dataset — one row per cluster, 23 columns: geometry, energy (ADU and keV), CNN/NRG/BDT scores, particle type labels, FITS provenance |
| `/images/<cluster_id>` | 2D float64 array of raw ADU pixel values per cluster (gzip-compressed) |
| `/export_info` | Provenance attributes: app version, export timestamp, filter settings, calibration factors, hostname |

**Configuration keys:**

| Key | Default | Description |
|-----|---------|-------------|
| `gui:export:max_time_window_days` | 30 | Maximum exportable time window in days |
| `gui:export:default_path` | `~` | Default directory for the file save dialog |

### Live Mode

Live Mode is a fullscreen interactive display of incoming classified beta-particle clusters. It serves as a kiosk or presentation mode for laboratory demonstrations.

**Opening Live Mode:** Select **View > Live Mode** (`Ctrl+Shift+S`). A fullscreen dialog opens.

**Layout:**

- **Left panel** — Featured cluster: large thumbnail, energy histogram, metadata stats, and a sensor location minimap showing where on the CCD the cluster landed.
- **Right panel** — Animated snake-path grid of the most recent detections. Each cell shows classification badges (particle type, confidence %, energy).

**Control strip** (top of the left panel):

| Control | Action |
|---------|--------|
| Pause / Play | Freezes or resumes the advance timer. Also toggled with `Space`. |
| Save Frame | Exports the currently featured cluster to a `.h5` file via the same HDF5 pipeline used by historical export. |
| Exit | Closes Live Mode and returns to the main window. Also triggered with `Esc`. |

**Pinning a cluster:**

Click any thumbnail cell in the grid (or the featured cluster) to pin it. Once pinned, two actions appear:

- **Details** — Navigates to the Historical Analysis tab with the pinned cluster selected in the inspector.
- **Unpin** — Releases the pin and resumes normal cycling.

**Keyboard shortcuts:**

| Key | Action |
|-----|--------|
| `Space` | Pause / Resume |
| `Esc` | Exit Live Mode |

> **Note:** Live Mode requires a running Event Persistence Service. If no live events are arriving from the pipeline, it falls back to recent persisted events from the EPS database.

![](live-mode.png)
<!-- TODO: capture screenshot: live-mode-control-strip.png -->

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
| `Space` | Pause / Resume Live Mode animation |
| `Esc` | Exit Live Mode |
| `Ctrl+Shift+E` | Export current filter stack to a `.rcfilt` preset file |
| `Ctrl+Shift+I` | Import a filter stack from a `.rcfilt` preset file |

---

## Troubleshooting

### The Historical Analysis tab shows no events

The EPS is bundled and starts with the application, so the most common cause is that the **MySQL database is not running**. Check your terminal for messages like:
```
NoOpEventRepository: no EPS connection available
```

Steps to resolve:

1. **Verify Docker is running** and the MySQL container is up: `docker ps` should show the `database-docker` container. If not, run `docker-compose up -d` from the `database-docker/` directory.
2. **Check the password** — if you changed `DB_ROOT_PASSWORD` in `.env`, update `eps:db_password` in the application settings to match.
3. **Verify ZMQ endpoint configuration** — the `eps:cluster_ipc`, `eps:fits_ipc`, and `eps:command_ipc` keys must match the defaults: `ipc:///tmp/EPCFits.ipc` on Linux/macOS, `ipc://EPCFits.ipc` on Windows.
4. **Ensure events exist** — a fresh database is empty. Run the File Ingest pipeline on a FITS directory, or manually extract and export clusters from Raw Data Analysis to populate it.
5. **Increase the timeout** via `eps:timeout_ms` if the EPS starts slowly on your hardware.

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
| Classification (Classify button) | `mlccd_models` weight files (not bundled) | Service code is bundled; weights must be installed separately — contact project lead |
| Export for Training | Event Persistence Service | Requires running EPS |
| H5 Historical Export | None | Ships with the application |
| Live Mode | Event Persistence Service | Requires running EPS |
| Historical Event Analysis | Event Persistence Service | Requires running EPS |

---

## Known Limitations

- **Non-square ROIs** are internally zero-padded to a square matrix for the LBNL classical extractor (10x10 output).
- **Classification model weights** (`mlccd_models`) are not bundled with the application. The Classify dialog opens regardless, but requires a running Classifier service to produce results. The current models are tritium-focused.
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
| **IFS** | Interactive Filter Stack — the composable chain of visualization filters in the Raw Data Analysis Vis tab. |
| **Cluster Card** | A PNG export of a single cluster event, annotated with energy, σ values, classification scores, and a colorbar. Optionally bundled into the HDF5 export ZIP. |
| **Filter Preset** | A saved snapshot of the Interactive Filter Stack (user-added filters and their parameters) stored as a `.rcfilt` JSON file. |

For a more comprehensive glossary, see the [Glossary](<Glossary>) wiki page.
