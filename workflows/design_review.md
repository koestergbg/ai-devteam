# Design Review Workflow

A design review ensures that new features and architectural changes
align with technical, security, privacy and UX standards.  This
workflow brings together cross‑functional stakeholders to review
design proposals before implementation.

## Steps

1. **Prepare the design document:** The proposer (usually a
   Developer or Product Manager) drafts a design document or RFC
   describing the problem, constraints, proposed solution and
   alternatives.  Include diagrams, API definitions and data
   schemas.
2. **Schedule the review:** Coordinate a meeting with relevant
   stakeholders (Dev Lead, Backend/Frontend/Mobile Devs, QA, Security,
   Privacy, UX, DevOps, Product).  Allow time for everyone to read
   the document beforehand.
3. **Distribute materials:** Share the design doc and any related
   references a few days prior.  Provide a summary of key points
   and open questions.
4. **Conduct the review:** During the meeting:
   - The proposer presents the design and rationale.
   - Stakeholders ask clarifying questions and raise concerns.
   - Evaluate the design against coding standards, scalability,
     performance, security (ASVS controls【387186532486183†L30-L33】), data protection
     (GDPR guidelines【101869937832406†L78-L104】), accessibility and UX.
   - Document decisions, action items and unresolved issues.
5. **Update the design:** The proposer revises the design based on
   feedback.  Iterate until consensus is reached.
6. **Approval:** Dev Lead or designated architect approves the
   design.  Record approval and decisions in the document.
7. **Follow‑up:** Link the design document to implementation tasks.
   Ensure that the final implementation matches the approved design.
8. **Retrospective:** After implementation, review what worked and
   update the design review process accordingly.

## Roles involved

- **Proposer:** Drafts and presents the design.
- **Dev Lead / Architect:** Facilitates discussion and ensures
  technical alignment.
- **Backend/Frontend/Mobile Devs:** Assess feasibility and provide
  implementation feedback.
- **QA Engineer:** Evaluates testability and identifies edge cases.
- **Security Engineer:** Reviews threat model and ASVS adherence.
- **Privacy Officer:** Checks data flows against GDPR requirements.
- **UX Researcher / UI Designer:** Ensures user experience and
  accessibility considerations.
- **DevOps Engineer:** Evaluates impact on CI/CD and infrastructure.