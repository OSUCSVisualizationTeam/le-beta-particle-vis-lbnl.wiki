_Owner: OSU Visualization Team | Last updated: 2026-01-09 | Status: Draft_

# Handoff, Reflection, and Future Work

## Future Work (Wishlist)

### Infrastructure & Deployment
-   **Remote Deployment:** Move the Unattended Pipeline and MySQL database from local testing to a dedicated Linux server with GPU support.
-   **Data Archival:** Implement the "Multi-stage data lifecycle" policy. Automatically move processed FITS files to cold storage (e.g., Google Drive) and prune the hot storage to prevent disk exhaustion.

### Codebase Improvements
-   **Refactor `CCDData`:** Work with LBNL to extract the `CCDData` class into a separate, version-controlled library. This effectively mitigates the risk of upstream breaking changes.
-   **Web API:** Develop a REST API wrapper around the Event Persistence Service to allow for future web-based clients or mobile monitoring apps.

## Tips for the next team
-   **Start with:** Understanding the `CCDData` structure in `le-beta-particle-vis-lbnl/mlccd_diffusion`. This is the core data contract.
-   **Review:** The "Risk Register" regarding Model Drift. Always ensure there is a "Human-in-the-loop" workflow to verify the ML output.


