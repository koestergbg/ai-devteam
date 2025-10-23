# Fix Bug Workflow

This workflow describes how to systematically fix a bug, ensuring
reproducibility, testing and compliance.

## Steps

1. **Identify the bug:** Use the issue created during triage.
   Gather logs, error messages, user steps and environment details.
2. **Reproduce the bug:** Replicate the issue in a controlled
   environment (local, staging).  Write down the exact steps.
3. **Create a failing test:** Write a unit, integration or E2E test
   that reproduces the bug.  The test should fail until the bug is
   fixed.  This ensures the bug does not reappear.
4. **Diagnose the root cause:** Investigate code, configuration,
   data and external dependencies.  Use debugging tools, logs and
   instrumentation.  Update the threat model if the bug relates to
   security.
5. **Fix the bug:** Apply a minimal change to address the root
   cause.  Avoid side effects and regressions.  Write clear commit
   messages (`fix(<scope>): describe fix`).
6. **Run tests:** Run the failing test (which should now pass) and
   all existing tests.  Check coverage and ensure no other
   functionality is broken.
7. **Perform checklists:**
   - **Security:** Evaluate whether the bug exposed vulnerabilities
     (e.g. injection, broken access control).  Apply relevant ASVS
     controls【387186532486183†L30-L33】.
   - **GDPR:** If the bug involved personal data, verify data
     minimisation and logging policies【101869937832406†L78-L104】.
   - **UX:** Ensure the UI handles error states gracefully and
     remains accessible【862799391181363†L799-L873】.
8. **Update documentation:** Describe the bug, root cause and fix in
   the release notes.  Update API docs or user guides if needed.
9. **Open pull request:** Push the fix branch (e.g. `bugfix/<id>`)
   and open a PR with description, test plan and checklist results.
   Assign reviewers.
10. **Review & merge:** Address feedback and merge once approved
    and CI passes.  Deploy via CI/CD.
11. **Validate & monitor:** Verify the fix in staging and
    production.  Monitor logs and metrics for regressions.
12. **Post‑mortem (if critical):** For high‑severity bugs,
    conduct a root cause analysis and document lessons learned.

## Roles involved

- **Dev Lead/Developer:** Reproduces and fixes the bug.
- **QA Engineer:** Writes failing and passing tests.
- **Security Engineer:** Assesses security impact.
- **Privacy Officer:** Evaluates data implications.
- **UX/UI:** Ensures error handling and design quality.