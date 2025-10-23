# Security Checklist – OWASP ASVS Minimum

This checklist captures a minimum set of controls derived from the
OWASP Application Security Verification Standard (ASVS) Level 1.
It is not exhaustive but covers essential categories【387186532486183†L30-L33】.

## Authentication

- [ ] Passwords require at least 12 characters; 64 characters are
      permitted【387186532486183†L34-L50】.  Passwords are never truncated.
- [ ] Password change requires the current password and uses secure
      password reset mechanisms【387186532486183†L34-L50】.
- [ ] Anti‑automation controls (CAPTCHA, rate limiting) protect login
      endpoints【387186532486183†L52-L56】.
- [ ] MFA or passwordless options are available for high‑risk
      accounts.

## Session Management

- [ ] Session tokens have at least 64 bits of entropy【387186532486183†L89-L92】 and
      use secure, HttpOnly and SameSite cookies【387186532486183†L98-L103】.
- [ ] Session tokens are regenerated after login and privilege
      escalation【387186532486183†L89-L92】.
- [ ] Sessions are invalidated on logout and expiration【387186532486183†L95-L97】.

## Access Control

- [ ] Access control checks are enforced on the server for every
      request【387186532486183†L110-L124】.
- [ ] Users operate with least privilege; administrative functions are
      separated and protected【387186532486183†L110-L124】.
- [ ] Directory browsing and administrative endpoints are disabled
      unless deliberately exposed【387186532486183†L126-L128】.

## Input Validation & Encoding

- [ ] All inputs (form fields, API parameters, JSON payloads) are
      validated against strict schemas【387186532486183†L129-L144】.
- [ ] Structured data is strongly typed and validated before
      deserialisation【387186532486183†L129-L144】.
- [ ] Untrusted HTML input is sanitized and contexts are encoded
      appropriately (HTML, URL, SQL, OS command)【387186532486183†L129-L144】.

## Stored Cryptography

- [ ] Cryptographic functions use approved algorithms and key sizes.
- [ ] Cryptographic modules fail securely; errors do not leak
      sensitive information【387186532486183†L170-L183】.
- [ ] Secrets and keys are stored in dedicated secret managers.

## Error Handling & Logging

- [ ] Sensitive data (credentials, payment info) is never logged【387186532486183†L170-L201】.
- [ ] Logs include sufficient context (user ID, request ID) but
      exclude PII where possible.
- [ ] Generic error messages are displayed; detailed errors are
      recorded internally【387186532486183†L170-L201】.

## Data Protection

- [ ] Sensitive data is encrypted in transit (TLS 1.2+)
      and at rest【387186532486183†L204-L209】.
- [ ] Data stored in browser storage is encrypted or cleared on logout【387186532486183†L189-L201】.
- [ ] Users can export or delete their data【387186532486183†L195-L201】.

## Communication Security

- [ ] TLS uses current recommended ciphers and versions【387186532486183†L204-L209】.
- [ ] Insecure protocols (HTTP, FTP) are disabled.
- [ ] Certificates are validated; certificate pinning is used for
      mobile apps.

## Malicious Code & Supply Chain

- [ ] Integrity protections (subresource integrity, sigstore) are
      applied to external scripts【387186532486183†L210-L217】.
- [ ] Dependencies are up‑to‑date; unused features and sample
      applications are removed【387186532486183†L274-L279】.
- [ ] SBOM is generated and verified for each release.

## Files & Resources

- [ ] File uploads are restricted by size and type【387186532486183†L230-L249】.
- [ ] User‑provided filenames are sanitized; metadata is not trusted【387186532486183†L236-L240】.
- [ ] Uploaded files are scanned and stored outside the web root【387186532486183†L242-L245】.
- [ ] Files are served with appropriate Content‑Type and Content‑
      Disposition headers【387186532486183†L274-L294】.

## APIs and Web Services

- [ ] API endpoints do not expose sensitive information
      via URLs【387186532486183†L256-L262】.
- [ ] Only required HTTP methods are enabled; others return 405【387186532486183†L296-L300】.
- [ ] JSON schemas are validated and errors handled gracefully【387186532486183†L256-L266】.

## Configuration

- [ ] Unnecessary features, samples and documentation are removed【387186532486183†L274-L279】.
- [ ] Security headers (Content‑Security‑Policy, X‑Content‑Type‑Options,
      Strict‑Transport‑Security, Referrer‑Policy) are configured【387186532486183†L286-L294】.
- [ ] CORS policies are restrictive and validated【387186532486183†L296-L301】.
