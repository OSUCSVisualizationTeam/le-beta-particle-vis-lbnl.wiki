_Owner: OSU Visualization Team | Last updated: 2026-01-09 | Status: Draft_

# Risk Register & Mitigations

## Risk register

| Risk | Probability | Impact | Mitigation |
|------|-------------|--------|------------|
| **Data Format Changes** (FITS/ML models change structure) | Low | Medium | Encapsulate access in Service classes / Data Models. |
| **Performance Bottlenecks** (Slow analysis of large files) | Medium | Medium | Use asynchronous worker threads (client) and DB indexing (server). |
| **Network Unavailability** (GUI loses connection to Backend) | Medium | Medium | Graceful degradation to "Offline Mode" (local file analysis only). |
| **Unconstrained Data Growth** (FITS filling disk) | High | High | Multi-stage lifecycle: Hot storage -> Archive (S3/NAS) -> Pruning. |
| **Model Drift** (Live data diverges from training) | High | Medium | "Human-in-the-loop" curation workflow to retraining models. |
| **Upstream Data Model Changes** (CCDData changes) | Medium | High | Pin dependencies; Integration tests; Request versioned library from LBNL. |
| **Client-Side Memory Exhaustion** (Multi-HDU files) | Medium | High | Lazy loading and downsampling for Mosaic View thumbnails. |
| **Configuration Drift** (Settings divergence) | Medium | High | Local cache in client SDK; Refresh from Redis; Periodic reconciliation. |


