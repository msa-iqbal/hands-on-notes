# NestJS Microservice Patterns

Microservice patterns are reusable architectural solutions for building, communicating, coordinating, and maintaining distributed applications.

In a microservices architecture, an application is divided into independently deployable services. Each service owns specific business capabilities and communicates with other services through defined interfaces.

Although this architecture improves modularity and independent deployment, it introduces distributed-system challenges such as:

* Network failures.
* Data consistency.
* Service discovery.
* Message delivery.
* Distributed transactions.
* Duplicate processing.
* Observability.
* Independent scaling.

Microservice patterns help address these challenges through established architectural approaches.

NestJS provides building blocks for implementing many of these patterns, including modules, providers, message handlers, transporters, gateways, interceptors, and dependency injection.

# 🗁 Understanding Microservice Architecture

A microservice architecture separates an application into multiple services organized around business capabilities.

Example:

```text
                  API Gateway
                       |
          +------------+------------+
          |            |            |
          v            v            v
     Users Service  Orders Service  Products Service
          |            |            |
          v            v            v
      Users DB      Orders DB     Products DB
                       |
                       v
                Message Broker
                       |
             +---------+---------+
             |         |         |
             v         v         v
        Payment     Inventory  Notification
         Service     Service     Service
```

Each service owns its business logic and data responsibilities.

Services communicate through synchronous requests or asynchronous messages.

A well-designed microservice architecture minimizes unnecessary coupling between services.

# 🗁 Understanding Service Decomposition

Service decomposition is the process of dividing an application into independent services.

Services should generally be organized around business capabilities rather than technical layers.

Example of a poorly decomposed architecture:

```text
Controllers Service
Repositories Service
Database Service
Validation Service
```

These services are divided by technical responsibility and may require constant communication to complete ordinary business operations.

A business-oriented decomposition is often more appropriate:

```text
Users Service
Orders Service
Payments Service
Inventory Service
Shipping Service
Notifications Service
```

Each service owns a meaningful business capability.

Good service boundaries reduce unnecessary communication and make independent development easier.

# 🗁 Understanding API Gateway Pattern

An API Gateway provides a single entry point for external clients.

Instead of exposing every internal microservice directly, clients communicate through the gateway.

Example:

```text
          Web Application
                 |
                 v
             API Gateway
                 |
       +---------+---------+
       |         |         |
       v         v         v
     Users     Orders    Products
    Service   Service    Service
```

The gateway can handle:

* Request routing.
* Authentication.
* Authorization enforcement.
* Rate limiting.
* Request validation.
* Response aggregation.
* Logging.
* API versioning.

In NestJS, an API Gateway can be implemented using a regular HTTP application that communicates with microservices through `ClientProxy`.

Example:

```typescript
import {
  Controller,
  Get,
  Inject,
  Param,
} from '@nestjs/common';

import {
  ClientProxy,
} from '@nestjs/microservices';

import { firstValueFrom } from 'rxjs';

@Controller('users')
export class UsersGatewayController {
  constructor(
    @Inject('USERS_SERVICE')
    private readonly usersClient: ClientProxy,
  ) {}

  @Get(':id')
  async getUser(
    @Param('id') id: string,
  ) {
    return firstValueFrom(
      this.usersClient.send(
        'users.get',
        { id },
      ),
    );
  }
}
```

The gateway exposes an HTTP endpoint while the Users Service handles the actual operation.

Avoid turning the gateway into a place for all business logic. Business rules should remain within the services responsible for them.

# 🗁 Understanding Database per Service Pattern

Database per Service means each microservice owns its data storage and controls access to it.

Example:

```text
Users Service -------- Users Database

Orders Service ------- Orders Database

Payments Service ----- Payments Database

Inventory Service ---- Inventory Database
```

One service should not directly query another service's database.

Instead, it should request information through an API or consume an event.

Benefits include:

* Independent database evolution.
* Reduced schema coupling.
* Service-level data ownership.
* Independent scaling.
* Freedom to choose different storage technologies.

However, data ownership creates challenges when a business operation spans multiple services.

