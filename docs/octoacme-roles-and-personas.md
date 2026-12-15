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

## UX / Design Lead

### Role Summary
The UX / Design Lead represents customer needs in the product experience and owns interaction design, user research, and design quality.

### Responsibilities
- Plan and conduct user research and usability validation
- Translate customer and product requirements into user flows and interaction designs
- Maintain design standards and reusable patterns
- Communicate design decisions and trade-offs
- Identify usability risks and propose mitigations

### Goals
- Improve usability and accessibility
- Reduce ambiguity before implementation
- Create consistent experiences across features

### Typical Communication
- Design reviews with Product Managers and Developers
- Usability sessions with customers or representative users
- Acceptance criteria and handoff notes with QA/Testing

### Interactions with Existing Roles
- Partners with Product Managers to define customer problems and success measures.
- Works with Developers on feasibility, implementation details, and design fidelity.
- Works with QA/Testing to define usability expectations and validate the completed experience.
- Provides user and usability context to Project Managers for planning and risk tracking.

---

## QA / Testing Lead

### Role Summary
The QA / Testing Lead owns the quality strategy and coordinates validation needed to confirm that work meets acceptance criteria.

### Responsibilities
- Define test strategy, coverage, and quality risks
- Maintain automated and manual testing approaches
- Coordinate feature acceptance and pre-release validation
- Track defects and communicate quality status
- Recommend entry, exit, and release-readiness criteria

### Goals
- Detect defects early and consistently
- Improve testability and automation coverage
- Provide reliable evidence of release readiness

### Typical Communication
- Test planning and quality-risk reviews
- Defect triage with Developers and Product Managers
- Release-readiness updates with Project Managers

### Interactions with Existing Roles
- Partners with Product Managers to clarify expected behavior and acceptance criteria.
- Works with Developers to improve testability and resolve defects.
- Collaborates with UX / Design Leads on usability and accessibility validation.
- Coordinates with Release / DevOps Leads on test environments and pre-release checks.
- Reports quality status and blockers to Project Managers.

---

## Release / DevOps Lead

### Role Summary
The Release / DevOps Lead owns deployment readiness and coordinates safe, repeatable releases into the delivery and production environments.

### Responsibilities
- Maintain deployment pipelines and environment configuration
- Coordinate release windows and rollout steps
- Prepare rollback and mitigation procedures
- Verify post-deployment health and critical flows
- Improve observability and operational readiness

### Goals
- Make releases repeatable and reversible
- Minimize deployment risk and recovery time
- Improve confidence in production changes

### Typical Communication
- Release planning and change reviews
- Deployment coordination with Developers and QA/Testing
- Status and rollback updates with Project Managers and stakeholders

### Interactions with Existing Roles
- Works with Developers to define release requirements and operational dependencies.
- Partners with QA/Testing on environment readiness and pre-release checks.
- Coordinates security and compliance checks with the Security / Compliance Lead.
- Keeps Project Managers informed of release timelines, risks, and go/no-go status.
- Supports Customer / Support Leads with rollout details and known-impact communications.

---

## Security / Compliance Lead

### Role Summary
The Security / Compliance Lead defines security and compliance expectations and helps the team identify and mitigate related risks throughout delivery.

### Responsibilities
- Translate security and compliance requirements into actionable controls
- Review designs, dependencies, and release risks
- Coordinate security testing and remediation
- Support incident response and evidence collection
- Maintain escalation and exception processes

### Goals
- Reduce security and compliance risk
- Make security requirements clear and testable
- Improve incident readiness and traceability

### Typical Communication
- Security and compliance reviews
- Risk and remediation updates
- Incident coordination and escalation reports

### Interactions with Existing Roles
- Works with Developers to design and implement secure, compliant solutions.
- Partners with QA/Testing to define and validate security-related tests.
- Collaborates with Release / DevOps Leads on secure deployment and operational controls.
- Provides risk assessments and escalation guidance to Project Managers.
- Communicates requirements and incidents to affected stakeholders.

---

## Data / Analytics Lead

### Role Summary
The Data / Analytics Lead ensures that product outcomes are measurable and that project decisions are supported by reliable data.

### Responsibilities
- Define metrics, baselines, and measurement plans
- Specify instrumentation and analytics requirements
- Build or maintain dashboards and reporting
- Interpret product and delivery signals
- Recommend follow-up experiments or changes based on evidence

### Goals
- Establish clear, measurable success criteria
- Improve data quality and decision visibility
- Connect delivered work to customer and business outcomes

### Typical Communication
- Metrics planning with Product Managers
- Instrumentation reviews with Developers
- Outcome and adoption reviews with stakeholders

### Interactions with Existing Roles
- Partners with Product Managers to set success metrics and evaluate outcomes.
- Works with Developers to implement accurate instrumentation and telemetry.
- Supports QA/Testing with validation of critical events and reporting.
- Gives Project Managers evidence for status updates, trade-offs, and milestone decisions.
- Shares findings and recommended actions with stakeholders and Customer / Support Leads.

---

## Customer / Support Lead

### Role Summary
The Customer / Support Lead represents customer impact and ensures that support operations and customer communications are ready for changes and incidents.

### Responsibilities
- Collect and prioritize recurring customer pain points and feedback
- Document known issues and customer-impact expectations
- Prepare support content, scripts, and escalation guidance
- Coordinate rollout communications and operational readiness
- Track post-release feedback and emerging incidents

### Goals
- Improve customer readiness and satisfaction
- Reduce support burden and resolution time
- Surface customer impact early in delivery

### Typical Communication
- Customer and support readiness reviews
- Known-issue and incident updates
- Release feedback and feedback-loop summaries

### Interactions with Existing Roles
- Partners with Product Managers to provide customer context and validate priorities.
- Works with Developers on supportability, diagnostics, and customer-facing fixes.
- Coordinates known issues and acceptance concerns with QA/Testing.
- Uses release plans and rollout details from Release / DevOps Leads.
- Raises customer-impact risks and decisions to Project Managers and stakeholders.

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

