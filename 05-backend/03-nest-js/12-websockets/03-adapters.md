# NestJS WebSocket Adapters

WebSocket adapters provide the integration layer between NestJS gateways and the underlying real-time communication library.

NestJS uses adapters to abstract the details of different WebSocket implementations.

This allows developers to build gateway classes using NestJS decorators while choosing an appropriate communication platform underneath.

The main responsibilities of a WebSocket adapter include:

* Creating and configuring the WebSocket server.
* Registering gateway event handlers.
* Managing client connections.
* Handling incoming messages.
* Sending responses and events.
* Integrating the underlying transport with NestJS execution pipelines.

NestJS provides two commonly used adapters:

* `IoAdapter` — integrates Socket.IO.
* `WsAdapter` — integrates the `ws` library.

Understanding adapters helps developers choose the right real-time communication architecture.

# 🗁 Understanding WebSocket Adapter Architecture

NestJS gateways do not need to implement the low-level WebSocket protocol themselves.

Instead, they communicate through an adapter.

```text
                NestJS Application
                       |
                       v
                WebSocket Gateway
                       |
                       v
                WebSocket Adapter
                       |
              +--------+--------+
              |                 |
              v                 v
          IoAdapter          WsAdapter
              |                 |
              v                 v
          Socket.IO              ws
              |                 |
              +--------+--------+
                       |
                       v
                    Clients
```

The gateway contains application-facing event handlers, while the adapter integrates the underlying communication technology.

# 🗁 Understanding IoAdapter

`IoAdapter` is the default Socket.IO adapter used by NestJS when the Socket.IO platform package is installed.

It provides integration with Socket.IO features, including:

* Event-based communication.
* Rooms.
* Namespaces.
* Acknowledgements.
* Broadcasting.
* Reconnection support in the client.
* Multiple transport support.

Install the dependencies:

```bash
npm install @nestjs/websockets @nestjs/platform-socket.io socket.io
```

A basic gateway:

```typescript
import {
  WebSocketGateway,
  SubscribeMessage,
  MessageBody,
} from '@nestjs/websockets';

@WebSocketGateway()
export class EventsGateway {
  @SubscribeMessage('message')
  handleMessage(
    @MessageBody() data: string,
  ) {
    return {
      message: data,
    };
  }
}
```

NestJS uses `IoAdapter` by default when the Socket.IO platform is configured.

# 🗁 Understanding Socket.IO

Socket.IO is a real-time communication library built around an event-based API.

It provides functionality beyond the native WebSocket protocol.

Its features include:

* Named events.
* Rooms.
* Namespaces.
* Acknowledgements.
* Automatic reconnection support.
* Transport fallback.
* Broadcasting.
* Connection lifecycle events.

Socket.IO can use WebSocket transport, but it is not a native WebSocket implementation that accepts arbitrary WebSocket clients.

A Socket.IO client must communicate with a compatible Socket.IO server.

# 🗁 Understanding WsAdapter

`WsAdapter` integrates NestJS with the `ws` library.

The `ws` library provides a lightweight implementation of the native WebSocket protocol for Node.js.

Install the dependencies:

```bash
npm install @nestjs/websockets @nestjs/platform-ws ws
```

A basic gateway:

```typescript
import {
  WebSocketGateway,
  SubscribeMessage,
  MessageBody,
} from '@nestjs/websockets';

@WebSocketGateway()
export class EventsGateway {
  @SubscribeMessage('message')
  handleMessage(
    @MessageBody() data: string,
  ) {
    return {
      event: 'message',
      data,
    };
  }
}
```

The `WsAdapter` uses the native WebSocket message model rather than Socket.IO's event protocol.

With the `ws` adapter, messages are typically exchanged as serialized data. The application and client must agree on how event names and payloads are represented.

# 🗁 Understanding Socket.IO vs Native WebSockets

These technologies solve related problems but use different communication protocols and APIs.

| Feature | Socket.IO | Native WebSocket |
| --- | --- | --- |
| Protocol | Socket.IO protocol | WebSocket protocol |
| Event names | Built-in | Application-defined |
| Rooms | Built-in | Must be implemented |
| Namespaces | Built-in | Must be implemented |
| Acknowledgements | Built-in | Must be implemented |
| Reconnection | Client library support | Must be implemented |
| Transport fallback | Supported | Not built in |
| Message format | Socket.IO packets | WebSocket frames |
| Client | Socket.IO client | Native WebSocket or compatible client |

Use Socket.IO when its additional communication features are valuable.

