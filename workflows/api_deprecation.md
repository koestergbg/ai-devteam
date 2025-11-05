# API Deprecation Workflow

Deprecating APIs requires careful planning and communication to avoid breaking integrations.  This workflow ensures a smooth transition for API consumers with adequate notice and support.

## Steps

### 1. Identify Deprecated API

**Dev Lead and Backend Developer:**
* Determine which API endpoint or version to deprecate
* Document reasons for deprecation:
  * Security issues
  * Better alternative available
  * No longer aligned with product direction
  * Performance or scalability concerns
* Identify the replacement (new endpoint, new version, alternative approach)

**Deliverable:** Deprecation proposal with justification and replacement

---

### 2. Assess Impact

**DevOps Engineer and Backend Developer:**
* Analyze API usage:
  * How many active consumers?
  * Request volume (requests/day)
  * Identify major consumers (internal teams, partners, public users)
* Check monitoring and logs for client patterns

**Product Manager:**
* Assess business impact:
  * Will this break critical integrations?
  * Are there paying customers using this API?
  * What is the cost of supporting vs. deprecating?

**Deliverable:** Impact assessment with consumer list and usage metrics

---

### 3. Define Deprecation Timeline

**Dev Lead, Product Manager, Orchestrator:**
* Set timeline based on impact:
  * **Low usage:** 3–6 months notice
  * **Moderate usage:** 6–12 months notice
  * **High usage or partners:** 12–24 months notice
* Define milestones:
  * **T‑12 months:** Deprecation announced
  * **T‑6 months:** Deprecation warnings in responses
  * **T‑3 months:** Final notice, direct outreach to remaining users
  * **T‑0:** API removed, return 410 Gone

**Deliverable:** Deprecation timeline with milestones

---

### 4. Write Migration Guide

**Technical Writer and Backend Developer:**
* Create migration guide covering:
  * Why the API is deprecated
  * What replaces it (new endpoint, new version)
  * Step‑by‑step migration instructions
  * Code examples (before and after)
  * Breaking changes and differences
  * Timeline and deadlines
  * Where to get help

**Deliverable:** Migration guide published in API documentation

---

### 5. Announce Deprecation

**Product Manager and Marketing Specialist (if external API):**
* Announce deprecation through multiple channels:
  * API documentation (prominent banner)
  * Developer blog post
  * Email to known API consumers
  * Changelog and release notes
  * Status page announcement (if widely used)
* Include:
  * What is being deprecated
  * Why it's being deprecated
  * Replacement and migration guide link
  * Timeline and deadlines
  * Support contact

**Deliverable:** Deprecation announcement published

---

### 6. Add Deprecation Warnings to API Responses

**Backend Developer:**
* Add deprecation headers to responses:
  ```
  Deprecation: true
  Sunset: Sat, 31 Dec 2025 23:59:59 GMT
  Link: <https://api.example.com/docs/migration>; rel="alternate"
  ```
* Add deprecation notice in response body (if applicable):
  ```json
  {
    "deprecated": true,
    "deprecation_date": "2025-12-31",
    "migration_guide": "https://api.example.com/docs/migration",
    "data": { ... }
  }
  ```
* Log deprecation warnings for monitoring

**Deliverable:** Deprecation warnings deployed

---

### 7. Monitor and Communicate

**DevOps Engineer:**
* Track API usage over time
* Identify consumers still using deprecated API
* Generate reports on adoption of new API

**Product Manager or Technical Writer:**
* Send progress updates:
  * T‑6 months: "50% of traffic has migrated"
  * T‑3 months: "Final reminder, API will be removed in 3 months"
* Reach out to high‑traffic consumers who haven't migrated:
  * Offer migration assistance
  * Understand blockers

**Deliverable:** Ongoing monitoring and communication

---

### 8. Provide Migration Support

**Backend Developer and Technical Writer:**
* Offer support channels:
  * Developer forum or community
  * Support tickets
  * Direct outreach for major consumers
* Answer migration questions
* Help troubleshoot issues with new API

**Deliverable:** Support provided to consumers during migration

---

### 9. Remove Deprecated API

**Backend Developer:**
* At end of deprecation period:
  * Remove deprecated endpoint code
  * Return **410 Gone** for requests to old endpoint:
    ```json
    {
      "error": "This API endpoint has been removed as of 2025-12-31.",
      "migration_guide": "https://api.example.com/docs/migration"
    }
    ```
  * Update OpenAPI spec to remove endpoint

**DevOps Engineer:**
* Deploy removal to production
* Monitor for impact (increased errors, support tickets)

