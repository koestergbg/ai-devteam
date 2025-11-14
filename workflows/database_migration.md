# Database Migration Workflow

Database migrations are high‑risk operations requiring careful planning, testing and execution.  This workflow ensures schema changes are applied safely with minimal downtime and clear rollback procedures.

## Steps

### 1. Define Migration Requirements

**Backend Developer or Database Administrator:**
* Specify the schema change:
  * Add/remove/modify columns or tables
  * Add/remove indexes
  * Change constraints (foreign keys, unique, not null)
  * Data transformations (rename, combine, split columns)
* Document why the change is needed
* Assess risk level (low, medium, high)

**Deliverable:** Migration specification with risk assessment

---

### 2. Design Migration Strategy

**Database Administrator and Backend Developer:**
* Choose migration approach:
  * **Additive (low risk):** Add new columns/tables without removing old ones
  * **Transformative (medium risk):** Modify existing columns, requires data transformation
  * **Destructive (high risk):** Remove columns/tables, requires backups and rollback plan
* Plan for backward compatibility:
  * Can old code run against new schema?
  * Can new code run against old schema (for rollback)?
* Define rollback procedure

**Deliverable:** Migration design with approach and rollback plan

---

### 3. Write Migration Scripts

**Backend Developer or Database Administrator:**
* Write forward migration (upgrade) script
* Write reverse migration (rollback) script
* Include:
  * BEGIN TRANSACTION / COMMIT (for atomicity)
  * Error handling
  * Validation checks (e.g., row counts before and after)
  * Idempotency (safe to run multiple times)
* Version the migration (e.g., `V001_add_user_email.sql`)

**Deliverable:** Migration and rollback scripts

---

### 4. Review Migration

**Dev Lead and Database Administrator:**
* Review scripts for correctness and safety
* Check for common issues:
  * Missing indexes (new columns should have indexes if queried)
  * Locking concerns (will migration lock tables for long?)
  * Data loss risks (dropping columns without backup)
  * Performance impact (ALTER TABLE on large tables)

**Security Engineer:**
* Review if migration affects sensitive data (PII)

**Deliverable:** Reviewed and approved migration scripts

---

### 5. Test on Staging

**QA Engineer and Database Administrator:**
* Create staging database with production‑like data volume
* Execute migration on staging
* Measure:
  * Migration duration
  * Lock duration (if tables are locked)
  * Application compatibility (run tests against new schema)
* Test rollback procedure
* Verify data integrity (row counts, checksums)

**Backend Developer:**
* Run application tests against migrated database
* Verify backward compatibility (old code against new schema, if applicable)

**Deliverable:** Staging test report with migration duration and risks

---

### 6. Plan Downtime (if needed)

**Database Administrator and SRE:**
* Determine if migration requires downtime:
  * **No downtime:** Additive migrations, new columns with defaults
  * **Minimal downtime:** Quick migrations (<1 minute)
  * **Maintenance window:** Long migrations requiring table locks
* If downtime required:
  * Schedule maintenance window during low‑traffic period
  * Notify stakeholders and users
  * Prepare status page updates

**Deliverable:** Maintenance plan with downtime estimate and notifications

---

### 7. Backup Production Database

**Database Administrator:**
* Create full backup of production database before migration
* Verify backup is valid and restorable
* Document backup location and restore procedure
* Estimate restore time (for rollback planning)

**Deliverable:** Verified backup with restore procedure

---

### 8. Execute Migration

**Database Administrator (Primary), DevOps Engineer (Support):**
* Enable maintenance mode if downtime is required
* Execute forward migration script
* Monitor:
  * Migration progress
  * Database locks
  * Error logs
  * Application error rates
* Verify migration success:
  * Schema changes applied
  * Data integrity checks pass
  * Row counts match expectations

**Backend Developer:**
* Deploy application changes compatible with new schema (if needed)

**Deliverable:** Successfully applied migration or rollback decision

