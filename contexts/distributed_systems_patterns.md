# Distributed Systems Patterns

Distributed systems introduce complexity: network failures, partial failures, eventual consistency, and coordination challenges.  This document provides generic patterns for building reliable distributed systems.

## Core Challenges

* **Network unreliability:** Messages can be lost, delayed or duplicated
* **Partial failures:** Some components fail while others continue
* **Concurrency:** Multiple processes accessing shared state
* **Consistency vs. availability trade‑offs:** CAP theorem limitations
* **Clock synchronization:** Time is not consistent across machines

---

## Reliability Patterns

### Circuit Breaker

**Purpose:** Prevent cascading failures by failing fast when a downstream service is unhealthy.

**How it works:**
* **Closed state:** Requests pass through normally
* **Open state:** After N failures, circuit opens and requests fail immediately
* **Half‑open state:** After timeout, allow one request to test if service recovered

**Use when:**
* Calling external services that may be slow or down
* Protecting against cascading failures

---

### Retry with Exponential Backoff

**Purpose:** Recover from transient failures without overwhelming the failing service.

**How it works:**
* Retry failed requests with increasing delays: 1s, 2s, 4s, 8s, etc.
* Add jitter (random delay) to prevent thundering herd
* Set maximum retry attempts

**Use when:**
* Transient network errors
* Temporary service unavailability
* Rate limit exceeded (with backoff)

**Caution:**
* Only retry idempotent operations
* Set timeout to avoid infinite retries

---

### Bulkhead

**Purpose:** Isolate resources to prevent failures in one area from affecting others.

**How it works:**
* Partition thread pools, connection pools, or compute resources
* Example: Separate thread pools for critical vs. non‑critical operations

**Use when:**
* Protecting critical functionality from non‑critical load
* Multi‑tenant systems (isolate tenants)

---

### Timeout

**Purpose:** Avoid waiting indefinitely for slow or unresponsive services.

**How it works:**
* Set maximum wait time for operations
* Fail fast if timeout exceeded

**Best practices:**
* Set timeouts at every network boundary
* Timeouts should be shorter than user patience (~3–5 seconds for APIs)
* Log timeout occurrences for investigation

---

### Health Checks

**Purpose:** Allow orchestrators and load balancers to detect unhealthy instances.

**Types:**
* **Liveness probe:** Is the process alive? (respond to ping)
* **Readiness probe:** Is the service ready to handle traffic? (database connected, dependencies available)

**Implementation:**
* `/health/live` endpoint returns 200 if process is running
* `/health/ready` endpoint returns 200 if service is ready to serve traffic

---

## Data Consistency Patterns

### Saga Pattern

**Purpose:** Manage distributed transactions across multiple services without two‑phase commit.

**How it works:**
* Break transaction into a sequence of local transactions
* Each service publishes an event after completing its transaction
* If any step fails, execute compensating transactions to undo previous steps

**Example: Order processing**
1. Reserve inventory → Success
2. Charge payment → Failure
3. Compensating transaction: Release inventory reservation

**Use when:**
* Multi‑service transactions
* Long‑running processes (minutes to hours)

**Types:**
* **Choreography:** Services listen to events and react
* **Orchestration:** Central coordinator directs the saga

---

### Event Sourcing

**Purpose:** Store state changes as a sequence of events rather than current state.

**How it works:**
* All changes are appended to an event log
* Current state is derived by replaying events
* Events are immutable and never deleted

**Benefits:**
* Complete audit trail
* Ability to replay events for debugging
* Temporal queries (state at any point in time)

**Use when:**
* Audit requirements
* Complex business logic with many state transitions
* Need for time‑travel debugging

**Challenges:**
* Complexity (schema evolution, event versioning)
* Query performance (rebuild state from events)

---

### CQRS (Command Query Responsibility Segregation)

**Purpose:** Separate read and write models to optimize each independently.

**How it works:**
* **Commands:** Modify state (write model)
* **Queries:** Read state (read model, often denormalized)
* Write model and read model can use different data stores

**Use when:**
* High read/write ratio with different optimization needs
* Complex domain logic (write side) and simple queries (read side)

**Often combined with:** Event sourcing (events update both models)

---

## Communication Patterns

### Request‑Response (Synchronous)

**Use for:**
* User‑facing APIs requiring immediate response
* Operations that must complete before proceeding

**Protocols:** HTTP/REST, gRPC

---

### Message Queue (Asynchronous)

**Use for:**
* Background jobs (email sending, report generation)
* Decoupling services (order placed → notify warehouse)
* Load leveling (smooth out traffic spikes)

**Patterns:**
* **Queue:** Single consumer per message
* **Pub/Sub:** Multiple consumers per message

**Considerations:**
* At‑least‑once delivery (messages may be duplicated)
* Idempotency required

---

### Streaming

**Use for:**
* Real‑time data pipelines
* Event‑driven architectures
* High‑throughput data ingestion

**Technologies:** Kafka, Kinesis, Pulsar

---

## Idempotency

**Definition:** An operation that produces the same result no matter how many times it's executed.

**Why it matters:** Networks may duplicate requests, so operations must be safe to retry.

**How to implement:**
* **GET, PUT, DELETE:** Naturally idempotent
* **POST:** Use idempotency keys (client‑generated unique ID)

