# Data Map Template

Use this template to document what personal data your system
collects, why it is collected, where it is stored, who processes
it, and how long it is retained.  Maintaining an up‑to‑date data
map is a key requirement under the GDPR and helps teams adhere to
the principle of **data minimisation**: collect only what is
necessary, pseudonymise data where possible, and define retention
periods with automatic deletion【101869937832406†L78-L104】【101869937832406†L105-L116】.

| Data category / field | Purpose | Lawful basis | Processor / location | Retention period | Security & anonymisation |
|-----------------------|---------|-------------|----------------------|------------------|-------------------------|
| e.g. email address | user account creation, password reset | Consent; contract | Stored in PostgreSQL (EU data centre), synced to marketing provider X | 3 years after last login | Encrypted at rest; hashed in logs |
| e.g. IP address | fraud detection, analytics | Legitimate interest | Logged by reverse proxy, forwarded to analytics service Y | 30 days | Truncated to /24 before storage |
| e.g. date of birth | age verification (alcohol sales) | Legal obligation | Stored in encrypted field in database | Deleted immediately after age check | Not stored in logs |

## Instructions

1. **Identify data categories:** List all personal data fields you
   collect (name, email, IP, cookie identifiers, payment details,
   usage logs, etc.).
2. **State the purpose:** Explain why each field is needed.  If
   optional, note it.  Avoid collecting sensitive data unless
   strictly necessary.
3. **Determine lawful basis:** Under the GDPR, specify whether
   collection is based on consent, contract performance, legal
   obligation, vital interests, public task or legitimate interests.
4. **Document processors and locations:** Note which systems or
   services handle the data (databases, third‑party processors,
   cloud regions).  Include data transfers outside the EU and any
   safeguards (e.g. SCCs).
5. **Define retention period:** Establish how long the data is kept.
   Follow the CNIL guidance: set retention periods and implement
   automatic purges with physical deletion and logging to prevent
   reidentification【101869937832406†L105-L116】.
6. **Security & anonymisation:** Describe controls such as
   encryption at rest, hashing, pseudonymisation, masking and
   access controls.
7. Review and update this map regularly, especially when new
   features introduce new data flows.