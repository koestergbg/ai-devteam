# Data Map Template

Use this template to document what personal data your system
collects, why it is collected, where it is stored, who processes
it, and how long it is retained.  Maintaining an up‑to‑date data
map is a key requirement under the GDPR and helps teams adhere to
the principle of **data minimisation**: collect only what is
necessary, pseudonymise data where possible, and define retention
periods with automatic deletion【101869937832406†L78-L104】【101869937832406†L105-L116】.

---

## GUIDANCE (Remove this section when filling out)

### When to Use This Template

Update or create a data map when:
* Launching a new feature that collects personal data
* Modifying what data is collected from users
* Adding new third‑party processors or integrations
* Changing data retention policies
* Preparing for GDPR audits or Data Protection Impact Assessments (DPIAs)
* Responding to data subject access requests (DSARs)

### What is Personal Data?

**Personal data** is any information relating to an identified or identifiable natural person:
* **Obvious:** Name, email, phone number, address, date of birth, government ID
* **Online identifiers:** IP address, cookie IDs, device IDs, user IDs
* **Behavioral:** Location data, browsing history, purchase history
* **Derived:** Inferred preferences, risk scores, segmentation

**Special category data (extra protections required):**
* Health information, biometrics, genetic data
* Racial/ethnic origin, political opinions, religious beliefs
* Sexual orientation, trade union membership

### Lawful Basis for Processing (GDPR Article 6)

You must have a lawful basis to process personal data. Choose one:

1. **Consent:** User explicitly agrees (must be freely given, specific, informed, unambiguous)
2. **Contract:** Processing necessary to fulfill a contract with the user (e.g. order fulfillment)
3. **Legal obligation:** Required by law (e.g. tax records, age verification)
4. **Vital interests:** Protect someone's life (rare, medical emergencies)
5. **Public task:** Official authority or public interest (government services)
6. **Legitimate interests:** Your business interest, balanced against user rights (e.g. fraud prevention, analytics)

**Default guidance:** Use "contract" for core functionality, "legitimate interests" for analytics/fraud prevention, "consent" for marketing.

### Data Retention Guidelines

**Retention period should be:**
* **Necessary:** Only keep data as long as needed for the stated purpose
* **Defined:** Specific timeframe (e.g. "3 years after last login") not vague ("as long as needed")
* **Automated:** Implement automatic deletion/archival
* **Documented:** Justify why the retention period is appropriate

**Generic examples:**
* Account data: 3 years after account closure
* Transaction records: 7 years (tax/legal requirements)
* Logs: 30–90 days
* Marketing consent: Until user unsubscribes
* Support tickets: 1 year after resolution

### Data Minimization Principles

* **Collect only what you need:** Don't collect data "just in case"
* **Pseudonymize where possible:** Replace identifiable data with pseudonyms
* **Anonymize for analytics:** Remove or hash identifiers in analytics data
* **Avoid special category data:** Unless absolutely necessary and with extra safeguards

### Common Mistakes to Avoid

* ❌ Collecting data without clear purpose
* ❌ No retention period defined (data kept forever)
* ❌ Sharing data with third parties without documenting it
* ❌ Not encrypting sensitive data
* ❌ Logging PII unnecessarily (passwords, credit cards in logs)
* ❌ No process to delete data when requested by user

### Data Map Maintenance

* **Update regularly:** Whenever features change data collection
* **Review annually:** Ensure retention periods still appropriate
* **Version control:** Track changes to data map over time
* **Cross‑reference with threat model:** Data security risks

---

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