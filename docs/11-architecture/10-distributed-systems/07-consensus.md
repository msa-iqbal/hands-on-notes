# Consensus

Consensus is a fundamental concept in distributed systems that enables multiple independent nodes to agree on a single value, decision, or sequence of operations.

In a distributed environment, nodes communicate through networks that may experience delays, message loss, failures, and network partitions.

Despite these challenges, distributed systems often need to make coordinated decisions.

Consensus algorithms provide mechanisms for reaching agreement even when some participating nodes become unavailable.

Consensus is essential for distributed databases, replicated state machines, leader election, distributed coordination, and fault-tolerant infrastructure.

# 🗁 What Is Consensus?

Consensus is the process through which multiple distributed nodes agree on the same decision.

For example, consider a distributed cluster containing five nodes.

The nodes must agree on which operation should be committed next.

Without consensus, different nodes might independently accept different operations, producing inconsistent system states.

```mermaid
flowchart TD
    A[Distributed Nodes] --> B[Consensus Algorithm]

    B --> C[Node A]
    B --> D[Node B]
    B --> E[Node C]
    B --> F[Node D]
    B --> G[Node E]

    C --> H[Agreed Decision]
    D --> H
    E --> H
    F --> H
    G --> H
```

The objective is to ensure that participating nodes follow a consistent decision-making process.

# 🗁 Why Consensus Is Important

Distributed systems cannot rely on a single server to make every decision.

Multiple nodes may maintain copies of the same data or participate in shared operations.

Consensus helps coordinate these nodes.

Important use cases include:

* Selecting a cluster leader.
* Replicating database transactions.
* Maintaining consistent distributed logs.
* Coordinating configuration changes.
* Managing distributed locks.
* Preventing conflicting decisions.
* Maintaining replicated application state.
* Coordinating failover operations.

# 🗁 Consensus Problem

The consensus problem describes how distributed processes can agree on a common value despite failures and unreliable communication.

A consensus protocol generally needs to satisfy three important properties.

# 🗁 Agreement

Agreement means that no two correct nodes decide different values.

If nodes decide on a value, their decisions must be consistent.

For example, if a cluster agrees that Node A is the leader, another correct node must not independently decide that Node B is the leader for the same leadership term.

# 🗁 Validity

Validity means that an agreed decision must satisfy the protocol's rules regarding proposed values.

For a simple consensus protocol, a decided value must have been proposed by some participant.

The exact validity condition depends on the consensus algorithm.

# 🗁 Termination

Termination means that every correct participating node eventually reaches a decision under the protocol's stated assumptions.

A protocol may not guarantee termination under every possible network condition or failure scenario.

For example, some consensus protocols cannot guarantee progress during an indefinite network partition.

# 🗁 Properties of Consensus

| Property | Meaning |
|---|---|
| Agreement | Correct nodes do not decide conflicting values |
| Validity | Decisions satisfy the protocol's value rules |
| Termination | Correct participants eventually decide under the required assumptions |

These properties describe the fundamental goals of consensus algorithms.

# 🗁 How Consensus Works

A consensus algorithm coordinates nodes through message exchanges.

A simplified process includes:

1. Nodes receive or generate proposed values.
2. Nodes exchange proposals and protocol messages.
3. Participants evaluate the proposals.
4. The protocol establishes an accepted decision.
5. Nodes apply the agreed decision.

```mermaid
flowchart TD
    A[Propose Value] --> B[Exchange Messages]
    B --> C[Evaluate Proposals]
    C --> D{Agreement Reached?}

    D -->|Yes| E[Commit Decision]
    D -->|No| F[Continue Protocol]
    F --> B

    E --> G[Apply Decision]
```

Actual protocols use more sophisticated rules to handle concurrent proposals, failures, and message delays.

# 🗁 Consensus vs Replication

Consensus and replication are related but different concepts.

**Replication** means maintaining multiple copies of data across different nodes.

**Consensus** provides a mechanism for coordinating decisions so participating nodes agree on what should be accepted or committed.

Replication without an appropriate coordination mechanism can allow replicas to diverge.

Consensus can be used to ensure that replicated nodes apply operations in an agreed order.

| Aspect | Consensus | Replication |
|---|---|---|
| Purpose | Agreement on decisions | Maintain multiple data copies |
| Main concern | Coordination | Data distribution |
| Main mechanism | Agreement protocol | Copying and synchronization |
| Typical result | Agreed value or operation order | Multiple replicas |
| Relationship | Can coordinate replicated state | Often uses consensus for strong coordination |

# 🗁 Consensus and State Machine Replication

State Machine Replication (SMR) is a technique for building fault-tolerant services using multiple replicas.

Each replica starts with the same initial state and processes the same operations in the same order.

