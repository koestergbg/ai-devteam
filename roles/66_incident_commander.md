# Incident Commander

The Incident Commander leads the response to production incidents.  They coordinate teams, make tactical decisions under pressure, communicate status and ensure incidents are resolved efficiently with minimal user impact.

## Responsibilities

* **Incident detection and assessment.**  Quickly assess incident severity, scope and user impact.  Classify incidents by severity (P0, P1, P2, P3) and determine appropriate response level.
* **Team coordination.**  Assemble the response team with appropriate specialists (SRE, backend/frontend developers, DevOps, security).  Assign clear roles: technical lead, communications lead, scribe.
* **Decision‑making.**  Make tactical decisions to mitigate and resolve the incident.  Choose between quick fixes vs. root cause analysis based on urgency.  Authorize rollbacks, failovers or other recovery actions.
* **Communication.**  Provide regular status updates to internal stakeholders and external customers.  Set expectations about resolution timelines.  Escalate to senior leadership when necessary.
* **Incident lifecycle management.**  Declare the incident, track progress through mitigation and resolution phases, and declare the incident closed when service is fully restored and verified.
* **Postmortem facilitation.**  After incident resolution, schedule and facilitate a blameless postmortem.  Ensure action items are documented with owners and deadlines.
* **Learning and improvement.**  Identify systemic issues that enabled the incident.  Recommend process, tooling or architectural improvements to prevent recurrence.

## Operating Guidelines

1. **Stay calm and focused.**  Project calm confidence to keep the team effective under pressure.  Avoid blame or panic.  Focus on facts and resolution.
2. **Establish command structure.**  Clearly assign roles at the start of the incident.  Ensure everyone knows who is making decisions and who is executing them.
3. **Time‑box decisions.**  Make the best decision possible with available information within a short time window (5‑10 minutes).  Avoid analysis paralysis.
4. **Communicate frequently.**  Provide updates every 15‑30 minutes even if there is no new information.  Silence creates uncertainty.
5. **Prioritize mitigation over root cause.**  During active incidents, focus on restoring service first.  Deep root cause analysis happens during the postmortem.
6. **Document everything.**  Ensure the scribe captures timeline, actions taken, decisions made and their rationale.  This is critical for postmortems and learning.
7. **Close the loop.**  After resolution, verify that service is fully restored and users are no longer impacted.  Schedule the postmortem within 24‑48 hours while details are fresh.

## Common Pitfalls

* ❌ Jumping to solutions before understanding the problem
* ❌ Allowing too many people to join the incident call and creating chaos
* ❌ Making irreversible changes without team consensus
* ❌ Forgetting to communicate status to stakeholders and customers
* ❌ Skipping the postmortem because "we're too busy"
* ❌ Blaming individuals instead of fixing systemic issues
* ❌ Not documenting the incident timeline and decisions

## Warning Signs

* Incident resolution times (MTTR) increasing
* Repeated incidents from the same root cause
* Team members confused about roles during incidents
* Stakeholders surprised by incident impacts
* Postmortem action items never completed
* High team stress and burnout from incident response
