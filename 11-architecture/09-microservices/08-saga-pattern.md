# Saga Pattern

The Saga pattern is a distributed transaction management pattern used to coordinate business operations across multiple independent services.

Instead of executing one global database transaction, a Saga divides a business process into a sequence of local transactions.

Each service commits its own transaction independently. If a later operation fails, the system executes compensating transactions to reverse or mitigate the effects of previously completed operations.

Saga is particularly useful in microservices architectures where each service owns its database and global ACID transactions are undesirable or unavailable.

# 🗁 What Is the Saga Pattern?

A Saga is a sequence of local transactions that collectively implement a business workflow.

Each local transaction:

* Performs a business operation.
* Commits changes to its service-owned database.
* Publishes an event or returns a result.
* Triggers the next transaction in the workflow.

If an operation fails, the Saga executes compensating actions when necessary.

For example, an e-commerce order may involve:

1. Creating an order.
2. Reserving inventory.
3. Processing payment.
4. Creating a shipment.
5. Confirming the order.

If payment fails after inventory reservation, the system releases the reserved inventory and cancels the order.

```mermaid
flowchart TD
    A[Create Order] --> B[Reserve Inventory]
    B --> C[Process Payment]
    C --> D[Create Shipment]
    D --> E[Confirm Order]

    C -->|Failure| F[Release Inventory]
    F --> G[Cancel Order]

    D -->|Failure| H[Refund Payment]
    H --> I[Release Inventory]
    I --> G
```

# 🗁 Why Saga Is Needed

In microservices, each service owns its data and controls its local transactions.

Consider this architecture:

```mermaid
flowchart TD
    O[Order Service] --> ODB[(Order Database)]
    I[Inventory Service] --> IDB[(Inventory Database)]
    P[Payment Service] --> PDB[(Payment Database)]
    S[Shipping Service] --> SDB[(Shipping Database)]
```

A traditional database transaction cannot normally span all these independent databases without additional distributed transaction infrastructure.

Saga provides an alternative by coordinating independent local transactions.

It offers several benefits:

* Avoids holding global database locks.
* Supports independently deployed services.
* Handles long-running business processes.
* Enables asynchronous communication.
* Provides explicit failure recovery.
* Supports eventual consistency.

# 🗁 Saga Components

A Saga implementation commonly contains the following components.

| Component | Responsibility |
|---|---|
| Saga definition | Describes the business workflow |
| Local transaction | Executes one participant's operation |
| Saga coordinator | Controls execution in orchestration |
| Event | Communicates a completed operation |
| Command | Requests a participant operation |
| Compensation | Reverses or mitigates a previous operation |
| Saga state | Stores workflow progress |
| Retry policy | Handles temporary failures |
| Timeout policy | Handles operations that exceed expected duration |
| Recovery mechanism | Resumes or resolves interrupted workflows |

# 🗁 Local Transactions

A local transaction is a database transaction executed by one service.

For example, the Inventory Service may reserve stock:

```sql
BEGIN;

UPDATE inventory
SET available_quantity = available_quantity - 2,
    reserved_quantity = reserved_quantity + 2
WHERE product_id = 101
  AND available_quantity >= 2;

COMMIT;
```

The service should verify that the expected number of rows was updated before reporting success.

The transaction is committed independently of other services.

A Saga coordinates the resulting business process rather than replacing local transaction guarantees.

# 🗁 Saga Execution Lifecycle

A typical Saga moves through several stages.

```mermaid
stateDiagram-v2
    [*] --> Started
    Started --> Running
    Running --> Completed
    Running --> Compensating
    Compensating --> Compensated
    Compensating --> Failed
    Running --> Failed
    Completed --> [*]
    Compensated --> [*]
    Failed --> [*]
```

Possible states include:

| State | Meaning |
|---|---|
| Started | Saga has been created |
| Running | Local transactions are executing |
| Waiting | Waiting for a participant or event |
| Compensating | Reversal actions are executing |
| Completed | All required operations succeeded |
| Compensated | Required compensations completed |
| Failed | Workflow could not be completed |
| Requires Intervention | Automated recovery is insufficient |