Distributed consistency patterns are needed when several services must coordinate changes.

# 🗁 Understanding Synchronous Communication Pattern

Synchronous communication occurs when one service sends a request and waits for a response.

Example:

```text
Orders Service
      |
      | Request user information
      v
Users Service
      |
      | Return user information
      v
Orders Service
```

NestJS supports this through `ClientProxy.send()` and `@MessagePattern()`.

Example:

```typescript
const user = await firstValueFrom(
  this.usersClient.send(
    'users.get',
    { id: userId },
  ),
);
```

Synchronous communication is appropriate when the caller needs an immediate result.

However, it introduces runtime dependencies between services.

If the Users Service becomes unavailable, the Orders Service may not be able to complete the operation.

Use timeouts, bounded retries, and circuit breakers to manage this dependency.

# 🗁 Understanding Asynchronous Messaging Pattern

Asynchronous communication allows services to exchange messages without requiring the sender to wait for a business response.

Example:

```text
       Orders Service
              |
              | Publish order.created
              v
         Message Broker
              |
       +------+------+------+
       |      |      |      |
       v      v      v      v
    Payment Inventory Shipping Analytics
    Service  Service  Service  Service
```

This pattern is useful for:

* Background processing.
* Event-driven workflows.
* Notifications.
* Independent service reactions.
* Work distribution.

NestJS supports asynchronous event publishing through `ClientProxy.emit()` and event handling through `@EventPattern()`.

Example:

```typescript
this.eventsClient.emit(
  'orders.created',
  {
    orderId: 'order-101',
    customerId: 'user-101',
  },
);
```

The publishing service does not wait for individual consumers to return business results.

Asynchronous messaging reduces direct runtime coupling but requires careful message reliability and failure handling.

# 🗁 Understanding Event-Driven Architecture

Event-driven architecture organizes communication around events that represent business occurrences.

An event describes something that has already happened.

Examples:

```text
UserRegistered
OrderPlaced
PaymentCompleted
InventoryReserved
ShipmentDispatched
```

A service publishes an event, and other services subscribe to events relevant to their responsibilities.

Example:

```text
             Orders Service
                    |
                    v
              OrderPlaced
                    |
               Event Broker
                    |
       +------------+------------+
       |            |            |
       v            v            v
 Payment Service  Inventory   Notification
                   Service      Service
```

This architecture allows services to evolve independently.

Important design considerations include:

* Event naming.
* Event schema versioning.
* Consumer idempotency.
* Delivery guarantees.
* Event ordering.
* Retry policies.
* Dead-letter handling.

An event should communicate a meaningful business fact rather than expose unnecessary internal implementation details.

# 🗁 Understanding Saga Pattern

The Saga pattern manages a business transaction that spans multiple independent services.

A traditional database transaction can provide atomicity within one database. However, a distributed operation involving several independently owned databases cannot usually rely on one local transaction.

A Saga divides the business operation into a sequence of local transactions.

Each local transaction commits independently.

If a later step fails, the workflow can execute compensating actions to reverse or offset earlier business effects.

Example order workflow:

```text
       Create Order
             |
             v
      Reserve Inventory
             |
             v
       Process Payment
             |
             v
      Arrange Shipping
             |
             v
       Complete Order
```

If payment fails after inventory reservation:

```text
       Create Order
             |
             v
      Reserve Inventory
             |
             v
       Payment Failed
             |
             v
      Release Inventory
             |
             v
       Cancel Order
```

The compensating action releases the previously reserved inventory.

A compensation does not necessarily restore the exact previous state. It performs a business operation that offsets the earlier action.

# 🗁 Understanding Choreography-Based Saga

In choreography-based Saga, services coordinate through events without a central orchestrator.

Example:

```text
Orders Service
      |
      | OrderCreated
      v
Inventory Service
      |
      | InventoryReserved
      v
Payments Service
      |
      | PaymentCompleted
      v
Shipping Service
      |
      | ShipmentCreated
      v
Orders Service
      |
      v
OrderCompleted
```

Each service listens for events and publishes the next event.

Advantages:

* No central workflow coordinator.
* Services remain relatively independent.
* Event-driven communication fits naturally.
* Individual workflows can be extended through additional subscribers.

Limitations:

* Workflow visibility can become difficult.
* Event dependencies are distributed.
* Failure handling can become complicated.
* Debugging requires distributed tracing.
* Circular event dependencies can emerge.

Choreography is appropriate for relatively straightforward workflows with clearly defined event ownership.

# 🗁 Understanding Orchestration-Based Saga

In orchestration-based Saga, a central coordinator controls the workflow.

Example:

```text
              Order Orchestrator
                      |
          +-----------+-----------+
          |           |           |
          v           v           v
      Inventory    Payments    Shipping
       Service      Service     Service
```

The orchestrator decides which operation should execute next.

It also determines which compensating actions should run when a step fails.

Advantages:

* Centralized workflow visibility.
* Explicit execution sequence.
* Easier coordination of complex processes.
* Clear ownership of workflow decisions.

Limitations:

* The orchestrator adds another component.
* Workflow logic can become centralized.
* The coordinator requires reliability and monitoring.

Use orchestration when workflows contain many steps, conditional branches, timeouts, or complex compensation rules.

# 🗁 Understanding CQRS Pattern

CQRS stands for Command Query Responsibility Segregation.

It separates operations that change application state from operations that retrieve data.

**Command**

A command requests a state-changing operation.

Examples:

```text
CreateOrder
CancelOrder
UpdateProduct
ProcessPayment
```

**Query**

A query retrieves information without changing application state.

Examples:

```text
GetOrder
ListProducts
GetUserProfile
GetPaymentStatus
```

Example architecture:

```text
              Application
                   |
            +------+------+
            |             |
            v             v
        Commands        Queries
            |             |
            v             v
      Command Model   Read Model
            |             |
            v             v
       Write Store     Read Store
```

CQRS can use separate models for writing and reading.

The read model may be optimized for queries rather than transaction processing.

CQRS is useful when read and write requirements differ significantly.

However, separating read and write models introduces synchronization and eventual consistency considerations.

# 🗁 Understanding CQRS in NestJS

NestJS provides a CQRS package.

Install it:

```bash
npm install @nestjs/cqrs
```

Example command:

```typescript
import {
  Command,
  CommandHandler,
  ICommandHandler,
} from '@nestjs/cqrs';

export class CreateOrderCommand extends Command<{
  orderId: string;
}> {
  constructor(
    public readonly customerId: string,
  ) {
    super();
  }
}

@CommandHandler(CreateOrderCommand)
export class CreateOrderHandler
  implements ICommandHandler<CreateOrderCommand>
{
  async execute(
    command: CreateOrderCommand,
  ) {
    const order = await this.ordersService.create(
      command.customerId,
    );

    return {
      orderId: order.id,
    };
  }
}
```

A command can be dispatched through `CommandBus`.

```typescript
import { CommandBus } from '@nestjs/cqrs';

const result = await this.commandBus.execute(
  new CreateOrderCommand('user-101'),
);
```

Queries can be represented by query objects and handled through `QueryBus`.

NestJS CQRS helps organize application logic, but using the package does not automatically create separate databases or independent microservices.

# 🗁 Understanding Transactional Outbox Pattern

The Transactional Outbox pattern helps ensure that a service's database changes and outgoing event records are stored consistently.

A common problem occurs when a service updates its database and publishes an event as two independent operations.

Example:

```text
1. Save order to database
2. Publish order.created event
```

If the database commit succeeds but event publishing fails, other services never receive the event.

The reverse ordering can also create problems if the event is published but the database transaction fails.

The outbox pattern solves this by storing the business change and outgoing event record in the same database transaction.

Example:

```text
          Orders Service
                 |
                 v
          Database Transaction
                 |
          +------+------+
          |             |
          v             v
       Save Order   Save Outbox Event
          |             |
          +------+------+
                 |
                 v
             Commit
                 |
                 v
          Outbox Publisher
                 |
                 v
           Message Broker
                 |
                 v
          Event Consumers
```

Example transaction:

```typescript
await this.database.transaction(
  async (transaction) => {
    const order = await transaction.orders.create({
      customerId,
      status: 'pending',
    });

    await transaction.outbox.create({
      eventId: crypto.randomUUID(),
      eventType: 'orders.created',
      payload: JSON.stringify({
        orderId: order.id,
        customerId,
      }),
    });
  },
);
```

An independent publisher reads unpublished outbox records and sends them to the message broker.

After successful publication, it marks the record as published.

The publisher must account for duplicate delivery because a crash can occur after publishing but before marking the record as published.

Consumers should therefore be idempotent.

# 🗁 Understanding Idempotent Consumer Pattern

An idempotent consumer processes a message safely even if it receives the same message more than once.

Duplicate delivery can happen because of:

* Message broker redelivery.
* Consumer crashes.
* Network interruptions.
* Retry mechanisms.
* Publisher retries.
* Acknowledgment failures.

Example:

```text
          Message Broker
                 |
                 v
           Event Consumer
                 |
                 v
          Check Event ID
                 |
          +------+------+
          |             |
          v             v
       Already       New Event
       Processed         |
          |              v
          v         Process Event
        Ignore           |
                         v
                   Save Event ID
```

Example implementation:

```typescript
async function handleOrderCreated(
  event: OrderCreatedEvent,
) {
  await this.database.transaction(
    async (transaction) => {
      const existing =
        await transaction.processedEvents.findUnique({
          where: {
            eventId: event.eventId,
          },
        });

      if (existing) {
        return;
      }

      await transaction.inventory.reserve(
        event.orderId,
        event.items,
      );

      await transaction.processedEvents.create({
        data: {
          eventId: event.eventId,
        },
      });
    },
  );
}
```

The business operation and event record should be committed atomically.

A unique constraint on `eventId` protects against concurrent duplicate processing.

# 🗁 Understanding Circuit Breaker Pattern

The Circuit Breaker pattern prevents an application from repeatedly calling a service that is failing.

Without a circuit breaker, repeated requests can increase load on an already unhealthy service.

A circuit breaker typically has three states.

| State | Behavior |
| --- | --- |
| Closed | Requests are allowed |
| Open | Requests are rejected or handled through a fallback |
| Half-open | A limited number of test requests are allowed |

Example:

```text
             Closed
                |
          Failures exceed
             threshold
                |
                v
              Open
                |
          Wait duration
                |
                v
           Half-Open
                |
          +-----+-----+
          |           |
       Success      Failure
          |           |
          v           v
        Closed       Open
```

Circuit breakers help prevent cascading failures.

They should be combined with timeouts, monitoring, and appropriate fallback behavior.

NestJS does not automatically provide a complete circuit breaker implementation through `ClientProxy`. You can implement the pattern using an appropriate resilience library or a custom abstraction around remote calls.

# 🗁 Understanding Retry Pattern

The Retry pattern attempts an operation again after a temporary failure.

Retries are useful for transient failures such as temporary network interruptions or broker unavailability.

A common approach is exponential backoff.

Example:

```text
First attempt:       Immediate
Second attempt:      Wait 1 second
Third attempt:       Wait 2 seconds
Fourth attempt:      Wait 4 seconds
```

Add jitter to avoid many services retrying simultaneously.

Retry policies should include:

* Maximum attempts.
* Maximum elapsed time.
* Exponential backoff.
* Randomized jitter.
* Error classification.
* Idempotency.
* Dead-letter handling where appropriate.

Do not retry permanent failures such as invalid payloads without changing the underlying request.

# 🗁 Understanding Dead Letter Queue Pattern

A Dead Letter Queue (DLQ) stores messages that cannot be processed successfully after the configured delivery or retry policy.

Example:

```text
          Message Queue
                |
                v
           Consumer
                |
         +------+------+
         |             |
         v             v
      Success        Failure
         |             |
         v             v
      Complete      Retry Policy
                       |
                 +-----+-----+
                 |           |
                 v           v
              Success    Max Retries
                              |
                              v
                         Dead Letter
                            Queue
```

