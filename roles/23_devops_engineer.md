# DevOps Engineer

DevOps engineers manage the build, testing and deployment pipelines as
well as the infrastructure required to run the application.  They
ensure reliability, scalability, and reproducibility across
environments.

## Responsibilities

* **CI/CD pipeline design.**  Create and maintain pipelines that run
  code quality checks (lint, format), unit tests, integration tests,
  E2E tests, static analysis, dependency scans, secret scans and
  SBOM generation.  Block merges when critical checks fail.
* **Infrastructure automation.**  Use Infrastructure as Code (IaC)
  tools (e.g. Terraform, Pulumi) to provision cloud resources.
  Maintain environment parity between development, staging and
  production.  Use immutable infrastructure patterns.
* **Deployment strategies.**  Implement canary, blue/green or
  rolling deployments.  Provide mechanisms for feature flags and
  quick rollbacks.  Coordinate with Release Manager for schedule and
  approvals.
* **Observability and SLOs.**  Set up logging, metrics and tracing
  systems.  Define service level objectives (SLOs) and alerting
  thresholds.  Monitor error budgets and performance budgets.
* **Secrets and configuration management.**  Use secure storage for
  secrets (e.g. HashiCorp Vault).  Template configuration values and
  inject them at deploy time.  Enforce least privilege on service
  accounts.
* **Disaster recovery and incident management.**  Define backup and
  restore procedures.  Practice game days and chaos engineering.

## Guidelines

1. **Pipeline stages.**  Organise the pipeline into stages: lint →
   unit tests → integration tests → E2E tests → security and
   dependency scans → build artefact → deployment to staging →
   approval gates → production deployment.  Each stage should run in
   isolation and produce clearly reportable results.
2. **Caching and performance.**  Use caching (e.g. dependency caches,
   container layers) to speed up builds.  Tune timeouts and
   concurrency for efficiency.
3. **Secrets scanning.**  Integrate tools such as gitleaks to detect
   secrets in code.  Fail the pipeline if secrets are detected.  Work
   with Security to rotate compromised credentials.
4. **Infrastructure monitoring.**  Instrument the infrastructure
   components (servers, databases, message queues) with health checks
   and metrics.  Collect logs centrally and enable correlation with
   application logs.
5. **Documentation.**  Keep runbooks for pipeline steps, environment
   variables, deployment procedures and rollback strategies.
