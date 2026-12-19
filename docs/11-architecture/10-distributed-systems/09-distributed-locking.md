# Distributed Locking

Distributed Locking is a coordination mechanism used to control access to shared resources across multiple processes, servers, or application instances.

In a distributed system, multiple nodes may attempt to modify the same resource simultaneously.

Traditional in-memory locks cannot coordinate processes running on different machines because each process has its own memory space.

Distributed locks provide a shared coordination mechanism that allows participating processes to acquire, use, and release exclusive access to a resource.

They are commonly used in distributed databases, microservices, background jobs, payment processing, inventory management, and distributed schedulers.

# 🗁 What Is Distributed Locking?

A distributed lock is a synchronization mechanism that allows multiple distributed processes to coordinate access to a shared resource.

At a given time, only the process holding a valid exclusive lock should be allowed to perform the protected operation.

For example, consider three application instances processing the same monthly billing job.

Without distributed locking, all three instances might execute the job simultaneously.

With distributed locking, only one instance acquires the lock and executes the protected operation.

```mermaid
flowchart TD
    A[Application Instances] --> B[Distributed Lock Manager]

    B --> C[Instance A]
    B --> D[Instance B]
    B --> E[Instance C]

    C --> F[Lock Acquired]
    D --> G[Waiting for Lock]
    E --> G

    F --> H[Execute Protected Operation]
```

# 🗁 Why Distributed Locking Is Important

Distributed applications often run multiple instances for scalability and availability.

These instances may share:

* A database.
* A file system.
* A payment account.
* Inventory records.
* Scheduled jobs.
* Distributed caches.
* Shared configuration.
* External APIs.

Without coordination, concurrent operations may produce incorrect results.

Distributed locking helps prevent conflicting operations when exclusive access is required.

Common use cases include:

* Preventing duplicate scheduled jobs.
* Coordinating database migrations.
* Managing inventory reservations.
* Preventing duplicate payment processing.
* Protecting shared files.
* Coordinating cache refresh operations.
* Managing distributed resource allocation.

# 🗁 Local Locking vs Distributed Locking

Local locking coordinates threads or processes within a single machine or shared runtime.

Distributed locking coordinates independent processes across multiple machines.

| Aspect | Local Locking | Distributed Locking |
|---|---|---|
| Scope | Single machine or runtime | Multiple machines |
| Coordination | Shared memory or runtime primitives | Network-based coordination |
| Communication | Usually local | Network communication |
| Failure Handling | Process and thread failures | Network and node failures |
| Examples | Mutex, semaphore | Redis lock, database lock, ZooKeeper lock |

# 🗁 Why Local Locks Are Not Enough

Consider an application deployed with three server instances.

Each instance uses a local mutex to protect a billing operation.

```mermaid
flowchart TD
    A[Load Balancer] --> B[Server A]
    A --> C[Server B]
    A --> D[Server C]

    B --> E[Local Mutex A]
    C --> F[Local Mutex B]
    D --> G[Local Mutex C]
```

Each server has an independent mutex.

Server A acquiring its mutex does not prevent Server B or Server C from acquiring theirs.

Consequently, all three servers may execute the same operation.

A distributed lock is needed when coordination must extend across independent instances.

# 🗁 How Distributed Locking Works

A simplified distributed locking lifecycle contains these stages:

1. A process requests a lock.
2. The lock manager checks whether the resource is available.
3. The process acquires the lock if it is available.
4. The process performs the protected operation.
5. The process releases the lock.
6. Another waiting process may acquire the lock.

```mermaid
flowchart TD
    A[Request Lock] --> B{Lock Available?}

    B -->|Yes| C[Acquire Lock]
    B -->|No| D[Wait or Retry]

    D --> B

    C --> E[Execute Protected Operation]
    E --> F[Release Lock]
    F --> G[Lock Available]
```

The actual protocol must also account for failures, expiration, ownership, and concurrent requests.

# 🗁 Lock Acquisition

Lock acquisition is the process of obtaining ownership of a distributed resource.

A lock manager must perform acquisition atomically.

Two processes must not both successfully acquire the same exclusive lock under the same valid ownership rules.

For example:

```text
Resource: monthly-report

Instance A requests lock.
Instance B requests lock.

Instance A acquires lock.
Instance B receives lock unavailable.

Instance A executes the report.
Instance A releases lock.

Instance B may now acquire the lock.
```

Atomic acquisition is essential for correctness.

# 🗁 Lock Ownership

A distributed lock should have an identifiable owner.

Ownership information may include:

* Lock key.
* Owner identifier.
* Unique token.
* Acquisition timestamp.
* Expiration time.
* Fencing token.

For example:

```text
Lock Key: inventory:product:1001
Owner ID: worker-02
Lock Token: 8f3a9c
Expiration: 2026-12-02T10:30:00Z
```

