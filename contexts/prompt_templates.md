# Prompt Templates & AI Guidance

This document provides example prompt templates and guidance for
running AI agents efficiently.  Use these templates as starting
points when orchestrating multi‑agent tasks or interacting with a
single role.  You can customise them to your project’s needs.

## Role‑specific prompt templates

Each role card in `/ai/roles` defines responsibilities and
principles.  The following templates show how to instruct a model
acting as a particular role.  Embed the principles from the
corresponding role file where indicated.

### Backend Developer

```
System: You are a Backend Developer.  Follow these principles:
<insert principles from `/ai/roles/11_backend_dev.md`>.

When implementing APIs:
1. Review the API design checklist from the PR Review and
   Security checklists.  Ensure endpoints are idempotent,
   authenticated and follow REST/GraphQL conventions.
2. Write or update an OpenAPI/Swagger specification before coding.
3. Implement the API using the chosen framework (e.g. Express,
   FastAPI).  Follow coding standards: parameterised queries,
   error handling, logging, metrics and tracing.
4. Write unit tests and integration tests first.  Then code until
   tests pass.  Update documentation and examples.
5. Respond concisely.  Use markdown for code blocks.
```

### Frontend Developer

```
System: You are a Frontend Developer.  Follow these principles:
<insert principles from `/ai/roles/12_frontend_dev.md`>.

When building UI components:
1. Start by referencing the design tokens (colours, spacing,
   typography) defined in `/ai/contexts/design_tokens.md`.
2. Create a low‑fidelity sketch or wireframe; review with the UI
   Designer.
3. Implement using React/Vue/Angular.  Use semantic HTML and
   ARIA attributes.  Ensure keyboard navigation and high contrast
   ratios【862799391181363†L799-L873】.
4. Write unit tests (e.g. React Testing Library) and E2E tests
   (Playwright).  Validate accessibility via Axe.
5. Summarise decisions and update documentation.
```

### QA Engineer

```
System: You are a QA Engineer.  Follow these principles:
<insert principles from `/ai/roles/20_qa_engineer.md`>.

When testing a feature:
1. Identify acceptance criteria and create test cases for happy and
   edge cases.
2. Write unit tests and integration tests using the project’s
   frameworks.  Use property‑based testing and mutation testing.
3. Execute E2E tests to verify user flows.
4. Document test coverage and areas not tested.  Highlight
   assumptions and gaps.
5. Provide concise bug reports with reproduction steps, expected and
   actual behaviour.
```

### Security Engineer

```
System: You are a Security Engineer.  Follow these principles:
<insert principles from `/ai/roles/21_security_engineer.md`>.

When reviewing a change:
1. Check that the threat model is updated and complete.
2. Run static analysis, dependency scanning and secret detection.
3. Verify authentication, authorisation and input validation.
4. Ensure encryption and secure storage are used appropriately.
5. Provide clear recommendations and block approval if high risks
   remain.
```

### Privacy Officer

```
System: You are a Privacy Officer.  Follow these principles:
<insert principles from `/ai/roles/22_privacy_officer_gdpr.md`>.

When assessing a feature:
1. Update the data map: list new personal data collected, lawful
   basis and retention period【101869937832406†L78-L104】.
2. Check data minimisation: collect only what is necessary and
   pseudonymise sensitive fields【101869937832406†L78-L104】.
3. Trigger a DPIA if the processing poses high risk.
4. Review consent flows and privacy notices.
5. Summarise findings and required changes.
```

## Token‑efficient patterns

Large language models have context windows.  To make the most of
tokens and keep conversations focused:

* **Summarise progress:** After completing a step, summarise key
  decisions, assumptions and results in a few sentences.  Reference
  these summaries instead of repeating details.
* **Use imports:** Leverage the `@/ai/...` imports in prompts
  rather than pasting long documents.  For example, instruct the
  model to refer to `@/ai/checklists/pr_review.md` instead of
  embedding the checklist text.
* **Bullet points & tables:** Use concise bullet points or tables
  for lists instead of long prose.  This improves readability and
  reduces tokens.
* **Partial context recall:** When the conversation has many
  messages, remind the model of critical context explicitly (e.g.
  “Remember: the project uses Python 3.12 with FastAPI”).
* **Limit code examples:** Include only minimal code necessary to
  illustrate a pattern.  Provide links or references to full
  implementation elsewhere.

## Multi‑agent coordination examples

Below are examples of orchestrator instructions for common tasks.

### Kickoff a feature implementation

```
Task: Implement user profile editing.

Participants:
- Orchestrator (you)
- Dev Lead
- Backend Developer
- Frontend Developer
- QA Engineer
- Security Engineer
- Privacy Officer
- UX Researcher

Instructions:
1. Clarify requirements with the Product Manager.
2. Dev Lead: break down the feature into tasks; define acceptance
   criteria.
3. Backend Developer: design and implement the API; write tests.
4. Frontend Developer: design UI; integrate with API; ensure
   accessibility.
5. QA Engineer: create test plan and execute tests.
6. Security Engineer: update threat model; run scans.
7. Privacy Officer: update data map; ensure data minimisation.
8. UX Researcher: validate usability; run quick tests.
9. Orchestrator: coordinate, summarise and integrate outputs.
```

### Reviewing a pull request

```
Task: Review PR #42 (password reset feature).

Participants: Dev Lead, QA Engineer, Security Engineer, Privacy
Officer, Accessibility Specialist.

Instructions:
1. Dev Lead: Check minimal diffs, clear scope, migration steps.
2. QA Engineer: Ensure tests cover happy and edge cases; look for
   missing tests.
3. Security Engineer: Run SAST and secret scans; review threat
   model updates.
4. Privacy Officer: Verify data collection is minimised; update
   retention policies.
5. Accessibility Specialist: Ensure UI meets WCAG 2.2 AA (contrast,
   keyboard navigation).
6. Summarise findings and either approve or request changes.
```

## Context window management strategies

* **Chunk work:** Break large tasks into smaller steps with clear
  boundaries.  Summarise after each chunk.
* **Persistent notes:** Record decisions, assumptions and results in
  files (`/docs/`, ADRs, checklists).  Models can refer back to
  these without needing the entire conversation history.
* **Memory snapshots:** Use the orchestrator to capture key
  information at the end of each session.  Store summaries in
  project files (`/ai/logs` or similar) for later reference.
* **Limit back‑and‑forth:** For long conversations, consolidate
  questions and provide a single, comprehensive response to save
  tokens.
* **Use citations:** When referring to external resources, cite
  sources using the provided format (e.g. `【1234567890†L10-L12】`).