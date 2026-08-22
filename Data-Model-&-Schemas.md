_Owner: OSU Visualization Team | Last updated: 2026-08-22 | Status: Active_

# Data Model & Schemas

Data-carrying schemas used across the system. Each has a different owner and lifecycle, so each gets its own page rather than being crammed in here.

| Document | Description |
|---|---|
| [MySQL Schema & ERD](<Data-Model-MySQL-Schema>) | `fits_files` / `clusters` tables, stored procedures, `v_tritium_candidates` view, ERD |
| [Core Object Model](<Data-Model-Core-Object-Model>) | `CCDData` (LBNL upstream) vs. `CCDCaptureModel` (this project's ingestion model) |

**See also:** [Configuration Keys](<Configuration-Keys>) for the full configuration key schema, [Interactive Filter Stack](<Front-Design-Interactive-Filter-Stack>) for the `.rcfilt` filter preset schema, and [Backend Design](<Backend-Design>) for how the Event Persistence Service uses the MySQL schema at runtime.
