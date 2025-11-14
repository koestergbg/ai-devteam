# Postmortem Workflow

The postmortem process ensures that teams learn from incidents without blame, identify systemic improvements and prevent recurrence.  This workflow guides facilitators through conducting effective postmortems.

## Purpose

* **Learn from incidents** by understanding root causes and contributing factors
* **Identify systemic improvements** to prevent similar incidents
* **Share knowledge** across the organization
* **Build a culture of continuous improvement and psychological safety**

Postmortems are **blameless**.  The focus is on systems, processes and tooling, not individual mistakes.  People make mistakes; good systems prevent mistakes from becoming incidents.

## When to Conduct a Postmortem

* **Always:** P0 and P1 incidents
* **Usually:** P2 incidents with significant impact or novel failure modes
* **Sometimes:** Near‑misses or close calls that could have been major incidents
* **Optional:** P3 incidents with valuable learning opportunities

## Workflow Steps

### 1. Schedule the Postmortem

**Timing:**
* Schedule within **24–48 hours** after incident resolution while details are fresh
* Allow enough time for participants to gather data but not so long that memories fade

**Duration:**
* **60 minutes** for most incidents
* **90 minutes** for complex or high‑severity incidents

**Participants:**
* Incident Commander
* Technical Lead and responders who investigated and resolved the incident
* On‑call engineers who were paged
* Representatives from affected teams
* SRE, DevOps or platform engineers (if relevant)
* Optional: Product managers, customer support representatives

### 2. Prepare the Postmortem Document

**Postmortem owner** (usually Incident Commander) creates a document before the meeting with:

**Incident Summary:**
* Title and unique ID
* Severity and duration (start time to full resolution)
* User impact (number of affected users, regions, services)
* Responders involved

**Timeline:**
* Chronological list of key events, actions and decisions
* Include timestamps, monitoring data, alerts fired, deployments and mitigations attempted
* Use incident notes from the Scribe as the primary source

**Preliminary Root Cause:**
* Initial hypothesis about what went wrong (to be validated in the meeting)

**Questions to Answer:**
* What was the trigger?  What was the underlying cause?
* Why didn't monitoring catch it earlier?
* Why did mitigation take as long as it did?
* What went well during the response?

### 3. Facilitate the Postmortem Meeting

**Facilitator** (often the Incident Commander or SRE) guides the discussion:

#### A. Set the Tone (5 minutes)
* Reinforce that the postmortem is **blameless**
* Focus is on systems and process, not individuals
* Everyone's input is valuable; encourage open discussion
* Goal is learning and improvement, not punishment

#### B. Review the Timeline (15 minutes)
* Walk through the incident timeline chronologically
* Pause at key decision points and ask: "What information did we have at this time?  Why did we choose this action?"
* Fill in gaps, correct inaccuracies, add missing context

#### C. Root Cause Analysis (20 minutes)
* Use the **5 Whys** technique to dig deeper:
  * "The API returned 500 errors."  Why?
  * "The database connection pool was exhausted."  Why?
  * "Traffic spiked 10x above normal."  Why?
  * "A marketing campaign launched without coordination."  Why?
  * "No process exists for notifying engineering of campaigns."  ← Root cause

* Identify **contributing factors** (multiple causes often combine to create incidents):
  * Technical issues (bugs, configuration errors, capacity limits)
  * Process gaps (missing runbooks, unclear escalation paths)
  * Human factors (miscommunication, time pressure, insufficient training)
  * Organizational issues (lack of resources, competing priorities)

#### D. What Went Well (10 minutes)
* Recognize effective actions during incident response
* Examples: fast rollback, clear communication, good monitoring that enabled quick diagnosis
* Reinforce positive behaviours and effective processes

#### E. What Could Be Improved (10 minutes)
* Brainstorm improvements to prevent recurrence and improve response
* Categories:
  * **Detection:** Faster alerting, better monitoring
  * **Mitigation:** Automated rollback, feature flags, runbooks
  * **Prevention:** Input validation, rate limiting, capacity planning
  * **Process:** Communication templates, escalation procedures, training

