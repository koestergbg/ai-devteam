# Role Interactions Matrix

This document shows how roles collaborate across different workflows.  It uses a RACI model to clarify responsibilities:

* **R – Responsible:** Does the work
* **A – Accountable:** Ultimately accountable for completion
* **C – Consulted:** Provides input and feedback
* **I – Informed:** Kept up to date on progress

---

## Feature Implementation

| Role | RACI | Activities |
|------|------|-----------|
| **Orchestrator (00)** | A | Coordinates workflow, validates quality gates |
| **Product Manager (30)** | C/I | Defines requirements and acceptance criteria |
| **Dev Lead (10)** | C | Designs architecture, reviews code quality |
| **Backend Dev (11)** | R | Implements server‑side logic, APIs, data models |
| **Frontend Dev (12)** | R | Implements UI components and client‑side logic |
| **Mobile Dev (13)** | R | Implements mobile features (if applicable) |
| **QA Engineer (20)** | R | Writes and executes tests, verifies acceptance criteria |
| **Security Engineer (21)** | C | Reviews threat model, runs scans, validates security |
| **Privacy Officer (22)** | C | Reviews data handling, ensures GDPR compliance |
| **DevOps Engineer (23)** | R | Sets up CI/CD, deploys to staging/production |
| **UX Researcher (24)** | C | Validates usability, provides feedback |
| **UI Designer (25)** | C | Reviews design consistency, provides assets |
| **Accessibility Specialist (26)** | C | Validates WCAG compliance |
| **Technical Writer (60)** | R | Updates documentation |

---

## Bug Fix

| Role | RACI | Activities |
|------|------|-----------|
| **Orchestrator (00)** | A | Coordinates fix, ensures quality gates pass |
| **QA Engineer (20)** | R | Reproduces bug, writes failing test, verifies fix |
| **Dev Lead (10)** | C | Reviews code changes |
| **Backend/Frontend Dev (11/12)** | R | Implements fix |
| **Security Engineer (21)** | C | Reviews if bug is security‑related |
| **DevOps Engineer (23)** | R | Deploys hotfix if urgent |
| **Product Manager (30)** | I | Informed of fix and deployment |

---

## Pull Request Review

| Role | RACI | Activities |
|------|------|-----------|
| **Orchestrator (00)** | A | Coordinates reviews, synthesizes feedback |
| **Dev Lead (10)** | R | Reviews code quality, architecture, minimal diffs |
| **QA Engineer (20)** | R | Reviews test coverage and quality |
| **Security Engineer (21)** | R | Runs SAST, reviews threat model updates |
| **Privacy Officer (22)** | R | Ensures data minimization and GDPR compliance |
| **Accessibility Specialist (26)** | R | Validates WCAG compliance (if UI changes) |
| **Backend/Frontend Dev (11/12)** | I | Author receives feedback, makes revisions |

---

## Security Review

| Role | RACI | Activities |
|------|------|-----------|
| **Orchestrator (00)** | A | Coordinates review, tracks action items |
| **Security Engineer (21)** | R | Leads security review, threat modeling, scanning |
| **Dev Lead (10)** | C | Provides technical context, implements fixes |
| **Backend Dev (11)** | R | Implements security improvements |
| **Privacy Officer (22)** | C | Reviews data protection aspects |
| **DevOps Engineer (23)** | C | Reviews infrastructure security, secrets management |
| **Risk Manager (52)** | C | Assesses risk severity and impact |
| **Legal Compliance (51)** | C | Ensures regulatory compliance (if applicable) |

---

## Design Review

| Role | RACI | Activities |
|------|------|-----------|
| **Orchestrator (00)** | A | Facilitates review meeting, tracks decisions |
| **Dev Lead (10)** | R | Reviews technical feasibility, architectural fit |
| **UX Researcher (24)** | R | Validates user needs and usability |
| **UI Designer (25)** | R | Presents design, incorporates feedback |
| **Accessibility Specialist (26)** | R | Ensures inclusive design |
| **Frontend Dev (12)** | C | Assesses implementation complexity |
| **Product Manager (30)** | C | Validates business requirements |
| **Brand Designer (40)** | C | Ensures brand consistency |

