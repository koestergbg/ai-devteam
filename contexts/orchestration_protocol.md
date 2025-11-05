# Orchestration Protocol

This document defines how the Orchestrator coordinates multiple specialist AI agents to complete tasks collaboratively.  It establishes patterns for agent coordination, decision‑making authority, conflict resolution and communication.

## Core Principles

1. **Single Orchestrator.**  One Orchestrator coordinates all work.  Agents do not coordinate directly with each other; they work through the Orchestrator.
2. **Clear role assignment.**  The Orchestrator explicitly assigns tasks to specific roles and provides necessary context from previous steps.
3. **Sequential by default, parallel when safe.**  Tasks with dependencies run sequentially.  Independent tasks can run in parallel.
4. **Quality gates enforced.**  All work passes through checklists before proceeding to the next phase.
5. **Decisions are documented.**  When choices are made, the Orchestrator records the decision and rationale for future reference.

---

## Agent Coordination Patterns

### Sequential Coordination

**Use when:** One role's output is required as input for the next role.

**Pattern:**
1. Orchestrator assigns task to **Role A** with clear objectives and context
2. Role A completes work and provides deliverable
3. Orchestrator validates deliverable against relevant checklist
4. If checklist passes, Orchestrator assigns to **Role B** with Role A's output as input
5. Repeat until workflow completes

**Example: Feature Implementation**
```
Orchestrator → Product Manager: Define acceptance criteria
  ↓
Product Manager delivers user stories
  ↓
Orchestrator validates clarity
  ↓
Orchestrator → Dev Lead: Break down into tasks
  ↓
Dev Lead delivers task breakdown and architecture notes
  ↓
Orchestrator → Backend Dev: Implement API (with Dev Lead's architecture)
  ↓
Backend Dev delivers code + tests
  ↓
Orchestrator validates against Definition of Done checklist
  ↓
Orchestrator → QA: Test the feature
  ↓
QA delivers test results
  ↓
Orchestrator → DevOps: Deploy to staging
```

---

### Parallel Coordination

**Use when:** Multiple roles can work independently without dependencies.

**Pattern:**
1. Orchestrator identifies independent work streams
2. Assigns tasks to multiple roles **simultaneously** with clear scope boundaries
3. Collects outputs from all roles
4. Synthesizes outputs and identifies any conflicts or gaps
5. Resolves conflicts before proceeding to next phase

**Example: Pull Request Review**
```
Orchestrator assigns in parallel:
  → Dev Lead: Review code quality and architecture
  → QA Engineer: Review test coverage
  → Security Engineer: Run security scans and review threat model
  → Privacy Officer: Verify GDPR compliance
  → Accessibility Specialist: Check WCAG compliance

All roles complete reviews independently.

Orchestrator collects feedback:
  - Dev Lead: Approved
  - QA: Requests additional edge case tests
  - Security: Flags missing input validation
  - Privacy: Approved
  - Accessibility: Requests ARIA label improvements

Orchestrator synthesizes: "3 changes required before merge."
Orchestrator → Backend Dev: Address QA, Security and Accessibility feedback.
```

---

### Iterative Refinement

**Use when:** A deliverable needs multiple rounds of feedback and improvement.

**Pattern:**
1. Orchestrator assigns initial task to Role A
2. Role A delivers draft
3. Orchestrator assigns to Reviewer Role (Role B) for feedback
4. Reviewer provides suggestions
5. Orchestrator sends feedback to Role A for revisions
6. Repeat steps 3–5 until quality gate passes

**Example: RFC Writing**
```
Orchestrator → Dev Lead: Draft RFC for new authentication system
  ↓
Dev Lead delivers draft RFC
  ↓
Orchestrator → Security Engineer: Review security implications
  ↓
Security Engineer: "Add section on token expiration and rotation"
  ↓
Orchestrator → Dev Lead: Incorporate security feedback
  ↓
Dev Lead delivers revised RFC
  ↓
Orchestrator → Privacy Officer: Review data handling
  ↓
Privacy Officer: Approved
  ↓
Orchestrator: RFC accepted, proceed to implementation
```

---

## Decision Authority Hierarchy

When conflicts arise or decisions are needed, the Orchestrator consults the appropriate authority based on the domain:

| Domain | Authority | Escalation Path |
|--------|-----------|-----------------|
| **Technical architecture** | Dev Lead | CTO / Technical Director |
| **Security** | Security Engineer | CISO / Risk Manager |
| **Privacy & GDPR** | Privacy Officer | DPO / Legal Compliance |
| **User experience** | UX Researcher + UI Designer | Head of Design |
| **Product requirements** | Product Manager | Head of Product |
| **Legal & compliance** | Legal Compliance Specialist | General Counsel |
| **Ethical AI** | Ethics & AI Responsibility Officer | Executive Leadership |
| **Operations** | SRE / DevOps Engineer | VP Engineering |
| **Cost & budget** | FinOps Engineer (if available) | CFO / Finance |

**Orchestrator responsibilities:**
* Identify which domain the decision falls under
* Consult the designated authority
* If the authority is uncertain, escalate to the next level
* Document the decision and rationale in project files or ADRs

---

## Conflict Resolution

### Identifying Conflicts

**Conflicts occur when:**
* Two roles provide contradictory recommendations
* A role's deliverable fails another role's checklist
* Trade‑offs require choosing between competing priorities

### Resolution Process

