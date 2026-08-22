_Owner: OSU Visualization Team | Last updated: 2026-08-22 | Status: Active_

# MySQL Schema & ERD

One schema (`lbnlfits`), two tables, three stored procedures, one view — all defined in a single DDL file, `src/le_beta_vis/backend/eventPersistence.sql`, which is the source of truth for everything on this page. Only the [Event Persistence Service](<Backend-Design-Event-Persistence-Service>) connects to MySQL directly; every other component reads/writes through it.

## ERD

```mermaid
erDiagram
    fits_files ||--o{ clusters : "fitsFile → fitsID"

    fits_files {
        int fitsID PK
        varchar fileName
        datetime date
        float min
        float max
        float exposureTime
    }

    clusters {
        int clusterID PK
        int fitsFile FK
        int hdu_id
        int box_top
        int box_left
        int box_bottom
        int box_right
        blob data
        float totalEnergy
        float sigmaX
        float sigmaY
        varchar classification
        float cnn_classification
        float bdt_classification
        float nrg_classification
        int pixelCount
    }
```

`v_tritium_candidates` is a derived view over `clusters` (see below), not a stored relation, so it's intentionally left off the ERD.

## `fits_files`

One row per ingested FITS file.

| Column | Type | Nullable | Description |
|---|---|---|---|
| `fitsID` | `INT AUTO_INCREMENT` | No (PK) | Primary key. |
| `fileName` | `VARCHAR(255)` | No | Source filename. |
| `date` | `DATETIME` | No | Capture date, from the FITS `DATE` header via `CCDCaptureModel`. |
| `min` | `FLOAT` | No | Minimum pixel value across the file's HDUs. |
| `max` | `FLOAT` | No | Maximum pixel value across the file's HDUs. |
| `exposureTime` | `FLOAT` | No | CCD exposure duration. |

**Note:** `fits_files` has **no `data` column** — the wiki previously claimed one existed. There is nowhere in this schema that a raw FITS file's bytes are stored; only per-cluster pixel arrays are (see `clusters.data` below).

## `clusters`

One row per detected particle-event cluster within one HDU of one FITS file.

| Column | Type | Nullable | Description |
|---|---|---|---|
| `clusterID` | `INT AUTO_INCREMENT` | No (PK) | Primary key. |
| `fitsFile` | `INT` | No (FK → `fits_files.fitsID`) | Source file. |
| `hdu_id` | `INT` | No | Index of the HDU the cluster was extracted from. |
| `box_top` / `box_left` / `box_bottom` / `box_right` | `INT` | No | Bounding box around the cluster, in HDU pixel coordinates. |
| `data` | `BLOB` | Yes | Pixel energy array for the cluster region (numpy save format). |
| `totalEnergy` | `FLOAT` | No | Sum of pixel values in the cluster region. |
| `sigmaX` / `sigmaY` | `FLOAT` | No | Weighted-mean standard deviation of the energy distribution. |
| `classification` | `VARCHAR(255)` | Yes | Aggregate particle-type label, derived from the three per-model scores via `ParticleType.classify_particle()`. |
| `cnn_classification` / `bdt_classification` / `nrg_classification` | `FLOAT` | Yes | Per-model confidence score from the CNN, BDT, and NRG tritium classifiers. `NULL` when a model was unavailable at classification time. See [Classification Design](<Classification-Design>). |
| `pixelCount` | `INT` | No | Total number of pixels in the cluster. |

**Note:** the column is `hdu_id`, not `hduID` — the wiki previously used the wrong casing.

### Indexes

| Index | Column(s) | Purpose |
|---|---|---|
| `fk_fits_files` | `fitsFile` | Supports the join to `fits_files` used by every cluster retrieval query. |
| `idx_total_energy` | `totalEnergy` | Threshold filters (`min_total_energy`) in `Retrieval`/`PagedRetrieval`. |
| `idx_sigma_x` | `sigmaX` | Threshold filters (`min_sigma_x`). |
| `idx_sigma_y` | `sigmaY` | Threshold filters (`min_sigma_y`). |
| `idx_pixel_count` | `pixelCount` | Threshold filters (`min_total_pixels`). |
| `idx_classification` | `classification` | Equality filters and `v_tritium_candidates` below. |

## Stored procedures

All three follow the same shape: `START TRANSACTION`, do the write, `COMMIT`; a `DECLARE EXIT HANDLER FOR SQLEXCEPTION` rolls back and returns a sentinel `OUT` value instead of raising, so the EPS caller sees a normal (if failed) return rather than an exception from `cursor.callproc()`.

| Procedure | IN params | OUT param | Failure sentinel |
|---|---|---|---|
| `insert_fits` | `filename, date, min, max, exposureTime` | `fitsID` | `-99` |
| `insert_cluster` | `in_fitsFile, in_HDU, in_box_top, in_box_left, in_box_bottom, in_box_right, in_data, in_totalEnergy, in_sigmaX, in_sigmaY, in_classification, in_cnnclassification, in_bdtclassification, in_nrgclassification, in_pixelCount` | `out_clusterID` | `-99` |
| `insert_classifications` | `in_classification, in_clusterID` | `out_rows_updated` | `-1` (SQL error) / `0` (no matching row — not a failure, just zero rows updated) |

See [Event Persistence Service](<Backend-Design-Event-Persistence-Service>) for which EPS action calls which procedure, and when.

## View: `v_tritium_candidates`

```sql
CREATE VIEW v_tritium_candidates AS
SELECT * FROM clusters
WHERE classification = "tritium"
ORDER BY classification DESC;
```

A convenience view over `clusters`, filtered to the aggregate `tritium` label. Not currently queried anywhere in the application code (no `EventPersistenceService` method selects from it) — it exists for ad hoc inspection directly against the database.

## Known risk: bulk-insert column drift

`src/le_beta_vis/backend/BulkClusterInsert.py` builds its own multi-row `INSERT` for `clusters` from a hand-maintained tuple, `CLUSTER_INSERT_COLUMNS`, and **bypasses `insert_cluster` entirely** — both the fast bulk path and its per-row fallback go through this same column list, never the stored procedure. Nothing enforces that `CLUSTER_INSERT_COLUMNS` stays in sync with the `clusters` table defined above; a schema change here (new column, rename) has to be applied to both places by hand. See [Event Persistence Service — Known risk](<Backend-Design-Event-Persistence-Service>) for the fuller picture and a suggested mitigation.

## See also

- [Backend Design](<Backend-Design>) — how the Event Persistence Service uses this schema at runtime.
- [Configuration Keys](<Configuration-Keys>) — the `global:db:*` keys (`hostname`, `username`, `password`, `database`) used to connect.
- [API Spec](<API Spec>) — the ZMQ wire protocol clients use instead of SQL.
