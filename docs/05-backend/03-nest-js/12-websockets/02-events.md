# NestJS WebSocket Events

WebSocket events are the messages exchanged between clients and servers over an established WebSocket connection.

In a NestJS application, gateways handle these events and connect real-time communication with application services.

Events allow clients and servers to communicate without repeatedly creating HTTP requests.

For example, a chat application might use the following events:

| Event | Direction | Purpose |
| --- | --- | --- |
| `send-message` | Client → Server | Submit a message |
| `new-message` | Server → Client | Deliver a new message |
| `join-room` | Client → Server | Join a chat room |
| `leave-room` | Client → Server | Leave a chat room |
| `user-joined` | Server → Client | Notify room members |
| `user-left` | Server → Client | Notify room members |
| `typing` | Client → Server | Notify that a user is typing |

Understanding event design is essential for building maintainable real-time applications.

# 🗁 Understanding Event-Based Communication

In event-based communication, the client sends a named event with an optional payload.

The server listens for that event and executes the corresponding handler.

Example:

```typescript
socket.emit('send-message', {
  content: 'Hello everyone',
});
```

The NestJS gateway listens for it:

```typescript
@SubscribeMessage('send-message')
handleMessage(
  @MessageBody() data: {
    content: string;
  },
) {
  console.log(data.content);
}
```

The event name identifies the operation, while the payload contains the associated data.

# 🗁 Understanding Event Names

Event names identify specific communication operations.

A consistent naming convention makes the application easier to understand and maintain.

Example event structure:

```text
chat:message:send
chat:message:new
chat:room:join
chat:room:leave

notification:new

user:online
user:offline
```

Possible naming conventions include:

* `send-message`
* `message:new`
* `chat:message`
* `chat.message`

Choose one convention and apply it consistently.

For larger applications, namespaced event names help prevent collisions between different application modules.

# 🗁 Defining Event Constants

Scattering event names throughout an application can introduce spelling mistakes and inconsistent naming.

A centralized event definition avoids this problem.

Example:

```typescript
export const CHAT_EVENTS = {
  SEND_MESSAGE: 'chat:message:send',
  NEW_MESSAGE: 'chat:message:new',
  JOIN_ROOM: 'chat:room:join',
  LEAVE_ROOM: 'chat:room:leave',
  USER_TYPING: 'chat:user:typing',
} as const;
```

Use the constants in a gateway:

```typescript
@SubscribeMessage(
  CHAT_EVENTS.SEND_MESSAGE,
)
handleMessage(
  @MessageBody() data: SendMessageDto,
) {
  // Process the message.
}
```

The same constants can be shared with the client when the application uses a shared package or a common contract library.

For independently deployed clients, publish or document the event contract rather than relying on duplicated implementations.

# 🗁 Understanding Event Payloads

An event payload contains the data associated with an event.

A simple payload:

```typescript
socket.emit(
  'chat:message:send',
  'Hello',
);
```

A structured payload:

```typescript
socket.emit(
  'chat:message:send',
  {
    roomId: 'room-123',
    content: 'Hello',
  },
);
```

Structured payloads are generally easier to extend and validate.

A useful DTO might look like this:

```typescript
import {
  IsNotEmpty,
  IsString,
  MaxLength,
} from 'class-validator';

export class SendMessageDto {
  @IsString()
  @IsNotEmpty()
  roomId: string;

  @IsString()
  @IsNotEmpty()
  @MaxLength(2000)
  content: string;
}
```

The DTO defines the expected payload structure.

Remember that TypeScript interfaces and types disappear at runtime. Use runtime validation for incoming client data.

# 🗁 Handling Incoming Events

NestJS uses `@SubscribeMessage()` to register event handlers.

Example:

```typescript
import {
  MessageBody,
  SubscribeMessage,
  WebSocketGateway,
} from '@nestjs/websockets';

@WebSocketGateway()
export class ChatGateway {
  @SubscribeMessage('chat:message:send')
  handleMessage(
    @MessageBody() data: SendMessageDto,
  ) {
    console.log(data);

    return {
      success: true,
    };
  }
}
```

When the client emits `chat:message:send`, NestJS invokes the handler.

A handler can:

* Validate the payload.
* Call an application service.
* Persist data.
* Emit another event.
* Return an acknowledgement.
* Throw an exception when an operation fails.

# 🗁 Understanding Event Responses

A gateway handler can return a value to the originating client.

With the Socket.IO adapter, NestJS uses the Socket.IO acknowledgement mechanism when the client supplies an acknowledgement callback.

Server:

```typescript
@SubscribeMessage('chat:message:send')
handleMessage(
  @MessageBody() data: SendMessageDto,
) {
  return {
    success: true,
    message: 'Message accepted',
    data,
  };
}
```

Client:

```typescript
socket.emit(
  'chat:message:send',
  {
    roomId: 'room-123',
    content: 'Hello',
  },
  (response) => {
    console.log(response);
  },
);
```

The callback receives the acknowledgement payload.

If the client does not supply an acknowledgement callback, there is no callback to receive that response.

# 🗁 Understanding WsResponse

NestJS provides the `WsResponse` interface for returning an event name and associated data.

Its structure is:

```typescript
interface WsResponse<T = any> {
  event: string;
  data: T;
}
```

Example:

```typescript
import {
  WsResponse,
} from '@nestjs/websockets';

@SubscribeMessage('chat:message:send')
handleMessage(
  @MessageBody() data: SendMessageDto,
): WsResponse {
  return {
    event: 'chat:message:received',
    data: {
      content: data.content,
    },
  };
}
```

This is useful when a handler needs to produce a response event with an explicitly defined event name.

With the Socket.IO adapter, the returned event response is handled through NestJS's gateway message-response mechanism.

For direct Socket.IO event emission and broadcasting, use the socket or server instance.

# 🗁 Understanding Event Emission

Event emission means sending an event to a client or group of clients.

A Socket.IO server can emit an event to all connected clients:

```typescript
this.server.emit(
  'notification:new',
  {
    message: 'A new notification is available',
  },
);
```

A client can listen for that event:

```typescript
socket.on(
  'notification:new',
  (notification) => {
    console.log(notification);
  },
);
```

Event emission is commonly used for:

* Notifications.
* Chat messages.
* Live updates.
* Presence changes.
* Application status updates.

# 🗁 Sending Events to a Specific Client

Sometimes an event should be delivered to only one connected client.

Use the socket instance:

```typescript
@SubscribeMessage('private:message')
handlePrivateMessage(
  @ConnectedSocket() client: Socket,
) {
  client.emit(
    'private:message:received',
    {
      message: 'This message is private',
    },
  );
}
```

The event is sent only to the socket that triggered the handler.

This is useful for connection-specific responses and private communication.

However, a private message to a user is not necessarily the same as a message to a socket. A user may have multiple active connections, such as a laptop and a mobile device.

For user-level delivery, maintain an authenticated mapping between users and their active sockets or use a suitable room strategy.

# 🗁 Understanding Broadcasting

Broadcasting sends an event to multiple connected clients.

To send an event to every connected client:

```typescript
this.server.emit(
  'announcement',
  {
    message: 'Server maintenance at midnight',
  },
);
```

To send an event to everyone except the sender:

```typescript
client.broadcast.emit(
  'user:activity',
  {
    message: 'A user performed an action',
  },
);
```

Broadcasting is useful for application-wide notifications and shared real-time updates.

Be careful not to broadcast private information to unauthorized clients.

# 🗁 Understanding Rooms

Rooms are logical groups of connected sockets in Socket.IO.

A room allows the server to send events to selected clients without broadcasting to everyone.

For example, a chat application can organize users into rooms:

```text
Chat Server
   |
   +-- room:general
   |      |
   |      +-- Client A
   |      +-- Client B
   |
   +-- room:developers
          |
          +-- Client C
          +-- Client D
```

Rooms are particularly useful for:

* Group chats.
* Project collaboration.
* Live dashboards.
* Game sessions.
* Team notifications.
* Document collaboration.

Rooms are a Socket.IO feature, not part of the native WebSocket protocol.

# 🗁 Joining a Room

Use `client.join()` to add a socket to a room.

Example:

```typescript
@SubscribeMessage('chat:room:join')
handleJoinRoom(
  @MessageBody() data: {
    roomId: string;
  },
  @ConnectedSocket() client: Socket,
) {
  client.join(data.roomId);

  return {
    success: true,
    roomId: data.roomId,
  };
}
```

The client can request to join a room:

```typescript
socket.emit(
  'chat:room:join',
  {
    roomId: 'room-123',
  },
);
```

In a production application, verify that the authenticated user has permission to join the requested room before calling `join()`.

Never assume that knowing a room identifier grants access to it.

# 🗁 Leaving a Room

Use `client.leave()` to remove a socket from a room.

Example:

```typescript
@SubscribeMessage('chat:room:leave')
handleLeaveRoom(
  @MessageBody() data: {
    roomId: string;
  },
  @ConnectedSocket() client: Socket,
) {
  client.leave(data.roomId);

  return {
    success: true,
    roomId: data.roomId,
  };
}
```