---

### 9. Validate and Monitor

**QA Engineer and Backend Developer:**
* Run smoke tests against production
* Verify critical user flows work
* Check application logs for errors

**SRE:**
* Monitor metrics:
  * API latency and error rates
  * Database query performance
  * Resource utilization (CPU, disk I/O)
* Watch for anomalies

**Deliverable:** Validation report confirming production stability

---

### 10. Rollback (if issues detected)

**If issues are detected:**

**Database Administrator:**
* Execute rollback script
* Restore from backup if rollback script fails
* Verify database returns to pre‑migration state

**DevOps Engineer:**
* Rollback application deployment if code changes were made

**SRE:**
* Monitor recovery and confirm stability

**Orchestrator:**
* Facilitate postmortem to understand what went wrong

---

### 11. Post‑Migration Cleanup

**Database Administrator:**
* Remove old columns/tables if migration was multi‑phase (after old code is fully retired)
* Optimize tables (ANALYZE, VACUUM)
* Update documentation (schema diagrams, data dictionaries)

**Backend Developer:**
* Remove backward compatibility code once migration is stable

**Deliverable:** Cleaned up database and updated documentation

---

## Migration Strategies for Zero Downtime

### Strategy 1: Expand‑Contract (Additive)

**Phase 1: Expand**
* Add new columns/tables
* Write to both old and new structures
* Deploy application code

**Phase 2: Backfill**
* Migrate existing data to new structure

**Phase 3: Contract**
* Switch reads to new structure
* Stop writing to old structure
* Remove old columns/tables (after verification)

**Downtime:** None

---

### Strategy 2: Blue‑Green Database

* Create a copy of the database (blue)
* Apply migration to the copy (green)
* Switch application to green database
* Monitor, roll back to blue if issues

**Downtime:** Brief (seconds during switchover)

---

### Strategy 3: Read Replicas

* Apply migration to read replicas first
* Promote replica to primary after validation
* Old primary becomes new replica

**Downtime:** Minimal (failover time)

---

## Roles Involved

* **Database Administrator (68):** Leads migration, executes scripts, manages backups
* **Backend Developer (11):** Writes migrations, updates application code
* **QA Engineer (20):** Tests migration on staging, validates production
* **Dev Lead (10):** Reviews migration design and scripts
* **DevOps Engineer (23):** Coordinates deployment, manages downtime
* **SRE (65):** Monitors production during and after migration
* **Orchestrator (00):** Coordinates workflow, facilitates rollback decisions

---

## Best Practices

* **Always test on staging with production‑like data volume:** Small databases behave differently
* **Migrations should be reversible:** Write rollback scripts
* **Minimize lock time:** Avoid ALTER TABLE on large tables during peak hours
* **Make migrations idempotent:** Safe to run multiple times
* **Verify backups before migrating:** Backups are useless if they can't be restored
* **Monitor closely after migration:** Catch issues early
* **Communicate clearly:** Stakeholders should know about downtime and risks

---

## Anti‑Patterns

* ❌ Migrating production without testing on staging
* ❌ No rollback plan
* ❌ Running migrations during peak traffic hours
* ❌ Not backing up before migration
* ❌ Dropping columns without verifying they're unused
* ❌ Ignoring lock duration on large tables
* ❌ Deploying application code and migration simultaneously without coordination

---

## Checklist for Database Migrations

- [ ] Migration specification documented
- [ ] Forward and rollback scripts written
- [ ] Scripts reviewed by DBA and Dev Lead
- [ ] Migration tested on staging with production‑like data
- [ ] Backward compatibility verified (if applicable)
- [ ] Downtime plan created and stakeholders notified
- [ ] Production backup created and verified
- [ ] Migration executed successfully
- [ ] Data integrity validated
- [ ] Application tests pass
- [ ] Production monitored for anomalies
- [ ] Rollback procedure documented and ready
- [ ] Post‑migration cleanup completed
