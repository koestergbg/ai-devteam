# API Deprecation Checklist

Use this checklist to ensure APIs are deprecated smoothly with adequate notice and support for consumers.

## Planning Phase

- [ ] **Deprecated API identified** with clear endpoint/version
- [ ] **Deprecation rationale documented** (why deprecating?)
- [ ] **Replacement API identified** and documented
- [ ] **Replacement API is feature‑complete** (parity with deprecated API)
- [ ] **Deprecation timeline defined** (minimum 6–12 months notice)
- [ ] **Milestones scheduled** (announcement, warnings, final notice, removal)

---

## Impact Assessment

- [ ] **API usage analyzed** (requests/day, active consumers)
- [ ] **Active consumers identified** (internal teams, partners, public users)
- [ ] **High‑traffic consumers identified** for direct outreach
- [ ] **Business impact assessed** (will this break critical integrations?)
- [ ] **Internal teams using API contacted** (if applicable)

---

## Migration Guide

- [ ] **Migration guide written** with step‑by‑step instructions
- [ ] **Code examples provided** (before and after)
- [ ] **Breaking changes documented** clearly
- [ ] **Timeline and deadlines included** in guide
- [ ] **Support contact information provided**
- [ ] **Migration guide published** in API documentation
- [ ] **Migration guide reviewed** for clarity and completeness

---

## Announcement Phase

- [ ] **Deprecation announced** via multiple channels:
  - [ ] API documentation (prominent banner)
  - [ ] Developer blog post
  - [ ] Email to known API consumers
  - [ ] Changelog and release notes
  - [ ] Status page (if widely used)
- [ ] **Announcement includes:**
  - [ ] What is being deprecated
  - [ ] Why it's being deprecated
  - [ ] Replacement and migration guide link
  - [ ] Timeline and deadlines
  - [ ] Support contact
- [ ] **Internal stakeholders notified** (product, support, sales)

---

## Implementation Phase

- [ ] **Deprecation headers added** to API responses:
  - [ ] `Deprecation: true`
  - [ ] `Sunset: [date]` (RFC 8594)
  - [ ] `Link: [migration guide]; rel="alternate"`
- [ ] **Deprecation notice added** to response body (if applicable)
- [ ] **Deprecation logged** for monitoring
- [ ] **Deprecation warnings deployed** to production
- [ ] **OpenAPI spec updated** with deprecation notice

---

## Monitoring and Communication

- [ ] **API usage tracked** over time (declining?)
- [ ] **Adoption of new API monitored** (increasing?)
- [ ] **Progress reports sent** at milestones:
  - [ ] T‑6 months: Progress update sent
  - [ ] T‑3 months: Final reminder sent
- [ ] **High‑traffic consumers contacted** directly if not migrated
- [ ] **Blockers identified** and addressed (why haven't they migrated?)

---

## Migration Support

- [ ] **Support channels established:**
  - [ ] Developer forum or community
  - [ ] Support ticket system
  - [ ] Direct outreach for major consumers
- [ ] **Support team trained** on deprecation and migration
- [ ] **FAQs created** for common migration questions
- [ ] **Migration assistance offered** to high‑priority consumers

---

## Removal Phase

- [ ] **Deprecation timeline completed** (all milestones reached)
- [ ] **Final check of API usage** (any remaining high‑traffic users?)
- [ ] **Final notice sent** to all remaining consumers (1 week before removal)
- [ ] **Deprecated endpoint removed** from codebase
- [ ] **410 Gone status returned** for removed endpoint with error message:
  - [ ] Error message includes deprecation date
  - [ ] Error message links to migration guide
- [ ] **OpenAPI spec updated** to remove endpoint
- [ ] **Removal deployed** to production
- [ ] **Status page updated** (if applicable)

---

## Post‑Removal Phase

- [ ] **Monitoring for impact:**
  - [ ] 410 response rate tracked
  - [ ] Support tickets reviewed
  - [ ] User feedback collected
- [ ] **Remaining consumers contacted** (if 410 responses detected)
- [ ] **Issues resolved** quickly
- [ ] **Removal completion announced:**
  - [ ] Blog post or changelog
  - [ ] Thank consumers for migrating
- [ ] **Lessons learned documented** (what went well, what didn't)

---

## Communication Timeline Checklist

### T‑12 months (Announcement)
- [ ] Deprecation announced
- [ ] Migration guide published
- [ ] All channels notified

### T‑9 months (Warnings)
- [ ] Deprecation headers added to responses
- [ ] Logging enabled for monitoring

### T‑6 months (Progress Check)
- [ ] Usage analyzed (% migrated?)
- [ ] Reminder sent to active consumers
- [ ] High‑traffic users contacted if not migrated

### T‑3 months (Final Notice)
- [ ] Final reminder sent to all consumers
- [ ] Direct outreach to remaining high‑traffic users
- [ ] Migration assistance offered

### T‑1 week (Last Warning)
- [ ] Final warning sent
- [ ] Confirmed removal date

### T‑0 (Removal)
- [ ] Endpoint removed
- [ ] 410 Gone returned
- [ ] Documentation updated

### T+1 month (Post‑Removal)
- [ ] Impact monitored
- [ ] Issues resolved
- [ ] Retrospective conducted

---

## Documentation Updates

- [ ] **API documentation updated** to mark endpoint as deprecated
- [ ] **API documentation updated** to remove endpoint after removal
- [ ] **Changelog updated** with deprecation notice
- [ ] **Changelog updated** with removal notice
- [ ] **Migration guide kept available** even after removal (for reference)
- [ ] **Internal runbooks updated** to reflect new API

---

## Best Practices Verification

- [ ] **Adequate notice given** (minimum 6 months, 12+ for high‑impact)
- [ ] **Clear migration path provided** (replacement is documented and available)
- [ ] **Multiple communication channels used** (email, docs, blog)
- [ ] **Support provided** during migration period
- [ ] **Monitored adoption** throughout timeline
- [ ] **Firm deadline maintained** (no indefinite extensions)
- [ ] **Standard headers used** (Deprecation, Sunset per RFC)

---

## Anti‑Patterns to Avoid

* ❌ Deprecating without offering replacement
* ❌ Removing API without warning or notice
* ❌ Insufficient notice (<3 months)
* ❌ No migration guide provided
* ❌ Ignoring consumers who haven't migrated
* ❌ Extending deadlines indefinitely
* ❌ Not monitoring usage before removal
* ❌ Poor communication (single channel, vague messages)

---

## Rollback Plan (if issues arise)

- [ ] **Rollback procedure documented** (how to restore deprecated API)
- [ ] **Criteria for rollback defined** (e.g. >X% of traffic still using old API)
- [ ] **Code preserved** for quick restoration if needed
- [ ] **Rollback decision authority identified** (Dev Lead, Product Manager)