Leaving a room stops the socket from receiving future room broadcasts.

# 🗁 Sending Events to a Room

Use `server.to(roomId).emit()` to send an event to every socket in a room.

Example:

```typescript
this.server
  .to('room-123')
  .emit(
    'chat:message:new',
    {
      content: 'Hello room members',
    },
  );
```

Only sockets currently joined to the room receive the event.

# 🗁 Broadcasting to a Room Except the Sender

Socket.IO supports excluding the current sender from a room broadcast.

Example:

```typescript
client.to('room-123').emit(
  'chat:message:new',
  {
    content: 'A new message was sent',
  },
);
```

The sender does not receive this broadcast through that socket.

Other sockets in the room receive the event.

# 🗁 Sending Events to Multiple Rooms

Socket.IO can target multiple rooms.

Example:

```typescript
this.server
  .to('room-123')
  .to('room-456')
  .emit(
    'announcement',
    {
      message: 'A shared announcement',
    },
  );
```

This targets sockets belonging to either room.

# 🗁 Understanding Socket.IO Namespaces and Rooms

Namespaces and rooms serve different purposes.

| Feature | Namespace | Room |
| --- | --- | --- |
| Purpose | Separate communication channels | Group connected sockets |
| Scope | Namespace-level endpoint | Within a namespace |
| Example | `/chat` | `room-123` |
| Main use | Separate application domains | Target selected clients |
| Protocol feature | Socket.IO | Socket.IO |

A single namespace can contain many rooms.

For example:

```text
/chat
   |
   +-- room:general
   +-- room:developers
   +-- room:announcements
```

# 🗁 Understanding User Presence Events

Presence systems track whether users are online, offline, or active.

Common presence events include:

```text
user:online
user:offline
user:typing
user:stopped-typing
```

A simple connection handler might look like this:

```typescript
handleConnection(client: Socket) {
  console.log(
    `Connected: ${client.id}`,
  );

  this.server.emit(
    'user:online',
    {
      socketId: client.id,
    },
  );
}
```

A production presence system should use authenticated user identities rather than exposing socket identifiers as user identities.

It should also account for multiple connections per user.

For example, a user should not necessarily become offline when one browser tab disconnects if another device remains connected.

# 🗁 Understanding Typing Events

Chat applications often provide typing indicators.

Client:

```typescript
socket.emit(
  'chat:user:typing',
  {
    roomId: 'room-123',
  },
);
```

Gateway:

```typescript
@SubscribeMessage('chat:user:typing')
handleTyping(
  @MessageBody() data: {
    roomId: string;
  },
  @ConnectedSocket() client: Socket,
) {
  client
    .to(data.roomId)
    .emit(
      'chat:user:typing',
      {
        socketId: client.id,
      },
    );
}
```

The event is broadcast to other sockets in the specified room.

A complete implementation should also support a stopped-typing event or an appropriate expiration mechanism.

# 🗁 Understanding Event Validation

Every incoming event payload should be treated as untrusted input.

Use DTOs and validation pipes to enforce expected payload structures.

Example:

```typescript
import {
  IsNotEmpty,
  IsString,
  MaxLength,
} from 'class-validator';

export class JoinRoomDto {
  @IsString()
  @IsNotEmpty()
  @MaxLength(100)
  roomId: string;
}
```

Gateway:

```typescript
@SubscribeMessage('chat:room:join')
handleJoinRoom(
  @MessageBody(
    new ValidationPipe({
      whitelist: true,
      transform: true,
    }),
  )
  data: JoinRoomDto,
  @ConnectedSocket() client: Socket,
) {
  client.join(data.roomId);

  return {
    success: true,
  };
}
```

Validation protects the application from malformed and unexpected payloads.

Authorization must still be checked separately. A valid room identifier does not prove that the user can access that room.

# 🗁 Understanding Event Authentication and Authorization

Authentication establishes who the connected user is.

Authorization determines which events and resources that user can access.

For example:

```text
Authenticated User
       |
       v
Send Message Event
       |
       v
Validate Payload
       |
       v
Check Room Membership
       |
       v
Save Message
       |
       v
Broadcast to Authorized Room
```

A secure event handler should not trust client-provided values such as:

```typescript
{
  userId: '123',
  role: 'admin',
  roomId: 'room-123'
}
```

The server should derive the authenticated identity from trusted authentication context and independently verify permissions.

# 🗁 Understanding Event Error Responses

Event handlers can fail because of invalid input, missing resources, insufficient permissions, or application errors.

