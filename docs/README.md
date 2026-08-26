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

OctoAcme's project management processes center on three core personas—Project Managers (who coordinate delivery and manage risk), Product Managers (who define outcomes and prioritize work), and Developers (who implement solutions and collaborate on design)—working together with a regular communication cadence of daily standups, weekly delivery syncs, and consistent stakeholder updates. Quality is embedded throughout execution with unit tests, integration tests, end-to-end smoke tests, and automated security scanning in CI, while risk management follows a structured approach with a Risk Register reviewed weekly and a three-level escalation path for blockers. Retrospectives conducted after sprints, releases, or incidents reinforce a culture of continuous improvement, with 2-3 prioritized action items capturing learnings for future projects.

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
