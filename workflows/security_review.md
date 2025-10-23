# Security Review Workflow

The security review assesses whether a change introduces
vulnerabilities or affects the threat model.  This process applies
to new features, infrastructure changes and third‑party integrations.

## Steps

1. **Identify scope:** Define which parts of the system are
   affected (code modules, APIs, infrastructure, data flows).
2. **Review threat model:** Use the threat model template to
   understand assets, actors, threats, mitigations and residual
   risks.  Update the model with new attack surfaces【387186532486183†L30-L33】.
3. **Static analysis:** Run static code analysis (SAST) tools (e.g.
   Semgrep) with up‑to‑date rulesets.  Review findings and address
   high severity issues【387186532486183†L170-L296】.
4. **Dependency & container scans:** Use tools like Trivy, Snyk,
   Dependabot to check for vulnerable packages and misconfigured
   containers.  Patch or replace affected dependencies.
5. **Secrets detection:** Run gitleaks to ensure no secrets are
   committed.  Rotate any leaked credentials immediately.
6. **Authentication & authorisation:** Verify that the change does
   not bypass authentication or access control.  Check for least
   privilege and proper role checks.
7. **Input validation & output encoding:** Ensure user inputs are
   validated and sanitised.  Check for injection vulnerabilities
   (SQL, command, SSRF, etc.).
8. **Cryptography & data protection:** Review use of cryptographic
   primitives and key management.  Ensure data at rest and in
   transit is encrypted appropriately.  Evaluate retention and
   minimisation per GDPR guidelines【101869937832406†L78-L104】.
9. **Logging & monitoring:** Confirm that the change maintains or
   enhances logging of security‑relevant events.  Logs must not
   contain sensitive data (e.g. personal identifiers); pseudonymise
   or hash data【101869937832406†L78-L104】.
10. **Penetration testing & fuzzing:** For high‑risk features,
    schedule penetration tests or run fuzzers to discover runtime
    vulnerabilities.
11. **Document findings:** Summarise vulnerabilities, their
    severity and recommended mitigations.  Update the risk register
    and backlog accordingly.
12. **Approve or block:** The Security Engineer signs off on the
    change if risks are mitigated; otherwise, block merge until
    issues are resolved.

## Roles involved

- **Security Engineer:** Leads the review, runs tools and guides
  remediation.
- **Dev Lead / Developer:** Addresses findings and updates threat
  model.
- **Privacy Officer:** Ensures compliance with data protection.
- **QA Engineer:** Implements security tests.