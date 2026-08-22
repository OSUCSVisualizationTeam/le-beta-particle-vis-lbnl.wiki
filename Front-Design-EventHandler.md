# EventHandler — Push Messaging Infrastructure

> This is shared infrastructure, not a frontend-only component — real backend producers (`EPSRunner`, via `EPSStartupSignals` and `ZMQEventLoggingHandler`) publish through this bus with no GUI dependency at all. It's filed under [Frontend Design](<Frontend-Design>) because that's where its primary consumers (Live Mode, log forwarding, startup readiness) are documented, and it's also linked from [Backend Design](<Backend-Design>)'s Shared Infrastructure table.
>
> **Naming collision:** `backend/InitializePolling.py` defines its own unrelated `class EventHandler(FileSystemEventHandler)` (watchdog's filesystem event handler, part of the [File Ingestion Pipeline](<Backend-Design-File-Ingestion>)). Same name, different subsystem — don't confuse the two when grepping the codebase.

Transport-agnostic publish/subscribe mechanism used for backend → frontend push messages (classified clusters, log records, and — eventually — actionable prompts). Sits alongside the REQ/REP `ZMQBasedEventRepository`: that one answers queries; this one delivers events the frontend did not ask for.

## Why it exists

Every new backend → frontend push surface shares the same shape: the backend needs to emit a named event with a JSON payload, and the frontend needs to react on a worker thread without blocking the UI. Before this component existed, each consumer would have had to reimplement:

- A ZMQ SUB socket and a dedicated recv thread
- JSON deserialization and envelope validation
- Per-event-type queueing + backpressure
- Reconnect and degraded-mode handling
- Coexistence with other consumers bound to the same endpoint

`EventHandler` centralizes that work so Live Mode, log forwarding, and the future actionable-error overlay all ride the same pipe.

## Architecture

### Components

| Class | File | Purpose |
|-------|------|---------|
| `EventEnvelope` | `common/EventEnvelope.py` | Frozen dataclass + JSON wire format |
| `EventHandlerInterface` | `common/EventHandlerInterface.py` | ABC: register/unregister/dispatch/shutdown |
| `EventHandlerExceptions` | `common/EventHandlerExceptions.py` | `QueueFullError`, `EventHandlerShutdownError`, … |
| `CallbackRegistry` | `common/CallbackRegistry.py` | Thread-safe UUID → callback map |
| `EventDispatchQueue` | `common/EventDispatchQueue.py` | Bounded queue + worker thread for one event type |
| `EventHandler` | `common/EventHandler.py` | Concrete impl — owns registry + per-type queues |
| `EventHandlerClient` | `common/EventHandlerClient.py` | Publisher ABC |
| `ZMQEventHandlerClient` | `common/ZMQEventHandlerClient.py` | `zmq.PUB` publisher |
| `ZMQEventHandlerSource` | `common/ZMQEventHandlerSource.py` | `zmq.SUB` reader, owns recv thread |
| `ZMQEventLoggingHandler` | `common/ZMQEventLoggingHandler.py` | `logging.Handler` that publishes log records |
| `ActionableEvent` / `ActionDescriptor` | `common/ActionableEvent.py` | Stub dataclasses for the actionable-error follow-up |
| `ActionRegistry` / `NoOpActionRegistry` | `common/ActionRegistry.py` | Stub ABC for the actionable-error follow-up |

### Class diagram

```mermaid
classDiagram
    class EventEnvelope {
        +int schema
        +str name
        +str id
        +str timestamp
        +str source
        +Dict payload
        +Optional actionable
        +to_json_bytes() bytes
        +from_json_bytes(b) EventEnvelope
        +topic_bytes() bytes
    }

    class EventHandlerInterface {
        <<abstract>>
        +register_callback(name, cb) str
        +register_batch_callback(name, cb) str
        +unregister(cb_id) bool
        +unregister_all(name) int
        +dispatch(envelope)
        +shutdown(timeout_ms)
    }

    class EventHandler {
        -CallbackRegistry _registry
        -Dict~str, EventDispatchQueue~ _queues
        -ConfigurationService _config
        +register_callback(name, cb) str
        +dispatch(envelope)
        +shutdown(timeout_ms)
    }

    class CallbackRegistry {
        -RLock _lock
        -Dict _entries
        +register(name, cb, is_batch) str
        +unregister(cb_id) bool
        +snapshot_single(name) List
        +snapshot_batch(name) List
    }

    class EventDispatchQueue {
        -Queue _queue
        -Thread _thread
        -OverflowPolicy _policy
        +dispatch(envelope)
        +shutdown(timeout_ms)
    }

    class EventHandlerClient {
        <<abstract>>
        +publish(envelope)
        +close()
    }

    class ZMQEventHandlerClient {
        -zmq.Socket _socket
        +publish(envelope)
        +close()
    }

    class ZMQEventHandlerSource {
        -zmq.Socket _socket
        -Thread _thread
        -EventHandlerInterface _handler
        +start()
        +shutdown(timeout_ms)
        +connected bool
    }

    class ZMQEventLoggingHandler {
        -EventHandlerClient _client
        -str _source
        +emit(record)
    }

    EventHandlerInterface <|.. EventHandler
    EventHandler *-- CallbackRegistry
    EventHandler *-- EventDispatchQueue
    EventHandlerClient <|.. ZMQEventHandlerClient
    ZMQEventHandlerSource --> EventHandlerInterface : dispatch()
    ZMQEventLoggingHandler --> EventHandlerClient : publish()
    ZMQEventHandlerClient ..> EventEnvelope : serializes
    ZMQEventHandlerSource ..> EventEnvelope : deserializes
```

### Wire format

Messages flow as ZMQ multipart frames:

```
[ topic_bytes ][ envelope_json_bytes ]
```

`topic_bytes = envelope.name.encode("utf-8")`. This lets SUB sockets filter with `setsockopt(zmq.SUBSCRIBE, b"cluster.")` so the frontend never deserializes traffic it does not care about.

`EventEnvelope` is a frozen dataclass:

```python
EventEnvelope(
    schema=1,
    name="cluster.classified",
    id="9c2…",                # uuid4 hex
    timestamp="2026-04-08T18:07:42.913Z",
    source="eps.classifier",
    payload={"fits_id": 42, "cluster_id": 7, "total_energy": 14.1, …},
    actionable=None,          # reserved for the actionable-error follow-up
)
```

## Concurrency model

- **One bounded queue per event type, one daemon worker thread per type.** Queues are created lazily on first `register_callback(name, …)`.
- **Same event type → handlers run sequentially** in registration order. The per-type worker preserves causal order without callback-level locking.
- **Different event types → run in parallel.** Handlers must not share mutable state without their own locking.
- **Callbacks run inside `try/except Exception`.** A faulty handler is logged with `exc_info=True`; the worker continues.
- **Shutdown** sets a stop flag, pushes a sentinel into every queue, and joins all workers with `event_handler:worker_join_timeout_ms`.
- **Backpressure** — per-event-type, configurable:
  - `drop_oldest` *(default)* — keeps the newest N envelopes
  - `drop_newest` — keeps the oldest N envelopes
  - `block` — applies flow control to the publisher (tests / low-volume)
- **Debouncing** — two mechanisms, both per-event-type, both zero-defaulted:
  - `coalesce_ms` — batch envelopes received in the window; delivered to callbacks registered via `register_batch_callback`
  - `throttle_ms` — trailing-edge throttle; drops envelopes arriving sooner than N ms after the previous dispatch

## Sequence diagrams

### Publish → deliver (happy path)

```mermaid
sequenceDiagram
    participant Pub as EPS publisher<br/>(ZMQEventHandlerClient)
    participant ZMQ as ZMQ PUB/SUB
    participant Src as ZMQEventHandlerSource<br/>(recv thread)
    participant H as EventHandler
    participant Q as EventDispatchQueue<br/>(worker thread)
    participant CB as Registered callback

    Pub->>Pub: envelope = EventEnvelope(name, payload, source)
    Pub->>ZMQ: send_multipart([topic, json], DONTWAIT)
    ZMQ-->>Src: poll() → POLLIN
    Src->>Src: recv_multipart() → [topic, json]
    Src->>Src: EventEnvelope.from_json_bytes(json)
    Src->>H: dispatch(envelope)
    H->>Q: put(envelope)
    Q->>Q: worker picks up envelope
    Q->>Q: _should_throttle()?
    Q->>Q: _maybe_coalesce()?
    Q->>CB: callback(envelope)
    CB-->>Q: (returns)
```

### Callback registration & teardown

```mermaid
sequenceDiagram
    participant VM as ViewModel
    participant H as EventHandler
    participant Reg as CallbackRegistry
    participant Q as EventDispatchQueue

    VM->>H: register_callback("cluster.classified", on_cluster)
    H->>Reg: register(name, cb, is_batch=False)
    Reg-->>H: callback_id (uuid hex)
    H->>H: _queues.get(name) is None
    H->>Q: new EventDispatchQueue(name, …)
    Q->>Q: start worker thread
    H-->>VM: callback_id

    Note over VM: …time passes…

    VM->>H: unregister(callback_id)
    H->>Reg: unregister(callback_id)
    Reg-->>H: True
    Note right of Q: Queue stays alive —<br/>other callbacks may<br/>still be registered
```

### SUB outage & reconnect

```mermaid
sequenceDiagram
    participant Src as ZMQEventHandlerSource
    participant Sock as zmq.Socket
    participant Cb as on_connection_changed

    Src->>Sock: recv_multipart()
    Sock-->>Src: raise zmq.ZMQError
    Src->>Src: log warning
    Src->>Cb: on_change(False)
    Src->>Src: backoff = min(backoff*2, max)
    Src->>Src: sleep(backoff)
    Src->>Sock: reconnect
    Sock-->>Src: poll() → POLLIN
    Src->>Cb: on_change(True)
    Src->>Src: backoff = min
```

### Log forwarding

```mermaid
sequenceDiagram
    participant Code as EPS code
    participant Log as Python logging
    participant LH as ZMQEventLoggingHandler
    participant Filter as _ZMQLogFilter
    participant Pub as ZMQEventHandlerClient

    Code->>Log: logger.warning("temp too high")
    Log->>LH: emit(record)
    LH->>Filter: filter(record)
    alt record.name startswith "zmq"
        Filter-->>LH: False (dropped, prevents feedback loop)
    else
        Filter-->>LH: True
        LH->>LH: build envelope name=log.warning, payload
        LH->>Pub: publish(envelope)
        alt publish raises
            LH->>LH: self.handleError(record)
        end
    end
```

## Windows IPC fallback

`ZMQEventHandlerClient.__init__` accepts an optional `bind_key: Optional[str] = None`, threaded through from `attach_to_root_logger(..., bind_key=...)`. When provided on a `bind_or_connect="bind"` client, the key is checked against the Windows IPC fallback dialog's startup-bind registry before the socket binds — see [Front-Design-IPC-Fallback-Dialog](Front-Design-IPC-Fallback-Dialog.md) for why and how.

## Configuration

All keys live in `src/le_beta_vis/config/defaults.yaml` under the `event_handler:` namespace. See [Configuration-Keys](Configuration-Keys.md) for the authoritative list.

Per-event-type overrides follow the pattern `event_handler:<event_name>:<field>`:

```yaml
event_handler:
  cluster.classified:
    queue_size: 200
    overflow_policy: drop_oldest
    coalesce_ms: 250
  log.error:
    overflow_policy: drop_newest
```

`EventHandler` resolves each field as `per-event override → default → hard-coded fallback`.

## Error handling & edge cases

| Condition | Behavior |
|---|---|
| Queue full | Drop per policy. `dropped_total` counter incremented. Warning logged at most once per second per event type. |
| Slow callback | Only blocks its own event type. Other types continue to deliver. |
| Recv thread crash | `ZMQError` / `json.JSONDecodeError` caught, logged, reconnect with exponential backoff. |
| SUB reconnect | `connected` flag flips, `on_connection_changed` callback fires so the View can show a degraded indicator. |
| Publisher transport failure | `zmq.Again` / `zmq.ZMQError` swallowed with a debug log; `logging.Handler.handleError` is the fallback for log-path publishes. |
| Callback raises | Logged with `exc_info=True`, worker continues. |
| ZMQ library's own logs | Dropped by `_ZMQLogFilter` to prevent recursive feedback. |
| Shutdown timeout | Workers that don't join in `worker_join_timeout_ms` are abandoned; daemon threads die with the process. |

## Memory management

- Per-type queues are bounded (`event_handler:default_queue_size`, default 100).
- Callbacks are held by strong reference keyed on UUID — **no `WeakMethod`**. Silent callback death is undiagnosable in a research tool. View teardown is responsible for calling `unregister()` or `unregister_all()`.
- `shutdown()` clears all registries and joins all workers, releasing references.

## Actionable events — stubs only

`ActionableEvent`, `ActionDescriptor`, and `ActionRegistry` are placeholder dataclasses and ABCs that pin down the data shape for the actionable-error round-trip without implementing it. The round-trip (separate REQ/REP channel, frontend overlay View, backend dispatch) is tracked as a follow-up GitHub issue. Until then, `EventEnvelope.actionable` is always `None`.

## Live Mode relationship

Live Mode (issue #34 Part 2) is the first real consumer. It connects in `HistoricalViewModel`:

```python
self._cluster_cb_id = event_handler.register_callback(
    "cluster.classified",
    self._on_live_cluster_classified,
)
```

The polling QTimer acceptance criterion from issue #34 becomes the **fallback** for ZMQ outages — `EventHandler` provides the push channel, the timer guarantees the view does not go silent if the SUB socket never reconnects. When the source is `connected=False`, the View can surface a "polling fallback" indicator.

## Testing

All tests run headless — no `QApplication`, no real sockets. ZMQ is mocked with `MagicMock(spec=zmq.Context)`.

```bash
uv run pytest tests/test_EventEnvelope.py \
              tests/test_CallbackRegistry.py \
              tests/test_EventDispatchQueue.py \
              tests/test_EventHandler.py \
              tests/test_ZMQEventHandlerClient.py \
              tests/test_ZMQEventHandlerSource.py \
              tests/test_ZMQEventLoggingHandler.py
```

A standalone manual smoke test uses the public `ZMQEventHandlerClient` end-to-end with a temporary IPC endpoint:

```bash
uv run python tools/eventhandler_smoketest.py
```

Expected output: 20 publish lines and 20 matching receive lines, roughly one every 500 ms, followed by a `SUMMARY: published=20 received=20` line.
