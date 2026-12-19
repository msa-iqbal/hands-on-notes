# Stateful Compute

Stateful compute is an application architecture in which a compute instance maintains information about previous operations, active sessions, ongoing workflows, or application state.

Unlike stateless compute, a stateful application may depend on information retained within a specific instance to process subsequent requests correctly.

Stateful compute is common in databases, distributed caches, real-time applications, persistent connections, transaction processing, and workloads that require continuous in-memory state.

Understanding stateful architecture is important when designing cloud infrastructure because state persistence, instance replacement, failover, and horizontal scaling require additional considerations.

# 🗁 Learning Objectives

By the end of this document, you should be able to:

* Explain stateful compute architecture.
* Understand application state and session persistence.
* Differentiate stateful and stateless compute.
* Understand local and distributed state.
* Identify common stateful workloads.
* Understand persistent storage and state recovery.
* Design stateful applications for cloud environments.
* Understand stateful compute scaling challenges.
* Apply stateful architecture to databases and distributed systems.
* Implement a basic stateful application.

# 🗁 What Is Stateful Compute?

Stateful compute refers to compute resources that maintain application state across multiple operations or requests.

The state may be stored in:

* Process memory.
* Local filesystems.
* Attached persistent disks.
* Databases.
* Distributed caches.
* Replicated storage systems.

For example, a web application may store a user's session in the memory of an application instance.

```mermaid
flowchart TD
    A["Client"] --> B["Load Balancer"]
    B --> C["Application Instance"]
    C --> D["In-Memory Session"]
    D --> C
    C --> E["Database"]
```

The application instance maintains session information and uses it when processing subsequent requests.

If that instance disappears, locally stored session information may be lost unless it has been replicated or persisted externally.

# 🗁 Understanding Application State

Application state represents information about the current or previous operations of a system.

Examples include:

* Authenticated user sessions.
* Shopping cart information.
* Active multiplayer game sessions.
* Database transactions.
* In-memory data structures.
* Workflow execution progress.
* Real-time communication state.
* Background job execution state.
* Persistent connection information.

State can be classified according to its lifetime and storage location.

| State Type | Description | Example |
|---|---|---|
| Ephemeral State | Exists temporarily | Local variables |
| In-Memory State | Stored in process memory | Active session |
| Persistent State | Survives process restarts | Database records |
| Local Disk State | Stored on attached or local storage | Application files |
| Distributed State | Shared across multiple nodes | Distributed cache |
| Transaction State | Represents an ongoing transaction | Database transaction |

Not all stateful workloads store data locally. A compute service can be stateful because it manages ongoing operations or sessions even when persistent data is stored externally.

# 🗁 Stateful Architecture

In a stateful architecture, requests may depend on information maintained by a particular application instance.

Example:

```mermaid
sequenceDiagram
    participant C as Client
    participant L as Load Balancer
    participant A as Application Instance

    C->>L: Login Request
    L->>A: Forward Request
    A->>A: Create Session
    A-->>C: Session ID

    C->>L: Next Request
    L->>A: Forward Request
    A->>A: Retrieve Existing Session
    A-->>C: Response
```

The application instance maintains session state between requests.

This can create an instance affinity requirement: subsequent requests from the same client may need to reach the same application instance.

# 🗁 Stateful vs Stateless Compute

Stateful and stateless compute represent different approaches to managing application state.

**Stateful Compute**

```mermaid
flowchart TD
    A["Client"] --> B["Load Balancer"]
    B --> C["Instance 1"]
    B --> D["Instance 2"]
    C --> E["Local State"]
    D --> F["Local State"]
    E --> C
    F --> D
```

Each instance may maintain its own independent application state.

**Stateless Compute**

```mermaid
flowchart TD
    A["Client"] --> B["Load Balancer"]
    B --> C["Instance 1"]
    B --> D["Instance 2"]
    C --> E["Shared State Store"]
    D --> E
```

Application instances retrieve shared state from an external system.

# 🗁 Comparison: Stateful vs Stateless

