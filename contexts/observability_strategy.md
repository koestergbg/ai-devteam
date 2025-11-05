# Observability Strategy

Observability is the ability to understand the internal state of a system based on its external outputs.  This document defines principles and practices for building observable systems using logs, metrics, traces and alerts.

## The Three Pillars

### 1. Logging

**Purpose:** Capture discrete events and detailed context

**Best practices:**
* **Structured logging:** Use JSON or key‑value format, not free‑form text
* **Correlation IDs:** Include request/trace IDs to connect related logs
* **Log levels:** DEBUG, INFO, WARN, ERROR, FATAL (use appropriately)
* **Context enrichment:** Include user ID, session ID, service name, version
* **Avoid logging secrets:** Never log passwords, tokens, credit cards

**What to log:**
* Requests and responses (with sanitized payloads)
* Business events (user signup, purchase, cancellation)
* Errors and exceptions (with stack traces)
* Performance warnings (slow queries, timeouts)
* Security events (authentication failures, permission denials)

---

### 2. Metrics

**Purpose:** Measure system behaviour over time with aggregations

**Key metric patterns:**

**RED Method (for request‑driven services):**
* **Rate:** Requests per second
* **Errors:** Error rate (percentage or count)
* **Duration:** Latency distribution (p50, p95, p99)

**USE Method (for resource monitoring):**
* **Utilization:** CPU, memory, disk, network usage (percentage)
* **Saturation:** Queue depth, wait times
* **Errors:** Hardware errors, network drops

**Four Golden Signals:**
* **Latency:** Time to serve requests
* **Traffic:** Requests per second
* **Errors:** Failed requests
* **Saturation:** Resource fullness

**Business metrics:**
* Active users, conversions, revenue
* Feature adoption rates
* Cart abandonment, signup funnel

---

### 3. Distributed Tracing

**Purpose:** Follow requests across multiple services

**Best practices:**
* **Trace ID propagation:** Pass trace ID in headers across service boundaries
* **Span hierarchy:** Parent‑child relationships for nested operations
* **Span attributes:** Service name, operation, status, duration
* **Sampling:** Trace 100% of errors, sample successful requests

**What to trace:**
* API calls between services
* Database queries
* External service calls (payment gateway, email provider)
* Message queue operations

---

## Service Level Objectives (SLOs)

### Defining SLIs (Service Level Indicators)

**Examples:**
* API latency (p95 < 200ms)
* API availability (99.9% of requests succeed)
* Background job success rate (99% complete without errors)

### Defining SLOs

**Formula:** SLO = Target % over time window

**Examples:**
* 99.9% of API requests return in < 200ms over 30 days
* 99.95% of requests succeed (non‑5xx) over 30 days

### Error Budgets

**Error budget = 1 - SLO**

* SLO of 99.9% = 0.1% error budget
* 0.1% of 1M requests = 1,000 allowed errors per month

**Use error budgets to balance velocity and reliability:**
* **Budget remaining:** Ship features quickly
* **Budget exhausted:** Pause features, focus on reliability

---

## Alerting Strategy

### Alert on Symptoms, Not Causes

❌ **Bad:** Alert when CPU > 80%
✅ **Good:** Alert when API latency p95 > 500ms for 5 minutes

**Why:** High CPU may not impact users.  High latency definitely does.

---

### Actionable Alerts Only

Every alert should require human action.  If it doesn't, it shouldn't page.

**Questions to ask:**
* Does this require immediate action?
* Can it wait until business hours?
* Could it be auto‑remediated?

---

### Alert Severity Levels

* **P0 (Page immediately):** Service down, data loss, security breach
* **P1 (Page during business hours):** Degraded performance, partial outage
* **P2 (Ticket):** Warning signs, trends toward issues
* **P3 (Informational):** Routine events, capacity notifications

---

### Avoiding Alert Fatigue

* **Tune thresholds:** Reduce false positives
* **Add context:** Include runbook links, dashboards, probable causes
* **Aggregate related alerts:** Don't send 50 alerts for one issue
* **Regular review:** Disable alerts that are consistently ignored

---

## Dashboard Design Principles

### Purpose‑Driven Dashboards

* **Executive dashboard:** High‑level health, SLO compliance, incident count
* **On‑call dashboard:** Real‑time system health, anomalies, recent deployments
* **Service dashboard:** Deep‑dive metrics for a specific service
* **Business dashboard:** User metrics, revenue, conversion rates

---

### Dashboard Best Practices

* **Start with the four golden signals:** Latency, traffic, errors, saturation
* **Red/yellow/green indicators:** Visual status at a glance
* **Time range selector:** Last hour, day, week
* **Annotations:** Mark deployments, incidents, maintenance windows
* **Keep it simple:** 5–10 panels maximum, avoid clutter

---

## Incident Detection

### Proactive Detection

* **Anomaly detection:** ML‑based detection of unusual patterns
* **Trend analysis:** Gradual degradation (slowly increasing latency)
* **Synthetic monitoring:** Simulate user journeys from multiple regions
* **Canary monitoring:** Deploy to small subset, watch for anomalies

---

### Reactive Detection

* **User reports:** Support tickets, social media
* **Error rate spikes:** Sudden increase in 5xx responses
* **Latency spikes:** p99 latency jumps significantly
* **Failed health checks:** Load balancer marking instances unhealthy

---

## Observability Stack Examples

**Example 1: Open Source**
* **Logs:** Loki or Elasticsearch
* **Metrics:** Prometheus
* **Traces:** Jaeger or Tempo
* **Visualization:** Grafana
* **Alerting:** Alertmanager

**Example 2: Cloud‑Native (AWS)**
* **Logs:** CloudWatch Logs
* **Metrics:** CloudWatch Metrics
* **Traces:** AWS X‑Ray
* **Visualization:** CloudWatch Dashboards

**Example 3: Vendor Solutions**
* **Unified platform:** Datadog, New Relic, Dynatrace
* **Logs + Metrics + Traces + Alerting in one**

---

## Best Practices

* **Instrument early:** Add observability before you need it
* **Cardinality awareness:** High‑cardinality labels (user ID) can overwhelm metrics systems
* **Retention policies:** Balance cost and compliance needs (30–90 days typical)
* **Observability as code:** Version control dashboards and alerts
* **Regular reviews:** Quarterly review of SLOs, alerts, and dashboards

---

## Anti‑Patterns

* ❌ Logging everything at DEBUG level in production (log volume explosion)
* ❌ Alerts with no runbook or context (on‑call engineer doesn't know what to do)
* ❌ SLOs that are too strict (100% uptime) or too loose (no accountability)
* ❌ Metrics without labels (can't filter or group)
* ❌ Traces sampled at 1% (miss rare but critical errors)
* ❌ Dashboards no one looks at (create maintenance burden)

---

## Checklist for Observable Services

- [ ] Structured logs with correlation IDs
- [ ] RED metrics (Rate, Errors, Duration) exported
- [ ] Distributed tracing instrumented
- [ ] SLIs and SLOs defined
- [ ] Alerts configured for SLO violations
- [ ] On‑call runbook documented
- [ ] Dashboard created with key metrics
- [ ] Error budget tracked and reviewed
- [ ] Synthetic monitoring or health checks configured
