# LBNL Tritium Classification

Runs the lab's three tritium classifiers (CNN, NRG, BDT) against real trained artifacts, wired
into both the interactive Raw Data classification dialog and the file-ingestion pipeline
(issue #54).

## Why it exists

Issue #54 asked for the lab's three ML models to actually classify clusters — until now,
`_RawClusterClassificationDialog` only ever exercised `MockClassifierService` (random scores),
and `FileProcessing.py::cluster_fits()` never classified anything at all (every stored `Cluster`
shipped with `classification="UNCLASSIFIED"` and all three per-model floats at `0.0`).

The Google Drive folder Dr. Rofors shared (`10x10_clusters_fermilab_bkg_and_tritium/`) turned
out to contain **training datasets**, not trained model weights — every file is a
`{x_train, y_train, x_test, y_test}` dict of 10×10 labeled cluster images, matching
`mlccd_models.CCDData.read_pkl()`'s schema exactly. There are no `.h5`/`.keras`/`.joblib`
artifacts anywhere in it. So `LBNLTritiumClassifierService` doesn't load lab-provided weights —
it loads whatever `tools/training/train_{cnn,nrg,bdt}.py` produced from those datasets.

## Model mapping

`mlccd_models` (the lab's own package, already a git dependency) ships model *architectures*,
not a boosted-tree implementation:

| Contract slot | mlccd_models class | Notes |
|---|---|---|
| CNN | `CNNModel(10, 10, 1)` | Raw-pixel Keras CNN. |
| NRG | `PFNModel` | Energy-Flow (Particle Flow Network) over per-pixel energy+position point clouds via `GetPixelClusterData`. `Cluster.py`'s own docstring calls `nrgClassification` "Energy-based" — this is the literal energy-flow model. |
| BDT | *(none shipped)* | `mlccd_models` has no gradient-boosted-tree class at all — only `CCDData.x_train_bdt` as a feature-prep helper. `LBNLTritiumClassifierService` uses a plain `sklearn.ensemble.GradientBoostingClassifier` trained from scratch on `[clusterEnergy, clusterSigmaX, clusterSigmaY]` — not "the lab's BDT" (that code isn't in this dependency), but matches the contract's three-model shape. |

## Two real bugs found in vendored `mlccd_models` (0.5.0)

Discovered building `tools/training/_ccd_dataset.py` — documented in detail in
`tools/training/README.md`:

1. `CCDData.__init__(..., train_validation_test_fraction=(a, b, c))` forwards the whole tuple as
   a single positional arg to `split_data(self, train_fraction, validation_fraction, test_fraction)`,
   which always raises `TypeError`. Worked around by constructing without that kwarg and calling
   `ccd_data.split_data(a, b, c)` afterward.
2. `split_data()` needs `tracks_metadata` already populated with one row per image —
   `.pkl`-loaded data starts with an *empty* `tracks_metadata`. `add_cluster_metadata(ccd_data)`
   must run before `split_data()`, not after (order matters).

## Training-artifact contract

`classifier:lbnl_model_weights_dir` points to a directory containing:

| File | Produced by | Consumed by |
|---|---|---|
| `cnn.keras` + `cnn.meta.json` | `train_cnn.py` | `LBNLTritiumClassifierService._load_cnn` |
| `nrg.weights.h5` + `nrg.meta.json` | `train_nrg.py` | `LBNLTritiumClassifierService._load_nrg` |
| `bdt.joblib` | `train_bdt.py` | `LBNLTritiumClassifierService._load_bdt` |

The `*.meta.json` sidecars exist because inference must replay the *exact* preprocessing used at
training time (CNN's pixel-normalization clip ceiling; NRG's energy threshold and
`pixels_around_brightest_pixel`) — a runtime config key would silently drift from whatever a
given weights file was actually trained with, so the sidecar shipped alongside the weights is
the single source of truth instead.

A missing/unloadable model is non-fatal: that model is simply unavailable for the instance's
lifetime (`unavailable_models()`), and every cluster scored against it comes back with
`score=None` — matching the `ClassifierService` contract's per-cluster failure isolation.

## Pipeline integration: single-pass, not retroactive

Per this project's own `store_cluster` vs `update_classification` convention, clusters are
classified **before** being handed to the `ClusterStorageBuffer` — classification travels in
the same `Storage`/`BulkStorage` EPS round-trip that creates the row. No
`UpdateClassification` call is used in this flow.

`FileProcessing.cluster_fits()` collects all clusters detected in one HDU into a list, classifies
that whole list in three batched calls (`classify_cnn`/`classify_nrg`/`classify_bdt` — one
`model.predict()` per model, not one call per cluster), assigns scores back onto each `Cluster`,
derives the aggregate `classification` string via the existing `ParticleType.classify_particle()`,
and only then adds each `Cluster` to the buffer.

## Burst throttling

File-ingestion concurrency (`pipeline:ingress:max_concurrent_files`, default 4) is sized for
I/O-bound FITS reads and clustering, not ML inference. A tritium-dense or noisy sensor placement
could hand hundreds of clusters to `classify_*` from one HDU. `LBNLTritiumClassifierService`
routes all actual model inference through one shared, bounded `ThreadPoolExecutor`
(`classifier:inference_workers`, default 1) *inside the service instance* — independent of how
many `FileProcessing` worker threads call in concurrently. Mirrors the existing documented
caveat on `max_concurrent_files` about EPS's single-threaded bottleneck, applied to the
classification stage instead.

## Startup pre-warm — no second readiness channel

Model loading is eager (at `LBNLTritiumClassifierService.__init__`, not lazy-on-first-use), so a
broken weights directory is caught at construction, not silently on the first classify call.
Unlike EPS's startup-readiness gate — which needs a dedicated `EventEnvelope`/pub-sub channel
because MySQL connectivity is a genuinely async, cross-thread, external-resource race — model
loading is synchronous, in-process, and has no such race to solve. `RawDataView` already
constructs its `ClassifierService` once during `MainWindow._setupViews()`, which runs
synchronously before `window.show()`; `MainWindow._reportClassifierAvailability()` checks
`unavailable_models()` right after and reuses the existing
`MainWindowStatusViewModel.set_message(..., severity=Severity.WARNING)` banner — no changes to
`app.py`'s pre-warm block were needed. See ADR-0013 in the Decision Records for the full
"why not build channel B" reasoning.

## Sequence

```mermaid
sequenceDiagram
    participant FP as FileProcessing.cluster_fits()
    participant CS as LBNLTritiumClassifierService
    participant Pool as bounded inference pool
    participant PT as ParticleType.classify_particle
    participant Buf as ClusterStorageBuffer
    participant EPS as EventPersistenceService

    FP->>FP: extract all clusters for one HDU
    FP->>CS: classify_cnn(clusters, on_complete)
    CS->>Pool: submit(predict_fn, clusters)
    Pool-->>CS: batched scores
    CS-->>FP: on_complete(ClassificationBatchResult)
    FP->>CS: classify_nrg(clusters, on_complete)
    CS-->>FP: on_complete(...)
    FP->>CS: classify_bdt(clusters, on_complete)
    CS-->>FP: on_complete(...)
    loop each cluster
        FP->>PT: classify_particle(cluster)
        PT-->>FP: (ParticleType, confidence)
        FP->>Buf: buffer.add(cluster)
    end
    Buf->>EPS: BulkStorage (classification + cnn/nrg/bdt scores in one round-trip)
```

## Components

| Class / function | File | Purpose |
|---|---|---|
| `LBNLTritiumClassifierService` | `common/LBNLTritiumClassifierService.py` | Real `ClassifierService` implementation; eager model loading, bounded inference pool. |
| `create_classifier_service` | `common/ClassifierServiceFactory.py` | Config-driven `mock` / `lbnl_tritium` backend switch, mirrors `ClusterExtractorFactory`. |
| `train_cnn.py` / `train_nrg.py` / `train_bdt.py` | `tools/training/` | Standalone training scripts producing the artifact contract above. |
| `_ccd_dataset.py` | `tools/training/` | Shared dataset loader; works around the two `mlccd_models` bugs (documented in `tools/training/README.md`). |

## Testing

Headless, no `QApplication`, per project convention:

```bash
uv run pytest tests/test_LBNLTritiumClassifierService.py \
              tests/test_ClassifierServiceFactory.py \
              tests/test_FileProcessing.py \
              tests/test_InitializePolling.py \
              tests/test_BulkClusterInsert.py \
              tests/test_EPSDataClasses.py
```

`LBNLTritiumClassifierService` tests inject fake pre-loaded models (stub `.predict()`/
`.predict_proba()`) so they run without real weight files or a slow TensorFlow training pass —
real weights are external and never present in CI. The NRG test does exercise the real
`mlccd_models.GetPixelClusterData` point-cloud prep (cheap — scipy connected-components on a
tiny array), just with a fake model behind it.
