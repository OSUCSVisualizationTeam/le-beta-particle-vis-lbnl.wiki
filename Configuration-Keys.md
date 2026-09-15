This document serves as the authoritative registry for all configuration keys used in the application. It maps the namespace, key name, expected values, and purpose of each setting managed by the Configuration Service.

> **Source of truth:** `src/le_beta_vis/config/defaults.yaml` — this page is synced from that file.

| Namespace | Key | Type | Default Value | Description |
| :--- | :--- | :--- | :--- | :--- |
| **global:db** | `hostname` | String | `localhost` | Database host for the Event Persistence Service. |
| **global:db** | `database` | String | `le_beta_vis` | Database name for the Event Persistence Service. |
| **global:db** | `username` | String | `root` | Username for database connection. |
| **global:db** | `password` | String | `root` | Password for database connection. |
| **global:physics** | `kev_conversion` | Float | `1.02857e-5` | Constant factor to convert raw charge values (ADU) to energy (keV). Depends on sensor hardware. |
| **global:physics** | `ped_width` | Integer | `1400` | Pedestal width (background noise level in ADU) used as the base for sigma-threshold clustering. |
| **gui:export** | `default_path` | Directory Path | `~/Data` | Default file system path presented in the "Save As" dialog. |
| **gui:export** | `image_format` | String | `png` | Preferred file format for exporting plots and images. |
| **gui:export** | `cluster_png_colormap` | String | `viridis` | Matplotlib colormap used when rendering per-cluster PNGs alongside the HDF5 export. Parsed into `le_beta_vis.common.Colormap` at runtime — invalid values log a WARNING and fall back to `viridis`. |
| **gui:export** | `png_render_workers` | Integer | `4` | Number of parallel worker threads for rendering cluster card PNGs during export. Clamped to [2, 16]. Increase on machines with many CPU cores to speed up large exports. |
| **gui:historical** | `classification_threshold` | Float | `0.75` | Min confidence for positive classification in the Historical Analysis grid and inspector. |
| **gui:historical** | `default_time_preset` | Enum (`all`, `24h`, `3d`, `7d`, `30d`) | `all` | Default time-range preset selected when opening the Historical Analysis view. `all` disables the date filter; windowed presets resolve to a `[now-window, now]` range each time they are applied. |
| **gui:historical** | `grid_default_columns` | Integer | `2` | Default number of visible columns in the event grid. |
| **gui:historical** | `grid_item_height` | Integer | `160` | Height (in pixels) of each event thumbnail cell in the Historical Analysis grid. |
| **gui:historical** | `grid_item_width` | Integer | `140` | Width (in pixels) of each event thumbnail cell in the Historical Analysis grid. |
| **gui:historical** | `grid_max_columns` | Integer | `3` | Maximum number of visible columns in the event grid. |
| **gui:historical** | `grid_section_header_height` | Integer | `28` | Height (in pixels) of section header labels in the event grid. Headers display the observation date and source FITS filename. |
| **gui:historical** | `roi_padding_factor` | Float | `2.0` | Multiplier applied to a cluster's bounding box when the Historical Inspector "Open in Raw Data" action drops an ROI rectangle in the Raw Data Analysis tab. A factor of `2.0` produces a box twice the cluster geometry, centered on the cluster. |
| **gui:historical** | `thumbnail_colormap` | Enum (Str) | `viridis` | Colormap used for event grid thumbnail rendering. Supported: `viridis`, `plasma`, `inferno`, `magma`, `jet`, `bone`, `hot`, `cool`, `grayscale`. |
| **gui:historical** | `eviction_distance` | Integer | `30` | Number of rows beyond the visible viewport before cached thumbnails are evicted. |
| **gui:historical** | `scroll_prefetch_buffer` | Integer | `30` | Number of items to pre-fetch beyond the visible viewport on each side during scroll. Matches eviction_distance so pre-fetched items are never immediately evicted. |
| **gui:historical** | `fits_cache_idle_seconds` | Integer | `60` | Seconds of scroll inactivity before the cached FITS HDU array is released from memory. Minimum enforced: 60. |
| **gui:historical** | `thumbnail_max_workers` | Integer | `2` | Number of worker threads for async thumbnail generation. Minimum enforced: 2. |
| **gui:historical** | `prefetch_thumbnail_count` | Integer | `30` | Number of thumbnails to pre-fetch eagerly on initial load before scroll events are available. |
| **gui:historical** | `thumbnail_smooth_scaling` | Boolean | `false` | Enable smooth (anti-aliased) scaling for event grid thumbnails. When false, nearest-neighbor interpolation preserves pixel boundaries. |
| **gui:inspector** | `histogram_bins` | Integer | `50` | Number of bins to use when generating energy distribution histograms for selected events. |
| **gui:mosaic** | `height` | Integer | `130` | Fixed height (in pixels) of the Mosaic View container strip. |
| **gui:mosaic** | `scaling_function` | Enum (Str) | `log` | Transfer function used to render thumbnails. Values: `linear`, `log`, `sqrt`. |
| **gui:mosaic** | `thumbnail_height` | Integer | `100` | Height (in pixels) of the individual thumbnail images inside the strip. Width is calculated dynamically. |
| **gui:raw_analysis** | `annotation_classification_threshold` | Float | `0.5` | Minimum confidence (across cnn, nrg, and bdt scores) for a persistent cluster annotation to be considered classified, used to gate `show_low_confidence_annotations`. |
| **gui:raw_analysis** | `auto_range_on_load` | Boolean | `false` | When true, automatically set the visualization range to the full data extent each time a new HDU is rendered. |
| **gui:raw_analysis** | `box_select_border_width` | Integer | `2` | Border width (in pixels) for the box selection ROI rectangle. |
| **gui:raw_analysis** | `box_select_color` | String | `#00BFFF` | CSS color for the box selection ROI rectangle border and fill. |
| **gui:raw_analysis** | `cluster_extractor_method` | Enum (Str) | `lbnl_optimized` | Backend algorithm for cluster extraction. Values: `mock`, `lbnl_classical`, `lbnl_optimized`, `general`. `lbnl_classical` is unreliable on real data (see issue #247) and is no longer the default. |
| **gui:raw_analysis** | `cluster_thumbnail_use_colormap` | Boolean | `true` | When enabled, cluster thumbnails use the active colormap via OpenCVBasedConverter instead of grayscale. |
| **gui:raw_analysis** | `clustering_threshold` | Float | `4.0` | Signal-to-noise ratio (sigma multiplier) used for identifying event clusters. |
| **gui:raw_analysis** | `clustering_timeout_seconds` | Integer | `300` | Maximum time (in seconds) before a running cluster extraction is aborted. A warning dialog is shown on timeout. |
| **gui:raw_analysis** | `default_colormap` | Enum (Str) | `viridis` | Initial colormap applied when opening a new FITS file. Supported: `viridis`, `plasma`, `inferno`, `magma`, `jet`, `bone`, `hot`, `cool`, `grayscale`. |
| **gui:raw_analysis** | `default_scaling_function` | Enum (Str) | `linear` | Transfer function applied when rendering the main Raw Data View. Values: `linear`, `log`, `sqrt`. |
| **gui:raw_analysis** | `display_energy_in_kev` | Boolean | `true` | Display cluster energy in keV. When false, displays raw ADU values. |
| **gui:raw_analysis** | `filter_gaussian_sigma` | Float | `1.5` | Sigma (radius) value for the interactive Gaussian blur filter. |
| **gui:raw_analysis** | `magnifier_default_factor` | Float | `3.0` | Initial magnification factor when the magnifier tool is activated. |
| **gui:raw_analysis** | `magnifier_display_size` | Integer | `127` | Fixed side length (in pixels) of the square magnifier overlay. |
| **gui:raw_analysis** | `magnifier_factor_step` | Float | `0.5` | Increment/decrement step when adjusting magnification via scroll wheel or keyboard. |
| **gui:raw_analysis** | `magnifier_info_label_font_size` | Float | `1.0` | Multiplier applied to the magnifier info label's font size (0.5–2.0). |
| **gui:raw_analysis** | `magnifier_max_factor` | Float | `100.0` | Maximum allowed magnification factor for the magnifier tool. |
| **gui:raw_analysis** | `magnifier_min_factor` | Float | `1.0` | Minimum allowed magnification factor for the magnifier tool. |
| **gui:raw_analysis** | `magnifier_move_step` | Integer | `1` | Pixel step size when moving the magnifier with arrow keys. |
| **gui:raw_analysis** | `show_low_confidence_annotations` | Boolean | `true` | Show persistent cluster annotation overlays for clusters whose best classification score is below `annotation_classification_threshold`. When false, those low-confidence/unclassified annotations are hidden. |
| **gui:raw_analysis** | `show_tool_hints` | Boolean | `true` | Show inline usage hints on interactive tools (e.g., magnifier keyboard shortcuts). |
| **gui:raw_analysis** | `vis_range_max` | Float | `20.0` | Upper bound (in keV) for visualization thresholding. Values above this are clipped or normalized. |
| **gui:raw_analysis** | `vis_range_min` | Float | `0.0` | Lower bound (in keV) for visualization thresholding. Values below this are clipped. |
| **gui:raw_analysis** | `zoom_step_factor` | Float | `1.2` | Factor to multiply/divide scale by when zooming in or out. |
| **gui:startup** | `poll_interval_ms` | Integer | `150` | How often the splash screen polls `StartupReadinessViewModel` for an updated readiness snapshot and status message. |
| **gui:startup** | `ready_timeout_ms` | Integer | `12000` | Maximum time the splash screen waits for EPS startup-readiness signals (sockets bound, database connected) before proceeding to show MainWindow in a degraded state with a warning status message. |
| **gui:window** | `default_height` | Integer | `700` | Default initial height of the application window. |
| **gui:window** | `default_width` | Integer | `1024` | Default initial width of the application window. |
| **gui:window** | `status_bar_clear_timeout_s` | Integer | `5` | Seconds after which a stale status-bar message is automatically cleared. `0` disables auto-clear. Active progress indicators are unaffected. |
| **pipeline:ingress** | `polling_location` | Directory Path | `~/fits-data` | File path on local system to poll for new FITS data. `~` is expanded via `os.path.expanduser()` at the call site (`InitializePolling.py`). Deliberately not a guessed Google Drive path — its real mount location varies by OS and sync mode. Set the real path per machine. |
| **pipeline:ingress** | `stability_poll_interval_ms` | Integer | `500` | Delay between consecutive file-size polls when checking whether a newly-detected file has finished being written before ingestion begins. |
| **pipeline:ingress** | `stability_max_wait_ms` | Integer | `30000` | Maximum total time to wait for a newly-detected file's size to stop changing. If exceeded, the file is logged and skipped, not processed. |
| **pipeline:ingress** | `process_file_timeout_seconds` | Integer | `120` | Defense-in-depth timeout for a single process_file() call. Hung native I/O may not be forcibly cancellable; on timeout the file is logged as failed and ingestion moves on. |
| **pipeline:ingress** | `max_concurrent_files` | Integer | `4` | Maximum number of FITS files processed concurrently by the ingestion thread pool. Speeds up client-side FITS I/O and clustering; does not proportionally increase EPS throughput since EPS is single-threaded. Clamped to [1, 16]. |
| **eps** | `cluster_ipc` | String | `ipc:///tmp/EPCCluster.ipc` | ZMQ IPC address for the EPS cluster socket. |
| **eps** | `fits_ipc` | String | `ipc:///tmp/EPCFits.ipc` | ZMQ IPC address for the EPS FITS socket. |
| **eps** | `command_ipc` | String | `ipc:///tmp/EPCCommand.ipc` | ZMQ IPC address for the EPS command socket. |
| **eps** | `timeout_ms` | Integer | `5000` | Timeout in milliseconds for ZMQ send/receive operations against the EPS. |
| **eps** | `retrieval_limit_default` | Integer | `500` | Default `limit` applied to PagedRetrieval cluster queries when the client does not supply one. Should be injected by every paged cluster-retrieval call site (overridable per call). |
| **eps** | `retrieval_limit_max` | Integer | `2000` | Server-side hard cap for PagedRetrieval cluster queries. Requests with a `limit` <= 0 or > this value are rejected, closing the unbounded-result crash path regardless of client input. |
| **eps** | `cluster_storage_buffer_size` | Integer | `32` | Number of Cluster objects the client-side ClusterStorageBuffer accumulates in FileProcessing before flushing them to the EPS BulkStorage action in a single ZMQ round-trip / multi-row INSERT. Bounded to [16, 2000] via ConfigurationService.get_int. |
| **eps** | `status_pub_endpoint` | String | `ipc:///tmp/EPCStatus.ipc` | ZMQ IPC address for the EPS startup-readiness status PUB/SUB bus. Dedicated to `eps.startup.status` envelopes (`EPSStartupSignals`) — kept separate from `event_handler:zmq_pub_endpoint` (logs) so a future distributed-EPS deployment can route status traffic independently of log traffic. |
| **eps** | `db_connect_retry_max_attempts` | Integer | `20` | Maximum number of MySQL connection attempts EPS makes at startup before giving up and serving anyway with `self.conn = None` (existing per-request reconnect-on-demand still applies). |
| **eps** | `db_connect_retry_backoff_ms` | Integer | `500` | Delay between consecutive MySQL connection attempts during EPS startup. |
| **eps** | `startup_status_broadcast_interval_ms` | Integer | `250` | How often EPS re-publishes its startup-readiness status envelope during `startup_status_broadcast_window_ms`, mitigating the ZMQ pub/sub "slow joiner" race for a frontend subscriber that connects after the first publish. |
| **eps** | `startup_status_broadcast_window_ms` | Integer | `3000` | Duration after EPS startup during which the startup-readiness status envelope is periodically re-broadcast. The heartbeat stops once this window elapses. |
| **classifier** | `classifier_ipc` | String | `ipc:///tmp/EPCClassifierRequest.ipc` | ZMQ IPC address for the classifier service requests. |
| **classifier** | `command_ipc` | String | `ipc:///tmp/EPCClassifierCommand.ipc` | ZMQ IPC address for the classifier service commands. |
| **classifier** | `service_backend` | Enum (`mock`, `lbnl_tritium`) | `mock` | Backend used to classify clusters, both from the interactive Raw Data classification dialog and from file-ingestion. `lbnl_tritium` runs real CNN/NRG/BDT inference via `LBNLTritiumClassifierService`. |
| **classifier** | `lbnl_model_weights_dir` | Directory Path | `~/lbnlvis-models/lbnl_tritium` | Directory containing the trained CNN/NRG/BDT artifacts produced by `tools/training/train_cnn.py`/`train_nrg.py`/`train_bdt.py`. External, lab-scale training artifacts — never shipped in this repo. Only read when `classifier:service_backend` is `lbnl_tritium`. |
| **classifier** | `inference_workers` | Integer | `1` | Size of the bounded worker pool `LBNLTritiumClassifierService` routes all model inference through, shared across every caller of one service instance — burst-throttling so a tritium-dense/noisy frame can't spin up unbounded concurrent model inference. Clamped to [1, 4]. |
| **event_handler** | `zmq_pub_endpoint` | String | `ipc:///tmp/EPCEvents.ipc` | IPC address bound by the EPS publisher and connected to by the frontend `ZMQEventHandlerSource`. |
| **event_handler** | `default_queue_size` | Integer | `100` | Default per-event-type bounded queue capacity used by `EventDispatchQueue`. |
| **event_handler** | `default_overflow_policy` | Enum (`drop_oldest`, `drop_newest`, `block`) | `drop_oldest` | Strategy applied when a per-event-type queue fills. |
| **event_handler** | `default_coalesce_ms` | Integer | `0` | Default coalesce window in milliseconds for batched delivery via `register_batch_callback`. `0` disables coalescing. |
| **event_handler** | `default_throttle_ms` | Integer | `0` | Default trailing-edge throttle in milliseconds. `0` disables throttling. |
| **event_handler** | `worker_join_timeout_ms` | Integer | `2000` | Per-worker join timeout during `EventHandler.shutdown()`. |
| **event_handler** | `reconnect_backoff_ms_min` | Integer | `250` | Minimum reconnect delay for `ZMQEventHandlerSource` after a recv error. |
| **event_handler** | `reconnect_backoff_ms_max` | Integer | `8000` | Maximum reconnect delay (exponential backoff cap) for `ZMQEventHandlerSource`. |
| **event_handler** | `logging_handler_min_level` | String | `WARNING` | Minimum log level forwarded by `ZMQEventLoggingHandler`. |
| **gui:livemode** | `colormap` | Enum | `inferno` | Colormap for Live Mode screensaver thumbnails. |
| **gui:livemode** | `grid_columns` | Integer | `40` | Columns in the thumbnail grid (rows x cols must be 20–2000). |
| **gui:livemode** | `grid_rows` | Integer | `25` | Rows in the thumbnail grid (rows x cols must be 20–2000). |
| **gui:livemode** | `grid_spacing_px` | Integer | `6` | Pixel spacing between thumbnail cells. Minimum enforced: 6. |
| **gui:livemode** | `advance_interval_ms` | Integer | `3000` | Milliseconds between grid advance steps. |
| **gui:livemode** | `animation_duration_ms` | Integer | `250` | Duration of snake-shift displacement animation (max 1000ms). |
| **gui:livemode** | `fallback_timeout_s` | Integer | `60` | **Deprecated.** Formerly controlled idle timeout before fallback data loading. The pipeline now refills continuously. |
| **gui:livemode** | `left_panel_width_pct` | Float | `0.25` | Left detail panel width as a fraction of screen width (0.1–0.5). |
| **gui:livemode** | `histogram_min_height_pct` | Float | `0.10` | Histogram minimum height as a fraction of screen height (0.05–0.5). |
| **gui:livemode** | `badges:classifiers_enabled` | Bool | `true` | Show particle-symbol and confidence-% badges on grid thumbnails. The keV badge is always shown regardless of this setting; classifier badges are additionally hidden per-cell when the cluster's best classifier score is non-positive. |
| **gui:livemode** | `badges:min_cell_size_px` | Integer | `48` | Minimum rendered cell side (px) at which badges are drawn. At denser grids cells become too small for legible badges and all badges (including keV) are suppressed. |
| **gui:livemode** | `featured_hold_s` | Integer | `5` | **Deprecated.** Formerly controlled featured cluster hold time. Featured rotation is now driven by `advance_interval_ms`. |
| **gui:livemode** | `controls:enabled` | Bool | `true` | Show the translucent control strip overlay. When false, only Esc dismisses Live Mode. |
| **gui:livemode** | `controls:autohide_ms` | Integer | `3000` | Milliseconds of cursor inactivity before the control strip auto-hides. |
| **gui:livemode** | `controls:background_opacity` | Float | `0.80` | Alpha (0.0–1.0) of the translucent control strip background. |
| **gui:livemode** | `controls:icon_size_pct` | Float | `3.0` | Control strip icon size as a percentage of screen height (minimum 24 px). |

> **Per-event-type overrides:** any of the `default_*` fields above can be overridden for a specific event name using the pattern `event_handler:<event_name>:<field>` (e.g. `event_handler:cluster.classified:queue_size: 200`). `EventHandler` resolves each field as `per-event override → default → hard-coded fallback`.
