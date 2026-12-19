# Messaging Patterns

Messaging patterns are reusable architectural solutions for communication between independent components, services, and distributed systems.

They define how messages are produced, routed, consumed, transformed, correlated, processed, and acknowledged.

Messaging patterns help systems achieve:

* Loose coupling between services.
* Asynchronous communication.
* Independent service scaling.
* Reliable message processing.
* Flexible message routing.
* Better fault isolation.
* Improved throughput and resilience.
* Clear separation of responsibilities.

A messaging architecture rarely uses only one pattern. Real-world systems combine multiple patterns based on communication requirements, processing complexity, reliability, and scalability.

# 🗁 What Are Messaging Patterns?

A messaging pattern describes a common interaction strategy between message producers, brokers, consumers, and other processing components.

For example, an e-commerce application might use:

* Request-reply to retrieve an order-processing result.
* Publish-subscribe to distribute order-created events.
* Competing consumers to process orders concurrently.
* Dead-letter queues to isolate repeatedly failing messages.
* Transactional outbox to reliably publish database changes.
* Saga orchestration to coordinate a multi-service business transaction.

A simplified messaging architecture:

```mermaid
flowchart LR
    P[Producer] --> B[Message Broker]
    B --> R[Message Router]
    R --> C1[Consumer A]
    R --> C2[Consumer B]
    R --> C3[Consumer C]
    C1 --> D1[(Database A)]
    C2 --> D2[(Database B)]
    C3 --> D3[(Database C)]
```

# 🗁 Commands, Events, and Messages

Messaging patterns often use different message types. Understanding their semantics is essential before selecting a communication pattern.

| Type | Meaning | Example |
|---|---|---|
| Command | Requests an action | `CreateOrder` |
| Event | Announces something that happened | `OrderCreated` |
| Document | Carries information or a data representation | `CustomerProfile` |
| Message | General communication unit | Any of the above |

**Commands**

Commands express an intention to perform an operation. They are usually directed toward a specific service or handler.

```json
{
  "type": "CreateOrder",
  "orderId": "ORD-1001",
  "customerId": "CUS-101"
}
```

**Events**

Events describe facts that have already happened. They can be distributed to multiple interested consumers.

```json
{
  "type": "OrderCreated",
  "eventId": "EVT-1001",
  "orderId": "ORD-1001",
  "occurredAt": "2026-12-02T08:00:00Z"
}
```

**Documents**

Documents carry structured information that a receiving component can process or store.

```json
{
  "customerId": "CUS-101",
  "name": "John",
  "email": "john@example.com"
}
```

The distinction matters because commands, events, and documents have different ownership, routing, and compatibility requirements.

# 🗁 Messaging Pattern Taxonomy

Messaging patterns can be grouped according to their primary responsibility.

| Category | Patterns |
|---|---|
| Communication | Point-to-point, publish-subscribe, request-reply, fire-and-forget |
| Routing | Content-based routing, topic routing, message filtering |
| Transformation | Message transformation, canonical data model, anti-corruption layer |
| Processing | Competing consumers, pipes and filters, aggregation |
| Reliability | Idempotent receiver, outbox, inbox, retry, dead-letter |
| Coordination | Scatter-gather, routing slip, process manager, saga |
| Ordering | Sequencing, resequencer |
| Performance | Claim-check, priority queues, throttling, backpressure |

# 🗁 Point-to-Point Messaging

Point-to-point messaging delivers a message from a producer to one consumer within a queue-based communication model.

A message is generally processed by one consumer, rather than independently delivered to every consumer.

```mermaid
flowchart LR
    P[Producer] --> Q[Order Queue]
    Q --> C[Order Consumer]
```

Example:

An order service sends a command to a payment-processing queue.

```json
{
  "type": "ProcessPayment",
  "orderId": "ORD-1001",
  "amount": 2500
}
```

A payment consumer retrieves and processes the command.

**Use cases:**

* Payment processing.
* Background jobs.
* Email delivery.
* Document generation.
* Inventory updates.

**Advantages:**

* Clear responsibility for processing.
* Independent producer and consumer lifecycles.
* Natural support for asynchronous work.
* Reduced direct service dependencies.

**Limitations:**

* A message is not automatically broadcast to multiple independent subscribers.
* Consumers must handle duplicate delivery when the broker provides at-least-once delivery.
* Queue configuration and consumer capacity affect throughput.

# 🗁 Competing Consumers

Competing consumers use multiple instances of the same consumer to process messages from a shared queue.

The broker distributes available messages among consumers, allowing work to happen concurrently.

```mermaid
flowchart TD
    P[Producer] --> Q[Job Queue]
    Q --> C1[Consumer Instance 1]
    Q --> C2[Consumer Instance 2]
    Q --> C3[Consumer Instance 3]
    C1 --> R[Processed Jobs]
    C2 --> R
    C3 --> R
```

Example:

A document-processing service has three worker instances consuming jobs from the same queue.

```javascript
async function consumeJob(message) {
  const job = JSON.parse(message.body);

  await processDocument(job.documentId);

  await message.ack();
}
```

Each worker performs the same type of task.

**Use cases:**

