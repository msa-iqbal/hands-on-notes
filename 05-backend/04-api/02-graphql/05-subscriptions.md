# GraphQL Subscriptions

GraphQL subscriptions allow clients to receive updates from the server when specific events occur.

Unlike queries and mutations, which are commonly executed as individual request-response operations, subscriptions establish a long-lived communication channel through which the server can deliver multiple updates over time.

Subscriptions are useful for building real-time features such as:

* Live notifications.
* Chat applications.
* Real-time dashboards.
* Order status updates.
* Collaborative applications.
* Live sports scores.
* Monitoring systems.

For example, when a user sends a message in a chat application, the server can publish an event that causes other subscribed clients to receive the new message.

# 🗁 Queries vs Mutations vs Subscriptions

GraphQL defines three root operation types.

| Operation | Purpose | Typical behavior |
| --- | --- | --- |
| Query | Retrieve data | Request and response |
| Mutation | Modify data | Request and response |
| Subscription | Receive event updates | Long-lived event stream |

Example query:

```graphql
query {
  messages {
    id
    content
  }
}
```

Example mutation:

```graphql
mutation {
  sendMessage(
    content: "Hello!"
    roomId: "room-101"
  ) {
    id
    content
  }
}
```

Example subscription:

```graphql
subscription {
  messageAdded(roomId: "room-101") {
    id
    content
  }
}
```

The subscription remains active and can deliver new messages as they become available.

# 🗁 Subscription Root Type

A GraphQL subscription is defined using the root `Subscription` object type.

```graphql
type Message {
  id: ID!
  content: String!
  senderId: ID!
  roomId: ID!
  createdAt: String!
}

type Subscription {
  messageAdded(roomId: ID!): Message!
}
```

The `messageAdded` field represents a subscription operation.

The `roomId` argument allows clients to subscribe to updates for a particular chat room.

The return type describes the data delivered for each event.

A GraphQL schema can define all three root operation types:

```graphql
type Query {
  messages(roomId: ID!): [Message!]!
}

type Mutation {
  sendMessage(
    roomId: ID!
    content: String!
  ): Message!
}

type Subscription {
  messageAdded(roomId: ID!): Message!
}
```

Each operation has a separate responsibility:

* Queries retrieve existing messages.
* Mutations create messages.
* Subscriptions deliver newly published messages.

# 🗁 How Subscriptions Work

A subscription typically involves a persistent connection between the client and server.

The general lifecycle is:

```text
Client
  |
  | 1. Establish connection
  v
GraphQL Server
  |
  | 2. Start subscription
  v
Subscription Resolver
  |
  | 3. Subscribe to event source
  v
Event Publisher
  |
  | 4. Publish event
  v
Subscription Resolver
  |
  | 5. Deliver event data
  v
Client
```

A typical workflow:

* The client establishes a supported subscription connection.
* The client sends a subscription operation.
* The server validates the operation and its arguments.
* The server registers the subscription with an event source.
* An event occurs in the application.
* The event source publishes the corresponding event.
* The server executes the subscription selection set.
* The client receives the event payload.
* The connection remains active for subsequent events until the subscription ends.

The exact transport and event-delivery behavior depend on the GraphQL server implementation.

# 🗁 Subscription Transport Protocols

GraphQL defines subscription operations but does not require one specific network transport.

Common transports include:

**WebSocket**

WebSocket provides a persistent, bidirectional connection between a client and server.

It is widely used for GraphQL subscriptions.

Two commonly encountered GraphQL WebSocket protocols are:

* `graphql-transport-ws`: Used by modern implementations such as `graphql-ws`.
* `subscriptions-transport-ws`: An older protocol associated with the legacy `subscriptions-transport-ws` package.

These protocols are not interchangeable. The client and server must use compatible implementations.

**Server-Sent Events**

Server-Sent Events (SSE) provide a persistent HTTP connection through which the server sends events to the client.

SSE is unidirectional at the transport level:

* The client sends requests through HTTP.
* The server streams events back to the client.

GraphQL servers can support subscriptions over SSE through suitable implementations.

**Transport comparison**

| Feature | WebSocket | Server-Sent Events |
| --- | --- | --- |
| Communication | Bidirectional | Server to client |
| Connection | Persistent | Persistent HTTP |
| Client-to-server messages | Supported | Separate HTTP requests |
| Reconnection | Application/client responsibility | Browser EventSource supports automatic reconnection |
| Binary data | Supported | Text-oriented |
| Common use | Interactive real-time applications | Server-pushed updates |

Choose a transport based on application requirements, infrastructure compatibility, authentication needs, and client support.

