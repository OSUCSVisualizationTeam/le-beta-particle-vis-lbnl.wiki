_Owner: OSU Visualization Team | Last updated: 2026-01-09 | Status: Draft_

# Visualization and Discernment of Low-Energy Beta Particle Tracks from Live CCD Detector Data (Start Here)

This wiki is the **single source of truth** for the project. 
<table>
  <tr>
    <td>

## Description

- The detection and quantitative analysis of tritium (3H), a low-energy
beta emitter, is crucial for several mission-critical areas, including
nuclear safeguards, environmental monitoring, and emergency response.
Current high-sensitivity methods, such as liquid scintillation counting
(LSC), require complex and impractical logistics, including chemical
cocktails and observation at exceptionally low temperatures over months.
These constraints render the gold-standard LSC methods impractical for
field conditions where real-time, portable analysis is necessary.
Scientists at the Applied Nuclear Physics Department of the Lawrence
Berkley National Laboratory (LBNL) have demonstrated that charged
coupled devices (CCDs), when combined with advanced deep learning, offer
the sensitivity and background rejection needed to move detection out of
the laboratory. This project is designed to bridge the gap from a
static, research-level environment to a fully functional, portable, and
real-time operational system. The core objective is to leverage LBNL's
deep learning methods to enable the real-time visualization and
discernment of beta, alpha, and muon particles in field conditions
through a Graphical User Interface (GUI) running on a portable computer.
The goal of this project is to create an interactive visual analysis
tool that empowers scientists to directly explore and experiment with
raw CCD data. By providing them with tools to filter, inspect, and
process the data visually, they can gain the crucial insights needed to
design and refine more effective machine learning models for classifying
particle interactions. While our immediate focus is to perfect tritium
detection, the system is fundamentally a flexible discovery platform,
enabling the team to look beyond this initial goal and potentially
uncover a whole universe of other signals and phenomena hidden within
the data.

    </td>
    <td align="right">
      <img src="vizteam.png" alt="OSU Visualization Team" width="256px">
    </td>
  </tr>
</table>

## Contents
- [Your Choice – whatever makes sense for your project.](<Your Choice – whatever makes sense for your project.>)
- [Assumptions, Dependencies, Constraints](<Assumptions, Dependencies, Constraints>)
- [Risk Register & Mitigations](<Risk Register & Mitigations>)
- [Data, Security, and Ethics](<Data, Security, and Ethics>) – What data you collect, how you protect it, and any ethical risks or mitigations.
- [Architecture Decision Records (ADRs)](<Architecture Decision Records (ADRs)>) – short, dated decisions with context.
- [API Spec](<API Spec>) – endpoints/contracts, example requests/responses.
- [Data Model & Schemas](<Data Model & Schemas>) – ERD, migrations strategy, seed data.
- [UI / UX](<UI - UX>) – wireframes, component library, accessibility checklist.
- [Observability](<Observability>) – logging, metrics, tracing; what to check first when things break.
- [Security & Privacy](<Security & Privacy>) – threat model, secrets handling, authZ/authN, data retention.
- [Meeting Notes & Decisions Log](<Meeting Notes & Decisions Log>) – quick summaries and action items.
- [Demo Scripts](<Demo Scripts>) – step-by-step flows for sprint demos & final presentation.
- [Deployment Guide](<Deployment Guide>) – prod/staging setup, environment variables, provisioning steps.
- [User Guide](<User Guide>) – user guide and walkthrough.
- [How it Works](<How it Works>) – Details on the ideas behind the code.
- [Ethics, Accessibility, & Inclusive Design](<Ethics, Accessibility, & Inclusive Design>) – risks, mitigations, checklists.
- [GenAI Usage Log & Citations](<GenAI Usage Log & Citations>) – how AI was used, prompts/summaries, attributions (matches course policy).
- [Handoff & Future Work](<Handoff & Future Work>) – known gaps, next steps, wishlist, lessons learned.
- [Licenses & Credits](<Licenses & Credits>) – third-party deps, licenses, attributions.
- [Glossary](<Glossary>) – project-specific terms and abbreviations.
- [Release Notes / Changelog](<Release Notes - Changelog>) – human-readable highlights per release.
- [FAQ](<FAQ>) – The beginnings of a knowledge base.

## Demo checklist (definition of success)
- [ ] TBD
- [ ] TBD
- [ ] TBD
