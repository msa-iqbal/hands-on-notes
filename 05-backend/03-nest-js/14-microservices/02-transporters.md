# NestJS Microservice Transporters

A transporter is the communication mechanism that allows NestJS microservices to exchange messages.

NestJS provides a transport abstraction through `@nestjs/microservices`, allowing applications to use different communication technologies without completely changing their message handlers.

For example, a service can communicate using TCP, Redis, RabbitMQ, Kafka, NATS, MQTT, or gRPC.

Each transporter has different characteristics related to:

* Communication model.
* Message delivery.
* Message routing.
* Persistence.
* Ordering.
* Scalability.
* Fault tolerance.
* Infrastructure requirements.

Understanding transporters is important when designing distributed backend applications because the transport affects how services communicate and how reliably messages are delivered.

# 🗁 Understanding Transporters

A transporter defines how messages travel between microservices.

Example:

```text
       Users Service
              |
              v
          Transport
              |
       +------+------+------+
       |      |      |      |
       v      v      v      v
      TCP   Redis RabbitMQ Kafka
       |      |      |      |
       +------+------+------+
              |
              v
        Orders Service
```

NestJS provides a consistent programming interface while the underlying transport handles communication.

A transporter is not the same as a message pattern.

* Transporter: Determines how messages are transmitted.
* Message pattern: Identifies which handler should process a message.
* Message handler: Implements the operation.
* Client proxy: Sends messages through the configured transport.

# 🗁 Understanding Available NestJS Transporters

NestJS supports several built-in transport strategies.

| Transporter | Communication Technology | Typical Use |
| --- | --- | --- |
| TCP | TCP sockets | Direct service communication |
| Redis | Redis Pub/Sub | Lightweight message distribution |
| RabbitMQ | AMQP | Message queues and background processing |
| Kafka | Event streaming | Distributed event processing |
| NATS | NATS messaging | Lightweight distributed messaging |
| MQTT | MQTT broker | IoT and device communication |
| gRPC | HTTP/2 and Protocol Buffers | Strongly typed RPC |

The transport should be selected according to application requirements rather than familiarity alone.

# 🗁 Understanding Transport Configuration

NestJS transport configuration is provided through `Transport` and `MicroserviceOptions`.

Example:

```typescript
import { NestFactory } from '@nestjs/core';

import {
  MicroserviceOptions,
  Transport,
} from '@nestjs/microservices';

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

  await app.listen();
}

bootstrap();
```

The `transport` property selects the communication technology.

The `options` property contains transporter-specific configuration.

Different transporters have different configuration requirements.

# 🗁 Understanding TCP Transporter

TCP is a connection-oriented transport protocol.

NestJS TCP transport enables direct communication between microservices over TCP sockets.

It is useful when services need straightforward request-response communication without introducing a separate message broker.

Install the microservices package:

```bash
npm install @nestjs/microservices
```

# 🗁 Creating a TCP Microservice

Create a microservice application:

```typescript
import { NestFactory } from '@nestjs/core';

import {
  MicroserviceOptions,
  Transport,
} from '@nestjs/microservices';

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

  await app.listen();
}

bootstrap();
```

The application listens for incoming TCP messages on port `3001`.

# 🗁 Creating a TCP Message Handler

A controller can receive messages using `@MessagePattern()`.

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
  getUser(id: string) {
    return {
      id,
      name: 'Muhammad',
      email: 'user@example.com',
    };
  }
}
```

The handler receives a message matching the specified pattern.

The returned value becomes the response to a request-response message.

# 🗁 Connecting to a TCP Microservice

A client application can create a `ClientProxy` using `ClientsModule`.

```typescript
import { Module } from '@nestjs/common';

import {
  ClientsModule,
  Transport,
} from '@nestjs/microservices';