Use native WebSockets when direct protocol interoperability and a lightweight communication layer are priorities.

# 🗁 Understanding the Default Adapter

NestJS normally selects the Socket.IO adapter when the Socket.IO platform package is available.

For most applications, no manual adapter registration is necessary.

Example:

```typescript
import {
  NestFactory,
} from '@nestjs/core';

import {
  AppModule,
} from './app.module';

async function bootstrap() {
  const app = await NestFactory.create(
    AppModule,
  );

  await app.listen(3000);
}

bootstrap();
```

The gateway can use the default Socket.IO platform configuration.

# 🗁 Registering a Custom Adapter

NestJS allows an application to register a WebSocket adapter manually.

The `useWebSocketAdapter()` method registers the adapter at application startup.

Example:

```typescript
import {
  NestFactory,
} from '@nestjs/core';

import {
  IoAdapter,
} from '@nestjs/platform-socket.io';

import {
  AppModule,
} from './app.module';

async function bootstrap() {
  const app = await NestFactory.create(
    AppModule,
  );

  app.useWebSocketAdapter(
    new IoAdapter(app),
  );

  await app.listen(3000);
}

bootstrap();
```

This explicitly configures the Socket.IO adapter.

Manual registration is useful when customizing adapter behavior or choosing a different implementation.

# 🗁 Registering WsAdapter

To use native WebSockets through the `ws` platform, register `WsAdapter`.

Example:

```typescript
import {
  NestFactory,
} from '@nestjs/core';

import {
  WsAdapter,
} from '@nestjs/platform-ws';

import {
  AppModule,
} from './app.module';

async function bootstrap() {
  const app = await NestFactory.create(
    AppModule,
  );

  app.useWebSocketAdapter(
    new WsAdapter(app),
  );

  await app.listen(3000);
}

bootstrap();
```

Now the application's gateways use the `ws` adapter.

The gateway implementation should be compatible with the selected adapter.

# 🗁 Understanding Adapter Compatibility

Not every Socket.IO-specific feature is available through the native WebSocket adapter.

For example:

```typescript
client.join('room-123');
```

This is a Socket.IO-specific operation.

A native WebSocket connection does not provide the same built-in room API.

If using `WsAdapter`, room management must be implemented separately.

A simplified application-level room manager might maintain a collection of clients:

```typescript
const rooms = new Map<
  string,
  Set<WebSocket>
>();
```

The application can then add and remove WebSocket connections from room collections and broadcast messages manually.

This demonstrates why adapter selection affects application architecture.

# 🗁 Understanding Gateway Configuration with Socket.IO

Socket.IO gateway options can configure the underlying server.

Example:

```typescript
@WebSocketGateway({
  namespace: '/chat',

  cors: {
    origin: [
      'http://localhost:5173',
    ],
    credentials: true,
  },

  transports: [
    'websocket',
  ],
})
export class ChatGateway {}
```

Common configuration options include:

* `namespace`
* `cors`
* `transports`
* `path`
* `pingInterval`
* `pingTimeout`
* `maxHttpBufferSize`

These options depend on the underlying Socket.IO server configuration.

Consult the Socket.IO documentation for the complete option set supported by the installed version.

# 🗁 Understanding the WebSocket Path

The WebSocket path determines the transport endpoint used by the client and server.

Example:

```typescript
@WebSocketGateway({
  path: '/realtime',
})
export class EventsGateway {}
```

A Socket.IO client can use the matching path:

```typescript
import { io } from 'socket.io-client';

const socket = io(
  'http://localhost:3000',
  {
    path: '/realtime',
  },
);
```

The Socket.IO namespace and transport path are different concepts.

For example:

```typescript
@WebSocketGateway({
  namespace: '/chat',
  path: '/socket.io',
})
export class ChatGateway {}
```

Here:

* `/chat` identifies the namespace.
* `/socket.io` identifies the transport endpoint.

The client must configure them consistently.

# 🗁 Understanding Adapter Customization

Sometimes the default adapter does not provide all the functionality required by an application.

NestJS allows developers to extend an existing adapter.

For example, a custom Socket.IO adapter can integrate a Redis adapter for communication across multiple application instances.

A simplified implementation:

```typescript
import {
  IoAdapter,
} from '@nestjs/platform-socket.io';

import {
  INestApplicationContext,
} from '@nestjs/common';

export class CustomIoAdapter
  extends IoAdapter {

  constructor(
    app: INestApplicationContext,
  ) {
    super(app);
  }
}
```

This class can be extended with additional server configuration.

