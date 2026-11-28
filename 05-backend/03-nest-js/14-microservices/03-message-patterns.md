# NestJS Microservice Message Patterns

Message patterns define how NestJS microservices identify, receive, and process messages.

In a distributed application, services communicate by sending messages rather than directly calling methods in another service.

NestJS provides decorators and client APIs that simplify this communication.

The primary message-handling decorators are:

* `@MessagePattern()` — handles request-response messages.
* `@EventPattern()` — handles event-based messages.

The corresponding client methods are:

* `send()` — sends a request and receives a response.
* `emit()` — publishes an event without expecting a response value.

Understanding these patterns is essential for designing loosely coupled microservices.

# 🗁 Understanding Message Patterns

A message pattern identifies the operation a microservice should execute.

For example:

```typescript
{
  cmd: 'get_user',
}
```

Another service can send a message with this pattern, and NestJS routes it to the matching handler.

A message pattern can be represented by:

* A string.
* An object.
* A structured pattern supported by the selected transporter.

Example:

```typescript
@MessagePattern('get_user')
getUser(data: { id: string }) {
  return {
    id: data.id,
  };
}
```

The pattern `get_user` identifies the handler.

# 🗁 Understanding Request-Response Messaging

Request-response messaging is a communication model where one service sends a request and waits for a response from another service.

Example:

```text
       Orders Service
              |
              | Request: get_user
              v
         Users Service
              |
              | Process request
              v
       Return user data
              |
              v
       Orders Service
```

This model is useful when a service needs information from another service before continuing its operation.

Examples:

* Retrieving user information.
* Checking product availability.
* Calculating shipping costs.
* Validating account status.
* Retrieving payment information.

# 🗁 Handling Requests with @MessagePattern()

The `@MessagePattern()` decorator identifies a request-response handler.

Example:

```typescript
import { Controller } from '@nestjs/common';

import {
  MessagePattern,
} from '@nestjs/microservices';

@Controller()
export class UsersController {
  @MessagePattern({
    cmd: 'get_user',
  })
  getUser(data: { id: string }) {
    return {
      id: data.id,
      name: 'Muhammad',
      email: 'user@example.com',
    };
  }
}
```

When a matching message arrives, NestJS invokes the corresponding method.

The returned value is sent back to the requesting client.

# 🗁 Sending Requests with ClientProxy.send()

NestJS provides `ClientProxy.send()` for request-response communication.

Example:

```typescript
import { Inject, Injectable } from '@nestjs/common';

import {
  ClientProxy,
} from '@nestjs/microservices';

import { firstValueFrom } from 'rxjs';

@Injectable()
export class UsersService {
  constructor(
    @Inject('USERS_SERVICE')
    private readonly client: ClientProxy,
  ) {}

  async findOne(id: string) {
    return firstValueFrom(
      this.client.send(
        {
          cmd: 'get_user',
        },
        { id },
      ),
    );
  }
}
```

The first argument is the message pattern.

The second argument is the message payload.

`send()` returns an RxJS Observable.

The Observable is lazy, meaning the request is initiated when it is subscribed to.

`firstValueFrom()` subscribes and converts the first emitted response into a Promise.

# 🗁 Understanding Message Payloads

A payload contains the data sent with a message.

Example:

```typescript
this.client.send(
  {
    cmd: 'get_user',
  },
  {
    id: 'user-101',
  },
);
```

The receiving handler accesses the payload through its method parameter:

```typescript
@MessagePattern({
  cmd: 'get_user',
})
getUser(data: { id: string }) {
  return {
    id: data.id,
  };
}
```

Use DTOs or shared message contracts to define payload structures.

Example:

```typescript
export class GetUserMessage {
  id: string;
}
```

A shared contract helps maintain consistency between communicating services.

However, sharing TypeScript interfaces does not provide runtime validation. Validate incoming messages at service boundaries.

# 🗁 Understanding Event-Based Messaging

Event-based messaging allows a service to publish an event without waiting for a response value from a specific handler.

Example:

```text
       Users Service
              |
              | Publish: user_created
              v
         Message Broker
              |
       +------+------+------+
       |      |      |      |
       v      v      v      v
 Notifications Analytics Audit CRM
```

An event represents something that has already happened.

Examples:

* `user.created`
* `order.placed`
* `payment.completed`
* `product.updated`
* `invoice.generated`

Events help services remain loosely coupled.

The publishing service does not need to know every service interested in the event.

# 🗁 Handling Events with @EventPattern()

The `@EventPattern()` decorator identifies an event handler.

Example:

```typescript
import { Controller } from '@nestjs/common';

import {
  EventPattern,
  Payload,
} from '@nestjs/microservices';

@Controller()
export class NotificationsController {
  @EventPattern('user.created')
  handleUserCreated(
    @Payload() data: {
      id: string;
      email: string;
    },
  ) {
    console.log(
      'Send welcome email to:',
      data.email,
    );
  }
}
```

When the matching event arrives, NestJS invokes the handler.

Unlike request-response handlers, an event handler does not return a response to the publisher.

# 🗁 Publishing Events with ClientProxy.emit()

NestJS provides `ClientProxy.emit()` for event-based communication.

Example:

```typescript
import { Inject, Injectable } from '@nestjs/common';

import {
  ClientProxy,
} from '@nestjs/microservices';

@Injectable()
export class UsersService {
  constructor(
    @Inject('USERS_SERVICE')
    private readonly client: ClientProxy,
  ) {}

  createUser(user: {
    id: string;
    email: string;
  }) {
    return this.client.emit(
      'user.created',
      user,
    );
  }
}
```

`emit()` returns an Observable representing the event dispatch operation.

It is generally a hot Observable, so the event is dispatched independently of whether the returned Observable is subscribed to.

This differs from `send()`, which is lazy and requires subscription to initiate the request.

An event publisher does not receive a business response from event handlers.

# 🗁 Comparing send() and emit()

| Feature | send() | emit() |
| --- | --- | --- |
| Communication | Request-response | Event-based |
| Decorator | `@MessagePattern()` | `@EventPattern()` |
| Expected response | Yes | No business response |
| Client behavior | Lazy Observable | Hot Observable |
| Typical purpose | Request data or operation | Publish an event |
| Coupling | Requester waits for response | Publisher does not wait for handler results |

Example request:

```typescript
const user = await firstValueFrom(
  this.client.send(
    { cmd: 'get_user' },
    { id: 'user-101' },
  ),
);
```

Example event:

```typescript
this.client.emit(
  'user.created',
  {
    id: 'user-101',
    email: 'user@example.com',
  },
);
```

Use `send()` when the caller needs a result.

Use `emit()` when the caller announces an event and does not need a handler response.

# 🗁 Understanding String-Based Patterns

A string can identify a message pattern.

Example:

```typescript
@Controller()
export class OrdersController {
  @MessagePattern('orders.get')
  getOrder(id: string) {
    return {
      id,
      status: 'processing',
    };
  }
}
```

The client sends a matching pattern:

```typescript
this.client.send(
  'orders.get',
  'order-101',
);
```

String patterns are simple and readable.

They are useful for straightforward service operations.

# 🗁 Understanding Object-Based Patterns

An object can represent a structured message pattern.

Example:

```typescript
@MessagePattern({
  cmd: 'get_order',
})
getOrder(data: {
  id: string;
}) {
  return {
    id: data.id,
    status: 'processing',
  };
}
```

Client:

```typescript
this.client.send(
  {
    cmd: 'get_order',
  },
  {
    id: 'order-101',
  },
);
```

Object patterns make it easier to organize commands and distinguish operations.

# 🗁 Understanding MessagePattern Metadata

NestJS allows additional metadata to be associated with a message pattern.

Example:

```typescript
@MessagePattern({
  cmd: 'get_order',
  version: '1',
})
getOrder(data: {
  id: string;
}) {
  return {
    id: data.id,
  };
}
```

The client must send the matching pattern.

```typescript
this.client.send(
  {
    cmd: 'get_order',
    version: '1',
  },
  {
    id: 'order-101',
  },
);
```

This approach can help organize message contracts.

Keep pattern naming consistent across services.

# 🗁 Understanding Multiple Message Handlers

A microservice can contain multiple handlers.

Example:

```typescript
import { Controller } from '@nestjs/common';

import {
  MessagePattern,
  EventPattern,
  Payload,
} from '@nestjs/microservices';

@Controller()
export class OrdersController {
  @MessagePattern('orders.get')
  getOrder(
    @Payload() data: { id: string },
  ) {
    return {
      id: data.id,
      status: 'processing',
    };
  }

  @MessagePattern('orders.list')
  getOrders() {
    return [
      {
        id: 'order-101',
        status: 'processing',
      },
      {
        id: 'order-102',
        status: 'completed',
      },
    ];
  }

  @EventPattern('orders.created')
  handleOrderCreated(
    @Payload() data: {
      id: string;
    },
  ) {
    console.log(
      'New order:',
      data.id,
    );
  }
}
```

Each handler responds to a different pattern.

