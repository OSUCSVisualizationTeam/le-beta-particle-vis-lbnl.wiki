# Windows IPC Fallback Dialog

Startup gate that offers a `tcp://` fallback for the five `ipc://` sockets bound at application launch, when `ipc://` is detected as unusable on this machine (Windows). See [issue #204](https://github.com/OSUCSVisualizationTeam/le-beta-particle-vis-lbnl/issues/204).

## Why it exists

`pyzmq` on Windows cannot bind `ipc://` endpoints — the bind raises `zmq.ZMQError: Protocol not supported (addr='ipc:///tmp/EPCEvents.ipc')` regardless of path, across many recent PyPI wheel versions (see `zeromq/pyzmq` issues #1462 and #1959). Before this feature, this crashed the app immediately on launch (`event_handler:zmq_pub_endpoint`, bound eagerly in `EPSRunner.__init__`) while the three EPS data sockets (`eps:fits_ipc`, `eps:cluster_ipc`, `eps:command_ipc`) failed silently — `EPSRunner.run()`'s broad `except Exception` logged the failure but left the app looking "up" with a dead backend.

Since a path fix is not reliable on Windows `pyzmq` builds, the durable fix is a one-time TCP fallback: probe at launch, and if `ipc://` is unusable, let the user redirect all five endpoints to `tcp://host:port` before the app proceeds any further.

## Components

| Class / function | File | Purpose |
|---|---|---|
| `STARTUP_IPC_BIND_KEYS`, `assert_ipc_bind_key_registered`, `bind_tracked_ipc_socket` | `common/StartupIPCBindRegistry.py` | Registry of the five config keys bound as `ipc://` at startup; a guarded `.bind()` wrapper that raises if a key isn't registered |
| `is_ipc_bind_supported`, `any_startup_key_uses_ipc_scheme`, `should_show_ipc_fallback_dialog`, `find_free_tcp_ports` | `common/IPCFallbackSupport.py` | The launch-time probe and the single entry point `app.py` calls |
| `IPCFallbackViewModel`, `IPCFallbackEndpointRow` | `frontend/viewmodels/IPCFallbackViewModel.py` | Pure-Python ViewModel: 5 editable host/port rows, all-or-nothing save |
| `IPCFallbackDialogView` | `frontend/widgets/IPCFallbackDialogView.py` | Non-dismissible dialog (no close button, Escape ignored); Save / Quit |

### Adding a new startup `ipc://` bind? Do this

1. Add the config key to `STARTUP_IPC_BIND_KEYS` in `common/StartupIPCBindRegistry.py`.
2. Route the `.bind()` call through `bind_tracked_ipc_socket(socket, config, key)` (or, for a config-agnostic client like `ZMQEventHandlerClient`, pass `bind_key=<key>` at construction).
3. Add the key to `_ENDPOINT_LABELS` in `IPCFallbackViewModel.py` — a module-level assert already checks this list stays in sync with `STARTUP_IPC_BIND_KEYS`, so a mismatch fails fast in tests.

Skipping step 1 makes the bind raise `RuntimeError` immediately (visible in dev/tests). Skipping step 3 would silently reintroduce partial Windows breakage for the new socket — the assert in `IPCFallbackViewModel.py` is the guard against that.

**Step 4 — resolve the new key's default explicitly wherever it's read.** Any call site that reads a `STARTUP_IPC_BIND_KEYS` value must pass an explicit default to `config.get(key, default)` — never call it bare. `YAMLBackedConfigurationService.get()` returns `None` on a cache miss with no fallback to `defaults.yaml` unless a default is supplied, and a returning user's on-disk config predating the new key has no entry for it. A bare `config.get(key)` then silently returns `None`, which `any_startup_key_uses_ipc_scheme()` cannot distinguish from an explicitly-cleared value — this defeated Windows fallback-dialog detection entirely until fixed in commit `5f45921` ("fix: detect newly-added ipc:// bind keys missing from an existing config"). When no fixed constant is available at the call site, resolve the default via `config.get_metadata()[key]["default"]` first (`get_metadata()` always reflects the full bundled `defaults.yaml` schema regardless of what's persisted to disk) — see `any_startup_key_uses_ipc_scheme()` in `IPCFallbackSupport.py` for the reference implementation, and `tests/test_IPCFallbackSupport.py::test_true_when_key_absent_from_existing_config` / `::test_true_when_windows_and_new_key_absent_from_existing_config` for the regression coverage.

`StartupIPCBindRegistry.bind_tracked_ipc_socket()` itself still has this gap (`config.get(key)`, no default) — not yet triggered because its three current keys all predate any deployed config, but a future key routed through it instead of the `EPSStartupSignals`-style construction would reproduce the same class of bug. Flagged, not yet fixed.

## Logging: console-only, not the event bus

Every module in this feature (`StartupIPCBindRegistry`, `IPCFallbackSupport`, `IPCFallbackViewModel`) logs via a plain `logging.getLogger(__name__)` and never calls `attach_to_root_logger`. This is deliberate: the probe exists precisely because the ZMQ event bus may not be usable yet, so its own diagnostics can't depend on that bus without becoming circular (a log line explaining the bus can't bind would itself require the bus). The probe and dialog always run in `app.py` before `ServicesManager()` → `EPSRunner.__init__` attaches the ZMQ logging handler to the root logger, so every log call in this feature reaches only the console `StreamHandler` installed by `logging.basicConfig()` in `app.py:main()`.