| Feature | Stateful Compute | Stateless Compute |
|---|---|---|
| State Management | Maintained across operations | External or client-managed |
| Local Memory Dependency | May be significant | Avoided for durable state |
| Session Persistence | Often instance-dependent | Usually externalized |
| Horizontal Scaling | More complex | Generally easier |
| Instance Replacement | May require state recovery | Usually simpler |
| Failover | Requires state continuity | Often simpler |
| Persistent Storage | Common | Common |
| Load Balancing | May require affinity | Any healthy instance can serve requests |
| Typical Workloads | Databases, sessions, real-time systems | APIs, web services, stateless workers |

The distinction is architectural rather than absolute. Stateful systems can use distributed storage and horizontal scaling, while stateless systems still depend on persistent external data.

# 🗁 Types of Stateful Compute

Stateful compute can be implemented through different storage and processing models.

**In-Memory Stateful Compute**

Application state is maintained in process memory.

Examples:

* Active user sessions.
* Real-time game state.
* In-memory caches.
* Running workflow contexts.

Advantages:

* Very fast access.
* Low-latency operations.
* Convenient application logic.

Limitations:

* Memory is limited.
* Process failure can destroy local state.
* Replication requires additional mechanisms.

**Disk-Based Stateful Compute**

Application state is maintained on persistent storage.

Examples:

* Database files.
* Application data directories.
* Persistent queues.
* Local indexes.

Advantages:

* Data can survive process restarts.
* Supports larger datasets than memory alone.
* Can provide durable storage.

Limitations:

* Storage performance varies.
* Disk attachment and recovery require planning.
* Local storage may be tied to a specific zone or instance.

**Distributed Stateful Compute**

State is distributed across multiple nodes.

Examples:

* Distributed databases.
* Distributed caches.
* Clustered message brokers.
* Replicated application state.

Advantages:

* Supports larger workloads.
* Can provide redundancy.
* Enables distributed processing.

Limitations:

* Coordination is more complex.
* Network partitions affect availability.
* Consistency and replication require careful design.

# 🗁 Session Persistence

Session persistence allows an application to retain information associated with a client across multiple requests.

A session commonly contains:

* User identifier.
* Authentication status.
* Session creation time.
* Expiration time.
* User preferences.
* Temporary application information.

Example session:

```json
{
  "session_id": "sess_1001",
  "user_id": "user_100",
  "authenticated": true,
  "created_at": "2026-12-01T00:00:00Z"
}
```

The session can be stored in application memory, a database, or a distributed cache.

# 🗁 Sticky Sessions

Sticky sessions, also called session affinity, attempt to route requests from a particular client to the same backend instance.

Example:

```mermaid
flowchart TD
    A["Client A"] --> B["Load Balancer"]
    C["Client B"] --> B
    B --> D["Application Instance 1"]
    B --> E["Application Instance 2"]
    D --> F["Client A Session"]
    E --> G["Client B Session"]
```

The load balancer associates a client with a backend according to its affinity mechanism.

Common techniques include:

* Load balancer-generated cookies.
* Application cookies.
* Source IP affinity.
* Consistent hashing.

Advantages:

* Supports applications with local session state.
* Reduces the need to move session information between instances.
* Can simplify legacy application deployment.

Limitations:

* Uneven traffic distribution.
* Backend dependency.
* More complicated failover.
* Reduced flexibility during scaling.
* Session loss when an instance becomes unavailable.

Sticky sessions do not guarantee session durability. If the selected instance fails and its session was stored only in local memory, the session may still be lost.

# 🗁 Persistent Storage

Stateful applications frequently require persistent storage.

Persistent storage retains data beyond the lifecycle of an individual process or compute instance.

Common storage types include:

**Block Storage**

Provides block devices that can be attached to compute instances.

Examples:

* Amazon EBS.
* Azure Managed Disks.
* Google Persistent Disk.

**File Storage**

Provides shared filesystem access.

Examples:

* Amazon EFS.
* Azure Files.
* Google Filestore.

**Object Storage**

Stores objects and associated metadata.

Examples:

* Amazon S3.
* Azure Blob Storage.
* Google Cloud Storage.

**Database Storage**

Provides structured or specialized persistent data storage.

Examples:

* PostgreSQL.
* MySQL.
* MongoDB.
* Amazon DynamoDB.

The storage type should match application requirements for performance, consistency, sharing, durability, and access patterns.

