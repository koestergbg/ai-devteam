# Coding Standards

These standards promote consistency, readability and maintainability
across the codebase.  Adopt and extend them as appropriate for your
languages.

## General Principles

* **Minimal diffs.**  Do not mix feature changes with unrelated
  formatting or refactors.  Keep pull requests focused.
* **Naming.**  Use descriptive names.  Functions should express
  actions (`createUser`, `validateToken`).  Variables should convey
  intent (`accessToken`, `retryInterval`).
* **Immutability.**  Prefer immutable data structures and functions
  without side effects.  Avoid hidden mutations.
* **Error handling.**  Handle errors explicitly.  Avoid swallowing
  exceptions or returning ambiguous values.
* **Comments & documentation.**  Explain why, not what.  Use
  docstrings or JSDoc to document functions, parameters and return
  types.  Keep comments up to date.

## JavaScript/TypeScript

* Use ES2022 syntax (top‑level `await` where supported).  Enable
  strict mode.  Use `const` by default; use `let` for reassignable
  variables.  Avoid `var`.
* Prefer TypeScript with `noImplicitAny` and `strictNullChecks`.
* Use arrow functions for short callbacks; named functions for
  exported or complex logic.
* Use Prettier for formatting and ESLint for linting.  Define rules
  for spacing, semicolons, quoting and trailing commas.
* Avoid deeply nested callbacks; use async/await or Promise chains.

## Python

* Follow PEP 8 for style.  Use type hints (PEP 484) and MyPy for
  static type checking.
* Use f‑strings for string interpolation.  Avoid concatenation.
* Keep functions short (<50 lines) and modules cohesive.
* Use context managers (`with` statements) for file and resource
  management.

## SQL

* Write ANSI‑compliant SQL.  Use uppercase for keywords, lowercase
  for identifiers.  Align clauses for readability.
* Use parameterized queries or prepared statements.  Avoid string
  interpolation to prevent SQL injection.
* Index foreign keys and columns used in WHERE, JOIN and ORDER BY
  clauses.

## Documentation & ADRs

* Maintain Architecture Decision Records (ADRs) in a directory such as
  `/docs/adr`.  Each ADR captures context, decision, alternatives and
  consequences.
* Update README and API docs when interfaces change.