# 🗁 Subscription Resolvers

A subscription resolver usually has two important responsibilities:

* Subscribe to an event source.
* Transform each published event into the GraphQL response.

Many GraphQL implementations expose an asynchronous iterator for this purpose.

The iterator produces values as events become available.

A simplified resolver structure:

```javascript
const resolvers = {
  Subscription: {
    messageAdded: {
      subscribe: async (_, { roomId }, { pubsub }) => {
        return pubsub.asyncIterableIterator(
          `MESSAGE_ADDED:${roomId}`
        );
      },
    },
  },
};
```

The exact API depends on the GraphQL server and event-publishing library.

Some implementations use an event emitter, Redis Pub/Sub, a message broker, or a custom asynchronous iterator.

# 🗁 Publishing Subscription Events

A subscription needs an event source that publishes events when relevant application activity occurs.

A mutation can publish an event after successfully creating a message.

Conceptual example:

```javascript
const resolvers = {
  Mutation: {
    sendMessage: async (_, { roomId, content }, { services, pubsub }) => {
      const message = await services.messageService.create({
        roomId,
        content,
      });

      await pubsub.publish(
        `MESSAGE_ADDED:${roomId}`,
        {
          messageAdded: message,
        }
      );

      return message;
    },
  },

  Subscription: {
    messageAdded: {
      subscribe: (_, { roomId }, { pubsub }) => {
        return pubsub.asyncIterableIterator(
          `MESSAGE_ADDED:${roomId}`
        );
      },
    },
  },
};
```

The workflow is:

* A client subscribes to a room.
* Another client sends a message.
* The mutation stores the message.
* The application publishes an event.
* The subscription receives the event.
* The subscribed client receives the new message.

The example uses a simplified Pub/Sub interface. Production implementations should use a maintained event-publishing solution compatible with the selected GraphQL server.

# 🗁 Subscription with GraphQL Variables

Variables allow clients to dynamically specify subscription arguments.

Subscription operation:

```graphql
subscription MessageUpdates($roomId: ID!) {
  messageAdded(roomId: $roomId) {
    id
    content
    senderId
    createdAt
  }
}
```

Variables:

```json
{
  "roomId": "room-101"
}
```

This lets the same subscription definition be reused for different rooms.

Clients should use their GraphQL client's subscription mechanism rather than manually constructing protocol messages.

# 🗁 Filtering Subscription Events

A subscription should deliver only events relevant to the requesting client.

For example, a user subscribed to `room-101` should not automatically receive messages from `room-202`.

A basic filtering strategy uses separate event topics:

```javascript
const topic = `MESSAGE_ADDED:${roomId}`;
```

The publisher sends an event to the matching topic:

```javascript
await pubsub.publish(
  `MESSAGE_ADDED:${roomId}`,
  {
    messageAdded: message,
  }
);
```

The subscription listens to the same topic:

```javascript
const iterator = pubsub.asyncIterableIterator(
  `MESSAGE_ADDED:${roomId}`
);
```

More advanced filtering may involve:

* User identifiers.
* Organization identifiers.
* Resource ownership.
* User roles.
* Notification preferences.
* Event types.

Filtering is not a substitute for authorization. The server must verify that the authenticated user is permitted to subscribe to the requested resource.

# 🗁 Authentication and Authorization

Subscriptions introduce additional security considerations because connections and operations may remain active for a long time.

Authentication may occur during the initial connection or through an operation-level mechanism supported by the transport.

Authorization should verify that the user is allowed to receive the requested events.

Example:

```javascript
const resolvers = {
  Subscription: {
    messageAdded: {
      subscribe: async (_, { roomId }, { user, services, pubsub }) => {
        if (!user) {
          throw new Error("Authentication required");
        }

        const allowed = await services.roomService.canAccessRoom(
          user.id,
          roomId
        );

        if (!allowed) {
          throw new Error("Not authorized");
        }

        return pubsub.asyncIterableIterator(
          `MESSAGE_ADDED:${roomId}`
        );
      },
    },
  },
};
```

Important security practices:

* Authenticate subscription connections.
* Authorize each subscription operation.
* Validate subscription arguments.
* Filter events according to access permissions.
* Avoid broadcasting sensitive information.
* Apply connection and subscription limits.
* Handle expired authentication credentials.
* Revoke or terminate subscriptions when permissions change where required.

Do not assume that authentication performed once at connection establishment is sufficient for every long-running authorization requirement.

# 🗁 Connection Lifecycle

A subscription connection has a lifecycle that should be managed carefully.

Common lifecycle stages:

**Connection establishment**