* High-volume background processing.
* Image and video processing.
* Bulk imports.
* Report generation.
* Email delivery.

**Advantages:**

* Horizontal scalability.
* Increased processing throughput.
* Better utilization of available resources.

**Limitations:**

* Processing order may not be preserved.
* Shared resources can become bottlenecks.
* Consumers must be safe against duplicate processing.
* Uneven task durations can create processing imbalance.

# 🗁 Publish-Subscribe

Publish-subscribe allows a producer to publish a message to a topic or event channel while multiple independent subscribers receive their own copies.

```mermaid
flowchart TD
    P[Order Service] --> T[Order Events Topic]
    T --> C1[Email Service]
    T --> C2[Inventory Service]
    T --> C3[Analytics Service]
    T --> C4[Notification Service]
```

Example:

When an order is created, several services react independently.

```json
{
  "eventId": "EVT-1001",
  "type": "OrderCreated",
  "orderId": "ORD-1001"
}
```

Subscribers might:

* Send an order confirmation.
* Reserve inventory.
* Update analytics.
* Notify a customer.

The producer does not need to know which services are subscribed.

**Use cases:**

* Domain events.
* Event-driven architectures.
* Notifications.
* Analytics pipelines.
* Cross-service integration.

**Advantages:**

* Loose coupling.
* Multiple independent consumers.
* Easy addition of new subscribers.
* Independent consumer scaling.

**Limitations:**

* Subscribers may process events at different speeds.
* Event ordering requires additional design.
* Failed subscribers need independent recovery.
* Event schema evolution must be managed carefully.

# 🗁 Request-Reply

Request-reply is a messaging pattern in which a requester sends a message and expects a response from a receiver.

Unlike ordinary fire-and-forget communication, the requester needs a way to associate the response with its original request.

Three important concepts are:

* **Reply-to:** Identifies where the response should be sent.
* **Correlation ID:** Identifies the original request.
* **Request ID:** Uniquely identifies a request.

```mermaid
sequenceDiagram
    participant A as Requester
    participant B as Message Broker
    participant C as Responder

    A->>B: Request + Correlation ID
    B->>C: Deliver request
    C->>B: Response + Correlation ID
    B->>A: Deliver response
```

Example:

```javascript
const requestId = crypto.randomUUID();

await broker.publish("payment.requests", {
  requestId,
  correlationId: requestId,
  replyTo: "payment.responses",
  orderId: "ORD-1001"
});
```

The responder returns a correlated response:

```javascript
await broker.publish(message.replyTo, {
  correlationId: message.correlationId,
  status: "approved"
});
```

The requester matches the response using the correlation ID.

**Use cases:**

* Remote service operations.
* Payment authorization.
* Inventory availability checks.
* Asynchronous RPC-style communication.

**Advantages:**

* Supports asynchronous request handling.
* Avoids direct network connections between requester and responder.
* Allows requests and responses to travel through brokers.

**Limitations:**

* Requires correlation management.
* Responses can arrive late or never arrive.
* Timeouts and abandoned requests need handling.
* Long-running requests can consume resources while awaiting responses.

# 🗁 Fire-and-Forget

Fire-and-forget allows a producer to send a message without waiting for a response.

The producer continues its work immediately after sending the message.

```mermaid
flowchart LR
    A[Application] --> B[Message Broker]
    B --> C[Background Consumer]
    A --> D[Continue Execution]
```

Example:

```javascript
async function registerUser(user) {
  await database.users.insert(user);

  await broker.publish("email.notifications", {
    type: "WelcomeEmailRequested",
    email: user.email
  });

  return {
    success: true
  };
}
```

The application does not wait for the email to be delivered.

**Use cases:**

* Welcome emails.
* Activity notifications.
* Analytics events.
* Audit event delivery.
* Non-blocking background tasks.

**Advantages:**

* Low response latency.
* Simple producer-side workflow.
* Reduced synchronous dependencies.

**Limitations:**

* The producer does not receive a business-level processing result.
* Publishing failures must still be handled.
* Important operations need reliable delivery mechanisms.
* The consumer's eventual failure may not be visible to the original caller.

Fire-and-forget does not necessarily mean unreliable delivery. A producer can wait for broker confirmation that a message was accepted while still not waiting for consumer processing.

# 🗁 Message Routing

Message routing determines which destination should receive a message.

A routing component examines message properties and forwards messages to appropriate queues, topics, or consumers.

```mermaid
flowchart TD
    P[Producer] --> R[Message Router]
    R -->|Payment| Q1[Payment Queue]
    R -->|Shipping| Q2[Shipping Queue]
    R -->|Notification| Q3[Notification Queue]
```

Example:

```javascript
function routeMessage(message) {
  switch (message.type) {
    case "ProcessPayment":
      return "payment.queue";

    case "CreateShipment":
      return "shipping.queue";

    case "SendNotification":
      return "notification.queue";

    default:
      return "unmatched.queue";
  }
}
```

**Use cases:**

* Multi-service integrations.
* Business workflow distribution.
* Message classification.
* Multi-tenant systems.

# 🗁 Content-Based Routing

Content-based routing selects a destination by inspecting message contents.

The router uses message attributes, headers, or payload fields to make routing decisions.