# 🗁 Stateful Compute and Databases

Databases are common examples of stateful systems because they maintain persistent records and manage transactions.

A database server may maintain:

* Data pages.
* Transaction logs.
* Buffer pools.
* Indexes.
* Active connections.
* Transaction state.
* Replication state.

Example architecture:

```mermaid
flowchart TD
    A["Application"] --> B["Database Primary"]
    B --> C["Persistent Storage"]
    B --> D["Transaction Log"]
    B --> E["Read Replica"]
    E --> F["Read Requests"]
```

The primary database handles writes while replicas may serve reads.

Database architecture must account for durability, replication lag, transaction consistency, backup, recovery, and failover.

# 🗁 Stateful Compute and Persistent Volumes

Containerized applications sometimes require persistent storage beyond the lifecycle of an individual container.

Kubernetes supports persistent storage through:

* PersistentVolumes (PV).
* PersistentVolumeClaims (PVC).
* StorageClasses.
* Container Storage Interface (CSI) drivers.

Example:

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: database-data
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 10Gi
  storageClassName: standard
```

A Pod can mount the claim:

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: database
spec:
  containers:
    - name: postgres
      image: postgres:17
      env:
        - name: POSTGRES_PASSWORD
          value: example-password
      volumeMounts:
        - name: database-storage
          mountPath: /var/lib/postgresql/data
  volumes:
    - name: database-storage
      persistentVolumeClaim:
        claimName: database-data
```

For production environments, credentials should be managed through Kubernetes Secrets or an appropriate external secret-management system.

The persistent volume lifecycle is separate from the lifecycle of the Pod that mounts it.

# 🗁 StatefulSets in Kubernetes

Kubernetes StatefulSets manage applications that require stable identities and persistent storage.

Typical workloads include:

* Databases.
* Distributed caches.
* Message brokers.
* Clustered services.
* Distributed storage systems.

StatefulSets provide:

* Stable Pod identities.
* Predictable network identities.
* Ordered deployment and scaling behavior.
* Persistent volume claim templates.
* Stable storage associations.

Example StatefulSet:

```yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: web
spec:
  serviceName: web
  replicas: 3
  selector:
    matchLabels:
      app: web
  template:
    metadata:
      labels:
        app: web
    spec:
      containers:
        - name: web
          image: nginx:stable
          volumeMounts:
            - name: data
              mountPath: /usr/share/nginx/html
  volumeClaimTemplates:
    - metadata:
        name: data
      spec:
        accessModes:
          - ReadWriteOnce
        storageClassName: standard
        resources:
          requests:
            storage: 1Gi
```

Each StatefulSet replica receives its own persistent volume claim.

A StatefulSet does not automatically make an application highly available. The application itself must support replication, coordination, and recovery.

# 🗁 Stateful Applications and Networking

Stateful applications may maintain long-lived network connections.

Examples:

* WebSocket connections.
* Database connections.
* TCP sessions.
* Multiplayer game connections.
* Message broker connections.
* Remote terminal sessions.

A long-lived connection creates additional requirements for load balancing and failover.

```mermaid
sequenceDiagram
    participant C as Client
    participant L as Load Balancer
    participant A as Application Instance

    C->>L: Establish Connection
    L->>A: Forward Connection
    A-->>C: Connection Established
    loop Active Session
        C->>A: Application Data
        A-->>C: Application Response
    end
    C->>A: Close Connection
    A-->>C: Connection Closed
```

If the backend instance fails, the connection may be interrupted.

Applications should implement reconnection, session recovery, and message replay where required.

# 🗁 Stateful Compute and High Availability

High availability for stateful applications requires protecting both compute resources and application data.

A typical architecture includes:

* Multiple compute instances.
* Replicated data.
* Health checks.
* Persistent storage.
* Automated failover.
* Backup and recovery.
* Monitoring.
* Network redundancy.

Example:

```mermaid
flowchart TD
    A["Clients"] --> B["Load Balancer"]
    B --> C["Primary Application"]
    B --> D["Standby Application"]
    C --> E["Primary Data Store"]
    E --> F["Replica Data Store"]
    F --> G["Recovery or Promotion"]
    G --> H["Standby Data Store"]
```