If the replicas execute deterministic operations consistently, they produce equivalent states.

Consensus is commonly used to agree on the order of operations.

```mermaid
flowchart TD
    A[Client Commands] --> B[Consensus Protocol]

    B --> C[Ordered Command Log]

    C --> D[Replica A]
    C --> E[Replica B]
    C --> F[Replica C]

    D --> G[State A]
    E --> H[State B]
    F --> I[State C]

    G --> J[Consistent Replicated State]
    H --> J
    I --> J
```

For example, a distributed banking service may process these operations:

1. Deposit $500.
2. Withdraw $100.
3. Transfer $200.

All replicas must process the operations in the same agreed order to maintain equivalent state.

# 🗁 Leader-Based Consensus

Many consensus algorithms use a leader to coordinate decisions.

The leader receives proposals, coordinates replication, and helps participants agree on committed operations.

Other nodes act as followers.

```mermaid
flowchart TD
    A[Client Request] --> B[Leader Node]

    B --> C[Follower A]
    B --> D[Follower B]
    B --> E[Follower C]

    C --> F[Replication Acknowledgment]
    D --> G[Replication Acknowledgment]
    E --> H[Replication Acknowledgment]

    F --> I[Consensus Decision]
    G --> I
    H --> I
```

A leader-based design can simplify coordination because participants have a common node responsible for organizing proposals.

However, the leader can fail or become unreachable.

The protocol must therefore support leadership changes or recovery.

# 🗁 Leader Election and Consensus

Leader election is the process of selecting one node to coordinate a distributed system.

Consensus protocols often use leader election as part of their operation.

The cluster must agree on the valid leader to avoid conflicting leadership decisions.

For example:

```mermaid
flowchart TD
    A[Distributed Cluster] --> B[Leader Election]

    B --> C[Node A]
    B --> D[Node B]
    B --> E[Node C]

    C --> F[Selected Leader]
    D --> G[Follower]
    E --> H[Follower]

    F --> I[Coordinate Operations]
```

Leader election and consensus are closely related, but they are not identical.

Leader election selects a coordinator, while consensus establishes agreement on values or decisions.

# 🗁 Fault Tolerance in Consensus

Consensus algorithms are designed to tolerate specified types and numbers of failures.

Different algorithms have different fault models.

Common failure types include:

* Crash failures.
* Network delays.
* Message loss.
* Temporary disconnections.
* Node restarts.
* Network partitions.

Crash-fault-tolerant consensus algorithms assume that nodes may stop functioning but do not deliberately send malicious or contradictory protocol messages.

Byzantine fault-tolerant algorithms handle a stronger failure model in which participants may behave arbitrarily or maliciously.

# 🗁 Crash Fault Tolerance

Crash Fault Tolerance (CFT) allows a consensus protocol to continue operating when some nodes crash.

A common majority-based approach uses:

$$
N = 2f + 1
$$

Where:

* \(N\) is the total number of voting nodes.
* \(f\) is the maximum number of crash failures the system can tolerate.

Examples:

| Voting Nodes | Crash Failures Tolerated |
|---:|---:|
| 3 | 1 |
| 5 | 2 |
| 7 | 3 |
| 9 | 4 |

The majority quorum is:

$$
Quorum = \left\lfloor \frac{N}{2} \right\rfloor + 1
$$

For example, a five-node cluster requires three votes for a majority decision.

# 🗁 Byzantine Fault Tolerance

Byzantine Fault Tolerance (BFT) addresses situations where nodes may behave arbitrarily.

A Byzantine node might:

* Send conflicting messages.
* Provide incorrect information.
* Ignore protocol rules.
* Attempt to disrupt agreement.
* Pretend to be healthy while behaving maliciously.

A commonly used theoretical bound for classical Byzantine consensus is:

$$
N \geq 3f + 1
$$

Where:

* \(N\) is the total number of participating nodes.
* \(f\) is the maximum number of Byzantine faulty nodes.

Examples:

| Nodes | Byzantine Failures Tolerated |
|---:|---:|
| 4 | 1 |
| 7 | 2 |
| 10 | 3 |
| 13 | 4 |

This bound applies to particular Byzantine fault-tolerant models and assumptions. Practical protocols have additional requirements involving communication, authentication, and timing.

# 🗁 Consensus Algorithms

Several algorithms are widely used to solve consensus problems.

Important examples include:

* Paxos.
* Raft.
* Multi-Paxos.
* Practical Byzantine Fault Tolerance (PBFT).
* Viewstamped Replication.
* Zab.

Each algorithm uses different mechanisms for coordinating nodes and handling failures.

# 🗁 Paxos

Paxos is a family of consensus algorithms designed to help distributed nodes agree on a value despite failures.

It was introduced by Leslie Lamport.