```mermaid
flowchart TD
    P[Order Producer] --> R{Order Router}
    R -->|Amount > 10000| H[High Value Queue]
    R -->|Amount <= 10000| N[Standard Queue]
```

Example:

```javascript
function selectQueue(order) {
  if (order.amount > 10000) {
    return "high-value-orders";
  }

  return "standard-orders";
}
```

**Use cases:**

* Order classification.
* Geographic routing.
* Priority-based workflows.
* Tenant-specific processing.

**Advantages:**

* Flexible routing.
* Reduced producer-side routing responsibility.
* Supports complex business rules.

**Limitations:**

* Routing rules can become difficult to maintain.
* Incorrect rules can send messages to the wrong destination.
* Payload changes can break routing logic.

# 🗁 Topic-Based Routing

Topic-based routing uses predefined topics or routing keys to determine which subscribers receive messages.

For example:

```text
orders.created
orders.cancelled
orders.completed
payments.approved
payments.failed
```

A subscriber can subscribe to a specific topic or a group of related topics, depending on the broker's routing capabilities.

```mermaid
flowchart TD
    P[Producer] --> T[Topic Exchange]
    T -->|orders.created| Q1[Order Notifications]
    T -->|payments.failed| Q2[Payment Alerts]
    T -->|orders.*| Q3[Order Analytics]
```

**Use cases:**

* Event distribution.
* Domain-specific subscriptions.
* Service integration.
* Notification systems.

# 🗁 Message Filtering

Message filtering determines whether a message should be delivered to or processed by a particular consumer.

Filtering can happen at the broker, router, or consumer level.

Example:

```javascript
function shouldProcess(message) {
  return (
    message.region === "asia" &&
    message.status === "confirmed"
  );
}

if (shouldProcess(message)) {
  await processOrder(message);
}
```

**Use cases:**

* Regional event processing.
* Subscription preferences.
* Tenant isolation.
* Selective analytics.
* Business rule filtering.

**Routing versus filtering:**

| Routing | Filtering |
|---|---|
| Selects a destination | Determines whether a message is relevant |
| Can distribute to different queues | Can exclude messages from processing |
| Focuses on message destination | Focuses on message eligibility |

A system can use both together.

# 🗁 Message Transformation

Message transformation changes the structure or representation of a message before it reaches its destination.

Transformation may include:

* Renaming fields.
* Converting data types.
* Changing date formats.
* Mapping one schema to another.
* Removing unnecessary fields.
* Enriching a message with additional data.

Example:

Incoming message:

```json
{
  "customer_id": 101,
  "full_name": "John Smith"
}
```

Transformed message:

```json
{
  "customerId": "101",
  "name": "John Smith"
}
```

Example implementation:

```javascript
function transformCustomer(message) {
  return {
    customerId: String(message.customer_id),
    name: message.full_name
  };
}
```

**Use cases:**

* Legacy system integration.
* API-to-event transformations.
* Data normalization.
* Cross-service communication.

**Limitations:**

* Transformation logic can become complex.
* Information can be lost during conversion.
* Schema changes may require coordinated updates.

# 🗁 Canonical Data Model

A canonical data model defines a shared message representation used across multiple systems.

Instead of maintaining a separate transformation for every pair of systems, each system maps its data into a common representation.

```mermaid
flowchart TD
    A[System A] --> TA[Adapter A]
    B[System B] --> TB[Adapter B]
    C[System C] --> TC[Adapter C]

    TA --> M[Canonical Data Model]
    TB --> M
    TC --> M

    M --> X[Target System X]
    M --> Y[Target System Y]
```

For example, multiple systems may represent customer information differently:

* `customer_id`
* `customerNumber`
* `clientId`

A canonical representation might use:

```json
{
  "customerId": "CUS-101",
  "name": "John Smith",
  "email": "john@example.com"
}
```

**Advantages:**

* Reduces point-to-point transformation complexity.
* Provides consistent integration contracts.
* Simplifies multi-system communication.

**Limitations:**

* The shared model can become large.
* Changes require careful governance.
* A generic model may fail to represent domain-specific concepts accurately.

# 🗁 Anti-Corruption Layer

An anti-corruption layer protects one system's domain model from the concepts and structures of another system.

It translates external messages into internal domain representations and translates internal data into the external system's expected format.

```mermaid
flowchart LR
    E[External Legacy System] --> A[Anti-Corruption Layer]
    A --> D[Internal Domain Model]
    D --> A
    A --> E
```

Example:

A legacy billing system uses numeric customer identifiers, while a modern application uses structured customer IDs.

The anti-corruption layer handles this translation without forcing the internal domain model to adopt the legacy representation.

**Use cases:**

* Legacy integrations.
* Domain-driven design.
* Third-party service integration.
* Migration between systems.

# 🗁 Message Aggregation

Message aggregation combines multiple related messages into one logical result.

An aggregator collects messages based on a common identifier, correlation ID, or business key.

```mermaid
flowchart TD
    A[Order Event] --> AG[Message Aggregator]
    B[Payment Event] --> AG
    C[Shipping Event] --> AG
    AG --> R[Complete Order Status]
```