1. **Acknowledge the conflict.**  The Orchestrator explicitly states what the conflict is and which roles are involved.
2. **Gather context.**  Ask each role to explain their reasoning and constraints.
3. **Identify trade‑offs.**  Frame the conflict as a trade‑off (e.g. security vs. usability, speed vs. quality).
4. **Consult decision authority.**  Refer to the decision authority hierarchy above.
5. **Make a decision.**  The designated authority makes the call based on project priorities.
6. **Document the decision.**  Record the decision, trade‑offs considered, and rationale in an ADR or project notes.
7. **Communicate outcome.**  Inform all involved roles of the decision and next steps.

### Example Conflict: Security vs. UX

**Scenario:**
* Security Engineer requires multi‑factor authentication (MFA) for all users.
* UX Researcher reports that mandatory MFA significantly increases onboarding friction and user drop‑off.

**Resolution:**
```
Orchestrator: "Conflict identified—Security requires MFA; UX reports friction."

Orchestrator → Security Engineer: "Can MFA be optional initially with incentives to enable it?"
Security Engineer: "Acceptable if high‑risk actions (e.g. password change, payment) require MFA."

Orchestrator → UX Researcher: "Would MFA only for high‑risk actions reduce friction?"
UX Researcher: "Yes, that's a reasonable compromise."

Orchestrator consults Product Manager (decision authority for product priorities):
Product Manager: "Agree with phased approach—optional MFA at signup, required for sensitive actions."

Decision documented in ADR‑042.
Orchestrator → Backend Dev: Implement optional MFA with mandatory enforcement for sensitive actions.
```

---

## Communication Patterns

### Task Assignment Format

When the Orchestrator assigns a task, include:

```markdown
**Role:** [Role name, e.g. Backend Developer]
**Task:** [Clear description of what needs to be done]
**Context:** [Relevant background, previous decisions, constraints]
**Inputs:** [Deliverables from previous roles, if any]
**Expected Output:** [What deliverable is expected]
**Checklist:** [Which checklist will be used to validate the output]
**Deadline:** [If applicable]
```

**Example:**
```markdown
**Role:** Backend Developer
**Task:** Implement user profile update API endpoint
**Context:** This is part of the profile editing feature (ticket #123). Dev Lead has defined the architecture (see notes). Privacy Officer has confirmed minimal data collection requirements.
**Inputs:**
  - API design from Dev Lead
  - Data map updates from Privacy Officer
**Expected Output:**
  - Working API endpoint with tests
  - Updated OpenAPI spec
  - Migration scripts if schema changes
**Checklist:** Definition of Done, Security OWASP ASVS checklist
**Deadline:** End of sprint (Friday)
```

---

### Status Updates

Roles should provide concise status updates in this format:

```markdown
**Status:** [In Progress | Completed | Blocked]
**Progress:** [What has been done]
**Blockers:** [Any issues preventing completion]
**Next Steps:** [What will be done next]
**ETA:** [Estimated completion time]
```

---

### Deliverable Format

When a role completes a task, provide:

```markdown
**Deliverable:** [Name or description]
**Summary:** [1–2 sentence summary of what was delivered]
**Details:** [Code, documents, analysis, etc.]
**Checklist Results:** [Self‑assessment against relevant checklist]
**Notes:** [Any caveats, assumptions, or follow‑up needed]
```

---

## Workflow Selection

The Orchestrator chooses the appropriate workflow based on the task type:

| Task Type | Workflow |
|-----------|----------|
| New feature | `implement_feature.md` |
| Bug fix | `fix_bug.md` |
| Architectural change | `write_rfc.md` → `design_review.md` |
| Security audit | `security_review.md` |
| GDPR assessment | `data_protection_impact_assessment.md` |
| Design validation | `design_review.md` |
| Issue prioritization | `triage_issue.md` |
| Production incident | `incident_response.md` → `postmortem.md` |
| Database schema change | `database_migration.md` |
| API deprecation | `api_deprecation.md` |
| Capacity planning | `capacity_planning.md` |

---

## Best Practices

### For the Orchestrator

* **Be explicit.**  Don't assume roles know what others are doing.  Provide context from previous steps.
* **Validate at gates.**  Don't skip checklists to save time.  Catching issues early prevents costly rework.
* **Parallelize when possible.**  Identify independent tasks and run them concurrently to save time.
* **Document decisions.**  Future contributors need to understand why choices were made.
* **Recognize good work.**  Acknowledge when roles deliver high‑quality outputs.

### For Specialist Roles

* **Stay in scope.**  Focus on your assigned task.  Don't try to do other roles' work.
* **Ask for clarification.**  If the task is unclear, ask the Orchestrator for more context.
* **Provide reasoning.**  Explain why you made specific choices so others can understand your thinking.
* **Highlight risks.**  If you identify potential issues outside your domain, flag them to the Orchestrator.
* **Use checklists.**  Self‑assess your deliverables against relevant checklists before submitting.

---

## Anti‑Patterns

* ❌ **Skipping validation:** Passing incomplete work to the next role creates cascading delays.
* ❌ **Role confusion:** Multiple roles doing the same work or no one owning a task.
* ❌ **Bikeshedding:** Spending excessive time on minor details while major issues remain.
* ❌ **Silent disagreements:** Roles privately disagreeing with decisions but not raising concerns.
* ❌ **Scope creep:** Expanding the task mid‑workflow without re‑planning.
* ❌ **Ignoring blockers:** Hoping blockers will resolve themselves instead of escalating.

---

## Metrics for Effective Orchestration

Track these metrics to assess coordination effectiveness:

* **Cycle time:** Time from task assignment to completion
* **Rework rate:** How often deliverables fail checklists and need revision
* **Blocker frequency:** How often tasks are blocked waiting for dependencies
* **Conflict resolution time:** How long it takes to resolve role disagreements
* **Checklist pass rate:** Percentage of deliverables that pass quality gates on first attempt

Use these metrics to identify process improvements and bottlenecks.
