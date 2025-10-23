# Tech Stack

Define the technologies used in this project.  Populate this file
based on your current stack so that AI agents can tailor their
recommendations.

## Languages & Frameworks

- **Backend:** e.g. Node.js 20 with Express, Python 3.12 with
  FastAPI, Java 17 with Spring Boot.
- **Frontend:** e.g. TypeScript with React 18, Next.js 14, or
  Vue 3.  CSS with Tailwind or styled‑components.
- **Mobile:** e.g. React Native 0.74 or Flutter 3.3.

## Databases

- **Relational:** e.g. PostgreSQL 16 (primary), MySQL 8 for legacy
  systems.
- **NoSQL:** e.g. MongoDB 7 for unstructured data, Redis 7 for
  caching.

## Tooling

- **CI/CD:** GitHub Actions, GitLab CI or Jenkins.  Use
  containerised runners.
- **Testing:** Jest, Vitest, Pytest, Playwright.  Mutation testing
  with Stryker or Mutmut.
- **Static analysis:** ESLint/TSLint, Flake8, Semgrep.
- **Security scanning:** Trivy, gitleaks, Snyk or Dependabot.
- **Infrastructure:** Docker, Kubernetes, Terraform.
- **Observability:** Prometheus, Grafana, OpenTelemetry, Sentry.

## Policies

* Keep versions up to date and specify minimum supported versions.
* Document any deviations from standard setups (e.g. custom
  configurations, patched dependencies).

## Examples

The following examples show how a complete tech stack could be
specified.  Adapt them to your own projects.

### Example 1 – Node.js & React

- **Backend:** Node.js 20 with Express and TypeORM.  Uses PostgreSQL
  for persistent storage and Redis for caching.  Dockerised for
  deployment on Kubernetes.
- **Frontend:** React 18 with Next.js for server‑side rendering,
  Tailwind CSS for styling and SWR for data fetching.  Deployed
  using Vercel.
- **Testing:** Jest for unit tests, Playwright for E2E tests.  Code
  quality enforced via ESLint and Prettier.
- **CI/CD:** GitHub Actions: install dependencies, run lint & tests,
  build Docker image, scan with Trivy & Semgrep and deploy to
  Kubernetes.  Helm charts manage configuration.

### Example 2 – Python & Django

- **Backend:** Python 3.12 using Django 4.2 with Django REST
  Framework for APIs.  PostgreSQL for data, Celery with Redis for
  background jobs.
- **Frontend:** A separate React application or Django templates.  Use
  Tailwind CSS for styling.
- **Testing:** Pytest for unit/integration tests with coverage.  Use
  Hypothesis for property‑based testing.  End‑to‑end tests via
  Selenium.
- **CI/CD:** GitLab CI: run lint (flake8, black), tests, SAST,
  dependency scanning, build Docker images and deploy to AWS ECS.

### Example 3 – Java & Spring Boot

- **Backend:** Java 17 with Spring Boot 3.  Build with Maven and
  package as a fat jar.  Use Hibernate with MySQL.  Deployed on
  Kubernetes.  Use Keycloak for authentication.
- **Frontend:** Angular 17 with Material Design.  Use ngrx for
  state management.
- **Testing:** JUnit 5 for unit tests, Testcontainers for
  integration tests, Cucumber for BDD.  E2E testing with Cypress.
- **CI/CD:** Jenkins pipeline: checkout, build, run tests,
  generate JaCoCo reports, run OWASP Dependency Check, build Docker
  image and deploy using Argo CD.
