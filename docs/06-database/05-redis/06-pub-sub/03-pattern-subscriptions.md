# Redis Pattern Subscriptions

Redis Pub/Sub supports pattern-based subscriptions, allowing clients to receive messages from multiple channels that match a specified pattern.

Instead of subscribing to every channel individually, a subscriber can use one pattern to listen to a group of related channels.

For example, an application might have these channels:

```text
orders:created
orders:updated
orders:cancelled
orders:completed
```

A subscriber can listen to all order-related channels using:

```redis
PSUBSCRIBE orders:*
```

Redis automatically delivers messages published to channels matching the pattern.

Pattern subscriptions are particularly useful when applications use structured channel naming conventions.

# 🗁 Understanding PSUBSCRIBE

The `PSUBSCRIBE` command subscribes a client to one or more channel patterns.

Syntax:

```redis
PSUBSCRIBE pattern [pattern ...]
```

Example:

```redis
PSUBSCRIBE orders:*
```

This subscribes to channels matching the `orders:*` pattern.

Matching examples:

```text
orders:created
orders:updated
orders:cancelled
orders:completed
```

Non-matching examples:

```text
users:created
notifications:global
payments:completed
```

### 🖆 Subscribe to Multiple Patterns

A subscriber can listen to multiple patterns:

```redis
PSUBSCRIBE orders:* users:* notifications:*
```

This matches channels belonging to the order, user, and notification namespaces.

For example:

```text
orders:created
users:registered
notifications:email
```

All three channels match their respective patterns.

# 🗁 Redis Pattern Matching

Redis Pub/Sub uses glob-style pattern matching.

The most commonly used pattern characters are:

| Pattern | Meaning | Example |
| --- | --- | --- |
| `*` | Matches zero or more characters | `orders:*` |
| `?` | Matches exactly one character | `user:?` |
| `[abc]` | Matches one character from the set | `user:[123]` |
| `[a-z]` | Matches one character in a range | `user:[a-z]` |
| `[^abc]` | Matches one character not in the set | `user:[^123]` |

### 🖆 Wildcard Matching

The `*` wildcard matches any sequence of characters, including an empty sequence.

```redis
PSUBSCRIBE orders:*
```

Matches:

```text
orders:created
orders:updated
orders:123
orders:
```

### 🖆 Single-Character Matching

The `?` wildcard matches exactly one character.

```redis
PSUBSCRIBE user:?
```

Matches:

```text
user:1
user:A
user:x
```

Does not match:

```text
user:10
user:admin
```

### 🖆 Character Set Matching

Square brackets match one character from a specified set.

```redis
PSUBSCRIBE user:[123]
```

Matches:

```text
user:1
user:2
user:3
```

Does not match:

```text
user:4
user:10
```

### 🖆 Character Range Matching

Use a hyphen to specify a character range.

```redis
PSUBSCRIBE user:[a-z]
```

Matches a channel whose final character is one lowercase letter.

For example:

```text
user:a
user:m
user:z
```

### 🖆 Negated Character Sets

Use `^` at the beginning of a character set to exclude characters.

```redis
PSUBSCRIBE user:[^123]
```

This matches a single final character other than `1`, `2`, or `3`.

# 🗁 Understanding Pattern Subscription Messages

When a client subscribes using `PSUBSCRIBE`, Redis sends a pattern subscription acknowledgment.

Example:

```redis
PSUBSCRIBE orders:*
```

Response:

```text
1) "psubscribe"
2) "orders:*"
3) (integer) 1
```

The elements represent:

* Subscription event type.
* Subscribed pattern.
* Number of active channel and pattern subscriptions for the client.

When a matching channel publishes a message:

```redis
PUBLISH orders:created "Order #1001 created"
```

The subscriber receives a pattern message:

```text
1) "pmessage"
2) "orders:*"
3) "orders:created"
4) "Order #1001 created"
```

The response contains:

* `pmessage`: Indicates a pattern-matched message.
* `orders:*`: The pattern that matched.
* `orders:created`: The actual channel.
* Message payload: The published content.

