# OctoAcme Project Management Documentation

This README provides a one-page index and overview of OctoAcme's project management processes and links to the full documentation in the `docs/` folder.

## OctoAcme Project Management Overview

OctoAcme employs a structured, phase-gated approach to project management that emphasizes customer value, iterative delivery, and clear ownership. The methodology is built on five core principles: customer-first prioritization, iterative delivery of testable increments, clear role ownership, data-informed decision-making, and psychological safety.

### Project Lifecycle

OctoAcme projects follow a five-stage lifecycle:

1. **Initiation** — Validate the business need and create stakeholder alignment through a lightweight one-pager defining the problem, objective, success metrics, and initial timeline. A decision gate ensures that only approved initiatives proceed to planning.

2. **Planning** — Transform the approved initiative into an actionable plan by breaking work into shippable increments, estimating scope, defining acceptance criteria and a Definition of Done, identifying dependencies and risks, and creating a release plan with key milestones.

3. **Execution & Tracking** — Manage day-to-day delivery through daily standups (15 min), weekly delivery syncs, and a project board with defined workflow columns. Small pull requests (≤ 400 lines), automated CI/CD, and regular demos ensure progress visibility and quality.

4. **Release & Deployment** — Follow a pre-release checklist including acceptance criteria verification, passing CI and security scans, smoke testing on staging, and a documented rollback plan. Post-deployment verifications and stakeholder communication complete the release cycle.

5. **Close & Retrospective** — Conduct a structured retrospective to capture learnings, identify 2–3 high-impact action items, and feed improvements back into organizational processes.

### Core Roles & Responsibilities

- **Project Manager** — Coordinates delivery, manages schedules, escalates risks and blockers, and ensures stakeholder communication and transparency.
- **Product Manager** — Defines outcomes, prioritizes the backlog, validates solutions through user research and metrics, and measures success.
- **Developers** — Implement features, write tests, participate in design reviews, and help identify technical risks and mitigation strategies.
- **QA/Testing** — Validate quality and acceptance criteria through unit tests, integration tests, and end-to-end smoke tests.

### Communication Cadence

- **Daily** — 15-minute team standups focused on progress, blockers, and dependencies
- **Weekly** — PM + Product Manager alignment; delivery team standups (twice-weekly or as agreed)
- **Monthly** — Stakeholder updates and roadmap briefings
- **Ad-hoc** — Escalations and incident communications

### Quality & Risk Management

Quality is embedded throughout OctoAcme's process:

- **Testing** — Unit tests for new logic, integration tests where applicable, end-to-end smoke tests before release, security scanning in CI
- **Code Review** — Small PRs with acceptance criteria and issue links; at least one approval required before merging
- **Risk Management** — Maintain a Risk Register (ID, Description, Impact, Likelihood, Owner, Mitigation, Status); assess risks during planning and monitor weekly
- **Incident Response** — Follow a blameless retrospective approach; document root cause and action items

### Continuous Improvement

OctoAcme embeds learning into its culture:

- Retrospectives after each sprint, release, or milestone (45–75 min)
- Action items tracked with clear owners and due dates
- Impact measurement and celebration of improvements
- Process updates fed back into living documentation

---

## Documentation Index

### Process Guides

| Document | Purpose |
|----------|---------|
| [Project Management Overview](octoacme-project-management-overview.md) | High-level introduction to OctoAcme's approach, roles, principles, and lifecycle |
| [Project Initiation Guide](octoacme-project-initiation.md) | Steps to validate and authorize work, align stakeholders, and create a lightweight plan |
| [Project Planning](octoacme-project-planning.md) | Turn an approved initiative into an actionable plan and backlog for delivery |
| [Execution & Tracking](octoacme-execution-and-tracking.md) | Manage day-to-day execution, track progress, and escalate blockers |
| [Risk Management & Communication](octoacme-risks-and-communication.md) | Identify, manage, and communicate risks; maintain stakeholder alignment |
| [Release & Deployment Guide](octoacme-release-and-deployment.md) | Standardize releases to production with pre-release checklists and rollback plans |
| [Retrospective & Continuous Improvement](octoacme-retrospective-and-continuous-improvement.md) | Capture learnings and convert them into actionable improvements |
| [Roles & Personas](octoacme-roles-and-personas.md) | Define typical roles, responsibilities, goals, and communication patterns |

---

## How to Contribute

If you'd like to add or update a process document:

1. Open an issue using the **"Add Content to Project Management Process Docs"** template (found in `.github/ISSUE_TEMPLATE/`)
2. Include:
   - Which process document you're updating (or if it's a new one)
   - Summary of the new content
   - Rationale for the update
   - Proposed content (optional)
3. Proposed updates will be reviewed for alignment with existing processes and stakeholder feedback

---

## Quick Links

- **Repo** — [skills-scale-institutional-knowledge-using-copilot-spaces](https://github.com/armabate/skills-scale-institutional-knowledge-using-copilot-spaces)
- **Issue Template** — [Add Content to Project Management Process Docs](.github/ISSUE_TEMPLATE/add-update-content-to-process-docs.yml)
- **Roles & Personas** — [Understand OctoAcme team roles](octoacme-roles-and-personas.md)
