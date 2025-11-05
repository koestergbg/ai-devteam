# Observability Checklist

Use this checklist to ensure services are properly instrumented for monitoring, debugging and incident response.

## Logging

- [ ] **Structured logging implemented** (JSON or key‑value format, not free‑form text)
- [ ] **Correlation IDs included** in all logs (request ID, trace ID)
- [ ] **Log levels used appropriately:**
  - [ ] DEBUG: Detailed diagnostic information (disabled in production)
  - [ ] INFO: General informational messages (key events)
  - [ ] WARN: Warning messages (degraded state, fallbacks)
  - [ ] ERROR: Error messages with exceptions
  - [ ] FATAL: Critical errors causing shutdown
- [ ] **Context enrichment implemented:**
  - [ ] User ID (where applicable)
  - [ ] Session ID
  - [ ] Service name
  - [ ] Service version
  - [ ] Environment (dev, staging, prod)
- [ ] **Secrets never logged** (passwords, tokens, credit cards, API keys)
- [ ] **PII handling considered** (mask or omit sensitive data)
- [ ] **Log rotation configured** (prevent disk exhaustion)
- [ ] **Centralized logging set up** (all services log to central system)

---

## Metrics

### RED Metrics (for request‑driven services)
- [ ] **Rate:** Requests per second tracked
- [ ] **Errors:** Error rate (percentage or count) tracked
- [ ] **Duration:** Latency distribution tracked (p50, p95, p99)

### USE Metrics (for resource monitoring)
- [ ] **Utilization:** CPU, memory, disk, network usage tracked
- [ ] **Saturation:** Queue depth, wait times tracked
- [ ] **Errors:** Hardware errors, network drops tracked

### Application Metrics
- [ ] **Business metrics tracked** (active users, transactions, revenue)
- [ ] **Feature adoption tracked** (usage of key features)
- [ ] **Custom metrics for critical paths** (e.g. payment success rate)

### Metric Implementation
- [ ] **Metrics exported** in standard format (Prometheus, StatsD)
- [ ] **Metric labels used appropriately** (not too high cardinality)
- [ ] **Metric naming follows conventions** (descriptive, consistent)

---

## Distributed Tracing

- [ ] **Tracing library integrated** (OpenTelemetry, Jaeger, Zipkin)
- [ ] **Trace ID generated** for each request
- [ ] **Trace ID propagated** across service boundaries (in headers)
- [ ] **Spans created** for significant operations:
  - [ ] API endpoint calls
  - [ ] Database queries
  - [ ] External service calls
  - [ ] Message queue operations
- [ ] **Span attributes include:**
  - [ ] Service name
  - [ ] Operation name
  - [ ] Status (success, error)
  - [ ] Duration
- [ ] **Sampling strategy defined:**
  - [ ] 100% of errors traced
  - [ ] Sampled percentage of successful requests
- [ ] **Traces viewable** in distributed tracing UI

---

## Health Checks

- [ ] **Liveness endpoint implemented** (`/health/live`):
  - [ ] Returns 200 if process is running
  - [ ] Lightweight check (no dependency calls)
- [ ] **Readiness endpoint implemented** (`/health/ready`):
  - [ ] Returns 200 if service ready for traffic
  - [ ] Checks critical dependencies (database, cache, downstream services)
- [ ] **Health checks registered** with load balancer/orchestrator

---

## Service Level Objectives (SLOs)

- [ ] **SLIs defined** (what to measure):
  - [ ] API latency (p95 < 200ms)
  - [ ] API availability (99.9% success rate)
  - [ ] Background job success rate
- [ ] **SLOs set** (target percentage over time window):
  - [ ] Example: 99.9% of requests succeed over 30 days
- [ ] **Error budgets calculated:**
  - [ ] Error budget = 1 - SLO
  - [ ] Example: 0.1% error budget for 99.9% SLO
- [ ] **Error budget tracking implemented**
- [ ] **SLO violations trigger alerts**

---

## Alerting

### Alert Configuration
- [ ] **Alerts based on symptoms, not causes** (alert on high latency, not high CPU)
- [ ] **Alerts are actionable** (require human action)
- [ ] **Alert severity levels defined:**
  - [ ] P0: Page immediately
  - [ ] P1: Page during business hours
  - [ ] P2: Create ticket
  - [ ] P3: Informational
- [ ] **Alert thresholds tuned** (low false positive rate)
- [ ] **Alerts include context:**
  - [ ] Link to runbook
  - [ ] Link to dashboard
  - [ ] Probable causes
