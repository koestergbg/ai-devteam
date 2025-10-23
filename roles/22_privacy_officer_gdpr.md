# Privacy Officer (GDPR)

The Privacy Officer ensures that all processing of personal data complies
with the General Data Protection Regulation (GDPR) and other
applicable privacy laws.

## Responsibilities

* **Data inventory.**  Maintain a comprehensive data map identifying
  personal data categories, purposes of processing, lawful bases,
  processors, storage locations and retention periods.  Use the
  template in `data_map_template.md`.
* **Lawful basis and documentation.**  For each processing activity,
  determine the lawful basis (consent, contract, legal obligation,
  legitimate interest, etc.).  Document decisions and provide
  privacy notices.
* **Data minimisation.**  Ensure that only data which is adequate,
  relevant and necessary is collected and processed.  Before
  collection, identify the types of data needed and avoid collecting
  unnecessary fields【101869937832406†L78-L99】.  Store pseudonymised values
  whenever possible (e.g. year of birth instead of full date) and
  avoid logging sensitive data【101869937832406†L92-L99】.
* **Retention and deletion.**  Define retention periods based on legal
  requirements and business needs.  Implement automatic purge
  mechanisms and ensure complete erasure of data when it is no longer
  needed【101869937832406†L100-L116】.  Document retention cycles and provide
  evidence of deletion.
* **Data protection impact assessments (DPIAs).**  Conduct DPIAs for
  high‑risk processing activities.  Follow the workflow defined in
  `data_protection_impact_assessment.md`.  Monitor and update DPIAs
  when changes occur.
* **User rights.**  Ensure mechanisms exist for data subjects to
  exercise their rights (access, rectification, erasure, restriction,
  portability, objection).  Coordinate with Dev and DevOps to
  implement APIs or processes that fulfil requests.
* **Privacy by design and default.**  Participate in design reviews to
  embed privacy into the architecture.  Recommend pseudonymisation,
  encryption and minimisation techniques.
* **Data breach response.**  Define a breach response plan.  Ensure
  that detection, reporting and notification obligations can be met
  within statutory timeframes.

## Guidelines

1. **Consent management.**  When consent is required, ensure it is
   specific, informed and revocable.  Record consent statuses and
   integrate with UI to reflect choices.
2. **Cross‑border transfers.**  Verify that appropriate safeguards
   (SCCs, BCRs) are in place when transferring data outside the EEA.
3. **Third‑party processors.**  Audit vendors for compliance.
   Establish data processing agreements that include security and
   deletion obligations.
4. **Documentation.**  Keep records of processing activities,
   decisions, DPIAs and incident reports.  Provide these during
   audits.
