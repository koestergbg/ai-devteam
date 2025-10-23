# GitHub Integration

This guide describes how our AI agents and workflows integrate with
GitHub to manage source control, pull requests and automation.

## Repositories and branch naming

- **Default branch:** `main` or `master` depending on project.  Keep
  it deployable at all times.
- **Feature branches:** Use the prefix `feat/` followed by the
  issue or ticket ID and a short description (e.g.
  `feat/1234-user-login`).
- **Bug‑fix branches:** Use `bugfix/` prefix (e.g.
  `bugfix/2345-crash-on-start`).
- **Hotfix branches:** Use `hotfix/` for emergency fixes on
  production.
- Avoid long‑running branches; rebase or merge often to reduce
  conflicts.

## Commit messages

Follow the **Conventional Commits** style:

```
<type>(<scope>): <short summary>

<body>

<footer>
```

Where `type` is one of `feat`, `fix`, `docs`, `style`, `refactor`,
`test`, `chore` and `scope` describes the affected module.  The
summary should be written in the imperative mood (e.g. “Add user
authentication”).

## Pull requests

- Use GitHub’s draft PR feature to indicate work in progress.
- Provide a **description** explaining the problem, solution and
  any side effects.  Link to issues or RFCs.
- Include a **test plan** describing how reviewers can verify the
  change.
- Paste results of running the relevant checklists (Definition of
  Done, PR Review, Security, GDPR, UX) in the PR description.
- Assign appropriate reviewers (Dev Lead, QA, Security, Privacy,
  UX/UI) and set labels (e.g. `security-review`, `needs-qa`).
- Enable **branch protection rules** to require passing CI checks,
  code review approvals and signed commits.

## Automation hooks

- **GitHub Actions:** Use workflows located in `.github/workflows`
  to run linting, tests, static analysis, SAST/DAST, SBOM
  generation and deployment.  The CI/CD context file provides
  details.
- **Status checks:** Gate merges until all required jobs complete
  successfully and review approvals are met.
- **Issue templates & forms:** Provide templates for bugs, feature
  requests and RFCs so contributors supply required information.

## Integrating AI roles

AI agents can read and write pull requests, leave review comments
and update issues through the GitHub API or via MCP connectors.  To
enable this:

1. **Authentication:** Provide a PAT or install a GitHub App with
   least privileges (read/write on code, issues and PRs).  Never
   expose tokens in code; use secret management.
2. **Context:** When instructing AI agents, supply the repository
   name, branch names and commit ranges they should operate on.
3. **Scope:** Limit automated actions to safe operations (creating
   branches, opening PRs, commenting).  Require human approval for
   merges, deletions or sensitive config changes.