# Distributed Transactions

Distributed transactions coordinate business operations that involve multiple independent services or data stores.

In a monolithic application, several database operations can often participate in one local transaction. The database provides atomicity, consistency, isolation, and durability through ACID guarantees.

In microservices architecture, each service owns its database and controls its transactions independently. A business operation that spans multiple services cannot normally rely on one ordinary database transaction.

For example, placing an order may involve:

* Creating an order.
* Reserving inventory.
* Processing payment.
* Creating a shipment.

Each operation belongs to a different service and may use a different database.

Distributed transaction patterns coordinate these operations while handling partial failures, network interruptions, retries, and consistency requirements.

# 🗁 What Is a Distributed Transaction?

A distributed transaction is a logical business operation that involves multiple independently managed transactional resources.

Each participant performs part of the overall operation.

```mermaid
flowchart TD
    C[Customer Places Order] --> O[Order Service]
    O --> I[Inventory Service]
    O --> P[Payment Service]
    O --> S[Shipping Service]

    I --> IDB[(Inventory Database)]
    P --> PDB[(Payment Database)]
    O --> ODB[(Order Database)]
    S --> SDB[(Shipping Database)]
```

The overall business operation may succeed only when several participating operations complete successfully.

However, failures can happen after some services have already committed their local transactions.

This creates the central challenge of distributed transaction management.

# 🗁 Local Transactions vs Distributed Transactions

| Characteristic | Local Transaction | Distributed Transaction |
|---|---|---|
| Participants | One transactional resource | Multiple resources |
| Transaction boundary | One database or resource | Multiple databases or services |
| Coordination | Local database engine | Distributed coordinator or workflow |
| Failure handling | Database rollback | Coordination and recovery |
| Network dependency | Usually limited | Often significant |
| Complexity | Relatively low | Higher |
| Consistency | Local ACID guarantees | Depends on coordination strategy |

A distributed business transaction does not automatically provide global ACID guarantees. The architecture must explicitly choose how atomicity, consistency, isolation, and recovery are achieved.

# 🗁 Why Distributed Transactions Are Needed

Microservices separate business responsibilities and data ownership.

However, many business processes still require coordinated changes.

Examples include:

**E-commerce**

* Create an order.
* Reserve inventory.
* Charge the customer.
* Arrange shipping.

**Banking**

* Debit one account.
* Credit another account.
* Record transaction history.

**Travel booking**

* Reserve a flight.
* Reserve a hotel.
* Process payment.

**Subscription management**

* Create a subscription.
* Process initial payment.
* Activate access.
* Schedule recurring billing.

These workflows need reliable coordination despite independent service boundaries.

# 🗁 Distributed Transaction Challenges

Distributed transactions introduce several challenges.

**Partial failure**

Some services may commit successfully while another service fails.

**Network failure**

A request or response may be lost even though the operation completed.

**Timeout ambiguity**

A caller may not know whether a timed-out operation was committed.

**Duplicate requests**

Retries may cause the same operation to execute more than once.

**Concurrent operations**

Multiple transactions may modify related business data simultaneously.

**Data inconsistency**

Different services may temporarily or permanently disagree about a business operation.

**Recovery complexity**

A failed workflow may require retries, compensation, reconciliation, or manual intervention.

# 🗁 ACID Properties in Distributed Systems

ACID describes four important database transaction properties.

| Property | Meaning |
|---|---|
| Atomicity | A transaction is treated as one indivisible unit |
| Consistency | A transaction preserves defined data invariants |
| Isolation | Concurrent transactions do not violate isolation guarantees |
| Durability | Committed changes survive failures according to the database's guarantees |

A local database transaction can provide ACID guarantees within its own transactional boundary.

A distributed workflow involving multiple services must determine how these properties apply across participants.

For example, a Saga can preserve local ACID transactions while allowing the overall business workflow to progress through multiple committed steps.

# 🗁 Two-Phase Commit (2PC)

Two-Phase Commit is a distributed transaction protocol that coordinates participants through a central transaction coordinator.

It consists of two phases:

* Prepare phase.
* Commit or abort phase.

The coordinator asks all participants to prepare their transactions before deciding whether the distributed transaction can commit.

# 🗁 Prepare Phase

During the prepare phase, the coordinator requests each participant to prepare its local transaction.

Each participant:

