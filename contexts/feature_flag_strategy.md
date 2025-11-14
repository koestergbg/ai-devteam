# Feature Flag Strategy

Feature flags (also called feature toggles) allow you to enable or disable features at runtime without deploying code.  This document defines types of flags, lifecycle management and best practices.

## What Are Feature Flags?

**Feature flags** are conditional statements in code that control whether features are enabled:

```
if (featureFlags.isEnabled('new-checkout-flow')) {
  // New implementation
} else {
  // Old implementation
}
```

**Benefits:**
* Deploy code without activating features
* Gradual rollouts (10% of users, then 50%, then 100%)
* A/B testing and experimentation
* Emergency kill switch (disable broken features instantly)
* Test in production with real traffic

---

## Types of Feature Flags

### 1. Release Flags (Temporary)

**Purpose:** Decouple deployment from release

**Use when:**
* Feature is not ready for all users yet
* Testing in production with a subset of users

**Lifecycle:**
* Created during development
* Enabled gradually during rollout
* **Removed after full rollout** (usually within weeks)

**Example:**
```
if (flags.isEnabled('new-search-algorithm')) {
  return enhancedSearch(query);
}
return legacySearch(query);
```

**Important:** Clean up release flags after rollout to avoid technical debt.

---

### 2. Experiment Flags (Temporary)

**Purpose:** A/B testing and experimentation

**Use when:**
* Testing multiple variations of a feature
* Measuring impact on metrics (conversion rate, engagement)

**Lifecycle:**
* Created for experiment
* Randomly assign users to control or treatment groups
* **Removed after experiment concludes** (days to months)

**Example:**
```
if (flags.isInExperiment('checkout-button-color', 'red')) {
  buttonColor = 'red';
} else if (flags.isInExperiment('checkout-button-color', 'green')) {
  buttonColor = 'green';
}
```

---

### 3. Operational Flags (Permanent)

**Purpose:** Control system behaviour at runtime

**Use when:**
* Load shedding (disable expensive features under high load)
* Graceful degradation (disable non‑critical features if dependencies fail)
* Maintenance mode

**Lifecycle:**
* Created and kept indefinitely
* Toggled as needed during operations

**Example:**
```
if (flags.isEnabled('enable-recommendations')) {
  return getRecommendations(userId);
}
return []; // Graceful degradation
```

---

### 4. Permission Flags (Permanent)

**Purpose:** Control access to features based on user attributes

**Use when:**
* Premium features for paid users
* Beta features for early adopters
* Regional features (different features per country)

**Lifecycle:**
* Created and kept indefinitely
* Evaluated per user based on entitlements

**Example:**
```
if (flags.isEnabled('advanced-analytics', { userId, tier: 'premium' })) {
  return renderAdvancedDashboard();
}
return renderBasicDashboard();
```

---

## Flag Evaluation

### Static Flags
* Evaluated once at startup
* Fast but requires restart to change

### Dynamic Flags
* Evaluated per request
* Slower but changes take effect immediately

### Cached Flags
* Cached with TTL (e.g. 1 minute)
* Balance between performance and freshness

---

## Flag Targeting

**Targeting rules determine who sees a feature:**

**By percentage:**
```
if (flags.isEnabledForPercentage('new-feature', 25)) {
  // 25% of users see this
}
```

**By user attributes:**
```
if (flags.isEnabled('beta-features', { userId, isBetaTester: true })) {
  // Only beta testers see this
}
```

**By environment:**
```
if (flags.isEnabled('debug-mode', { environment: 'dev' })) {
  // Only in dev environment
}
```

**By region:**
```
if (flags.isEnabled('eu-features', { region: 'EU' })) {
  // Only for EU users
}
```

---

## Rollout Strategies

### Canary Rollout
1. Enable for 1% of users
2. Monitor metrics (errors, latency, conversions)
3. If metrics are good, increase to 10%
4. Continue increasing: 25% → 50% → 100%
5. If issues detected, roll back to 0%

### Ring Rollout
1. Enable for internal users (dogfooding)
2. Enable for beta testers
3. Enable for all users

### Geographic Rollout
1. Enable for low‑traffic region first
2. Monitor for issues
3. Enable for high‑traffic regions

---

## Best Practices

### Naming Conventions

* Use descriptive names: `enable-new-checkout-flow` not `flag-123`
* Prefix by type: `release/new-search`, `experiment/button-color`, `ops/rate-limiting`
* Use kebab‑case or snake_case consistently

---

### Default Values

* **Fail safe:** Default should be the safe option (usually `false` for new features)
* Document what the default means
* Use environment‑specific defaults (dev: true, prod: false)

---

### Flag Hygiene

**Release flags should be temporary:**
* Set a retirement date when creating the flag
* Remove the flag and old code path after full rollout
* Regular flag audits (quarterly) to identify stale flags

**Warning signs:**
* Flags older than 6 months (if not operational/permission type)
* Flags that haven't been toggled in months
* Nested flags (flags inside flags)

---

