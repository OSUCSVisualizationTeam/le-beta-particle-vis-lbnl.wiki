_Owner: OSU Visualization Team | Last updated: 2026-01-09 | Status: Draft_

# Project Overview & Goals

## Summary

### Problem
The detection and quantitative analysis of tritium (3H), a low-energy beta emitter, is crucial for nuclear safeguards and environmental monitoring. Current high-sensitivity methods, such as liquid scintillation counting (LSC), require complex logistics, chemical cocktails, and long observation times at low temperatures. These constraints render gold-standard methods impractical for field conditions where real-time, portable analysis is necessary.

### Who benefits
- **Scientists at LBNL (Applied Nuclear Physics Department):** Enables them to accelerate discovery and improve ML models.
- **Nuclear Safeguards & Environmental Monitoring:** Provides a portable, real-time detection system.
- **Emergency Response:** Facilitates rapid in-field analysis.

### What success looks like
The creation of an interactive visual analysis tool that empowers scientists to directly explore, filter, and experiment with raw CCD data. The system bridges the gap from a static, research-level environment to a fully functional, portable, and real-time operational system. It successfully decouples high-precision unattended processing from fluid, human-driven interactive analysis.

## Short demo checklist
- [ ] **Ingest Data:** Unattended pipeline detects and processes a new FITS file.
- [ ] **Live Monitoring:** GUI "Live Mode" receives a Redis signal and updates the dashboard in real-time.
- [ ] **Visual Analysis:** User loads a raw FITS file, navigates the Mosaic View, and applies the Interactive Filter Stack.
- [ ] **Discovery:** User runs asynchronous clustering (HDBSCAN) on a region of interest.
- [ ] **Curation:** User manually selects a cluster and exports it for model training.
- [ ] **Historical Query:** User filters past events by date/confidence and views statistical summaries.

