_Owner: OSU Visualization Team | Last updated: 2026-04-25 | Status: Active_

# Export Design

The `le_beta_vis.export` package implements the **Results Export & Reporting** functional area. It is a headless service layer — no Qt imports — coordinated from the frontend by `HistoricalExportViewModel`. All export work runs on daemon threads.

| Document | Description |
|---|---|
| [Historical Export Pipeline](<Export-Design-Historical-Export>) | Full pipeline: cluster query → FITS hydration → HDF5 → Cluster Card ZIP; threading model, cancellation, and provenance |

**See also:** [System Design](<System Design (with diagrams)>) for the container diagram, [Configuration Keys](<Configuration-Keys>) for `gui:export:*` keys, [Frontend Design](<Frontend-Design>) for the `HistoricalExportViewModel` wiring.