NestJS provides `WsException` for WebSocket-specific exceptions.

Example:

```typescript
import {
  WsException,
} from '@nestjs/websockets';

@SubscribeMessage('chat:message:send')
handleMessage(
  @MessageBody() data: SendMessageDto,
) {
  if (!data.content.trim()) {
    throw new WsException(
      'Message content is required',
    );
  }

  return {
    success: true,
  };
}
```

A consistent application-level error contract can make client handling easier.

For example:

```typescript
interface SocketError {
  code: string;
  message: string;
}
```

Possible error codes:

```text
UNAUTHORIZED
FORBIDDEN
INVALID_PAYLOAD
ROOM_NOT_FOUND
RATE_LIMITED
INTERNAL_ERROR
```

Avoid returning stack traces, database details, or other internal information to clients.

# 🗁 Understanding Event Ordering

Event ordering can matter in real-time applications.

For example, a chat application should generally preserve the order in which messages are accepted and persisted for a conversation.

However, multiple clients, server instances, asynchronous processing, and network behavior can introduce ordering challenges.

Useful techniques include:

* Assigning server-generated timestamps.
* Using monotonically increasing sequence numbers where required.
* Persisting messages before broadcasting them.
* Using a consistent ordering strategy for each conversation.
* Handling duplicate events.
* Designing clients to reconcile out-of-order updates.

Do not rely exclusively on client timestamps to establish authoritative message ordering.

# 🗁 Understanding Duplicate Events

Clients may retry operations after timeouts or reconnections.

This can cause duplicate messages or repeated actions.

For important operations, use idempotency keys.

Example payload:

```typescript
interface SendMessageDto {
  roomId: string;
  content: string;
  requestId: string;
}
```

The server can store processed request identifiers and avoid executing the same logical operation more than once.

This is especially useful when clients retry message submission after an uncertain acknowledgement.

# 🗁 Understanding Event Rate Limiting

A client can generate a large number of events in a short period.

Without rate limiting, this can overload the server or enable abuse.

Examples of events that may need limits include:

* Login attempts.
* Message submission.
* Typing notifications.
* Search requests.
* Room creation.
* Resource updates.

Rate limiting can be implemented using guards, interceptors, dedicated services, or shared distributed rate-limit infrastructure.

For multiple server instances, use a shared store when consistent limits across instances are required.

# 🗁 Understanding Event Lifecycle

A typical event-processing lifecycle looks like this:

```text
Client Emits Event
       |
       v
Gateway Receives Event
       |
       v
Authentication Context
       |
       v
Guards
       |
       v
Pipes and Validation
       |
       v
Gateway Handler
       |
       v
Application Service
       |
       v
Database or External Service
       |
       v
Emit Event or Return Acknowledgement
```

The exact execution pipeline depends on the configured NestJS components.

Separating transport handling from application logic keeps the event-processing architecture maintainable.

# 🗁 Building a Simple Chat Event Workflow

The following example combines event handling, room membership, and message broadcasting.

DTO:

```typescript
import {
  IsNotEmpty,
  IsString,
  MaxLength,
} from 'class-validator';

export class SendMessageDto {
  @IsString()
  @IsNotEmpty()
  roomId: string;

  @IsString()
  @IsNotEmpty()
  @MaxLength(2000)
  content: string;
}
```

Event constants:

```typescript
export const CHAT_EVENTS = {
  JOIN_ROOM: 'chat:room:join',
  SEND_MESSAGE: 'chat:message:send',
  NEW_MESSAGE: 'chat:message:new',
} as const;
```

Gateway:

```typescript
import {
  WebSocketGateway,
  WebSocketServer,
  SubscribeMessage,
  MessageBody,
  ConnectedSocket,
  WsException,
} from '@nestjs/websockets';

import {
  UsePipes,
  ValidationPipe,
} from '@nestjs/common';

import {
  Server,
  Socket,
} from 'socket.io';

@WebSocketGateway()
export class ChatGateway {
  @WebSocketServer()
  server: Server;

  @SubscribeMessage(
    CHAT_EVENTS.JOIN_ROOM,
  )
  async joinRoom(
    @MessageBody(
      new ValidationPipe({
        whitelist: true,
        transform: true,
      }),
    )
    data: { roomId: string },

    @ConnectedSocket()
    client: Socket,
  ) {
    // Verify room access before joining.
    await client.join(data.roomId);

    return {
      success: true,
      roomId: data.roomId,
    };
  }

  @SubscribeMessage(
    CHAT_EVENTS.SEND_MESSAGE,
  )
  @UsePipes(
    new ValidationPipe({
      whitelist: true,
      transform: true,
    }),
  )
  async sendMessage(
    @MessageBody()
    data: SendMessageDto,

    @ConnectedSocket()
    client: Socket,
  ) {
    const isMember =
      client.rooms.has(data.roomId);

    if (!isMember) {
      throw new WsException(
        'You must join the room first',
      );
    }

    const message = {
      id: crypto.randomUUID(),
      roomId: data.roomId,
      senderSocketId: client.id,
      content: data.content,
      createdAt: new Date().toISOString(),
    };

    this.server
      .to(data.roomId)
      .emit(
        CHAT_EVENTS.NEW_MESSAGE,
        message,
      );

    return {
      success: true,
      messageId: message.id,
    };
  }
}
```

