# Capacity Planning Workflow

Capacity planning ensures systems can handle current and projected load without performance degradation or outages.  This workflow guides teams through forecasting, analysis and provisioning decisions.

## Steps

### 1. Establish Baseline Metrics

**SRE and Performance Engineer:**
* Collect current resource utilization:
  * CPU, memory, disk, network usage
  * Database connections, query throughput
  * API request rates, latency (p50, p95, p99)
  * Queue depths, message throughput
* Document current capacity limits
* Identify bottlenecks (what fails first under load?)

**Deliverable:** Baseline metrics report with current utilization and limits

---

### 2. Forecast Growth

**Product Manager and Product Analyst:**
* Provide business growth projections:
  * Expected user growth (monthly, quarterly, yearly)
  * Seasonal traffic patterns (Black Friday, tax season)
  * Upcoming campaigns or product launches
* Historical trends (past 6–12 months of growth)

**SRE:**
* Translate business growth into technical metrics:
  * Users → requests/second
  * Features → compute/storage requirements
* Model traffic patterns (daily peaks, weekly trends)

**Deliverable:** Growth forecast with projected load

---

### 3. Load Testing

**Performance Engineer and QA Engineer:**
* Design load tests simulating projected load:
  * Peak load (highest expected traffic)
  * Sustained load (average traffic over hours)
  * Stress test (beyond expected peak to find breaking point)
* Execute tests on staging or production‑like environment
* Measure:
  * Latency under load
  * Error rates
  * Resource saturation points (CPU, memory, DB connections)
  * Failure modes (what breaks first?)

**Deliverable:** Load test results showing system behaviour at projected capacity

---

### 4. Identify Capacity Gaps

**SRE and Dev Lead:**
* Compare projected load against current capacity
* Identify where system will exceed capacity:
  * Compute (CPU, memory)
  * Storage (disk space, database size)
  * Network (bandwidth)
  * Third‑party limits (API rate limits, database connections)
* Estimate timeline: "System reaches capacity in 3 months at current growth rate"

**Deliverable:** Capacity gap analysis with timeline

---

### 5. Evaluate Solutions

**SRE, Platform Engineer, DevOps Engineer:**
* Propose solutions to close gaps:
  * **Vertical scaling:** Upgrade instance sizes
  * **Horizontal scaling:** Add more instances
  * **Optimization:** Improve code efficiency, query performance
  * **Caching:** Reduce load on backend with caching layers
  * **Sharding:** Partition data across multiple databases
  * **Rate limiting:** Protect system from overload
  * **Async processing:** Move work to background queues
* Estimate cost and effort for each option

**Dev Lead:**
* Assess architectural changes required (if any)

**Deliverable:** Solution options with cost/effort estimates

---

### 6. Make Decision

**Orchestrator facilitates decision with:**
* **Dev Lead:** Technical feasibility
* **SRE:** Operational impact
* **Product Manager:** Budget and business priorities
* **FinOps Engineer (if available):** Cost optimization

**Considerations:**
* Time to implement vs. timeline to capacity
* Cost (upfront and ongoing)
* Risk (complexity, operational burden)
* Reversibility (can we scale back if needed?)

**Deliverable:** Decision documented with rationale (ADR format recommended)

---

### 7. Implement Changes

**DevOps Engineer, Platform Engineer, Database Administrator:**
* Provision new resources
* Deploy configuration changes
* Execute data migrations (if sharding or replication)
* Update infrastructure as code (Terraform, CloudFormation)

**Backend/Frontend Developers:**
* Implement code changes (if optimization or sharding)
* Update tests to reflect new architecture

**Deliverable:** Deployed capacity improvements

---

### 8. Validate and Monitor

**SRE and Performance Engineer:**
* Re‑run load tests to confirm capacity improvements
* Verify projected load can be handled
* Set up monitoring and alerts for capacity thresholds
* Update runbooks with new capacity limits

**Deliverable:** Validation report confirming capacity goals met

---

### 9. Establish Review Cadence

**SRE:**
* Schedule regular capacity reviews (monthly or quarterly)
* Automate capacity tracking dashboards
* Set alerts for capacity thresholds (80% utilization)
* Revisit forecasts as business evolves

**Deliverable:** Recurring capacity review process

---

## Roles Involved

* **SRE (65):** Leads capacity planning, analyzes metrics, proposes solutions
* **Performance Engineer (69):** Conducts load testing, identifies bottlenecks
* **Product Manager (30):** Provides growth projections, prioritizes budget
* **Product Analyst (31):** Provides historical trends and user behaviour data
* **Dev Lead (10):** Assesses architectural implications
* **DevOps Engineer (23):** Provisions infrastructure
* **Platform Engineer (67):** Evaluates platform scalability
* **Database Administrator (68):** Plans database capacity (storage, connections, sharding)
* **Backend/Frontend Developers (11/12):** Implement optimizations or architectural changes
* **Orchestrator (00):** Coordinates workflow, facilitates decision‑making

---

## Best Practices

* **Plan ahead:** Start capacity planning 3–6 months before limits are reached
* **Test realistically:** Load tests should simulate actual user behaviour, not just synthetic traffic
* **Factor in growth spikes:** Plan for seasonality and campaigns, not just steady growth
* **Optimize before scaling:** Code improvements are often cheaper than hardware
* **Automate monitoring:** Use dashboards and alerts to detect capacity issues early
* **Document decisions:** Record why choices were made for future reference

---

## Warning Signs

* Capacity planning happens only after incidents
* No load testing before major launches
* Resource utilization consistently above 80%
* Alerts firing frequently for capacity thresholds
* "Throw more hardware at it" without analysis
* Growth projections not updated in over 6 months
