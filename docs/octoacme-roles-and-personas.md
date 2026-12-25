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

## QA / Testing

### Role Summary
QA / Testing validates that implemented features meet acceptance criteria, quality standards, and release expectations.

### Responsibilities
- Develop test strategies and automate or execute unit, integration, and end-to-end checks
- Review acceptance criteria for testability and identify quality risks
- Perform manual or exploratory testing when required
- Report defects, track remediation, and verify fixes before release

### Goals
- Prevent defects from reaching customers
- Provide fast, reliable feedback on feature readiness
- Maintain observable quality across automated and manual testing

### Typical Communication
- Test planning and defect triage with Developers
- Acceptance reviews with Product Managers and Business Analysts
- Release-readiness reviews with Project Managers and Release Managers

### Interactions with Existing Roles
- Works with Developers to clarify testable requirements and validate fixes.
- Partners with Product Managers and Business Analysts to confirm acceptance criteria and customer impact.
- Provides quality evidence to Project Managers and Release Managers and coordinates security validation with Security Leads.

---

## Release Managers

### Role Summary
Release Managers own release readiness and coordinate deployment activities across delivery and operations teams.

### Responsibilities
- Maintain the release checklist and confirm that acceptance criteria, tests, security scans, and approvals are complete
- Schedule deployment activities and coordinate with Developers and QA/Testing
- Confirm rollback procedures, release notes, monitoring, and stakeholder communications
- Facilitate go/no-go decisions and track post-release verification

### Goals
- Deploy changes safely and predictably
- Reduce release risk and recovery time
- Ensure delivery teams and operational stakeholders share clear release status

### Typical Communication
- Release planning and go/no-go reviews with Project Managers and Developers
- Deployment coordination with QA/Testing and Support/Customer Operations
- Release announcements and rollback updates to stakeholders

### Interactions with Existing Roles
- Receives approved scope and milestone expectations from Project Managers and Product Managers.
- Coordinates implementation and technical readiness with Developers and validates quality with QA/Testing.
- Partners with Support/Customer Operations to prepare customer-facing communications and operational runbooks.

---

## Support / Customer Operations

### Role Summary
Support / Customer Operations represents customer and operational needs throughout planning, release, and ongoing improvement.

### Responsibilities
- Surface customer impact, recurring issues, support demand, and operational readiness concerns
- Review knowledge-base articles, escalation routes, and support staffing before release
- Validate that support teams can triage and resolve customer questions
- Share post-release feedback and outcomes with Product Managers and delivery teams

### Goals
- Protect customer experience during changes
- Reduce time to route and resolve issues
- Ensure customer evidence informs product and process improvements

### Typical Communication
- Support-readiness reviews with Project Managers and Release Managers
- Customer impact and feedback discussions with Product Managers
- Issue and escalation updates with Developers and stakeholders

### Interactions with Existing Roles
- Provides customer context to Product Managers for prioritization and success metrics.
- Works with Project Managers to identify operational dependencies and readiness risks.
- Coordinates with Release Managers on release communications and with Developers on known issues and fixes.

---

## Business Analysts

### Role Summary
Business Analysts translate stakeholder and business needs into clear, testable requirements that delivery teams can implement.

### Responsibilities
- Facilitate stakeholder discovery and document business rules, processes, and dependencies
- Break down requirements into actionable backlog items with acceptance criteria
- Resolve ambiguity and trace decisions back to project goals
- Validate that implemented solutions meet documented requirements

### Goals
- Reduce requirements ambiguity and rework
- Improve traceability from business need to delivered outcome
- Keep stakeholder expectations aligned with the backlog

### Typical Communication
- Discovery sessions and requirements reviews with stakeholders
- Backlog refinement with Product Managers and Developers
- Clarifications and acceptance reviews with QA/Testing

### Interactions with Existing Roles
- Works with Product Managers to refine problem statements and convert priorities into requirements.
- Partners with Developers to clarify scope and dependencies and with QA/Testing to align acceptance criteria.
- Escalates unresolved decisions or cross-team dependencies to Project Managers and sponsors.

---

## Change / Enablement Leads

### Role Summary
Change / Enablement Leads prepare people and organizations to adopt delivered changes successfully.

### Responsibilities
- Assess stakeholder impact and adoption readiness
- Plan training, documentation, communication, and enablement activities
- Coordinate pilots or phased rollouts when organizational change is needed
- Measure adoption and share feedback for follow-up improvements

### Goals
- Increase adoption and reduce disruption
- Ensure users have clear, timely guidance
- Connect delivery outcomes to organizational readiness

### Typical Communication
- Readiness planning with Product Managers and Project Managers
- Training and rollout coordination with Support / Customer Operations
- Stakeholder updates and adoption reporting

### Interactions with Existing Roles
- Turns Product Manager outcomes and Developer capabilities into enablement materials.
- Coordinates timelines and risks with Project Managers and release activities with Release Managers.
- Works with Support / Customer Operations to align FAQs, escalation guidance, and post-launch support.

---

## Security Leads

### Role Summary
Security Leads provide security guidance, validate controls, and help teams address security risks throughout delivery.

### Responsibilities
- Define applicable security requirements and review threat and risk assumptions
- Advise on secure design, dependencies, data handling, and access controls
- Coordinate security testing, reviews, and incident-response readiness
- Track remediation decisions and unresolved security risks

### Goals
- Reduce security risk without blocking appropriate delivery
- Ensure security requirements are testable and measurable
- Improve consistent incident detection and response

### Typical Communication
- Design and risk reviews with Developers and Project Managers
- Security test planning with QA/Testing
- Incident coordination with operations and stakeholder leadership

### Interactions with Existing Roles
- Advises Product Managers and Project Managers on security trade-offs and required scope.
- Partners with Developers on secure implementation and with QA/Testing on security validation.
- Coordinates release controls and remediation expectations with Release Managers.

---

## Data / Analytics Leads

### Role Summary
Data / Analytics Leads ensure that project goals are measurable and that teams can use reliable evidence to assess outcomes.

### Responsibilities
- Translate success metrics into instrumentation and reporting requirements
- Validate data quality, definitions, dashboards, and access
- Analyze outcomes and distinguish meaningful changes from noise
- Recommend metric or experiment improvements based on evidence

### Goals
- Improve decision quality through accurate, accessible data
- Connect delivered features to measurable product and business outcomes
- Reduce gaps between metric intent and reporting availability

### Typical Communication
- Success-metric and experiment reviews with Product Managers
- Instrumentation planning with Developers
- Reporting status and findings with Project Managers and stakeholders

### Interactions with Existing Roles
- Partners with Product Managers to define success metrics and evaluate outcomes.
- Works with Developers to implement event tracking and reporting dependencies.
- Helps Project Managers communicate evidence-based status and surfaces risks to QA/Testing when data quality affects acceptance.

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

