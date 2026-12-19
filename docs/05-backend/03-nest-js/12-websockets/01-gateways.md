# NestJS WebSocket Gateways

WebSockets provide a communication protocol that enables real-time, bidirectional communication between clients and servers over a persistent connection.

Unlike traditional HTTP communication, where clients typically send requests and servers return responses, WebSockets allow both sides to send messages independently after establishing a connection.

NestJS provides WebSocket gateways to implement real-time communication using a structured, decorator-based architecture.

Gateways integrate with the NestJS dependency injection system and can use providers, guards, pipes, interceptors, and exception filters.

Common use cases include:

* Real-time chat applications.
* Live notifications.
* Multiplayer games.
* Collaborative editing.
* Live dashboards.
* Real-time tracking.
* Online presence systems.
* Financial market updates.
* Monitoring applications.

# 🗁 Understanding WebSocket Communication

Traditional HTTP communication generally follows a request-response pattern.

```text
Client
   |
   | HTTP Request
   v
Server
   |
   | HTTP Response
   v
Client
```

WebSocket communication maintains a persistent connection.

```text
Client                     Server
   |                          |
   |------ Connection ------->|
   |<----- Connection --------|
   |                          |
   |------ Message ---------->|
   |<----- Message -----------|
   |------ Message ---------->|
   |<----- Message -----------|
   |                          |
   |------ Disconnect ------->|
```

Once established, either side can send messages without creating a new HTTP request for every interaction.

# 🗁 Understanding the WebSocket Protocol

WebSocket is standardized by RFC 6455.

A WebSocket connection typically begins with an HTTP upgrade request.

The client sends an HTTP request containing upgrade headers:

```http
GET /socket HTTP/1.1
Host: example.com
Upgrade: websocket
Connection: Upgrade
Sec-WebSocket-Key: generated-key
Sec-WebSocket-Version: 13
```

The server accepts the upgrade with an HTTP response:

```http
HTTP/1.1 101 Switching Protocols
Upgrade: websocket
Connection: Upgrade
Sec-WebSocket-Accept: generated-value
```

After the handshake, communication continues using WebSocket frames over the established connection.

# 🗁 Understanding WebSocket vs HTTP

| Feature | HTTP | WebSocket |
| --- | --- | --- |
| Communication | Request-response | Bidirectional |
| Connection | Commonly request-based | Persistent |
| Server-initiated messages | Requires another mechanism | Supported |
| Communication overhead | Repeated HTTP requests | Lower after handshake |
| Typical use | REST APIs | Real-time communication |

WebSockets are useful when applications need frequent, low-latency communication in both directions.

They are not automatically better than HTTP. Traditional HTTP remains appropriate for ordinary resource operations and many application workflows.

# 🗁 Understanding WebSocket Gateways

A WebSocket gateway is a NestJS class responsible for handling WebSocket communication.

Gateways are similar to controllers because they receive incoming communication and execute application logic.

However, gateways handle WebSocket events instead of ordinary HTTP route handlers.

A gateway can:

* Listen for incoming messages.
* Emit events to connected clients.
* Manage connection lifecycle events.
* Access the underlying WebSocket server.
* Inject application services.
* Validate incoming messages.
* Apply authentication and authorization.

# 🗁 Installing WebSocket Dependencies

NestJS supports WebSocket communication through its WebSocket platform packages.

For Socket.IO:

```bash
npm install @nestjs/websockets @nestjs/platform-socket.io socket.io
```

For the native WebSocket library:

```bash
npm install @nestjs/websockets @nestjs/platform-ws ws
```

The two adapters use different protocols and client libraries.

Choose the adapter based on the communication requirements.

# 🗁 Understanding WebSocket Adapters

NestJS provides different WebSocket platform adapters.

| Adapter | Underlying technology | Characteristics |
| --- | --- | --- |
| `IoAdapter` | Socket.IO | Rooms, namespaces, reconnection support, event-based API |
| `WsAdapter` | `ws` | Lightweight implementation of the native WebSocket protocol |

Socket.IO is not the same protocol as native WebSocket.

A Socket.IO client cannot directly communicate with a native WebSocket server merely because both use persistent connections.

The client and server must use compatible protocols.

# 🗁 Creating Your First WebSocket Gateway