State names are implementation-specific. The important requirement is to make workflow progress durable and observable.

# 🗁 Saga Execution Models

There are two major approaches:

* Saga orchestration.
* Saga choreography.

Both coordinate local transactions, but they differ in how workflow progression is controlled.

# 🗁 Saga Orchestration

Orchestration uses a central component called a Saga Orchestrator.

The orchestrator maintains workflow state, sends commands to services, receives responses, and determines the next operation.

```mermaid
flowchart TD
    C[Customer] --> O[Order Service]
    O --> S[Saga Orchestrator]

    S -->|Reserve Inventory| I[Inventory Service]
    I -->|Inventory Reserved| S

    S -->|Process Payment| P[Payment Service]
    P -->|Payment Completed| S

    S -->|Create Shipment| H[Shipping Service]
    H -->|Shipment Created| S

    S -->|Complete Order| O
```

The orchestrator can also initiate compensating actions when a participant fails.

# 🗁 Orchestration Example

Consider an order workflow.

```mermaid
sequenceDiagram
    participant O as Order Service
    participant S as Saga Orchestrator
    participant I as Inventory Service
    participant P as Payment Service
    participant H as Shipping Service

    O->>S: Start Order Saga

    S->>I: Reserve Inventory
    I-->>S: Inventory Reserved

    S->>P: Process Payment
    P-->>S: Payment Completed

    S->>H: Create Shipment
    H-->>S: Shipment Created

    S->>O: Confirm Order
    O-->>S: Order Confirmed
```

The orchestrator tracks each operation and stores the current Saga state.

# 🗁 Orchestration Failure Handling

Suppose payment succeeds, but shipment creation fails.

The orchestrator may initiate the following compensation sequence:

```mermaid
sequenceDiagram
    participant S as Saga Orchestrator
    participant I as Inventory Service
    participant P as Payment Service
    participant H as Shipping Service
    participant O as Order Service

    S->>I: Reserve Inventory
    I-->>S: Reserved

    S->>P: Process Payment
    P-->>S: Payment Completed

    S->>H: Create Shipment
    H-->>S: Shipment Failed

    S->>P: Refund Payment
    P-->>S: Payment Refunded

    S->>I: Release Inventory
    I-->>S: Inventory Released

    S->>O: Cancel Order
    O-->>S: Order Cancelled
```

The compensation order is usually the reverse of the successful forward operations.

However, compensation order must follow business dependencies rather than blindly reversing every operation.

# 🗁 Advantages of Orchestration

* Centralized workflow management.
* Clear execution sequence.
* Explicit compensation logic.
* Easier workflow monitoring.
* Easier handling of complex business processes.
* Centralized timeout and retry policies.
* Durable workflow state can support recovery.

# 🗁 Disadvantages of Orchestration

* Requires an additional coordinator.
* Orchestrator logic can become complex.
* Participant contracts must be maintained.
* A poorly designed orchestrator can become a bottleneck.
* Centralized workflow logic requires careful ownership and testing.

# 🗁 Saga Choreography

Choreography coordinates a Saga through events.

There is no central component controlling the entire workflow.

Each service subscribes to relevant events and publishes new events after completing its local transaction.

```mermaid
flowchart TD
    O[Order Service] -->|OrderCreated| B[Message Broker]

    B --> I[Inventory Service]
    I -->|InventoryReserved| B

    B --> P[Payment Service]
    P -->|PaymentCompleted| B

    B --> H[Shipping Service]
    H -->|ShipmentCreated| B

    B --> O
```

The next participant reacts to the event published by the previous participant.

# 🗁 Choreography Example

```mermaid
sequenceDiagram
    participant O as Order Service
    participant B as Message Broker
    participant I as Inventory Service
    participant P as Payment Service
    participant H as Shipping Service

    O->>B: OrderCreated
    B->>I: OrderCreated

    I->>I: Reserve Inventory
    I->>B: InventoryReserved

    B->>P: InventoryReserved
    P->>P: Process Payment
    P->>B: PaymentCompleted

    B->>H: PaymentCompleted
    H->>H: Create Shipment
    H->>B: ShipmentCreated

    B->>O: ShipmentCreated
```

