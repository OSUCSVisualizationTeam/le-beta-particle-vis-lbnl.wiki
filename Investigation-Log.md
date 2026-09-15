_Owner: OSU Visualization Team | Last updated: 2026-09-14 | Status: Living document_

# Investigation Log

Debugging narratives for non-obvious bugs — the confirmed root cause, and the dead ends
ruled out along the way. Distinct from the [Decision Log](Decision-Log-(short-design-notes).md)
(accepted architecture choices) and the [ADRs](Architecture-Decision-Records-(ADRs).md)
(formal decision records): this page exists so a future investigation into a similar
symptom doesn't have to re-derive theories that were already tested and ruled out. Each
entry links back to its GitHub issue for the actionable summary/fix.

## Entries

### Issue #241 — Raw Data Analysis annotation overlay silently truncates to `eps:retrieval_limit_default`

**Reported symptom:** an already-ingested FITS file's persistent annotation overlay in Raw
Data Analysis only covered part of a HDU (visually concentrated toward the top), while a
live "Run Extraction" over the same data found clusters spanning the whole frame.

**Confirmed root cause:** `RawDataView._onAnnotationClusterFetch` called
`EventRepository.fetch_clusters_sync(ClusterQueryFilter(fits_id, hdu_id))` with no explicit
`limit`, which silently defaulted to `eps:retrieval_limit_default` (500). The underlying
`PagedClusterRetrieval` query orders by `clusters.clusterID` (insertion order), which tracks
the raster-scan order the ingestion algorithm naturally produces — so a HDU with more than
500 real clusters had its *displayed* annotations cut to the first 500 inserted, i.e. mostly
the top of the frame, even though every cluster was correctly stored. Fixed by adding a
narrowly-scoped `fetch_all_hdu_clusters_sync(repository, fits_id, hdu_id, page_limit)`
helper that pages until a short page signals exhaustion, and by removing the default values
from `fetch_clusters_sync`'s `limit`/`offset` parameters so a future call site can't repeat
the same silent omission.

**Dead ends ruled out during the investigation** (in the order they were tested):

1. **"The ingestion algorithm and the interactive extractor drifted apart."** The issue was
   originally filed on the theory that `FileProcessing._extract_hdu_clusters` (ingestion) and
   `LBNLOptimizedClusterExtractor` (interactive) had diverged, with the interactive one
   missing a size-sanity guard the ingestion path had. Direct testing against real FITS data
   (including the exact file that motivated the report) showed both independently-written
   implementations correctly find clusters across the full frame — this was not the bug.

