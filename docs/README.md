# OctoAcme Project Management Documentation

## Welcome

This directory contains comprehensive guides for running projects at OctoAcme. Whether you're starting a new initiative or looking to improve your delivery process, these documents provide step-by-step guidance and practical templates for every phase of project execution.

## Our Approach

OctoAcme follows a structured yet flexible project management methodology built on five core principles:

- **Customer-first**: Prioritize customer value and usability in all decisions
- **Iterative delivery**: Deliver small, testable increments to reduce risk
- **Clear ownership**: Each project has a named PM and Product Lead
- **Data-informed decisions**: Measure impact and iterate based on evidence
- **Psychological safety**: Encourage feedback and learning across the team

## Project Lifecycle

Our five-phase approach guides projects from idea to closure:

1. **Initiation**: Define the problem, stakeholders, and high-level timeline
2. **Planning**: Break work into shippable increments and identify dependencies
3. **Execution**: Build, test, review, and iterate on a regular cadence
4. **Release**: Deploy to production safely and verify success
5. **Close & Retrospective**: Capture learnings and plan improvements

## Project Management Overview

OctoAcme manages work through initiation, planning, execution, release, and retrospective/closure. Initiation validates the problem, measurable success criteria, stakeholders, timeline, risks, resources, and go/no-go decision in a Project One-pager. Planning turns approved work into a prioritized backlog with clear acceptance criteria, estimates, a Definition of Done, dependencies, milestones, and a release plan.

Delivery is organized around a project board with Backlog, Ready, In Progress, In Review, QA, and Done stages. Small pull requests include issue links and acceptance criteria, while developers implement and test features and the team demonstrates progress at regular reviews. Project Managers coordinate schedules, risks, dependencies, and status reporting; Product Managers define outcomes and prioritize the backlog; Developers build and maintain the solution; and QA, stakeholders, and other partners provide quality and approval input.

Communication stays consistent and transparent through 15-minute daily standups, weekly PM/Product and delivery syncs, milestone demos, stakeholder updates, and ad-hoc escalation. Risks and dependencies are tracked in a Risk Register and reviewed regularly, with team-level triage escalating to the Product Lead and Sponsor when needed. Quality is embedded through unit and integration tests, end-to-end smoke tests for critical flows, manual QA when appropriate, linting and automated security scans in CI, pull-request approval, and pre-release staging checks.

Release preparation includes passing CI and security scans, completed acceptance criteria, release notes, rollback or mitigation plans, and smoke testing before deployment. Production changes are verified and announced to stakeholders and support, while incidents trigger on-call response and rollback when necessary. After sprints, releases, milestones, or incidents, retrospectives capture what worked, prioritize action items with owners and due dates, and feed learning back into the backlog so OctoAcme can improve continuously.

## Documentation

### Getting Started

- **[Project Management Overview](octoacme-project-management-overview.md)** — Start here for a concise introduction to roles, key artifacts, and our lifecycle
- **[Roles & Personas](octoacme-roles-and-personas.md)** — Understand responsibilities of Developers, Product Managers, and Project Managers

### By Phase

- **[Project Initiation](octoacme-project-initiation.md)** — Validate business need and create a Project One-pager
- **[Project Planning](octoacme-project-planning.md)** — Build your backlog, estimate scope, and define release milestones
- **[Execution & Tracking](octoacme-execution-and-tracking.md)** — Manage day-to-day delivery, standups, and quality
- **[Release & Deployment](octoacme-release-and-deployment.md)** — Safely release features to production
- **[Retrospective & Continuous Improvement](octoacme-retrospective-and-continuous-improvement.md)** — Capture learnings and drive improvements

### Cross-Cutting Topics

- **[Risk Management & Communication](octoacme-risks-and-communication.md)** — Identify, escalate, and communicate risks; manage stakeholder updates

## Quick Start for New Team Members

1. **First, read**: [Project Management Overview](octoacme-project-management-overview.md) and [Roles & Personas](octoacme-roles-and-personas.md) to understand our approach and your role
2. **Starting a project?**: Follow [Project Initiation](octoacme-project-initiation.md) to create your Project One-pager
3. **Planning your work?**: Use [Project Planning](octoacme-project-planning.md) to build your backlog and timeline
4. **Executing daily?**: Reference [Execution & Tracking](octoacme-execution-and-tracking.md) for standups, reviews, and quality gates
5. **Releasing soon?**: Check [Release & Deployment](octoacme-release-and-deployment.md) for pre-release requirements and deployment checklists
6. **Wrapping up?**: Conduct a [Retrospective](octoacme-retrospective-and-continuous-improvement.md) to capture learnings
7. **Managing risk?**: Use [Risk Management & Communication](octoacme-risks-and-communication.md) throughout all phases

## Key Artifacts

Every OctoAcme project should maintain these core documents:

- **Project Charter / One-pager**: Problem statement, objectives, success metrics, stakeholders, timeline
- **Backlog**: Prioritized list of features and fixes with acceptance criteria
- **Project Board**: Visual workflow (Backlog → Ready → In Progress → In Review → QA → Done)
- **Risk Register**: Tracked risks with impact, likelihood, owner, and mitigation plans
- **Release Notes**: Summary of changes, known issues, and migration steps
- **Retrospective Notes**: Learnings and action items for continuous improvement

## Communication Cadence

- **Daily**: 15-minute standups focused on progress, blockers, and dependencies
- **Weekly**: Delivery sync between PM, PdM, and engineering leads; stakeholder status updates
- **Per Sprint/Milestone**: Demo and review session with stakeholders
- **Post-Release**: Retrospective to capture learnings and plan improvements
- **Ad-hoc**: Escalations for critical blockers or risks

## How to Use These Docs

- **Keep your Project Charter updated** in your project repository
- **Add process-specific docs** to `.copilot/` if you want Copilot Spaces to use them as context
- **Reference templates** provided in each guide for checklists, one-pagers, and status updates
- **Adapt to your context**: These processes are flexible—scale and customize for your team's needs
- **Feedback welcome**: If you identify gaps or improvements, create an issue with the [Add Content to Project Management Process Docs](../.github/ISSUE_TEMPLATE/add-update-content-to-process-docs.yml) template