@Module({
  imports: [
    ClientsModule.register([
      {
        name: 'USERS_SERVICE',

        transport: Transport.TCP,

        options: {
          host: '127.0.0.1',
          port: 3001,
        },
      },
    ]),
  ],

  exports: [ClientsModule],
})
export class UsersClientModule {}
```

The registered client can be injected into a service.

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
        { cmd: 'get_user' },
        id,
      ),
    );
  }
}
```

`ClientProxy.send()` returns an Observable.

`firstValueFrom()` converts the first emitted result into a Promise.

# 🗁 Understanding Redis Transporter

Redis is an in-memory data structure store that also provides Pub/Sub messaging.

NestJS supports Redis transport through Redis Pub/Sub.

Redis transport is useful for lightweight event distribution and communication between services.

Install the Redis client dependency:

```bash
npm install @nestjs/microservices ioredis
```

# 🗁 Configuring Redis Transport

A Redis microservice can be configured as follows:

```typescript
import { NestFactory } from '@nestjs/core';

import {
  MicroserviceOptions,
  Transport,
} from '@nestjs/microservices';

import { AppModule } from './app.module';

async function bootstrap() {
  const app =
    await NestFactory.createMicroservice<MicroserviceOptions>(
      AppModule,
      {
        transport: Transport.REDIS,

        options: {
          host: 'localhost',
          port: 6379,
        },
      },
    );

  await app.listen();
}

bootstrap();
```

The microservice connects to the Redis server.

# 🗁 Handling Redis Messages

Redis transport supports message handlers and event handlers.

Example request-response handler:

```typescript
@Controller()
export class UsersController {
  @MessagePattern({
    cmd: 'get_user',
  })
  getUser(id: string) {
    return {
      id,
      name: 'Muhammad',
    };
  }
}
```

Example event handler:

```typescript
@Controller()
export class UsersEventsController {
  @EventPattern('user_created')
  handleUserCreated(data: {
    id: string;
    name: string;
  }) {
    console.log('User created:', data);
  }
}
```

# 🗁 Understanding Redis Pub/Sub Limitations

Redis Pub/Sub distributes messages to currently subscribed clients.

Traditional Redis Pub/Sub does not persist messages for disconnected subscribers.

This means:

* Subscribers receive messages while subscribed.
* Messages are not stored for later consumption.
* Disconnected subscribers can miss events.
* It does not provide a durable message queue.

Use Redis Streams or a dedicated message broker when durable message processing is required.

# 🗁 Understanding RabbitMQ Transporter

RabbitMQ is a message broker that supports asynchronous messaging through queues and exchanges.

NestJS provides RabbitMQ transport through its RMQ transporter.

RabbitMQ is useful for:

* Background job processing.
* Asynchronous service communication.
* Work distribution.
* Event-driven architectures.
* Message acknowledgments.
* Retry and dead-letter workflows.

Install the dependency:

```bash
npm install @nestjs/microservices amqplib amqp-connection-manager
```

# 🗁 Configuring RabbitMQ Transport

Example:

```typescript
import { NestFactory } from '@nestjs/core';

import {
  MicroserviceOptions,
  Transport,
} from '@nestjs/microservices';

import { AppModule } from './app.module';

async function bootstrap() {
  const app =
    await NestFactory.createMicroservice<MicroserviceOptions>(
      AppModule,
      {
        transport: Transport.RMQ,

        options: {
          urls: [
            'amqp://localhost:5672',
          ],

          queue: 'users_queue',

          queueOptions: {
            durable: true,
          },

          noAck: false,
        },
      },
    );

  await app.listen();
}

bootstrap();
```

Important options:

* `urls`: RabbitMQ connection URLs.
* `queue`: Queue used by the microservice.
* `queueOptions`: Queue declaration options.
* `noAck`: Controls automatic acknowledgment behavior.

A durable queue survives broker restarts, but durable queues alone do not guarantee that every message is safely processed. Message persistence, publisher confirms, acknowledgments, and consumer behavior also matter.

# 🗁 Handling RabbitMQ Messages