The precise failover mechanism depends on the application and data platform.

A replicated copy does not automatically guarantee zero data loss. Replication mode, acknowledgment behavior, recovery point, and failure timing determine what data can be recovered.

# 🗁 Replication and State Synchronization

Replication copies state from one resource to another.

Common replication models include:

**Synchronous Replication**

A write is acknowledged only after the required replicas have confirmed the write.

Advantages:

* Stronger data durability guarantees.
* Reduced risk of losing acknowledged writes under supported failure assumptions.

Limitations:

* Higher write latency.
* Availability may be affected by replica failures or network delays.

**Asynchronous Replication**

A primary resource acknowledges writes before replicas necessarily receive them.

Advantages:

* Lower write latency.
* Less dependency on immediate replica availability.

Limitations:

* Replication lag.
* Potential data loss during failover.
* More complex consistency guarantees.

**Semi-Synchronous Replication**

A system uses a combination of acknowledgment and asynchronous replication behavior.

The exact guarantees depend on the database or platform implementation.

# 🗁 Stateful Compute and Failover

Failover transfers application responsibility from a failed primary resource to a healthy secondary resource.

Example:

```mermaid
flowchart TD
    A["Primary Instance"] --> B{"Healthy?"}
    B -->|Yes| C["Continue Processing"]
    B -->|No| D["Detect Failure"]
    D --> E["Promote or Activate Standby"]
    E --> F["Restore Service"]
    F --> G["Update Routing"]
    G --> H["Resume Client Operations"]
```

Failover planning should consider:

* Failure detection time.
* Data replication lag.
* Replica promotion.
* Storage attachment.
* DNS or routing updates.
* Application reconnection.
* Split-brain prevention.
* Recovery verification.

A failover process should be tested regularly.

# 🗁 Split-Brain Problems

Split-brain occurs when multiple nodes incorrectly believe they are the authoritative primary node.

This can happen when cluster communication fails or leadership coordination breaks down.

Potential consequences include:

* Conflicting writes.
* Data inconsistency.
* Duplicate processing.
* Corrupted application state.
* Divergent replicas.

Common prevention mechanisms include:

* Quorum-based coordination.
* Consensus protocols.
* Fencing.
* Lease-based leadership.
* Controlled failover procedures.

A system should not promote a new primary without a safe mechanism to prevent the old primary from continuing conflicting operations.

# 🗁 Stateful Compute and Scaling

Stateful workloads can scale horizontally, but adding compute instances may require additional coordination.

Challenges include:

* Data partitioning.
* Replication.
* Shared storage access.
* Session migration.
* Cluster membership.
* Distributed locking.
* Consistency.
* Rebalancing.

Scaling strategies depend on the workload.

**Vertical Scaling**

Increase the resources available to an existing stateful instance.

Examples:

* More CPU.
* More memory.
* Faster storage.
* Higher IOPS.
* Additional network capacity.

**Horizontal Scaling**

Add more instances to distribute processing or storage responsibilities.

Examples:

* Database read replicas.
* Database sharding.
* Distributed caches.
* Replicated message brokers.
* Stateful application clusters.

Horizontal scaling often requires application-level support.

# 🗁 Database Sharding

Sharding divides a dataset across multiple database nodes.

Each shard stores a portion of the overall dataset.

```mermaid
flowchart TD
    A["Application"] --> B["Shard Router"]
    B --> C["Database Shard 1"]
    B --> D["Database Shard 2"]
    B --> E["Database Shard 3"]
    C --> F["Data Partition A"]
    D --> G["Data Partition B"]
    E --> H["Data Partition C"]
```

Common shard key strategies include:

* Range-based sharding.
* Hash-based sharding.
* Geographic sharding.
* Tenant-based sharding.

Sharding can improve capacity and distribute workload, but it introduces additional complexity around queries, transactions, backups, and data rebalancing.

# 🗁 Stateful Compute and Caching

Stateful caches maintain frequently accessed data to reduce repeated database queries and improve performance.

Examples include:

* Redis.
* Memcached.
* Distributed in-memory data grids.

A cache may contain:

* Session information.
* User preferences.
* Frequently accessed records.
* Computed results.
* Temporary workflow state.

