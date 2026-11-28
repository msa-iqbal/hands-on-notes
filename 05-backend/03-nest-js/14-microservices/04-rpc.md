# NestJS Microservice RPC

RPC stands for Remote Procedure Call. It is a communication technique that allows one application to invoke an operation exposed by another application over a network.

In a microservices architecture, RPC allows services to communicate through defined operations without directly accessing each other's internal implementation.

For example, an Orders Service might request user information from a Users Service:

```text
       Orders Service
              |
              | getUser(userId)
              v
         Users Service
              |
              | Execute operation
              v
        Return user data
              |
              v
       Orders Service
```

NestJS supports RPC-style communication through its microservices package.

RPC is particularly useful when a service needs an immediate result from another service to complete its operation.

# 🗁 Understanding RPC

In a local application, one class can call a method belonging to another class directly.

Example:

```typescript
const user = usersService.findOne('user-101');
```

In a distributed application, the Users Service may run in a separate process or on another server.

The Orders Service cannot directly invoke its internal method. Instead, it sends a request through a communication transport.

Conceptually:

```typescript
const user = await usersClient.getUser('user-101');
```

The client sends a network request, the remote service processes it, and the result is returned.

RPC hides some communication details behind a client interface, but the operation still depends on network availability, serialization, timeouts, and remote error handling.

# 🗁 Understanding RPC Communication Flow

A typical RPC interaction follows this sequence:

* The client invokes a remote operation.
* The client serializes the request.
* The transport sends the request to the remote service.
* The remote service receives and deserializes the request.
* NestJS identifies the matching message handler.
* The handler executes the requested operation.
* The result is serialized and returned.
* The client receives the response.

Example:

```text
Client Application
       |
       | 1. Invoke remote operation
       v
ClientProxy
       |
       | 2. Send request
       v
Transport Layer
       |
       | 3. Deliver request
       v
Remote Microservice
       |
       | 4. Match message pattern
       v
Message Handler
       |
       | 5. Execute operation
       v
Business Logic
       |
       | 6. Return result
       v
Transport Layer
       |
       | 7. Deliver response
       v
Client Application
```

The transport layer handles the communication mechanism, while the message handler implements the operation.

# 🗁 Understanding RPC in NestJS

NestJS provides two important components for RPC-style microservice communication:

* `ClientProxy`: Sends requests to a microservice.
* `@MessagePattern()`: Defines a handler for incoming requests.

The client uses `send()` to initiate request-response communication.

The receiving microservice processes the request and returns a result.

# 🗁 Creating an RPC Microservice

Create a microservice using TCP transport.

```typescript
import { NestFactory } from '@nestjs/core';

import {
  MicroserviceOptions,
  Transport,
} from '@nestjs/microservices';

import { UsersModule } from './users.module';

async function bootstrap() {
  const app =
    await NestFactory.createMicroservice<MicroserviceOptions>(
      UsersModule,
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

The Users Service listens for incoming requests on port `3001`.

# 🗁 Creating an RPC Handler

Use `@MessagePattern()` to define an RPC operation.

```typescript
import { Controller } from '@nestjs/common';

import {
  MessagePattern,
  Payload,
} from '@nestjs/microservices';

@Controller()
export class UsersController {
  @MessagePattern('users.get')
  getUser(
    @Payload() data: { id: string },
  ) {
    return {
      id: data.id,
      name: 'Muhammad',
      email: 'user@example.com',
    };
  }
}
```

The `users.get` pattern identifies the operation.

When a matching request arrives, NestJS invokes `getUser()` and sends its returned value to the requester.

# 🗁 Registering an RPC Client

The client application needs a configured `ClientProxy`.

NestJS provides `ClientsModule.register()` for registering clients through dependency injection.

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

The `USERS_SERVICE` token identifies the registered client.

# 🗁 Calling a Remote Procedure

Inject `ClientProxy` into a service.

```typescript
import { Inject, Injectable } from '@nestjs/common';

import {
  ClientProxy,
} from '@nestjs/microservices';

import { firstValueFrom } from 'rxjs';

@Injectable()
export class OrdersService {
  constructor(
    @Inject('USERS_SERVICE')
    private readonly usersClient: ClientProxy,
  ) {}