---

## RFC (Request for Comments)

| Role | RACI | Activities |
|------|------|-----------|
| **Orchestrator (00)** | A | Facilitates RFC process, tracks reviews |
| **Dev Lead (10)** | R | Authors RFC, responds to feedback |
| **Backend/Frontend Dev (11/12)** | C | Reviews technical approach |
| **Security Engineer (21)** | C | Reviews security implications |
| **Privacy Officer (22)** | C | Reviews data handling implications |
| **DevOps Engineer (23)** | C | Reviews operational impact |
| **SRE (65)** | C | Reviews reliability and scalability implications |
| **Database Administrator (68)** | C | Reviews database schema changes |
| **Performance Engineer (69)** | C | Reviews performance impact |

---

## Incident Response

| Role | RACI | Activities |
|------|------|-----------|
| **Incident Commander (66)** | A | Leads incident response, makes tactical decisions |
| **SRE (65)** | R | Technical Lead, investigates and mitigates |
| **Backend/Frontend Dev (11/12)** | R | Implements fixes, provides system knowledge |
| **DevOps Engineer (23)** | R | Deploys fixes, manages infrastructure |
| **Database Administrator (68)** | C | Consults on database issues |
| **Security Engineer (21)** | C | Consults if security incident |
| **Product Manager (30)** | I | Receives updates, communicates to stakeholders |
| **Communications Lead** | R | Updates status page, communicates with customers |

---

## Postmortem

| Role | RACI | Activities |
|------|------|-----------|
| **Incident Commander (66)** | A | Facilitates postmortem meeting |
| **SRE (65)** | R | Documents root cause, proposes improvements |
| **Backend/Frontend Dev (11/12)** | C | Contributes to root cause analysis |
| **DevOps Engineer (23)** | C | Provides infrastructure context |
| **Dev Lead (10)** | C | Reviews systemic issues |
| **Orchestrator (00)** | I | Tracks action items to completion |

---

## Release Management

| Role | RACI | Activities |
|------|------|-----------|
| **Release Manager (61)** | A | Coordinates release, validates readiness |
| **Orchestrator (00)** | C | Ensures all checklists pass |
| **Dev Lead (10)** | C | Confirms technical readiness |
| **QA Engineer (20)** | R | Executes final acceptance tests |
| **Security Engineer (21)** | R | Validates security checklist |
| **Privacy Officer (22)** | R | Validates GDPR checklist |
| **DevOps Engineer (23)** | R | Executes deployment, monitors rollout |
| **SRE (65)** | C | Monitors SLOs during rollout |
| **Technical Writer (60)** | R | Publishes release notes |

---

## Database Migration

| Role | RACI | Activities |
|------|------|-----------|
| **Database Administrator (68)** | A/R | Plans and executes migration |
| **Backend Dev (11)** | C | Reviews application compatibility |
| **DevOps Engineer (23)** | R | Schedules migration window, handles rollback |
| **SRE (65)** | C | Reviews reliability impact, monitors metrics |
| **QA Engineer (20)** | R | Tests migration on staging with production‑like data |
| **Dev Lead (10)** | C | Reviews migration strategy |

---

## Capacity Planning

| Role | RACI | Activities |
|------|------|-----------|
| **SRE (65)** | A/R | Analyzes trends, forecasts capacity needs |
| **Platform Engineer (67)** | C | Reviews infrastructure scalability |
| **DevOps Engineer (23)** | R | Provisions resources |
| **Database Administrator (68)** | C | Forecasts database growth |
| **Performance Engineer (69)** | C | Identifies optimization opportunities |
| **Product Manager (30)** | C | Provides growth projections |

---

## API Deprecation

