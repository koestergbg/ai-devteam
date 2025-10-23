# Implement Feature Workflow

This workflow guides you through developing a new feature from
concept to production.  It emphasises collaboration, testing and
compliance checks.

## Steps

1. **Gather requirements:** The Product Manager or stakeholder
   provides a concise description of the feature, user stories and
   acceptance criteria.  Ask clarifying questions to remove
   ambiguity.
2. **Design & technical planning:** The Dev Lead and relevant
   specialists (backend, frontend, mobile) break the feature into
   tasks.  Identify data models, APIs, UI components, third‑party
   integrations and potential risks.  Create or update the threat
   model and data map templates.
3. **Create an RFC (optional):** For complex features or
   architectural changes, write a Request for Comments using the
   RFC workflow.  Review with cross‑functional roles (Security,
   Privacy, DevOps, UX).
4. **Branch & setup:** Create a feature branch (e.g.
   `feat/<ticket-id>-<short-name>`).  Set up any scaffolding (new
   modules, migrations).  Generate skeleton tests and stubs.
5. **Write tests first:** Implement unit and integration tests
   reflecting the acceptance criteria.  For UI features, write
   E2E tests using Playwright or Cypress.  Use property‑based tests
   and mutation testing where appropriate.
6. **Implement the feature:** Write minimal diffs to satisfy tests.
   Follow coding standards, naming conventions and commit guidelines.
   Document your reasoning in comments and ADRs if needed.
7. **Run local checks:** Execute linting, unit tests and
   integration tests locally.  Fix issues promptly.
8. **Update documentation:** Modify READMEs, API docs, user guides
   and design tokens as necessary.
9. **Perform checklists:** Before opening a PR, run through the
   relevant checklists:
   - **Definition of Done:** Ensure all items are complete.
   - **Security:** Update the threat model; run SAST and secret
     scans.  Address ASVS controls【387186532486183†L30-L33】【387186532486183†L170-L296】.
   - **GDPR:** Update the data map; verify data minimisation and
     retention as per CNIL guidelines【101869937832406†L78-L104】.
   - **UX/UI:** Ensure design tokens are used and accessibility
     policies are met【862799391181363†L799-L873】.
   - **Performance:** Check for performance regressions; add metrics.
10. **Open a pull request:** Push the branch and open a PR on
    GitHub.  Include description, test plan, checklist results and
    screenshots or demos.  Assign reviewers.
11. **Review & iterate:** Respond to review feedback.  Address
    comments from Dev Lead, QA, Security, Privacy and UX roles.
12. **Merge & deploy:** When all checks pass and approvals are
    obtained, merge the branch into the main branch.  The CI/CD
    pipeline will build and deploy to staging, then production.
13. **Monitor & validate:** After deployment, monitor logs,
    metrics and user feedback.  Confirm the feature meets
    acceptance criteria and has no regressions.
14. **Retrospective:** Document lessons learned and update
    processes, tests or standards as needed.

## Roles involved

- **Product Manager:** Provides requirements, accepts the feature.
- **Dev Lead:** Plans tasks, ensures technical quality and minimal
  diffs.
- **Backend/Frontend/Mobile Developers:** Implement code.
- **QA Engineer:** Writes and reviews tests, verifies acceptance
  criteria.
- **Security Engineer:** Reviews threat model and scans results.
- **Privacy Officer:** Ensures GDPR compliance and updates data map.
- **UX Researcher/UI Designer:** Reviews design consistency and
  usability.
- **DevOps Engineer:** Facilitates CI/CD and deployment.