NestJS provides the `@WebSocketGateway()` decorator.

Example:

```typescript
import {
  WebSocketGateway,
} from '@nestjs/websockets';

@WebSocketGateway()
export class EventsGateway {}
```

This creates a basic gateway using the default WebSocket platform configuration.

The gateway can be registered as a provider in a NestJS module.

# 🗁 Registering a Gateway in a Module

A gateway must be registered in the module's providers.

Example:

```typescript
import {
  Module,
} from '@nestjs/common';

import {
  EventsGateway,
} from './events.gateway';

@Module({
  providers: [
    EventsGateway,
  ],
})
export class EventsModule {}
```

The gateway is now managed by NestJS dependency injection.

It can inject services and other providers.

# 🗁 Configuring a WebSocket Port

The `@WebSocketGateway()` decorator accepts configuration options.

Example:

```typescript
@WebSocketGateway(3001)
export class EventsGateway {}
```

This configures a gateway to use port `3001` with the default Socket.IO adapter.

A gateway can also receive an options object:

```typescript
@WebSocketGateway({
  cors: {
    origin: [
      'http://localhost:5173',
    ],
  },
})
export class EventsGateway {}
```

When using Socket.IO, the options can include CORS configuration, namespaces, transports, and other supported Socket.IO server options.

If the gateway uses the same HTTP server as the NestJS application, the gateway can share the application's listening port.

# 🗁 Understanding WebSocket Gateway Lifecycle

NestJS provides lifecycle interfaces for handling client connections and disconnections.

Common lifecycle interfaces include:

* `OnGatewayInit`
* `OnGatewayConnection`
* `OnGatewayDisconnect`

These interfaces allow a gateway to execute logic at important stages of its lifecycle.

# 🗁 Understanding OnGatewayInit

`OnGatewayInit` provides a lifecycle hook that runs after the WebSocket server has been initialized.

Example:

```typescript
import {
  WebSocketGateway,
  WebSocketServer,
  OnGatewayInit,
} from '@nestjs/websockets';

import {
  Server,
} from 'socket.io';

@WebSocketGateway()
export class EventsGateway
  implements OnGatewayInit {

  @WebSocketServer()
  server: Server;

  afterInit(server: Server) {
    console.log('WebSocket server initialized');
  }
}
```

The server instance is also available through the `@WebSocketServer()` decorator.

This hook is useful for:

* Registering server-level listeners.
* Initializing gateway resources.
* Logging gateway initialization.
* Configuring server behavior.

# 🗁 Understanding OnGatewayConnection

`OnGatewayConnection` is called when a client establishes a connection.

Example:

```typescript
import {
  WebSocketGateway,
  OnGatewayConnection,
} from '@nestjs/websockets';

import {
  Socket,
} from 'socket.io';

@WebSocketGateway()
export class EventsGateway
  implements OnGatewayConnection {

  handleConnection(client: Socket) {
    console.log(
      `Client connected: ${client.id}`,
    );
  }
}
```

The `client` argument represents the connected Socket.IO client.

It can be used to inspect connection information and perform connection-level operations.

# 🗁 Understanding OnGatewayDisconnect

`OnGatewayDisconnect` is called when a client disconnects.

Example:

```typescript
import {
  WebSocketGateway,
  OnGatewayDisconnect,
} from '@nestjs/websockets';

import {
  Socket,
} from 'socket.io';

@WebSocketGateway()
export class EventsGateway
  implements OnGatewayDisconnect {

  handleDisconnect(client: Socket) {
    console.log(
      `Client disconnected: ${client.id}`,
    );
  }
}
```

This hook is useful for:

* Updating online presence.
* Removing temporary connection data.
* Cleaning up subscriptions.
* Logging connection activity.
* Releasing connection-specific resources.

# 🗁 Understanding WebSocketServer

The `@WebSocketServer()` decorator provides access to the underlying server instance.

Example with Socket.IO:

```typescript
import {
  WebSocketGateway,
  WebSocketServer,
} from '@nestjs/websockets';

import {
  Server,
} from 'socket.io';

@WebSocketGateway()
export class EventsGateway {
  @WebSocketServer()
  server: Server;
}
```

The server instance can broadcast events to connected clients.

