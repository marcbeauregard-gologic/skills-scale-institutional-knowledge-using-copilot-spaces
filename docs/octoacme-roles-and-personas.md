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

## Release Manager

### Role Summary
Release Managers coordinate release readiness and delivery so that deployments are predictable, controlled, and communicated clearly.

### Responsibilities
- Confirm that acceptance criteria, CI checks, security scans, and smoke tests are complete
- Schedule deployment windows and coordinate deployment activities
- Maintain rollback and mitigation plans
- Communicate release status and known issues to stakeholders, support, and operations

### Goals
- Reduce deployment risk and unplanned outages
- Improve release predictability and observability
- Ensure successful handoff from delivery teams to operations

### Interactions with Existing Roles
- Works with the Project Manager on timelines, dependencies, and stakeholder communication.
- Works with the Product Manager to confirm feature readiness and release scope.
- Coordinates with Developers on deployment packages and rollback procedures.
- Partners with QA/Testing on pre-release validation and smoke tests.
- Coordinates with Operations/SRE and on-call teams for deployment and post-release monitoring.

---

## Security Lead

### Role Summary
Security Leads establish security requirements and help teams identify, assess, and remediate security risks throughout delivery.

### Responsibilities
- Define applicable security requirements and review expectations
- Review architecture and changes with elevated risk
- Coordinate vulnerability triage and remediation priorities
- Support incident response and security escalation

### Goals
- Reduce security risk without blocking necessary delivery
- Improve consistent security review and remediation practices
- Ensure that security decisions and exceptions are documented

### Interactions with Existing Roles
- Advises the Project Manager and Product Manager on security constraints and risk decisions.
- Partners with Developers to embed secure design and remediation into implementation.
- Works with QA/Testing to define security test coverage and verify fixes.
- Coordinates with Operations/SRE during security incidents and operational hardening.

---

## Scrum Master / Delivery Facilitator

### Role Summary
Scrum Masters and Delivery Facilitators improve team flow by facilitating agile ceremonies, identifying impediments, and coaching the team toward continuous improvement.

### Responsibilities
- Facilitate sprint planning, standups, reviews, retrospectives, and refinement as appropriate
- Track and help remove delivery impediments
- Encourage transparent communication and healthy team practices
- Support the team in improving process consistency and flow

### Goals
- Improve team focus, flow, and delivery predictability
- Reduce recurring impediments and meeting overhead
- Strengthen psychological safety and continuous improvement

### Interactions with Existing Roles
- Works with the Project Manager on schedules, dependencies, and delivery risks without duplicating PM ownership.
- Partners with the Product Manager to maintain a well-understood and achievable backlog.
- Facilitates collaboration among Developers and QA/Testing.
- Uses stakeholder feedback, especially from Product Managers and Sponsors, to improve ways of working.

---

## UX/Design Lead

### Role Summary
UX/Design Leads represent users throughout discovery and delivery, translating customer needs into usable and accessible interaction designs.

### Responsibilities
- Conduct or synthesize user research and usability findings
- Define user flows, interaction models, prototypes, and design specifications
- Provide design criteria for acceptance and implementation
- Review delivered experiences for usability and accessibility

### Goals
- Improve usability, accessibility, and customer value
- Validate solutions early through prototypes and feedback
- Keep product decisions grounded in user needs

### Interactions with Existing Roles
- Collaborates with the Product Manager to shape problem statements and success criteria.
- Works with Developers during design, implementation, and code review.
- Partners with QA/Testing on usability, accessibility, and acceptance criteria.
- Presents findings and trade-offs to Stakeholders and the Project Manager.

---

## Data / Analytics Lead

### Role Summary
Data and Analytics Leads define measurement approaches and turn project data into evidence that supports prioritization, delivery decisions, and outcome evaluation.

### Responsibilities
- Define measurable success metrics and instrumentation requirements
- Develop analysis plans, dashboards, and reporting views
- Interpret usage, quality, and operational data
- Identify insights that inform experiments and backlog priorities

### Goals
- Make project decisions traceable to measurable outcomes
- Improve visibility into user behavior and delivery health
- Reduce uncertainty through timely and credible evidence

### Interactions with Existing Roles
- Partners with the Product Manager to define success metrics and evaluate outcomes.
- Advises the Project Manager on progress and outcome indicators.
- Works with Developers to specify telemetry and validate data quality.
- Collaborates with QA/Testing on measurement and reporting validation.
- Shares findings with Stakeholders to support decisions and updates.

---

## Operations / SRE / On-call Owner

### Role Summary
Operations, SRE, and on-call owners ensure that delivered software is observable, supportable, and resilient in production.

### Responsibilities
- Define operational readiness, monitoring, alerting, and capacity expectations
- Participate in incident response and root-cause analysis
- Maintain runbooks and on-call escalation processes
- Coordinate production verification and operational remediation

### Goals
- Improve reliability, availability, and recovery
- Reduce incident response time and operational risk
- Create clear operational handoffs from delivery teams

### Interactions with Existing Roles
- Works with Developers to implement observability and operational improvements.
- Coordinates release readiness and monitoring with the Release Manager.
- Supports the Project Manager and Product Manager with operational risks and capacity decisions.
- Partners with Security Leads during operational security incidents.
- Escalates critical issues through the Project Manager and Sponsor when needed.

---

## Customer Support Lead

### Role Summary
Customer Support Leads represent customer-facing support needs and communicate recurring issues, readiness considerations, and known defects.

### Responsibilities
- Collect, summarize, and escalate recurring customer issues
- Validate support readiness, documentation, and known-issue coverage
- Prepare support teams for releases and migrations
- Feed customer feedback into product and delivery discussions

### Goals
- Reduce customer impact and support burden
- Improve release readiness from the support perspective
- Ensure customer feedback reaches the appropriate decision makers

### Interactions with Existing Roles
- Gives the Product Manager evidence about customer pain points and feature demand.
- Alerts the Project Manager to customer-impacting risks and support dependencies.
- Works with Developers and QA/Testing on reproduction, verification, and known issues.
- Coordinates with the Release Manager and Change/Communications Lead on launch readiness and customer messaging.

---

## Change / Communications Lead

### Role Summary
Change and Communications Leads plan and coordinate stakeholder, customer, and internal messaging for significant or cross-functional changes.

### Responsibilities
- Develop communication plans and stakeholder mappings
- Draft or coordinate release announcements and change guidance
- Identify training, documentation, or adoption support needs
- Track stakeholder readiness and unresolved communication risks

### Goals
- Improve stakeholder awareness and adoption
- Reduce confusion and avoidable support volume
- Ensure consistent and timely communication across audiences

### Interactions with Existing Roles
- Partners with the Project Manager on stakeholder plans and delivery milestones.
- Coordinates release scope and timing with the Product Manager and Release Manager.
- Works with Customer Support on known issues, documentation, and user messaging.
- Supports Developers and UX/Design Leads by communicating approved release guidance and readiness requirements.
- Communicates decisions and updates to Stakeholders.

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.
- Apply personas only where they add decision clarity; teams may combine roles based on project size and capacity.

