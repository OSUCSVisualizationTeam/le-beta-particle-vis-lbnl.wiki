_Owner: OSU Visualization Team | Last updated: 2026-04-09 | Status: Active_

# Team Standards for Development

## Coding Standards
-   **Language:** Python 3.
-   **Framework:** PySide6 (LGPL) for GUI.
-   **Architecture:** Model-View-ViewModel (MVVM) pattern to separate logic from UI.
-   **Data Structures:** Inherit from LBNL's `CCDData` class for data models.
-   **Detailed Conventions:** Refer to the [Coding Style Guide](<Coding Style Guide>) for naming, documentation, and infrastructure script standards.
-   **Style:** Follow standard Python PEP-8 conventions.

## Testing Plan

### Headless-first philosophy
CI runs on Ubuntu without a display server. Any test that instantiates `QApplication` will fail in CI. All new tests **must** be pure Python — test ViewModels and services, not Qt widgets.

### What to test

| Layer | Testable headlessly? | Pattern |
|---|---|---|
| Domain models (`Cluster`, `RoiRect`, etc.) | Yes | Direct instantiation |
| Services (`ConfigurationService`, `EventRepository`, etc.) | Yes | Inject mock dependencies |
| ViewModels | Yes | Instantiate with mocks; connect callbacks via plain Python |
| Qt Widgets | No (in CI) | See "Qt UI tests" below |

### Running tests
```bash
# With UV (preferred)
uv run pytest

# With conda
conda run -n mlccd_viz env PYTHONPATH=src pytest tests/
```

### ViewModel testing pattern
ViewModels use plain Python callbacks (not Qt signals) for reactivity, so they can run without a display. The pattern:
1. Instantiate the ViewModel with mock dependencies
2. Register a callback via the ViewModel's `add_*_callback` method
3. Call a ViewModel method
4. Assert the callback was invoked with the expected value

For ViewModels that involve background rendering, override `_request_render` to call `_render_worker_logic()` synchronously before asserting.

### Test doubles
Three reusable mocks live in `tests/`:
-   `mock_configuration_service.py` — `MockConfigurationService` with hardcoded design-doc defaults
-   `MockHistogramRenderer.py` — returns a pre-made PNG; no matplotlib dependency
-   `MockThumbnailLoaderService.py` — no-op loader with call-count tracking

For one-off fakes (e.g., a slow or failing repository), define them inline in the test file.

### Qt UI tests (excluded from CI)
Eight test files require a display server and are explicitly `--ignore`d in CI:
-   `test_MagnifierGraphicsItem.py`
-   `test_CaptureGraphicsView.py`
-   `test_SectionHeaderFormatting.py`
-   `test_VerticalRangeControlUI.py`
-   `test_HUDBoxSelectionItem.py`
-   `test_HUDMagnifierBorderItem.py`
-   `test_HDUVisualizationHUDWidget.py`
-   `test_DragHandleLifetimeUI.py`

Each carries a header comment noting the exclusion. To run them locally (requires a display or Xvfb):
```bash
conda run -n mlccd_viz env PYTHONPATH=src pytest tests/test_MagnifierGraphicsItem.py
```

These tests document UI behavior and support manual verification of Qt bugs recorded in GitHub issues.

### Linting
CI runs flake8 in two passes — first for fatal errors (syntax, undefined names), then a full style pass at max-line-length 127. Run locally before pushing:
```bash
uv run flake8 src/
```

### UAT
LBNL stakeholders validate scientific accuracy against known detector data. Coordinate with the lab contacts before any release that changes cluster classification, energy conversion, or rendering output.

---

## CI/CD & Deployment

### CI pipeline (`python-package-conda.yml`)
Triggers on push or PR to `main` and `release/**` branches. Steps:
1. Start MySQL, create the `lbnlfits` database, and apply the schema from `src/le_beta_vis/backend/eventPersistence.sql`
2. Set up the `mlccd_viz` conda environment from `environment.yml`
3. Install OpenGL system libraries required by PySide6 (`libgl1 libegl1`)
4. Lint with flake8 (fatal errors, then full style)
5. Run pytest, ignoring the four Qt-dependent files listed above

A PR cannot merge if any CI step fails.

### Release builds (`release-build.yml`)
Triggered by a version tag (`v*`). Builds installers in parallel on three runners:

| Platform | Runner | Output |
|---|---|---|
| Linux | ubuntu-22.04 | `LBNLVis-Linux-*.AppImage` |
| macOS | macos-14 (Apple Silicon) | `LBNLVis-macOS-*.dmg` |
| Windows | windows-latest | `LBNLVis-Windows-*-Setup.exe` |

Build command: `python packaging/build.py --platform <platform>` (uses UV, not conda). After all three builds succeed, a GitHub Release is created automatically with the artifacts attached.

> **Important:** Always use UV for release builds. The conda `opencv` package embeds hardcoded library paths that break PyInstaller bundling. The UV environment uses the PyPI `opencv-python` package, which works correctly.

### Release PR changelog (`update-release-pr.yml`)
When a PR is merged into a `release/**` branch, this workflow appends the merged PR's title and description summary to the release PR body under a `## Merged Changes` section. Release notes stay current without manual effort.

### Tagging and releasing
1. Merge all intended changes into the `release/**` branch
2. Push a version tag: `git tag v1.2.0 && git push origin v1.2.0`
3. The release workflow runs automatically and publishes the GitHub Release with all three installers attached


