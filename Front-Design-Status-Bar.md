# Front — MainWindow Status Bar

The global status bar is the app-wide surface on `MainWindow` for two concerns:

1. **EventHandler messages** — info, warning, and error logs are rendered with
   severity-distinct styling so scientists see what the app is doing without
   opening a log file.
2. **Progress indicator** — a small multi-token API lets any long-running
   operation (export, classification, prefetch) surface progress in a single
   shared surface instead of each spinning up a modal dialog.

It is distinct from `RawDataView`'s local tool-hint / pixel-info bar, which
remains view-local because pixel readout only has meaning in Raw Data.

Stale messages auto-clear after a configurable idle window
(`gui:window:status_bar_clear_timeout_s`, default 5 seconds). Set to `0` to
disable. Active progress rows are unaffected.

## Class Diagram

```mermaid
classDiagram
    class MainWindowStatusViewModel {
        -EventHandlerInterface _event_handler
        -float _clear_timeout_s
        -str _message
        -Severity _severity
        -Dict~str,_ProgressState~ _progress
        -Optional~Timer~ _clear_timer
        -List~str~ _subscription_ids
        +message: str
        +severity: Severity
        +clear_timeout_s: float
        +active_progress: list~ProgressSnapshot~
        +set_message(text, severity=Severity.INFO)
        +clear_message()
        +begin_progress(label, cancelable) str
        +update_progress(token, fraction, message)
        +end_progress(token)
        +request_cancel(token)
        +add_cancel_callback(token, cb)
        +add_message_changed_callback(cb)
        +add_progress_changed_callback(cb)
        +shutdown()
    }

    class Severity {
        <<enumeration>>
        NONE
        INFO
        WARNING
        ERROR
    }

    class ProgressSnapshot {
        +str token
        +str label
        +float fraction
        +Optional~str~ message
        +bool cancelable
    }

    MainWindowStatusViewModel --> Severity
    MainWindowStatusViewModel --> ProgressSnapshot
```

## Event → Message Flow

EventHandler dispatches log envelopes on per-event-type daemon threads. The
ViewModel marshals back to the Qt main thread via `QMetaObject.invokeMethod`
with `Qt.AutoConnection` per project convention.

```mermaid
sequenceDiagram
    participant Producer as Log Producer
    participant EH as EventHandler
    participant VM as MainWindowStatusViewModel
    participant MW as MainWindow (View)
    participant T as Clear Timer

    Producer->>EH: dispatch(EventEnvelope "log.warning")
    EH->>VM: _on_log_event(envelope)  [worker thread]
    VM->>VM: set_message(text, WARNING)
    VM->>T: cancel existing + start new (5s)
    VM-->>MW: on_message_changed callback
    MW->>MW: QMetaObject.invokeMethod(_onStatusMessageChanged, AutoConnection)
    MW->>VM: message, severity
    MW->>MW: update QLabel text + stylesheet

    Note over T: 5 seconds of silence elapse
    T-->>VM: _on_clear_timer_fired()
    VM->>VM: clear message, severity to NONE
    VM-->>MW: on_message_changed callback
    MW->>MW: clear QLabel
```

## Progress Token Lifecycle

Any producer can call `begin_progress` from any thread. The returned token
scopes subsequent `update_progress` / `end_progress` / `request_cancel`
calls. Multiple concurrent operations are supported; the View renders up to
three rows inline and collapses the rest into a "+N more" overflow. When
`ProgressSnapshot.message` is non-empty the View adds a second `QLabel`
with `"— {message}"` alongside the main label in the same progress row.

```mermaid
sequenceDiagram
    participant Consumer as Export Service
    participant VM as MainWindowStatusViewModel
    participant MW as MainWindow (View)

    Consumer->>VM: begin_progress("Exporting", cancelable=True)
    VM-->>Consumer: token
    VM-->>MW: on_progress_changed
    MW->>MW: render QProgressBar (indeterminate) + cancel button

    Consumer->>VM: add_cancel_callback(token, on_cancel)

    loop N updates
        Consumer->>VM: update_progress(token, fraction, message)
        VM-->>MW: on_progress_changed
        MW->>MW: QProgressBar.setValue(...)
    end

    alt User clicks cancel
        MW->>VM: request_cancel(token)
        VM->>Consumer: on_cancel()
        Consumer->>VM: end_progress(token)
    else Normal completion
        Consumer->>VM: end_progress(token)
    end

    VM-->>MW: on_progress_changed
    MW->>MW: remove row
```

## Threading Notes

- `EventHandler` invokes callbacks on per-event-type daemon threads. A single
  `threading.Lock` guards the ViewModel's mutable state.
- Observer callbacks are fired with the lock **released** to avoid deadlocks
  if a View slot calls back into the ViewModel synchronously.
- The auto-clear `threading.Timer` is `daemon=True`. On each new message the
  existing timer is cancelled and a fresh one scheduled.
- `shutdown()` cancels any pending timer and also unregisters every
  EventHandler subscription via `_event_handler.unregister(cb_id)` to
  prevent callbacks firing after the window closes.

## Configuration

| Key | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `gui:window:status_bar_clear_timeout_s` | Integer | `5` | Seconds after which a stale message is auto-cleared. `0` disables auto-clear. |

## Non-Goals

- Does not replace `RawDataView._createStatusBar()` — that remains a view-local
  tool-hint HUD.
- No message history / notification center. A short-lived bar is sufficient;
  the log file is the permanent record.
- Does not define any new event types; it consumes existing `log.*` envelopes
  published via the logging bridge.
