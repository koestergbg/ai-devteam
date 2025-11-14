# Incident Response Checklist

Use this checklist during production incidents to ensure all critical steps are followed.

## Incident Detection & Declaration

- [ ] **Incident detected** via monitoring alert, user report or observation
- [ ] **Severity assessed** (P0, P1, P2, P3) based on user impact
- [ ] **Incident formally declared** to trigger response procedures
- [ ] **Incident channel created** (Slack, Teams) for coordination
- [ ] **Incident ID assigned** for tracking (e.g. INC‑2025‑001)

---

## Team Assembly

- [ ] **Incident Commander assigned** to lead response
- [ ] **Technical Lead assigned** (SRE, Dev Lead, or relevant engineer)
- [ ] **Communications Lead assigned** for stakeholder updates
- [ ] **Scribe assigned** to document timeline and actions
- [ ] **Relevant specialists paged** (Backend Dev, DBA, Security, etc.)
- [ ] **Roles clearly communicated** to all responders

---

## Initial Assessment

- [ ] **Symptoms documented:** What is failing? Error messages? Metrics?
- [ ] **Scope identified:** Which services, regions, users affected?
- [ ] **Recent changes reviewed:** Deployments, config changes, migrations in last 24h?
- [ ] **Monitoring dashboards reviewed** for anomalies
- [ ] **Logs examined** for error patterns

---

## Communication

- [ ] **Internal stakeholders notified** (leadership, product, support)
- [ ] **Status page updated** (if P0/P1 incident)
- [ ] **Initial ETA provided** (even if uncertain)
- [ ] **Communication cadence established** (updates every 15–30 min)
- [ ] **Customer communication sent** (if external users affected)

---

## Mitigation Actions

- [ ] **Mitigation strategy proposed** by Technical Lead
- [ ] **Mitigation approved** by Incident Commander
- [ ] **Rollback attempted** (if recent deployment suspected)
- [ ] **Failover executed** (if availability issue)
- [ ] **Feature flag disabled** (if specific feature causing issue)
- [ ] **Hotfix applied** (if quick fix available)
- [ ] **Resources scaled** (if capacity issue)
- [ ] **Mitigation effectiveness verified** (metrics improving?)

---

## Resolution

- [ ] **Service restored** and user‑facing functionality working
- [ ] **Key metrics returned to normal** (error rate, latency, throughput)
- [ ] **Stability verified** by monitoring for 15–30 minutes
- [ ] **Incident declared resolved** by Incident Commander
- [ ] **Status page updated** with resolution notice

---

## Documentation

- [ ] **Timeline documented** by Scribe (timestamps, actions, decisions)
- [ ] **Root cause hypothesis documented** (preliminary, will be refined in postmortem)
- [ ] **Mitigation actions documented** with results
- [ ] **Communication log saved** (who was notified, when, what was said)
- [ ] **Incident log shared** with response team

---

## Postmortem Planning

- [ ] **Postmortem meeting scheduled** within 24–48 hours
- [ ] **Postmortem owner assigned** (usually Incident Commander)
- [ ] **Incident notes and timeline provided** to postmortem owner
- [ ] **Response team availability confirmed** for postmortem meeting

---

## Follow‑Up

- [ ] **Thank you sent** to response team
- [ ] **Lessons learned captured** (what went well, what needs improvement)
- [ ] **Immediate action items identified** (fixes to prevent recurrence)
- [ ] **Escalation to postmortem workflow** for detailed analysis

---

## Severity‑Specific Requirements

### P0 (Critical) Additional Requirements
- [ ] Executive leadership notified immediately
- [ ] All hands on deck (page all relevant engineers)
- [ ] External communication within 15 minutes
- [ ] Status updates every 15 minutes

### P1 (High) Additional Requirements
- [ ] Leadership notified within 30 minutes
- [ ] Page on‑call team
- [ ] External communication within 30 minutes (if user‑facing)
- [ ] Status updates every 30 minutes

### P2 (Medium)
- [ ] Notify relevant teams during business hours
- [ ] External communication if resolution >2 hours

### P3 (Low)
- [ ] Handle through normal support channels
- [ ] No external communication unless requested

---

## Warning Signs of Poor Incident Response

* No clear Incident Commander (chaos)
* Long gaps in communication (stakeholders in the dark)
* Multiple conflicting fixes attempted simultaneously
* Blame or finger‑pointing during active incident
* No documentation (postmortem will be impossible)
* Skipping postmortem (missing learning opportunity)