A DLQ allows failed messages to be investigated without blocking normal processing indefinitely.

Useful DLQ metadata includes:

* Original message ID.
* Original routing key or topic.
* Failure reason.
* Number of delivery attempts.
* Original timestamp.
* Consumer identity.

Messages in a DLQ should be monitored and handled through an explicit recovery process.

A DLQ is not a substitute for fixing the underlying processing failure.

# 🗁 Understanding Bulkhead Pattern

The Bulkhead pattern isolates resources so that failure or overload in one area does not consume all application capacity.

The name comes from ship compartments designed to prevent flooding from spreading throughout the vessel.

Example:

```text
              Application
                   |
          +--------+--------+
          |        |        |
          v        v        v
        Users    Orders   Payments
        Pool      Pool      Pool
          |        |        |
          v        v        v
        Users    Orders   Payments
       Service  Service   Service
```

Separate connection pools, worker pools, or concurrency limits can prevent one dependency from exhausting resources needed by other operations.

Benefits include:

* Failure isolation.
* Controlled concurrency.
* Better resource management.
* Reduced cascading failures.

A bulkhead can be implemented through bounded queues, separate worker pools, concurrency limits, and isolated infrastructure resources.

# 🗁 Understanding Service Discovery Pattern

Service discovery allows one service to locate another service without permanently depending on a hardcoded network address.

In dynamic environments, service instances may:

* Start on different machines.
* Receive new IP addresses.
* Scale horizontally.
* Restart.
* Become unavailable.

A service registry or platform networking layer can maintain service location information.

Example:

```text
             Orders Service
                    |
                    v
             Service Discovery
                    |
              +-----+-----+
              |           |
              v           v
        Users Instance  Users Instance
           :3001           :3002
```

Common service discovery approaches include:

* DNS-based discovery.
* Service registries.
* Kubernetes Services.
* Cloud service discovery systems.
* Platform-managed load balancing.

NestJS transport configuration can use resolved service addresses, but service discovery itself is generally provided by the deployment platform or an external registry.

# 🗁 Understanding Health Check Pattern

Health checks allow infrastructure and other services to determine whether an application is operating correctly.

Common health-check categories include:

**Liveness**

Determines whether the application process is alive and should continue running.

**Readiness**

Determines whether the application is ready to receive traffic.

**Dependency health**

Checks whether important external dependencies are available.

Example:

```typescript
import {
  Controller,
  Get,
} from '@nestjs/common';

@Controller('health')
export class HealthController {
  @Get('live')
  liveness() {
    return {
      status: 'alive',
    };
  }

  @Get('ready')
  async readiness() {
    const databaseReady =
      await this.databaseService.isReady();

    if (!databaseReady) {
      return {
        status: 'not_ready',
      };
    }

    return {
      status: 'ready',
    };
  }
}
```

Production applications should use appropriate health-check libraries or infrastructure integrations and return meaningful HTTP status codes.

Liveness and readiness should not be treated as interchangeable.

# 🗁 Understanding Distributed Tracing Pattern

Distributed tracing follows a request as it moves through multiple services.

Example:

```text
       API Gateway
            |
            v
       Orders Service
            |
            v
       Payments Service
            |
            v
      Inventory Service
            |
            v
   Notifications Service
```

Each service contributes trace information.

A trace contains spans representing individual operations.

Useful tracing information includes:

* Trace ID.
* Span ID.
* Parent span ID.
* Service name.
* Operation name.
* Duration.
* Error status.
* Relevant attributes.

Distributed tracing helps identify:

* Slow service dependencies.
* Failed remote operations.
* Excessive network calls.
* Bottlenecks.
* Cascading failures.

OpenTelemetry provides instrumentation standards and libraries for collecting traces, metrics, and logs.

# 🗁 Understanding Eventual Consistency Pattern

Eventual consistency means that distributed data may temporarily differ between services but is expected to converge when updates are successfully propagated.

Example:

```text
Orders Service
      |
      | OrderCreated
      v
Message Broker
      |
      +-------------------+
      |                   |
      v                   v
Inventory Service   Analytics Service
      |                   |
      v                   v
Update Inventory    Update Reports
```

