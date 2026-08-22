_Owner: OSU Visualization Team | Last updated: 2026-08-22 | Status: Active_

# Core Object Model

Two data-capture models exist in this project's dependency graph, and the split between them is a deliberate decision, not an accident of naming — see [Decision Log](<Decision-Log-(short-design-notes)>) §3.

## `CCDData`

The lab's own class, from the upstream `mlccd_diffusion`/`mlccd_models` packages. Strictly designed for **processed training data** (`.h5`/`.pkl`, via `read_pkl()`) and explicitly errors out on raw FITS files — it is not a general-purpose CCD data model. See [Assumptions, Dependencies, Constraints](<Assumptions, Dependencies, Constraints>) and [Risk Register & Mitigations](<Risk Register & Mitigations>) for the upstream-dependency risk this creates.

## `CCDCaptureModel`

This project's own class (`common/CCDCaptureModel.py`) for raw FITS ingestion, built after investigation showed `CCDData` couldn't do the job. Supports lazy loading and MVVM binding, and is the class every FITS file in the system actually passes through.

`CCDCaptureModel` is **not frontend-only**: `CCDCaptureModel.load()` is called from `backend/FileProcessing.py`'s unattended ingestion pipeline just as much as from the interactive Raw Data View — see [Backend Design — File Ingestion](<Backend-Design-File-Ingestion>) for the backend consumer and [Raw Data View](<Front-Design-Raw-Data-View>) for the frontend one. That's why this page lives under the Data Model umbrella rather than solely in [Frontend Design](<Frontend-Design>)'s Shared Components table.

## Why not `CCDData` for raw ingestion

`CCDData`'s training-data-only contract meant using it for FITS ingestion was never viable — the investigation is recorded in full in [Decision Log](<Decision-Log-(short-design-notes)>) §3; this page doesn't re-litigate it, just states the outcome so the two classes aren't confused for interchangeable options.

## See also

- [System Design](<System Design (with diagrams)>) — "Key assumptions" section states this same split at the system level.
- [Architecture Decision Records](<Architecture-Decision-Records-(ADRs)>) — ADRs touching `CCDCaptureModel`'s ingestion role.
- [LBNL Tritium Classification](<Front-Design-Tritium-Classification>) — where `CCDData` does appear, as the training-artifact format the classifier toolchain consumes.