Each service knows how to react to specific events without knowing the complete workflow implementation.

# 🗁 Choreography Failure Handling

Suppose payment processing fails after inventory has been reserved.

The Payment Service publishes a failure event.

The Inventory Service receives the event and releases the reservation.

The Order Service receives the failure event and cancels the order.

```mermaid
sequenceDiagram
    participant O as Order Service
    participant B as Message Broker
    participant I as Inventory Service
    participant P as Payment Service

    O->>B: OrderCreated
    B->>I: OrderCreated

    I->>I: Reserve Inventory
    I->>B: InventoryReserved

    B->>P: InventoryReserved
    P->>P: Process Payment

    P->>B: PaymentFailed

    B->>I: PaymentFailed
    I->>I: Release Inventory
    I->>B: InventoryReleased

    B->>O: PaymentFailed
    O->>O: Cancel Order
```

# 🗁 Advantages of Choreography

* No central workflow coordinator.
* Event-driven communication.
* Reduced direct service coupling.
* Independent participant development.
* Natural fit for asynchronous systems.
* Useful for straightforward workflows.

# 🗁 Disadvantages of Choreography

* Workflow logic is distributed across services.
* Complex event dependencies become difficult to understand.
* Failure handling can become difficult to trace.
* Event loops and duplicate processing require careful prevention.
* Monitoring the overall workflow requires correlation and tracing.
* Changes to event contracts may affect several participants.

# 🗁 Orchestration vs Choreography

| Characteristic | Orchestration | Choreography |
|---|---|---|
| Workflow control | Central orchestrator | Distributed participants |
| Communication | Commands and responses | Events |
| State management | Usually centralized workflow state | Distributed service state |
| Coupling | Orchestrator knows participant operations | Participants know relevant events |
| Monitoring | Central workflow visibility | Requires distributed observability |
| Complexity | Concentrated in coordinator | Distributed across participants |
| Best suited for | Complex workflows | Simpler event-driven workflows |

A practical design may use both approaches in different parts of the same system.

# 🗁 Forward Transactions

Forward transactions are the normal operations that move a Saga toward completion.

Example:

| Step | Service | Forward operation |
|---|---|---|
| 1 | Order | Create order |
| 2 | Inventory | Reserve stock |
| 3 | Payment | Charge customer |
| 4 | Shipping | Create shipment |
| 5 | Order | Confirm order |

Each operation should be independently committed and safely retryable.

# 🗁 Compensating Transactions

Compensating transactions are business operations that reverse or mitigate previously completed forward operations.

| Forward operation | Compensation |
|---|---|
| Create order | Cancel order |
| Reserve stock | Release stock |
| Charge payment | Refund payment |
| Create shipment | Cancel shipment, if possible |
| Book hotel | Cancel reservation, subject to policy |

A compensation is not necessarily a literal rollback.

For example, a payment refund creates a new financial transaction. It does not erase the original charge.

# 🗁 Compensation Is Not Always Reversible

Some business operations cannot be perfectly reversed.

Examples:

* A shipped product cannot always be recalled.
* An email cannot be unsent.
* A completed bank transfer may require a separate reversal process.
* A discount may have been applied to a completed purchase.
* A third-party reservation may have cancellation fees.

In these cases, compensation may require an alternative business action.

For example, instead of cancelling a shipment, the system may initiate a return process.

# 🗁 Compensation Dependencies

Compensation order should respect business dependencies.

Suppose the forward workflow is:

```text
Reserve Inventory
    ↓
Charge Payment
    ↓
Create Shipment
```

A possible compensation sequence is:

```text
Cancel Shipment
    ↓
Refund Payment
    ↓
Release Inventory
```

The exact sequence depends on business rules and the state of each participant.

A Saga should not execute a compensation for an operation that never successfully completed.

# 🗁 Retryable and Non-Retryable Failures

Not every failure should trigger immediate compensation.

Failures should be classified.