The client establishes a WebSocket or other supported transport connection.

**Subscription registration**

The client sends a subscription operation and the server begins listening for events.

**Event delivery**

The server sends subscription results as events occur.

**Subscription completion**

The client or server terminates an individual subscription.

**Connection closure**

The transport connection is closed.

One connection may support multiple subscription operations, depending on the protocol.

When a client no longer needs an active subscription, it should unsubscribe to release server resources.

# 🗁 Unsubscribing and Cleanup

Subscriptions consume resources such as:

* Memory.
* Event listeners.
* Network connections.
* Message broker subscriptions.
* Application-level processing capacity.

If subscriptions are not cleaned up correctly, applications can experience memory leaks and unnecessary resource consumption.

A resolver may need to clean up an event listener when the asynchronous iterator is closed.

Conceptual example:

```javascript
async function* createMessageIterator(eventEmitter, roomId) {
  const queue = [];
  let resolveNext;

  const listener = (message) => {
    if (message.roomId !== roomId) {
      return;
    }

    queue.push(message);
    resolveNext?.();
  };

  eventEmitter.on("message", listener);

  try {
    while (true) {
      if (queue.length === 0) {
        await new Promise((resolve) => {
          resolveNext = resolve;
        });
      }

      resolveNext = undefined;

      while (queue.length > 0) {
        yield queue.shift();
      }
    }
  } finally {
    eventEmitter.off("message", listener);
  }
}
```

This is an illustrative implementation. Production iterators also need careful handling for cancellation, bounded queues, concurrent access, errors, and shutdown.

# 🗁 Client-Side Subscriptions

A browser client commonly uses a GraphQL client library that supports the selected subscription transport.

For example, a client using `graphql-ws` can establish a WebSocket connection.

```javascript
import { createClient } from "graphql-ws";

const client = createClient({
  url: "ws://localhost:4000/graphql",
});
```

Subscribe to an operation:

```javascript
const unsubscribe = client.subscribe(
  {
    query: `
      subscription MessageUpdates($roomId: ID!) {
        messageAdded(roomId: $roomId) {
          id
          content
          senderId
        }
      }
    `,
    variables: {
      roomId: "room-101",
    },
  },
  {
    next: (result) => {
      console.log("New message:", result.data);
    },

    error: (error) => {
      console.error("Subscription error:", error);
    },

    complete: () => {
      console.log("Subscription completed");
    },
  }
);
```

The `subscribe` method returns an unsubscribe function.

Call it when the client no longer needs updates:

```javascript
unsubscribe();
```

In React applications, subscription cleanup should be connected to the component or hook lifecycle so that subscriptions do not remain active after the relevant component is removed.

# 🗁 Reconnection and Reliability

Network connections can fail because of:

* Temporary network interruptions.
* Server restarts.
* Proxy or load balancer timeouts.
* Mobile network changes.
* Client device sleep.
* Authentication expiration.

A real-time application should have a reconnection strategy.

Common approaches include:

* Automatic reconnection with exponential backoff.
* Randomized retry delays to avoid synchronized reconnect storms.
* Connection health checks or heartbeats.
* Reauthentication when credentials expire.
* Subscription restoration after reconnecting.
* Fetching missed updates after reconnecting.

Reconnecting does not guarantee that no events were missed.

A WebSocket connection is not inherently a durable message queue. If the client disconnects while events are published, those events may not be delivered after reconnection.

For reliable recovery, applications can use:

* Event sequence numbers.
* Message identifiers.
* Persistent event storage.
* Cursor-based replay.
* A query to fetch updates since the last known event.

For example, a client might remember the last processed message identifier and request newer messages after reconnecting.

# 🗁 Scaling Subscriptions

A single application server can manage subscriptions for a small application, but larger systems often run multiple server instances.

Consider this deployment:

```text
             Load Balancer
                   |
          +--------+--------+
          |                 |
          v                 v
     GraphQL Server A  GraphQL Server B
          |                 |
          +--------+--------+
                   |
                   v
              Redis Pub/Sub
                   |
                   v
              Event Sources
```

If a client subscribes through Server A while a mutation is processed by Server B, an in-memory event emitter on Server B cannot directly notify Server A.

A shared event distribution system solves this problem.

Common options include:

* Redis Pub/Sub.
* Redis Streams.
* Apache Kafka.
* RabbitMQ.
* Managed messaging services.

The appropriate solution depends on throughput, persistence, ordering, replay, operational complexity, and delivery requirements.

Redis Pub/Sub distributes events to active subscribers but does not provide durable event storage. Systems requiring replay or stronger delivery guarantees need an appropriate persistent messaging mechanism.