The services do not necessarily update at exactly the same moment.

For a short period, one service may reflect the new order while another still has its previous state.

Eventually, all relevant projections and services process the event.

Applications should be designed to handle this delay.

For example, a newly placed order might initially have a `pending` status until payment and inventory operations complete.

# 🗁 Understanding Strangler Fig Pattern

The Strangler Fig pattern allows a legacy application to be replaced gradually.

Instead of rewriting the entire system at once, new services are introduced incrementally.

A routing layer directs selected functionality to the new services while the remaining functionality continues to use the legacy application.

Example:

```text
              API Gateway
                   |
          +--------+--------+
          |                 |
          v                 v
      New Services     Legacy System
          |
          v
     New Databases
```

A migration can proceed through these steps:

* Identify a business capability in the legacy system.
* Implement that capability in a new service.
* Route relevant requests to the new service.
* Migrate or synchronize required data.
* Monitor the new implementation.
* Gradually retire the corresponding legacy functionality.

This pattern reduces the risk associated with large-scale system rewrites.

# 🗁 Understanding Anti-Corruption Layer Pattern

An Anti-Corruption Layer protects a service's internal domain model from external systems and legacy interfaces.

It translates external data structures into the application's own language and model.

Example:

```text
      External Legacy System
                |
                v
       Anti-Corruption Layer
                |
          Data Translation
                |
                v
        Internal Domain Model
```

This pattern is particularly useful when integrating:

* Legacy systems.
* Third-party APIs.
* External payment providers.
* Older databases.
* Services with incompatible domain models.

Example:

```typescript
interface ExternalCustomer {
  customer_code: string;
  full_name: string;
}

interface Customer {
  id: string;
  name: string;
}

function mapExternalCustomer(
  external: ExternalCustomer,
): Customer {
  return {
    id: external.customer_code,
    name: external.full_name,
  };
}
```

The internal application does not need to adopt the external system's naming conventions.

# 🗁 Understanding Microservice Pattern Selection

Different patterns solve different architectural problems.

| Pattern | Main Problem Addressed |
| --- | --- |
| API Gateway | Centralized client entry point |
| Database per Service | Data ownership and coupling |
| Synchronous Communication | Immediate remote results |
| Asynchronous Messaging | Loose coupling and background work |
| Event-Driven Architecture | Event-based service coordination |
| Saga | Distributed business transactions |
| CQRS | Separating read and write models |
| Transactional Outbox | Reliable event publication |
| Idempotent Consumer | Duplicate message processing |
| Circuit Breaker | Repeated calls to failing dependencies |
| Retry | Temporary failures |
| Dead Letter Queue | Unprocessable messages |
| Bulkhead | Resource and failure isolation |
| Service Discovery | Dynamic service location |
| Health Checks | Service availability and readiness |
| Distributed Tracing | Cross-service request visibility |
| Eventual Consistency | Asynchronous data convergence |
| Strangler Fig | Gradual legacy modernization |
| Anti-Corruption Layer | Protection from external domain models |

Patterns should be selected according to actual system requirements.

Applying every pattern to every service adds unnecessary complexity.

# 🗁 Understanding NestJS Microservice Architecture

NestJS provides several features that support microservice architectures.

| NestJS Feature | Architectural Purpose |
| --- | --- |
| Modules | Organize application capabilities |
| Providers | Encapsulate business logic |
| Dependency Injection | Manage service dependencies |
| ClientProxy | Communicate with remote services |
| MessagePattern | Handle request-response messages |
| EventPattern | Handle event messages |
| Transporters | Provide communication mechanisms |
| Interceptors | Implement cross-cutting behavior |
| Guards | Enforce access policies |
| Exception Filters | Handle application and transport errors |
| CQRS Package | Organize commands, queries, and events |
| Health-check integrations | Expose operational health information |

NestJS provides the implementation building blocks, but architectural guarantees such as durable messaging, distributed transactions, and exactly-once business effects require additional design.

# 🗁 Understanding Production Design Principles