## Sequence

```mermaid
sequenceDiagram
    participant App as app.py main()
    participant Probe as IPCFallbackSupport
    participant VM as IPCFallbackViewModel
    participant Dialog as IPCFallbackDialogView
    participant Config as YAMLBackedConfigurationService

    App->>Probe: should_show_ipc_fallback_dialog(config)
    alt not Windows, or all keys already tcp://
        Probe-->>App: False (no real bind probe run)
        App->>App: proceed to ServicesManager() as normal
    else Windows and any key still ipc://
        Probe->>Probe: is_ipc_bind_supported() — real throwaway bind
        Probe-->>App: True (dialog needed)
        App->>VM: IPCFallbackViewModel(config)
        VM->>Probe: find_free_tcp_ports(5)
        VM->>VM: build 5 rows: 127.0.0.1 + free port
        App->>Dialog: IPCFallbackDialogView(vm)
        Dialog->>Dialog: exec()
        alt user clicks Save
            Dialog->>VM: save()
            VM->>VM: validate all 5 rows
            alt valid
                VM->>Config: set(key, "tcp://host:port") x5
                Dialog->>Dialog: QMessageBox.information("Exit" only)
                Dialog->>Dialog: accept()
            else invalid
                Dialog->>Dialog: QMessageBox.critical(last_error)
                Note over Dialog: dialog stays open
            end
        else user clicks Quit
            Dialog->>Dialog: QMessageBox.warning(Yes/No, default No)
            alt Yes
                Dialog->>VM: quit()
                Dialog->>Dialog: reject()
            end
        end
        App->>App: sys.exit(0) — unconditional after dialog closes
    end
```

## Design notes

- **Probe endpoint is a placeholder** (`ipc://le_beta_vis_probe.ipc`) — the Windows failure is protocol-level, not path-level, so no real filesystem path is needed to detect it.
- **All-or-nothing save**: `IPCFallbackViewModel.save()` validates all five rows before persisting any of them, so a partially-valid save can never leave the five endpoints in a mixed `ipc://`/`tcp://` state.
- **Unconditional `sys.exit(0)`** after the dialog closes, regardless of Save or Quit — the five config values are only read once at construction time further down the call chain, so this run never proceeds into `ServicesManager()`; a relaunch re-reads the persisted YAML fresh.
- **No result page inside the dialog** — outcomes surface via `QMessageBox.information`/`.critical`/`.warning` only, per the project convention against `QStackedWidget` result pages.
- **Quit button uses `styleRole="secondary"`, not `"destructive"`** — the dark-red destructive style is reserved for data-loss actions (e.g. Restore Defaults); declining the fallback isn't a data-loss action.

## Testing

Headless, no `QApplication`, per project convention:

```bash
uv run pytest tests/test_StartupIPCBindRegistry.py \
              tests/test_IPCFallbackSupport.py \
              tests/test_IPCFallbackViewModel.py
```

A live/manual-verification suite (real sockets, real config I/O, and a real `QApplication` dialog smoke test) is gated behind `LBNLVIS_LIVE_TESTS=1` — see `tests/test_live_ipc_fallback.py` and the "Live/manual-verification tests" section in [Team Standards for Development](<Team Standards for Development>). This is how the fix was verified on a real Windows machine: the platform-expectation test fails pre-fix (documenting the crash) and passes post-fix.
