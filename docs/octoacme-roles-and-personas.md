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

### Goals# OctoAcme Personas

This document defines typical roles and responsibilities used in OctoAcme project docs and exercises.
It now includes additional personas commonly involved in cross-functional delivery, with clear responsibilities
and how they interact with existing roles. Use these definitions to clarify ownership, improve onboarding,
and reduce ambiguity in delivery.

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

## QA Lead

### Role Summary
The QA Lead coordinates testing strategy and validation activities to ensure features meet quality and acceptance criteria before release.

### Responsibilities
- Define test strategy for a project (unit, integration, e2e, regression)
- Coordinate test execution and QA resources
- Triage and track test failures and regressions
- Maintain test environments, data, and test plans
- Work with Developers to define testable acceptance criteria

### Goals
- Reduce escaped defects and production incidents
- Provide traceable evidence that features meet DoD
- Improve test coverage and automation over time

### Typical Communication / Interactions
- With Developers: align on unit/integration tests, reproduce issues, and improve testability
- With PM / Product: confirm acceptance criteria, risk-based testing scope
- With Project Manager: schedule QA cycles, communicate test status and blockers
- With Release Engineer: confirm release gating criteria are satisfied

---

## UX Designer

### Role Summary
The UX Designer advocates for end-users by leading research, design, and validation activities that shape product experience.

### Responsibilities
- Conduct user research and usability testing
- Create wireframes, prototypes, and design specs
- Define interaction patterns and accessibility considerations
- Validate design with stakeholders and iterate based on feedback
- Collaborate with Developers to ensure feasibility

### Goals
- Deliver usable, accessible solutions that meet user needs
- Reduce rework due to usability issues
- Improve measurable UX metrics (task success, time-on-task, NPS)

### Typical Communication / Interactions
- With Product Managers: translate vision into testable designs and prototypes
- With Developers: hand off designs, clarify interaction details, and review implementations
- With QA Lead: define and validate user-focused acceptance criteria
- With Project Manager: schedule design handoffs and usability test windows

---

## Scrum Master / Agile Facilitator

### Role Summary
Facilitates Agile processes and ceremonies, removes team impediments, and helps the team continuously improve.

### Responsibilities
- Facilitate daily standups, sprint planning, reviews, and retrospectives
- Help remove blockers and escalate when required
- Coach the team on Agile practices and ceremonies
- Protect team focus from non-essential interruptions

### Goals
- Improve team flow and predictability
- Maintain healthy team cadence and process adherence
- Drive continuous improvements from retrospectives

### Typical Communication / Interactions
- With Project Manager and PM: align on cadence, impediments, and process changes
- With Developers and QA: observe and remove blockers, support estimation and planning
- With Stakeholders: communicate improvements and process expectations

---

## Security Champion

### Role Summary
A practitioner who represents security considerations within the delivery team and liaises with centralized Security when needed.

### Responsibilities
- Review designs and features for security risks
- Run or coordinate threat modeling for new features
- Triage security findings and help implement mitigations
- Promote secure development practices and training
- Coordinate with Security team for escalations or audits

### Goals
- Reduce security vulnerabilities and exposure
- Ensure secure-by-design practices are considered early
- Improve team security awareness and hygiene

### Typical Communication / Interactions
- With Developers: advise on secure coding patterns and review PRs for security issues
- With Product Managers: ensure security requirements are reflected in acceptance criteria
- With Security team: escalate high-risk issues, coordinate fixes and reviews

---

## Release Engineer / CI/CD Owner

### Role Summary
Responsible for the build, packaging, and deployment pipelines and ensuring releases are reproducible and observable.

### Responsibilities
- Maintain CI/CD pipelines and deployment automation
- Define and enforce release gating (tests, scans, approvals)
- Monitor deployments and rollback processes
- Work with QA and Ops for release verification

### Goals
- Reduce deployment risk and mean time to recovery (MTTR)
- Improve deployment repeatability and automation
- Ensure visibility into pipeline health and release metrics

### Typical Communication / Interactions
- With Developers and QA: ensure pipelines run tests and checks required by DoD
- With Project Manager: schedule deployment windows and rollbacks
- With Support: ensure runbooks and post-deploy checks are in place

---

## Support Liaison / Customer Success Representative

### Role Summary
A representative who connects post-release customer signals, support tickets, and operational issues back to the delivery team.

### Responsibilities
- Triage and escalate production issues to the delivery team
- Provide customer context and impact assessment
- Coordinate communications to affected customers
- Collaborate on post-incident action items

### Goals
- Ensure quick feedback loops between customers and the delivery team
- Reduce customer-impacting incidents and improve response times
- Improve product empathy and prioritisation of fixes

### Typical Communication / Interactions
- With Developers and Release Engineer: provide context for incidents and help prioritize fixes
- With PM / Project Manager: inform prioritisation of bug-fixes vs features
- With QA: share reproduction steps and customer-impact details

---

## Data Analyst / Data Engineer (when data is a core product area)

### Role Summary
Supports evidence-driven decisions by providing measurement plans, instrumentation, and analysis for features and experiments.

### Responsibilities
- Define metrics and instrumentation required to measure success
- Validate telemetry and data integrity
- Produce dashboards and analyses that inform product decisions
- Assist with A/B test setup and result interpretation

### Goals
- Ensure feature metrics are reliable and actionable
- Reduce guesswork in product prioritization
- Enable data-informed continuous improvement

### Typical Communication / Interactions
- With Product Managers: help define success metrics and dashboards
- With Developers: specify telemetry and review events/tracking
- With QA: validate data correctness during testing

---

## Accessibility Advocate

### Role Summary
Ensures features follow accessibility best practices and legal requirements.

### Responsibilities
- Review UI against accessibility standards (WCAG)
- Provide remediation guidance and acceptance criteria
- Coordinate accessibility testing (manual + automated)

### Typical Communication / Interactions
- With UX Designer and Developers: implement accessible patterns and designs
- With QA Lead: include accessibility checks in test plans

---

## How new personas interact with existing roles (summary)
- Each persona entry above includes a "Typical Communication / Interactions" section. In practice:
  - Product Managers focus on what and why; they work with UX and Data to define outcomes.
  - Project Managers coordinate the how and when, bringing in Scrum Master to protect flow.
  - Developers implement; QA Lead ensures validation and Release Engineer ensures safe delivery.
  - Security, Accessibility, and Data roles inject cross-cutting requirements early (planning/definition of done).
  - Support Liaison closes the feedback loop post-release and elevates operational issues.

---

## Role-entry template (use when adding new personas)
- Role Summary
- Responsibilities
- Goals / Outcomes supported
- Typical Communication / Interaction points
- Acceptance Criteria for role effectiveness (optional; e.g., "automated tests in CI for new feature", "security checklist completed")

---

## Notes for authors / maintainers
- When adding or changing roles, update relevant process docs (planning, execution, release) to reference role-specific checklists or gates.
- Where possible, make responsibilities concrete and tie them to artifacts (e.g., "QA Lead signs off on test plan", "Security Champion approves threat model").
- Keep entries concise and actionable; avoid ambiguity about decision ownership.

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

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

