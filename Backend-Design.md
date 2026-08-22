# Backend Design

Headless services with no Qt/UI dependency, orchestrated as daemon threads under `ServicesManager`. The frontend and the ingestion pipeline talk to the backend exclusively through the `EventRepository` abstraction and the shared `EventHandler` push-messaging bus — never directly against MySQL.

### Orchestration

| Document | Description |
|---|---|
| [Design Patterns §10](<Design-Patterns>) | `ServicesManager` Facade over `EPSRunner`/`PollingRunner` Active Objects |

### Event Persistence

| Document | Description |
|---|---|
| [Event Persistence Service](<Backend-Design-Event-Persistence-Service>) | ZMQ Reactor server: 3 sockets, MySQL storage, lifecycle, known risks |
| [Data Model & Schemas](<Data-Model-&-Schemas>) | MySQL schema, ERD, stored procedures |
| [ZMQ Event Repository](<Front-Design-ZMQ-Event-Repository>) | Client side of the same REQ/REP contract |

### File Ingestion

| Document | Description |
|---|---|
| [File Ingestion Pipeline](<Backend-Design-File-Ingestion>) | Unattended FITS ingestion: watchdog polling, stability check, batch classify, buffered store |

### Classification Backend

| Document | Description |
|---|---|
| [Classification Design](<Classification-Design>) | CNN/BDT/NRG models, training tooling, pipeline integration |
| [Design Patterns §16](<Design-Patterns>) | `ZMQBasedClassifierServer` — mirrors the EPS Reactor |

### Shared Infrastructure (used by both frontend and backend)

| Document | Description |
|---|---|
| [EventHandler](<Front-Design-EventHandler>) | Transport-agnostic push messaging bus — filed under Frontend Design but genuinely bidirectional; see the callout on that page |
| [Configuration Manager](<Configuration-Manager>) | YAML-backed config service, read by every process |

**See also:** [System Design](<System Design (with diagrams)>) for the container-level diagram, [API Spec](<API Spec>) for wire-level socket contracts.
