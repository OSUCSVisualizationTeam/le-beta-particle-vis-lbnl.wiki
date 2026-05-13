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
        +EventRepository eventRepository
        +ThumbnailLoaderService thumbnailService
        +EventHandlerInterface eventHandler
        +ZMQEventHandlerSource eventSource
        +bool isLiveMode
        +shutdown()
        -_createEventRepository() EventRepository
        -_createThumbnailService() ThumbnailLoaderService
        -_createEventSource() ZMQEventHandlerSource
    }
    class MainWindow {
        -MainViewModel viewModel
        -RawDataViewModel rawDataViewModel
        -HistoricalViewModel historicalViewModel
        -MainWindowStatusViewModel statusViewModel
        -RawDataView rawDataView
        -HistoricalView historicalView
        -QTabWidget tabs
        -_setupWindowIdentity()
        -_setupWindowGeometry()
        -_setupCentralWidget()
        -_setupViewModels()
        -_setupStatusBar()
        -_setupViews()
        +setupMenuBar()
        -_setupFileMenu(menuBar)
        -_setupViewMenu(menuBar)
        -_setupHelpMenu(menuBar)
        +closeEvent(event)
        +onOpenFile()
        -_openClusterInRawData(cluster)
        -_onShowAbout()
        -_onEnterScreensaver()
        -_onOpenSettings()
        -_onExportFilterPreset()
        -_onImportFilterPreset()
    }
    class RawDataViewModel
    class HistoricalViewModel

    MainWindow --> MainViewModel
    MainWindow --> RawDataViewModel
    MainWindow --> HistoricalViewModel
    MainViewModel --> EventRepository
    MainViewModel --> ThumbnailLoaderService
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
    MVM->>MVM: _createEventSource()
    MVM->>MVM: eventSource.start()
    MW->>MW: _setupWindowIdentity()
    MW->>MW: _setupWindowGeometry()
    MW->>MW: _setupCentralWidget()
    MW->>MW: _setupViewModels()
    MW->>RDVM: RawDataViewModel(configService, physicsManager)
    MW->>RDVM: clusterAnalysisViewModel.setClusterExtractor(...)
    MW->>HVM: HistoricalViewModel(cfg, physics, repo, thumbService)
    MW->>MW: _setupStatusBar()
    MW->>MW: _setupViews()
    MW->>MW: setupMenuBar()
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
- **Event infrastructure owned by ViewModel** -- `EventHandler` (the
  pub/sub dispatcher) and `ZMQEventHandlerSource` (the ZMQ SUB reader
  that feeds it) are created and started in `MainViewModel.__init__`.
  `MainWindow._onEnterScreensaver` passes `config`, `eventHandler`,
  `repository`, `physics`, and `thumbnailService` to `LiveModeViewModel`.
  On exit, `shutdown()` stops the source and handler workers in order.
- **Help → About** -- `_setupHelpMenu` adds an About action. On macOS it
  uses `AboutRole` so the item appears in the application menu. The handler
  `_onShowAbout` lazy-imports `AboutViewModel` and `AboutDialog`.
- **File → Import / Export Filter Preset…** -- Two actions in `_setupFileMenu` (shortcuts `Ctrl+Shift+I` / `Ctrl+Shift+E`) let users save and reload the current filter stack as a `.rcfilt` file. Both handlers lazy-import from `FilterPresetService`; the export handler also shows `_SaveFilterPresetDialog` for annotation entry. See [Interactive Filter Stack — Preset Persistence](Front-Design-Interactive-Filter-Stack#preset-persistence) for the full format and sequence diagrams.
