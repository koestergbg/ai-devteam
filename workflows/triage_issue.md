# Triage Issue Workflow

This workflow describes how to triage incoming bug reports or
feature requests.  Proper triage ensures issues are prioritised and
handled by the appropriate roles.

## Steps

1. **Capture the issue:** When a report arrives (via issue tracker,
   support ticket or email), create or update a ticket in the
   tracking system (e.g. GitHub Issues, Jira).  Include the
   reporter’s description, screenshots, logs and environment details.
2. **Replicate the problem:** Attempt to reproduce the issue on a
   local or staging environment.  If you cannot reproduce it,
   request additional details.
3. **Classify severity and priority:**
   - *Severity* measures impact (blocker, critical, major, minor).  A
     blocker means production is down; critical means major
     functionality is broken; minor is cosmetic.
   - *Priority* reflects the order to address (P0, P1, P2).  P0
     issues require immediate action.
   Document both severity and priority in the ticket.
4. **Determine scope & ownership:** Identify the affected
   component (backend, frontend, infrastructure, security).  Assign
   to the appropriate role (Dev Lead for assignment, QA for
   reproduction, etc.).
5. **Add labels & milestones:** Tag the issue with relevant labels
   (`bug`, `feature`, `security`, `gdpr`, `ux`) and assign it to a
   milestone or sprint.
6. **Estimate effort:** Collaborate with the Dev Lead to provide
   a rough estimate.  Use t‑shirt sizes (S, M, L) or story points.
7. **Prioritise backlog:** During backlog grooming, the Product
   Manager or Dev Lead reviews triaged issues and schedules them for
   upcoming sprints based on business value and capacity.
8. **Communicate status:** Keep the reporter informed by updating
   the issue status.  Provide expected timelines or reasons for
   deprioritisation.

## Roles involved

- **Product Manager:** Decides overall priority and alignment with
  roadmap.
- **Dev Lead:** Assigns work, clarifies requirements and estimates.
- **QA Engineer:** Verifies reproduction, adds test cases.
- **Security Engineer / Privacy Officer:** If the issue involves
  security or personal data, perform additional assessments.