1. Executes the required operations.
2. Checks whether it can commit.
3. Persists the necessary transaction state.
4. Holds required resources.
5. Responds with a prepared or failed result.

```mermaid
sequenceDiagram
    participant C as Coordinator
    participant A as Database A
    participant B as Database B

    C->>A: Prepare Transaction
    C->>B: Prepare Transaction

    A->>A: Execute and Prepare
    B->>B: Execute and Prepare

    A-->>C: Prepared
    B-->>C: Prepared
```

A participant that reports `Prepared` promises that it can commit later, subject to the protocol and its recovery guarantees.

# 🗁 Commit Phase

If all participants successfully prepare, the coordinator sends a commit instruction.

```mermaid
sequenceDiagram
    participant C as Coordinator
    participant A as Database A
    participant B as Database B

    C->>A: Prepare
    C->>B: Prepare

    A-->>C: Prepared
    B-->>C: Prepared

    C->>A: Commit
    C->>B: Commit

    A-->>C: Committed
    B-->>C: Committed
```

If a participant cannot prepare, the coordinator can decide to abort the transaction and instruct participants to roll back.

```mermaid
sequenceDiagram
    participant C as Coordinator
    participant A as Database A
    participant B as Database B

    C->>A: Prepare
    C->>B: Prepare

    A-->>C: Prepared
    B-->>C: Failed

    C->>A: Abort
    C->>B: Abort

    A-->>C: Rolled Back
    B-->>C: Rolled Back
```

# 🗁 Two-Phase Commit Failure Scenarios

Two-Phase Commit requires careful handling of failures.

| Failure | Possible consequence |
|---|---|
| Participant fails before preparing | Transaction may abort |
| Participant fails after preparing | It may need recovery before completing |
| Coordinator fails before decision | Participants may wait for recovery |
| Coordinator fails after commit decision | Participants need to discover and apply the durable decision |
| Network partition | Messages and acknowledgments may be delayed or lost |

A prepared participant may hold locks and other resources while waiting for the coordinator's decision.

This can reduce availability and increase resource contention.

# 🗁 Advantages and Disadvantages of 2PC

**Advantages**

* Coordinates atomic commit across supported participants.
* Provides a clear commit or abort decision.
* Useful when strong transactional guarantees are required.
* Can integrate with transactional database resources.

**Disadvantages**

* Blocking behavior during coordinator failures.
* Increased network communication.
* Resource locks may remain held.
* More complex infrastructure.
* Reduced availability under some failure conditions.
* Participants must support the required transaction protocol.

Two-Phase Commit is not inherently impossible in microservices, but it can conflict with the independence and availability goals of many microservice architectures.

# 🗁 Three-Phase Commit (3PC)

Three-Phase Commit extends Two-Phase Commit by adding an intermediate phase called `Pre-Commit`.

Its phases are:

* Can Commit.
* Pre-Commit.
* Do Commit.

```mermaid
flowchart TD
    A[Start Transaction] --> B[Can Commit]
    B --> C{All Participants Ready?}

    C -->|No| X[Abort]
    C -->|Yes| D[Pre-Commit]

    D --> E{Pre-Commit Successful?}
    E -->|No| X
    E -->|Yes| F[Do Commit]

    F --> G[Transaction Committed]
```

The additional phase is intended to reduce blocking under certain failure assumptions.

However, Three-Phase Commit still depends on assumptions about network delays and failures. It does not eliminate the problems caused by arbitrary network partitions or all coordinator failures.

It is less commonly used in practical microservice application workflows than Saga-based coordination.

# 🗁 Saga Pattern

The Saga pattern manages a distributed business transaction as a sequence of local transactions.

Each participating service commits its own transaction independently.

If a later step fails, compensating transactions are executed to reverse or mitigate earlier business effects.

Example:

```mermaid
flowchart TD
    A[Create Order] --> B[Reserve Inventory]
    B --> C[Process Payment]
    C --> D[Create Shipment]

    D --> E[Order Completed]

    B -->|Failure| F[Cancel Order]
    C -->|Failure| G[Release Inventory]
    G --> H[Cancel Order]
    D -->|Failure| I[Refund Payment]
    I --> J[Release Inventory]
    J --> K[Cancel Order]
```

A Saga does not hold one global database transaction open throughout the workflow.