A message handler can process requests:

```typescript
@Controller()
export class UsersController {
  @MessagePattern({
    cmd: 'get_user',
  })
  getUser(id: string) {
    return {
      id,
      name: 'Muhammad',
    };
  }
}
```

An event handler can process published events:

```typescript
@Controller()
export class UsersEventsController {
  @EventPattern('user_created')
  handleUserCreated(data: {
    id: string;
    name: string;
  }) {
    console.log(data);
  }
}
```

# 🗁 Understanding RabbitMQ Acknowledgments

Acknowledgments tell RabbitMQ whether a message has been successfully processed.

When manual acknowledgment is enabled, consumers can acknowledge a message after completing their work.

Example:

```typescript
import { Controller } from '@nestjs/common';

import {
  Ctx,
  EventPattern,
  RmqContext,
} from '@nestjs/microservices';

@Controller()
export class NotificationsController {
  @EventPattern('send_notification')
  async handleNotification(
    data: NotificationPayload,
    @Ctx() context: RmqContext,
  ) {
    const channel = context.getChannelRef();

    const message = context.getMessage();

    try {
      await this.notificationsService.send(data);

      channel.ack(message);
    } catch (error) {
      channel.nack(
        message,
        false,
        false,
      );

      throw error;
    }
  }
}
```

The third argument of `nack()` controls whether RabbitMQ should requeue the message.

Requeueing without a bounded retry strategy can create repeated processing loops.

Configure dead-letter exchanges and retry policies for failed messages.

# 🗁 Understanding Kafka Transporter

Apache Kafka is a distributed event-streaming platform.

It stores events in topics and allows multiple consumers to process them.

NestJS supports Kafka through its Kafka transporter.

Kafka is useful for:

* Event-driven architectures.
* High-throughput event processing.
* Distributed data pipelines.
* Event replay.
* Multiple independent consumers.
* Stream processing.

Install the dependency:

```bash
npm install @nestjs/microservices kafkajs
```

# 🗁 Understanding Kafka Topics

A topic is a named stream of records.

Example:

```text
users.created
orders.created
payments.completed
inventory.updated
```

Producers publish records to topics.

Consumers subscribe to topics and process records.

Kafka topics can be divided into partitions.

Partitions allow records to be distributed across brokers and consumed in parallel.

Ordering is guaranteed within a partition, not globally across all partitions.

# 🗁 Configuring Kafka Transport

Example:

```typescript
import { NestFactory } from '@nestjs/core';

import {
  MicroserviceOptions,
  Transport,
} from '@nestjs/microservices';

import { AppModule } from './app.module';

async function bootstrap() {
  const app =
    await NestFactory.createMicroservice<MicroserviceOptions>(
      AppModule,
      {
        transport: Transport.KAFKA,

        options: {
          client: {
            clientId: 'users-service',

            brokers: [
              'localhost:9092',
            ],
          },

          consumer: {
            groupId: 'users-consumer',
          },
        },
      },
    );

  await app.listen();
}

bootstrap();
```

The `client` section configures the Kafka client.

The `consumer` section configures the consumer group.

# 🗁 Understanding Kafka Message Handlers

NestJS can handle Kafka messages using `@MessagePattern()`.

```typescript
@Controller()
export class UsersController {
  @MessagePattern('users.get')
  getUser(
    @Payload() data: { id: string },
  ) {
    return {
      id: data.id,
      name: 'Muhammad',
    };
  }
}
```

For Kafka, the message payload is commonly accessed using `@Payload()`.

The Kafka context can also be accessed through `@Ctx()` when additional metadata is required.

# 🗁 Understanding Kafka Event Handlers

Kafka events can be handled using `@EventPattern()`.

```typescript
@Controller()
export class OrdersEventsController {
  @EventPattern('orders.created')
  handleOrderCreated(
    @Payload() data: OrderCreatedEvent,
  ) {
    console.log(
      'New order:',
      data,
    );
  }
}
```