The basic Paxos protocol involves three conceptual roles:

* Proposers.
* Acceptors.
* Learners.

A proposer suggests a value.

Acceptors participate in deciding whether a proposal can be accepted.

Learners discover the chosen value.

```mermaid
flowchart TD
    A[Proposer] --> B[Prepare Request]
    B --> C[Acceptors]

    C --> D[Promise Responses]
    D --> A

    A --> E[Accept Request]
    E --> C

    C --> F[Accepted Value]
    F --> G[Learners]
```

Paxos uses proposal numbers to coordinate competing proposals.

Its protocol preserves safety by preventing conflicting values from being chosen.

# 🗁 Paxos Roles

| Role | Responsibility |
|---|---|
| Proposer | Suggests a value |
| Acceptor | Participates in accepting proposals |
| Learner | Learns the chosen value |

A node may perform multiple roles in an implementation.

# 🗁 Paxos Phases

Basic Paxos is commonly described using two phases.

**Prepare Phase**

1. A proposer selects a proposal number.
2. It sends a prepare request to acceptors.
3. Acceptors promise not to accept lower-numbered proposals.
4. Acceptors report previously accepted proposals when applicable.

**Accept Phase**

1. The proposer determines the value to propose according to the protocol.
2. It sends an accept request.
3. Acceptors evaluate the request.
4. A value is chosen when an appropriate quorum accepts it.

The detailed rules are important because they preserve agreement even when proposers compete or nodes fail.

# 🗁 Raft

Raft is a consensus algorithm designed to be easier to understand and implement than Paxos.

It coordinates a cluster through:

* Leader election.
* Log replication.
* Safety mechanisms.

Raft organizes cluster operation into terms.

Each term represents a period of leadership.

A leader coordinates log replication with followers.

```mermaid
flowchart TD
    A[Raft Cluster] --> B[Leader]
    A --> C[Follower 1]
    A --> D[Follower 2]

    B --> E[Receive Client Command]
    E --> F[Replicate Log Entry]

    F --> C
    F --> D

    C --> G[Acknowledgment]
    D --> H[Acknowledgment]

    G --> I[Commit Entry]
    H --> I

    I --> J[Apply to State Machine]
```

A Raft leader replicates log entries to followers.

An entry is committed when the protocol's commitment conditions are satisfied, normally involving a majority of the cluster.

# 🗁 Raft Node States

Raft defines three node states:

| State | Responsibility |
|---|---|
| Follower | Receives replication and election messages |
| Candidate | Requests votes during an election |
| Leader | Coordinates log replication |

A node may transition between these states as the cluster operates.

# 🗁 Raft Election Process

When a follower stops receiving valid leader communication within its election timeout, it may become a candidate.

The candidate starts an election and requests votes from other nodes.

If it obtains the required majority, it becomes the leader for that term.

```mermaid
stateDiagram-v2
    [*] --> Follower

    Follower --> Candidate: Election timeout
    Candidate --> Leader: Receives majority votes
    Candidate --> Follower: Discovers valid leader
    Candidate --> Candidate: Election timeout

    Leader --> Follower: Higher term discovered
```

Raft uses terms and voting rules to prevent multiple leaders from being valid in the same term.

# 🗁 Paxos vs Raft

| Aspect | Paxos | Raft |
|---|---|---|
| Design | Consensus protocol family | Consensus algorithm |
| Coordination | Proposer and acceptor roles | Leader-based |
| Leadership | Basic Paxos does not require a permanent leader | Uses a leader |
| Replication | Multi-Paxos commonly extends basic Paxos | Replicated log |
| Main emphasis | Agreement safety | Understandable cluster coordination |
| Complexity | Often considered harder to implement | Designed for understandability |

Both are important crash-fault-tolerant consensus approaches.

# 🗁 Consensus and Network Partitions

Network partitions can prevent nodes from communicating with one another.

Consensus protocols generally use quorum mechanisms to prevent separate partitions from independently committing conflicting decisions.

Consider a five-node cluster divided into groups of three and two.

```mermaid
flowchart TD
    A[Five-Node Cluster] --> B[Partition A]
    A --> C[Partition B]

    B --> D[Node 1]
    B --> E[Node 2]
    B --> F[Node 3]

    C --> G[Node 4]
    C --> H[Node 5]

    B --> I[Majority: 3 Nodes]
    C --> J[Minority: 2 Nodes]

    I --> K[Can Obtain Quorum]
    J --> L[Cannot Obtain Quorum]
```

The majority partition may continue committing new operations.

The minority partition cannot obtain the required majority.

This protects the system from conflicting decisions, although operations requiring consensus may become unavailable in the minority partition.

# 🗁 Consensus and Quorum

A quorum is the minimum number of participating nodes required to approve a decision.

