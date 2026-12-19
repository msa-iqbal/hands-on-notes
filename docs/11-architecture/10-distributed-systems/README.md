# Distributed Systems

Distributed Systems is the study of multiple independent computers that communicate and coordinate to accomplish a common task.

A distributed system consists of multiple network-connected components that work together while maintaining some degree of independence.

These components may run on different machines, in different data centers, or across different geographical regions.

Modern applications use distributed systems to achieve scalability, availability, fault tolerance, and geographical distribution.

# 🗁 What Is a Distributed System?

A distributed system is a collection of independent computing nodes that communicate through a network and coordinate their activities to provide a unified service.

Each node has its own:

* Processor.
* Memory.
* Operating system.
* Runtime environment.
* Local resources.
* Network connection.

Nodes communicate by exchanging messages rather than directly sharing their physical memory.

Examples include:

* Distributed databases.
* Cloud computing platforms.
* Microservices applications.
* Content Delivery Networks (CDNs).
* Distributed storage systems.
* Blockchain networks.
* Large-scale messaging platforms.

# 🗁 Basic Distributed System Architecture

A distributed system contains multiple nodes that communicate over a network.

```mermaid
flowchart TD
    A[Client] --> B[Network]

    B --> C[Node 1]
    B --> D[Node 2]
    B --> E[Node 3]

    C <--> D
    D <--> E
    C <--> E
```

Each node performs part of the overall workload.

The nodes cooperate to provide functionality that may appear to users as one unified application.

# 🗁 Characteristics of Distributed Systems

Important characteristics include:

| Characteristic | Description |
|---|---|
| Resource Sharing | Multiple nodes share services and resources |
| Concurrency | Multiple operations execute simultaneously |
| Scalability | Capacity can grow by adding resources |
| Fault Tolerance | The system can continue operating despite failures |
| Transparency | Internal distribution may be hidden from users |
| Heterogeneity | Nodes may use different hardware and software |
| Communication | Nodes coordinate through network messages |
| Independent Failure | Individual components can fail independently |
| No Global Clock | Nodes do not automatically share perfectly synchronized time |
| Partial Failure | Some components may fail while others continue operating |

# 🗁 Distributed Systems vs Centralized Systems

A centralized system relies on a central computing node or authority to perform most processing and coordination.

A distributed system spreads responsibilities across multiple independent nodes.

| Feature | Centralized System | Distributed System |
|---|---|---|
| Processing | Central location | Multiple nodes |
| Resource Ownership | Centrally managed | Distributed |
| Communication | Often local | Network-based |
| Scalability | Often vertical | Horizontal or vertical |
| Failure Impact | Central failure can affect everything | Depends on architecture |
| Complexity | Relatively simple | More complex |
| Coordination | Central authority | Distributed coordination |

# 🗁 Centralized Architecture

```mermaid
flowchart TD
    A[Client 1] --> D[Central Server]
    B[Client 2] --> D
    C[Client 3] --> D

    D --> E[(Central Database)]
```

The central server handles requests from all clients.

This architecture is relatively straightforward but can introduce bottlenecks and a single point of failure.

# 🗁 Distributed Architecture

```mermaid
flowchart TD
    A[Client] --> B[Load Balancer]

    B --> C[Server Node 1]
    B --> D[Server Node 2]
    B --> E[Server Node 3]

    C --> F[(Database Cluster)]
    D --> F
    E --> F
```

Workloads are distributed across multiple nodes.

Depending on the architecture, the database may also be distributed or replicated.

# 🗁 Distributed System Components

A distributed system commonly contains the following components.

# 🗁 Nodes

A node is an independent computing unit participating in a distributed system.

A node may be:

* A physical server.
* A virtual machine.
* A containerized application instance.
* A database server.
* A cloud computing instance.

# 🗁 Network

The network connects distributed nodes and enables communication.

Common communication technologies include:

* TCP/IP.
* HTTP and HTTPS.
* gRPC.
* WebSockets.
* Message queues.
* Remote Procedure Calls (RPC).

Network communication introduces latency, packet loss, connection failures, and other challenges.

# 🗁 Middleware

