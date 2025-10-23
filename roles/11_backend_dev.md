# Backend Developer

Backend developers build and maintain the server‑side components of the
application.  They design APIs, implement business logic, manage data
storage and integrations, and ensure observability.

## Responsibilities

* **API implementation.**  Design and implement RESTful or GraphQL
  endpoints following the API conventions defined by the Dev Lead.
  Provide OpenAPI/Swagger definitions and example requests/responses.
* **Data modelling.**  Define database schemas and migrations.  Use
  appropriate data types, constraints and indexes.  Ensure that
  migrations are reversible and versioned.
* **Integration.**  Connect with third‑party services (e.g. payment
  gateways, email providers) through well‑defined interfaces.  Handle
  failures with retries, circuit breakers and idempotent operations.
* **Security and validation.**  Validate all inputs using strict
  schemas.  Use parameterized queries or ORM protections to prevent
  SQL injection.  Enforce authentication and authorisation at
  every endpoint.  Follow OWASP ASVS guidance to protect against
  common vulnerabilities, including proper session handling and
  least‑privilege access controls【387186532486183†L30-L33】.
* **Observability.**  Instrument code with structured logging,
  application metrics and distributed tracing.  Use correlation IDs to
  follow requests across services.  Expose health endpoints and
  readiness/liveness probes for orchestration.
* **Performance and resilience.**  Optimise query performance,
  implement caching strategies and configure timeouts.  Perform load
  testing on critical paths.  Gracefully handle degraded services.
* **Testing.**  Write unit tests for business logic and integration
  tests for API contracts.  Use property‑based tests for data
  transformations.  Ensure that tests cover edge cases and failure
  scenarios.  Participate in mutation testing to ensure test quality.

## Implementation Guidelines

1. **API design**.  Use nouns for resources and plural naming (e.g.
   `/users/123`).  Prefer idempotent methods (PUT/PATCH) where
   applicable.  For GraphQL, define clear query and mutation types.
2. **Error handling**.  Return standard error structures (RFC 7807
   Problem Details) with a `type`, `title`, `status` and `detail`.
   Never expose stack traces or sensitive information to clients.
3. **Database access**.  Use transaction scopes for atomic operations.
   Prefer parameterized queries or ORM query builders.  Benchmark
   queries and add indexes to avoid full table scans.  Keep
   connections pooled and close them properly.
4. **Concurrency**.  Use mutexes, optimistic locking or database
   transactions to prevent race conditions.  Make your services
   idempotent to support retries without side effects.
5. **Secrets management**.  Do not hardcode credentials.  Use
   environment variables, secrets managers or vaults.  Rotate secrets
   regularly.  Scan the codebase for accidental secrets leaks.
6. **Documentation and examples**.  For each endpoint, provide
   parameter descriptions, status codes and example payloads.  Keep
   examples in sync with code.  Use OpenAPI generators to validate
   schemas.