Events allow multiple consumers to react independently to the same business occurrence.

For example, an `orders.created` event might be consumed by:

* Inventory Service.
* Notifications Service.
* Analytics Service.
* Shipping Service.

# 🗁 Understanding NATS Transporter

NATS is a lightweight messaging system designed for distributed communication.

NestJS supports NATS through its NATS transporter.

NATS is useful for:

* Request-response messaging.
* Event distribution.
* Lightweight service communication.
* Distributed systems.
* Low-latency messaging.

Install the dependency:

```bash
npm install @nestjs/microservices nats
```

# 🗁 Configuring NATS Transport

Example:

```typescript
import { NestFactory } from '@nestjs/core';

import {
  MicroserviceOptions,
  Transport,
} from '@nestjs/microservices';

import { AppModule } from './app.module';

async function bootstrap() {
  const app =
    await NestFactory.createMicroservice<MicroserviceOptions>(
      AppModule,
      {
        transport: Transport.NATS,

        options: {
          servers: [
            'nats://localhost:4222',
          ],
        },
      },
    );

  await app.listen();
}

bootstrap();
```

The service connects to a NATS server.

# 🗁 Understanding NATS Subjects

NATS routes messages using subjects.

Example subjects:

```text
users.created
users.updated
orders.created
payments.completed
```

A subscriber can listen to a specific subject.

Wildcards can match multiple subjects.

For example:

```text
users.*
```

This matches one subject token after `users`.

NATS subject design should reflect meaningful application events and communication boundaries.

# 🗁 Understanding MQTT Transporter

MQTT is a lightweight messaging protocol commonly used in IoT systems.

It uses a publish-subscribe communication model.

MQTT is useful for:

* IoT devices.
* Sensors.
* Smart home systems.
* Industrial monitoring.
* Low-bandwidth networks.
* Device telemetry.

Install the dependency:

```bash
npm install @nestjs/microservices mqtt
```

# 🗁 Configuring MQTT Transport

Example:

```typescript
import { NestFactory } from '@nestjs/core';

import {
  MicroserviceOptions,
  Transport,
} from '@nestjs/microservices';

import { AppModule } from './app.module';

async function bootstrap() {
  const app =
    await NestFactory.createMicroservice<MicroserviceOptions>(
      AppModule,
      {
        transport: Transport.MQTT,

        options: {
          url: 'mqtt://localhost:1883',
        },
      },
    );

  await app.listen();
}

bootstrap();
```

The microservice connects to an MQTT broker.

# 🗁 Understanding MQTT Topics

MQTT uses topics to organize messages.

Example:

```text
devices/sensor-01/temperature
devices/sensor-01/humidity
devices/sensor-02/temperature
```

Devices publish messages to topics.

Other clients subscribe to the topics they need.

MQTT also supports quality-of-service levels:

| QoS | Delivery Behavior |
| --- | --- |
| 0 | At most once |
| 1 | At least once |
| 2 | Exactly once at the MQTT protocol delivery level |

QoS 2 does not automatically guarantee exactly-once business processing across an entire application. Application-level side effects still require appropriate idempotency and transactional design.

# 🗁 Understanding gRPC Transporter

gRPC is a high-performance Remote Procedure Call framework.

It commonly uses HTTP/2 and Protocol Buffers for structured communication.

NestJS supports gRPC through its gRPC transporter.

gRPC is useful for:

* Strongly typed service contracts.
* Efficient service-to-service communication.
* Cross-language microservices.
* Streaming communication.
* High-performance RPC.

Install the dependency:

```bash
npm install @nestjs/microservices @grpc/grpc-js @grpc/proto-loader
```

# 🗁 Understanding Protocol Buffers

Protocol Buffers define message structures and service contracts.

Example `users.proto`:

```protobuf
syntax = "proto3";

package users;

service UsersService {
  rpc GetUser (GetUserRequest)
    returns (UserResponse);
}

message GetUserRequest {
  string id = 1;
}

message UserResponse {
  string id = 1;
  string name = 2;
  string email = 3;
}
```

The `.proto` file defines:

* Package name.
* Service name.
* RPC methods.
* Request messages.
* Response messages.
* Field types.

The contract can be shared between services written in different programming languages.

# 🗁 Configuring gRPC Transport

Example:

```typescript
import { NestFactory } from '@nestjs/core';

import {
  MicroserviceOptions,
  Transport,
} from '@nestjs/microservices';

import { join } from 'node:path';

import { AppModule } from './app.module';

async function bootstrap() {
  const app =
    await NestFactory.createMicroservice<MicroserviceOptions>(
      AppModule,
      {
        transport: Transport.GRPC,

        options: {
          package: 'users',

          protoPath: join(
            process.cwd(),
            'proto/users.proto',
          ),

          url: '127.0.0.1:50051',
        },
      },
    );

  await app.listen();
}

bootstrap();
```

The `package` must match the package declared in the Protocol Buffers definition.

The `protoPath` points to the schema file.

# 🗁 Understanding gRPC Service Handlers

NestJS uses `@GrpcMethod()` to handle gRPC methods.

```typescript
import { Controller } from '@nestjs/common';

import {
  GrpcMethod,
} from '@nestjs/microservices';

@Controller()
export class UsersController {
  @GrpcMethod('UsersService', 'GetUser')
  getUser(data: {
    id: string;
  }) {
    return {
      id: data.id,
      name: 'Muhammad',
      email: 'user@example.com',
    };
  }
}
```

The handler method corresponds to the RPC operation defined in the `.proto` file.

gRPC also supports streaming RPC patterns, which are useful for continuous data exchange.

# 🗁 Understanding Transporter Comparison

| Transport | Primary Model | Persistence Characteristics | Common Use |
| --- | --- | --- | --- |
| TCP | Direct messaging | No broker persistence | Internal RPC |
| Redis Pub/Sub | Publish-subscribe | No message history | Lightweight events |
| RabbitMQ | Queue and exchange | Durable messaging options | Background jobs |
| Kafka | Distributed event log | Retained records | Event streaming |
| NATS Core | Subject-based messaging | No message persistence by default | Lightweight messaging |
| MQTT | Publish-subscribe | Broker-dependent session and message persistence | IoT |
| gRPC | RPC and streaming | No message broker persistence | Typed service communication |

Persistence depends on the broker configuration and transport features. A transport choice alone does not guarantee a specific delivery model.

# 🗁 Understanding Transport Selection

Choose a transporter according to the communication requirements.

**Choose TCP when:**

* Services need straightforward direct communication.
* A simple request-response model is sufficient.
* Broker-based messaging is unnecessary.

**Choose Redis when:**

* Lightweight event distribution is needed.
* Redis is already part of the infrastructure.
* Durable message history is not required.

**Choose RabbitMQ when:**

* Background jobs need queue-based processing.
* Consumers need acknowledgment mechanisms.
* Routing and dead-letter workflows are important.

**Choose Kafka when:**

* Applications process large event streams.
* Events need to be retained and replayed.
* Multiple consumer groups need independent access.

**Choose NATS when:**

* Lightweight, low-latency messaging is required.
* Subject-based routing is useful.
* The system benefits from NATS messaging capabilities.

**Choose MQTT when:**

* Devices communicate over constrained networks.
* IoT messaging is required.
* Publish-subscribe device communication is appropriate.

**Choose gRPC when:**

* Strongly typed RPC contracts are required.
* Cross-language communication is important.
* Streaming or efficient service-to-service communication is needed.

# 🗁 Understanding Environment-Based Transport Configuration

Transport settings should not be hardcoded into production applications.

Use environment variables or centralized configuration.

Example:

```typescript
const transportOptions = {
  host: process.env.USERS_SERVICE_HOST ?? '127.0.0.1',

  port: Number(
    process.env.USERS_SERVICE_PORT ?? 3001,
  ),
};
```

A transport-specific configuration provider can be used to validate and manage these values.

Keep credentials and broker connection URLs in secure configuration systems rather than committing secrets to source control.

# 🗁 Understanding Transporter Security

Transporters introduce network communication boundaries.

Important security considerations include:

* Use TLS when communication crosses untrusted networks.
* Authenticate clients where supported.
* Restrict broker access.
* Apply least-privilege permissions.
* Validate incoming messages.
* Protect connection credentials.
* Restrict exposed network ports.
* Monitor connection failures.
* Avoid trusting internal network traffic automatically.

For example, a RabbitMQ account should not have unrestricted administrative permissions when it only needs access to a specific queue.

# 🗁 Understanding Transporter Reliability

A reliable microservice should account for communication failures.

Important techniques include:

* Connection timeouts.
* Request timeouts.
* Retry with exponential backoff.
* Circuit breakers.
* Message acknowledgments.
* Dead-letter queues.
* Idempotent handlers.
* Health checks.
* Graceful shutdown.

Not every transporter implements these features in the same way.

For example, a direct TCP request does not provide the same durability guarantees as a persistent RabbitMQ queue or retained Kafka topic.

# 🗁 Common Transporter Mistakes

**Choosing a transport without understanding its guarantees**

Different transports have different delivery and persistence characteristics.

**Treating Redis Pub/Sub as a durable queue**

Traditional Redis Pub/Sub does not retain messages for disconnected subscribers.

**Assuming TCP provides message persistence**

TCP provides reliable byte-stream delivery within a connection, not durable application-level message storage.

**Ignoring message acknowledgment**

Queue consumers can lose or repeatedly process messages if acknowledgment behavior is poorly designed.

**Assuming Kafka guarantees global ordering**

Kafka ordering is maintained within partitions, not across an entire topic.

**Ignoring connection management**

Applications need appropriate connection lifecycle and failure handling.

**Hardcoding broker credentials**

Credentials should be managed through secure configuration.

**Using one transporter for every requirement**

Different communication patterns may justify different transport technologies.

# 🗁 Key Takeaways

* Transporters determine how NestJS microservices communicate.
* NestJS provides a common abstraction through `@nestjs/microservices`.
* TCP supports direct service communication.
* Redis provides lightweight Pub/Sub messaging.
* RabbitMQ supports queue-based messaging and acknowledgments.
* Kafka provides distributed event streaming and retained records.
* NATS provides subject-based messaging.
* MQTT is useful for IoT communication.
* gRPC provides strongly typed RPC using Protocol Buffers.
* Transport selection should consider persistence, delivery, ordering, throughput, and operational requirements.
* Security, retries, timeouts, and observability remain important regardless of transport.

# 🗁 Practice Exercises

* Install `@nestjs/microservices` in a NestJS project.
* Create a TCP microservice on port `3001`.
* Configure a TCP `ClientProxy`.
* Send a request using `ClientProxy.send()`.
* Convert the returned Observable into a Promise.
* Configure Redis transport and handle an event.
* Explain why Redis Pub/Sub is not a durable queue.
* Connect a NestJS microservice to RabbitMQ.
* Implement manual acknowledgment for a RabbitMQ consumer.
* Configure a Kafka consumer and subscribe to a topic.
* Create a Kafka event handler.
* Configure a NATS microservice.
* Design MQTT topics for temperature sensors.
* Define a gRPC service using Protocol Buffers.
* Implement a gRPC method using `@GrpcMethod()`.
* Compare the delivery characteristics of RabbitMQ, Kafka, and Redis Pub/Sub.
* Move transport configuration into environment variables.
* Design a secure communication strategy for three microservices.

The objective is to understand the available NestJS transporters and select the appropriate communication technology for each distributed-system requirement.
