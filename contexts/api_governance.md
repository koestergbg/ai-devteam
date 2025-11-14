# API Governance

API governance ensures consistency, reliability and maintainability of APIs throughout their lifecycle.  This document defines standards for API design, versioning, deprecation and documentation.

## API Design Principles

### RESTful API Standards

**Resource naming:**
* Use nouns, not verbs: `/users` not `/getUsers`
* Plural for collections: `/users`, `/orders`
* Singular for specific resource: `/users/123`
* Hierarchical relationships: `/users/123/orders`

**HTTP methods:**
* **GET:** Retrieve resource(s) (idempotent, no side effects)
* **POST:** Create new resource
* **PUT:** Replace entire resource (idempotent)
* **PATCH:** Partial update
* **DELETE:** Remove resource (idempotent)

**Status codes:**
* **2xx Success:** 200 OK, 201 Created, 204 No Content
* **3xx Redirection:** 301 Moved Permanently, 302 Found
* **4xx Client errors:** 400 Bad Request, 401 Unauthorized, 403 Forbidden, 404 Not Found, 429 Too Many Requests
* **5xx Server errors:** 500 Internal Server Error, 503 Service Unavailable

---

### GraphQL API Standards

**Schema design:**
* Use descriptive type names: `User`, `Order`, not `U`, `O`
* Document fields with descriptions
* Use nullable vs. non‑nullable thoughtfully
* Avoid deeply nested queries (limit depth to 5–7 levels)

**Queries vs. Mutations:**
* Queries are read‑only, idempotent
* Mutations modify data, return updated objects

**Error handling:**
* Use GraphQL errors array
* Include error codes and messages
* Avoid exposing stack traces to clients

---

## API Versioning

### Versioning Strategies

**1. URL versioning (recommended for simplicity):**
```
/v1/users
/v2/users
```

**2. Header versioning:**
```
GET /users
Accept: application/vnd.api+json; version=1
```

**3. Query parameter versioning:**
```
/users?version=1
```

---

### Semantic Versioning for APIs

* **MAJOR (v1 → v2):** Breaking changes
  * Removing endpoints or fields
  * Changing response structure
  * Changing authentication method
* **MINOR (v1.1 → v1.2):** Backward‑compatible additions
  * New endpoints
  * New optional query parameters
  * New response fields
* **PATCH (v1.1.0 → v1.1.1):** Bug fixes, no API changes

---

### Breaking vs. Non‑Breaking Changes

**Breaking changes (require new major version):**
* Removing or renaming endpoints, fields, parameters
* Changing field types (string → int)
* Requiring previously optional parameters
* Changing authentication mechanism
* Changing error response format

**Non‑breaking changes (safe to deploy):**
* Adding new endpoints
* Adding new optional parameters
* Adding new response fields (clients should ignore unknown fields)
* Deprecating (but not removing) endpoints with warnings

---

## API Lifecycle

### 1. Design Phase

* Draft OpenAPI (Swagger) or GraphQL schema
* Review with stakeholders (frontend, mobile, partners)
* Validate against API standards and design principles
* Document use cases and examples

---

### 2. Review Phase

* Dev Lead reviews for architectural fit
* Security Engineer reviews for security implications
* Backend Developer reviews for implementation feasibility
* Technical Writer reviews for clarity

---

### 3. Implementation Phase

* Implement endpoint with tests
* Generate OpenAPI spec automatically from code (if possible)
* Write integration tests and contract tests
* Document error codes and edge cases

---

### 4. Release Phase

* Deploy to staging, verify with clients
* Publish API documentation
* Announce availability to consumers
* Monitor adoption and error rates

---

### 5. Maintenance Phase

* Monitor usage metrics (requests/day, error rates)
* Respond to bugs and feature requests
* Plan enhancements (minor version updates)

---

### 6. Deprecation Phase

* Announce deprecation timeline (minimum 6–12 months notice)
* Add deprecation warnings to API responses
* Provide migration guide to new version
* Monitor usage to identify remaining clients
* Contact high‑traffic users directly

---

### 7. Retirement Phase

* Remove deprecated endpoints
* Return 410 Gone status for removed endpoints
* Update documentation to mark as retired

---

## API Documentation Standards

### Required Documentation

**For each endpoint:**
* **Purpose:** What does this endpoint do?
* **Authentication:** Required permissions or roles
* **Parameters:** Query params, path params, request body schema
* **Response:** Success response schema, status codes
* **Errors:** Possible error codes and meanings
* **Examples:** Request and response examples
* **Rate limits:** Throttling rules
* **Deprecation status:** If deprecated, when it will be removed

---

### OpenAPI (Swagger) Specification

Use OpenAPI 3.x for RESTful APIs:
```yaml
openapi: 3.0.0
info:
  title: User API
  version: 1.0.0
paths:
  /users:
    get:
      summary: List users
      parameters:
        - name: limit
          in: query
          schema:
            type: integer
            default: 20
      responses:
        '200':
          description: Successful response
          content:
            application/json:
              schema:
                type: array
                items:
                  $ref: '#/components/schemas/User'
components:
  schemas:
    User:
      type: object
      properties:
        id:
          type: string
        name:
          type: string
        email:
          type: string
```