Example:

An order status service waits for three independent events:

```json
{
  "orderId": "ORD-1001",
  "paymentStatus": "approved",
  "shippingStatus": "dispatched",
  "inventoryStatus": "reserved"
}
```

The aggregator produces a combined order status when the required information is available.

**Use cases:**

* Order status composition.
* Financial reconciliation.
* Distributed reporting.
* Multi-service workflow completion.

**Important considerations:**

* Define the aggregation key.
* Track received messages.
* Handle duplicate messages.
* Set completion conditions.
* Define timeout behavior for missing messages.
* Handle late-arriving messages.

# 🗁 Scatter-Gather

Scatter-gather sends requests to multiple services and combines their responses into a single result.

It is useful when information is distributed across independent systems.

```mermaid
flowchart TD
    R[Request Coordinator] --> A[Inventory Service]
    R --> B[Pricing Service]
    R --> C[Shipping Service]

    A --> G[Gather Responses]
    B --> G
    C --> G

    G --> O[Combined Result]
```

Example:

A product availability endpoint requests information from:

* Inventory service.
* Pricing service.
* Shipping service.

It combines their responses into one product availability result.

```javascript
const results = await Promise.all([
  inventory.getAvailability(productId),
  pricing.getPrice(productId),
  shipping.getEstimate(productId)
]);

return {
  inventory: results[0],
  price: results[1],
  shipping: results[2]
};
```

In a messaging-based implementation, the coordinator publishes requests with a shared correlation ID and gathers asynchronous responses.

**Use cases:**

* Product information aggregation.
* Search across multiple services.
* Distributed reporting.
* Multi-source decision making.

**Limitations:**

* Slow services increase total response time.
* Missing responses require timeout policies.
* Partial results need explicit handling.
* Parallel requests increase downstream load.

# 🗁 Claim-Check Pattern

The claim-check pattern avoids placing very large payloads directly into a message.

Instead, the producer stores the payload in external storage and sends a lightweight reference through the messaging system.

```mermaid
flowchart TD
    P[Producer] --> S[(Object Storage)]
    P --> B[Message Broker]
    B --> C[Consumer]
    C --> S
    C --> R[Process Payload]
```

Example:

A producer uploads a large document to object storage and publishes:

```json
{
  "type": "DocumentUploaded",
  "documentId": "DOC-1001",
  "storageKey": "documents/DOC-1001.pdf"
}
```

The consumer retrieves the document using the storage key.

**Use cases:**

* Large file processing.
* Video processing.
* Data exports.
* Image processing.
* Large document workflows.

**Advantages:**

* Smaller messages.
* Reduced broker storage and network overhead.
* Better handling of large payloads.

**Limitations:**

* Consumers need access to external storage.
* Referenced objects must remain available.
* Storage permissions and expiration policies require management.
* The producer must ensure the object is available before publishing its reference.

# 🗁 Routing Slip

A routing slip carries information about the sequence of processing steps a message must follow.

Each processing component handles the message and forwards it to the next destination identified in the routing slip.

```mermaid
flowchart LR
    A[Order Message] --> B[Validate]
    B --> C[Reserve Inventory]
    C --> D[Process Payment]
    D --> E[Create Shipment]
    E --> F[Complete]
```

A simplified routing slip:

```json
{
  "orderId": "ORD-1001",
  "steps": [
    "validate",
    "reserve-inventory",
    "process-payment",
    "create-shipment"
  ],
  "currentStep": 0
}
```

**Use cases:**

* Multi-step processing pipelines.
* Dynamic workflows.
* Integration processes.
* Business process execution.

**Limitations:**

* Workflow state must be maintained.
* Failed steps require recovery strategies.
* Dynamic routing can become difficult to debug.

# 🗁 Process Manager

A process manager coordinates a multi-step business process by tracking its state and deciding what should happen next.

Unlike a simple routing slip, a process manager maintains explicit workflow state and can react to asynchronous events.

```mermaid
flowchart TD
    O[Order Created] --> P[Process Manager]
    P --> I[Request Inventory]
    I --> E1[Inventory Reserved Event]
    E1 --> P
    P --> Pay[Request Payment]
    Pay --> E2[Payment Approved Event]
    E2 --> P
    P --> S[Request Shipment]
    S --> C[Order Completed]
```

Example process state:

```json
{
  "processId": "PROC-1001",
  "orderId": "ORD-1001",
  "state": "AWAITING_PAYMENT",
  "inventoryReserved": true,
  "paymentApproved": false
}
```

**Use cases:**

* Order fulfillment.
* Insurance claims.
* Loan processing.
* Multi-service business workflows.

A process manager is closely related to saga orchestration. It coordinates business operations without requiring a single database transaction across all services.

# 🗁 Pipes and Filters

Pipes and filters divide message processing into independent stages.

Each filter performs one transformation or processing task, then sends its output to the next filter through a pipe.

```mermaid
flowchart LR
    I[Input Message] --> V[Validation Filter]
    V --> T[Transformation Filter]
    T --> E[Enrichment Filter]
    E --> P[Persistence Filter]
    P --> O[Output]
```

Example:

```javascript
async function processOrder(order) {
  const validated = validateOrder(order);

  const transformed = transformOrder(validated);

  const enriched = await enrichOrder(transformed);

  return await saveOrder(enriched);
}
```

Each stage has one responsibility.

**Use cases:**

* Data ingestion.
* ETL pipelines.
* Image processing.
* Log processing.
* Message normalization.

**Advantages:**

* Reusable processing components.
* Easier testing.
* Clear separation of responsibilities.
* Independent optimization of processing stages.

**Limitations:**

* Additional stages introduce latency.
* Intermediate messages require storage or transport.
* Failure recovery across stages needs careful design.

# 🗁 Priority Queue

A priority queue processes messages according to their assigned priority instead of strictly following arrival order.

Example priorities:

| Priority | Message |
|---|---|
| High | Payment failure alert |
| Medium | Order processing |
| Low | Analytics aggregation |

```mermaid
flowchart TD
    P[Producer] --> Q[Priority Queue]
    Q --> H[High Priority Consumer]
    Q --> M[Medium Priority Consumer]
    Q --> L[Low Priority Consumer]
```

**Use cases:**

* Emergency notifications.
* Time-sensitive jobs.
* Premium customer requests.
* Critical background tasks.

**Trade-offs:**

* High-priority messages may delay low-priority messages.
* Continuous high-priority traffic can cause starvation.
* Priority rules must be explicit and consistent.

# 🗁 Idempotent Receiver

An idempotent receiver safely processes the same logical message more than once without producing duplicate business effects.

This is important because message brokers and distributed consumers can encounter redelivery.

For example, a payment request may be delivered twice after a consumer processes it but fails before acknowledging it.

An idempotent receiver checks whether the operation has already been processed.

```mermaid
flowchart TD
    M[Incoming Message] --> C{Already Processed?}
    C -->|Yes| A[Acknowledge Duplicate]
    C -->|No| P[Process Business Operation]
    P --> S[Store Processed Message ID]
    S --> A2[Acknowledge Message]
```

Example:

```javascript
async function processPayment(message) {
  await database.transaction(async (tx) => {
    const existing = await tx.processedMessages.findOne({
      messageId: message.messageId
    });

    if (existing) {
      return;
    }

    await chargeCustomer(
      tx,
      message.orderId,
      message.amount
    );

    await tx.processedMessages.insert({
      messageId: message.messageId
    });
  });
}
```

The business operation and deduplication record should be committed atomically whenever possible.

**Use cases:**

* Payment processing.
* Order creation.
* Inventory updates.
* Financial transactions.
* Any at-least-once message processing workflow.

**Important considerations:**

* Use a stable message or business-operation identifier.
* Store deduplication records durably.
* Enforce uniqueness at the database level.
* Define how long deduplication records must be retained.
* Make external side effects idempotent where possible.

# 🗁 Transactional Outbox

The transactional outbox pattern ensures that a database update and the intention to publish a message are committed together.

Without an outbox, a service can update its database successfully but fail before publishing the corresponding event.

This creates inconsistent state between the database and message broker.

```mermaid
flowchart TD
    A[Application] --> T[Database Transaction]
    T --> D[(Business Data)]
    T --> O[(Outbox Table)]
    O --> P[Outbox Publisher]
    P --> B[Message Broker]
    B --> C[Consumers]
```

Example database transaction:

```sql
BEGIN;

INSERT INTO orders (
    id,
    customer_id,
    status
)
VALUES (
    'ORD-1001',
    'CUS-101',
    'CREATED'
);

INSERT INTO outbox (
    event_id,
    event_type,
    payload
)
VALUES (
    'EVT-1001',
    'OrderCreated',
    '{"orderId":"ORD-1001"}'
);

COMMIT;
```

An independent publisher reads unpublished outbox records and publishes them to the broker.

After successful publication, the publisher marks the record as published.

**Advantages:**

* Prevents database updates from being separated from event recording.
* Avoids requiring a distributed transaction between the database and broker.
* Supports reliable event publication.

**Limitations:**

* Requires an outbox publishing process.
* Published messages may be duplicated if the publisher crashes after sending but before updating the record.
* Consumers should therefore support idempotent processing.
* Outbox cleanup and monitoring are necessary.

# 🗁 Transactional Inbox

The transactional inbox pattern records incoming messages before or during business processing to support reliable deduplication.

It helps prevent the same logical message from being applied multiple times.

```mermaid
flowchart TD
    M[Incoming Message] --> I[(Inbox Table)]
    I --> C{Already Received?}
    C -->|Yes| A[Acknowledge]
    C -->|No| T[Database Transaction]
    T --> D[Update Business Data]
    T --> S[Mark Inbox Processed]
    S --> A
```

Example:

```sql
BEGIN;

INSERT INTO inbox (
    message_id,
    status
)
VALUES (
    'MSG-1001',
    'PROCESSING'
)
ON CONFLICT (message_id) DO NOTHING;

-- Continue only if this transaction inserted a new message.

UPDATE orders
SET status = 'CONFIRMED'
WHERE id = 'ORD-1001';

UPDATE inbox
SET status = 'PROCESSED'
WHERE message_id = 'MSG-1001';

COMMIT;
```