# 🗁 Performance Considerations

Subscriptions can create substantial server load because connections may remain open for extended periods.

Important performance considerations include:

**Connection limits**

Set reasonable limits on active connections per user, IP address, and server instance.

**Subscription limits**

Prevent clients from creating excessive subscriptions.

**Event filtering**

Deliver only the events each client needs.

**Payload size**

Avoid sending unnecessarily large objects.

**Backpressure**

Control what happens when events arrive faster than a client can process them.

**Resource cleanup**

Release listeners, iterators, and broker subscriptions when operations terminate.

**Monitoring**

Track active connections, event throughput, delivery latency, errors, and resource usage.

**Horizontal scaling**

Use shared event infrastructure when subscriptions span multiple server instances.

# 🗁 Error Handling

Subscription errors can occur at several stages:

* Connection establishment.
* Authentication.
* Subscription validation.
* Authorization.
* Event source communication.
* Event execution.
* Network delivery.

A robust implementation should distinguish between operation errors and transport failures.

For example:

* An invalid subscription document should be rejected.
* An unauthorized subscription should not receive protected events.
* A temporary broker failure should be observable and handled appropriately.
* A disconnected client should be able to reconnect when supported.

The client should handle both subscription result errors and transport-level errors.

Do not assume every failure will appear as a normal GraphQL response. Some failures occur before the server can deliver a GraphQL execution result.

# 🗁 Testing Subscriptions

Subscription tests should verify the complete event lifecycle.

Useful test cases include:

* A client can establish a subscription.
* A valid event reaches the subscriber.
* An unrelated event is filtered out.
* An unauthorized user cannot subscribe.
* Multiple clients receive the appropriate event.
* Unsubscribing stops further delivery.
* Connection failures are handled.
* Reconnection restores required subscriptions.
* Cleanup releases event listeners and resources.
* Event ordering and replay behavior match application requirements.

A conceptual test workflow:

```text
Arrange:
  Start the GraphQL server.
  Establish a subscription.

Act:
  Execute a mutation that publishes an event.

Assert:
  The subscriber receives the expected payload.

Cleanup:
  Unsubscribe.
  Close the connection.
  Stop the server.
```

Test the actual transport and event infrastructure in integration tests when those components are important to production behavior.

# 🗁 Subscriptions Best Practices

* Use subscriptions for real-time event delivery.
* Keep queries, mutations, and subscriptions focused on separate responsibilities.
* Choose a transport that fits the application.
* Ensure client and server use compatible GraphQL subscription protocols.
* Authenticate connections and authorize individual operations.
* Filter events on the server.
* Avoid exposing sensitive data through broad event topics.
* Keep event payloads small and useful.
* Implement proper unsubscribe and cleanup behavior.
* Use reconnection with exponential backoff.
* Design a recovery mechanism for missed events.
* Use shared event infrastructure when scaling across server instances.
* Apply connection, subscription, and payload limits.
* Monitor active connections and event delivery performance.
* Test authorization, cleanup, reconnection, and failure scenarios.

# 🗁 Practical Exercises

**Exercise: Build a chat subscription**

Create a `messageAdded` subscription that accepts a room ID.

Publish an event whenever a new message is created.

**Exercise: Add room filtering**

Ensure subscribers receive only messages belonging to their selected room.

**Exercise: Implement authorization**

Allow users to subscribe only to rooms they are members of.

**Exercise: Add multiple subscribers**

Connect multiple clients to the same room and verify that each receives new messages.

**Exercise: Implement cleanup**

Unsubscribe a client and verify that it no longer receives events.

**Exercise: Add reconnection**

Simulate a network interruption and restore the subscription after reconnecting.

**Exercise: Support missed-event recovery**

Use message identifiers or sequence numbers to fetch events missed while a client was disconnected.

**Exercise: Scale event distribution**

Run multiple GraphQL server instances and use a shared event system so subscribers receive events regardless of which instance processes the mutation.

# 🗁 Key Takeaways

* GraphQL subscriptions deliver real-time updates from a server to clients.
* The `Subscription` root type defines available subscription operations.
* Subscriptions commonly use WebSocket or Server-Sent Events transports.
* A subscription resolver connects an operation to an event source.
* Mutations or other application services can publish events.
* Event filtering and authorization must be enforced on the server.
* Subscriptions require careful connection lifecycle and cleanup management.
* Reconnection does not automatically guarantee delivery of missed events.
* Persistent event infrastructure can support replay and recovery.
* Shared event systems help subscriptions scale across multiple server instances.
* Connection limits, backpressure, and monitoring are important for production systems.