  async getUser(id: string) {
    return firstValueFrom(
      this.usersClient.send(
        'users.get',
        { id },
      ),
    );
  }
}
```

The `send()` method sends the request and returns an Observable.

`firstValueFrom()` subscribes to the Observable and converts its first response into a Promise.

The calling service can then use normal asynchronous JavaScript syntax.

# 🗁 Understanding RPC Payloads

An RPC request contains the information required by the remote operation.

Example:

```typescript
this.usersClient.send(
  'users.get',
  {
    id: 'user-101',
  },
);
```

The receiving handler accesses the payload:

```typescript
@MessagePattern('users.get')
getUser(
  @Payload() data: { id: string },
) {
  return this.usersService.findById(data.id);
}
```

Use DTOs or shared contracts to define request and response structures.

Example:

```typescript
export class GetUserRequest {
  id: string;
}
```

A response contract can also be defined:

```typescript
export interface UserResponse {
  id: string;
  name: string;
  email: string;
}
```

Shared contracts improve consistency between services.

However, TypeScript types are removed at runtime. Validate incoming requests independently at each service boundary.

# 🗁 Understanding Asynchronous RPC

RPC operations are generally asynchronous because network communication takes time.

NestJS `ClientProxy.send()` returns an RxJS Observable.

Example:

```typescript
const response$ = this.usersClient.send(
  'users.get',
  {
    id: 'user-101',
  },
);
```

The request is not initiated until the Observable is subscribed to.

Convert it into a Promise:

```typescript
const user = await firstValueFrom(response$);
```

Alternatively, use RxJS operators to transform or control the response.

```typescript
import {
  catchError,
  firstValueFrom,
  timeout,
  throwError,
} from 'rxjs';

async getUser(id: string) {
  return firstValueFrom(
    this.usersClient
      .send(
        'users.get',
        { id },
      )
      .pipe(
        timeout(3000),

        catchError((error) => {
          return throwError(() => error);
        }),
      ),
  );
}
```

The timeout operator prevents the caller from waiting indefinitely for a response.

The error handling shown here rethrows the error. In a production application, the service should translate and handle failures according to its business requirements.

# 🗁 Understanding RPC Error Handling

Remote operations can fail for several reasons:

* The remote service is unavailable.
* The request payload is invalid.
* The requested resource does not exist.
* The remote operation encounters a business error.
* The network connection fails.
* The response takes too long.
* The remote service returns an unexpected result.

Example handler:

```typescript
import {
  Controller,
  NotFoundException,
} from '@nestjs/common';

import {
  MessagePattern,
  Payload,
} from '@nestjs/microservices';

