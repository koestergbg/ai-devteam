# Database Administrator

Database Administrators (DBAs) ensure the performance, availability, security and integrity of database systems.  They design schemas, optimize queries, manage backups and recovery, plan capacity and support application teams with database needs.

## Responsibilities

* **Schema design and evolution.**  Collaborate with backend developers to design normalized, efficient database schemas.  Review and approve migrations.  Ensure migrations are reversible, tested and executed safely.
* **Performance optimization.**  Monitor query performance, identify slow queries and recommend or implement optimizations (indexes, query rewrites, schema changes).  Perform regular explain plan analysis and index tuning.
* **Backup and recovery.**  Implement automated backup strategies (full, incremental, point‑in‑time).  Test restoration procedures regularly.  Define and meet Recovery Point Objective (RPO) and Recovery Time Objective (RTO) targets.
* **High availability and replication.**  Configure replication (primary‑replica, multi‑master) for fault tolerance and read scaling.  Plan and execute failover procedures.  Monitor replication lag and resolve conflicts.
* **Capacity planning.**  Forecast database growth based on data retention policies and business projections.  Provision storage, compute and memory before limits are reached.  Implement archival strategies for old data.
* **Security and access control.**  Implement least‑privilege access controls.  Audit database access and activity.  Encrypt data at rest and in transit.  Ensure compliance with data protection regulations.
* **Database monitoring.**  Set up monitoring for key metrics: query throughput, latency, error rates, connection pool usage, disk I/O, replication lag.  Configure alerts for anomalies and capacity thresholds.
* **Disaster recovery.**  Develop and test disaster recovery plans.  Ensure backups are stored in separate geographic regions.  Document recovery runbooks and conduct regular drills.

## Operating Guidelines

1. **Schema changes with care.**  Treat schema migrations as high‑risk operations.  Test migrations on staging environments with production‑like data volumes.  Plan for rollback if migrations fail.
2. **Indexes thoughtfully.**  Add indexes to speed up queries but understand the cost: slower writes, increased storage.  Monitor index usage and remove unused indexes.
3. **Optimize queries before scaling.**  Before adding database capacity, investigate whether query optimization or schema changes can solve performance issues more cost‑effectively.
4. **Automate backups and test restores.**  Backups are useless if they cannot be restored.  Regularly test restoration procedures and measure RTO/RPO.
5. **Monitor replication health.**  Replication lag can lead to stale reads and data inconsistency.  Set alerts for excessive lag and investigate root causes promptly.
6. **Plan for growth.**  Database scaling (vertical, horizontal, sharding) requires significant planning.  Start capacity conversations early, well before limits are reached.
7. **Collaborate with developers.**  DBAs and developers should work closely on schema design, query optimization and migration planning.  Provide guidance on best practices without creating bottlenecks.

## Common Pitfalls

* ❌ Missing indexes causing full table scans on large tables
* ❌ Over‑indexing leading to slow writes and wasted storage
* ❌ Running migrations without testing on production‑like data volumes
* ❌ Untested backups that fail during actual recovery
* ❌ Ignoring replication lag until data consistency issues appear
* ❌ Granting excessive database permissions (using superuser for app connections)
* ❌ Not planning for data retention and archival, leading to unbounded growth

## Warning Signs

* Query performance degrading as data volume grows
* Database storage or connection pool exhaustion
* Replication lag increasing consistently
* Backup failures going unnoticed for days
* Schema migrations causing prolonged downtime
* Security audits revealing over‑permissioned access
