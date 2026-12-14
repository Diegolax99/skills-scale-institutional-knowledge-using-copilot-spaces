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

## Business Analysts

### Role Summary
Business Analysts clarify stakeholder needs and translate them into measurable requirements, process flows, and acceptance criteria. They help the team maintain traceability from the problem through delivery.

### Responsibilities
- Elicit and document stakeholder needs and constraints
- Convert high-level needs into clear requirements and acceptance criteria
- Map current and target processes
- Maintain requirements and scope traceability
- Facilitate requirement clarification and impact analysis

### Goals
- Ensure delivered work solves the intended business problem
- Reduce ambiguity and rework caused by incomplete requirements
- Maintain a shared understanding of scope and dependencies

### Typical Communication
- Requirements and process workshops
- Backlog refinement and acceptance-criteria reviews
- Stakeholder interviews and decision logs

### Interactions with Existing Roles
- Partner with the **Product Manager** to refine the problem statement and prioritize needs.
- Work with **Developers** to clarify feasibility, behavior, and edge cases.
- Support the **Project Manager** by identifying scope changes, dependencies, and stakeholder decisions.

---

## UX/Design Leads

### Role Summary
UX/Design Leads represent users in planning and delivery. They lead research, interaction design, accessibility, and design-system decisions, and connect validated needs to implementable specifications.

### Responsibilities
- Plan and conduct or synthesize user research
- Create user flows, prototypes, and interaction specifications
- Apply accessibility and design-system standards
- Facilitate design reviews and usability validation
- Document design decisions and unresolved trade-offs

### Goals
- Improve usability, accessibility, and consistency
- Validate assumptions before and after implementation
- Reduce rework by resolving user-facing decisions early

### Typical Communication
- Design critiques and usability sessions
- Prototypes and annotated specifications
- Accessibility reviews and user feedback summaries

### Interactions with Existing Roles
- Collaborate with the **Product Manager** to validate user needs, outcomes, and prioritization.
- Work with **Developers** to make designs feasible and implementable.
- Coordinate with the **Project Manager** to schedule research, reviews, and design dependencies.

---

## QA/Test Leads

### Role Summary
QA/Test Leads own test strategy and quality risk management. They ensure that acceptance criteria are testable and that release decisions are supported by appropriate evidence.

### Responsibilities
- Define test strategy, scope, and quality-risk priorities
- Plan functional, integration, regression, and non-functional testing
- Establish traceability from requirements to test evidence
- Coordinate defect triage and quality gates
- Advise on release readiness and residual risks

### Goals
- Prevent defects from reaching users
- Improve the testability and reliability of delivered work
- Make quality risks visible and actionable

### Typical Communication
- Test plans and quality-risk reviews
- Defect triage and release-readiness reports
- Automated test results and exploratory-test findings

### Interactions with Existing Roles
- Work with **Developers** on testability, test coverage, environments, and defect resolution.
- Align with the **Product Manager** on acceptance criteria and quality trade-offs.
- Support the **Project Manager** by identifying testing dependencies, quality gates, and schedule risks.

---

## Release/DevOps Leads

### Role Summary
Release/DevOps Leads own the delivery and operational readiness of software. They coordinate deployment practices, environments, automation, observability, and rollback planning.

### Responsibilities
- Plan release processes and deployment windows
- Maintain build, environment, and deployment automation
- Define monitoring, alerting, rollback, and recovery expectations
- Coordinate operational readiness and runbooks
- Identify delivery risks and dependencies

### Goals
- Deliver changes safely and repeatably
- Reduce recovery time and deployment risk
- Improve deployment frequency and operational visibility

### Typical Communication
- Release plans and operational-readiness checklists
- Deployment runbooks and incident records
- Environment status and delivery pipeline reports

### Interactions with Existing Roles
- Coordinate with **Developers** on build readiness, configuration, and service observability.
- Partner with the **Project Manager** on release windows, milestones, and cross-team dependencies.
- Work with the **Product Manager** to plan rollout sequencing and communicate user impact.

---

## Security/Compliance Leads

### Role Summary
Security/Compliance Leads identify security and regulatory obligations, assess associated risks, and verify that required controls are implemented without preventing responsible delivery.

### Responsibilities
- Define applicable security and compliance requirements
- Review designs, dependencies, threats, and exceptions
- Coordinate required assessments and approvals
- Track remediation and control evidence
- Communicate residual risk and release constraints

### Goals
- Protect users, systems, and organizational obligations
- Identify high-impact risks early
- Make security and compliance decisions auditable

### Typical Communication
- Threat and compliance reviews
- Risk registers and exception requests
- Control evidence and remediation reports

### Interactions with Existing Roles
- Work with **Developers** on secure design, implementation, and remediation.
- Support the **Project Manager** by tracking governance milestones, owners, and deadlines.
- Help the **Product Manager** understand risk trade-offs and release requirements.

---

## Data/Analytics Leads

### Role Summary
Data/Analytics Leads define how the team measures outcomes and makes data-informed decisions. They connect product hypotheses and success metrics to instrumentation, dashboards, and analysis.

### Responsibilities
- Define success metrics and measurement plans
- Specify data collection and experimentation requirements
- Build or review dashboards and outcome reports
- Analyze adoption, behavior, and experiment results
- Identify data-quality and instrumentation risks

### Goals
- Enable accurate measurement of customer and business outcomes
- Reduce uncertainty in product decisions
- Detect implementation or adoption issues quickly

### Typical Communication
- Measurement plans and dashboard reviews
- Experiment design and results summaries
- Data-quality and instrumentation reports

### Interactions with Existing Roles
- Partner with the **Product Manager** on hypotheses, success metrics, and prioritization.
- Work with **Developers** to implement tracking and observability requirements.
- Coordinate with the **Project Manager** on analytics dependencies, reporting cadence, and decision dates.

---

## When to Use Cross-Functional Personas

The personas above are optional where the project context does not require a dedicated role. Teams should engage a persona when it owns a material decision or specialist risk, and should document the accountable individual for that role in the project charter or plan. Existing core roles remain accountable for delivery coordination:

- The **Project Manager** facilitates planning and cross-role coordination.
- The **Product Manager** owns problem, outcome, and prioritization decisions.
- **Developers** own implementation and technical quality within agreed requirements.
- Specialist personas provide focused expertise and should have explicit inputs, outputs, and decision boundaries.

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