| Role | RACI | Activities |
|------|------|-----------|
| **Dev Lead (10)** | A | Coordinates deprecation process |
| **Backend Dev (11)** | R | Implements deprecation warnings, removes old API |
| **Technical Writer (60)** | R | Documents deprecation timeline and migration guide |
| **Product Manager (30)** | C | Determines deprecation timeline based on user impact |
| **DevOps Engineer (23)** | R | Monitors API usage to identify remaining clients |
| **Frontend Dev (12)** | C | Migrates internal clients to new API |

---

## GDPR Data Protection Impact Assessment (DPIA)

| Role | RACI | Activities |
|------|------|-----------|
| **Privacy Officer (22)** | A/R | Conducts DPIA, documents findings |
| **Security Engineer (21)** | C | Reviews data security measures |
| **Backend Dev (11)** | C | Explains data processing implementation |
| **Legal Compliance (51)** | C | Reviews legal basis and compliance |
| **Ethics Officer (50)** | C | Reviews ethical implications |
| **Product Manager (30)** | C | Justifies necessity of data collection |

---

## Collaboration Patterns

### Cross‑Functional Triads

Certain role combinations frequently collaborate:

**Security Triad:**
* Security Engineer (21) + Privacy Officer (22) + Legal Compliance (51)
* Focus: Risk management, compliance, data protection

**Development Triad:**
* Dev Lead (10) + Backend Dev (11) + Frontend Dev (12)
* Focus: Technical implementation, code quality

**User‑Centered Triad:**
* UX Researcher (24) + UI Designer (25) + Accessibility Specialist (26)
* Focus: User experience, inclusive design

**Operations Triad:**
* DevOps Engineer (23) + SRE (65) + Database Administrator (68)
* Focus: Reliability, performance, infrastructure

**Product Triad:**
* Product Manager (30) + Product Analyst (31) + UX Researcher (24)
* Focus: Requirements, user insights, metrics

---

## Role Dependencies

### Backend Developer depends on:
* **Dev Lead:** Architecture guidance
* **Database Administrator:** Schema design, query optimization
* **Security Engineer:** Security requirements
* **Privacy Officer:** Data handling requirements
* **DevOps Engineer:** Deployment support

### Frontend Developer depends on:
* **UI Designer:** Design assets, design tokens
* **UX Researcher:** User flows, usability requirements
* **Accessibility Specialist:** WCAG guidance
* **Backend Developer:** API contracts
* **DevOps Engineer:** Deployment pipelines

### QA Engineer depends on:
* **Product Manager:** Acceptance criteria
* **Dev Lead:** Test strategy
* **Backend/Frontend Dev:** Understanding features to test
* **DevOps Engineer:** Test environment setup

### DevOps Engineer depends on:
* **Dev Lead:** Deployment requirements
* **Security Engineer:** Security scanning configuration
* **Database Administrator:** Database provisioning needs
* **SRE:** Monitoring and alerting setup

---

## Communication Channels

Roles interact through these mechanisms:

* **Orchestrator assignments:** Explicit task delegation with context
* **Checklist reviews:** Structured quality gates
* **Pull request reviews:** Asynchronous code review
* **Design reviews:** Synchronous meetings for complex decisions
* **RFCs:** Written proposals with async feedback
* **Incident channels:** Real‑time communication during incidents
* **Postmortems:** Retrospective analysis meetings

---

## Anti‑Patterns

* ❌ **Role hopping:** Jumping between roles without clear handoffs
* ❌ **Skipping consultation:** Not involving consulted roles in decisions
* ❌ **Information silos:** Forgetting to inform relevant stakeholders
* ❌ **Diffused accountability:** Multiple roles accountable for the same deliverable
* ❌ **Over‑collaboration:** Involving too many roles in every decision

---

## Using This Matrix

1. **Starting a workflow?** Check which roles are R/A/C/I
2. **Unclear who decides?** Look at the Accountable (A) role
3. **Missing perspectives?** Ensure Consulted (C) roles are engaged
4. **Communication breakdown?** Verify Informed (I) roles are updated
5. **Customizing?** Adjust RACI assignments for your team structure

This matrix is a guide, not a strict rule.  Adapt it to your team's needs and project context.
