# Quick Start Guide

This guide provides a five‑minute overview to help you start using
the AI team pack effectively.  It explains the folder structure,
common workflows and troubleshooting tips.

## 1 – Understand the structure

The `/ai` directory contains:

- `/roles/`: Markdown files describing each role’s responsibilities and
  principles.
- `/checklists/`: Checklists for development, PR review, release,
  security, GDPR and UX.
- `/contexts/`: Technical context, coding standards, test strategy,
  threat model and data map templates, design tokens, accessibility
  policy, integration guides, quality metrics, prompt templates and
  this quick start.
- `/workflows/`: Step‑by‑step guides for triaging issues, implementing
  features, fixing bugs, writing RFCs, design and security reviews,
  and DPIAs.
- `claude.md` & `universal_system.md`: System prompts that import
  all of the above for use in Claude or other assistants.

## 2 – Kick off your first task

1. **Set up the project context:** Fill in `tech_stack.md` with
   details of your languages, frameworks and tools.  Use the
   example configurations for guidance.  Populate the data map and
   threat model templates as needed.
2. **Define the task:** Describe your feature or bug clearly.  Add
   acceptance criteria and link to relevant design docs or RFCs.
3. **Invoke the orchestrator:** Provide the task description and
   specify the roles involved.  The orchestrator will plan the
   workflow using the role cards and checklists.  Example:

   > Implement profile picture upload using the implement_feature
   > workflow with Backend Dev, Frontend Dev, QA, Security and
   > Privacy roles.

4. **Follow the workflow:** Each step should produce artefacts
   (tests, code, documentation).  Use the checklists to verify
   completeness.
5. **Open a pull request:** Once the feature is implemented, use
   the PR Review checklist to ensure quality.  Engage the reviewers
   specified in the workflow.

## 3 – Common usage patterns

- **Feature development:** Use the `implement_feature.md` workflow and
  `Prompt Templates` to instruct roles.  Always write tests first.
- **Bug fixes:** Follow `fix_bug.md` to reproduce, write a failing
  test, fix and verify.
- **Design or architecture changes:** Write an RFC using
  `write_rfc.md` and review with `design_review.md`.
- **Compliance checks:** Use `security_review.md` and
  `data_protection_impact_assessment.md` for features touching
  security or personal data.
- **Metrics tracking:** Update `quality_metrics.md` with your
  CI/CD metrics and review them regularly.

## 4 – Troubleshooting

- **Unclear requirements:** Clarify with stakeholders.  Use the
  Orchestrator to ask targeted questions and suggest assumptions.
- **Agent output is too verbose:** Use the token‑efficient patterns
  from `prompt_templates.md`.  Ask the agent to summarise.
- **Context window exceeded:** Summarise the conversation and store
  notes in files (e.g. `/docs/summary.md`).  Reload context by
  importing these files in prompts.
- **Missing or outdated context:** Keep the context files updated.
  If you change the tech stack or standards, update the relevant
  files so agents use the latest information.
- **Workflow confusion:** Refer back to the appropriate workflow
  document.  Each workflow lists the steps and roles involved.

## 5 – Next steps

After completing your first task:

- Review the role cards and customise them for your organisation.
- Expand the data map and threat model as new features are added.
- Add domain‑specific checklists or roles (e.g. FinTech,
  HealthTech) as needed.
- Continuously refine prompt templates and quick start instructions
  based on your experience.