Instead, it coordinates multiple local transactions and compensations.

# 🗁 Saga Participants

A Saga consists of several important elements.

| Element | Responsibility |
|---|---|
| Local transaction | Performs a participant's business operation |
| Saga coordinator | Controls workflow progression in orchestration |
| Event or command | Communicates the next action |
| Compensation | Reverses or mitigates a completed business action |
| Saga state | Tracks workflow progress |
| Timeout handling | Detects operations that take too long |
| Retry handling | Attempts recoverable operations again |

A compensation is a new business operation, not necessarily a literal database rollback.

For example, refunding a payment creates a new financial transaction rather than deleting the original charge.

# 🗁 Saga Orchestration

In orchestration, a central coordinator controls the sequence of operations.

It sends commands to participating services and determines what should happen after each response.

```mermaid
flowchart TD
    O[Order Service] --> C[Saga Orchestrator]

    C --> I[Reserve Inventory]
    I --> C

    C --> P[Process Payment]
    P --> C

    C --> S[Create Shipment]
    S --> C

    C --> F[Complete Order]
```

The orchestrator maintains the workflow state and coordinates compensating actions when required.

**Advantages**

* Centralized workflow visibility.
* Explicit business process definition.
* Easier to understand complex sequences.
* Clear timeout and failure handling.
* Easier operational monitoring of workflow state.

**Disadvantages**

* The orchestrator requires maintenance.
* Workflow logic can become overly centralized.
* The coordinator may become tightly coupled to participant contracts.
* Additional infrastructure is required.

# 🗁 Saga Choreography

In choreography, participants communicate through events without a central workflow coordinator.

Each service reacts to events and publishes new events after completing its work.

```mermaid
flowchart TD
    O[Order Service] -->|OrderCreated| B[Message Broker]

    B --> I[Inventory Service]
    I -->|InventoryReserved| B

    B --> P[Payment Service]
    P -->|PaymentCompleted| B

    B --> S[Shipping Service]
    S -->|ShipmentCreated| B

    B --> O
```

**Advantages**

* Loose coupling between participants.
* No central orchestration component.
* Natural event-driven integration.
* Suitable for relatively simple workflows.

**Disadvantages**

* Workflow behavior becomes distributed.
* Understanding the complete process can be difficult.
* Event dependencies can become complicated.
* Debugging requires distributed tracing.
* Failure recovery may be harder to coordinate.

# 🗁 Orchestration vs Choreography

| Characteristic | Orchestration | Choreography |
|---|---|---|
| Workflow control | Central coordinator | Distributed participants |
| Communication | Commands and responses | Events |
| Workflow visibility | More centralized | Distributed |
| Coupling | Coordinator knows participant contracts | Participants depend on event contracts |
| Complexity | Concentrated in orchestrator | Distributed across services |
| Best suited for | Complex business workflows | Simpler event-driven workflows |

Neither approach is universally superior.

The choice depends on workflow complexity, operational requirements, team structure, and failure-handling needs.

# 🗁 Compensating Transactions

A compensating transaction performs a business action that reverses or mitigates the effect of an earlier transaction.

Example:

| Completed action | Compensation |
|---|---|
| Create order | Cancel order |
| Reserve inventory | Release inventory |
| Charge payment | Refund payment |
| Create shipment | Cancel shipment, if possible |
| Book hotel | Cancel reservation, subject to policy |

Compensation may not perfectly restore the original state.

For example, a shipment may already have left the warehouse. Cancellation might no longer be possible, requiring a different business recovery process.

Compensating actions should therefore be designed around real business rules.

# 🗁 Saga Failure Handling

A Saga must handle more than simple success and failure responses.

Consider a payment request that times out.

The payment service may have completed the charge, but the response may have been lost.

Blindly retrying the request could create a duplicate charge.

A safer workflow uses an idempotency key and queries or reconciles the payment status before deciding what to do next.

```mermaid
flowchart TD
    A[Send Payment Request] --> B{Response Received?}

    B -->|Success| C[Continue Workflow]
    B -->|Failure| D[Handle Payment Failure]

    B -->|Timeout| E[Check Payment Status]
    E --> F{Payment Completed?}

    F -->|Yes| C
    F -->|No| G[Retry Safely or Compensate]
```

A reliable Saga implementation should define:

* Retryable errors.
* Non-retryable errors.
* Operation timeouts.
* Compensation rules.
* Idempotency keys.
* Maximum retry attempts.
* Manual intervention procedures.
* Workflow recovery behavior.

# 🗁 Idempotency in Distributed Transactions

An operation is idempotent when repeating it produces the same intended business result as performing it once.

For example, a payment request can use a unique idempotency key.

```http
POST /api/v1/payments
Idempotency-Key: order-5001-payment
Content-Type: application/json
```

```json
{
  "orderId": 5001,
  "amount": 79.99,
  "currency": "USD"
}
```

The payment service stores the key and associates it with the original result.

If the same request arrives again, the service returns the existing result rather than charging the customer again.

Idempotency is essential for safe retries in distributed workflows.

# 🗁 Transactional Outbox Pattern

The Transactional Outbox pattern addresses the problem of updating a local database and publishing an event reliably.

Without an outbox, a service may commit a database transaction and then fail before publishing the corresponding event.

The outbox records the event within the same database transaction as the business update.

```mermaid
flowchart TD
    A[Business Operation] --> B[Local Transaction]
    B --> C[(Business Table)]
    B --> D[(Outbox Table)]

    D --> E[Outbox Publisher]
    E --> F[Message Broker]
    F --> G[Consumer Service]
```

This pattern does not guarantee that the broker receives each event exactly once. Publishers may deliver duplicates, so consumers should be idempotent.

# 🗁 Transactional Inbox Pattern

The Transactional Inbox pattern helps consumers process messages reliably.

A consumer stores the incoming message identifier and its business changes within one local database transaction.

If the same message is delivered again, the consumer recognizes that it has already been processed.

```mermaid
flowchart TD
    A[Message Broker] --> B[Consumer]
    B --> C[Check Message ID]
    C --> D{Already Processed?}

    D -->|Yes| E[Ignore Duplicate]
    D -->|No| F[Local Transaction]

    F --> G[(Business Data)]
    F --> H[(Inbox Table)]
```

The inbox pattern is useful when message brokers provide at-least-once delivery and consumers need protection against duplicate processing.

# 🗁 Isolation in Distributed Transactions

Isolation controls how concurrent operations interact.

Distributed workflows make isolation difficult because multiple services may update related business concepts independently.

For example:

* Two customers attempt to reserve the final product.
* Two payment requests attempt to settle the same invoice.
* Two workers attempt to process the same order event.

Useful techniques include:

* Database locking.
* Optimistic concurrency control.
* Pessimistic concurrency control.
* Unique constraints.
* Version numbers.
* Idempotency keys.
* Conditional updates.

The appropriate isolation mechanism should be applied at the service that owns the relevant data invariant.

# 🗁 Optimistic Concurrency Control

Optimistic concurrency control allows operations to proceed without holding long-lived locks.

A version number is used to detect conflicting updates.

Example:

```sql
UPDATE inventory
SET available_quantity = 5,
    version = version + 1
WHERE product_id = 101
  AND version = 7;
```

If another transaction has already changed the record, the update may affect zero rows.

The application can then reload the latest state and decide whether to retry.

This approach is useful when conflicts are relatively uncommon.

# 🗁 Pessimistic Concurrency Control

Pessimistic concurrency control locks resources to prevent conflicting operations from modifying them simultaneously.

Example:

```sql
BEGIN;

SELECT available_quantity
FROM inventory
WHERE product_id = 101
FOR UPDATE;

UPDATE inventory
SET available_quantity = available_quantity - 1
WHERE product_id = 101
  AND available_quantity > 0;

COMMIT;
```

The application must still verify whether the update succeeded.

Pessimistic locking can be useful for highly contended data, but excessive locking can reduce throughput and increase deadlock risk.

# 🗁 Distributed Deadlocks

A distributed deadlock occurs when multiple operations wait on one another across different services or transactional resources.

For example:

* Transaction A holds a lock in Service A and waits for Service B.
* Transaction B holds a lock in Service B and waits for Service A.

```mermaid
flowchart TD
    A[Transaction A] -->|Waits for| B[Transaction B]
    B -->|Waits for| A
```

Prevention and mitigation techniques include:

* Consistent resource acquisition order.
* Short transaction durations.
* Lock timeouts.
* Deadlock detection.
* Bounded retries.
* Avoiding unnecessary cross-service locks.