Example:

```mermaid
flowchart TD
    A["Application Request"] --> B["Cache"]
    B --> C{"Cache Hit?"}
    C -->|Yes| D["Return Cached Data"]
    C -->|No| E["Query Database"]
    E --> F["Update Cache"]
    F --> D
```

Cache design should define:

* Expiration policy.
* Eviction policy.
* Invalidation strategy.
* Replication behavior.
* Persistence requirements.
* Failure handling.

A cache should not be treated as durable storage unless its configuration and operational guarantees explicitly support that requirement.

# 🗁 Stateful Compute in AWS

AWS supports stateful compute workloads through several services.

**Amazon EC2**

Provides virtual machines with configurable compute and storage.

**Amazon EBS**

Provides persistent block storage for EC2 instances.

**Amazon EFS**

Provides managed shared file storage.

**Amazon RDS**

Provides managed relational database services.

**Amazon DynamoDB**

Provides managed NoSQL database capabilities.

**Amazon ElastiCache**

Provides managed in-memory caching.

**Amazon ECS and EKS**

Support containerized stateful workloads through persistent storage integrations and workload-specific orchestration.

Example architecture:

```mermaid
flowchart TD
    A["Clients"] --> B["Application Load Balancer"]
    B --> C["Application Instances"]
    C --> D["Amazon RDS"]
    C --> E["Amazon ElastiCache"]
    C --> F["Amazon EFS"]
    D --> G["Database Backup"]
```

# 🗁 Stateful Compute in Azure

Azure provides services for stateful applications.

**Azure Virtual Machines**

Run applications that maintain local or attached state.

**Azure Managed Disks**

Provide persistent block storage.

**Azure Files**

Provide managed shared file storage.

**Azure SQL Database**

Provides managed relational database services.

**Azure Cosmos DB**

Provides globally distributed database capabilities.

**Azure Managed Redis**

Provides managed in-memory caching capabilities.

**Azure Kubernetes Service**

Supports stateful container workloads through persistent volumes and storage integrations.

Example architecture:

```mermaid
flowchart TD
    A["Clients"] --> B["Application Gateway"]
    B --> C["Application Instances"]
    C --> D["Azure SQL Database"]
    C --> E["Managed Redis"]
    C --> F["Azure Files"]
    D --> G["Backup and Recovery"]
```

# 🗁 Stateful Compute in Google Cloud

Google Cloud supports stateful workloads through several services.

**Compute Engine**

Runs virtual machines with attached persistent disks.

**Persistent Disk**

Provides durable block storage.

**Filestore**

Provides managed file storage.

**Cloud SQL**

Provides managed relational database services.

**Spanner**

Provides distributed relational database capabilities.

**Bigtable**

Provides wide-column database capabilities.

**Memorystore**

Provides managed in-memory caching.

**Google Kubernetes Engine**

Supports stateful workloads through PersistentVolumes and StatefulSets.

Example architecture:

```mermaid
flowchart TD
    A["Clients"] --> B["Load Balancer"]
    B --> C["Compute Engine Instances"]
    C --> D["Cloud SQL"]
    C --> E["Memorystore"]
    C --> F["Filestore"]
    D --> G["Backup and Recovery"]
```

# 🗁 Stateful Compute and Backup

Stateful workloads require a backup strategy because persistent data must be recoverable after accidental deletion, corruption, or infrastructure failure.

Common backup methods include:

* Full backups.
* Incremental backups.
* Differential backups.
* Database-native backups.
* Storage snapshots.
* Transaction log backups.
* Point-in-time recovery.

A backup strategy should define:

* Backup frequency.
* Retention period.
* Recovery Point Objective (RPO).
* Recovery Time Objective (RTO).
* Backup encryption.
* Access control.
* Geographic redundancy.
* Restore testing.

A storage snapshot is not automatically a complete application-consistent backup. Database and application coordination may be necessary to capture recoverable state.

# 🗁 Stateful Compute and Recovery

Recovery restores application state after a failure.

A recovery process may involve:

1. Detecting the failure.
2. Identifying the affected resources.
3. Selecting a recovery point.
4. Restoring persistent data.
5. Rebuilding or replacing compute instances.
6. Reconnecting storage.
7. Starting application services.
8. Verifying data consistency.
9. Restoring client traffic.

