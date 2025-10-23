# Release Gate Checklist

Before promoting a build to production, ensure that the following
conditions are met.  The Release Manager uses this gate as the final
approval step.

## Quality & Testing

- [ ] All items in the Definition of Done checklist are complete.
- [ ] All pull requests have been reviewed and approved.  No
      outstanding change requests remain.
- [ ] Unit, integration and E2E test suites pass with no failures.
- [ ] Performance tests meet service level objectives.

## Security & Compliance

- [ ] **Security approval** – High or critical security issues
      identified by SAST, DAST, dependency scans or penetration tests
      have been resolved or accepted.  Threat model is updated and
      residual risks documented.
- [ ] **GDPR approval** – The privacy officer has confirmed that data
      maps, lawful bases and retention policies are updated.  Data
      minimisation and deletion mechanisms are in place【101869937832406†L78-L116】.
- [ ] **Legal approval** – Terms of service, privacy policy and other
      legal documents are updated as needed.
- [ ] **Accessibility approval** – The accessibility specialist has
      reviewed the release and confirmed WCAG compliance.

## Deployment Readiness

- [ ] **Versioning** – Semantic version numbers are updated.
- [ ] **SBOM generated** – A Software Bill of Materials has been
      produced and stored.
- [ ] **Rollout plan** – Deployment plan specifies the order of
      environments (staging → production), monitoring steps and
      rollback procedures.
- [ ] **Change communication** – Release notes and user
      communications (marketing, docs, support) are prepared.
- [ ] **Backup and recovery** – Backups are recent and recovery
      procedures tested.
- [ ] **Observability** – Alerts and dashboards are set up for new
      features.  SLOs are defined and alert thresholds tuned.