For example:

```typescript
this.server.emit(
  'notification',
  {
    message: 'A new notification is available',
  },
);
```

This sends an event to all connected clients managed by that Socket.IO server.

# 🗁 Understanding SubscribeMessage

The `@SubscribeMessage()` decorator registers a gateway method as a handler for an incoming event.

Example:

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
    console.log(data);
  }
}
```

When a client sends the `message` event, NestJS invokes `handleMessage()`.

The `@MessageBody()` decorator extracts the incoming payload.

# 🗁 Understanding MessageBody

`@MessageBody()` extracts the message payload from an incoming WebSocket event.

Example:

```typescript
@SubscribeMessage('chat')
handleChat(
  @MessageBody() message: string,
) {
  return {
    message,
  };
}
```

A client can send:

```typescript
socket.emit(
  'chat',
  'Hello from the client',
);
```

The gateway receives the string as the handler argument.

For structured payloads, use a DTO or a typed object.

```typescript
interface ChatMessage {
  roomId: string;
  content: string;
}
```

```typescript
@SubscribeMessage('chat')
handleChat(
  @MessageBody() data: ChatMessage,
) {
  return data;
}
```

TypeScript types improve development experience but do not validate incoming runtime data. Use validation pipes or another runtime validation mechanism for untrusted payloads.

# 🗁 Understanding ConnectedSocket

The `@ConnectedSocket()` decorator extracts the connected client socket.

Example:

```typescript
import {
  ConnectedSocket,
  SubscribeMessage,
  WebSocketGateway,
} from '@nestjs/websockets';

import {
  Socket,
} from 'socket.io';

@WebSocketGateway()
export class EventsGateway {
  @SubscribeMessage('private-message')
  handlePrivateMessage(
    @ConnectedSocket() client: Socket,
  ) {
    console.log(client.id);
  }
}
```

This allows a gateway handler to access the current connection.

Common use cases include:

* Sending a response to a specific client.
* Joining or leaving rooms.
* Reading connection metadata.
* Accessing authenticated connection data.
* Managing client subscriptions.

# 🗁 Understanding Message Responses

A gateway handler can return a value.

With the Socket.IO adapter, NestJS can send a response to the originating client through the corresponding acknowledgement mechanism.

Example:

```typescript
@SubscribeMessage('ping')
handlePing() {
  return {
    message: 'pong',
  };
}
```

A Socket.IO client can receive the acknowledgement:

```typescript
socket.emit(
  'ping',
  (response) => {
    console.log(response);
  },
);
```

The returned value is not automatically a broadcast to every connected client.

Use the server or socket instance to emit events when broadcasting is required.

# 🗁 Understanding Message Acknowledgements

Acknowledgements allow a client to receive confirmation that the server processed an event.

Example:

```typescript
@SubscribeMessage('save-message')
handleSaveMessage(
  @MessageBody() data: ChatMessage,
) {
  return {
    success: true,
    message: 'Message saved',
    data,
  };
}
```

Client:

```typescript
socket.emit(
  'save-message',
  {
    roomId: 'room-1',
    content: 'Hello',
  },
  (response) => {
    console.log(response);
  },
);
```

Acknowledgements are useful for operations where the client needs confirmation.

For example:

* Saving a message.
* Joining a room.
* Updating a resource.
* Submitting an action.
* Confirming a successful operation.

# 🗁 Understanding Namespace Configuration

Socket.IO supports namespaces, which allow different logical communication channels to share one underlying connection infrastructure.

A namespace can be configured using the `namespace` option.

Example:

```typescript
@WebSocketGateway({
  namespace: 'chat',
})
export class ChatGateway {}
```

Clients connect to the namespace:

```typescript
const socket = io(
  'http://localhost:3000/chat',
);
```

Namespaces are useful for separating communication domains, such as:

* `/chat`
* `/notifications`
* `/admin`
* `/monitoring`

A namespace is different from a room. Namespaces separate communication endpoints, while rooms group sockets within a namespace.

# 🗁 Understanding Gateway Dependency Injection

Gateways support NestJS dependency injection.

A gateway can inject services to keep business logic outside the transport layer.

Example:

```typescript
@WebSocketGateway()
export class ChatGateway {
  constructor(
    private readonly chatService: ChatService,
  ) {}

