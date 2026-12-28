# OctoAcme Personas

This document defines typical roles and responsibilities used in OctoAcme project docs and exercises.

---

## Developers

### Role Summary
Developers design, build, test, and deliver software components. They collaborate with product and project leads to implement features that meet acceptance criteria and quality standards.

### Responsibilities
- Implement features and fixes to meet acceptance criteria
- Write and maintain tests and documentation
- Participate in design and code reviews
- Assist in estimating and planning work
- Help identify technical risks and propose mitigations

### Goals
- Deliver reliable, maintainable code
- Reduce cycle time from idea to production
- Maintain high test coverage and observability

### Typical Communication
- Daily standups and sprint planning
- PR descriptions and code review comments
- Technical design docs when needed

---

## Product Managers

### Role Summary
Product Managers define what should be built to deliver customer and business value. They own the product vision, prioritize the backlog, and measure outcomes.

### Responsibilities
- Define problem statements and success metrics
- Prioritize the roadmap and backlog
- Collaborate with stakeholders and engineering on trade-offs
- Validate solutions through user research and metrics

### Goals
- Maximize customer value and impact
- Make clear, data-driven prioritization decisions
- Ensure product-market fit and usability

### Typical Communication
- Weekly alignment with PM and engineering leads
- Roadmap updates and stakeholder briefings
- Acceptance criteria and feature specs

---

## Project Managers

### Role Summary
Project Managers coordinate delivery activities, manage schedules, risks, and communications. They enable the team to deliver on commitments efficiently.

### Responsibilities
- Create and maintain project plans and timelines
- Manage risks, dependencies, and resource constraints
- Facilitate meetings (kickoff, planning, retrospectives)
- Ensure consistent project documentation and status reporting
- Coordinate cross-team and stakeholder communication

### Goals
- Deliver projects on time and within scope
- Minimize unplanned work and escalations
- Maintain transparency and alignment across stakeholders

### Typical Communication
- Weekly status updates and stakeholder reports
- Risk registers and decision logs
- Coordination via project boards and meeting facilitation

---

## QA Leads / Test Managers

### Role Summary
QA Leads define and coordinate the test strategy. They make quality risks and release readiness visible to the delivery team.

### Responsibilities
- Define test scope, coverage, quality gates, and release readiness criteria
- Coordinate unit, integration, end-to-end, exploratory, and manual testing
- Maintain test environments and advocate for useful test automation
- Identify quality risks and track defects to resolution
- Advise on acceptance criteria and verify that delivered behavior meets them

### Goals
- Prevent defects from reaching production
- Provide fast, reliable feedback on quality
- Make acceptance and release decisions evidence-based

### Typical Communication
- Partners with Developers on testability, automation, defect reproduction, and fixes
- Works with Product Managers to clarify acceptance criteria and quality trade-offs
- Works with Project Managers to track quality risks, milestones, and release blockers
- Coordinates with Release Managers and SREs on release validation and operational readiness

---

## Security Leads

### Role Summary
Security Leads establish security expectations and help the team understand and address security risk.

### Responsibilities
- Define security requirements, threat considerations, and review thresholds
- Review high-risk designs and changes
- Coordinate security findings, mitigations, and vulnerability response
- Support incident response and recommend preventive improvements

### Goals
- Reduce likelihood and impact of security vulnerabilities
- Integrate security reviews into delivery without creating avoidable bottlenecks
- Ensure security risks and exceptions have clear owners

### Typical Communication
- Partners with Developers on secure design, implementation, remediation, and validation
- Advises Product Managers on security trade-offs and customer impact
- Works with Project Managers to track security dependencies, blockers, and escalations
- Coordinates with SREs and Release Managers during incidents and sensitive deployments

---

## Release Managers

### Role Summary
Release Managers coordinate the activities needed to deploy and communicate a release safely.

### Responsibilities
- Confirm release scope, timing, prerequisites, approvals, and responsibilities
- Coordinate deployment steps, rollback or mitigation plans, and post-release verification
- Prepare or coordinate release notes and stakeholder announcements
- Track unresolved release risks and blockers

