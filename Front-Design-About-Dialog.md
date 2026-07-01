# About Dialog

**View:** `frontend/widgets/AboutDialog.py`
**ViewModels:** `frontend/viewmodels/AboutViewModel.py`,
`frontend/viewmodels/LicensesViewModel.py`

## Overview

The About dialog displays application metadata (name, version, authors,
organization, copyright, and repository link) plus the project's MIT
license and third-party notices. It is opened from the Help menu
(Linux/Windows) or the application menu (macOS).

The dialog has two tabs: **About** (the original content, unchanged) and
**Licenses** (MIT license text + `THIRD_PARTY_NOTICES.md`, rendered as
markdown in a scrollable, read-only text view).

## Architecture

```mermaid
classDiagram
    class AboutViewModel {
        +str app_name
        +str version
        +str authors
        +str year
        +str organization
        +str developed_for
        +str repository_url
        +str repository_blob_base_url
        +str license_url
        +formatted_version() str
        +copyright_line() str
    }
    class LicensesViewModel {
        +str license_text
        +str third_party_notices_text
    }
    class AboutDialog {
        -AboutViewModel _vm
        -LicensesViewModel _licenses_vm
        -_initUI()
        -_buildAboutTab() QWidget
        -_buildLicensesTab() QWidget
        -_composeLicensesMarkdown() str
        -_buildHeader(layout)
        -_buildLicenseLink(layout)
        -_buildSeparator(layout)
        -_buildDetails(layout)
        -_buildRepoLink(layout)
        -_buildButtonBox(layout)
    }

    AboutDialog --> AboutViewModel
    AboutDialog --> LicensesViewModel
```

## Interaction Sequence

```mermaid
sequenceDiagram
    participant User
    participant MW as MainWindow
    participant VM as AboutViewModel
    participant LVM as LicensesViewModel
    participant D as AboutDialog

    User->>MW: Help → About LE Beta Vis
    MW->>MW: _onShowAbout()
    MW->>VM: AboutViewModel()
    MW->>D: AboutDialog(vm, parent=self)
    D->>LVM: LicensesViewModel()
    MW->>D: exec()
    D->>VM: app_name, formatted_version(), etc.
    D->>D: Render About tab
    D->>LVM: license_text, third_party_notices_text
    D->>D: Render Licenses tab (setMarkdown)
    User->>D: Switch to Licenses tab
    User->>D: Close
    D->>MW: reject()
```

## Key Design Decisions

- **Pure-Python ViewModels** — `AboutViewModel` and `LicensesViewModel`
  have no Qt dependency, so they can be tested in headless CI without
  `QApplication`.
- **Lazy import** — `MainWindow._onShowAbout()` imports the ViewModel
  and Dialog at call time, matching the pattern used by `_onOpenSettings()`.
- **macOS integration** — the About action uses `QAction.MenuRole.AboutRole`
  so macOS places it in the application menu automatically.
- **Frozen-mode icon resolution** — `AboutDialog._resolve_icon_path()`
  checks `sys.frozen` / `sys._MEIPASS` for PyInstaller bundles.
- **Two tabs, not three** — License and Third-Party Notices share a single
  scrollable `QTextBrowser` inside one "Licenses" tab rather than each
  getting their own nested tab, to avoid a sprawling dialog while still
  separating metadata from legal text.
- **Repo-root resolver reuse** — `LicenseDocuments.py` (in
  `src/le_beta_vis/common/`) mirrors the frozen/dev path-resolution branch
  already established by `AppInfo._read_pyproject_version()` for reading
  `pyproject.toml` at the repo root: dev mode anchors via
  `Path(__file__).resolve().parents[3]`, frozen mode reads from
  `sys._MEIPASS`. `LICENSE` and `THIRD_PARTY_NOTICES.md` are bundled into
  PyInstaller builds via matching `datas` tuples in `packaging/lbnlvis.spec`.
- **Graceful degradation + test guard** — if either file is missing at
  runtime, `LicenseDocuments.py` logs a warning and returns a fallback
  string instead of crashing the dialog. `tests/test_LicensesViewModel.py`
  separately guards that both files exist on disk in the source checkout,
  so a renamed or deleted file fails CI immediately rather than silently
  degrading in a release build.
- **Repository URL derived from `pyproject.toml`, not hardcoded** —
  `AppInfo.py` reads `[project.urls].Repository` from the same bundled/dev
  `pyproject.toml` it already parses for `APP_VERSION` (`_load_pyproject()`
  is shared by both), exposed as `APP_REPOSITORY_URL`. `AboutViewModel`
  delegates `repository_url` to that constant and derives `license_url` as
  `f"{repository_url}/blob/main/LICENSE"` — a "View License" link under the
  version, in `AboutDialog._buildLicenseLink()`. A network call to resolve
  the GitHub default branch was considered and rejected: the dialog must
  stay usable offline (an LBNL lab environment may not have internet
  access), so `main` is a static assumption rather than looked up live.
  The same value is centralized as `AppInfo.APP_REPOSITORY_BLOB_BASE_URL`
  so `AboutViewModel.repository_blob_base_url` and
  `LicenseDocuments._rewrite_relative_links()` (below) share one constant
  instead of each hardcoding `/blob/main/`.
- **Relative links rewritten at read time, not at click time** —
  `THIRD_PARTY_NOTICES.md` is authored for GitHub's web UI and a local
  markdown editor, so it correctly contains repo-relative link targets
  (e.g. `pyproject.toml`, `src/le_beta_vis/export/fonts/LICENSE_DEJAVU`)
  that resolve fine in both of those contexts. Neither assumption holds
  once the text is embedded in this dialog, so an earlier version of this
  feature intercepted `QTextBrowser::anchorClicked` and rewrote links at
  click time — that worked but coupled the fix to Qt and only protected
  this one widget. Instead, `LicenseDocuments.get_third_party_notices_text()`
  runs the raw file through `_rewrite_relative_links()` (a small regex over
  markdown `](target)` spans) before returning it, so every consumer of
  `LicensesViewModel.third_party_notices_text` — Qt or otherwise — already
  sees absolute URLs. This keeps `THIRD_PARTY_NOTICES.md` itself untouched
  (still correct on GitHub and in local editors) with zero risk of a
  generated artifact drifting out of sync, since there is structurally only
  one file. `AboutDialog._buildLicensesTab()` can therefore stay at Qt's
  plain default, `setOpenExternalLinks(True)`.