### Monitoring and Alerting

* Track flag evaluation counts
* Alert if flag evaluation fails (fallback to default)
* Monitor metrics per flag variant (A/B test results)
* Log flag changes for audit

---

### Testing

**Test both branches:**
```
test('with feature enabled', () => {
  flagService.enable('new-feature');
  expect(behavior()).toBe('new');
});

test('with feature disabled', () => {
  flagService.disable('new-feature');
  expect(behavior()).toBe('old');
});
```

**Integration tests:**
* Test feature flag integration with real flag service
* Test gradual rollout logic

---

## Flag Management Tools

**Self‑hosted:**
* Unleash (open source)
* Flagr (open source)
* Custom implementation (database + API)

**Vendor solutions:**
* LaunchDarkly
* Split.io
* Optimizely
* Flagsmith

**Features to look for:**
* Targeting rules (percentage, user attributes, regions)
* Gradual rollout support
* A/B testing and metrics integration
* Audit logs
* SDKs for your tech stack

---

## Lifecycle Management

### 1. Creation

**Who:** Backend Developer, Product Manager
**When:** Feature development begins
**Checklist:**
- [ ] Descriptive name chosen
- [ ] Flag type identified (release, experiment, ops, permission)
- [ ] Default value set
- [ ] Targeting rules defined (if applicable)
- [ ] Retirement date set (for temporary flags)
- [ ] Documented in flag registry

---

### 2. Activation

**Who:** Product Manager, SRE, Orchestrator
**When:** Feature is ready to roll out
**Process:**
- Enable for internal users first (dogfooding)
- Gradually increase rollout percentage
- Monitor metrics at each step
- Roll back if issues detected

---

### 3. Monitoring

**Who:** SRE, Product Analyst
**Ongoing:**
- Track flag evaluation counts
- Monitor error rates per variant
- Measure business metrics (conversion, engagement)
- Alert on anomalies

---

### 4. Retirement

**Who:** Backend Developer, Dev Lead
**When:**
- Release flag: Feature fully rolled out (all users at 100%)
- Experiment flag: Experiment concluded, winner chosen
- Operational flag: Never (kept permanently)
- Permission flag: Never (kept permanently)

**Process:**
- Remove flag checks from code
- Remove old code path
- Delete flag from flag management system
- Update documentation

---

## Anti‑Patterns

* ❌ **Nested flags:** Flags inside flags create exponential complexity
* ❌ **Permanent release flags:** Remove flags after rollout is complete
* ❌ **No default value:** Code breaks if flag service is down
* ❌ **Testing only one branch:** Both code paths must be tested
* ❌ **Long‑lived experiments:** Conclude experiments and remove flags
* ❌ **Flags for config:** Use configuration management, not feature flags
* ❌ **No flag registry:** No one knows which flags exist

---

## Feature Flag Decision Tree

```
Is this a new feature under development?
├─ Yes → Release Flag (temporary)
└─ No → Is this an experiment?
         ├─ Yes → Experiment Flag (temporary)
         └─ No → Is this for runtime control (ops)?
                  ├─ Yes → Operational Flag (permanent)
                  └─ No → Is this for entitlements?
                           ├─ Yes → Permission Flag (permanent)
                           └─ No → Use configuration, not a feature flag
```

---

## Checklist for Feature Flags

- [ ] Flag name is descriptive and follows naming convention
- [ ] Flag type identified (release, experiment, ops, permission)
- [ ] Default value set appropriately
- [ ] Targeting rules defined (percentage, user attributes, etc.)
- [ ] Both code branches tested
- [ ] Retirement date set (if temporary flag)
- [ ] Monitoring and alerting configured
- [ ] Flag documented in registry
- [ ] Rollout plan defined
- [ ] Rollback plan defined

---

## Example: Gradual Rollout Plan

**Feature:** New recommendation algorithm

**Timeline:**
* **Week 1:** Enable for internal users (dogfooding)
  * Monitor: Error rate, latency, recommendation quality
* **Week 2:** Enable for 5% of production users
  * Monitor: Click‑through rate, conversion, user feedback
* **Week 3:** If metrics are good, increase to 25%
* **Week 4:** Increase to 50%
* **Week 5:** Increase to 100%
* **Week 6:** Remove feature flag and old algorithm code

**Rollback plan:** If error rate > 1%, immediately roll back to 0%.

---

## Integrating with CI/CD

* Feature flags enable **continuous deployment** with disabled features
* Deploy to production frequently, activate features when ready
* Reduces risk: broken features can be disabled without rollback
* Supports trunk‑based development (no long‑lived feature branches)

---

## Summary

| Flag Type | Temporary? | Purpose | Lifecycle |
|-----------|-----------|---------|-----------|
| Release | Yes | Decouple deploy from release | Weeks |
| Experiment | Yes | A/B testing | Days to months |
| Operational | No | Runtime control | Permanent |
| Permission | No | Entitlements | Permanent |

**Key Principle:** Temporary flags must be cleaned up to avoid technical debt.