For actual distributed Socket.IO support, the adapter must configure the Socket.IO server with the appropriate cluster adapter rather than simply extending the class without changing its behavior.

# 🗁 Understanding Socket.IO Redis Adapter

When an application runs multiple NestJS instances, connected clients may be distributed across different servers.

Without shared event infrastructure, an event emitted by one instance may not reach clients connected to another instance.

The Socket.IO Redis adapter distributes broadcasts between instances using Redis Pub/Sub.

Architecture:

```text
                 Load Balancer
                       |
             +---------+---------+
             |                   |
             v                   v
         NestJS A             NestJS B
             |                   |
        Socket.IO            Socket.IO
             |                   |
             +---------+---------+
                       |
                       v
                 Redis Pub/Sub
                       |
              Cross-Instance Events
```

Install the relevant packages:

```bash
npm install @socket.io/redis-adapter redis
```

A simplified adapter integration:

```typescript
import {
  IoAdapter,
} from '@nestjs/platform-socket.io';

import {
  createAdapter,
} from '@socket.io/redis-adapter';

import {
  createClient,
} from 'redis';

import {
  INestApplicationContext,
} from '@nestjs/common';

import {
  Server,
} from 'socket.io';

export class RedisIoAdapter
  extends IoAdapter {

  private adapterConstructor: ReturnType<
    typeof createAdapter
  >;

  constructor(
    app: INestApplicationContext,
  ) {
    super(app);
  }

  async connectToRedis() {
    const pubClient = createClient({
      url: process.env.REDIS_URL,
    });

    const subClient = pubClient.duplicate();

    await Promise.all([
      pubClient.connect(),
      subClient.connect(),
    ]);

    this.adapterConstructor = createAdapter(
      pubClient,
      subClient,
    );
  }

  createIOServer(
    port: number,
    options?: Record<string, unknown>,
  ): Server {
    const server = super.createIOServer(
      port,
      options,
    ) as Server;

    server.adapter(
      this.adapterConstructor,
    );

    return server;
  }
}
```

Register the adapter after connecting to Redis:

```typescript
async function bootstrap() {
  const app = await NestFactory.create(
    AppModule,
  );

  const redisAdapter = new RedisIoAdapter(app);

  await redisAdapter.connectToRedis();

  app.useWebSocketAdapter(redisAdapter);

  await app.listen(3000);
}

bootstrap();
```

In a production implementation, manage Redis client shutdown and reconnection, handle startup failures, validate configuration, and close the clients during application shutdown.

The Redis adapter distributes Socket.IO broadcasts, but it does not automatically share every aspect of application state or eliminate the need for sticky sessions when using HTTP long-polling.

# 🗁 Understanding Sticky Sessions

Sticky sessions, also called session affinity, help ensure that requests from a client are routed to the same backend instance.

They are especially important when Socket.IO uses HTTP long-polling across multiple server instances.

Example:

```text
Client A
   |
   v
Load Balancer
   |
   +------> NestJS A
   |
   +------> NestJS B
```

Without session affinity, successive polling requests may reach different instances and fail because the Socket.IO session is not available on the receiving instance.

When using WebSocket-only transport, the established connection remains attached to the server instance handling that connection.

A Redis adapter solves cross-instance event distribution; it does not replace sticky sessions for deployments that still use long-polling.

# 🗁 Understanding Load Balancer Support

Production WebSocket deployments require a load balancer or reverse proxy that supports persistent connection upgrades.

The infrastructure must correctly handle:

* HTTP upgrade requests.
* Long-lived connections.
* Idle connection timeouts.
* Connection termination.
* TLS termination.
* Backend health checks.
* Connection distribution.

For Nginx, a simplified configuration might look like this:

```nginx
location /socket.io/ {
    proxy_pass http://backend;

    proxy_http_version 1.1;

    proxy_set_header Upgrade $http_upgrade;
    proxy_set_header Connection "upgrade";

    proxy_set_header Host $host;

    proxy_read_timeout 3600s;
    proxy_send_timeout 3600s;
}
```

The exact configuration depends on the application transport, proxy topology, and deployment environment.

# 🗁 Understanding Adapter Security

An adapter does not automatically make WebSocket communication secure.

Security must be implemented at the application and infrastructure levels.

Important practices include:

* Use TLS through `wss://` in production.
* Authenticate clients.
* Authorize incoming events.
* Validate message payloads.
* Configure trusted origins.
* Limit payload sizes.
* Apply rate limiting.
* Protect room membership.
* Avoid exposing internal connection metadata.
* Monitor abnormal connection activity.

