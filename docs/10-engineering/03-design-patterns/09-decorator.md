# Decorator Pattern

The **Decorator Pattern** is a structural design pattern that allows you to add new responsibilities to an object dynamically without modifying its original class.

It works by wrapping an object with another object that implements the same interface. Each decorator can add behavior before or after delegating operations to the wrapped object.

The pattern favors composition over inheritance and is particularly useful when multiple optional behaviors must be combined flexibly.

# 🗁 Intent

Attach additional responsibilities to an object dynamically while preserving its existing interface.

# 🗁 The Problem

Suppose an application has a data source that reads and writes data.

Over time, the application needs additional capabilities:

* Logging operations.
* Measuring execution time.
* Caching results.
* Encrypting stored data.
* Compressing data.
* Validating requests.

One approach is to create subclasses for every possible combination:

```text
FileDataSource
LoggedFileDataSource
CachedFileDataSource
LoggedCachedFileDataSource
EncryptedFileDataSource
LoggedEncryptedFileDataSource
CachedEncryptedFileDataSource
```

As optional behaviors increase, the number of subclasses can grow rapidly.

This creates several problems:

* Class proliferation.
* Repeated implementation.
* Rigid inheritance hierarchies.
* Difficulty combining behaviors.
* Increased maintenance costs.

The Decorator Pattern solves this problem by composing independent wrappers around an object.

# 🗁 Solution

Create a common component interface and implement decorators that wrap another component.

Each decorator:

1. Implements the same component interface.
2. Stores a reference to another component.
3. Adds its own behavior.
4. Delegates the original operation to the wrapped component.

Multiple decorators can be combined at runtime.

# 🗁 Structure

The pattern contains five primary participants:

* **Component:** Defines the common interface.
* **Concrete Component:** Provides the original functionality.
* **Decorator:** Implements the component interface and stores a wrapped component.
* **Concrete Decorator:** Adds a specific responsibility.
* **Client:** Uses the component without needing to know whether it is decorated.

# 🗁 Class Diagram

```mermaid
classDiagram
    class Component {
        <<interface>>
        +operation()
    }

    class ConcreteComponent {
        +operation()
    }

    class Decorator {
        <<abstract>>
        #component: Component
        +operation()
    }

    class LoggingDecorator {
        +operation()
    }

    class CachingDecorator {
        +operation()
    }

    Component <|.. ConcreteComponent
    Component <|.. Decorator
    Decorator o--> Component : wraps
    Decorator <|-- LoggingDecorator
    Decorator <|-- CachingDecorator
```

# 🗁 Execution Flow

```mermaid
sequenceDiagram
    participant Client
    participant Logging as LoggingDecorator
    participant Cache as CachingDecorator
    participant Service as ConcreteComponent

    Client->>Logging: operation()
    Logging->>Logging: Log before operation
    Logging->>Cache: operation()
    Cache->>Cache: Check cache
    Cache->>Service: operation()
    Service-->>Cache: Result
    Cache->>Cache: Store result
    Cache-->>Logging: Result
    Logging->>Logging: Log after operation
    Logging-->>Client: Result
```

# 🗁 TypeScript Implementation

Consider a service that retrieves user information. We want to add logging and caching without modifying the original service.

**Component interface**

```typescript
interface UserService {
  getUser(id: string): Promise<string>;
}
```

**Concrete component**

```typescript
class ApiUserService implements UserService {
  async getUser(id: string): Promise<string> {
    console.log(`Fetching user ${id} from API`);

    return `User ${id}`;
  }
}
```

**Decorator base class**

```typescript
abstract class UserServiceDecorator implements UserService {
  constructor(
    protected readonly service: UserService
  ) {}

  abstract getUser(id: string): Promise<string>;
}
```

**Logging decorator**

```typescript
class LoggingDecorator extends UserServiceDecorator {
  async getUser(id: string): Promise<string> {
    console.log(`Request started: ${id}`);

    try {
      const result = await this.service.getUser(id);

      console.log(`Request completed: ${id}`);

      return result;
    } catch (error) {
      console.error(`Request failed: ${id}`, error);

      throw error;
    }
  }
}
```

**Caching decorator**

```typescript
class CachingDecorator extends UserServiceDecorator {
  private readonly cache = new Map<string, string>();

  async getUser(id: string): Promise<string> {
    const cached = this.cache.get(id);

    if (cached !== undefined) {
      console.log(`Cache hit: ${id}`);

      return cached;
    }

    const result = await this.service.getUser(id);

    this.cache.set(id, result);

    return result;
  }
}
```

**Client code**

```typescript
const apiService = new ApiUserService();

const cachedService = new CachingDecorator(apiService);

const userService = new LoggingDecorator(cachedService);

async function main(): Promise<void> {
  console.log(await userService.getUser("101"));
  console.log(await userService.getUser("101"));
}

main();
```

The first request reaches the API and stores the result in the cache. The second request returns the cached result.

The original `ApiUserService` remains unchanged.

# 🗁 Understanding Decorator Order

Decorator order affects execution behavior.

Consider these two configurations:

```typescript
const first = new LoggingDecorator(
  new CachingDecorator(
    new ApiUserService()
  )
);

const second = new CachingDecorator(
  new LoggingDecorator(
    new ApiUserService()
  )
);
```

