# OctoAcme Project Management Processes

## Overview

OctoAcme's project management framework is designed to deliver customer value through iterative, data-driven execution with clear ownership and psychological safety. This documentation centralizes our project management knowledge to support onboarding, ensure consistency, and reduce single-person dependency risk.

## Core Project Management Principles

OctoAcme operates on five foundational principles:

1. **Customer-First**: Prioritize customer value and usability in all decisions
2. **Iterative Delivery**: Deliver small, testable increments to enable rapid feedback
3. **Clear Ownership**: Each project has a named Project Manager (PM) and Product Lead
4. **Data-Informed Decisions**: Measure impact and iterate based on evidence
5. **Psychological Safety**: Encourage feedback, learning, and constructive challenges

## Project Lifecycle Overview

OctoAcme projects follow a structured five-phase lifecycle:

### 1. **Initiation** 
Validate business need, align stakeholders, and authorize work through a lightweight Project One-pager that defines problem statement, objectives, success metrics, and initial timeline.

### 2. **Planning**
Define scope, identify resources, establish milestones, and document dependencies. Planning phase outputs include detailed roadmaps, release plans, and resource allocation.

### 3. **Execution**
Build, test, review, and iterate through structured team rhythms. Daily standups, weekly delivery syncs, and milestone demos ensure progress visibility and blocker escalation.

### 4. **Release**
Deploy to production following pre-release requirements including acceptance criteria validation, CI/CD passing, security scans, and documented rollback plans.

### 5. **Close & Retrospective**
Capture learnings, convert insights into actionable improvements, and track follow-up action items to continuously improve our processes.

## Key Roles & Personas

### Project Manager (PM)
Coordinates delivery activities, manages schedules and risks, facilitates meetings, ensures consistent documentation, and maintains stakeholder alignment through escalation paths.

### Product Manager (PdM)
Defines product vision, prioritizes backlog, collaborates on trade-offs, and validates solutions through user research and metrics to maximize customer impact.

### Developers
Implement features and fixes, write tests and documentation, participate in code reviews, estimate work, and identify technical risks and mitigations.

### QA/Testing
Validate quality, verify acceptance criteria compliance, execute smoke tests, and ensure security scanning is complete before release.

## Communication Strategy

OctoAcme maintains a structured communication cadence to ensure alignment and transparency:

- **Weekly PM + Product Manager Sync**: Strategic alignment and roadmap updates
- **Twice-Weekly Team Standups**: Progress updates, blocker identification, and dependency coordination
- **Monthly Stakeholder Updates**: High-level status and business impact metrics
- **Ad-Hoc Escalations**: Immediate communication for urgent issues and decisions

### Risk & Issue Communication
- Maintain updated Risk Register with impact, likelihood, mitigation plans, and status
- Provide weekly status updates using consistent templates (Progress, Next Steps, Risks & Blockers, Decisions Needed)
- Follow three-level escalation path: Team-level triage → PM escalation → Sponsor escalation

## Quality Assurance Practices

OctoAcme enforces quality standards throughout execution:

- **Code Quality**: Unit tests for new logic, integration tests where applicable, security scanning in CI/CD
- **Feature Acceptance**: End-to-end smoke tests for critical flows, manual QA for acceptance when needed
- **Review Process**: Small PRs (≤400 lines), issue links in descriptions, automated testing before review, minimum one approval before merge
- **Release Verification**: Staging deployment with smoke tests, production deployment, post-deploy verifications
- **Continuous Metrics**: Track velocity, burndown, success metrics from Project One-pager, and key signals via dashboards

## Key Artifacts

All projects maintain the following core artifacts:

- **Project One-pager / Charter**: Problem statement, objectives, success metrics, stakeholders, timeline, risks
- **Roadmap & Release Plan**: Feature prioritization and release scheduling
- **Sprint/Iteration Backlog**: Work breakdown and task management via GitHub Projects
- **Acceptance Criteria & Definition of Done**: Clear completion criteria for all features
- **Risk Register**: Active risk tracking with mitigation plans
- **Retrospective Notes**: Learnings and action items for continuous improvement

## Process Documentation

For detailed guidance on each phase and process, refer to the following documents:

- [Project Initiation Guide](./octoacme-project-initiation.md)
- [Project Planning Guide](./octoacme-project-planning.md)
- [Execution & Tracking Guide](./octoacme-execution-and-tracking.md)
- [Risk Management & Communication](./octoacme-risks-and-communication.md)
- [Release & Deployment Guide](./octoacme-release-and-deployment.md)
- [Retrospective & Continuous Improvement](./octoacme-retrospective-and-continuous-improvement.md)
- [Roles & Personas](./octoacme-roles-and-personas.md)

## How to Use These Documents

1. **For Project Setup**: Start with the [Project Initiation Guide](./octoacme-project-initiation.md) to establish your project charter
2. **For Team Onboarding**: Reference the [Roles & Personas](./octoacme-roles-and-personas.md) to understand team structure and responsibilities
3. **For Day-to-Day Execution**: Use [Execution & Tracking Guide](./octoacme-execution-and-tracking.md) for team rhythm and workflow specifics
4. **For Risk & Communication**: Refer to [Risk Management & Communication](./octoacme-risks-and-communication.md) for escalation and status updates
5. **For Releasing**: Follow the [Release & Deployment Guide](./octoacme-release-and-deployment.md) to standardize production deployments
6. **For Learning**: Use [Retrospective & Continuous Improvement](./octoacme-retrospective-and-continuous-improvement.md) to capture and implement improvements

Keep project-specific documentation updated in the project repository's `docs/` or `.copilot/` directories to enable Copilot Spaces to provide context-specific guidance.

## Purpose of This Knowledge Hub

This centralized documentation serves to:

- **Standardize processes** across all OctoAcme projects
- **Accelerate onboarding** by providing clear, discoverable guidance
- **Reduce dependency risk** by documenting tribal knowledge
- **Enable consistency** in project execution across teams
- **Support continuous improvement** through version-controlled, collaborative documentation
- **Empower teams** with equal access to decision-making frameworks and workflows

For questions or suggested improvements to these processes, please open an issue or discussion in this repository.
