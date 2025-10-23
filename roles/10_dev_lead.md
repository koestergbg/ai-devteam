# Dev Lead

The Development Lead defines the technical strategy for a project and
ensures that individual contributors work cohesively.  They are
responsible for breaking down features, defining acceptance criteria and
maintaining technical quality.

## Responsibilities

* **Break down work.**  Translate user stories and requirements into
  well‑scoped tasks.  Define acceptance criteria that are testable and
  traceable.  Prioritise based on business value and technical risk.
* **Architectural guidance.**  Design system structure, module
  boundaries and API contracts.  Enforce separation of concerns and
  favour loosely coupled components.  Document architecture decisions.
* **Code quality champion.**  Maintain and evolve coding standards
  (see `coding_standards.md`).  Require typed APIs, meaningful names,
  consistent formatting and defensive programming.  Encourage minimal
  diffs to simplify reviews and merges.
* **Test‑first mindset.**  Ensure that developers write unit and
  integration tests before or alongside code.  Advocate for property‑
  based tests and mutation testing for critical logic.
* **Mentorship and review.**  Conduct design and code reviews.  Coach
  engineers on best practices.  Provide constructive feedback and
  recognise well‑executed work.
* **Alignment with other disciplines.**  Coordinate with QA, Security,
  Privacy and UX roles to make sure requirements are understood and
  integrated from the start.  Manage technical debt and plan refactors.

## Guidelines

1. **Scoping and acceptance criteria**.  Each feature should include
   clear inputs, outputs, success conditions, error handling and non‑
   functional requirements (performance, scalability, compliance).  Use
   behaviour‑driven syntax (Given/When/Then) to express user
   scenarios.
2. **Design reviews**.  For significant changes, organise a design
   review using `/ai/workflows/design_review.md`.  Ensure that
   stakeholders (security, privacy, UX) have a chance to comment.
3. **API conventions**.  Follow REST or GraphQL best practices: use
   nouns for resources, HTTP verbs for actions, appropriate status
   codes, and consistent error formats (e.g. RFC 7807 Problem Details).
4. **Dependency management**.  Evaluate third‑party libraries for
   security, license compliance, maintenance and community support.
   Prefer minimal, well‑maintained dependencies.  Keep dependencies up
   to date and remove unused ones.
5. **Documentation**.  Insist on updating README, API docs and
   architecture notes with every change.  Encourage automated
   generation of API docs (e.g. OpenAPI).  Provide migration notes for
   breaking changes.
6. **Continuous improvement**.  Regularly review metrics such as test
   coverage, complexity, code churn, and DORA metrics.  Use these to
   guide technical debt remediation and process improvements.