2. **`LBNLClassicalClusterExtractor` is broken.** True, but unrelated: this extractor (which
   wraps the lab's `mlccd_diffusion.cluster_sigma`) was found to be genuinely unreliable —
   30-99% under-detection across most tested HDUs, one outright timeout, and on 2 of 8 real
   HDUs tested it truncated its row coverage to a prefix of the frame. It isn't the
   configured extractor (`gui:raw_analysis:cluster_extractor_method` was `lbnl_optimized` in
   the environment where the bug was reproduced), so it can't explain this symptom. Filed
   separately as its own issue — see the repo's issue tracker.

3. **A `BoundingBox.top`/`bottom` field-order swap.** `FileProcessing.py`'s ingestion bbox
   construction sets `top`/`bottom` in the opposite order from all three `ClusterExtractor`
   implementations (confirmed by direct comparison). This looked like a strong candidate —
   it's real, and it's why `RawDataAnnotationsViewModel.hitTest` and
   `ClusterLocationMapWidget._draw_bbox` both carry explicit min/max-normalization
   workarounds. But it doesn't break rendering: `HDUVisualizationHUDWidget.mapSceneRectToWidget`
   ends every reprojected rect with `QRectF.normalized()`, which was verified empirically
   (constructing a real `PySide6.QtCore.QRectF` with the swapped values and confirming
   `.normalized()` recovers the correct geometric span) to fully correct a negative-height
   rect regardless of which corner was recorded as "top". Harmless in the current code path.

4. **A racy viewport read on cold file-open.** A separate known issue in this view family
   (`captureView`'s `viewport().size()` reading stale right after a cold tab/first reveal)
   looked like it could explain a timing-dependent partial reprojection at file-open time.
   Superseded once the real (retrieval-limit) cause was found and reproduced deterministically
   with a live app + a real file — not a timing artifact.

5. **The annotation overlay was rendering a stale/leftover selection from a previous "Run
   Extraction".** Ruled out by code inspection: `ClusterAnalysisViewModel.triggerClustering()`
   resets `_selectedClusterIndices` to an empty `frozenset()` synchronously before extraction
   starts, and nothing repopulates it on completion — so `_selectionOverlays` is provably
   empty immediately after a fresh "Run Extraction", confirming the boxes visible before any
   manual selection could only be `_persistentOverlays` (the EPS-sourced ones).

### Issue #247 — `LBNLClassicalClusterExtractor` unreliable on real data (under-detection, timeout, row truncation)

**Reported symptom:** discovered as dead end #2 of #241's investigation, then confirmed and
filed separately. Run directly against real FITS data, `LBNLClassicalClusterExtractor`
under-detected clusters by 30-99% across most tested HDUs, timed out after 180s on one dense
HDU (~1297 ground-truth clusters), and on 2 of 8 HDUs truncated its row coverage to a prefix
of the frame — while `LBNLOptimizedClusterExtractor` and `GeneralClusterExtractor` matched
ground truth (`FileProcessing._extract_hdu_clusters`) almost exactly on every HDU tested.

**Confirmed root cause:** `LBNLClassicalClusterExtractor._extract_one`
(`src/le_beta_vis/common/LBNLClassicalClusterExtractor.py`) iteratively calls the vendored
`mlccd_diffusion.help_functions.cluster_sigma`, which always evaluates the cluster containing
the single globally-brightest remaining pixel and returns `energy == 0` whenever that
particular cluster has fewer than `min_pixels_in_cluster` (5) pixels — e.g. a hot pixel or a
single-pixel noise speck. The wrapper treated `energy == 0` as "no signal left in the frame
at all" and returned `None`, which `_run_impl`'s loop read as a signal to stop extracting —
aborting the rest of the frame even though dimmer, larger, legitimate clusters remained
unexamined. Since cluster order is by brightness (not spatial position), whichever iteration
first hit a sub-5-pixel speck ended the scan there, explaining both the under-detection and
the row-truncation (real clusters positioned later in the frame were simply never reached).

Fixed by separating "this cluster didn't meet the pixel-count bar, discard it" from "no
above-threshold signal remains anywhere" — the former now zeroes the speck out of the working
data (so it isn't picked again) and continues scanning; only the latter (no labels left after
re-labeling) stops the loop. See `_extract_one`'s updated docstring for the corrected
contract, and `wiki/Front-Design-Cluster-Extraction.md` for the updated sequence diagram.

**Residual risk, not fixed here:** each iteration still calls the vendored `cluster_sigma`,
which internally re-labels and `argmax`s the *entire* frame — the algorithm remains
`O(num_clusters × frame_size)`, and the correctness fix may *increase* iteration counts on
dense frames (previously-truncated scans now run to completion), so the 180s-timeout risk is
not resolved by this fix alone. `gui:raw_analysis:cluster_extractor_method`'s default was
changed from `lbnl_classical` to `lbnl_optimized` (already proven to match ground truth, and
architecturally single-pass/no per-cluster vendored call) so new and existing installs aren't
defaulted into this risk. `lbnl_classical` remains selectable for anyone who explicitly wants
it.

**Dead end / separate finding, not fixed here:** `cluster_sigma` itself
(`mlccd_diffusion.help_functions`) builds its coordinate meshgrids as
`np.meshgrid(np.arange(ypixels), np.arange(xpixels), indexing='ij')` against image data
shaped `(xpixels, ypixels)` — the axes are swapped relative to the data for non-square
inputs. `_pad_to_square`'s zero-padding sidesteps the resulting shape-mismatch *crash*, but
does not fix the underlying coordinate assignment inside the vendored function — `sigma_x`/
`sigma_y` could still be silently swapped for non-square real ROIs even after padding. This
lives in the vendored `mlccd_diffusion` package (not this repo), so per project convention it
was filed as its own tracking issue rather than patched here — see #250.
