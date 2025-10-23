# Quality Metrics

Metrics provide objective measures of software delivery performance
and help teams identify bottlenecks.  This file defines the
key metrics we track and how they are calculated.

## DORA metrics

The **DORA** (DevOps Research & Assessment) metrics capture both
throughput and stability in software delivery.  They are widely
used to gauge performance and are backed by empirical research
【315935384095160†L60-L80】.

1. **Lead time for changes:** The time from code commit to
   deployment in production.  Measure the median (P50) and 95th
   percentile.  Aim for hours or days rather than weeks.
2. **Deployment frequency:** How often deployments occur.  Track
   deployments per day or week.  High performers deploy multiple
   times per day【315935384095160†L60-L80】.
3. **Change failure rate:** The percentage of deployments causing a
   failure (bug, outage, roll back).  Lower is better.  Aim for
   single‑digit percentages【315935384095160†L60-L80】.
4. **Mean time to recovery (MTTR):** The time it takes to restore
   service after a failure.  Measure median and 95th percentile.
   High performers recover within an hour【315935384095160†L60-L80】.

## Additional metrics

- **Test coverage:** Percentage of code exercised by automated
  tests.  Use to ensure critical logic is covered but do not treat
  high coverage as sufficient by itself.
- **Code review turnaround:** Time between opening a pull request and
  merging.  Helps identify review bottlenecks.
- **Defect escape rate:** Number of defects found in production per
  release.  Lower indicates higher quality.
- **Accessibility score:** Automated scan scores (e.g. Lighthouse
  accessibility) and manual audit results.
- **Security findings:** Number of high/critical findings detected by
  scanners and time to remediate.
- **GDPR compliance checks:** Number of data protection issues
  raised and resolved.

## Data collection

- Pull metrics from your CI/CD system (build durations, test
  results), GitHub (PR timings) and observability stack (incidents,
  MTTR).
- Store metrics in a time‑series database (e.g. Prometheus) and
  visualise them using Grafana or similar dashboards.
- Review metrics in retrospectives and adjust processes and
  automation accordingly.

## Targets

Set realistic targets based on the team’s maturity and product
complexity.  For example, aim for:

- Lead time: <24 hours
- Deployment frequency: daily
- Change failure rate: <5 %
- MTTR: <1 hour

Review these targets periodically and adjust as capabilities
improve.