A production implementation should verify whether the inbox insert actually created a new row before applying the business update.

**Use cases:**

* Reliable event consumers.
* Financial workflows.
* Order processing.
* Cross-service integrations.
* Duplicate message protection.

**Outbox versus inbox:**

| Pattern | Main responsibility |
|---|---|
| Transactional outbox | Reliably record outgoing messages |
| Transactional inbox | Reliably record and deduplicate incoming messages |

They can be combined to build reliable service-to-service communication.

# 🗁 Saga Choreography and Orchestration

A saga coordinates a business transaction across multiple services without relying on a single distributed database transaction.

Two common coordination approaches are choreography and orchestration.

**Choreography**

Each service reacts to events and publishes subsequent events.

```mermaid
flowchart LR
    O[Order Service] -->|OrderCreated| I[Inventory Service]
    I -->|InventoryReserved| P[Payment Service]
    P -->|PaymentApproved| S[Shipping Service]
    S -->|ShipmentCreated| C[Order Completed]
```

There is no central coordinator deciding every step.

**Orchestration**

A central orchestrator manages the workflow and sends commands to participating services.

```mermaid
flowchart TD
    O[Order Saga Orchestrator] --> I[Inventory Service]
    I --> O
    O --> P[Payment Service]
    P --> O
    O --> S[Shipping Service]
    S --> O
```

**Compensation**

If a step fails after earlier steps have succeeded, the saga may execute compensating operations.

For example:

* Release reserved inventory.
* Refund an approved payment.
* Cancel a shipment request.

**Choose choreography when:**

* The workflow is relatively simple.
* Services can react independently to events.
* A decentralized design is preferred.

**Choose orchestration when:**

* The workflow has many steps.
* Centralized process visibility is important.
* Complex failure and compensation rules exist.

# 🗁 Event Notification

Event notification publishes a small event indicating that something has happened.

The consumer receives the event and retrieves additional information from the originating service if necessary.

Example:

```json
{
  "eventId": "EVT-1001",
  "type": "OrderUpdated",
  "orderId": "ORD-1001"
}
```

The consumer may call the order service to retrieve the latest order details.

**Advantages:**

* Small event payloads.
* Reduced data duplication.
* Producers retain control over detailed data access.

**Limitations:**

* Consumers may need additional service calls.
* The source service can become a read bottleneck.
* The retrieved state may differ from the state at event publication time.

# 🗁 Event-Carried State Transfer

Event-carried state transfer includes the relevant business data directly in the event.

Instead of retrieving additional information from the producer, consumers use the event payload to update their own local representations.

Example:

```json
{
  "eventId": "EVT-1002",
  "type": "CustomerUpdated",
  "customer": {
    "customerId": "CUS-101",
    "name": "John Smith",
    "email": "john@example.com"
  }
}
```

**Advantages:**

* Fewer synchronous service calls.
* Better consumer autonomy.
* Efficient local read models.
* Supports independently maintained data projections.

**Limitations:**

* Larger event payloads.
* More data duplication.
* Schema evolution requires care.
* Sensitive data must be distributed only to authorized consumers.

**Comparison:**

| Event notification | Event-carried state transfer |
|---|---|
| Contains a reference or small notification | Contains relevant business state |
| Consumer may fetch more data | Consumer can process the included data |
| Less duplicated data | More duplicated data |
| Greater dependency on producer availability for reads | Greater consumer autonomy |

# 🗁 Message Sequencing

Message sequencing ensures that messages belonging to the same logical workflow are processed in the required order.

Example:

```text
OrderCreated
OrderConfirmed
OrderDispatched
OrderDelivered
```

Processing `OrderDelivered` before `OrderCreated` may produce incorrect business state.

A message can include sequence information:

```json
{
  "orderId": "ORD-1001",
  "sequenceNumber": 3,
  "type": "OrderDispatched"
}
```

**Common techniques:**

* Partitioning messages by business key.
* Using broker-supported ordered queues.
* Assigning sequence numbers.
* Tracking the last processed sequence.
* Serializing processing for individual entities.

Ordering guarantees often apply only within a queue, partition, or session rather than across the entire messaging system.

# 🗁 Resequencer

A resequencer receives messages that may arrive out of order and releases them in the required sequence.

```mermaid
flowchart TD
    A[Message 3] --> R[Resequencer]
    B[Message 1] --> R
    C[Message 2] --> R

    R --> O1[Message 1]
    O1 --> O2[Message 2]
    O2 --> O3[Message 3]
```

Example:

Messages arrive in this order:

```text
3, 1, 2
```

The resequencer releases them as:

```text
1, 2, 3
```

**Use cases:**

* Ordered business workflows.
* Financial event processing.
* Distributed data synchronization.
* Systems with parallel message processing.

**Limitations:**

* Requires buffering.
* Missing messages can block progress.
* A timeout or gap-resolution policy is necessary.
* Buffer size and retention must be controlled.

# 🗁 Retry and Dead-Letter Patterns

Retry and dead-letter patterns help recover from message-processing failures.

A retry mechanism attempts to process a failed message again, while a dead-letter queue isolates messages that cannot be successfully processed.

