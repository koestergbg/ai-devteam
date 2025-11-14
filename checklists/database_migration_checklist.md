# Database Migration Checklist

Use this checklist to ensure database schema changes are executed safely with minimal risk.

## Planning Phase

- [ ] **Migration requirement documented** (what needs to change and why)
- [ ] **Risk level assessed** (low, medium, high)
- [ ] **Migration strategy chosen** (additive, transformative, destructive)
- [ ] **Backward compatibility assessed** (can old code run on new schema?)
- [ ] **Rollback plan documented** (how to undo the migration)
- [ ] **Downtime requirements determined** (zero, minimal, maintenance window)

---

## Migration Script Development

- [ ] **Forward migration script written** (upgrade)
- [ ] **Reverse migration script written** (rollback)
- [ ] **Scripts use transactions** (BEGIN / COMMIT for atomicity)
- [ ] **Scripts are idempotent** (safe to run multiple times)
- [ ] **Scripts include validation checks** (row counts, data integrity)
- [ ] **Error handling included** (what happens if migration fails?)
- [ ] **Migration versioned** (e.g. V001_add_user_email.sql)

---

## Review Phase

- [ ] **Migration reviewed by DBA** for correctness and safety
- [ ] **Migration reviewed by Dev Lead** for architectural fit
- [ ] **Locking concerns assessed** (will tables be locked? For how long?)
- [ ] **Performance impact assessed** (ALTER TABLE on large tables?)
- [ ] **Index strategy reviewed** (new columns need indexes?)
- [ ] **Security review** (if migration involves PII or sensitive data)

---

## Staging Testing

- [ ] **Staging database created** with production‑like data volume
- [ ] **Forward migration executed on staging** successfully
- [ ] **Migration duration measured** on staging
- [ ] **Table lock duration measured** (if applicable)
- [ ] **Application tests pass** against new schema
- [ ] **Backward compatibility tested** (old code on new schema, if applicable)
- [ ] **Reverse migration tested** on staging (rollback works)
- [ ] **Data integrity verified** (row counts, checksums match)

---

## Pre‑Production Checklist

- [ ] **Maintenance window scheduled** (if downtime required)
- [ ] **Stakeholders notified** of downtime or potential impact
- [ ] **Status page updated** (if user‑facing downtime)
- [ ] **Full backup created** of production database
- [ ] **Backup verified** (test restore to confirm it works)
- [ ] **Backup location documented** and accessible
- [ ] **Restore time estimated** (for rollback planning)
- [ ] **On‑call team notified** and available during migration

---

## Execution Phase

- [ ] **Maintenance mode enabled** (if downtime required)
- [ ] **Migration script executed** on production
- [ ] **Migration progress monitored** (logs, metrics)
- [ ] **Database locks monitored** (no unexpected long locks)
- [ ] **Error logs checked** during migration
- [ ] **Migration completed** without errors
- [ ] **Schema changes verified** (columns/tables created correctly)
- [ ] **Data integrity checks pass** (row counts, validation queries)
- [ ] **Application deployed** (if code changes required)

---

## Validation Phase

- [ ] **Smoke tests executed** against production
- [ ] **Critical user flows tested** (login, purchase, etc.)
- [ ] **Application logs reviewed** for errors
- [ ] **API error rate monitored** (no spike in errors)
- [ ] **Database query performance monitored** (no unexpected slow queries)
- [ ] **Resource utilization checked** (CPU, disk I/O normal)
- [ ] **Maintenance mode disabled** (if it was enabled)

---

## Post‑Migration Monitoring

- [ ] **Production monitored for 30–60 minutes** after migration
- [ ] **Key metrics tracked:** Latency, error rate, query performance
- [ ] **Alerts configured** for anomalies
- [ ] **No rollback needed** (migration successful)
- [ ] **Stakeholders notified** of successful completion

---

## Rollback (if issues detected)

- [ ] **Rollback decision made** by DBA and Incident Commander
- [ ] **Reverse migration script executed**
- [ ] **Database restored from backup** (if reverse script fails)
- [ ] **Application rolled back** (if code changes were deployed)
- [ ] **Rollback verified** (database returns to pre‑migration state)
- [ ] **Production stability confirmed** after rollback
- [ ] **Postmortem scheduled** to understand what went wrong

---

## Cleanup Phase

- [ ] **Old columns/tables removed** (if multi‑phase migration, after old code retired)
- [ ] **Tables optimized** (ANALYZE, VACUUM, REINDEX)
- [ ] **Schema documentation updated** (diagrams, data dictionary)
- [ ] **Migration marked as complete** in tracking system
- [ ] **Lessons learned documented** (what went well, what didn't)

---

## Migration Type‑Specific Checks

### Additive Migration (Low Risk)
- [ ] New columns have appropriate defaults
- [ ] New indexes created after data inserted (for performance)
- [ ] Old code can ignore new columns

### Transformative Migration (Medium Risk)
- [ ] Data transformation logic tested on staging
- [ ] Transformation handles edge cases and nulls
- [ ] Performance acceptable for production data volume

### Destructive Migration (High Risk)
- [ ] Confirmed columns/tables are no longer used by any code
- [ ] Backup created and verified
- [ ] Extended maintenance window scheduled
- [ ] Rollback plan includes data restore from backup

---

## Warning Signs

* Migration not tested on staging with production‑like data volume
* No rollback plan or backup
* Running migration during peak traffic hours
* Skipping reviews to save time
* Ignoring lock duration on large tables
* Deploying code and migration simultaneously without coordination