### Goals
- Deliver production changes predictably and with minimal disruption
- Make rollback and recovery actions ready before deployment
- Keep stakeholders informed about release status and impact

### Typical Communication
- Partners with Developers on deployment requirements, implementation, and verification
- Works with QA Leads and SREs to confirm test and operational readiness
- Coordinates schedules and stakeholder communications with Project Managers
- Confirms outcome and customer messaging with Product Managers and Sponsors

---

## Business Stakeholders / Sponsors

### Role Summary
Business Stakeholders and Sponsors provide business context, authority, and support for project decisions.

### Responsibilities
- Clarify business goals, constraints, funding, and desired outcomes
- Approve major scope, priority, budget, or timeline decisions within their authority
- Resolve cross-functional conflicts and provide executive sponsorship
- Confirm whether delivered outcomes provide the expected business value

### Goals
- Ensure project investments remain aligned with organizational priorities
- Enable timely decisions on material trade-offs
- Support adoption and realization of the intended outcomes

### Typical Communication
- Partners with Product Managers to confirm goals, success measures, and priority trade-offs
- Works with Project Managers on scope, funding, timeline, risks, and escalations
- Provides input to Developers and QA on domain constraints and acceptance value
- Receives milestone updates and major risk or decision summaries

---

## Business Analysts / Requirements Analysts

### Role Summary
Business Analysts translate business needs into clear, testable requirements and maintain traceability to expected outcomes.

### Responsibilities
- Gather, clarify, and document requirements and assumptions
- Map current and future workflows and identify gaps or dependencies
- Break ambiguous needs into detailed scenarios and acceptance expectations
- Maintain requirements traceability to success metrics and resolved decisions

### Goals
- Reduce ambiguity and rework caused by incomplete or conflicting requirements
- Ensure requirements reflect business and customer needs
- Keep decisions, assumptions, and acceptance expectations visible

### Typical Communication
- Partners with Product Managers on problem statements, priorities, outcomes, and scope
- Works with Developers to clarify feasibility, detailed behavior, dependencies, and technical constraints
- Collaborates with QA Leads to turn requirements into test scenarios and acceptance criteria
- Provides Project Managers with refined scope, unresolved decisions, and dependency risks

---

## On-call / Site Reliability Engineers

### Role Summary
On-call and Site Reliability Engineers maintain operational readiness and improve the reliability of services running in production.

### Responsibilities
- Define and monitor service-level indicators and operational targets
- Build and review observability, alerting, capacity, backup, and recovery practices
- Coordinate incident response, post-incident analysis, and remediation
- Assess operational risk for releases and major changes

### Goals
- Improve availability, performance, and recoverability
- Reduce incident frequency and time to restore service
- Make operational risks and remediation actions explicit

### Typical Communication
- Partners with Developers on reliability improvements, instrumentation, and production fixes
- Works with QA Leads on resilience, failure, and recovery testing
- Advises Product Managers on operational risk and customer impact
- Coordinates incident communications and remediation timelines with Project Managers and Release Managers

---

## Technical Leads / Architects

### Role Summary
Technical Leads and Architects set and guide technical direction, ensuring solutions remain coherent, maintainable, and aligned with project constraints.

### Responsibilities
- Establish or contribute to technical direction and architectural principles
- Identify architectural risks, integration dependencies, and significant technical trade-offs
- Facilitate design and code reviews
- Guide implementation choices and technical debt remediation

### Goals
- Keep the solution reliable, scalable, maintainable, and consistent with standards
- Resolve technical risks early and make trade-offs explicit
- Improve engineering quality through reusable patterns and effective reviews

### Typical Communication
- Partners with Developers on design, implementation, code review, and technical mentoring
- Works with Product Managers to explain technical trade-offs and shape feasible solutions
- Coordinates technical sequencing and risks with Project Managers
- Consults QA Leads and SREs on testability, observability, security, and operational design

---

## Using Additional Personas

Not every project needs every persona. Responsibilities may be combined for smaller teams, and projects should name an accountable owner for each major activity. The role names above add clarity but do not replace the established responsibilities of Developers, Product Managers, Project Managers, QA, or stakeholders.

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

