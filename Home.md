_Owner: TBD | Last updated: 2026-01-09 | Status: Draft_

# Start Here
This wiki is the **single source of truth** for the project. Keep this Home page current; everything else hangs off it.
<table>
  <tr>
    <td>

## Tips that keep wikis useful:
- One-page "Start Here" stays current; everything else hangs off it.
- Owners + "Last updated" at the top of each page.
- Link to single source of truth (boards, repos, dashboards) – don't duplicate anything.
- Short ADRs, often – Architecture Decision Records (ADRs) tiny notes that capture an important technical decision, the context, and the consequences. 5–10 minutes each saves hours later.
- Links to demo scripts – double as acceptance tests and presentation prep.

    </td>
    <td align="right">
      <img src="vizteam.png" alt="Wiki Scholars" width="1000">
    </td>
  </tr>
</table>

## REQUIRED: Must-have wiki pages (if applicable to your project)
- [Project Overview & Goals](<Project Overview & Goals>)
  - A one-page summary of the problem, who benefits, and what “success” looks like (a short demo checklist works well). This anchors the team and gives graders a clear lens for evaluation.
- [Team Standards for Development](<Team Standards for Development>)
  - A concise summary of the most important working rules for your team, especially as they apply to development. Should cover:
    - Team Communication Standards – Concise summary of 461 policy. Update if necessary.
    - Coding Standards – language/style guides, linting, formatting, comments, etc.
    - Testing Plan & How to Run Tests – What you test (unit, integration, manual checks), test data, and how to run everything.
    - Branching & Release – git flow, versioning, tagging, release checklist.
    - Coding Review – when and how is code reviewed, using pull-requests, formal review sessions, pair-programming, etc.
    - CI/CD – policy and pipeline overview, who builds what and when, what runs where.
- [Requirements & Scope](<Requirements & Scope>)
  - Your key project requirements in condensed form. Include any important user stories, features or detailed specifications, metrics (e.g., responsiveness, reliability, projected number of users), project risks, plus links to important resources (Requirements Doc). Keeps the project feasible and ties testing back to intent.
- [System Design (with diagrams)](<System Design (with diagrams)>)
  - The big picture: main parts, how they talk, data flow, key assumptions, and links to important resources (Design Doc). Builds a shared mental model so teammates and reviewers can follow your design.
- [Developer Setup & Project Conventions](<Developer Setup & Project Conventions>)
  - Step-by-step: how to get the code, set it up, run it, and where things live in the repo. Reduces setup time for new contributors and TAs and avoids “works on my machine.”
- [Decision Log (short design notes)](<Decision Log (short design notes)>)
  - Small entries with: the question, options, the choice, and why (date + owner). Prevents re-hashing old debates and shows your reasoning to graders.
- [Release Plan & Notes (milestones/demos)](<Release Plan & Notes (milestones - demos)>)
  - For each milestone: what’s new, how to try it, and known issues. Helps you plan demos, communicate change, and track progress over the term.
- [Handoff, Reflection, and Future Work](<Handoff, Reflection, and Future Work>)
  - Limits of the current build, “if we had two more weeks,” and tips for the next team. Shows thoughtful reflection and sets up continuity.

## Recommended pages (choose 3 or more)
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
