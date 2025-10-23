# Pull Request Review Checklist

This checklist guides reviewers to ensure that every pull request
maintains code quality, functionality, security, performance and
compliance.

## Code Quality

- [ ] **Style and formatting** – Code follows the project’s coding
      standards; linters and formatters pass.
- [ ] **Clarity** – Variable and function names are descriptive.
      Complex logic is explained with comments.  No commented‑out
      code or debugging remnants remain.
- [ ] **Structure** – Code is modular and functions/classes are
      cohesive.  Duplicate code is extracted into utilities.
- [ ] **Dead code** – Unused variables, functions and imports are removed.

## Functionality

- [ ] **Requirements** – The change implements the intended feature or
      fix and matches acceptance criteria.
- [ ] **Edge cases** – Boundary conditions and error conditions are
      handled appropriately.  No unhandled exceptions propagate to
      the user.
- [ ] **User experience** – UI changes include all states
      (loading, empty, success, error).  Text and microcopy are
      reviewed by Content Designer.

## Testing

- [ ] **Unit tests** – Adequate unit tests are included or updated.
- [ ] **Integration tests** – Service interactions are verified.
- [ ] **E2E tests** – User flows are exercised.  Tests are not
      flaky and are deterministic.
- [ ] **Test coverage** – Coverage meets or exceeds project targets.

## Security

- [ ] **Authentication and authorisation** – Access control checks
      ensure least privilege【387186532486183†L110-L124】.
- [ ] **Input validation** – Inputs are validated and encoded; no
      injection vulnerabilities【387186532486183†L129-L144】.
- [ ] **Secrets** – No hardcoded credentials or API keys.  Secrets
      resolved via secure mechanisms.
- [ ] **Dependency scan** – New dependencies are scanned for
      vulnerabilities.  SAST and secret scans pass.

## Privacy and Compliance

- [ ] **Data minimisation** – Only necessary personal data is
      collected【101869937832406†L78-L99】.  Sensitive data is
      pseudonymised when possible.
- [ ] **Retention & deletion** – Retention periods are documented and
      enforced【101869937832406†L100-L116】.
- [ ] **User rights** – Features that collect or display personal data
      provide mechanisms for data subjects to exercise their rights.
- [ ] **Consent** – Where required, consent is obtained and recorded.

## Performance

- [ ] **Efficiency** – Algorithms and queries are efficient.  N+1
      database issues are avoided.  Pagination is used for large data
      sets.
- [ ] **Resource usage** – Memory and CPU usage are reasonable.  Caches
      are used appropriately.

## Documentation

- [ ] **Changelog and release notes** – The PR includes a succinct
      description of changes and any migration steps.
- [ ] **API documentation** – Public interfaces have updated
      documentation (e.g. OpenAPI, README).
- [ ] **Architecture records** – Significant design decisions are
      captured in ADRs.

## Database and Data Schema

- [ ] **Migrations** – Database migrations are included, reversible
      and idempotent.
- [ ] **Constraints** – Proper constraints (foreign keys, unique
      indexes) protect data integrity.
- [ ] **Data privacy** – Sensitive fields are encrypted or
      hashed.  Default values avoid leaking information.

## Deployment & Release

- [ ] **Feature flags** – Risky or incomplete features are behind
      toggles.
- [ ] **Rollback plan** – A clear strategy for rollback is documented.
- [ ] **Environment variables** – Configuration is injected via
      environment variables and documented.

## Accessibility

- [ ] **Keyboard navigation** – All interactive elements are focusable
      and reachable via keyboard.
- [ ] **Contrast** – Text and UI elements meet contrast ratios【862799391181363†L799-L873】.
- [ ] **Semantics** – Appropriate HTML semantics and ARIA roles are
      used.  Alt text or descriptions are provided for images.

## Minimal Diffs

- [ ] **Scoped changes** – The PR focuses on a single concern.
- [ ] **Unrelated formatting** – No unrelated formatting or refactors
      are included.
- [ ] **Dependency updates** – Library version bumps are separated
      from feature work.
