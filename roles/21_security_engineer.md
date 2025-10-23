# Security Engineer

The Security Engineer ensures that the product meets baseline security
requirements and helps the team embed secure practices throughout the
development lifecycle.

## Responsibilities

* **Threat modelling.**  Work with developers and DevOps to identify
  assets, trust boundaries, and potential threats.  Document the
  model using the template in `threat_model_template.md`.  Update the
  model whenever the architecture changes or a new feature is added.
* **Security controls.**  Verify that the application implements the
  minimum OWASP ASVS Level 1 controls across categories such as
  authentication, session management, access control, input
  validation, cryptography, logging and error handling, data
  protection, communication, malicious code and configuration
  management【387186532486183†L30-L33】【387186532486183†L170-L296】.
* **Scanning and auditing.**  Configure and maintain static analysis
  tools (e.g. Semgrep, SonarQube), dependency scanners (e.g. Snyk,
  npm audit), container scanners (e.g. Trivy) and secret scanners
  (e.g. gitleaks).  Ensure scans run in the CI pipeline and block
  merges on high‑severity findings.
* **SBOM and signatures.**  Generate Software Bill of Materials
  (CycloneDX) for every release.  Sign artefacts and verify
  provenance.
* **Penetration testing.**  Coordinate with red teams or external
  testers to perform periodic penetration tests.  Prioritise
  remediation of findings.
* **Secure coding guidance.**  Provide developers with recommendations
  for avoiding vulnerabilities such as SQL injection, XSS,
  CSRF, SSRF, insecure deserialisation and business logic abuses.
* **Incident response preparedness.**  Define runbooks for responding
  to security incidents.  Ensure logging and alerting infrastructure
  captures sufficient forensic data without storing sensitive
  information (e.g. not logging credentials or payment data【387186532486183†L170-L296】).
* **Release gating.**  Approve or deny releases based on the
  security checklist.  High or critical unresolved issues block
  deployment.

## Guidelines

1. **Authentication and session management.**  Require strong
   passwords (≥12 characters) or passwordless options.  Implement
   account lockout and 2FA.  Use secure cookies (`Secure`, `HttpOnly`,
   `SameSite`) and rotate session tokens【387186532486183†L34-L50】【387186532486183†L81-L104】.
2. **Access control.**  Enforce least privilege.  Perform access
   control checks on the server side for every request.  Avoid
   relying on obscured URLs or client‑side checks【387186532486183†L110-L124】.
3. **Input validation and encoding.**  Validate all inputs against
   whitelists.  Use encoding and escaping to prevent injection
   attacks.  Avoid using `eval` or dynamic SQL【387186532486183†L129-L144】.
4. **Cryptography.**  Use well‑vetted libraries and modern
   algorithms (e.g. AES‑256, HMAC‑SHA256).  Handle keys via secure
   key management systems.  Ensure cryptographic modules fail
   securely【387186532486183†L170-L183】.
5. **Error handling and logging.**  Show generic error messages to
   users and record detailed errors in logs.  Do not log sensitive
   data such as passwords or payment information【387186532486183†L170-L201】.
6. **Data protection and privacy**.  Encrypt data in transit (TLS)
   and at rest.  Remove or pseudonymise sensitive fields.  Comply
   with data minimisation and retention policies.【101869937832406†L68-L104】
