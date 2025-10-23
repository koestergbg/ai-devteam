# Threat Model Template

Use this template to capture the security posture of a feature or
system.  A good threat model helps identify vulnerabilities early
and drives effective mitigations.

## 1. System overview

Provide a high‑level description of the system or feature being
modelled.  Include diagrams or text explaining the architecture,
data flows and technology stack.

## 2. Assets

List the critical assets to protect (e.g. user credentials, personal
data, encryption keys, payment information).  The more valuable the
asset, the greater the need for controls.

## 3. Actors

Identify users and potential adversaries:

* **Primary users:** end users, administrators, support staff.
* **External systems:** third‑party services, APIs.
* **Threat actors:** malicious insiders, attackers on the internet,
  malware, bots.

## 4. Trust boundaries

Mark where data or control crosses from a trusted to an untrusted
zone (e.g. client ↔ server, internal API ↔ third‑party API).  Each
trust boundary requires validation, authentication and encryption.

## 5. Threats (STRIDE)

Consider the following categories for each asset and trust
boundary:

| Category | Description |
|---------|-------------|
| **Spoofing** | Pretending to be another user or component. |
| **Tampering** | Modifying data or code. |
| **Repudiation** | Denying actions or transactions. |
| **Information disclosure** | Unauthorised access to data. |
| **Denial of service** | Degrading or blocking service. |
| **Elevation of privilege** | Gaining higher permissions than allowed. |

Document specific threats under each category (e.g. SQL
injection, XSS, authentication bypass, weak cryptography).  For
guidance, refer to the OWASP Application Security Verification
Standard (ASVS) Level 1 requirements, which include controls such as
input validation, authentication, access control, cryptography,
logging and error handling【387186532486183†L30-L33】.

## 6. Attack vectors

Describe how an attacker might exploit each threat (e.g. sending
crafted requests, man‑in‑the‑middle, credential stuffing).  Note any
assumptions and preconditions.

## 7. Mitigations

List existing and proposed controls to address each threat.  This
may include authentication mechanisms, parameter validation, rate
limiting, encryption, logging, intrusion detection and secure coding
practices.  Where possible, reference ASVS controls such as those
for cryptography, logging and data protection【387186532486183†L170-L296】.

## 8. Residual risk

After applying mitigations, assess the residual risk for each
threat.  Document any accepted risks and justify why they are
acceptable (e.g. due to low impact or cost of mitigation).

## 9. Validation

Note how the threat model will be validated (e.g. code review,
penetration testing, automated scanning).  Describe follow‑up
activities and owners.

## Examples

### Example 1 – Payment API

**System overview:** An HTTP API that processes credit card payments.
It accepts card details, validates them, charges via a third‑party
payment gateway and returns a receipt.

**Assets:** Card numbers, expiry dates, CVV, customer PII (name,
email), payment tokens.

**Actors:** Customers, admin dashboard users, payment gateway,
malicious outsiders attempting fraud or injection.

**Trust boundaries:** Client ↔ API server; API server ↔ payment
gateway; internal network ↔ database.

**Threats (examples):**
  - Spoofing: Fake payment requests with forged tokens.
  - Tampering: Modify transaction amounts in transit.
  - Information disclosure: Leakage of card data through logs or
    misconfigured storage.
  - Denial of service: Flood API with fake payments.

**Attack vectors:** SQL injection via form fields; man‑in‑the‑middle
between API and gateway; credential stuffing on admin accounts.

**Mitigations:** Parameterised queries and input validation to
prevent injection; TLS for all connections; tokenisation of card
data; rate limiting; monitoring and alerting; regular penetration
testing.

**Residual risk:** Low after applying mitigations.  Acceptance
documented in risk register.

### Example 2 – File upload service

**System overview:** Web component that allows users to upload
documents.  Files are stored in S3 and processed by a virus
scanner.  Metadata is stored in a database.

**Assets:** User uploaded files, authentication tokens, metadata.

**Actors:** Authenticated users, storage service (S3), antivirus
scanner, malicious users uploading dangerous files.

**Trust boundaries:** Client ↔ upload API; API ↔ file storage;
API ↔ antivirus.

**Threats (examples):**
  - Tampering: Malicious file modification to bypass virus scanner.
  - Information disclosure: Insecure direct object references
    exposing other users’ files.
  - Denial of service: Uploading huge files to exhaust storage.
  - Elevation of privilege: Bypassing authentication to upload or
    download files.

**Attack vectors:** File with hidden malware; enumeration of file
IDs; oversize file uploads; path traversal in file names.

**Mitigations:** Virus scanning with signature and heuristic checks;
validation of file types and sizes; generating random file names
instead of using user input; enforcing strict authorisation on file
downloads; limiting upload size and rate.

**Residual risk:** Medium; monitor antivirus logs and review access
controls regularly.