**Benefits:**
* Auto‑generated documentation
* Client SDK generation
* API validation
* Contract testing

---

## Error Response Format

Use RFC 7807 Problem Details:

```json
{
  "type": "https://api.example.com/errors/insufficient-funds",
  "title": "Insufficient Funds",
  "status": 400,
  "detail": "Account balance is $50, but transaction requires $100.",
  "instance": "/transactions/abc123",
  "trace_id": "xyz789"
}
```

**Fields:**
* **type:** URI identifying the error type
* **title:** Short, human‑readable summary
* **status:** HTTP status code
* **detail:** Explanation specific to this occurrence
* **instance:** URI identifying this specific error occurrence
* **trace_id (optional):** For debugging and support

---

## Rate Limiting

### Why Rate Limit?

* Prevent abuse and DoS attacks
* Ensure fair resource allocation
* Protect backend systems from overload

---

### Rate Limiting Strategies

* **Per user/API key:** 1,000 requests/hour per user
* **Per IP:** 100 requests/minute per IP
* **Per endpoint:** Expensive endpoints have lower limits
* **Tiered limits:** Free tier 100/hour, paid tier 10,000/hour

---

### Rate Limit Headers

Return rate limit information in response headers:
```
X-RateLimit-Limit: 1000
X-RateLimit-Remaining: 742
X-RateLimit-Reset: 1609459200
```

When limit exceeded, return **429 Too Many Requests** with:
```
Retry-After: 3600
```

---

## Pagination

### Offset‑Based Pagination

```
GET /users?offset=20&limit=10
```

**Response:**
```json
{
  "data": [...],
  "pagination": {
    "offset": 20,
    "limit": 10,
    "total": 150
  }
}
```

**Pros:** Simple, familiar
**Cons:** Inefficient for large datasets, results shift if data changes

---

### Cursor‑Based Pagination

```
GET /users?cursor=abc123&limit=10
```

**Response:**
```json
{
  "data": [...],
  "pagination": {
    "next_cursor": "def456",
    "has_more": true
  }
}
```

**Pros:** Efficient, consistent even with data changes
**Cons:** Can't jump to arbitrary page

---

## API Security

* **Authentication:** API keys, OAuth 2.0, JWT
* **Authorization:** Role‑based access control (RBAC)
* **Input validation:** Validate all parameters and payloads
* **HTTPS only:** Reject HTTP requests
* **CORS:** Configure allowed origins appropriately
* **Rate limiting:** Prevent abuse
* **Secrets:** Never expose API keys or tokens in responses

See also: `/ai/checklists/security_owasp_asvs_min.md`

---

## API Deprecation Process

### Timeline

1. **T‑12 months:** Announce deprecation
   * Add deprecation warning to API responses: `Deprecated: true`
   * Update documentation with deprecation notice
   * Publish migration guide to new version

2. **T‑6 months:** Increase warnings
   * Send emails to active API consumers
   * Add prominent warnings in documentation
   * Monitor usage to identify stragglers

3. **T‑3 months:** Final notice
   * Contact remaining high‑traffic users individually
   * Offer migration assistance if needed

4. **T‑0:** Retirement
   * Remove endpoint
   * Return 410 Gone for requests to old endpoint
   * Redirect to documentation explaining migration

---

## Best Practices

* **Design APIs for clients, not convenience:** Think about consumer experience
* **Version from day one:** Even v1 needs versioning for future compatibility
* **Document extensively:** Comprehensive docs reduce support burden
* **Idempotency for mutations:** POST/PUT/PATCH should be safe to retry
* **Consistent error format:** Use RFC 7807 across all endpoints
* **Monitor API usage:** Track adoption, errors, latency
* **Automated testing:** Contract tests ensure compatibility

---

## Anti‑Patterns

* ❌ Breaking changes without version bump
* ❌ Inconsistent naming (some endpoints camelCase, others snake_case)
* ❌ Returning 200 OK with error in body (use proper status codes)
* ❌ No rate limiting (vulnerable to abuse)
* ❌ Pagination returning entire dataset (scalability issue)
* ❌ Deprecating APIs without migration guide
* ❌ Exposing internal implementation details (database IDs, stack traces)

---

## Checklist for API Quality

- [ ] OpenAPI or GraphQL schema documented
- [ ] Versioning strategy chosen and implemented
- [ ] Authentication and authorization enforced
- [ ] Input validation on all parameters
- [ ] Consistent error response format (RFC 7807)
- [ ] Rate limiting configured
- [ ] Pagination implemented for collections
- [ ] HTTPS enforced
- [ ] CORS configured appropriately
- [ ] Deprecation policy defined
- [ ] Monitoring and alerting set up
- [ ] Client examples provided
