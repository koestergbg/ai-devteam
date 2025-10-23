# Definition of Done Checklist

The Definition of Done (DoD) ensures that a feature or task is truly
complete.  All items must be satisfied before closing an issue.

## Functional & Quality

- [ ] **Acceptance criteria met** – All user stories and edge cases
      specified by the Product Manager and Dev Lead are implemented.
- [ ] **Unit tests** – Unit tests cover the new logic with ≥80 %
      coverage.  Negative and edge cases are included.
- [ ] **Integration tests** – Integration or contract tests verify
      interactions between components and external services.
- [ ] **E2E tests** – End‑to‑end tests verify that user workflows
      succeed in a realistic environment.
- [ ] **Performance** – Latency and throughput meet defined budgets.
- [ ] **Error handling** – All failure modes are handled gracefully
      with appropriate messages and fallback behaviours.

## Documentation & Observability

- [ ] **Documentation updated** – README, API docs, architecture
      diagrams and usage examples are updated.
- [ ] **Changelog entry** – A concise description of changes and
      migration steps is added.
- [ ] **Observability hooks** – Logs, metrics and traces are added or
      updated.  Alerts are configured if necessary.

## Compliance

- [ ] **Security review** – The security engineer has reviewed the
      changes.  OWASP ASVS checks are satisfied【387186532486183†L30-L33】.
- [ ] **GDPR review** – The privacy officer has confirmed that data
      collection is necessary and lawful, minimised and retention
      periods are set【101869937832406†L78-L99】.
- [ ] **Accessibility check** – Accessibility specialist has verified
      compliance with WCAG 2.2 AA criteria (contrast, keyboard
      navigation, semantics)【862799391181363†L799-L873】.

## Maintainability

- [ ] **Minimal diffs** – The change set is focused and does not
      include unrelated refactors.  Code is formatted according to
      standards.
- [ ] **Dependency audit** – New dependencies are reviewed for
      security, license and maintenance.  SBOM updated.
- [ ] **Feature flags / rollback** – Risky changes are guarded by
      feature flags and a rollback plan is defined.