This keeps message processing organized within the controller.

# 🗁 Understanding Message Validation

Messages received from other services should be treated as external input.

Even if two services belong to the same application, messages can contain invalid or unexpected data.

Use DTOs and validation pipes to validate incoming payloads.

Example DTO:

```typescript
import {
  IsEmail,
  IsNotEmpty,
  IsString,
} from 'class-validator';

export class CreateUserMessage {
  @IsString()
  @IsNotEmpty()
  id: string;

  @IsEmail()
  email: string;
}
```

Example handler:

```typescript
@MessagePattern('users.create')
createUser(
  @Payload() data: CreateUserMessage,
) {
  return this.usersService.create(data);
}
```

A global validation pipe can be configured for the microservice:

```typescript
import { NestFactory } from '@nestjs/core';

import {
  MicroserviceOptions,
  Transport,
} from '@nestjs/microservices';

import { ValidationPipe } from '@nestjs/common';

import { AppModule } from './app.module';

async function bootstrap() {
  const app =
    await NestFactory.createMicroservice<MicroserviceOptions>(
      AppModule,
      {
        transport: Transport.TCP,

        options: {
          host: '127.0.0.1',
          port: 3001,
        },
      },
    );

  app.useGlobalPipes(
    new ValidationPipe({
      whitelist: true,
      transform: true,
    }),
  );

  await app.listen();
}

bootstrap();
```

For DTO validation, ensure the incoming payload is transformed into an instance of the DTO class. Depending on the transport and deserialization configuration, explicit transformation may be necessary.

# 🗁 Understanding Message Context

A message context provides information about the incoming message and its transport.

NestJS provides `@Ctx()` to access transport-specific context.

Example:

```typescript
import { Controller } from '@nestjs/common';

import {
  Ctx,
  EventPattern,
  Payload,
  RmqContext,
} from '@nestjs/microservices';

@Controller()
export class OrdersEventsController {
  @EventPattern('orders.created')
  handleOrderCreated(
    @Payload() data: OrderCreatedEvent,
    @Ctx() context: RmqContext,
  ) {
    const message = context.getMessage();

    console.log(
      'Message:',
      message,
    );

    console.log(
      'Order:',
      data,
    );
  }
}
```

The context type depends on the transporter.

For example:

* `RmqContext` provides RabbitMQ-specific information.
* `KafkaContext` provides Kafka-specific information.
* Other transporters expose their own context implementations.

Use the appropriate context when transport-specific metadata or operations are required.

# 🗁 Understanding Request Timeouts

A service should not wait indefinitely for another service.

Use RxJS timeout operators to limit request duration.

Example:

```typescript
import { Inject, Injectable } from '@nestjs/common';

import {
  ClientProxy,
} from '@nestjs/microservices';

import {
  firstValueFrom,
  timeout,
} from 'rxjs';

@Injectable()
export class OrdersService {
  constructor(
    @Inject('USERS_SERVICE')
    private readonly client: ClientProxy,
  ) {}

  async getUser(id: string) {
    return firstValueFrom(
      this.client
        .send(
          'users.get',
          { id },
        )
        .pipe(
          timeout(3000),
        ),
    );
  }
}
```

The request fails with a timeout error if no response arrives within the configured period.

A timeout does not necessarily mean the remote operation was not executed. The remote service may have completed the operation while its response was delayed or lost.

For operations with side effects, use idempotency keys and appropriate retry policies.

# 🗁 Understanding Error Handling in Message Handlers

Message handlers can throw exceptions when an operation fails.

Example:

```typescript
import {
  Controller,
  NotFoundException,
} from '@nestjs/common';

import {
  MessagePattern,
} from '@nestjs/microservices';

@Controller()
export class UsersController {
  @MessagePattern('users.get')
  async getUser(data: {
    id: string;
  }) {
    const user =
      await this.usersService.findById(data.id);

    if (!user) {
      throw new NotFoundException(
        'User not found',
      );
    }

    return user;
  }
}
```

NestJS processes exceptions through its microservice exception-handling system.

Transporters differ in how failures are represented and delivered.

A request-response client should handle rejected requests.

An event consumer should also define what happens when processing fails, such as retrying, rejecting, or sending the message to a dead-letter queue.

# 🗁 Understanding Event Reliability

Publishing an event does not automatically guarantee successful business processing.

Reliability depends on the selected transporter and its configuration.

Consider these questions:

* Is the message persisted?
* Can consumers acknowledge messages?
* What happens when a consumer disconnects?
* Are failed messages retried?
* Is there a dead-letter mechanism?
* Can duplicate messages occur?
* Is message ordering important?

