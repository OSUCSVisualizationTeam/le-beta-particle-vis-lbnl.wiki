# Prefetching Thumbnail Loader

## Overview

The Historical View grid loads cluster thumbnails asynchronously using a `ThumbnailLoaderService`. Instead of blocking the UI thread to generate all thumbnails at once, placeholders are shown immediately and thumbnails are rendered on worker threads as items scroll into the visible viewport.

## Architecture

| Component | Role |
|---|---|
| `ThumbnailLoaderService` (ABC) | Mockable interface for async thumbnail generation |
| `PrefetchingThumbnailLoaderService` | `ThreadPoolExecutor`-backed implementation with FITS HDU caching |
| `HistoricalViewModel` | Coordinates visible range requests and eviction |
| `EventGridWidget` | Detects scroll position, emits `visibleRangeChanged`, updates cells |
| `HistoricalView` | Converts `np.ndarray` to `QPixmap` on the main thread |

## Sequence Diagram

```mermaid
sequenceDiagram
    participant User
    participant Grid as EventGridWidget
    participant VM as HistoricalViewModel
    participant Svc as PrefetchingThumbnailLoaderService
    participant Worker as ThreadPoolExecutor
    participant View as HistoricalView

    User->>Grid: scroll
    Grid->>Grid: _scheduleVisibilityCheck() (50ms debounce)
    Grid-->>VM: visibleRangeChanged(first, last)
    VM->>Svc: request_thumbnail(key, cluster, callback)
    VM->>Svc: evict(keep_keys)
    Svc->>Worker: submit(_load_worker)
    Worker->>Worker: extract data (in-memory or FITS)
    Worker->>Worker: generate_cluster_thumbnail(pad_to_square=True)
    Worker-->>Svc: store in cache
    Worker-->>VM: on_ready(key, ndarray)
    VM-->>View: _enqueueThumbnail(key, ndarray)
    View->>View: QMetaObject.invokeMethod (marshal to main thread)
    View->>View: _arrayToPixmap(ndarray)
    View->>Grid: updateThumbnail(index, QPixmap)
    Grid->>Grid: item.setData(pixmap, THUMBNAIL_ROLE)
```

## Square-Padded Thumbnails

`_load_worker` calls `generate_cluster_thumbnail(..., pad_to_square=True)`
so the cached `ndarray` is always square (`max(H, W) × max(H, W)`).
This is required because `_EventItemDelegate._paint_thumbnail` paints the
resulting `QPixmap` into a square cell via `painter.drawPixmap(rect, pixmap)`
with no aspect-ratio hint — without padding, narrow clusters would be
stretched to fill the cell. Pre-squaring the cached buffer keeps the delegate
simple and the historical grid visually correct. See the
[Energy Cluster Widget](Front-Design-Energy-Cluster-Widget) page for details
on the padding strategy.

## Thread Safety

- `PrefetchingThumbnailLoaderService` guards all shared state (`_cache`, `_in_flight`, `_generation`, FITS cache) with a single `threading.Lock`.
- A `_generation` counter increments on `clear()`. Workers check the generation before and after processing to skip stale results.
- The `on_ready` callback fires from the worker thread. `HistoricalView._enqueueThumbnail` marshals to the main thread via `QMetaObject.invokeMethod` with `Qt.AutoConnection`.

## Eviction Strategy

- **Thumbnail cache:** `HistoricalViewModel.request_thumbnails_for_range()` computes a keep-window of `[first - eviction_distance, last + eviction_distance]` and calls `service.evict(keep_keys)` to discard thumbnails outside that range.
- **FITS HDU cache:** An idle `threading.Timer` releases the loaded HDU arrays after `fits_cache_idle_seconds` of inactivity. The cache is not evicted on `clear()` since the same file may be needed after a filter change.

## Configuration Keys

| Key | Default | Description |
|---|---|---|
| `gui:historical:thumbnail_colormap` | `viridis` | Colormap for thumbnail rendering |
| `gui:historical:eviction_distance` | `30` | Rows beyond viewport before eviction |
| `gui:historical:fits_cache_idle_seconds` | `60` | Idle timeout before releasing FITS HDUs |
| `gui:historical:thumbnail_max_workers` | `2` | Worker threads for thumbnail generation |