A process should release only the lock it owns.

This prevents one process from accidentally releasing another process's lock.

# 🗁 Lock Release

Lock release makes a resource available to another process.

A process should release its lock after completing the protected operation.

However, release must verify ownership.

Consider this scenario:

1. Instance A acquires a lock.
2. Instance A pauses.
3. Its lock expires.
4. Instance B acquires the same lock.
5. Instance A resumes.
6. Instance A attempts to release the lock.

If Instance A releases the lock without verifying ownership, it may accidentally release Instance B's lock.

Unique ownership tokens help prevent this problem.

# 🗁 Lock Expiration and TTL

A distributed lock often uses a time-to-live (TTL) value.

TTL defines how long the lock remains valid unless renewed.

For example:

```text
Lock TTL: 30 seconds

Instance A acquires the lock.
The lock remains valid for 30 seconds.

If Instance A releases the lock:
    The lock becomes available immediately.

If Instance A crashes:
    The lock eventually expires.
```

Expiration helps prevent permanently abandoned locks when a process crashes.

However, TTL does not guarantee that the original owner has stopped executing.

# 🗁 Lock Renewal

Long-running operations may need to extend their lock expiration.

Lock renewal allows the current owner to request additional time before the lock expires.

```mermaid
sequenceDiagram
    participant W as Worker
    participant L as Lock Manager

    W->>L: Acquire Lock
    L-->>W: Lock Granted

    loop While Operation Is Active
        W->>L: Renew Lock
        L-->>W: Renewal Confirmed
    end

    W->>W: Complete Operation
    W->>L: Release Lock
    L-->>W: Lock Released
```

Renewal must verify that the requesting process still owns the lock.

A process must not renew a lock that has already expired or been acquired by another owner.

# 🗁 Lock Expiration Problems

Consider a worker that acquires a lock for 10 seconds.

The worker starts a long-running operation but becomes paused for 15 seconds because of a process suspension or system overload.

During that pause:

1. The lock expires.
2. Another worker acquires the lock.
3. The original worker resumes.
4. Both workers may now execute the protected operation.

This situation is called a stale lock holder problem.

A correct distributed locking design must protect the underlying resource against stale operations.

# 🗁 Fencing Tokens

Fencing tokens are monotonically increasing values assigned to lock owners.

Each successful lock acquisition receives a higher token than the previous acquisition.

For example:

```text
Worker A acquires lock:
    Fencing Token = 101

Worker A becomes paused.
Its lock expires.

Worker B acquires lock:
    Fencing Token = 102

Worker A resumes and sends an operation with token 101.

The resource rejects token 101 because token 102
has already been accepted.
```

Fencing tokens protect resources against operations from outdated lock holders.

```mermaid
sequenceDiagram
    participant A as Worker A
    participant B as Worker B
    participant L as Lock Manager
    participant R as Protected Resource

    A->>L: Acquire Lock
    L-->>A: Token 101

    Note over A: Worker pauses and lock expires

    B->>L: Acquire Lock
    L-->>B: Token 102

    B->>R: Write with Token 102
    R-->>B: Accepted

    A->>R: Write with Token 101
    R-->>A: Rejected as Stale
```

The protected resource must enforce fencing-token ordering. Merely generating tokens without validating them at the resource does not provide protection.

# 🗁 Types of Distributed Locks

Distributed locking can be implemented through different coordination mechanisms.

Common approaches include:

* Database-based locks.
* Redis-based locks.
* ZooKeeper-based locks.
* etcd-based locks.
* Consul-based locks.
* Lease-based coordination.
* Consensus-backed locks.

Each approach has different consistency, performance, and failure-handling characteristics.

# 🗁 Database-Based Distributed Locks

A relational database can provide distributed locking through transactions and row-level locking.

For example, PostgreSQL supports `SELECT ... FOR UPDATE`.

```sql
BEGIN;

SELECT *
FROM jobs
WHERE id = 1001
FOR UPDATE;

UPDATE jobs
SET status = 'processing'
WHERE id = 1001;

COMMIT;
```

The database coordinates concurrent transactions accessing the locked row.

Other application instances connected to the same database must follow compatible transaction and locking rules.

# 🗁 Database Advisory Locks

PostgreSQL provides advisory locks for application-defined coordination.

Unlike row-level locks, advisory locks are based on application-defined identifiers.

Example:

```sql
SELECT pg_advisory_lock(1001);

-- Execute protected operation

SELECT pg_advisory_unlock(1001);
```

PostgreSQL also provides transaction-level advisory locks:

```sql
BEGIN;

SELECT pg_advisory_xact_lock(1001);

-- Execute protected operation

COMMIT;
```

Transaction-level advisory locks are released automatically when the transaction ends.

Advisory locks require application cooperation. PostgreSQL does not automatically enforce the intended business-resource ownership outside the advisory-lock protocol.