@Controller()
export class UsersController {
  @MessagePattern('users.get')
  async getUser(
    @Payload() data: { id: string },
  ) {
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

NestJS microservices have an exception-handling mechanism for request-response messages.

When an RPC operation fails, the client should handle the resulting error rather than assuming a successful response.

Avoid returning internal stack traces, database credentials, or sensitive infrastructure details to remote callers.

# 🗁 Understanding RpcException

NestJS provides `RpcException` for representing microservice-specific errors.

Example:

```typescript
import { Controller } from '@nestjs/common';

import {
  MessagePattern,
  Payload,
  RpcException,
} from '@nestjs/microservices';

@Controller()
export class UsersController {
  @MessagePattern('users.get')
  async getUser(
    @Payload() data: { id: string },
  ) {
    const user =
      await this.usersService.findById(data.id);

    if (!user) {
      throw new RpcException({
        status: 404,
        message: 'User not found',
        code: 'USER_NOT_FOUND',
      });
    }

    return user;
  }
}
```

The client can handle the error:

```typescript
try {
  const user = await firstValueFrom(
    this.usersClient.send(
      'users.get',
      { id: 'user-101' },
    ),
  );

  console.log(user);
} catch (error) {
  console.error(
    'RPC request failed:',
    error,
  );
}
```

Use structured error contracts so callers can distinguish business failures from infrastructure failures.

# 🗁 Understanding RPC Timeouts

A timeout defines how long a client waits for a remote operation.

Without a timeout, a request can remain pending longer than the application can tolerate.

Example:

```typescript
import {
  firstValueFrom,
  timeout,
} from 'rxjs';

async getUser(id: string) {
  return firstValueFrom(
    this.usersClient
      .send(
        'users.get',
        { id },
      )
      .pipe(
        timeout(5000),
      ),
  );
}
```

This example limits the wait to five seconds.

A timeout is not proof that the remote operation failed.

The remote service might still be processing the request after the caller stops waiting.

This is particularly important for operations involving payments, orders, or other state changes.

# 🗁 Understanding RPC Retries

Retries can help recover from temporary communication failures.

However, retrying every failed request is not safe.

Consider an order creation request:

```text
Client
  |
  | Create order
  v
Orders Service
  |
  | Order successfully created
  v
Response lost
  |
  v
Client times out
  |
  | Retry request
  v
Orders Service
```

Without idempotency, the retry could create a duplicate order.

A safe retry strategy should consider:

* Whether the operation is idempotent.
* Whether the error is temporary.
* Maximum retry attempts.
* Exponential backoff.
* Request deadlines.
* Idempotency keys.
* Duplicate request detection.

Example using RxJS retry:

```typescript
import {
  firstValueFrom,
  retry,
  timeout,
  timer,
} from 'rxjs';

async getUser(id: string) {
  return firstValueFrom(
    this.usersClient
      .send(
        'users.get',
        { id },
      )
      .pipe(
        timeout(3000),

        retry({
          count: 2,

          delay: (error, retryCount) => {
            const delayMs =
              retryCount * 1000;

            return timer(delayMs);
          },
        }),
      ),
  );
}
```

This example retries twice with increasing delays.

Production retry policies should distinguish transient failures from permanent failures and should be bounded by an overall request deadline.

# 🗁 Understanding RPC Idempotency

An operation is idempotent when repeating it produces the same effective result as performing it once.

For example, retrieving a user is naturally read-only and generally safe to retry.

Creating a payment or order may not be naturally idempotent.

An idempotency key can identify repeated requests.

Example:

```typescript
this.ordersClient.send(
  'orders.create',
  {
    idempotencyKey: 'request-abc-123',

    customerId: 'user-101',

    productId: 'product-201',
  },
);
```

The receiving service should store and enforce the idempotency key.

A database uniqueness constraint and an atomic transaction can help prevent concurrent duplicate operations.

Idempotency is especially important when network failures make the result of an earlier request uncertain.

# 🗁 Understanding RPC and HTTP APIs

RPC and REST are different approaches to application communication.

| Feature | RPC | REST |
| --- | --- | --- |
| Primary abstraction | Operations | Resources |
| Interaction | Invoke a remote procedure | Exchange representations of resources |
| Example | `users.get` | `GET /users/101` |
| Contracts | Method and message contracts | Resource and HTTP contracts |
| Common transports | TCP, gRPC, message brokers | HTTP |
| Typical use | Internal service operations | Public and internal web APIs |

Neither approach is universally better.

REST is useful when resource-oriented HTTP interfaces are appropriate.

RPC is useful when services need operation-oriented communication.

NestJS can support both approaches within the same application.

# 🗁 Understanding RPC and gRPC

gRPC is a particular RPC framework.

RPC is the broader communication concept, while gRPC provides a concrete implementation with features such as:

* Protocol Buffers.
* HTTP/2 transport.
* Strongly defined service contracts.
* Unary RPC.
* Client streaming.
* Server streaming.
* Bidirectional streaming.

NestJS supports gRPC through its gRPC transporter.

Example RPC contract:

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
}
```

The NestJS handler can implement the operation using `@GrpcMethod()`.

```typescript
import {
  Controller,
} from '@nestjs/common';

import {
  GrpcMethod,
} from '@nestjs/microservices';

@Controller()
export class UsersGrpcController {
  @GrpcMethod('UsersService', 'GetUser')
  getUser(data: {
    id: string;
  }) {
    return this.usersService.findById(data.id);
  }
}
```

This is an RPC implementation using gRPC rather than NestJS's generic message-pattern transport.

# 🗁 Understanding RPC Performance

RPC introduces network communication overhead.

Performance depends on several factors:

* Network latency.
* Serialization and deserialization.
* Request and response size.
* Remote processing time.
* Connection management.
* Number of network calls.
* Concurrency.
* Transport implementation.

A common performance problem is excessive sequential RPC calls.

For example:

```typescript
const user = await getUser(userId);

const orders = await getOrders(userId);

const payments = await getPayments(userId);
```

If these operations are independent, they can execute concurrently:

```typescript
const [
  user,
  orders,
  payments,
] = await Promise.all([
  getUser(userId),
  getOrders(userId),
  getPayments(userId),
]);
```

Parallel requests can reduce total waiting time, although they increase concurrent load on downstream services.

Use concurrency limits when fan-out requests could overwhelm dependent services.

# 🗁 Understanding RPC Security

Remote procedure calls create service-to-service security boundaries.

Important considerations include:

* Authenticate service clients.
* Authorize access to individual operations.
* Use TLS for protected network communication.
* Validate incoming request payloads.
* Restrict network access.
* Protect service credentials.
* Avoid exposing internal exceptions.
* Apply request size limits.
* Monitor suspicious traffic.

A service should not assume that every request from an internal network is trusted.

Authorization should be enforced by the service responsible for the protected resource.

# 🗁 Understanding RPC Limitations

RPC provides convenient service communication, but it introduces distributed-system complexity.

Common limitations include:

* Network latency.
* Remote service availability dependencies.
* Timeout handling.
* Partial failures.
* Retry complexity.
* Tight runtime dependency between caller and receiver.
* Contract compatibility requirements.
* Cascading failures.

For example, if the Orders Service synchronously depends on the Users Service, a Users Service outage may prevent order processing.

Use timeouts, circuit breakers, fallbacks, and carefully designed service boundaries to reduce the impact of downstream failures.

# 🗁 Common RPC Mistakes

**Treating remote calls like local function calls**

Remote calls can fail because of network and service availability problems.

**Ignoring timeouts**

Every synchronous dependency should have an appropriate timeout policy.

**Retrying non-idempotent operations blindly**

Retries can create duplicate side effects.

**Returning internal errors**

Expose stable error contracts instead of infrastructure details.

**Creating excessive RPC chains**

Long synchronous call chains increase latency and failure propagation.

**Ignoring contract compatibility**

Changes to request and response structures can break dependent services.

**Assuming a timeout cancels remote execution**

A client timeout does not necessarily stop the remote operation.

**Ignoring downstream service capacity**

Concurrent RPC requests can overload a dependency.

# 🗁 Key Takeaways

* RPC allows one service to invoke operations exposed by another service.
* NestJS uses `ClientProxy` to send requests.
* `@MessagePattern()` defines request-response handlers.
* `ClientProxy.send()` returns an RxJS Observable.
* `firstValueFrom()` converts the response into a Promise.
* RPC operations should have appropriate timeouts.
* Retries must account for idempotency and duplicate requests.
* `RpcException` represents microservice-specific errors.
* gRPC is a concrete RPC framework supported by NestJS.
* RPC introduces network latency and distributed failure modes.
* Service contracts should be explicit and validated.
* Excessive synchronous dependencies can reduce system resilience.

# 🗁 Practice Exercises

* Create a Users microservice using TCP transport.
* Implement a `users.get` RPC handler.
* Register a `ClientProxy` using `ClientsModule`.
* Inject the client into an Orders Service.
* Call the remote operation using `send()`.
* Convert the Observable response using `firstValueFrom()`.
* Create a structured request DTO.
* Define a response contract.
* Implement an RPC handler that returns a `RpcException`.
* Add a timeout to remote requests.
* Implement a bounded retry policy.
* Explain why retrying order creation can create duplicates.
* Implement idempotency using a request key.
* Compare RPC with REST.
* Implement a simple gRPC operation using Protocol Buffers.
* Measure the effect of sequential versus concurrent RPC calls.
* Design a failure-handling strategy for a service with three synchronous dependencies.

The objective is to understand RPC communication in NestJS and implement remote operations with reliable contracts, error handling, and appropriate failure-management strategies.