  @SubscribeMessage('send-message')
  async handleMessage(
    @MessageBody() data: ChatMessage,
  ) {
    return this.chatService.createMessage(data);
  }
}
```

The gateway handles communication while `ChatService` handles application logic.

This separation improves testability and maintainability.

# 🗁 Understanding WebSocket Guards

NestJS guards can protect WebSocket handlers.

A guard can implement `CanActivate` and inspect the WebSocket execution context.

Example:

```typescript
import {
  CanActivate,
  ExecutionContext,
  Injectable,
} from '@nestjs/common';

@Injectable()
export class WsAuthGuard implements CanActivate {
  canActivate(
    context: ExecutionContext,
  ): boolean {
    const client = context.switchToWs().getClient();

    return Boolean(client.data?.user);
  }
}
```

Apply the guard to a gateway:

```typescript
@UseGuards(WsAuthGuard)
@WebSocketGateway()
export class ChatGateway {}
```

A WebSocket guard can enforce authentication or authorization rules before a message handler executes.

The user identity must first be established through a trusted authentication process, such as connection authentication or a validated token.

# 🗁 Understanding WebSocket Pipes

Pipes can validate and transform incoming WebSocket message payloads.

Example:

```typescript
import {
  IsNotEmpty,
  IsString,
} from 'class-validator';

export class SendMessageDto {
  @IsString()
  @IsNotEmpty()
  content: string;
}
```

Gateway:

```typescript
@SubscribeMessage('send-message')
handleMessage(
  @MessageBody(
    new ValidationPipe({
      whitelist: true,
      transform: true,
    }),
  )
  data: SendMessageDto,
) {
  return data;
}
```

Pipes help prevent invalid payloads from reaching business logic.

# 🗁 Understanding WebSocket Interceptors

Interceptors can wrap WebSocket handler execution.

They can be used for:

* Logging.
* Measuring execution time.
* Transforming responses.
* Handling observable streams.
* Adding execution metadata.

Example:

```typescript
@UseInterceptors(LoggingInterceptor)
@WebSocketGateway()
export class ChatGateway {}
```

Interceptors should remain focused on cross-cutting concerns rather than business logic.

# 🗁 Understanding WebSocket Exception Filters

NestJS supports exception filters for WebSocket communication.

A WebSocket exception filter can implement `WsExceptionFilter`.

Example:

```typescript
import {
  ArgumentsHost,
  Catch,
} from '@nestjs/common';

import {
  BaseWsExceptionFilter,
  WsException,
} from '@nestjs/websockets';

@Catch(WsException)
export class WebSocketExceptionFilter
  extends BaseWsExceptionFilter {

  catch(
    exception: WsException,
    host: ArgumentsHost,
  ) {
    super.catch(exception, host);
  }
}
```

A gateway can use the filter:

```typescript
@UseFilters(WebSocketExceptionFilter)
@WebSocketGateway()
export class ChatGateway {}
```

Throwing a WebSocket exception:

```typescript
throw new WsException(
  'Invalid message',
);
```

WebSocket exceptions are handled differently from ordinary HTTP exceptions.

Do not assume that an HTTP status code is automatically returned for a WebSocket event.

# 🗁 Understanding CORS Configuration

Cross-Origin Resource Sharing (CORS) controls which browser origins are permitted to communicate with a server under the applicable transport rules.

Socket.IO gateway configuration can specify allowed origins:

```typescript
@WebSocketGateway({
  cors: {
    origin: [
      'http://localhost:5173',
    ],
    credentials: true,
  },
})
export class EventsGateway {}
```

For production applications, configure an explicit allowlist of trusted origins.

Avoid using unrestricted origins when credentials are enabled.

CORS is not an authentication or authorization mechanism. A client that is not a browser may not enforce browser CORS rules, so server-side authentication and authorization remain necessary.

# 🗁 Understanding WebSocket Transport Options

Socket.IO supports multiple transports.

Common transports include:

* WebSocket.
* HTTP long-polling.

Example:

```typescript
@WebSocketGateway({
  transports: [
    'websocket',
  ],
})
export class EventsGateway {}
```

This restricts the Socket.IO server to the WebSocket transport.

By default, Socket.IO may use HTTP long-polling and upgrade to WebSocket when possible.

Transport configuration should account for the deployment environment, proxies, and client compatibility.

# 🗁 Understanding a Complete Gateway Example

The following example demonstrates a simple event gateway.

```typescript
import {
  WebSocketGateway,
  WebSocketServer,
  SubscribeMessage,
  MessageBody,
  ConnectedSocket,
  OnGatewayConnection,
  OnGatewayDisconnect,
} from '@nestjs/websockets';

