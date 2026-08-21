_Owner: OSU Visualization Team | Last updated: 2026-01-09 | Status: Draft_

# Data Model & Schemas

## Entities (Event Persistence Service)

The MySQL database connects real-time processing with historical analysis.

### `fits_files`
Stores raw file metadata.
-   **date:** Date of retrieval.
-   **filename:** Filename of FITS 
-   **data:** Raw binary data (or path/header if size constrained).
-   **exposureTime:** Duration of CCD exposure (from EXPTIME header).

### `clusters`
Stores isolated event data.
-   **fitsFile:** FK reference to source file.
-   **hduID:** HDU that cluster is in
-   **data:** Binary blob of the pixel energy array (numpy save).
-   **box_top:** Top coordinate of bounding box around cluster.
-   **box_left:** Left coordinate of bounding box around cluster.
-   **box_bottom:** Bottom coordinate of bounding box around cluster.
-   **box_right:** Right coordinate of bounding box around cluster.
-   **totalEnergy:** Sum of pixel values.
-   **sigmaX / sigmaY:** Standard deviation of energy distribution.
-   **classification:** Aggregate particle-type label for the cluster, derived from the three per-model scores via `ParticleType.classify_particle()`.
-   **cnn_classification / bdt_classification / nrg_classification:** Per-model confidence score (FLOAT) from the CNN, BDT, and NRG tritium classifiers respectively. `NULL` when a model was unavailable at classification time. See [Classification Design](<Classification-Design>).
-   **pixelCount:** Total number of pixels in the cluster.

## Configuration Schema
Configuration uses a hierarchical namespace key-value structure, validated by JSON Schema.

-   **global:** (e.g., `global:db:connection_string`, `global:physics:kev_conversion`)
-   **pipeline:** (Settings for unattended processing)
-   **gui:** (e.g., `gui:raw_analysis:default_colormap`, `gui:export:default_path`)
-   **eps:** EPS endpoints

## Filter Preset Schema (.rcfilt)

**Extension:** `.rcfilt` — *Raw CCD Filter preset*. The extension is CCD-centric rather than particle-type-specific so it remains valid if the application processes other particle types in the future.

**Format:** UTF-8 JSON, validated on load against a JSON Schema (draft-07) generated at runtime from `BUILTIN_FILTERS` in `FilterRegistry.py`.

```json
{
    "schema_version": "1.0",
    "annotation": "Free-form string; auto-composed at save time, user-editable",
    "filters": [
        {
            "type_id": "builtin.gaussian_blur",
            "pinned": false,
            "enabled": true,
            "parameters": { "sigma": 2.5 }
        }
    ]
}
```

**Field reference:**

| Field | Required | Description |
|---|---|---|
| `schema_version` | Yes | Must be `"1.0"` for the current schema. Unknown versions fail validation. |
| `annotation` | No | User-provided description of the preset. |
| `filters` | Yes | Ordered array of filter entries matching the pipeline order. |
| `type_id` | Yes | `"builtin.<type_id>"` namespace. The `builtin.` prefix reserves space for future plugin namespaces (e.g. `"scipy_ext.median_blur"`). |
| `pinned` | Yes | `true` for structural filters (ADU→keV, Scaling Mode, Display Range). |
| `enabled` | Yes | Whether the filter is active in the pipeline. |
| `parameters` | Yes | Key-value pairs matching the filter's `ParameterSpec.name` fields. Empty object `{}` for filters with no tunable parameters. |

**Note:** The ADU→keV conversion factor is **not stored** in presets. It has no `ParameterSpec` and is treated as an instrument calibration constant seeded from config at startup.

**Versioning policy:**
- **Additive** (new filter added to registry): old presets remain valid; the schema regenerates automatically.
- **Breaking** (parameter renamed or removed): bump `schema_version` to `"2.0"` and register a migration function in `FilterPresetService`.

**Validation:** `FilterPresetService.load_preset()` validates the file against the runtime-generated schema before deserializing. Any `type_id` not registered in the current registry, or any parameter that fails its declared bounds, raises `jsonschema.ValidationError` before the stack is mutated.

## Core Object Model
-   **CCDData:** The foundational class from LBNL codebase.
-   **CCDCaptureModel:** GUI-specific subclass supporting lazy loading and MVVM binding.