- [ ] **Related alerts aggregated** (avoid alert storm)

### Alert Fatigue Prevention
- [ ] **Alerts reviewed regularly** (quarterly)
- [ ] **Noisy alerts tuned or disabled**
- [ ] **Alerts never ignored** (if ignored, disable it)

---

## Dashboards

- [ ] **On‑call dashboard created** with real‑time system health
- [ ] **Service dashboard created** for deep‑dive analysis
- [ ] **Dashboards include:**
  - [ ] Four golden signals (latency, traffic, errors, saturation)
  - [ ] RED or USE metrics
  - [ ] Business metrics
  - [ ] Recent deployments annotated
- [ ] **Dashboards are readable** (not cluttered, 5–10 panels max)
- [ ] **Time range selector available**
- [ ] **Dashboards reviewed and updated regularly**

---

## Incident Detection

- [ ] **Automated anomaly detection** configured (if applicable)
- [ ] **Trend analysis** for gradual degradation
- [ ] **Synthetic monitoring** implemented (simulate user journeys)
- [ ] **Canary monitoring** for new deployments
- [ ] **Error rate spike alerts** configured
- [ ] **Latency spike alerts** configured
- [ ] **Health check failure alerts** configured

---

## Observability Stack

- [ ] **Logging system chosen and configured:**
  - [ ] Loki, Elasticsearch, CloudWatch Logs, or similar
- [ ] **Metrics system chosen and configured:**
  - [ ] Prometheus, CloudWatch Metrics, Datadog, or similar
- [ ] **Tracing system chosen and configured:**
  - [ ] Jaeger, Tempo, AWS X‑Ray, or similar
- [ ] **Visualization tool chosen and configured:**
  - [ ] Grafana, CloudWatch Dashboards, Datadog, or similar
- [ ] **Alerting system chosen and configured:**
  - [ ] Alertmanager, PagerDuty, Opsgenie, or similar

---

## Documentation

- [ ] **Runbooks created** for common alerts:
  - [ ] What the alert means
  - [ ] How to diagnose
  - [ ] How to resolve
  - [ ] Escalation path
- [ ] **Observability architecture documented** (where logs/metrics/traces go)
- [ ] **Retention policies documented** (how long data is kept)
- [ ] **Access documented** (how to view logs, metrics, traces)

---

## Best Practices Verification

- [ ] **Instrumentation before production deployment** (not after issues arise)
- [ ] **High‑cardinality labels avoided** in metrics (e.g. user ID as label)
- [ ] **Retention policies balance cost and compliance** (30–90 days typical)
- [ ] **Observability as code** (dashboards and alerts version controlled)
- [ ] **Regular reviews** of SLOs, alerts and dashboards (quarterly)

---

## Anti‑Patterns to Avoid

* ❌ Logging everything at DEBUG level in production (log explosion)
* ❌ Alerts with no runbook or context (on‑call doesn't know what to do)
* ❌ SLOs too strict (100%) or too loose (no accountability)
* ❌ Metrics without labels (can't filter or group)
* ❌ Traces sampled too low (<1%, miss rare errors)
* ❌ Dashboards no one looks at (maintenance burden)
* ❌ No health checks (load balancer sends traffic to unhealthy instances)

---

## Testing Observability

- [ ] **Test log output** (verify structured format, correlation IDs)
- [ ] **Test metrics export** (verify metrics are scraped)
- [ ] **Test tracing** (verify traces appear in UI)
- [ ] **Test health checks:**
  - [ ] Liveness returns 200 when healthy
  - [ ] Readiness returns 503 when dependencies down
- [ ] **Test alerts** (trigger condition, verify alert fires)
- [ ] **Load test with observability** (metrics accurate under load?)

---

## Production Readiness

- [ ] **All observability components operational** before launch
- [ ] **SLOs defined** and tracking enabled
- [ ] **Alerts configured** and tested
- [ ] **Dashboards created** and reviewed by team
- [ ] **Runbooks written** for critical alerts
- [ ] **On‑call team trained** on dashboards and runbooks
- [ ] **Incident response tested** (can team diagnose issues with current observability?)

---

## Continuous Improvement

- [ ] **Observability reviewed** after each incident (did we have enough visibility?)
- [ ] **Gaps identified** and addressed (missing metrics, logs, traces?)
- [ ] **Alert tuning** based on false positive/negative rate
- [ ] **Dashboard updates** based on team feedback
- [ ] **New features instrumented** before deployment