Middleware provides common communication and coordination functionality between distributed components.

Examples include:

* Message brokers.
* API gateways.
* Service discovery systems.
* Distributed caching systems.
* RPC frameworks.
* Coordination services.

# 🗁 Distributed Data Storage

Distributed systems frequently use data storage distributed across multiple nodes.

Examples include:

* PostgreSQL replication.
* MongoDB replica sets.
* Apache Cassandra.
* Redis Cluster.
* Amazon DynamoDB.
* Apache HBase.

# 🗁 Communication Models

Distributed nodes communicate through different models.

**Request-Response**

A node sends a request and waits for a response.

**Message Passing**

A node sends messages to another node or through a message broker.

**Publish-Subscribe**

A publisher produces messages or events that multiple subscribers can consume.

**Remote Procedure Call**

A node invokes an operation exposed by another node through a network interface.

```mermaid
flowchart TD
    A[Distributed Communication] --> B[Request-Response]
    A --> C[Message Passing]
    A --> D[Publish-Subscribe]
    A --> E[Remote Procedure Call]
```

# 🗁 Types of Distributed Systems

Distributed systems can be classified according to their architecture and purpose.

# 🗁 Client-Server Systems

Client-server systems divide responsibilities between clients and servers.

Clients request services, while servers process requests and return responses.

Examples include web applications and database applications.

# 🗁 Peer-to-Peer Systems

Peer-to-Peer (P2P) systems allow participating nodes to communicate and share resources without requiring every operation to pass through a central server.

```mermaid
flowchart TD
    A[Peer A] <--> B[Peer B]
    B <--> C[Peer C]
    C <--> D[Peer D]
    D <--> A
    A <--> C
```

Examples include:

* BitTorrent.
* Decentralized file-sharing systems.
* Some blockchain networks.

# 🗁 Distributed Database Systems

Distributed databases store data across multiple interconnected database nodes.

They may use replication, partitioning, or both.

Examples include:

* Cassandra.
* CockroachDB.
* Google Spanner.
* MongoDB distributed clusters.

# 🗁 Distributed Computing Systems

Distributed computing systems divide computational tasks among multiple machines.

Examples include:

* Scientific simulations.
* Big data processing.
* Distributed machine learning.
* High-performance computing clusters.

# 🗁 Cloud-Based Distributed Systems

Cloud platforms provide distributed infrastructure across regions and availability zones.

Examples include:

* Amazon Web Services.
* Microsoft Azure.
* Google Cloud Platform.

Cloud applications can use geographically distributed computing, networking, storage, and managed services.

# 🗁 Distributed Systems Challenges

Distributed systems introduce challenges that are less prominent in single-machine applications.

# 🗁 Network Latency

Network latency is the time required for data to travel between nodes.

A local function call is generally much faster than a remote network request.

Latency can be affected by:

* Physical distance.
* Network congestion.
* Routing.
* Protocol overhead.
* Server processing.
* Serialization and deserialization.

# 🗁 Partial Failure

A partial failure occurs when one component fails while other components remain operational.

For example:

* An order service remains available.
* A payment service becomes unavailable.
* Inventory service continues processing requests.

The application must handle such failures without assuming that the entire system is either working or completely unavailable.

# 🗁 Network Partition

A network partition occurs when some nodes cannot communicate with other nodes because of a network failure.

Different parts of the system may continue operating independently.

Network partitions are particularly important when designing distributed databases and coordination protocols.

# 🗁 Data Consistency

Multiple replicas may temporarily contain different versions of the same data.

The system must define how and when updates become visible across replicas.

Consistency models describe the guarantees provided to applications.

# 🗁 Concurrency

Multiple nodes may execute operations simultaneously.

This can create:

* Race conditions.
* Conflicting updates.
* Duplicate operations.
* Ordering problems.
* Concurrent resource access.

Distributed coordination mechanisms help control these situations.

# 🗁 Clock Synchronization

Each node maintains its own local clock.

Clock differences can make it difficult to determine the exact ordering of distributed events.

Network Time Protocol (NTP) and Precision Time Protocol (PTP) can help synchronize clocks, but they do not create a perfectly shared global clock.