```mermaid
flowchart TD
    A["Failure Detected"] --> B["Assess Damage"]
    B --> C["Select Recovery Strategy"]
    C --> D["Restore Data"]
    D --> E["Provision Compute"]
    E --> F["Start Application"]
    F --> G["Validate Application State"]
    G --> H["Restore Traffic"]
```

Recovery procedures should be documented and tested rather than relying on assumptions about provider-managed backups.

# 🗁 Stateful Compute and Cloud-Native Applications

Cloud-native applications can use stateful components alongside stateless services.

A common design separates application processing from persistent data management.

```mermaid
flowchart TD
    A["Client"] --> B["API Gateway"]
    B --> C["Stateless API Services"]
    C --> D["Stateful Database"]
    C --> E["Stateful Cache"]
    C --> F["Message Broker"]
    F --> G["Background Workers"]
    G --> D
```

This hybrid approach allows API instances to scale independently while stateful systems manage durable or coordinated information.

# 🗁 Common Stateful Compute Problems

| Problem | Cause | Common Solution |
|---|---|---|
| Session Loss | Instance failure destroys local memory | Use distributed session storage |
| Data Loss | Persistent state is not replicated or backed up | Implement backup and replication |
| Split-Brain | Multiple nodes act as primary | Use quorum and fencing |
| Replication Lag | Asynchronous replicas are behind | Monitor lag and define failover policy |
| Storage Bottleneck | Insufficient IOPS or throughput | Right-size storage |
| Uneven Scaling | Data or workload distribution is unbalanced | Rebalance shards or partitions |
| Connection Loss | Long-lived connections are interrupted | Implement reconnect and recovery |
| Inconsistent State | Concurrent operations conflict | Use transactions and concurrency control |
| Disk Failure | Storage becomes unavailable | Use supported redundancy and recovery |
| Slow Failover | Detection or promotion takes too long | Automate and test failover |
| Cache Inconsistency | Invalidated data remains cached | Define invalidation and expiration policies |
| Backup Failure | Backup is incomplete or unusable | Test restore procedures regularly |

# 🗁 Stateful Compute Best Practices

* Identify which components genuinely require state.
* Separate application processing from persistent data storage where practical.
* Choose storage according to workload requirements.
* Use persistent volumes for workloads that need durable filesystem access.
* Use StatefulSets for suitable Kubernetes workloads.
* Design replication and failover deliberately.
* Monitor storage capacity, latency, and IOPS.
* Use backups and regularly test restoration.
* Define RPO and RTO.
* Prevent split-brain conditions.
* Plan for interrupted client connections.
* Use appropriate session persistence mechanisms.
* Monitor replication lag.
* Implement graceful shutdown.
* Test instance replacement and recovery.
* Protect stateful resources with suitable access controls.
* Document recovery procedures.
* Avoid assuming that high availability automatically guarantees data durability.

# 🗁 Practical Lab: Build a Stateful Express Application

This lab creates an Express application that stores session state in process memory.

It demonstrates how an application instance maintains state between requests and what happens when the process restarts.

**Step 1: Create the Project**

```bash
mkdir stateful-compute-lab
cd stateful-compute-lab
npm init -y
```

Install dependencies:

```bash
npm install express express-session
```

**Step 2: Create the Application**

Create `server.js`:

```javascript
const express = require("express");
const session = require("express-session");

const app = express();

app.use(express.json());

app.use(
    session({
        secret: process.env.SESSION_SECRET || "local-development-secret",
        resave: false,
        saveUninitialized: false,
        cookie: {
            httpOnly: true,
            secure: false,
            maxAge: 30 * 60 * 1000
        }
    })
);

app.get("/login", (req, res) => {
    req.session.user = {
        id: 100,
        username: "developer"
    };

    res.json({
        message: "Session created",
        user: req.session.user
    });
});

app.get("/profile", (req, res) => {
    if (!req.session.user) {
        return res.status(401).json({
            error: "No active session"
        });
    }

    res.json({
        user: req.session.user
    });
});

app.post("/logout", (req, res) => {
    req.session.destroy((error) => {
        if (error) {
            return res.status(500).json({
                error: "Unable to destroy session"
            });
        }

        res.json({
            message: "Session destroyed"
        });
    });
});

app.listen(3000, () => {
    console.log("Stateful application listening on port 3000");
});
```