Distributed workflow design should minimize long-running locks across service boundaries.

# 🗁 Synchronous vs Asynchronous Coordination

Distributed transactions can be coordinated synchronously or asynchronously.

| Characteristic | Synchronous | Asynchronous |
|---|---|---|
| Communication | Request and response | Messages or events |
| Client response | Often waits for completion | Can return before full completion |
| Coupling | Stronger runtime dependency | Looser runtime dependency |
| Latency | Depends on participating services | Often lower initial response latency |
| Failure handling | Timeouts and request failures | Retries, acknowledgments, and workflow recovery |
| Complexity | Easier for short workflows | Requires durable state and event handling |

Synchronous coordination may be suitable for short workflows with strict response requirements.

Asynchronous coordination is often better for long-running workflows and independently operating services.

# 🗁 Exactly-Once Processing

Exactly-once processing is frequently discussed in distributed systems, but it requires careful interpretation.

A message broker may provide specific delivery and transaction guarantees, but end-to-end exactly-once business effects are difficult to guarantee across independent systems.

A practical design often combines:

* At-least-once message delivery.
* Idempotent consumers.
* Transactional inbox.
* Transactional outbox.
* Unique business identifiers.
* Reconciliation.

The objective is to ensure that duplicate deliveries do not produce duplicate business effects.

# 🗁 Long-Running Transactions

Some business operations take minutes, hours, or days.

Examples include:

* Loan approval.
* Insurance claims.
* Travel bookings.
* Subscription activation.
* Large procurement workflows.

Holding a database transaction open for the entire business process is generally inappropriate.

A long-running process should instead use durable workflow state and asynchronous coordination.

```mermaid
stateDiagram-v2
    [*] --> Pending
    Pending --> Processing
    Processing --> AwaitingApproval
    AwaitingApproval --> Approved
    AwaitingApproval --> Rejected
    Approved --> Completed
    Rejected --> Cancelled
    Completed --> [*]
    Cancelled --> [*]
```

The workflow should support:

* Durable state persistence.
* Timeouts.
* Retry policies.
* Compensation.
* Manual approval.
* Recovery after service restarts.
* Auditing.

# 🗁 Distributed Transaction Technologies

Several technologies can help implement distributed transaction coordination and workflow management.

| Technology | Relevant capabilities |
|---|---|
| Apache Kafka | Event streaming and message-based coordination |
| RabbitMQ | Message delivery and routing |
| Temporal | Durable workflow orchestration |
| Camunda | Workflow and process orchestration |
| Axon Framework | CQRS and Event Sourcing support |
| Seata | Distributed transaction solutions |
| Narayana | Transaction management and coordination |
| Debezium | Change Data Capture |

These technologies solve different parts of distributed transaction management. Selecting one does not automatically provide a complete business consistency strategy.

# 🗁 Choosing a Distributed Transaction Strategy

The strategy should be selected according to business requirements.

| Requirement | Possible approach |
|---|---|
| One service updates its own database | Local ACID transaction |
| Coordinated commit across compatible transactional resources | Two-Phase Commit |
| Multi-service business workflow | Saga |
| Reliable database-to-event publication | Transactional Outbox |
| Reliable message deduplication | Transactional Inbox |
| Querying multiple service-owned datasets | API Composition or CQRS |
| Long-running business workflow | Durable workflow orchestration |
| Detecting and correcting inconsistencies | Reconciliation |

Avoid choosing distributed transaction protocols simply because multiple services are involved.

First determine which business invariants must be preserved and how quickly changes must become visible.

# 🗁 Practical E-Commerce Example

Consider an order workflow involving Order, Inventory, Payment, and Shipping services.

**Successful workflow**

```mermaid
sequenceDiagram
    participant C as Customer
    participant O as Order Service
    participant I as Inventory Service
    participant P as Payment Service
    participant S as Shipping Service

    C->>O: Place Order
    O->>O: Create Pending Order

    O->>I: Reserve Inventory
    I-->>O: Inventory Reserved

    O->>P: Process Payment
    P-->>O: Payment Successful

    O->>S: Create Shipment
    S-->>O: Shipment Created

    O->>O: Mark Order Confirmed
    O-->>C: Order Confirmed
```

**Payment failure workflow**