| Failure | Typical handling |
|---|---|
| Temporary network interruption | Retry |
| Service temporarily unavailable | Retry with backoff |
| Rate limit response | Retry after permitted delay |
| Validation error | Do not retry unchanged request |
| Insufficient inventory | Business failure and compensation |
| Payment declined | Business failure and compensation |
| Duplicate request | Return existing result |
| Unknown payment outcome | Reconcile before retrying |

The exact policy depends on the operation and the downstream service contract.

# 🗁 Retry Strategies

A retry policy controls how failed operations are attempted again.

Common strategies include:

**Immediate retry**

Retry immediately for short-lived failures.

**Fixed delay**

Wait for the same duration between attempts.

**Exponential backoff**

Increase the delay after each failed attempt.

A typical exponential backoff calculation is:

$$
d_n = \min(d_{\max}, d_0 \times 2^n)
$$

Where:

* \(d_n\) is the delay for retry attempt \(n\).
* \(d_0\) is the initial delay.
* \(d_{\max}\) is the maximum delay.

**Exponential backoff with jitter**

Add randomness to retry delays to reduce simultaneous retry spikes.

Retries should be bounded and should not continue indefinitely.

# 🗁 Timeout Handling

Every remote operation should have a defined timeout.

A timeout does not necessarily mean the operation failed.

The participant may have completed the operation while its response was delayed or lost.

A safe workflow should distinguish:

* Confirmed success.
* Confirmed failure.
* Unknown outcome.

For an unknown payment outcome, the orchestrator should query payment status using the business transaction identifier before deciding whether to retry or compensate.

# 🗁 Idempotency in Saga

Idempotency prevents repeated commands from creating duplicate business effects.

For example, a reservation command may include a unique operation identifier.

```json
{
  "sagaId": "saga-9001",
  "operationId": "reserve-inventory-9001",
  "orderId": "order-5001",
  "productId": 101,
  "quantity": 2
}
```

The Inventory Service stores the processed operation identifier.

When the same command arrives again, the service returns the existing result rather than reserving stock twice.

Idempotency should be implemented for both forward operations and compensations.

# 🗁 Message Ordering

A Saga may depend on operations occurring in a particular order.

For example:

```text
OrderCreated
    ↓
InventoryReserved
    ↓
PaymentCompleted
    ↓
ShipmentCreated
```

If events arrive out of order, a participant may receive a message before the required business state exists.

Useful strategies include:

* Partitioning messages by aggregate or Saga identifier.
* Including event sequence numbers.
* Validating workflow state before processing.
* Persisting events that arrive too early.
* Rejecting invalid state transitions.
* Using idempotent consumers.

Message ordering guarantees depend on the broker and its configuration.

# 🗁 Duplicate Event Handling

Message brokers commonly use at-least-once delivery.

A consumer may receive the same event multiple times.

Use a durable inbox or processed-message table.

Example:

```sql
CREATE TABLE processed_messages (
    message_id VARCHAR(100) PRIMARY KEY,
    processed_at TIMESTAMP NOT NULL
);
```

The consumer should insert the message identifier and apply its business changes within the same local database transaction.

If the identifier already exists, it can safely recognize the duplicate.

# 🗁 Transactional Outbox in Saga

The Transactional Outbox pattern helps ensure that a service does not commit a local business change while losing its corresponding event.

For example, the Order Service can create an order and an `OrderCreated` outbox record in one database transaction.

```mermaid
flowchart TD
    A[Order Command] --> B[Local Database Transaction]

    B --> C[(Orders Table)]
    B --> D[(Outbox Table)]

    D --> E[Outbox Publisher]
    E --> F[Message Broker]
    F --> G[Inventory Service]
```

The publisher can retry delivery when the broker is temporarily unavailable.

Because duplicate delivery is possible, consumers must still implement idempotency.

# 🗁 Saga State Persistence

A Saga must preserve its progress so that it can recover after application restarts or infrastructure failures.

An orchestration implementation may store:

* Saga identifier.
* Business entity identifier.
* Current workflow state.
* Completed steps.
* Pending operations.
* Compensation progress.
* Retry count.
* Last error.
* Creation and update timestamps.

Example database structure:

```sql
CREATE TABLE saga_instances (
    saga_id VARCHAR(100) PRIMARY KEY,
    order_id VARCHAR(100) NOT NULL,
    status VARCHAR(30) NOT NULL,
    current_step VARCHAR(100),
    created_at TIMESTAMP NOT NULL,
    updated_at TIMESTAMP NOT NULL
);
```

A separate table can record each operation and its result.

```sql
CREATE TABLE saga_steps (
    step_id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    saga_id VARCHAR(100) NOT NULL,
    operation_name VARCHAR(100) NOT NULL,
    status VARCHAR(30) NOT NULL,
    attempt_count INTEGER NOT NULL DEFAULT 0,
    error_message TEXT,
    created_at TIMESTAMP NOT NULL
);
```

The exact schema depends on workflow requirements.

# 🗁 Saga State Transitions

A Saga should enforce valid state transitions.

For example:

```mermaid
stateDiagram-v2
    [*] --> Pending
    Pending --> ReservingInventory
    ReservingInventory --> ProcessingPayment
    ReservingInventory --> Compensating

    ProcessingPayment --> CreatingShipment
    ProcessingPayment --> Compensating

    CreatingShipment --> Completed
    CreatingShipment --> Compensating

    Compensating --> Compensated
    Compensating --> RequiresIntervention

    Completed --> [*]
    Compensated --> [*]
```

Invalid transitions should be rejected rather than silently accepted.

For example, an order should not transition from `Cancelled` to `Completed` because a delayed event arrived.

# 🗁 Concurrency and Race Conditions

Multiple commands or events may attempt to update the same Saga concurrently.

Potential problems include:

* Duplicate compensation.
* Multiple payment requests.
* Conflicting state updates.
* Out-of-order event processing.
* Concurrent workflow completion.

Useful protections include:

* Optimistic concurrency control.
* Database row locking.
* Unique operation identifiers.
* Conditional state transitions.
* Idempotent handlers.
* Per-Saga message partitioning.

For example, a conditional state update can prevent an operation from being completed twice.

```sql
UPDATE saga_instances
SET status = 'Completed',
    updated_at = CURRENT_TIMESTAMP
WHERE saga_id = 'saga-9001'
  AND status = 'CreatingShipment';
```

The application should verify that exactly one row was updated.

# 🗁 Nested Sagas

A complex business process may contain smaller workflows.

For example, an order Saga may invoke a fulfillment workflow that coordinates:

* Warehouse selection.
* Inventory allocation.
* Packaging.
* Shipment creation.

The parent workflow should treat the child workflow as a well-defined operation with a clear result.

Nested workflows should avoid unnecessary complexity and circular dependencies.

# 🗁 Parallel Saga Execution

Some Saga operations can run concurrently when they do not depend on one another.

For example, after creating an order, the system may independently:

* Reserve inventory.
* Calculate shipping eligibility.
* Apply fraud screening.

```mermaid
flowchart TD
    A[Create Order] --> B[Reserve Inventory]
    A --> C[Fraud Screening]
    A --> D[Calculate Shipping]

    B --> E[Join Results]
    C --> E
    D --> E

    E --> F{All Required Steps Successful?}
    F -->|Yes| G[Continue Saga]
    F -->|No| H[Execute Recovery]
```

Parallel execution reduces workflow duration but makes failure handling more complex.

The system must know which operations completed and which compensations are required.

# 🗁 Saga and Eventual Consistency

Saga-based workflows generally provide eventual consistency.

Different services may temporarily hold different views of a business operation.

For example:

* The Order Service records an order as pending.
* The Inventory Service records a reservation.
* The Payment Service has not yet processed payment.

These states may be valid during workflow execution.

Once the Saga completes, the participating services should converge toward the intended business outcome.

Applications should expose meaningful intermediate states rather than pretending that the entire workflow is instantly atomic.

# 🗁 Handling Permanent Failures

Some failures cannot be resolved automatically.

Examples:

* A payment provider remains unavailable.
* A compensation repeatedly fails.
* A third-party service rejects a cancellation.
* A reservation expires before recovery.
* Required business data is no longer available.

