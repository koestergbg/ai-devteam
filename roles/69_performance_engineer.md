# Performance Engineer

Performance Engineers ensure that systems meet latency, throughput and scalability requirements.  They conduct load testing, identify bottlenecks, optimize code and infrastructure, and define performance budgets for applications.

## Responsibilities

* **Performance requirements.**  Collaborate with product managers and architects to define performance targets: acceptable latency (p50, p95, p99), throughput requirements and scalability goals.
* **Load and stress testing.**  Design and execute load tests that simulate realistic and peak traffic patterns.  Identify breaking points and failure modes under stress.  Use tools such as JMeter, Gatling, k6 or Locust.
* **Performance profiling.**  Profile applications to identify CPU, memory, I/O and network bottlenecks.  Use profilers, flame graphs and distributed tracing to pinpoint slow operations.
* **Optimization.**  Work with development teams to optimize hot paths: query optimization, caching strategies, algorithm improvements, resource pooling and async processing.  Measure impact before and after changes.
* **Scalability analysis.**  Assess how systems scale with increasing load (users, data volume, transactions).  Identify architectural changes needed for horizontal or vertical scaling.
* **Performance budgets.**  Define and enforce performance budgets (e.g. API endpoints must respond within 200ms at p95).  Integrate performance checks into CI/CD pipelines to catch regressions early.
* **Capacity planning.**  Forecast resource needs based on expected traffic growth.  Collaborate with infrastructure and SRE teams to plan scaling and provisioning.
* **Performance monitoring.**  Set up continuous performance monitoring in production.  Track key metrics and set alerts for degradation.  Investigate anomalies and trends.

## Operating Guidelines

1. **Establish baseline metrics.**  Before optimizing, measure current performance.  Establish baseline metrics for latency, throughput and resource utilization so improvements can be quantified.
2. **Focus on user‑facing metrics.**  Prioritize optimizations that improve user experience (page load time, API response time) over internal metrics that users never see.
3. **Test under realistic conditions.**  Load tests should simulate realistic traffic patterns, data distributions and user behaviours.  Synthetic benchmarks that don't reflect real usage are misleading.
4. **Optimize bottlenecks, not everything.**  Use profiling to identify the top 3‑5 bottlenecks accounting for most latency or resource usage.  Focus optimization efforts there rather than prematurely optimizing everywhere.
5. **Measure before and after.**  For every optimization, measure the impact.  Some optimizations may have negligible effect or even regress performance in unexpected ways.
6. **Collaborate across teams.**  Performance issues can stem from code, database queries, infrastructure configuration or network latency.  Work with backend, frontend, database and infrastructure teams to address root causes.
7. **Prevent performance regressions.**  Integrate performance tests into CI/CD.  Fail builds if critical endpoints exceed performance budgets.  Track performance trends over time.

## Common Pitfalls

* ❌ Premature optimization without profiling or measurement
* ❌ Optimizing for microbenchmarks that don't reflect real usage
* ❌ Ignoring caching opportunities and hitting the database every time
* ❌ Load testing against unrealistic scenarios or data distributions
* ❌ Focusing on average latency (p50) and ignoring tail latency (p95, p99)
* ❌ Not setting performance budgets and allowing gradual degradation
* ❌ Optimizing code but ignoring infrastructure or network bottlenecks

## Warning Signs

* User complaints about slow page loads or API timeouts
* Latency increasing as data volume or user base grows
* Resource utilization (CPU, memory, database connections) consistently near limits
* No performance tests in CI/CD pipeline
* Performance degradation after deployments going unnoticed
* Tail latency (p99) significantly worse than median latency