The adapter is a communication integration layer, not an authorization system.

# 🗁 Understanding Adapter Performance

Adapter selection affects application behavior and available communication features.

Consider these performance factors:

* Number of concurrent connections.
* Message frequency.
* Payload size.
* Serialization overhead.
* Broadcasting patterns.
* Room membership size.
* CPU and memory usage.
* Network bandwidth.
* Reconnection frequency.
* Distributed event traffic.

A lightweight native WebSocket implementation may be appropriate for applications with simple messaging requirements.

Socket.IO may be more suitable when its higher-level features reduce the amount of custom infrastructure the application must implement.

Performance should be measured using realistic workloads rather than assumed from library names.

# 🗁 Testing WebSocket Adapters

Adapters should be tested to verify that they support the application's communication requirements.

Testing can include:

* Connection establishment.
* Connection termination.
* Message delivery.
* Event responses.
* Broadcasting.
* Room behavior.
* Authentication.
* Authorization.
* Invalid payload handling.
* Multiple application instances.
* Redis adapter communication.

For Socket.IO tests, use `socket.io-client`.

For native WebSocket tests, use a compatible WebSocket client.

The test client must match the protocol implemented by the server.

# 🗁 Choosing the Right Adapter

| Requirement | Recommended approach |
| --- | --- |
| Event-based communication | Socket.IO |
| Built-in rooms | Socket.IO |
| Built-in namespaces | Socket.IO |
| Built-in acknowledgement support | Socket.IO |
| Native WebSocket interoperability | `ws` |
| Lightweight WebSocket messaging | `ws` |
| Cross-instance Socket.IO broadcasting | Socket.IO with a distributed adapter |
| Custom low-level communication protocol | Native WebSocket implementation |

The best choice depends on application requirements, client compatibility, scaling strategy, and operational complexity.

# 🗁 Common Adapter Mistakes

**Confusing Socket.IO with WebSocket**

Socket.IO uses its own protocol and is not interchangeable with a native WebSocket client.

**Using Socket.IO features with WsAdapter**

Rooms, namespaces, and Socket.IO-specific APIs are not automatically available through the native WebSocket adapter.

**Registering the wrong platform package**

The adapter and its underlying platform dependencies must be installed and configured correctly.

**Assuming Redis shares all application state**

The Redis adapter distributes Socket.IO events; it does not automatically synchronize databases, authentication sessions, or arbitrary in-memory state.

**Ignoring sticky sessions**

Multi-instance Socket.IO deployments using HTTP long-polling may require session affinity.

**Ignoring reverse proxy configuration**

WebSocket upgrades and persistent connections must be supported by the infrastructure.

**Treating adapter selection as a security mechanism**

Authentication, authorization, validation, and rate limiting remain application responsibilities.

# 🗁 Key Takeaways

* WebSocket adapters connect NestJS gateways to underlying communication libraries.
* `IoAdapter` integrates Socket.IO.
* `WsAdapter` integrates the native WebSocket implementation provided by `ws`.
* Socket.IO and native WebSockets use different protocols.
* NestJS allows adapters to be registered through `useWebSocketAdapter()`.
* Gateway behavior and available features depend on the selected adapter.
* Socket.IO provides rooms, namespaces, acknowledgements, and additional transport features.
* Native WebSockets require application-level implementations for many higher-level features.
* Redis adapters support cross-instance Socket.IO event distribution.
* Sticky sessions may be necessary when using HTTP long-polling across multiple instances.
* Production deployments require suitable reverse proxy, load balancer, security, and monitoring configuration.

# 🗁 Practice Exercises

* Install the Socket.IO platform dependencies.
* Create a gateway using the default `IoAdapter`.
* Explicitly register `IoAdapter`.
* Install the `ws` platform dependencies.
* Register `WsAdapter` in a separate test application.
* Compare client compatibility between Socket.IO and native WebSockets.
* Configure a custom Socket.IO namespace.
* Configure a custom transport path.
* Implement a basic room manager using native WebSockets.
* Extend `IoAdapter` with a custom adapter class.
* Integrate the Socket.IO Redis adapter.
* Run two NestJS instances and test cross-instance broadcasting.
* Configure sticky sessions in a load-balanced Socket.IO deployment.
* Configure an Nginx reverse proxy for WebSocket connections.
* Test connection lifecycle and message delivery.
* Measure connection capacity and message throughput.

The objective is to understand how NestJS abstracts WebSocket platforms and how adapter selection affects communication features, scalability, and deployment architecture.
