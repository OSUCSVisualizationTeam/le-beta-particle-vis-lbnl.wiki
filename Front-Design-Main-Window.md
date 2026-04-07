# Main Window

**View:** `frontend/MainWindow.py`
**ViewModel:** `frontend/viewmodels/MainViewModel.py`

## Overview

`MainWindow` is the top-level `QMainWindow` shell. It owns the tab widget
that switches between Raw Data Analysis and Historical Analysis, the
application menu bar, and delegates all service/repository construction to
`MainViewModel`.

## Architecture

```mermaid
classDiagram
    class MainViewModel {
        +ConfigurationService configService
        +PhysicsConversionManager physicsManager
        +ZMQBasedEventRepository eventRepository
        +PrefetchingThumbnailLoaderService thumbnailService
        +bool isLiveMode
        -_createEventRepository() ZMQBasedEventRepository
        -_createThumbnailService() PrefetchingThumbnailLoaderService
    }
    class MainWindow {
        -MainViewModel viewModel
        -RawDataViewModel rawDataViewModel
        -HistoricalViewModel historicalViewModel
        -RawDataView rawDataView
        -HistoricalView historicalView
        -QTabWidget tabs
        -_setupWindowIdentity()
        -_setupWindowGeometry()
        -_setupCentralWidget()
        -_setupViewModels()
        -_setupViews()
        -_bindCallbacks()
        +setupMenuBar()
        -_setupFileMenu(menuBar)
        -_setupViewMenu(menuBar)
        -_setupHelpMenu(menuBar)
        -_onShowAbout()
    }
    class RawDataViewModel
    class HistoricalViewModel

    MainWindow --> MainViewModel
    MainWindow --> RawDataViewModel
    MainWindow --> HistoricalViewModel
    MainViewModel --> ZMQBasedEventRepository
    MainViewModel --> PrefetchingThumbnailLoaderService
```

`MainViewModel` owns the infrastructure services so that `MainWindow` (a
View) never directly constructs repositories or background services. Child
ViewModels receive these dependencies via constructor injection.

## Initialization Sequence

```mermaid
sequenceDiagram
    participant App as QApplication
    participant MW as MainWindow
    participant MVM as MainViewModel
    participant RDVM as RawDataViewModel
    participant HVM as HistoricalViewModel

    App->>MW: __init__()
    MW->>MVM: MainViewModel()
    MVM->>MVM: _createEventRepository()
    MVM->>MVM: _createThumbnailService()
    MW->>MW: _setupWindowIdentity()
    MW->>MW: _setupWindowGeometry()
    MW->>MW: _setupCentralWidget()
    MW->>MW: _setupViewModels()
    MW->>RDVM: RawDataViewModel(configService, physicsManager)
    MW->>HVM: HistoricalViewModel(cfg, physics, repo, thumbService)
    MW->>MW: _setupViews()
    MW->>MW: setupMenuBar()
    MW->>MW: _bindCallbacks()
```

## Key Design Decisions

- **Services owned by ViewModel** -- `ZMQBasedEventRepository` and
  `PrefetchingThumbnailLoaderService` are created by `MainViewModel` factory
  methods, keeping infrastructure out of the View layer.
- **Slim orchestrator `__init__`** -- each concern (identity, geometry,
  widgets, view-models, views, menus, callbacks) lives in its own private
  helper for readability.
- **`setupMenuBar` stays public** -- it follows the conventional Qt pattern
  and is called from `__init__`.
- **Help → About** -- `_setupHelpMenu` adds an About action. On macOS it
  uses `AboutRole` so the item appears in the application menu. The handler
  `_onShowAbout` lazy-imports `AboutViewModel` and `AboutDialog`.