import {
  Server,
  Socket,
} from 'socket.io';

interface ChatMessage {
  content: string;
}

@WebSocketGateway({
  cors: {
    origin: [
      'http://localhost:5173',
    ],
  },
})
export class ChatGateway
  implements
    OnGatewayConnection,
    OnGatewayDisconnect {

  @WebSocketServer()
  server: Server;

  handleConnection(client: Socket) {
    console.log(
      `Connected: ${client.id}`,
    );
  }

  handleDisconnect(client: Socket) {
    console.log(
      `Disconnected: ${client.id}`,
    );
  }

  @SubscribeMessage('send-message')
  handleMessage(
    @MessageBody() data: ChatMessage,
    @ConnectedSocket() client: Socket,
  ) {
    const message = {
      senderId: client.id,
      content: data.content,
      createdAt: new Date().toISOString(),
    };

    this.server.emit(
      'new-message',
      message,
    );

    return {
      success: true,
    };
  }
}
```

This gateway:

* Tracks client connections.
* Tracks client disconnections.
* Listens for `send-message`.
* Reads the message payload.
* Identifies the sending socket.
* Broadcasts `new-message` to connected clients.
* Returns an acknowledgement payload to the originating client.

For a production chat application, message validation, authentication, authorization, persistence, rate limiting, and room management should also be implemented.

# 🗁 Understanding the WebSocket Client

A Socket.IO client can connect to the NestJS gateway using the Socket.IO client library.

Install it:

```bash
npm install socket.io-client
```

Example:

```typescript
import { io } from 'socket.io-client';

const socket = io(
  'http://localhost:3000',
);

socket.on('connect', () => {
  console.log(
    'Connected:',
    socket.id,
  );
});

socket.on('new-message', (message) => {
  console.log(message);
});

socket.emit('send-message', {
  content: 'Hello from the client',
});

socket.on('disconnect', () => {
  console.log('Disconnected');
});
```

The client listens for incoming events and emits outgoing events.

The client must use the same protocol and compatible configuration as the server.

# 🗁 Understanding WebSocket vs Socket.IO

These technologies are related but different.

| Feature | Native WebSocket | Socket.IO |
| --- | --- | --- |
| Protocol | WebSocket protocol | Socket.IO protocol |
| Event names | Application-defined message format | Built-in event-based API |
| Rooms | Must be implemented separately | Built-in |
| Namespaces | Must be implemented separately | Built-in |
| Reconnection | Must be implemented separately | Built-in client support |
| Acknowledgements | Must be implemented separately | Built-in |
| Transport fallback | Not built in | Supported |
| Client compatibility | Native WebSocket clients | Socket.IO clients |

Socket.IO offers additional application-level functionality beyond the WebSocket protocol.

Choose native WebSockets when protocol simplicity and direct WebSocket interoperability are priorities.

Choose Socket.IO when its rooms, namespaces, acknowledgements, and reconnection features are valuable.

# 🗁 Understanding WebSocket Connection Management

Long-lived connections require careful resource management.

A gateway should consider:

* Maximum concurrent connections.
* Connection authentication.
* Connection timeouts.
* Heartbeats.
* Client disconnections.
* Reconnection behavior.
* Memory usage.
* Subscription cleanup.

Socket.IO includes connection-management functionality, but applications still need to manage their own user presence and business-level subscriptions.

# 🗁 Understanding Scalability Considerations

A single NestJS gateway can manage many WebSocket connections, but scaling across multiple server instances introduces additional challenges.

For example:

```text
             Load Balancer
                   |
          +--------+--------+
          |                 |
          v                 v
      Gateway A         Gateway B
          |                 |
          +--------+--------+
                   |
              Redis Adapter
                   |
              Shared Events