The actual channel name is included so subscribers can determine which channel generated the message.

# 🗁 Understanding PUNSUBSCRIBE

The `PUNSUBSCRIBE` command removes pattern subscriptions.

Syntax:

```redis
PUNSUBSCRIBE [pattern ...]
```

Remove one pattern:

```redis
PUNSUBSCRIBE orders:*
```

Remove multiple patterns:

```redis
PUNSUBSCRIBE orders:* users:*
```

Remove all pattern subscriptions:

```redis
PUNSUBSCRIBE
```

Redis sends an acknowledgment for each removed pattern.

Example:

```text
1) "punsubscribe"
2) "orders:*"
3) (integer) 0
```

The final number represents the client's remaining channel and pattern subscriptions.

Removing a pattern subscription does not remove a separate direct subscription to the same channel.

# 🗁 Direct Subscriptions vs Pattern Subscriptions

Redis supports both direct channel subscriptions and pattern subscriptions.

| Feature | SUBSCRIBE | PSUBSCRIBE |
| --- | --- | --- |
| Subscription target | Exact channel | Channel pattern |
| Matching | Exact channel name | Glob-style pattern |
| Multiple targets | Yes | Yes |
| Message response | `message` | `pmessage` |
| Actual channel included | Yes | Yes |
| Removal command | `UNSUBSCRIBE` | `PUNSUBSCRIBE` |

### 🖆 Direct Subscription Example

```redis
SUBSCRIBE orders:created
```

This receives publications only from `orders:created`.

### 🖆 Pattern Subscription Example

```redis
PSUBSCRIBE orders:*
```

This receives publications from all channels matching the pattern.

### 🖆 Combining Both Subscription Types

A client can subscribe to exact channels and patterns simultaneously.

```redis
SUBSCRIBE system:alerts

PSUBSCRIBE orders:*
```

The client receives messages from:

* The exact `system:alerts` channel.
* Every channel matching `orders:*`.

A client can also subscribe directly to a channel and through a pattern that matches the same channel.

For example:

```redis
SUBSCRIBE orders:created
PSUBSCRIBE orders:*
```

If a message is published to `orders:created`, the client receives two deliveries:

* One direct `message` delivery.
* One pattern-based `pmessage` delivery.

Redis treats these as separate matching subscriptions.

# 🗁 Pattern Subscription Examples

### 🖆 Order Event Monitoring

Channel structure:

```text
orders:created
orders:updated
orders:cancelled
orders:completed
```

Subscribe to all order events:

```redis
PSUBSCRIBE orders:*
```

Publish events:

```redis
PUBLISH orders:created "Order created"
PUBLISH orders:updated "Order updated"
PUBLISH orders:cancelled "Order cancelled"
```

The subscriber receives all matching publications.

### 🖆 User Event Monitoring

Channel structure:

```text
users:registered
users:updated
users:deleted
```

Subscribe:

```redis
PSUBSCRIBE users:*
```

This is useful for monitoring user-related events.

### 🖆 Environment-Based Channels

Channel structure:

```text
production:orders
production:alerts
development:orders
development:alerts
```

Subscribe to production events:

```redis
PSUBSCRIBE production:*
```

Subscribe to all order events:

```redis
PSUBSCRIBE *:orders
```

### 🖆 Version-Based Channels

Channel structure:

```text
api:v1:orders
api:v1:users
api:v2:orders
api:v2:users
```

Subscribe to all version-one events:

```redis
PSUBSCRIBE api:v1:*
```

Subscribe to all order events:

```redis
PSUBSCRIBE api:*:orders
```

# 🗁 Pattern Subscriptions with Node.js

The Node.js Redis client supports pattern subscriptions through `pSubscribe()`.

Install the Redis client:

```bash
npm install redis
```

### 🖆 Create a Pattern Subscriber

Create `pattern-subscriber.js`:

```javascript
import { createClient } from "redis";

const subscriber = createClient({
  url: "redis://localhost:6379",
});

subscriber.on("error", (error) => {
  console.error("Redis subscriber error:", error);
});

async function main() {
  await subscriber.connect();

  await subscriber.pSubscribe(
    "orders:*",
    (message, channel) => {
      console.log("Channel:", channel);
      console.log("Message:", message);
    },
  );

  console.log("Listening to order events...");
}

main().catch(console.error);
```

The callback receives two arguments:

* `message`: Published message payload.
* `channel`: Actual channel that matched the pattern.

### 🖆 Create a Publisher

Create `pattern-publisher.js`:

```javascript
import { createClient } from "redis";

const publisher = createClient({
  url: "redis://localhost:6379",
});

publisher.on("error", (error) => {
  console.error("Redis publisher error:", error);
});

async function main() {
  await publisher.connect();

  await publisher.publish(
    "orders:created",
    "Order #1001 created",
  );

  await publisher.publish(
    "orders:updated",
    "Order #1001 updated",
  );

  await publisher.publish(
    "orders:cancelled",
    "Order #1002 cancelled",
  );

  await publisher.close();
}

main().catch(console.error);
```

Run the subscriber first:

```bash
node pattern-subscriber.js
```

Then run the publisher:

```bash
node pattern-publisher.js
```

Expected subscriber output:

```text
Listening to order events...

Channel: orders:created
Message: Order #1001 created

Channel: orders:updated
Message: Order #1001 updated

Channel: orders:cancelled
Message: Order #1002 cancelled
```

# 🗁 Inspecting Pattern Subscriptions

Redis provides commands for inspecting Pub/Sub activity.

### 🖆 List Active Channels

```redis
PUBSUB CHANNELS
```

This lists channels with at least one direct or pattern subscriber.

It does not list every channel that matches a pattern.

### 🖆 Count Direct Subscribers

```redis
PUBSUB NUMSUB orders:created orders:updated
```

This reports direct subscribers for the specified channels.

Pattern subscribers are not included in these counts.

### 🖆 Count Unique Patterns

```redis
PUBSUB NUMPAT
```

This reports the number of unique patterns currently subscribed to by clients.

It does not report the number of clients subscribing to those patterns.

# 🗁 Important Pattern Subscription Considerations

### 🖆 Pattern Matching Overhead

Redis must evaluate subscribed patterns against published channel names.

A large number of complex or broad patterns can increase message-processing overhead.

Prefer meaningful channel namespaces and reasonably specific patterns.

### 🖆 Overlapping Patterns

A channel can match multiple patterns.

For example:

```redis
PSUBSCRIBE orders:*
PSUBSCRIBE *:created
```

A publication to:

```text
orders:created
```

matches both patterns.

The subscriber receives a separate delivery for each matching pattern subscription.

### 🖆 Direct and Pattern Subscription Overlap

If a client subscribes directly to `orders:created` and also subscribes to `orders:*`, it receives both matching deliveries.

Application code should account for this to avoid processing the same logical event twice.

### 🖆 Pattern Subscriptions Are Not Persistent

Pattern subscriptions do not create message history.

If a subscriber disconnects, it misses publications sent during the disconnection.

### 🖆 Pattern Subscriptions Are Not Access-Control Rules

A subscription pattern controls which messages a client listens to. It does not replace Redis ACL permissions.

Use Redis ACL channel permissions to control which channels a client can publish to or subscribe to.

# 🗁 Common Mistakes

### 🖆 Confusing `*` with a Regular Expression

Redis Pub/Sub patterns use glob-style matching, not regular expressions.

For example:

```redis
PSUBSCRIBE orders:*
```

This is not a regular expression.

### 🖆 Expecting `PUBSUB NUMSUB` to Count Pattern Subscribers

`PUBSUB NUMSUB` reports direct channel subscribers only.

Use `PUBSUB NUMPAT` to inspect the number of unique active patterns.

### 🖆 Forgetting That Patterns Can Overlap

Multiple patterns can match the same channel.

This can result in multiple message deliveries to one subscriber.

### 🖆 Using Overly Broad Patterns