```mermaid
flowchart TD
    M[Incoming Message] --> C[Consumer]
    C --> P{Processing Successful?}
    P -->|Yes| A[Acknowledge]
    P -->|No| R[Retry]
    R --> C
    R -->|Retry Limit Reached| D[Dead-Letter Queue]
```

**Recommended practices:**

* Use bounded retries.
* Apply exponential backoff.
* Distinguish transient failures from permanent failures.
* Preserve the original message and error details.
* Provide a controlled replay process.
* Avoid retrying invalid messages indefinitely.

These patterns should be designed alongside idempotent message processing.

# 🗁 Backpressure and Throttling

Backpressure controls the rate at which messages enter or move through a processing system when consumers cannot keep up.

Throttling deliberately limits processing or message consumption to protect downstream resources.

```mermaid
flowchart TD
    P[High Volume Producer] --> Q[Message Queue]
    Q --> L[Rate Limiter]
    L --> C[Consumer]
    C --> D[Downstream Service]
```

Example:

A consumer limits requests to an external API to 100 requests per minute.

```javascript
async function processMessages(messages) {
  for (const message of messages) {
    await rateLimiter.acquire();

    await externalApi.process(message);
  }
}
```

**Use cases:**

* Protecting external APIs.
* Managing database capacity.
* Handling traffic spikes.
* Preventing consumer overload.

Backpressure and throttling are particularly important when a messaging system connects components with different processing capacities.

# 🗁 Combining Messaging Patterns

Messaging patterns are complementary. A production architecture often combines several patterns to satisfy different requirements.

Example: an order-processing architecture.

```mermaid
flowchart TD
    A[Order API] --> O[(Order Database)]
    O --> OB[(Outbox Table)]
    OB --> P[Outbox Publisher]
    P --> T[Order Events Topic]

    T --> I[Inventory Consumer]
    T --> E[Email Consumer]
    T --> AN[Analytics Consumer]

    I --> IQ[Inventory Queue]
    IQ --> IC1[Inventory Worker 1]
    IQ --> IC2[Inventory Worker 2]

    IC1 --> ID[(Inventory Database)]
    IC2 --> ID

    I --> IT[Inventory Result Event]
    IT --> S[Saga Orchestrator]
    S --> PAY[Payment Service]
    PAY --> S
```

This architecture combines:

* Transactional outbox for reliable event publication.
* Publish-subscribe for event distribution.
* Competing consumers for parallel processing.
* Saga orchestration for workflow coordination.
* Idempotent receivers for duplicate protection.
* Message queues for asynchronous work.

# 🗁 Selecting the Right Messaging Pattern

Choose patterns based on the communication requirements rather than adopting patterns simply because they are popular.

| Requirement | Suitable pattern |
|---|---|
| One consumer should process each message | Point-to-point |
| Multiple services need the same event | Publish-subscribe |
| A response is required | Request-reply |
| No business response is required | Fire-and-forget |
| Messages need destination selection | Message routing |
| Destination depends on payload content | Content-based routing |
| Messages need conversion | Message transformation |
| Several results must be combined | Aggregation or scatter-gather |
| Large payloads should not enter the broker | Claim-check |
| Multiple processing stages are required | Pipes and filters |
| Many workers should process jobs | Competing consumers |
| Duplicate processing must be prevented | Idempotent receiver or inbox |
| Database changes must publish events reliably | Transactional outbox |
| A multi-service transaction needs coordination | Saga |
| Messages must be processed in order | Sequencing or resequencer |
| Consumer capacity must be controlled | Backpressure or throttling |

# 🗁 Messaging Pattern Trade-Offs

Every pattern introduces benefits and operational costs.

| Pattern | Primary benefit | Main trade-off |
|---|---|---|
| Point-to-point | Simple work distribution | Limited broadcast capability |
| Publish-subscribe | Independent subscribers | Event coordination complexity |
| Request-reply | Response correlation | Timeout and response management |
| Content-based routing | Flexible routing | Rule complexity |
| Message transformation | Integration flexibility | Mapping maintenance |
| Aggregation | Combined distributed data | State management |
| Scatter-gather | Parallel information retrieval | Partial response handling |
| Claim-check | Smaller messages | External storage dependency |
| Pipes and filters | Modular processing | Pipeline complexity |
| Competing consumers | Horizontal scalability | Ordering challenges |
| Outbox | Reliable event publication | Publisher and cleanup operations |
| Inbox | Duplicate protection | Persistent deduplication state |
| Saga | Distributed workflow coordination | Compensation complexity |
| Resequencer | Ordered output | Buffering and missing-message handling |

# 🗁 Common Messaging Failure Modes

Messaging patterns do not automatically eliminate distributed system failures.

Common problems include:

**Duplicate messages**

A broker may redeliver a message after a consumer processes it but fails before acknowledging it.

Solution: use idempotent consumers and stable message identifiers.

**Message loss**

A producer may update a database but fail before publishing an event.

Solution: use a transactional outbox.

**Poison messages**

A message repeatedly fails because of invalid data or an incompatible schema.

Solution: use bounded retries and dead-letter queues.

**Out-of-order processing**

Parallel consumers may complete messages in a different order than they were published.

