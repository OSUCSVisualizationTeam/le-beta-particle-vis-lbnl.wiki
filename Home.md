_Owner: OSU Visualization Team | Last updated: 2026-01-09 | Status: Draft_

# Visualization and Discernment of Low-Energy Beta Particle Tracks from Live CCD Detector Data (Start Here)

This wiki is the **single source of truth** for the project. 
<table>
  <tr>
    <td>

## Description

- Building on existing deep learning research from Lawrence Berkeley National Laboratory (LBNL), this project addresses the logistical challenges of traditional radiation detection. The core goal is to create an interactive visual analysis tool that empowers scientists to accelerate discovery and improve machine learning (ML) models. The system will provide a Graphical User Interface (GUI) to directly explore, filter, and experiment with raw Charge-Coupled Device (CCD) data. This visual-first approach facilitates the insights needed to design and refine more effective ML classifiers for particle interactions. While the initial focus is on enhancing tritium detection, the solution is fundamentally a flexible discovery platform, designed to uncover a broad range of phenomena hidden within the data and bridge the gap between research and a real-time, portable detection system.

    </td>
    <td width="256px">
      <img src="vizteam.png" alt="OSU Visualization Team" width="256px">
    </td>
  </tr>
</table>

## Contents
- [Assumptions, Dependencies, Constraints](<Assumptions, Dependencies, Constraints>)
- [Configuration Manager](<Configuration-Manager>) - YAML-backed configuration service architecture and usage
- [Configuration Keys](<Configuration Keys>) - Full registry of configuration keys
- [Risk Register & Mitigations](<Risk Register & Mitigations>)
- [API Spec](<API Spec>) – endpoints/contracts, example requests/responses.
- [Data Model & Schemas](<Data Model & Schemas>) – MySQL schema, ERD, core object model.
- [System Design (with diagrams)](<System Design (with diagrams)>) – big picture, data flow, communication architecture.
- [Frontend Design](<Frontend-Design>) – MVVM architecture, tools, and rendering pipeline.
- [Backend Design](<Backend-Design>) – service orchestration, EPS, and shared infrastructure.
- [Export Design](<Export-Design>) – historical export pipeline: HDF5, Cluster Card PNGs, cancellation.
- [Classification Design](<Classification-Design>) – CNN/NRG/BDT tritium classifier subsystem, training tooling, and pipeline integration.
- [Design Patterns](<Design-Patterns>) – pattern-by-pattern reference for every major subsystem.
- [Architecture Decision Records (ADRs)](<Architecture-Decision-Records-(ADRs)>) – point-in-time architecture decisions.
- [UI / UX](<UI - UX>) – wireframes, component library, accessibility checklist.
- [Observability](<Observability>) – logging, metrics, tracing; what to check first when things break.
- [Investigation Log](<Investigation-Log>) – debugging narratives for non-obvious bugs: confirmed root causes, and the dead ends ruled out along the way.
- [Demo Scripts](<Demo Scripts>) – step-by-step flows for sprint demos & final presentation.
- [Deployment Guide](<Deployment Guide>) – prod/staging setup, environment variables, provisioning steps.
- [User Guide](<User Guide>) – user guide and walkthrough.
- [Coding Style Guide](<Coding Style Guide>) - team style guide
- [How it Works](<How it Works>) – Details on the ideas behind the code.
- [GenAI Usage Log & Citations](<GenAI Usage Log & Citations>) – how AI was used, prompts/summaries, attributions (matches course policy).
- [Handoff & Future Work](<Handoff & Future Work>) – known gaps, next steps, wishlist, lessons learned.
- [Licenses & Credits](<Licenses & Credits>) – third-party deps, licenses, attributions.
- [Glossary](<Glossary>) – project-specific terms and abbreviations.
- [Release Notes / Changelog](<Release Notes - Changelog>) – human-readable highlights per release.
- [FAQ](<FAQ>) – The beginnings of a knowledge base.