In the first configuration:

```text
Client
  |
Logging
  |
Caching
  |
API Service
```

Logging observes every request, including cache hits.

In the second configuration:

```text
Client
  |
Caching
  |
Logging
  |
API Service
```

Logging only observes requests that pass through the cache decorator. A cache hit bypasses the logging decorator.

Choose the order according to the behavior required.

# 🗁 Real-World Applications

**HTTP middleware**

Frameworks often use middleware to add functionality around request processing:

* Authentication.
* Logging.
* Rate limiting.
* Request validation.
* Response compression.

**Streams**

Stream implementations can be wrapped to add:

* Buffering.
* Compression.
* Encryption.
* Encoding.
* Monitoring.

**User interface components**

A UI component can be decorated with:

* Borders.
* Shadows.
* Tooltips.
* Scrollbars.
* Additional visual effects.

**Application services**

Service decorators can provide:

* Caching.
* Metrics.
* Logging.
* Retry policies.
* Execution tracing.

# 🗁 Decorator vs Other Patterns

| Pattern | Primary purpose |
|---|---|
| Decorator | Adds responsibilities while preserving an interface |
| Adapter | Converts one interface into another |
| Proxy | Controls access to an object |
| Facade | Simplifies access to a complex subsystem |
| Chain of Responsibility | Passes a request through multiple handlers |

A Decorator usually delegates to one wrapped component and adds behavior around its operation. A Chain of Responsibility may pass a request through a sequence of handlers where each handler can process or stop it.

# 🗁 Advantages

* Adds responsibilities dynamically.
* Follows the Open/Closed Principle.
* Favors composition over inheritance.
* Allows independent behaviors to be combined.
* Avoids creating many subclasses.
* Keeps optional functionality separated.
* Makes individual behaviors easier to test.

# 🗁 Disadvantages

* Creates additional objects and wrapper layers.
* Can make debugging more difficult.
* Decorator order can affect application behavior.
* Complex decorator stacks can be difficult to understand.
* Object identity and concrete-type assumptions may become problematic.
* Shared state between decorators can introduce concurrency issues.

# 🗁 When to Use

Use the Decorator Pattern when:

* You need optional behavior that can be combined dynamically.
* You want to extend an existing object without modifying its implementation.
* Subclass combinations are becoming difficult to maintain.
* Multiple cross-cutting responsibilities must be composed.
* You need to keep the original component independent of optional features.

Avoid it when a simple configuration option or a small, direct implementation would be clearer.

# 🗁 Best Practices

* Keep decorators focused on one responsibility.
* Preserve the wrapped component's public contract.
* Delegate operations consistently.
* Define a predictable decorator order.
* Avoid excessive wrapper layers.
* Consider error propagation and resource cleanup.
* Ensure decorators are safe for concurrent use when sharing mutable state.
* Test each decorator independently and test important combinations.
* Document behavior that changes execution order or caching semantics.

# 🗁 Testing Decorators

Test the following behaviors:

**Logging decorator**

* Logs before the wrapped operation.
* Logs after successful completion.
* Records failures.
* Preserves returned values.
* Rethrows errors without silently swallowing them.

**Caching decorator**

* Calls the underlying service on a cache miss.
* Returns cached values on subsequent requests.
* Uses the correct cache key.
* Handles failed requests appropriately.
* Applies expiration or invalidation rules when required.

**Decorator composition**

* Preserves the component interface.
* Executes wrappers in the intended order.
* Propagates results and errors correctly.
* Does not unexpectedly change the original component's behavior.

# 🗁 Practical Exercise

Build a notification service using the Decorator Pattern.

Start with this interface:

```typescript
interface Notification {
  send(message: string): void;
}
```

Implement the following components:

* `EmailNotification`: Sends the original notification.
* `NotificationDecorator`: Base decorator.
* `LoggingNotification`: Logs notification activity.
* `TimestampNotification`: Adds a timestamp.
* `UppercaseNotification`: Converts the message to uppercase.

Compose the decorators in different orders and observe how the output changes.

**Expected composition**

```typescript
const notification = new LoggingNotification(
  new TimestampNotification(
    new UppercaseNotification(
      new EmailNotification()
    )
  )
);

notification.send("Hello, developer!");
```

Verify that each decorator adds its own behavior without changing the original notification class.

# 🗁 Knowledge Check

**What is the primary purpose of the Decorator Pattern?**

To add responsibilities dynamically without modifying the original component.

**Why do decorators implement the same interface as the component?**

To preserve substitutability and allow decorated objects to be used wherever the original component is expected.

**Does decorator order matter?**

Yes. Wrapping order determines the sequence in which additional behaviors execute.

**How does Decorator differ from inheritance?**

Inheritance extends behavior through class hierarchies, while Decorator combines objects through composition at runtime.

**Can multiple decorators be applied to one object?**

Yes. Decorators can wrap other decorators to combine independent responsibilities.

# 🗁 Key Takeaways

* Decorator is a structural design pattern.
* It adds behavior dynamically through object composition.
* Decorators preserve the component interface.
* Each decorator should focus on a specific responsibility.
* Multiple decorators can be combined at runtime.
* Wrapping order determines execution behavior.
* It reduces the need for large inheritance hierarchies.
* It is useful for middleware, streams, logging, caching, and UI extensions.