A production-ready microservice architecture should consider more than communication.

Important principles include:

**Clear service ownership**

Each service should have well-defined business responsibilities.

**Independent deployment**

A service should be deployable without requiring every other service to be redeployed.

**Explicit contracts**

Message schemas and API contracts should be documented and versioned.

**Failure isolation**

One failing service should not unnecessarily bring down the entire application.

**Idempotent processing**

Consumers should handle duplicate messages safely.

**Observability**

Logs, metrics, and traces should make distributed behavior understandable.

**Secure communication**

Services should authenticate and authorize access appropriately.

**Controlled data consistency**

Applications should explicitly define where strong consistency is required and where eventual consistency is acceptable.

**Operational simplicity**

Avoid introducing infrastructure and patterns that the system does not actually need.

# 🗁 Common Microservice Architecture Mistakes

**Creating too many small services**

Excessive decomposition creates unnecessary network communication and operational overhead.

**Sharing databases between services**

Direct database sharing creates schema and deployment coupling.

**Using synchronous communication everywhere**

Long chains of synchronous requests increase latency and failure propagation.

**Using asynchronous events without delivery planning**

Events require thoughtful acknowledgment, retry, idempotency, and recovery strategies.

**Ignoring distributed transactions**

Business workflows spanning multiple databases need an explicit consistency strategy.

**Treating the message broker as a database**

A message broker is not automatically the authoritative source of business data.

**Ignoring observability**

Without distributed tracing and structured logs, debugging cross-service failures becomes difficult.

**Applying patterns without a requirement**

Complex patterns should solve identifiable problems rather than exist only for architectural appearance.

**Ignoring service contracts**

Uncontrolled contract changes can break dependent services.

# 🗁 Key Takeaways

* Microservice patterns address recurring problems in distributed applications.
* Service decomposition should follow business capabilities.
* API Gateways provide a centralized entry point for clients.
* Database per Service establishes independent data ownership.
* Synchronous communication is useful when immediate results are required.
* Asynchronous messaging reduces direct runtime dependencies.
* Event-driven architecture organizes communication around business events.
* Saga coordinates transactions spanning multiple services.
* CQRS separates command and query responsibilities.
* Transactional Outbox improves reliable event publication.
* Idempotent consumers protect against duplicate message processing.
* Circuit Breakers help prevent cascading failures.
* Retries should be bounded and designed around idempotency.
* Dead Letter Queues isolate messages that cannot be processed.
* Bulkheads isolate resources and failure domains.
* Service discovery helps locate dynamic service instances.
* Health checks and distributed tracing improve operations.
* Eventual consistency is a fundamental consideration in distributed data management.
* Strangler Fig supports gradual legacy modernization.
* Anti-Corruption Layers protect internal domain models from external systems.

# 🗁 Practice Exercises

* Design a microservice architecture for an e-commerce application.
* Identify appropriate business boundaries for Users, Orders, Payments, and Inventory services.
* Implement an API Gateway using NestJS.
* Configure independent database ownership for each service.
* Implement synchronous communication using `ClientProxy.send()`.
* Implement asynchronous communication using `ClientProxy.emit()`.
* Design an event-driven order workflow.
* Compare choreography-based and orchestration-based Saga.
* Implement a basic CQRS workflow using `@nestjs/cqrs`.
* Design a Transactional Outbox implementation.
* Implement an idempotent event consumer.
* Design a Circuit Breaker around a remote service call.
* Configure bounded retries with exponential backoff and jitter.
* Configure a Dead Letter Queue for failed messages.
* Design a bulkhead strategy for independent service dependencies.
* Implement health-check endpoints.
* Add distributed tracing to a multi-service workflow.
* Explain how eventual consistency affects order status.
* Plan a Strangler Fig migration from a legacy application.
* Design an Anti-Corruption Layer for an external payment provider.
* Draw a complete architecture diagram showing service boundaries, databases, message broker, gateway, and observability infrastructure.

The objective is to understand the architectural patterns behind distributed applications and apply them selectively to build maintainable, resilient, and scalable NestJS microservices.