```

When using Socket.IO across multiple instances, a compatible adapter such as the Redis adapter can distribute events between servers.

Depending on the configured transport, load balancer, and adapter, sticky sessions may also be required.

Scaling considerations include:

* Cross-instance event delivery.
* Shared room state.
* Connection distribution.
* Session consistency.
* Authentication.
* Message ordering.
* Failure recovery.

# 🗁 Understanding WebSocket Security

WebSocket connections should be secured like other application interfaces.

Important practices include:

* Use `wss://` in production.
* Authenticate clients.
* Authorize sensitive events.
* Validate every incoming payload.
* Restrict browser origins where appropriate.
* Apply rate limits.
* Limit payload sizes.
* Avoid exposing sensitive connection metadata.
* Prevent unauthorized room access.
* Handle disconnections and expired credentials.
* Avoid trusting client-supplied user identifiers.

A connected client should never be assumed to have permission to perform every gateway operation.

# 🗁 Understanding WebSocket Error Handling

WebSocket applications should handle errors at multiple levels.

Examples include:

* Invalid message payloads.
* Authentication failures.
* Authorization failures.
* Business rule violations.
* Database errors.
* Connection failures.
* Unexpected client disconnections.

Use NestJS exception filters and appropriate application-level error events.

Keep error responses consistent and avoid exposing internal implementation details.

# 🗁 WebSocket Gateway Best Practices

* Keep gateway classes focused on communication.
* Move business logic into injectable services.
* Use DTOs for structured messages.
* Validate untrusted payloads.
* Authenticate connections.
* Authorize individual operations.
* Configure trusted browser origins.
* Use the appropriate WebSocket adapter.
* Manage connection lifecycle events.
* Clean up subscriptions and temporary state.
* Use rooms or namespaces when they improve communication organization.
* Consider horizontal scaling requirements early.
* Monitor connection counts and message throughput.
* Use secure transport in production.
* Test gateway behavior independently and through integration tests.

# 🗁 Common WebSocket Gateway Mistakes

**Confusing Socket.IO with native WebSockets**

They use different protocols and require compatible clients.

**Putting all business logic inside the gateway**

This creates tightly coupled code and makes testing difficult.

**Trusting client-supplied identities**

User identity should come from verified authentication information.

**Ignoring payload validation**

Untrusted message data must be validated before business logic processes it.

**Broadcasting sensitive data**

Broadcast only to authorized recipients.

**Ignoring connection cleanup**

Unmanaged subscriptions and connection state can cause memory leaks.

**Assuming one server instance**

Horizontal scaling requires shared communication infrastructure when clients connect to different instances.

**Using unrestricted CORS configuration**

Configure browser origins deliberately, especially when credentials are involved.

# 🗁 Key Takeaways

* WebSockets enable persistent, bidirectional client-server communication.
* NestJS implements WebSocket communication through gateways.
* `@WebSocketGateway()` declares a gateway.
* `@SubscribeMessage()` registers incoming event handlers.
* `@MessageBody()` extracts event payloads.
* `@ConnectedSocket()` provides access to the client connection.
* `@WebSocketServer()` exposes the underlying server.
* Gateway lifecycle interfaces handle initialization, connections, and disconnections.
* Gateways support dependency injection and NestJS application components.
* Socket.IO and native WebSockets are different protocols.
* Authentication, authorization, validation, and resource management are essential for production gateways.

# 🗁 Practice Exercises

* Install the NestJS WebSocket dependencies.
* Create a basic WebSocket gateway.
* Register the gateway in a module.
* Configure a custom gateway port.
* Handle client connections and disconnections.
* Create a `ping` event handler.
* Extract message payloads using `@MessageBody()`.
* Access clients using `@ConnectedSocket()`.
* Broadcast notifications to connected clients.
* Create a Socket.IO client.
* Implement message acknowledgements.
* Create separate namespaces for chat and notifications.
* Protect a gateway using an authentication guard.
* Validate incoming messages with a DTO.
* Implement a custom WebSocket exception filter.
* Configure CORS for a trusted frontend origin.
* Test a gateway using Jest.
* Explore horizontal scaling using a Socket.IO adapter.

The objective is to build a clear understanding of NestJS WebSocket gateways and how they provide the foundation for real-time application communication.