Solution: partition by business key, use sequence numbers, or introduce a resequencer.

**Consumer overload**

Messages arrive faster than consumers can process them.

Solution: use backpressure, throttling, controlled concurrency, and capacity planning.

**Duplicate side effects**

A repeated message triggers the same payment, notification, or business operation more than once.

Solution: implement idempotency keys and durable deduplication.

**Partial workflow failure**

Some services complete their work while another service fails.

Solution: use saga coordination and compensating operations where appropriate.

**Schema incompatibility**

A producer changes its message structure and breaks existing consumers.

Solution: apply schema versioning, compatibility rules, and consumer contract testing.

# 🗁 Observability for Messaging Patterns

Messaging systems require visibility into both message transport and business processing.

Monitor the following metrics:

| Metric | Purpose |
|---|---|
| Message throughput | Measures messages processed over time |
| Queue depth | Shows pending messages |
| Message age | Measures how long messages remain unprocessed |
| Consumer latency | Measures processing duration |
| Delivery failures | Identifies unsuccessful deliveries |
| Retry count | Reveals repeated processing problems |
| Dead-letter count | Identifies messages requiring investigation |
| Consumer lag | Measures the delay between production and consumption |
| Duplicate count | Detects repeated message processing |
| Processing success rate | Measures business processing reliability |

Use structured logs and distributed tracing.

A message envelope should ideally include:

```json
{
  "messageId": "MSG-1001",
  "correlationId": "CORR-1001",
  "causationId": "MSG-0999",
  "messageType": "OrderCreated",
  "schemaVersion": 1,
  "occurredAt": "2026-12-02T08:00:00Z",
  "producer": "order-service",
  "payload": {
    "orderId": "ORD-1001"
  }
}
```

These identifiers help engineers follow a message across multiple services.

# 🗁 Security Considerations

Messaging systems often carry sensitive business information. Security must be considered at every stage.

**Authentication**

Verify the identity of producers, consumers, and broker clients.

**Authorization**

Restrict access to queues, topics, and operations according to service responsibilities.

**Encryption**

Use encryption for messages in transit and protect stored message data.

**Data minimization**

Publish only the fields required by consumers.

**Sensitive data protection**

Avoid exposing passwords, access tokens, payment credentials, or unnecessary personal information in messages and logs.

**Schema validation**

Validate message structure and reject unexpected or invalid payloads.

**Replay protection**

Use message identifiers, timestamps, and business-level idempotency to protect against harmful repeated operations.

# 🗁 Best Practices

* Select messaging patterns according to business and technical requirements.
* Keep commands, events, and documents semantically distinct.
* Use meaningful message and event names.
* Include message IDs and correlation IDs.
* Version message schemas deliberately.
* Make consumers idempotent.
* Use transactional outbox for reliable event publication.
* Use inbox or equivalent deduplication for important consumers.
* Define message expiration and retention policies.
* Apply bounded retries with exponential backoff.
* Route poison messages to dead-letter queues.
* Monitor queue depth, consumer lag, and processing failures.
* Preserve ordering only where business rules require it.
* Avoid oversized message payloads.
* Secure broker access and message contents.
* Keep routing and transformation rules maintainable.
* Design recovery and replay procedures.
* Document ownership and responsibilities for each queue and topic.
* Test failure scenarios, not just successful message delivery.

# 🗁 Messaging Architecture Checklist

Before deploying a messaging-based architecture, verify the following:

* [ ] Communication requirements are documented.
* [ ] The appropriate messaging patterns are selected.
* [ ] Commands and events have clear semantics.
* [ ] Message schemas and versions are defined.
* [ ] Routing rules are documented.
* [ ] Correlation and causation IDs are available where needed.
* [ ] Duplicate message handling is implemented.
* [ ] Delivery and acknowledgment behavior is understood.
* [ ] Retry and dead-letter policies are configured.
* [ ] Message ordering requirements are defined.
* [ ] Outbox or equivalent reliable publishing is implemented where needed.
* [ ] Consumer processing is recoverable.
* [ ] Queue capacity and consumer throughput are monitored.
* [ ] Security and access controls are configured.
* [ ] Logs, metrics, and distributed tracing are available.
* [ ] Failure and replay scenarios are tested.

# 🗁 Summary

Messaging patterns provide reusable approaches for designing communication and processing workflows in distributed systems.

The most important patterns include:

* Point-to-point and competing consumers for distributing work.
* Publish-subscribe for broadcasting events.
* Request-reply for asynchronous request-response communication.
* Routing and filtering for controlling message destinations.
* Transformation and canonical models for integrating different systems.
* Aggregation and scatter-gather for combining distributed information.
* Claim-check for handling large payloads.
* Pipes and filters for modular processing.
* Idempotent receivers, inbox, and outbox for reliable processing.
* Saga and process manager patterns for coordinating distributed workflows.
* Sequencing and resequencers for handling message order.
* Backpressure and throttling for controlling processing capacity.

The right architecture depends on coupling, ordering, throughput, reliability, response requirements, and operational complexity.

A well-designed messaging system combines appropriate patterns while keeping responsibilities explicit, failures recoverable, and communication contracts stable.