For example, RabbitMQ supports acknowledgment and dead-letter workflows.

Kafka stores records according to topic retention policies and supports consumer offset management.

Traditional Redis Pub/Sub does not retain messages for disconnected subscribers.

# 🗁 Understanding Idempotent Message Handlers

Distributed messaging systems can deliver a message more than once.

An idempotent handler produces the same effective business result when the same message is processed repeatedly.

Example:

```typescript
async function processPayment(
  event: PaymentCompletedEvent,
) {
  const existing =
    await this.processedEventsRepository.findOne({
      eventId: event.eventId,
    });

  if (existing) {
    return;
  }

  await this.database.transaction(
    async (transaction) => {
      await this.paymentsService.markCompleted(
        event.paymentId,
        transaction,
      );

      await this.processedEventsRepository.create(
        {
          eventId: event.eventId,
        },
        transaction,
      );
    },
  );
}
```

The event identifier prevents the same event from applying the business operation repeatedly.

The business operation and processed-event record should be committed atomically where possible.

A simple check followed by a separate write can still race when duplicate deliveries arrive concurrently. Enforce uniqueness at the database level and handle conflicts safely.

# 🗁 Understanding Event Naming Conventions

Message patterns should follow consistent naming rules.

Recommended examples:

| Pattern | Meaning |
| --- | --- |
| `users.get` | Retrieve a user |
| `users.create` | Create a user |
| `users.update` | Update a user |
| `users.delete` | Delete a user |
| `users.created` | A user was created |
| `orders.placed` | An order was placed |
| `payments.completed` | A payment was completed |

A useful convention is:

* Commands describe requested actions.
* Events describe facts that have already happened.

For example:

```text
Command: orders.create
Event:   orders.created
```

This distinction improves readability and reduces confusion between requests and business events.

# 🗁 Understanding Commands and Events

Commands and events represent different concepts in distributed systems.

**Command**

A command asks a service to perform an operation.

Examples:

```text
CreateUser
CancelOrder
ProcessPayment
UpdateInventory
```

A command usually has one intended logical receiver.

**Event**

An event announces that something happened.

Examples:

```text
UserCreated
OrderCancelled
PaymentProcessed
InventoryUpdated
```

An event can have multiple independent subscribers.

This distinction is especially important when implementing event-driven architecture and domain-driven design.

# 🗁 Common Message Pattern Mistakes

**Using events when a response is required**

Use request-response messaging when the caller needs a result.

**Using request-response for every interaction**

Not every operation requires an immediate response. Events can reduce coupling.

**Using inconsistent pattern names**

Inconsistent naming makes message routing difficult to maintain.

**Ignoring message validation**

Messages should be validated at service boundaries.

**Ignoring duplicate delivery**

Handlers should be designed with idempotency in mind.

**Assuming event publication means processing completed**

Publishing an event and successfully processing it are different operations.

**Retrying every failure indefinitely**

Retries should be bounded and use backoff. Permanent failures should be handled separately.

**Ignoring transport-specific context**

Acknowledgments, offsets, and metadata require the appropriate transporter context.

# 🗁 Key Takeaways

* Message patterns identify which handler processes an incoming message.
* `@MessagePattern()` handles request-response messages.
* `@EventPattern()` handles event-based messages.
* `ClientProxy.send()` sends a request and returns an Observable response.
* `ClientProxy.emit()` publishes an event without expecting a business response.
* Message payloads should have well-defined contracts.
* Incoming messages should be validated.
* Request timeouts prevent indefinite waiting.
* Transport-specific contexts expose message metadata and operations.
* Distributed consumers should handle retries and duplicate deliveries.
* Idempotency helps prevent repeated business operations.
* Commands request actions; events describe facts.

# 🗁 Practice Exercises

* Create a `users.get` request-response handler.
* Send a request using `ClientProxy.send()`.
* Convert its Observable response using `firstValueFrom()`.
* Create a `users.created` event handler.
* Publish an event using `ClientProxy.emit()`.
* Create string-based message patterns.
* Create object-based message patterns.
* Define DTOs for microservice payloads.
* Configure validation pipes for a microservice.
* Add a timeout to a request-response operation.
* Implement error handling for a missing user.
* Access RabbitMQ message context using `RmqContext`.
* Implement manual message acknowledgment.
* Design an idempotent event consumer.
* Create consistent command and event naming conventions.
* Explain the difference between message publication and successful event processing.

The objective is to design clear, reliable, and maintainable communication contracts between NestJS microservices.