**Example:**
```
POST /payments
Idempotency-Key: abc123
```
If the same key is sent twice, the second request is a no‑op and returns the original result.

---

## Consensus and Coordination

### Leader Election

**Purpose:** Designate one node as the leader to coordinate work.

**Use when:**
* Only one process should perform a task (e.g., cron job)
* Coordinating distributed locks

**Algorithms:** Raft, Paxos (or use existing systems like etcd, Consul, Zookeeper)

---

### Distributed Locks

**Purpose:** Ensure only one process accesses a resource at a time.

**Implementation:**
* Redis SETNX with expiration
* etcd or Zookeeper locks
* Database row locks

**Caution:**
* Locks can become bottlenecks
* Risk of deadlock
* Prefer optimistic locking where possible

---

## Scalability Patterns

### Sharding (Horizontal Partitioning)

**Purpose:** Split data across multiple databases to scale beyond a single machine.

**Strategies:**
* **Range‑based:** Shard by user ID ranges (1–1000, 1001–2000)
* **Hash‑based:** Hash user ID to determine shard
* **Geographic:** Shard by region

**Challenges:**
* Cross‑shard queries (scatter‑gather)
* Rebalancing shards as data grows

---

### Replication

**Purpose:** Duplicate data across multiple nodes for availability and read scaling.

**Types:**
* **Primary‑Replica (Leader‑Follower):** Writes to primary, reads from replicas
* **Multi‑Primary (Multi‑Master):** Writes to multiple nodes (conflict resolution needed)

**Consistency models:**
* **Synchronous replication:** Strong consistency, higher latency
* **Asynchronous replication:** Eventual consistency, lower latency

---

### Caching

**Purpose:** Store frequently accessed data in fast storage (memory) to reduce load on backend.

**Layers:**
* **Client‑side cache:** Browser cache, mobile app cache
* **CDN:** Cache static assets near users
* **Application cache:** Redis, Memcached
* **Database cache:** Query result cache

**Strategies:**
* **Cache‑aside:** Application checks cache, fetches from DB on miss
* **Write‑through:** Writes go to cache and DB simultaneously
* **Write‑behind:** Writes go to cache, asynchronously written to DB

**Invalidation:** The hard problem. Strategies include TTL, event‑driven invalidation, versioned keys.

---

## Failure Handling

### Graceful Degradation

**Purpose:** Continue operating with reduced functionality when dependencies fail.

**Examples:**
* Recommendation service down → show default recommendations
* Search service slow → return cached results
* Payment gateway down → queue orders for later processing

---

### Chaos Engineering

**Purpose:** Proactively test system resilience by injecting failures.

**Practices:**
* Randomly terminate instances
* Inject network latency or packet loss
* Simulate dependency failures
* Verify system recovers gracefully

**Tools:** Chaos Monkey, Gremlin, Litmus

---

## Observability in Distributed Systems

* **Distributed tracing:** Follow requests across services (Jaeger, Zipkin)
* **Correlation IDs:** Unique ID per request, propagated across services
* **Centralized logging:** Aggregate logs from all services
* **Service mesh:** Envoy, Istio for traffic management and observability

See also: `/ai/contexts/observability_strategy.md`

---

## Consistency Models

### Strong Consistency
* All replicas agree before returning
* Linearizability: operations appear atomic
* Use when: Financial transactions, inventory management

### Eventual Consistency
* Replicas may temporarily disagree, but will converge
* Use when: Social media feeds, analytics, caching

### Causal Consistency
* Operations that are causally related are seen in order
* Use when: Collaborative editing, distributed databases

---

## Best Practices

* **Design for failure:** Assume components will fail
* **Idempotency everywhere:** Make operations safe to retry
* **Timeouts at every boundary:** Don't wait forever
* **Observability first:** Instrument before you need it
* **Test failure scenarios:** Chaos engineering, fault injection
* **Simplicity over cleverness:** Complex systems are hard to debug

---

## Anti‑Patterns

* ❌ **Distributed monolith:** Microservices tightly coupled by synchronous calls
* ❌ **No timeouts:** Requests hang indefinitely
* ❌ **Ignoring partial failures:** Assuming all‑or‑nothing
* ❌ **Two‑phase commit:** Distributed transactions are brittle (use sagas instead)
* ❌ **Over‑engineering:** Adding complexity before it's needed
* ❌ **No retries:** Assuming network is perfect
* ❌ **Infinite retries:** Overwhelming failing services

---

## When to Use These Patterns

| Pattern | Use Case | Avoid When |
|---------|----------|-----------|
| Circuit Breaker | External service calls | Internal, reliable services |
| Saga | Multi‑service transactions | Single service transactions |
| Event Sourcing | Audit trails, complex workflows | Simple CRUD |
| CQRS | Different read/write needs | Uniform access patterns |
| Sharding | Data doesn't fit on one DB | Data fits comfortably |
| Caching | Read‑heavy workloads | Write‑heavy or rapidly changing data |

---

## Further Reading

* CAP theorem: Consistency, Availability, Partition tolerance
* BASE: Basically Available, Soft state, Eventual consistency
* Fallacies of distributed computing (network is reliable, latency is zero, etc.)
