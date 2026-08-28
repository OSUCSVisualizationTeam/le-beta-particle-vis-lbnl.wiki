_Owner: OSU Visualization Team | Last updated: 2026-07-04 | Status: Active_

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
uv run pytest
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
uv run pytest tests/test_MagnifierGraphicsItem.py
```

These tests document UI behavior and support manual verification of Qt bugs recorded in GitHub issues.

### Live/manual-verification tests
A separate convention from the Qt UI tests above: files named `tests/test_live_*.py` are gated by a module-level `pytestmark = pytest.mark.skipif(os.environ.get("LBNLVIS_LIVE_TESTS") != "1", ...)` so they never run in normal `uv run pytest` (or CI) unless the env var is set. Unlike the Qt UI tests, these touch real sockets/files/processes rather than just requiring a display — they exist to give a pass/fail signal for platform-specific behavior that can't be safely mocked.

The first example is `test_live_ipc_fallback.py` (issue #204), which verifies the Windows `ipc://` bind failure and the IPC fallback dialog's save round-trip against real config I/O. Run on demand with:
```bash
LBNLVIS_LIVE_TESTS=1 uv run pytest tests/test_live_ipc_fallback.py -v
```

A second example is `test_live_eventrepository_dispatcher.py` (issue #181), which spins up a real `QCoreApplication` event loop (no display server needed — no widgets involved) and asserts that a `ZMQBasedEventRepository` callback routed through a `Signal`/`Qt.AutoConnection` dispatcher actually executes on the Qt main thread, not the ZMQ worker thread that produced it. Unit tests can only prove the dispatcher is *called*; this proves the thread marshal itself. Run on demand with:
```bash
LBNLVIS_LIVE_TESTS=1 uv run pytest tests/test_live_eventrepository_dispatcher.py -v
```

Any future live/manual-verification test should follow the same one-line gate at the top of a new `tests/test_live_*.py` file.

### Linting
CI runs flake8 in two passes — first for fatal errors (syntax, undefined names), then a full style pass at max-line-length 127. Run locally before pushing:
```bash
uv run flake8 src/
```

### UAT
LBNL stakeholders validate scientific accuracy against known detector data. Coordinate with the lab contacts before any release that changes cluster classification, energy conversion, or rendering output.

---

## CI/CD & Deployment

### CI pipeline (`python-package-uv.yml`)
Triggers on push or PR to `main` and `release/**` branches. Steps:
1. Start MySQL, create the `lbnlfits` database, and apply the schema from `src/le_beta_vis/backend/eventPersistence.sql`
2. Install UV and run `uv sync --extra dev` to install the project's dependencies (including dev tools: flake8, flake8-pyproject, pytest, coverage, autopep8, docformatter, pre-commit)
3. Install OpenGL system libraries required by PySide6 (`libgl1 libegl1`)
4. Lint with flake8 (fatal errors, then full style)
5. Run pytest, ignoring the Qt-dependent files listed above plus `test_live_ipc_fallback.py` and `test_live_eventrepository_dispatcher.py` (belt-and-suspenders — both are already `LBNLVIS_LIVE_TESTS`-gated, see "Live/manual-verification tests" above)

A PR cannot merge if any CI step fails.

> **Historical note:** CI previously used conda's `opencv` package (conda-forge), which links against a specific `libjxl` soname and broke at runtime when an unpinned `libjxl` drifted ahead of the indexed `opencv` build (`ImportError: libjxl.so.0.11: cannot open shared object file`; fixed at the time by pinning `libjxl=0.11.2` in `environment.yml`). This class of failure does not apply to the PyPI `opencv-python` wheel UV installs — it bundles its own dependencies. No pin is needed or present in `pyproject.toml`.

### Regression/integration tests (`regression-integration.yml`)
Runs on a schedule (Mondays 09:00 UTC, off-hours) plus `workflow_dispatch` for manual runs. Spins up a MySQL service, loads the EPS schema, and runs the real ViewModel → EPS → MySQL integration test (`tests/test_live_eps_mysql_roundtrip.py`, gated by `LBNLVIS_LIVE_TESTS=1`).

If the **scheduled** run fails, the workflow automatically files a GitHub issue (labeled `regression-failure`, added to the "Visualization Team Sprint Planning" project) linking back to the failed run and commit, so the failure gets triaged instead of going unnoticed. It skips filing a duplicate if a `regression-failure` issue is already open. This auto-filing only triggers for the cron-scheduled run, not manual `workflow_dispatch` reruns.

### Cache invalidation
CI caches UV's package cache via `astral-sh/setup-uv@v4`'s `enable-cache: true`, keyed on a hash of `uv.lock`. Editing `pyproject.toml`/`uv.lock` (via `uv lock`) busts the cache automatically — there is no manual cache-number to bump.

### Release builds (`release-build.yml`)
Triggered by a version tag (`v*`). Builds installers in parallel on three runners:

| Platform | Runner | Output |
|---|---|---|
| Linux | ubuntu-22.04 | `LBNLVis-Linux-*.AppImage` |
| macOS | macos-14 (Apple Silicon) | `LBNLVis-macOS-*.dmg` |
| Windows | windows-latest | `LBNLVis-Windows-*-Setup.exe` |

Build command: `python packaging/build.py --platform <platform>` (uses a UV virtual environment). After all three builds succeed, a GitHub Release is created automatically with the artifacts attached.

> **Historical rationale:** Release builds settled on UV early because conda's `opencv` package embeds hardcoded library paths that break PyInstaller bundling. The UV environment uses the PyPI `opencv-python` package, which works correctly. Conda is no longer used anywhere in this repo.

### Release PR changelog (`update-release-pr.yml`)
When a PR is merged into a `release/**` branch, this workflow appends the merged PR's title and description summary to the release PR body under a `## Merged Changes` section. Release notes stay current without manual effort.

### Tagging and releasing
1. Merge all intended changes into the `release/**` branch
2. Push a version tag: `git tag v1.2.0 && git push origin v1.2.0`
3. The release workflow runs automatically and publishes the GitHub Release with all three installers attached