```mermaid
sequenceDiagram
    participant O as Order Service
    participant I as Inventory Service
    participant P as Payment Service

    O->>I: Reserve Inventory
    I-->>O: Inventory Reserved

    O->>P: Process Payment
    P-->>O: Payment Failed

    O->>I: Release Inventory
    I-->>O: Inventory Released

    O->>O: Cancel Order
```

This example illustrates Saga-based coordination. Each service performs local transactions, while the overall workflow manages business-level consistency.

# 🗁 Monitoring Distributed Transactions

Distributed workflows require observability across service boundaries.

Useful metrics include:

| Metric | Purpose |
|---|---|
| Workflow completion rate | Measures successful transactions |
| Workflow failure rate | Identifies unsuccessful workflows |
| Compensation rate | Tracks how frequently compensation occurs |
| Transaction duration | Measures workflow completion time |
| Retry count | Identifies unstable operations |
| Timeout count | Detects slow or unavailable participants |
| Pending workflow count | Tracks unfinished operations |
| Duplicate message count | Measures duplicate deliveries |
| Reconciliation failures | Identifies unresolved inconsistencies |

Use correlation IDs and distributed tracing to connect operations across services.

Logs should record workflow identifiers, participant operations, state transitions, and failure reasons without exposing sensitive information.

# 🗁 Common Distributed Transaction Anti-Patterns

**One global transaction for every workflow**

This creates unnecessary coordination and reduces service autonomy.

**Blind retries**

Repeated requests can produce duplicate charges, orders, or reservations.

**Missing compensation**

A failed workflow leaves completed business operations unresolved.

**Non-durable orchestration**

A coordinator loses workflow progress after restarting.

**Ignoring partial failure**

The system assumes all participants succeed or fail together.

**Long-running database locks**

Transactions hold resources while waiting for unrelated services.

**Uncontrolled event delivery**

Consumers process duplicate or out-of-order messages without safeguards.

**No reconciliation**

Inconsistent business records remain undetected.

**Excessive synchronous coordination**

Every workflow depends on multiple services being immediately available.

# 🗁 Distributed Transaction Best Practices

* Keep local transactions inside service ownership boundaries.
* Prefer Saga for appropriate multi-service business workflows.
* Use orchestration when explicit workflow control is valuable.
* Use choreography for suitable event-driven processes.
* Define compensation for every reversible business action.
* Make operations idempotent.
* Use stable transaction and workflow identifiers.
* Apply transactional outbox for reliable event publication.
* Use inbox or deduplication mechanisms where required.
* Configure bounded retries and timeouts.
* Persist long-running workflow state.
* Handle ambiguous outcomes explicitly.
* Monitor partial failures and compensation.
* Implement reconciliation for critical business data.
* Avoid unnecessary global locks and distributed transactions.

# 🗁 Practical Implementation Checklist

* [ ] Business transaction boundaries are documented.
* [ ] Each service has clear ownership of its local transaction.
* [ ] Required business invariants are identified.
* [ ] The coordination strategy is selected.
* [ ] Saga steps and compensations are defined where applicable.
* [ ] Workflow state is durable.
* [ ] Operations support idempotency.
* [ ] Timeouts and retry policies are configured.
* [ ] Duplicate message handling is implemented.
* [ ] Event publication is reliable.
* [ ] Partial failures are handled.
* [ ] Manual recovery procedures exist.
* [ ] Distributed tracing is enabled.
* [ ] Reconciliation is available for critical workflows.
* [ ] Failure scenarios are tested.

# 🗁 Summary

Distributed transactions coordinate business operations across independent services and data stores.

The major approaches include:

* **Local transactions:** Preserve consistency within one service.
* **Two-Phase Commit:** Coordinates atomic commit across compatible transactional participants.
* **Three-Phase Commit:** Adds an intermediate phase under specific failure assumptions.
* **Saga:** Coordinates local transactions through events or orchestration and compensating actions.
* **Transactional Outbox:** Reliably records outgoing events with local database changes.
* **Transactional Inbox:** Helps consumers handle duplicate message delivery.
* **Reconciliation:** Detects and corrects inconsistencies.

A reliable microservices architecture does not require every business workflow to behave like one global database transaction.

Instead, it defines explicit consistency boundaries, coordinates independent operations, and provides reliable recovery when failures occur.
