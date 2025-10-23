# Data Protection Impact Assessment (DPIA) Workflow

A Data Protection Impact Assessment is required when a project or
feature is likely to result in a high risk to the rights and
freedoms of individuals.  The GDPR mandates DPIAs for systematic
monitoring, large‑scale processing of sensitive data, or new
technologies.  This workflow ensures DPIAs are performed
consistently.

## When to conduct a DPIA

- Processing special categories of personal data (health,
  biometrics, ethnicity, etc.).
- Systematic monitoring of publicly accessible areas or user
  behaviour (e.g. analytics, tracking).
- Automated decision‑making with legal or significant effects.
- Large‑scale profiling or data aggregation.
- Data transfers outside the EU/EEA.

## Steps

1. **Describe the processing:** Summarise the feature and how it
   processes personal data.  Include data categories, sources,
   recipients and transfers.
2. **Assess necessity & proportionality:** Evaluate whether the
   processing is necessary for the stated purpose and whether less
   intrusive alternatives exist.  Ensure data minimisation: collect
   only what is needed and pseudonymise data【101869937832406†L78-L104】.
3. **Identify risks:** Analyse potential risks to the rights and
   freedoms of individuals (e.g. discrimination, financial loss,
   reputational harm).  Consider accidental or unlawful destruction,
   loss, alteration, unauthorised disclosure or access.
4. **Assess severity & likelihood:** Rate each risk based on
   severity and likelihood.  Use a simple matrix (Low, Medium,
   High).
5. **Define safeguards:** Propose technical and organisational
   measures to mitigate risks.  Examples: encryption, access
   controls, anonymisation, retention limits, transparency notices,
   user consent flows.
6. **Consult stakeholders:** Involve the Privacy Officer, Security
   Engineer, Product Manager and possibly legal counsel.  Consult
   the Data Protection Officer (if applicable) or supervisory
   authority for high‑risk processing.
7. **Document decisions:** Record the DPIA findings, decisions and
   residual risks.  Justify acceptance of any remaining risks.
8. **Implement & monitor:** Apply the mitigations and monitor
   compliance.  Update the DPIA if the processing changes or new
   risks emerge.

## Roles involved

- **Privacy Officer:** Coordinates the DPIA, maintains the data map
  and ensures GDPR compliance.
- **Product Manager:** Provides context and business justification.
- **Security Engineer:** Advises on technical safeguards.
- **Dev Lead / Developers:** Implement necessary changes.
- **Legal Counsel / DPO:** Reviews legal aspects and interacts with
  supervisory authorities when required.