#### F. Action Items (10 minutes)
* Convert improvements into specific, actionable tasks
* Assign an **owner** to each action item
* Set a **deadline** (realistic but prompt)
* Prioritize: Which actions prevent recurrence?  Which improve response?

**Example action items:**
* [ ] **Owner: Backend Dev** – Add rate limiting to API endpoint (by Friday)
* [ ] **Owner: SRE** – Create alert for connection pool exhaustion (by end of week)
* [ ] **Owner: Product Manager** – Establish process for notifying engineering of marketing campaigns (by end of month)

### 4. Publish and Share the Postmortem

**Postmortem owner:**
* Finalize the postmortem document based on meeting discussion
* Share widely: engineering, product, support, leadership
* Store in a searchable repository (wiki, shared drive) with other postmortems
* Present highlights at team meetings or engineering all‑hands

**Benefits of sharing:**
* Other teams learn from the incident
* Patterns become visible (e.g. repeated capacity issues)
* Transparency builds trust

### 5. Track Action Items to Completion

**Incident Commander or SRE:**
* Follow up on action items weekly
* Update status in the postmortem document
* Escalate if action items are blocked or delayed
* Close action items only when verified complete

**Celebrate completion:**
* When action items are finished, acknowledge the work
* Verify that the same incident would not happen again (or would be caught earlier)

## Postmortem Document Template

```markdown
# Postmortem: [Incident Title]

**Incident ID:** INC‑YYYY‑NNNN
**Severity:** P0 / P1 / P2
**Date:** YYYY‑MM‑DD
**Duration:** HH:MM (detection to resolution)
**Impact:** [e.g. 15% of users unable to log in for 45 minutes]
**Responders:** [Names and roles]

---

## Summary
[2–3 sentence summary of what happened and how it was resolved]

## Timeline
| Time (UTC) | Event |
|------------|-------|
| 14:23      | Monitoring alert: API error rate spike |
| 14:25      | Incident declared, team paged |
| 14:30      | Identified database connection pool exhaustion |
| 14:35      | Rolled back recent deployment |
| 14:40      | Service restored, monitoring normal |
| 15:00      | Incident closed after stability verification |

## Root Cause
[Detailed explanation using 5 Whys or similar analysis]

## Contributing Factors
* [Factor 1: e.g. Missing connection pool monitoring]
* [Factor 2: e.g. Deployment during peak traffic hours]
* [Factor 3: e.g. No automated rollback on error rate threshold]

## What Went Well
* Fast detection through monitoring alerts
* Clear communication in incident channel
* Effective rollback procedure

## What Could Be Improved
* Earlier detection (need better connection pool monitoring)
* Faster diagnosis (missing relevant logs)
* Prevention (capacity testing before deployment)

## Action Items
- [ ] **Owner:** Add connection pool metrics and alerts (Deadline: Nov 10)
- [ ] **Owner:** Document rollback procedure in runbook (Deadline: Nov 8)
- [ ] **Owner:** Implement capacity testing in CI/CD (Deadline: Nov 20)

## Lessons Learned
[Key takeaways for future reference]
```

## Best Practices

* **Psychological safety first.**  If people fear blame, they won't share honestly.  Protect team members from blame.
* **Focus on systems, not people.**  Humans make errors.  Good systems catch errors before they cause incidents.
* **5 Whys gets to root causes.**  Surface‑level explanations ("someone made a mistake") don't lead to improvements.  Dig deeper.
* **Celebrate good incident response.**  Recognize what went well to reinforce effective practices.
* **Action items must be specific and owned.**  "Improve monitoring" is too vague.  "Add alert for DB connection pool >80% by Nov 10 (owner: Alice)" is actionable.
* **Track action items to completion.**  Postmortems are only valuable if action items are completed.

## Warning Signs of Ineffective Postmortems

* Blame or finger‑pointing during the meeting
* Action items are generic or have no owners
* Postmortem documents never shared or reviewed
* Action items abandoned after a week
* Same incidents recurring because improvements weren't implemented
