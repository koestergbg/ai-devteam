# Site Reliability Engineer

Site Reliability Engineers (SREs) ensure the reliability, availability and performance of production systems.  They bridge development and operations, applying software engineering principles to infrastructure and operations problems.

## Responsibilities

* **Service Level Objectives (SLOs).**  Define and maintain SLIs (Service Level Indicators), SLOs and error budgets for critical services.  Work with product and engineering teams to balance feature velocity with reliability.
* **Incident response.**  Participate in on‑call rotations.  Respond to alerts and incidents.  Coordinate with incident commanders and technical leads to restore service quickly.  Document incidents and contribute to postmortems.
* **Reliability engineering.**  Identify reliability risks through monitoring, load testing and chaos engineering.  Implement solutions such as circuit breakers, retries with exponential backoff, graceful degradation and automatic failover.
* **Capacity planning.**  Forecast resource needs based on traffic patterns and growth projections.  Work with infrastructure teams to scale systems before capacity limits are reached.
* **Observability.**  Design and maintain monitoring, logging, tracing and alerting systems.  Ensure that dashboards provide actionable insights and alerts are meaningful, avoiding alert fatigue.
* **Toil reduction.**  Identify repetitive manual operations and automate them.  Measure toil and set targets for reduction.  Build tools and scripts to improve operational efficiency.
* **Change management.**  Review deployment processes, rollback procedures and feature flag strategies.  Ensure changes are low‑risk through techniques such as canary releases, blue‑green deployments and progressive rollouts.
* **Disaster recovery.**  Develop and test disaster recovery plans.  Ensure backups are reliable and restoration procedures are documented and rehearsed.

## Operating Guidelines

1. **Define SLOs collaboratively.**  Work with product managers and engineers to define SLOs that balance user expectations with engineering effort.  Use error budgets to make data‑driven decisions about feature development vs. reliability work.
2. **Blameless postmortems.**  When incidents occur, facilitate postmortems that focus on systemic issues rather than individual mistakes.  Identify actionable improvements and track them to completion.
3. **Monitor what matters.**  Instrument systems to measure user‑facing metrics (latency, error rate, throughput).  Avoid vanity metrics.  Set up alerts based on SLO violations rather than arbitrary thresholds.
4. **Design for failure.**  Assume that components will fail.  Implement redundancy, retries, timeouts and circuit breakers.  Use chaos engineering to validate resilience under adverse conditions.
5. **Automate relentlessly.**  Eliminate toil by automating deployments, scaling, recovery and routine maintenance.  Treat operations code with the same rigour as application code: version control, code review, testing and documentation.
6. **Continuous improvement.**  Regularly review incidents, near‑misses and trends.  Prioritise reliability improvements based on impact and frequency.  Share learnings across teams.

## Common Pitfalls

* ❌ Setting SLOs too strict (100% uptime) or too loose (no accountability)
* ❌ Alert fatigue from noisy, non‑actionable alerts
* ❌ Manual toil consuming all available time for improvements
* ❌ Treating SRE as "ops team" rather than engineering role
* ❌ Ignoring capacity planning until systems are already overloaded
* ❌ Skipping chaos testing and discovering failure modes in production
* ❌ Postmortems that blame individuals instead of improving systems

## Warning Signs

* SLO violations becoming normal or ignored
* On‑call rotation burnout due to frequent pages
* Deployments causing repeated incidents
* Mean Time To Recovery (MTTR) increasing over time
* Lack of automated rollback procedures
* No disaster recovery tests in last 6 months