This is a learning example. A production implementation should use authenticated user identity, a room authorization service, persistent message storage, and an appropriate idempotency strategy. Socket membership alone should not be treated as proof of current authorization.

# 🗁 Understanding Event Testing

WebSocket events should be tested at different levels.

Unit tests can verify gateway handler logic.

Integration tests can verify interaction with services.

End-to-end tests can connect a real Socket.IO client to the NestJS application and exchange events.

Example client-side test setup:

```typescript
import { io, Socket } from 'socket.io-client';

let client: Socket;

beforeAll(() => {
  client = io(
    'http://localhost:3000',
    {
      transports: ['websocket'],
    },
  );
});

afterAll(() => {
  client.disconnect();
});
```

A test should verify that:

* The client can connect.
* Expected events are accepted.
* Invalid payloads are rejected.
* Unauthorized operations fail.
* Acknowledgements contain the expected data.
* Room broadcasts reach the intended clients.
* Other clients do not receive private events.

Use timeouts carefully and clean up all clients and application resources after tests.

# 🗁 WebSocket Event Best Practices

* Use consistent event naming conventions.
* Define event names centrally.
* Use structured payloads.
* Validate every incoming payload.
* Keep event handlers focused.
* Move business logic into services.
* Authenticate connections.
* Authorize individual event operations.
* Verify room access before joining.
* Use acknowledgements for operations requiring confirmation.
* Use room broadcasts instead of unnecessary global broadcasts.
* Design important operations to handle retries and duplicates.
* Apply rate limits to expensive or frequently triggered events.
* Keep event contracts documented.
* Test both successful and unsuccessful communication paths.

# 🗁 Common WebSocket Event Mistakes

**Using inconsistent event names**

Inconsistent naming creates integration problems between clients and servers.

**Broadcasting every event globally**

This can expose private information and waste resources.

**Trusting client-provided identities**

The server must establish identity through trusted authentication context.

**Skipping runtime validation**

TypeScript types do not validate incoming network payloads.

**Treating acknowledgements as broadcasts**

An acknowledgement is associated with the originating event, not automatically every connected client.

**Ignoring duplicate requests**

Retries can create duplicate records unless important operations are designed to be idempotent.

**Allowing unrestricted room access**

A room identifier is not an authorization credential.

**Embedding business logic in event handlers**

Keep gateways focused on communication and delegate application operations to services.

# 🗁 Key Takeaways

* WebSocket events represent named messages exchanged between clients and servers.
* `@SubscribeMessage()` registers incoming event handlers.
* Event payloads should use structured contracts and runtime validation.
* Socket.IO acknowledgements provide confirmation to the originating client.
* `WsResponse` represents a named event response in NestJS.
* `server.emit()` broadcasts to connected clients.
* `client.emit()` sends an event to one connected socket.
* Socket.IO rooms organize sockets into logical groups.
* Namespaces and rooms solve different communication problems.
* Authentication and authorization must be enforced independently.
* Idempotency and ordering matter for important real-time operations.
* Event testing should cover connections, payloads, acknowledgements, rooms, and authorization.

# 🗁 Practice Exercises

* Define centralized event constants.
* Create a DTO for sending chat messages.
* Implement a `send-message` event handler.
* Return an acknowledgement to the client.
* Broadcast a new-message event.
* Create a private event for one connected client.
* Implement room joining and leaving.
* Broadcast messages to a specific room.
* Implement typing and stopped-typing events.
* Create user online and offline notifications.
* Validate event payloads using `ValidationPipe`.
* Protect event handlers using a WebSocket guard.
* Implement room-level authorization.
* Add rate limiting to message submission.
* Prevent duplicate message creation using an idempotency key.
* Write integration tests for room broadcasts.
* Write end-to-end tests using Socket.IO clients.

The objective is to design reliable, secure, and maintainable event contracts for real-time NestJS applications.
