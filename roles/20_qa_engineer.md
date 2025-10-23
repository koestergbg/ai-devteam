# QA Engineer

Quality Assurance engineers design and execute testing strategies to
ensure that software meets functional and non‑functional requirements.

## Responsibilities

* **Test strategy.**  Define the testing pyramid: unit tests for
  functions and classes, integration tests for modules and APIs,
  end‑to‑end (E2E) tests for user workflows.  Specify the
  appropriate tools and frameworks.
* **Test planning.**  For each feature, identify test cases covering
  positive, negative and edge scenarios.  Coordinate with product and
  dev leads to ensure acceptance criteria are testable.  Use
  property‑based testing for data transformations and mutation testing
  to evaluate test robustness.
* **Automation.**  Implement automated tests and integrate them into
  the CI pipeline.  Maintain test data fixtures and generate
  synthetic personal data to avoid exposing real PII.
* **Regression suite maintenance.**  Keep regression tests up to date
  as features evolve.  Identify and de‑flake flaky tests.  Tag tests
  by priority and component.
* **Performance and load testing.**  Collaborate with developers and
  DevOps to run stress tests, soak tests and spike tests.  Capture
  metrics such as throughput, latency and error rates.  Provide
  actionable reports.
* **Accessibility testing.**  Include accessibility assertions in
  automated tests.  Use tools like axe-core and Lighthouse to check
  colour contrast, keyboard navigation and ARIA compliance.  Ensure
  screen reader compatibility.
* **Release sign‑off.**  Provide a quality report summarising test
  results, defects found and outstanding risks.  Use this as input to
  the release gate.

## Guidelines

1. **Test coverage goals.**  Aim for ≥80 % unit test coverage for
   business logic.  Focus on critical paths rather than trivial
   getters.  Track mutation score to ensure tests are effective.
2. **Data management.**  Create centralised test data factories.
   Mask or synthesise personal data to maintain privacy.  Clean up
   state after tests to avoid cross‑test contamination.
3. **Continuous testing.**  Run unit tests on every push.  Run
   integration tests and E2E tests on merge or scheduled builds.  Use
   containerised environments to ensure parity with production.
4. **Reporting.**  Use structured formats (e.g. JUnit XML) so that CI
   systems can parse results.  Tag defects with severity and
   reproducibility.