# 🗁 Redis-Based Distributed Locks

Redis can be used to implement distributed locks.

A common acquisition pattern uses the `SET` command with:

* A unique owner token.
* `NX` to set the key only if it does not already exist.
* `EX` or `PX` to specify expiration.

Example:

```redis
SET lock:inventory:1001 unique-owner-token NX PX 30000
```

The command attempts to create a lock that expires after 30 seconds.

If the key already exists, acquisition fails.

# 🗁 Redis Lock Release

A Redis lock should be released only when the stored token matches the owner's token.

A Lua script can perform the ownership check and deletion atomically.

```lua
if redis.call("GET", KEYS[1]) == ARGV[1] then
    return redis.call("DEL", KEYS[1])
else
    return 0
end
```

This prevents a previous owner from deleting a lock acquired by another process.

# 🗁 Redis Lock Renewal

Lock renewal must also verify ownership.

A renewal operation should extend the TTL only if the lock still contains the expected owner token.

For example:

```lua
if redis.call("GET", KEYS[1]) == ARGV[1] then
    return redis.call("PEXPIRE", KEYS[1], ARGV[2])
else
    return 0
end
```

This prevents an old owner from extending another process's lock.

# 🗁 Redis Lock Limitations

A simple Redis lock is useful for lightweight coordination, but its guarantees depend on deployment and failure assumptions.

Important considerations include:

* Redis failover behavior.
* Replication delays.
* Lock expiration.
* Process pauses.
* Network interruptions.
* Ownership verification.
* Fencing-token enforcement.
* Recovery after failover.

A successful lock acquisition on one Redis primary does not automatically establish every guarantee needed for a strongly consistent distributed lock across all failure scenarios.

# 🗁 ZooKeeper-Based Distributed Locks

Apache ZooKeeper provides coordination primitives that can be used to implement distributed locks.

A common approach uses ephemeral sequential nodes.

Each client creates a sequential node under a shared lock directory.

The client with the smallest sequence number holds the lock.

Other clients wait for the preceding node to disappear.

```mermaid
flowchart TD
    A[/locks/resource/] --> B[lock-0001]
    A --> C[lock-0002]
    A --> D[lock-0003]

    B --> E[Current Lock Owner]
    C --> F[Wait for lock-0001]
    D --> G[Wait for lock-0002]
```

When the owner disconnects and its session expires, its ephemeral node is removed.

The next eligible client can acquire the lock.

Clients should watch the immediately preceding node rather than watching every node. This reduces unnecessary notification traffic.

# 🗁 etcd-Based Distributed Locks

etcd provides distributed coordination using leases and transactions backed by Raft consensus.

A client can:

1. Create a lease.
2. Attempt to acquire a lock associated with the lease.
3. Perform the protected operation.
4. Release the lock.
5. Allow the lease to expire if the client becomes unavailable.

Example using the etcd command-line client:

```bash
etcdctl lease grant 30
```

The command creates a lease with a 30-second TTL.

A lock can then be associated with that lease:

```bash
etcdctl lock inventory-lock --lease=LEASE_ID
```

`LEASE_ID` represents the actual lease identifier returned by the lease command.

The lock remains associated with the lease lifecycle.

# 🗁 Consul-Based Distributed Locks

Consul provides distributed coordination through sessions and key-value operations.

A session can be associated with a lock key.

A client acquires the lock using a session-backed operation.

If the session becomes invalid, the lock can be released according to its configured behavior.

Consul's server cluster uses Raft to maintain consistent server-side state.

This makes Consul useful for service coordination and distributed leadership patterns.

# 🗁 Distributed Locking vs Distributed Semaphores

A distributed lock generally provides exclusive access to a shared resource.

A distributed semaphore controls how many processes may access a resource simultaneously.

For example:

* A lock allows one worker to execute a critical section.
* A semaphore with capacity five allows up to five workers to execute a protected operation concurrently.

| Aspect | Distributed Lock | Distributed Semaphore |
|---|---|---|
| Access | Exclusive | Limited concurrent access |
| Capacity | Usually one owner | Configurable number of owners |
| Purpose | Prevent conflicting operations | Control concurrency |
| Example | One database migration | Five parallel report workers |

# 🗁 Distributed Locking vs Leader Election

Distributed locking and leader election are related coordination concepts, but they solve different problems.

**Distributed Locking**

Controls exclusive access to a particular resource or critical section.

**Leader Election**

Selects one node to coordinate a defined scope of distributed operations.

| Aspect | Distributed Locking | Leader Election |
|---|---|---|
| Main purpose | Exclusive resource access | Select a coordinator |
| Scope | Specific resource or operation | Cluster or leadership scope |
| Ownership | Lock owner | Elected leader |
| Duration | Usually limited by release or TTL | May persist across many operations |
| Common use | Protect shared records | Coordinate cluster activities |