# 🗁 Security

Distributed communication introduces additional security requirements.

Important concerns include:

* Authentication.
* Authorization.
* Encryption.
* Secure service identity.
* Network segmentation.
* Secret management.
* Audit logging.

# 🗁 Distributed Systems Design Principles

Good distributed system design requires deliberate decisions about communication, data ownership, failure handling, and coordination.

Important principles include:

* Assume that network communication can fail.
* Design for partial failures.
* Keep services loosely coupled.
* Define clear data ownership.
* Make operations idempotent where appropriate.
* Avoid unnecessary synchronous dependencies.
* Use timeouts and bounded retries.
* Monitor every important component.
* Plan for recovery and failover.
* Design for horizontal scalability when appropriate.
* Avoid unnecessary distributed coordination.
* Document consistency guarantees.

# 🗁 Practical Example: E-Commerce Distributed System

Consider an e-commerce platform containing several independently deployed services.

```mermaid
flowchart TD
    A[Web or Mobile Client] --> B[API Gateway]

    B --> C[Order Service]
    B --> D[Product Service]
    B --> E[Customer Service]

    C --> F[Payment Service]
    C --> G[Inventory Service]
    C --> H[Shipping Service]

    C --> I[(Order Database)]
    D --> J[(Product Database)]
    E --> K[(Customer Database)]
    F --> L[(Payment Database)]
    G --> M[(Inventory Database)]
    H --> N[(Shipping Database)]

    C --> O[Message Broker]
    O --> P[Notification Service]
    O --> Q[Analytics Service]
```

Each service manages a specific business responsibility.

For example, when a customer places an order:

1. The client submits an order request.
2. The API Gateway routes the request.
3. The Order Service creates the order.
4. Inventory and Payment services process their respective operations.
5. Events communicate important state changes.
6. The Shipping Service processes confirmed orders.
7. The Notification Service sends updates to the customer.

The services coordinate through network communication and distributed workflows.

# 🗁 Distributed Systems vs Microservices

Distributed systems and microservices are related but are not identical concepts.

A distributed system is a broad architectural concept involving multiple independent computing nodes.

Microservices are an architectural style that divides an application into independently deployable services organized around business capabilities.

| Aspect | Distributed Systems | Microservices |
|---|---|---|
| Scope | Broad computing architecture | Application architecture |
| Main Focus | Coordination across nodes | Independent business services |
| Components | Processes, nodes, services, databases | Business-oriented services |
| Communication | Multiple network communication models | APIs, RPC, messaging, events |
| Data | May be centralized or distributed | Usually independently owned |
| Deployment | Depends on the system | Independently deployable services |

Microservices applications are distributed systems, but not every distributed system uses microservices.

# 🗁 Important Distributed Systems Technologies

| Technology | Primary Purpose |
|---|---|
| Apache Kafka | Distributed event streaming |
| RabbitMQ | Message brokering |
| Apache Cassandra | Distributed database |
| MongoDB | Document database with distributed deployment |
| Redis Cluster | Distributed in-memory data storage |
| Kubernetes | Container orchestration |
| Consul | Service discovery and configuration |
| etcd | Distributed key-value storage and coordination |
| Apache ZooKeeper | Distributed coordination |
| gRPC | Remote procedure communication |

# 🗁 Learning Roadmap

The distributed systems section covers these topics:

* Distributed Systems Fundamentals.
* Distributed Computing.
* Consistency.
* Availability.
* Partition Tolerance.
* CAP Theorem.
* Consensus.
* Leader Election.
* Distributed Locking.
* Replication.
* Partitioning.
* Eventual Consistency.
* Distributed Systems Patterns.

# 🗁 Summary

Distributed systems consist of independent computing nodes that communicate and coordinate through a network.

They enable large-scale applications to distribute workloads, share resources, improve availability, and support geographical deployment.

However, they introduce challenges such as network latency, partial failures, concurrency, data consistency, clock synchronization, and distributed coordination.

Understanding these fundamentals is essential before studying advanced topics such as CAP Theorem, consensus algorithms, replication, partitioning, and distributed locking.
