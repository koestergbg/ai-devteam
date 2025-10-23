# GDPR Release Gate Checklist

Before deploying a release that processes personal data, the
following conditions must be met.  The Privacy Officer is responsible
for sign‑off.

## Data Mapping & Documentation

- [ ] **Data map updated** – All personal data fields introduced or
      modified in this release are recorded in the data map
      (category, purpose, lawful basis, processor/location, retention).
- [ ] **Lawful basis documented** – For each processing activity,
      the lawful basis (consent, contract, legitimate interest, legal
      obligation, vital interest, public task) is documented and
      justified.
- [ ] **Privacy notices updated** – User‑facing notices reflect new
      or changed data processing activities.

## Data Minimisation & Collection

- [ ] **Adequate, relevant, necessary** – Only data strictly
      necessary for the purpose is collected【101869937832406†L78-L99】.
- [ ] **Pseudonymisation** – Where possible, data is pseudonymised
      (e.g. storing year instead of full date of birth)【101869937832406†L78-L87】.
- [ ] **Logging** – Logs do not contain sensitive data (health,
      password, financial)【101869937832406†L92-L93】.
- [ ] **Consent** – If consent is required, mechanisms to obtain,
      store and withdraw consent are implemented.

## Retention & Deletion

- [ ] **Retention periods defined** – Each data category has a
      documented retention period【101869937832406†L100-L104】.
- [ ] **Automatic purge** – Automatic deletion processes are in place
      and tested【101869937832406†L105-L116】.
- [ ] **Deletion requests** – Mechanisms exist to honour data
      subject requests (erasure, export).  The process is
      documented and tested.

## DPIA & Risk Assessments

- [ ] **DPIA performed/updated** – For high‑risk processing,
      conduct a Data Protection Impact Assessment following the
      workflow in `data_protection_impact_assessment.md`.  The
      assessment is reviewed and approved.
- [ ] **Risk mitigations** – Identified risks have mitigation
      strategies.  Residual risks are documented and accepted by
      stakeholders.

## Data Transfers & Processors

- [ ] **Processor agreements** – Third‑party processors have signed
      Data Processing Agreements with appropriate clauses (security,
      audit rights, sub‑processors, breach notifications).
- [ ] **Cross‑border transfers** – Appropriate safeguards (Standard
      Contractual Clauses, Binding Corporate Rules) are in place for
      transfers outside the EEA.

## User Rights & Communication

- [ ] **Access and portability** – Users can access and export their
      data in a structured, commonly used format.
- [ ] **Rectification and restriction** – Users can correct or
      restrict processing of their data.
- [ ] **Objection** – Users can object to processing based on
      legitimate interests or direct marketing.
- [ ] **Contact information** – The privacy notice provides clear
      contact details for data protection queries.