The Saga should enter a durable failure or intervention state.

Operational teams may need to:

1. Inspect the Saga history.
2. Identify the failed operation.
3. Verify the real business state.
4. Execute an approved corrective action.
5. Resume or terminate the workflow.
6. Record the resolution for auditing.

Never assume that a failed compensation means the original operation was undone.

# 🗁 Dead Letter Queues

A Dead Letter Queue (DLQ) stores messages that cannot be successfully processed after configured delivery attempts or other failure conditions.

```mermaid
flowchart TD
    A[Message Broker] --> B[Consumer]
    B --> C{Processing Successful?}

    C -->|Yes| D[Commit Result]
    C -->|No| E[Retry]

    E --> F{Retry Limit Reached?}
    F -->|No| B
    F -->|Yes| G[Dead Letter Queue]

    G --> H[Investigation and Recovery]
```

A DLQ should support:

* Error inspection.
* Message metadata.
* Retry history.
* Controlled replay.
* Duplicate protection.
* Operational alerts.

Moving a message to a DLQ does not automatically resolve its Saga.

The workflow must remain visible and recoverable.

# 🗁 Saga Observability

Monitoring is essential because Saga execution spans multiple services.

Useful identifiers include:

* Saga ID.
* Order ID.
* Correlation ID.
* Operation ID.
* Event ID.
* Trace ID.

Useful metrics include:

| Metric | Purpose |
|---|---|
| Saga completion rate | Measures successful workflows |
| Saga failure rate | Tracks unsuccessful workflows |
| Compensation rate | Measures recovery activity |
| Average Saga duration | Measures workflow latency |
| Pending Saga count | Tracks unfinished workflows |
| Retry count | Detects transient failures |
| Timeout count | Identifies slow operations |
| DLQ message count | Tracks messages requiring investigation |
| Intervention count | Measures manual recovery workload |

Distributed tracing should connect commands, events, and service operations using shared trace context.

# 🗁 Saga Testing Strategies

Saga testing should cover successful execution and failure recovery.

**Happy-path testing**

Verify that all forward transactions complete successfully.

**Compensation testing**

Verify that compensating operations execute in the correct order.

**Timeout testing**

Simulate delayed responses and ambiguous outcomes.

**Duplicate delivery testing**

Deliver the same event more than once.

**Out-of-order testing**

Deliver events in an unexpected sequence.

**Crash recovery testing**

Restart a participant or orchestrator during workflow execution.

**Concurrency testing**

Execute multiple workflows against shared resources.

**Permanent failure testing**

Verify behavior when retries and compensation cannot resolve the issue.

**Reconciliation testing**

Verify that inconsistent business records can be detected and corrected.

# 🗁 Implementing Saga in Node.js

The following simplified example demonstrates orchestration using asynchronous service functions.

It focuses on workflow control. Production implementations should also persist Saga state, use durable messaging, implement idempotency, and handle uncertain outcomes.

```javascript
async function executeOrderSaga(order) {
  const completedSteps = [];

  try {
    await inventoryService.reserve(order);
    completedSteps.push("inventory");

    await paymentService.charge(order);
    completedSteps.push("payment");

    await shippingService.createShipment(order);
    completedSteps.push("shipping");

    await orderService.confirm(order.id);

    return {
      status: "COMPLETED",
      orderId: order.id,
    };
  } catch (error) {
    const compensationErrors = [];

    const compensations = {
      shipping: () =>
        shippingService.cancelShipment(order),

      payment: () =>
        paymentService.refund(order),

      inventory: () =>
        inventoryService.release(order),
    };

    for (const step of completedSteps.reverse()) {
      try {
        await compensations[step]();
      } catch (compensationError) {
        compensationErrors.push({
          step,
          message: compensationError.message,
        });
      }
    }

    if (compensationErrors.length > 0) {
      return {
        status: "REQUIRES_INTERVENTION",
        orderId: order.id,
        compensationErrors,
      };
    }

    await orderService.cancel(order.id);

    return {
      status: "COMPENSATED",
      orderId: order.id,
      error: error.message,
    };
  }
}
```