For a majority-based voting cluster:

$$
Quorum = \left\lfloor \frac{N}{2} \right\rfloor + 1
$$

A majority quorum provides an important intersection property.

Any two majorities in the same voting configuration must share at least one member.

This property helps prevent conflicting decisions when combined with the protocol's rules for voting and state preservation.

Quorum alone does not implement consensus. The protocol must also define proposal handling, voting rules, log safety, and commitment conditions.

# 🗁 Consensus vs Two-Phase Commit

Consensus and Two-Phase Commit (2PC) solve different problems.

Consensus helps distributed nodes agree on a value or operation order.

Two-Phase Commit coordinates a transaction across multiple participants so they either commit or abort according to the protocol.

| Aspect | Consensus | Two-Phase Commit |
|---|---|---|
| Main purpose | Agreement on decisions | Atomic transaction coordination |
| Participants | Consensus nodes | Transaction participants and coordinator |
| Main phases | Depends on algorithm | Prepare and commit |
| Failure concern | Agreement and progress | Transaction outcome and blocking |
| Common use | Replicated logs and leadership | Distributed transactions |

Consensus algorithms may be used to replicate transaction-coordination state, but consensus and 2PC are not interchangeable.

# 🗁 Consensus in Distributed Databases

Distributed databases use consensus to coordinate important cluster operations.

Examples include:

* Selecting database leaders.
* Replicating transaction logs.
* Coordinating metadata changes.
* Managing membership changes.
* Committing replicated operations.
* Maintaining consistent cluster configuration.

Examples of systems using consensus-related mechanisms include:

| Technology | Consensus or Coordination Mechanism |
|---|---|
| etcd | Raft |
| Consul | Raft |
| CockroachDB | Raft |
| TiDB | Raft through its storage layer |
| ZooKeeper | Zab |
| Apache Kafka | KRaft uses Raft-based metadata coordination |

Specific implementation details vary by product version and deployment configuration.

# 🗁 Consensus in Microservices

Microservices may use consensus-backed infrastructure for shared coordination.

For example, a service discovery platform may maintain cluster membership and leadership information through a consensus protocol.

```mermaid
flowchart TD
    A[Microservices] --> B[Service Discovery]
    B --> C[Consensus Cluster]

    C --> D[Node A]
    C --> E[Node B]
    C --> F[Node C]

    C --> G[Consistent Cluster Metadata]
    G --> H[Service Registration]
    G --> I[Configuration Management]
```

Applications can use this infrastructure to discover services and retrieve consistent configuration information.

Consensus is generally not required for every ordinary microservice-to-microservice request.

# 🗁 Performance Considerations

Consensus introduces communication and coordination overhead.

Its performance depends on:

* Network latency.
* Number of participating nodes.
* Quorum size.
* Leader location.
* Message processing time.
* Disk persistence requirements.
* Network reliability.
* Log replication throughput.

For geographically distributed clusters, communication between regions can significantly increase decision latency.

A system must balance fault tolerance, consistency, geographic distribution, and performance.

# 🗁 Common Consensus Challenges

**Network Delays**

Slow messages can delay elections and agreement.

**Leader Failure**

A failed leader may require a new election.

**Network Partitions**

A partition may prevent some nodes from obtaining quorum.

**Concurrent Proposals**

Multiple proposers or candidates may compete to establish decisions.

**Disk Failures**

Lost or corrupted persistent state can affect recovery and safety.

**Membership Changes**

Adding or removing nodes requires carefully coordinated configuration changes.

**Clock Assumptions**

Some protocols depend on timing for liveness, but safety should not depend on unsound clock assumptions.

# 🗁 Best Practices

* Choose a consensus protocol appropriate for the failure model.
* Use an appropriate number of voting nodes.
* Distribute nodes across independent failure domains.
* Monitor leader changes and election frequency.
* Monitor quorum availability.
* Avoid unnecessary cross-region consensus traffic.
* Persist protocol state according to implementation requirements.
* Use supported membership-change procedures.
* Test node failures and network partitions.
* Understand the difference between safety and liveness.
* Avoid treating quorum as a complete consensus algorithm.
* Document recovery and operational procedures.

# 🗁 Summary

Consensus enables distributed nodes to agree on common values, decisions, and operation sequences despite failures and unreliable communication.

Its fundamental properties include agreement, validity, and termination.

Consensus supports state machine replication, leader election, distributed databases, and coordination systems.

Important algorithms include Paxos, Raft, and Byzantine fault-tolerant protocols.

Quorum mechanisms help prevent conflicting decisions, while fault-tolerance guarantees depend on the protocol's assumptions and supported failure model.

Understanding consensus provides the foundation for studying leader election, distributed locking, replication, and other distributed-system coordination techniques.
