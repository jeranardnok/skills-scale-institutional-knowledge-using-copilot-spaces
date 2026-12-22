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

## Engineering / Technical Lead

### Role Summary
The Engineering or Technical Lead sets technical direction and guides the team toward a secure, maintainable, and achievable solution.

### Responsibilities
- Lead architecture and technical design decisions
- Provide estimates and identify engineering dependencies
- Coordinate code and design reviews
- Identify technical risks and recommend mitigations
- Establish implementation guidance and engineering standards

### Goals
- Create a clear and feasible technical approach
- Improve system reliability, maintainability, and delivery velocity
- Resolve technical blockers and ambiguous trade-offs

### Interactions with Existing Roles
- With **Developers**, the Technical Lead provides direction, reviews designs and code, and supports implementation and troubleshooting.
- With **Product Managers**, the Technical Lead explains feasibility, delivery options, and technical trade-offs, and helps shape realistic scope.
- With **Project Managers**, the Technical Lead identifies technical dependencies and risks, contributes to estimates and schedules, and raises escalation needs early.

### Typical Communication
- Technical design reviews and architecture decisions
- Estimation and planning discussions
- Engineering risk and dependency updates

---

## UX / Design Lead

### Role Summary
The UX or Design Lead owns the user experience, interaction design, visual quality, and usability decisions for the product.

### Responsibilities
- Research user needs and usability risks
- Create and review flows, prototypes, and design specifications
- Define interaction and accessibility standards
- Validate designs with users and relevant stakeholders

### Goals
- Improve usability and accessibility
- Ensure the solution addresses the validated user problem
- Create consistent, implementation-ready designs

### Interactions with Existing Roles
- With **Product Managers**, the Design Lead collaborates on problem framing, prioritizes user needs, and contributes to acceptance criteria.
- With **Developers**, the Design Lead provides design specifications, resolves implementation questions, and reviews delivered behavior.
- With **Project Managers**, the Design Lead identifies design dependencies and milestones and communicates changes that affect scope or schedule.

### Typical Communication
- Design critiques and user research reviews
- Story and acceptance-criteria workshops
- Handoff notes and implementation reviews

---

## QA / Test Lead

### Role Summary
The QA or Test Lead owns the test strategy and quality evidence used to determine whether work is ready for release.

### Responsibilities
- Define test scope, strategy, and automation priorities
- Establish quality gates and release readiness checks
- Coordinate functional, exploratory, regression, and accessibility testing
- Track defects and verify fixes
- Report quality risks and test coverage

### Goals
- Prevent defects and reduce escaped failures
- Make release readiness and residual risk explicit
- Improve confidence in acceptance and regression decisions

### Interactions with Existing Roles
- With **Developers**, the Test Lead participates in defect prevention, test planning, and timely verification of fixes.
- With **Product Managers**, the Test Lead aligns test scenarios with acceptance criteria and communicates product and quality risks.
- With **Project Managers**, the Test Lead reports quality status, dependencies, and exit criteria that affect delivery plans.

### Typical Communication
- Test planning and quality reviews
- Defect triage and risk updates
- Release readiness reports

---

## Release / Deployment Lead

### Role Summary
The Release or Deployment Lead coordinates the operational and communication work required to deploy a solution safely.

### Responsibilities
- Plan release sequencing and environment readiness
- Coordinate deployment steps and rollback readiness
- Verify release prerequisites and operational runbooks
- Communicate release status and coordinate stakeholder support
- Record release outcomes and follow-up actions

### Goals
- Deliver releases predictably and safely
- Reduce deployment failures and recovery time
- Keep stakeholders informed of timing and operational impact

### Interactions with Existing Roles
- With **Developers**, the Deployment Lead confirms build and environment readiness and coordinates technical execution and rollback actions.
- With **QA / Test Leads**, the Deployment Lead verifies test and quality exit criteria before release.
- With **Project Managers**, the Deployment Lead aligns release timing, dependencies, risks, and stakeholder communications with the delivery plan.
- With **Product Managers**, the Deployment Lead confirms rollout and stakeholder messaging so product decisions are reflected in the release approach.

### Typical Communication
- Release plans and go/no-go reviews
- Deployment checklists and runbooks
- Status updates and rollback communications

---

## Security / Compliance Lead

### Role Summary
The Security or Compliance Lead defines and validates the controls needed to protect users, data, and organizational obligations.

### Responsibilities
- Identify applicable security and compliance requirements
- Review threat models, designs, and data flows
- Coordinate security testing and remediation
- Track exceptions, approvals, and evidence
- Advise teams on secure implementation choices

### Goals
- Reduce security and compliance risk
- Make control obligations and evidence requirements clear
- Enable timely remediation of identified risks

### Interactions with Existing Roles
- With **Engineering / Technical Leads**, the Security Lead participates in secure architecture and technical risk decisions.
- With **Developers**, the Security Lead explains required controls and reviews remediation for security findings.
- With **QA / Test Leads**, the Security Lead aligns security validation with test plans and release evidence.
- With **Project Managers**, the Security Lead identifies approval dependencies, remediation work, and schedule impacts.

### Typical Communication
- Threat modeling and security reviews
- Compliance and evidence checklists
- Risk acceptance and remediation tracking

---

## Data / Analytics Lead

### Role Summary
The Data or Analytics Lead ensures that product decisions and outcomes are supported by reliable measurement and reporting.

### Responsibilities
- Define success metrics and measurement plans
- Specify instrumentation and data quality requirements
- Analyze adoption, usage, and outcome data
- Report insights and measurement limitations
- Coordinate experiment and evaluation readiness

### Goals
- Provide trustworthy evidence of outcomes
- Ensure decisions use consistent metrics
- Identify gaps in instrumentation and data quality early

### Interactions with Existing Roles
- With **Product Managers**, the Analytics Lead defines success measures, evaluates outcomes, and advises on prioritization trade-offs.
- With **Developers**, the Analytics Lead specifies event and data requirements and verifies implementation quality.
- With **Project Managers**, the Analytics Lead identifies measurement dependencies and reporting milestones and escalates data readiness risks.
- With **QA / Test Leads**, the Analytics Lead aligns validation of telemetry and measurement behavior with test coverage.

### Typical Communication
- Metrics and instrumentation plans
- Experiment and analysis reviews
- Outcome reports and dashboards

---

## Customer / Support Representative

### Role Summary
The Customer or Support Representative brings customer context into planning and communicates operational readiness and known issues across teams.

### Responsibilities
- Surface customer needs, feedback, and recurring problems
- Help assess customer and support impact of proposed changes
- Review readiness materials and escalation guidance
- Coordinate support coverage and customer communications
- Track post-release issues and feedback

### Goals
- Reduce negative customer impact
- Improve alignment between customer needs and delivery priorities
- Ensure operational teams can support and communicate about releases

### Interactions with Existing Roles
- With **Product Managers**, the Support Representative contributes customer evidence and feedback to problem framing and prioritization.
- With **Developers** and **QA / Test Leads**, the Support Representative provides reproduction context and validates whether known issues and support scenarios are addressed.
- With **Project Managers**, the Support Representative identifies rollout impact, staffing dependencies, communication needs, and escalations.
- With **Release / Deployment Leads**, the Support Representative participates in readiness reviews and coordinates customer-facing support for the release.

### Typical Communication
- Customer and support feedback summaries
- Readiness and escalation reviews
- Release impact and post-release issue updates

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.