A pattern such as:

```redis
PSUBSCRIBE *
```

matches every channel.

This may generate unnecessary message traffic for the subscriber.

Prefer narrower patterns when possible.

### 🖆 Expecting Historical Messages

Pattern subscriptions only receive matching messages published while the subscription is active.

Use Redis Streams or durable storage when historical messages are required.

# 🗁 Hands-on Practice

### 🖆 Exercise: Basic Pattern Matching

Start a subscriber:

```redis
PSUBSCRIBE orders:*
```

Publish these messages:

```redis
PUBLISH orders:created "Order created"
PUBLISH orders:updated "Order updated"
PUBLISH orders:deleted "Order deleted"
PUBLISH users:created "User created"
```

Determine which messages are received.

### 🖆 Exercise: Multiple Patterns

Subscribe to:

```redis
PSUBSCRIBE orders:* users:*
```

Publish:

```redis
PUBLISH orders:created "New order"
PUBLISH users:registered "New user"
PUBLISH payments:completed "Payment completed"
```

Identify the matching publications.

### 🖆 Exercise: Pattern Matching Characters

Test these subscriptions separately:

```redis
PSUBSCRIBE user:?
PSUBSCRIBE user:[123]
PSUBSCRIBE user:[a-z]
PSUBSCRIBE user:[^123]
```

Publish messages to:

```text
user:1
user:2
user:4
user:a
user:ab
```

Record which messages match each pattern.

### 🖆 Exercise: Overlapping Patterns

Subscribe:

```redis
PSUBSCRIBE orders:*
PSUBSCRIBE *:created
```

Publish:

```redis
PUBLISH orders:created "Order created"
```

Observe how many deliveries the subscriber receives and identify which pattern matched each delivery.

### 🖆 Exercise: Node.js Integration

Extend the Node.js example:

* Subscribe to `orders:*`.
* Subscribe to `users:*`.
* Publish JSON events to both namespaces.
* Log the actual matching channel.
* Validate incoming event types.
* Handle malformed messages.
* Prevent duplicate application-level processing when overlapping patterns are used.

# 🗁 Knowledge Check

* What is the purpose of `PSUBSCRIBE`?
* What is the syntax of `PUNSUBSCRIBE`?
* How does pattern subscription differ from direct subscription?
* Which wildcard matches zero or more characters?
* What does the `?` wildcard represent?
* How do character sets work?
* What is the difference between `message` and `pmessage`?
* Why does a pattern message contain the actual channel name?
* Can one channel match multiple patterns?
* What happens when a client subscribes directly and through a matching pattern?
* Does `PUBSUB NUMSUB` count pattern subscribers?
* How can broad patterns affect Redis performance?
* Why are Pub/Sub pattern subscriptions unsuitable for durable message processing?

# 🗁 Key Takeaways

* `PSUBSCRIBE` listens to channels matching glob-style patterns.
* `PUNSUBSCRIBE` removes pattern subscriptions.
* Redis supports wildcards, single-character matching, and character sets.
* Pattern messages use the `pmessage` response type.
* Pattern messages include both the matching pattern and actual channel.
* Multiple patterns can match the same channel.
* Direct and pattern subscriptions can produce duplicate deliveries to one client.
* `PUBSUB NUMSUB` counts direct subscribers, not pattern subscribers.
* `PUBSUB NUMPAT` reports the number of unique active patterns.
* Pattern subscriptions provide flexible channel-based communication without creating durable message queues.

# 🗁 Further Reading

* [Redis PSUBSCRIBE](https://redis.io/docs/latest/commands/psubscribe/)
* [Redis PUNSUBSCRIBE](https://redis.io/docs/latest/commands/punsubscribe/)
* [Redis PUBSUB](https://redis.io/docs/latest/commands/pubsub/)
* [Redis PUBLISH](https://redis.io/docs/latest/commands/publish/)
* [Redis Pub/Sub Documentation](https://redis.io/docs/latest/develop/pubsub/)
* [Node.js Redis Client](https://github.com/redis/node-redis)
