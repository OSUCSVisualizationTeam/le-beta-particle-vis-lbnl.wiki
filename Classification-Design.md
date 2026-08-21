_Owner: OSU Visualization Team | Last updated: 2026-08-21 | Status: Active_

# Classification Design

The tritium classification subsystem (issue #54) runs the lab's three ML models — CNN, NRG, BDT — against real trained artifacts, behind a swappable `ClassifierService` Strategy (`common/ClassifierService.py`). It is wired into both the interactive Raw Data classification dialog and the unattended file-ingestion pipeline, and is backed by a standalone training toolchain that produces the artifacts it loads.

| Document | Description |
|---|---|
| [LBNL Tritium Classification](<Front-Design-Tritium-Classification>) | Full design: model mapping, training-artifact contract, single-pass pipeline integration, burst throttling, startup pre-warm, sequence diagram |
| [Architecture Decision Records](<Architecture-Decision-Records-(ADRs)>) | ADR-0011 (model provenance — trained from scratch, not lab-provided weights), ADR-0012 (single-pass pipeline integration + burst throttling), ADR-0013 (startup pre-warm, no second readiness channel) |
| [Training Tooling](https://github.com/OSUCSVisualizationTeam/le-beta-particle-vis-lbnl/blob/main/tools/training/README.md) | `train_cnn.py` / `train_nrg.py` / `train_bdt.py` — standalone scripts producing the `classifier:lbnl_model_weights_dir` artifact contract, plus two documented `mlccd_models` bug workarounds |

**See also:** [Configuration Keys](<Configuration-Keys>) for the `classifier:*` key block, [Data Model & Schemas](<Data-Model-&-Schemas>) for the per-model score columns on `clusters`, and [Frontend Design](<Frontend-Design>) for where the classification dialog sits in the Raw Data Analysis feature map.