**Deliverable:** Deprecated API removed

---

### 10. Post‑Removal Monitoring

**SRE and Backend Developer:**
* Monitor for:
  * Requests to removed endpoint (410 responses)
  * Increased support tickets
  * Negative feedback
* Respond to issues quickly

**Product Manager:**
* Communicate removal completion:
  * Blog post or changelog entry
  * Thank consumers for migrating

**Deliverable:** Post‑removal monitoring report

---

### 11. Document Lessons Learned

**Orchestrator facilitates retrospective:**
* What went well?
* What could be improved?
* How can we make future deprecations smoother?

**Technical Writer:**
* Update internal deprecation process documentation

**Deliverable:** Lessons learned documented

---

## Roles Involved

* **Dev Lead (10):** Decides what to deprecate, oversees process
* **Backend Developer (11):** Implements deprecation warnings, removes API
* **Product Manager (30):** Assesses business impact, communicates with users
* **Technical Writer (60):** Writes migration guide, announces deprecation
* **DevOps Engineer (23):** Monitors API usage, deploys changes
* **Marketing Specialist (42):** Communicates with external API consumers (if public API)
* **Orchestrator (00):** Coordinates workflow, ensures timeline is met

---

## Best Practices

* **Give ample notice:** Minimum 6 months, longer for high‑impact APIs
* **Provide a clear migration path:** Don't deprecate without offering an alternative
* **Communicate early and often:** Multiple channels, multiple reminders
* **Support consumers during migration:** Offer help, answer questions
* **Monitor adoption:** Track who has migrated and who hasn't
* **Be firm on deadlines:** Extensions undermine future deprecations
* **Use standard headers:** Deprecation and Sunset headers per RFC

---

## Anti‑Patterns

* ❌ Deprecating without announcing or providing alternative
* ❌ Removing APIs without warning (breaking consumers)
* ❌ Insufficient notice (<3 months for production APIs)
* ❌ No migration guide (forcing consumers to figure it out)
* ❌ Ignoring consumers who haven't migrated
* ❌ Extending deadlines indefinitely (sets bad precedent)
* ❌ Not monitoring usage before removal

---

## Deprecation Timeline Template

**For a deprecated API endpoint:**

| Milestone | Date | Actions |
|-----------|------|---------|
| **Announcement** | T‑12 months | Publish migration guide, announce via blog/email/docs |
| **Warnings added** | T‑9 months | Add deprecation headers to API responses |
| **Progress check** | T‑6 months | Review adoption, send reminder to remaining users |
| **Final notice** | T‑3 months | Email all remaining consumers, offer migration help |
| **Removal** | T‑0 | Remove endpoint, return 410 Gone |
| **Post‑removal** | T+1 month | Monitor, respond to issues, document lessons learned |

---

## Checklist for API Deprecation

- [ ] Deprecated API identified with clear justification
- [ ] Replacement API available and documented
- [ ] Impact assessment completed (usage metrics, consumer list)
- [ ] Deprecation timeline defined with milestones
- [ ] Migration guide written with code examples
- [ ] Deprecation announced through all relevant channels
- [ ] Deprecation warnings added to API responses
- [ ] API usage monitored over time
- [ ] High‑traffic consumers contacted directly
- [ ] Migration support provided
- [ ] Deprecated API removed on schedule
- [ ] Post‑removal monitoring conducted
- [ ] Lessons learned documented

---

## Communication Template

**Subject:** [Important] Deprecation of [API Endpoint/Version]

**Body:**

Dear [API Consumer],

We are deprecating the [API endpoint/version] as of [date].

**Why:** [Brief explanation]

**What to use instead:** [Replacement API]

**Timeline:**
* Today: Deprecation announced
* [T‑6 months]: Deprecation warnings in API responses
* [T‑3 months]: Final reminder
* [T‑0]: API removed

**Migration Guide:** [Link to detailed migration guide]

**Need Help?** Contact us at [support email]

Thank you for your understanding.

---

## Example: Deprecating v1 API

**Scenario:** Company is deprecating API v1 in favor of v2.

**Timeline:**
* **Jan 2025:** Announce v1 deprecation, v2 available
* **Apr 2025:** Add deprecation headers to v1 responses
* **Jul 2025:** 60% traffic migrated, send reminder
* **Oct 2025:** 85% migrated, final notice to remaining users
* **Jan 2026:** Remove v1, return 410 Gone

**Migration guide:** Side‑by‑side comparison of v1 and v2, code examples, list of breaking changes.

**Result:** Smooth migration with minimal disruption to consumers.