This example demonstrates the basic control flow but has important production limitations:

* Completed steps exist only in memory.
* A process crash can lose workflow progress.
* A timeout may leave an operation's actual result unknown.
* Retries are not implemented.
* Duplicate execution is not protected.
* Compensation may fail or require manual recovery.
* Concurrent executions are not coordinated.

A production Saga should use durable workflow state and reliable communication.

# 🗁 Saga Implementation Best Practices

* Define explicit workflow states.
* Persist Saga progress.
* Give every Saga a unique identifier.
* Give every operation a stable identifier.
* Make forward operations idempotent.
* Make compensating operations idempotent.
* Define timeout and retry policies.
* Distinguish confirmed failure from unknown outcomes.
* Use an outbox for reliable event publication.
* Use inbox or deduplication for message processing.
* Validate state transitions.
* Handle duplicate and out-of-order events.
* Design compensations around business rules.
* Support manual intervention.
* Monitor workflow execution.
* Test process restarts and partial failures.
* Avoid unnecessary workflow dependencies.

# 🗁 Common Saga Anti-Patterns

**No durable workflow state**

A process restart causes the system to lose track of completed operations.

**Blind compensation**

The system reverses operations without verifying their actual completion state.

**Non-idempotent operations**

Repeated commands create duplicate reservations or payments.

**Unlimited retries**

Persistent failures generate excessive traffic and resource consumption.

**Missing timeout policies**

Workflows remain stuck indefinitely.

**Uncontrolled choreography**

Event dependencies become difficult to understand and maintain.

**Over-centralized orchestration**

The orchestrator contains unrelated business logic and becomes difficult to evolve.

**Ignoring compensation failures**

The workflow reports cancellation even though some business effects remain active.

**No operational recovery process**

Failed workflows require manual database modifications without a controlled procedure.

# 🗁 When to Use Saga

Saga is appropriate when:

* A business workflow spans multiple service-owned databases.
* Operations cannot be completed in one local transaction.
* Long-running processes are involved.
* Eventual consistency is acceptable.
* Business actions have meaningful compensating operations.
* Services need independent deployment and operation.
* A workflow requires explicit recovery from partial failure.

# 🗁 When Saga May Not Be Appropriate

Saga may be unnecessary when:

* All required changes belong to one service and one database.
* A local ACID transaction is sufficient.
* Strong global atomicity is mandatory and compatible transactional infrastructure is available.
* The workflow has no acceptable compensation or recovery strategy.
* The business process is too simple to justify orchestration infrastructure.

The choice should follow the actual consistency and business requirements.

# 🗁 Practical Saga Design Checklist

* [ ] Business workflow is documented.
* [ ] Forward transactions are identified.
* [ ] Compensation actions are defined.
* [ ] Orchestration or choreography is selected.
* [ ] Workflow state is persisted.
* [ ] Every Saga has a unique identifier.
* [ ] Every operation supports idempotency.
* [ ] Compensation operations support idempotency.
* [ ] Retry policies are bounded.
* [ ] Timeouts are configured.
* [ ] Unknown operation outcomes are reconciled.
* [ ] Event publication is reliable.
* [ ] Duplicate messages are handled.
* [ ] Message ordering requirements are documented.
* [ ] Invalid state transitions are rejected.
* [ ] Compensation failures are recoverable.
* [ ] Manual intervention procedures exist.
* [ ] Distributed tracing is enabled.
* [ ] Failure scenarios are tested.

# 🗁 Summary

The Saga pattern coordinates distributed business workflows through a sequence of independent local transactions.

Its two primary execution models are:

* **Orchestration:** A central coordinator controls workflow execution.
* **Choreography:** Services react to events and coordinate through message exchange.

Important Saga implementation concepts include:

* Forward transactions.
* Compensating transactions.
* Durable workflow state.
* Idempotency.
* Retry and timeout policies.
* Transactional outbox and inbox.
* Event ordering.
* Failure recovery.
* Eventual consistency.
* Observability and reconciliation.

Saga is a foundational pattern for building reliable microservices workflows without requiring one global database transaction.