A leader may use a distributed lock or lease to maintain leadership.

# 🗁 Lock Granularity

Lock granularity determines how much of a system is protected by a lock.

**Global Lock**

Protects an entire application or system operation.

**Resource-Level Lock**

Protects a specific resource, such as a product or account.

**Record-Level Lock**

Protects an individual database record.

**Partition-Level Lock**

Protects a particular partition or shard.

Smaller lock scopes generally allow more concurrent operations.

However, they can increase coordination complexity.

# 🗁 Deadlocks in Distributed Locking

A deadlock occurs when multiple processes wait indefinitely for resources held by one another.

Consider two workers:

* Worker A holds Lock 1 and waits for Lock 2.
* Worker B holds Lock 2 and waits for Lock 1.

```mermaid
flowchart TD
    A[Worker A] --> B[Holds Lock 1]
    B --> C[Waits for Lock 2]

    D[Worker B] --> E[Holds Lock 2]
    E --> F[Waits for Lock 1]

    C -. Waiting .-> E
    F -. Waiting .-> B
```

Neither worker can continue.

# 🗁 Preventing Distributed Deadlocks

Common techniques include:

* Acquire resources in a consistent order.
* Use lock acquisition timeouts.
* Keep critical sections short.
* Avoid unnecessary nested locks.
* Release locks promptly.
* Implement deadlock detection where supported.
* Design operations to reduce lock dependencies.

# 🗁 Lock Contention

Lock contention occurs when multiple processes compete for the same lock.

High contention can reduce throughput because processes spend time waiting instead of performing useful work.

For example, a global lock protecting all inventory updates may prevent independent product updates from running concurrently.

Using resource-level locks can improve concurrency.

```mermaid
flowchart TD
    A[Inventory Requests] --> B[Lock Manager]

    B --> C[Product A Lock]
    B --> D[Product B Lock]
    B --> E[Product C Lock]

    C --> F[Worker A]
    D --> G[Worker B]
    E --> H[Worker C]
```

# 🗁 Distributed Locking and Idempotency

Distributed locks do not eliminate every form of duplicate execution.

A process may complete an external operation and crash before releasing its lock or recording completion.

After recovery, another process may repeat the operation.

Idempotency ensures that repeating the same operation does not create additional unintended effects.

For example, payment processing can use an idempotency key to prevent a repeated request from creating a duplicate charge.

Distributed locking and idempotency should often be used together for critical business operations.

# 🗁 Distributed Locking and Transactions

Distributed locking can protect resources during multi-step operations.

However, holding a lock throughout a long-running distributed transaction can create performance and availability problems.

For example, an order-processing workflow may involve:

1. Reserving inventory.
2. Charging a payment method.
3. Creating a shipment.
4. Updating order status.

Holding one distributed lock throughout the entire workflow can make the system unnecessarily restrictive.

Transaction patterns such as the Saga Pattern, transactional outbox, and compensating operations may be more appropriate for long-running workflows.

# 🗁 Common Distributed Locking Mistakes

* Using local mutexes to coordinate independent servers.
* Acquiring locks without expiration.
* Releasing locks without checking ownership.
* Assuming TTL guarantees that an old process has stopped.
* Ignoring stale lock holders.
* Failing to use fencing tokens where required.
* Holding locks during slow network requests.
* Using global locks unnecessarily.
* Ignoring deadlocks and contention.
* Assuming a Redis lock provides strong guarantees under every failover condition.
* Using locks as a replacement for database constraints.
* Failing to design operations for retries and duplicate execution.

# 🗁 Best Practices

* Use established coordination systems where appropriate.
* Make lock acquisition atomic.
* Assign unique ownership tokens.
* Verify ownership during release and renewal.
* Use appropriate TTL values.
* Implement safe lock renewal.
* Use fencing tokens for resources that must reject stale owners.
* Keep protected operations as short as practical.
* Choose lock granularity carefully.
* Avoid unnecessary global locks.
* Monitor lock contention and expiration.
* Handle network failures and process pauses.
* Use idempotency for critical operations.
* Test crashes, pauses, and network partitions.
* Prefer database constraints and transactions when they can solve the problem more directly.

# 🗁 Summary

Distributed locking coordinates access to shared resources across multiple independent processes and machines.

It prevents conflicting operations when exclusive access is required.

Common implementations include database locks, Redis locks, ZooKeeper locks, etcd locks, and Consul coordination.

Important concepts include lock ownership, TTL, renewal, fencing tokens, deadlocks, and lock contention.

A reliable distributed locking design must account for process failures, network partitions, stale owners, and duplicate execution.

For critical operations, distributed locks should be combined with appropriate consistency guarantees, resource-side fencing, database constraints, and idempotency.