The default Express session MemoryStore is intended for development and testing, not production deployment.

**Step 3: Start the Application**

```bash
node server.js
```

**Step 4: Create a Session**

```bash
curl -i -c cookies.txt \
  http://localhost:3000/login
```

The response creates a session cookie.

**Step 5: Retrieve the Session**

```bash
curl -b cookies.txt \
  http://localhost:3000/profile
```

The application retrieves the user information from its session store.

**Step 6: Restart the Application**

Stop the server and start it again:

```bash
node server.js
```

Try retrieving the session:

```bash
curl -b cookies.txt \
  http://localhost:3000/profile
```

The original in-memory session is no longer available.

**Step 7: Observe the Result**

The application returns an authentication error because the session information was stored in process memory.

This demonstrates the relationship between application state and compute instance lifecycle.

**Step 8: Extend the Lab**

Replace the default in-memory session store with a production-suitable shared session store, such as a Redis-backed session store.

The shared store allows multiple application instances to retrieve the same session data.

**Step 9: Run Multiple Instances**

Run multiple application instances behind a load balancer.

Verify that a session created through one instance can be retrieved through another when both use the same shared session store.

**Step 10: Review the Architecture**

Compare:

* In-memory session storage.
* Shared Redis session storage.
* Database-backed session storage.
* Signed-token authentication.

Evaluate their persistence, availability, latency, and operational complexity.

**Lab Outcome**

You have created a stateful Express application, observed session persistence across requests, and tested how process replacement affects in-memory state.

# 🗁 Knowledge Check

1. What is stateful compute?
2. What is application state?
3. What is the difference between stateful and stateless compute?
4. What are common examples of stateful workloads?
5. What is in-memory state?
6. What is persistent storage?
7. What is session persistence?
8. What are sticky sessions?
9. Why can sticky sessions reduce load balancing flexibility?
10. What is a persistent volume?
11. What is a Kubernetes StatefulSet?
12. How is a StatefulSet different from a Deployment?
13. What is the purpose of replication?
14. What is the difference between synchronous and asynchronous replication?
15. What is database sharding?
16. What is a split-brain problem?
17. How can quorum help prevent split-brain?
18. Why does stateful compute make horizontal scaling more complex?
19. What is failover?
20. Why are backups important for stateful workloads?
21. What are RPO and RTO?
22. Why can a replicated database still lose data during failover?
23. How does distributed caching support stateful applications?
24. Why should long-lived network connections support reconnection?
25. How would you design a highly available stateful application in a cloud environment?

# 🗁 Official Documentation

* [AWS EC2 User Guide](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/concepts.html)
* [Amazon EBS Documentation](https://docs.aws.amazon.com/ebs/latest/userguide/what-is-ebs.html)
* [Amazon EFS Documentation](https://docs.aws.amazon.com/efs/latest/ug/whatisefs.html)
* [Amazon RDS Documentation](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/Welcome.html)
* [Azure Managed Disks](https://learn.microsoft.com/azure/virtual-machines/managed-disks-overview)
* [Azure Files](https://learn.microsoft.com/azure/storage/files/storage-files-introduction)
* [Azure SQL Documentation](https://learn.microsoft.com/azure/azure-sql/)
* [Google Persistent Disk](https://cloud.google.com/compute/docs/disks)
* [Google Filestore](https://cloud.google.com/filestore/docs/overview)
* [Google Cloud SQL](https://cloud.google.com/sql/docs)
* [Kubernetes StatefulSets](https://kubernetes.io/docs/concepts/workloads/controllers/statefulset/)
* [Kubernetes Persistent Volumes](https://kubernetes.io/docs/concepts/storage/persistent-volumes/)
* [Kubernetes Storage Classes](https://kubernetes.io/docs/concepts/storage/storage-classes/)
* [PostgreSQL High Availability](https://www.postgresql.org/docs/current/high-availability.html)
* [Redis Documentation](https://redis.io/docs/latest/)
