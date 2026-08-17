# Splash Screen & Startup Readiness

Gates `MainWindow` behind a splash screen that waits on real backend prerequisites (EPS sockets bound, MySQL connected) instead of a fixed sleep, and masks the macOS import-lag/GIL-stall delay described in [issue #207](https://github.com/OSUCSVisualizationTeam/le-beta-particle-vis-lbnl/issues/207).

## Why it exists

Before this feature, `app.py` fired `ServicesManager.start_all()` (EPS + file-ingestion daemon threads) and immediately constructed and showed `MainWindow`, with no wait at all. `EventPersistence.db_connect()` had no retry — on `mysql.connector.Error` it printed and returned `None`, and `initialize_server()` bound the ZMQ sockets and started serving regardless. So EPS always looked "up" to the frontend (`ZMQBasedEventRepository` opens a fresh REQ socket per call and just times out) even when every DB-backed request was guaranteed to fail — the user's first real signal that something was wrong was a confusing per-request timeout deep in Historical Analysis or Raw Data, not a coherent startup state.

Issue #207 separately asked for a splash screen to mask a ~5s blank-window delay on macOS (heavy imports before `QApplication` exists) and to pre-warm `matplotlib`/`cv2`/`mlccd_diffusion` so the first cluster extraction doesn't freeze the UI. A prototype of just that (`feat/splash_screen` branch) was rolled back the same day because the splash only flashed for a few milliseconds and looked like a rendering glitch — nothing it waited on took long enough to justify showing it. Redefining "app ready" to include real backend readiness gives the splash something genuine to wait on, and reusing the same `QSplashScreen` mechanism for both concerns avoided restructuring `app.py`'s startup path twice.

## Requirements catalogue

| # | Requirement | Signal source |
|---|---|---|
| 1 | Heavy imports pre-warmed (`MainWindow`, `ServicesManager`, `mlccd_diffusion`, `cv2`) | Deferred imports inside `main()`, after the splash is visible |
| 2 | Windows `ipc://` bind supported | `IPCFallbackSupport.should_show_ipc_fallback_dialog()` (existing, issue #204) |
| 3 | EPS ZMQ sockets bound + MySQL connected | `eps.startup.status` `EventEnvelope`, broadcast on its own dedicated status bus |
| 4 | Config Manager loaded | Synchronous YAML load, effectively instant — not gated |

Requirement 3 is bounded, not indefinite: `EventPersistence.db_connect()` retries with a fixed backoff up to `eps:db_connect_retry_max_attempts`, then gives up and lets EPS start serving anyway — the existing per-request reconnect-on-demand fallback in `store_fits`/`retrieve_clusters`/etc. still applies after that. The frontend applies its own independent `gui:startup:ready_timeout_ms` so a stuck backend never blocks the window forever.

## Components

| Class / function | File | Purpose |
|---|---|---|
| `EPS_STARTUP_STATUS_EVENT`, `EPSStartupSignals` | `common/EPSStartupSignals.py` | Dedicated producer for `eps.startup.status` envelopes — owns its own `ZMQEventHandlerClient` bound to `eps:status_pub_endpoint` |
| `EventPersistence.db_connect()`, `_publish_initial_status()`, `_maybe_rebroadcast_status()` | `backend/EventPersistenceService.py` | Bounded retry/backoff on MySQL connect; publishes status once sockets bind, then re-broadcasts for a bounded window |
| `StartupReadinessViewModel`, `StartupReadinessSnapshot` | `frontend/viewmodels/StartupReadinessViewModel.py` | Pure-Python ViewModel — registers a callback on an injected `EventHandlerInterface`, exposes `poll()` for a timer-driven View |
| `SplashScreenView` | `frontend/widgets/SplashScreenView.py` | Thin `QSplashScreen` wrapper — polls the ViewModel on a `QTimer`, shows status text, hands off to `MainWindow` once ready |

### Adding a new startup `ipc://` bind? Do this

`eps:status_pub_endpoint` is itself a new startup-time `ipc://` bind, so it had to follow the exact checklist from [Front-Design-IPC-Fallback-Dialog](Front-Design-IPC-Fallback-Dialog):

1. Add the config key to `STARTUP_IPC_BIND_KEYS` in `common/StartupIPCBindRegistry.py`.
2. Route the `.bind()` call through `bind_key=<key>` at `ZMQEventHandlerClient` construction (`EPSStartupSignals` does this internally).
3. Add the key to `_ENDPOINT_LABELS` in `IPCFallbackViewModel.py` — a module-level assert checks this list stays in sync with `STARTUP_IPC_BIND_KEYS`, so a mismatch fails fast (at import time, not just in tests). `IPCFallbackDialogView` needed no change — it iterates `self._vm.rows` generically, so the fifth row appeared automatically.

Any future startup `ipc://` bind (a new data channel, a second status channel for a distributed EPS node, etc.) must follow the same three steps.

**A fourth step matters just as much:** every call site that reads the new key must pass an explicit default to `config.get(key, default)`, never call it bare. `eps:status_pub_endpoint` itself shipped without this and broke returning users whose on-disk config predated the key — `config.get(key)` silently returned `None` instead of the schema default, which defeated `any_startup_key_uses_ipc_scheme()`'s Windows-fallback detection. Fixed in commit `5f45921`; see [Front-Design-IPC-Fallback-Dialog](Front-Design-IPC-Fallback-Dialog) for the full writeup and the reference implementation (`IPCFallbackSupport.any_startup_key_uses_ipc_scheme()`, resolving via `config.get_metadata()[key]["default"]`).

## Why a dedicated status channel, not the log bus

`eps.startup.status` is a distinct `EventEnvelope` type from `log.*` events — semantically unrelated to log forwarding, so it gets its own dedicated producer (`EPSStartupSignals`) and its own endpoint (`eps:status_pub_endpoint`), entirely separate from `ZMQEventLoggingHandler`'s log-forwarding socket (`event_handler:zmq_pub_endpoint`). This is a deliberate separation-of-concerns choice: the long-term direction for this project is running EPS across distributed nodes on separate machines, and coupling the status/health channel to the log channel (one socket, one endpoint, implicitly one machine) would work against that. Keeping them independent from day one costs nothing now and avoids untangling a shared transport later.

## The "slow joiner" race, and how it's handled

ZMQ pub/sub has a well-known "slow joiner" problem: a message published before the subscriber's `SUB` socket finishes connecting/subscribing is lost, with no re-delivery. Two mitigations, both cheap:

- `app.py` starts the temporary startup-phase `ZMQEventHandlerSource` **before** calling `ServicesManager.start_all()`, so it's already subscribing by the time EPS's status `PUB` socket binds (ZMQ `connect()` succeeds asynchronously even before the peer exists).
- `EventPersistence.initialize_server()` re-broadcasts the current status envelope every `eps:startup_status_broadcast_interval_ms` for a bounded `eps:startup_status_broadcast_window_ms` after binding (piggybacked on the existing 100ms poll loop — no new thread), so even a missed first message is followed by a fresh one within one interval. The heartbeat stops once the window elapses — no ongoing runtime overhead.

`tests/test_live_startup_readiness.py::test_live_late_subscriber_still_converges` is the regression tripwire for this specifically — it deliberately starts the publisher before any subscriber exists and asserts convergence anyway.

## `sockets_bound` is EPS's final word

`StartupReadinessViewModel.poll()` treats `sockets_bound=True` alone as sufficient to set `ready=True` (with `degraded=True` if `db_connected` is still `False`), rather than requiring both flags before proceeding. Reasoning: by the time EPS binds its sockets, `db_connect()` has already fully resolved — either connected, or exhausted its own retry budget and given up — so `sockets_bound=True` is EPS's definitive answer for this session, not a partial one. Waiting out the frontend's own `gui:startup:ready_timeout_ms` on top of that would just be a redundant wait. That timeout exists purely to guard the case where EPS never reports in at all (its thread crashed before publishing anything, or its message never arrived).

## Sequence

```mermaid
sequenceDiagram
    participant App as app.py main()
    participant Splash as SplashScreenView
    participant VM as StartupReadinessViewModel
    participant Source as ZMQEventHandlerSource
    participant Services as ServicesManager
    participant EPS as EventPersistence (EPS thread)

    App->>App: QApplication created; splash shown + vsync-wait
    App->>App: deferred imports (MainWindow, ServicesManager, mlccd_diffusion, cv2)
    App->>App: IPC fallback probe (issue #204), unchanged
    App->>Source: start() — subscribes to eps.startup.status
    App->>Services: start_all()
    Services->>EPS: EventPersistence(startup_signals=...)
    EPS->>EPS: db_connect() — bounded retry loop
    EPS->>Source: publish_status(db_connected, sockets_bound=False) per failed attempt
    EPS->>EPS: initialize_server() binds fits/cluster/command sockets
    EPS->>Source: publish_status(sockets_bound=True, db_connected=<final>)
    EPS->>Source: re-broadcast burst for startup_status_broadcast_window_ms
    App->>Splash: SplashScreenView(splash, vm, poll_interval_ms).begin(on_ready)
    loop every poll_interval_ms
        Splash->>VM: poll()
        VM-->>Splash: StartupReadinessSnapshot
        Splash->>Splash: splash.showMessage(snapshot.message)
    end
    alt sockets_bound True (before or after ready_timeout_ms)
        VM-->>Splash: ready=True
        Splash->>App: on_ready(snapshot)
        App->>App: tear down startup-phase bus
        App->>App: MainWindow(); degraded? statusViewModel.set_message(WARNING)
        App->>App: window.show(); splash.finish(window)
    end
```

## Design notes

- **`MainWindowStatusViewModel.set_message(msg, severity=Severity.WARNING)`** is reused as-is for the degraded-mode banner — no new status-bar mechanism was introduced (`MainWindow.py:424` already used this pattern for a different warning).
- **No automated UI test for `SplashScreenView`/`app.py`** — per the project's testing convention, no `QApplication` in the regular suite, and the recorded-bug exception for UI tests doesn't apply here (this is a new feature, not a bug fix). Verified manually instead (see Testing below).
- **`EventPersistence`/`EPSRunner` were modified directly**, not behind an interface + NoOp + `team-tasks.md` cross-team task (the project's normal rule for the shared EPS area) — see `team-tasks.md` for why.

## Future work: a remediation command

The event bus this feature introduces is one-directional today (EPS → frontend). A natural extension: give the degraded-mode warning banner a "Retry" affordance that sends a new command over the *existing* `command_ipc` REQ/REP channel (alongside the current `Kill`/`Stop`/`Start`) to trigger another `db_connect()` attempt without restarting the whole app. Not built as part of this change — noted here for discoverability when it becomes worth doing.

## Testing

Headless, no `QApplication`, per project convention:

```bash
uv run pytest tests/test_EPSStartupSignals.py \
              tests/test_EPSRunner.py \
              tests/test_EventPersistenceService.py \
              tests/test_StartupReadinessViewModel.py \
              tests/test_StartupIPCBindRegistry.py
```

A live/manual-verification suite (real ZMQ sockets, a real `EventPersistence` background thread, real retry/backoff timing) is gated behind `LBNLVIS_LIVE_TESTS=1`:

```bash
LBNLVIS_LIVE_TESTS=1 uv run pytest tests/test_live_startup_readiness.py -v
```

It covers the full publish → subscribe round trip, the deliberately-reversed late-subscriber ordering (the slow-joiner regression tripwire), and a real MySQL connection failure (bad credentials against `127.0.0.1`, so it fails fast whether or not a real server is listening) proving the bounded-retry-then-serve-anyway contract against real timing.
