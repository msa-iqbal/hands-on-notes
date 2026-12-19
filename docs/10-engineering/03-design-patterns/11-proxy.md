# Proxy Pattern

The **Proxy Pattern** is a structural design pattern that provides a substitute object that controls access to another object.

The proxy implements the same interface as the real object and forwards requests to it when appropriate. Before or after forwarding a request, the proxy can perform additional operations such as access control, lazy initialization, caching, logging, or remote communication.

The client interacts with the proxy without needing to know whether it is communicating with the real object directly or through an intermediary.

# 🗁 Intent

Provide a surrogate or placeholder for another object to control access to it.

# 🗁 The Problem

Imagine an application that loads large images from remote storage.

Loading every image immediately can cause problems:

* Unnecessary network requests.
* Increased memory consumption.
* Slower application startup.
* Expensive resource initialization.
* Uncontrolled access to sensitive resources.

A similar problem occurs when accessing protected services. Every request may need authorization checks, logging, or rate limiting.

Embedding all these responsibilities inside the real object can make it complicated.

# 🗁 Solution

Introduce a proxy that implements the same interface as the real object.

The proxy receives client requests and decides how to handle them.

It may:

* Create the real object only when needed.
* Check permissions before forwarding requests.
* Return previously cached results.
* Log access attempts.
* Forward requests to a remote service.
* Reject unauthorized operations.

The real object remains focused on its primary responsibility.

# 🗁 Structure

The Proxy Pattern typically contains four participants:

* **Subject:** Defines the common interface.
* **Real Subject:** Implements the actual functionality.
* **Proxy:** Implements the same interface and controls access to the real subject.
* **Client:** Uses the subject interface without depending on its concrete implementation.

# 🗁 Class Diagram

```mermaid
classDiagram
    class Image {
        <<interface>>
        +display()
    }

    class RealImage {
        -filename
        +loadFromDisk()
        +display()
    }

    class ImageProxy {
        -filename
        -realImage
        +display()
    }

    class Client {
        +renderImage()
    }

    Image <|.. RealImage
    Image <|.. ImageProxy
    ImageProxy --> RealImage : controls access
    Client --> Image : uses
```

# 🗁 Execution Flow

```mermaid
sequenceDiagram
    participant Client
    participant Proxy as ImageProxy
    participant Real as RealImage

    Client->>Proxy: display()
    Proxy->>Proxy: Check initialization

    alt Image not loaded
        Proxy->>Real: create RealImage
        Real->>Real: Load image
        Real-->>Proxy: Initialized
    else Image already loaded
        Proxy->>Proxy: Reuse existing image
    end

    Proxy->>Real: display()
    Real-->>Proxy: Display result
    Proxy-->>Client: Complete
```

# 🗁 TypeScript Implementation

Consider an image viewer that should load an image only when it is actually displayed.

**Subject interface**

```typescript
interface Image {
  display(): void;
}
```

**Real subject**

```typescript
class RealImage implements Image {
  constructor(
    private readonly filename: string
  ) {
    this.loadFromDisk();
  }

  private loadFromDisk(): void {
    console.log(`Loading image: ${this.filename}`);
  }

  display(): void {
    console.log(`Displaying image: ${this.filename}`);
  }
}
```

**Proxy**

```typescript
class ImageProxy implements Image {
  private realImage?: RealImage;

  constructor(
    private readonly filename: string
  ) {}

  display(): void {
    if (!this.realImage) {
      this.realImage = new RealImage(this.filename);
    }

    this.realImage.display();
  }
}
```

**Client code**

```typescript
const image: Image = new ImageProxy("photo.jpg");

// The real image has not been loaded yet.

image.display();

// The image is loaded and displayed.

image.display();

// The existing image instance is reused.
```

The proxy delays creation of the real image until the first call to `display()`.

This technique is called **lazy initialization**.

# 🗁 Access Control Proxy

A proxy can also enforce authorization before allowing access to a resource.

**Subject interface**

```typescript
interface Document {
  read(): string;
}
```

**Real subject**

```typescript
class ConfidentialDocument implements Document {
  read(): string {
    return "Confidential company information";
  }
}
```

**Proxy**

```typescript
class DocumentProxy implements Document {
  constructor(
    private readonly document: Document,
    private readonly role: string
  ) {}

  read(): string {
    if (this.role !== "admin") {
      throw new Error("Access denied");
    }

    console.log("Access granted");

    return this.document.read();
  }
}
```

**Client code**

```typescript
const document = new ConfidentialDocument();

const adminDocument = new DocumentProxy(
  document,
  "admin"
);

console.log(adminDocument.read());

const userDocument = new DocumentProxy(
  document,
  "user"
);

try {
  console.log(userDocument.read());
} catch (error) {
  console.error(error);
}
```

The proxy checks the caller's role before forwarding the operation.

In production systems, authorization decisions should use trusted identity and permission information rather than relying on a role string supplied directly by an untrusted caller.

# 🗁 Types of Proxies

**Virtual Proxy**

Controls access to expensive resources and creates them only when needed.

Examples:

* Large images.
* Complex objects.
* Expensive database connections.
* Resource-intensive components.

**Protection Proxy**

Controls access according to authorization rules.

Examples:

* Role-based access control.
* Permission checks.
* Restricted document access.
* Administrative operations.

**Remote Proxy**

Represents an object that exists in another process or on another machine.

Examples:

* Remote API clients.
* RPC clients.
* Distributed service communication.

**Caching Proxy**

Stores results and returns cached values when possible.

Examples:

* API response caching.
* Database query caching.
* Expensive computation results.

**Logging Proxy**

Records operations before forwarding requests.

Examples:

* Audit logging.
* Request tracing.
* Operation monitoring.

**Smart Reference Proxy**

Performs additional operations whenever an object is accessed.

Examples:

* Reference counting.
* Resource management.
* Lazy resource acquisition.

# 🗁 Real-World Applications

**HTTP clients**

A proxy can wrap an HTTP client to add authentication headers, logging, retries, and request metrics.

**Database access**

A database proxy can control connection access, cache selected queries, or manage connection acquisition.

**Remote services**

A remote proxy can expose a local-looking interface while communicating with a service over a network.

**File systems**

A proxy can enforce permissions or delay opening large files.

**Frameworks and libraries**

JavaScript's `Proxy` object provides language-level interception of operations such as property access, assignment, and function application.

# 🗁 JavaScript Proxy Example

JavaScript provides a built-in `Proxy` constructor that intercepts operations on another object.

```javascript
const user = {
  name: "Muhammad",
  role: "developer"
};

const userProxy = new Proxy(user, {
  get(target, property, receiver) {
    console.log(`Reading property: ${String(property)}`);

    return Reflect.get(target, property, receiver);
  },

  set(target, property, value, receiver) {
    console.log(`Updating property: ${String(property)}`);

    return Reflect.set(target, property, value, receiver);
  }
});

console.log(userProxy.name);

userProxy.role = "architect";
```

The `get` trap intercepts property reads, while the `set` trap intercepts property assignments.

Using `Reflect` helps preserve the standard semantics of the intercepted operations.

# 🗁 Proxy vs Other Patterns

| Pattern | Primary purpose |
|---|---|
| Proxy | Controls access to an object |
| Decorator | Adds responsibilities to an object |
| Adapter | Converts an interface |
| Facade | Simplifies a subsystem |
| Bridge | Separates abstraction from implementation |

Proxy and Decorator can have similar structures because both wrap another object and implement its interface.

Their primary intentions differ:

* Proxy focuses on controlling access.
* Decorator focuses on extending responsibilities.

# 🗁 Advantages

* Controls access to sensitive or expensive resources.
* Supports lazy initialization.
* Enables caching without modifying the real object.
* Separates access-related concerns from business logic.
* Can provide remote object representations.
* Preserves the original object's interface.
* Supports logging, monitoring, and authorization.

# 🗁 Disadvantages

* Adds an additional layer of indirection.
* Can introduce latency.
* Makes debugging more complicated.
* May introduce cache invalidation problems.
* Can become difficult to maintain when too many responsibilities are combined.
* Remote proxies must handle network failures and communication errors.

# 🗁 When to Use

Use the Proxy Pattern when:

* Access to an object must be controlled.
* Object creation is expensive.
* Resources should be loaded lazily.
* Results should be cached.
* Operations require access logging.
* A remote service should be represented through a local interface.
* Additional access behavior should remain separate from business logic.

Avoid it when direct access is simple, inexpensive, and does not require additional control.

# 🗁 Best Practices

* Keep the proxy interface compatible with the real subject.
* Delegate operations consistently.
* Keep access-control logic separate from business logic.
* Handle initialization failures correctly.
* Define cache expiration and invalidation policies.
* Consider concurrency when initializing shared resources.
* Handle network timeouts and retries in remote proxies.
* Avoid adding unnecessary layers of indirection.
* Test proxy behavior independently from the real subject.
* Ensure security decisions are based on trusted authorization context.

# 🗁 Testing Proxy Implementations

Important test cases include:

**Virtual proxy**

* Does not initialize the real object before it is needed.
* Initializes it on the first relevant operation.
* Reuses the initialized object.
* Handles initialization failures.

**Protection proxy**

* Allows authorized operations.
* Rejects unauthorized operations.
* Does not forward rejected requests.
* Preserves the real object's response for authorized requests.

**Caching proxy**

* Calls the underlying service on a cache miss.
* Returns cached results on a cache hit.
* Invalidates stale results correctly.
* Handles failed requests without caching invalid responses.

**Remote proxy**

* Serializes requests correctly.
* Handles communication failures.
* Applies appropriate timeouts.
* Propagates or translates remote errors.

# 🗁 Practical Exercise

Build a protected API service using the Proxy Pattern.

Start with this interface:

```typescript
interface ApiService {
  getData(endpoint: string): Promise<string>;
}
```

Implement:

* `RealApiService`: Performs the actual API request.
* `ApiServiceProxy`: Controls access to the real service.
* `LoggingApiProxy`: Records requests and results.
* `CachingApiProxy`: Caches successful responses.

Requirements:

1. All implementations must preserve the `ApiService` interface.
2. Unauthorized requests must be rejected.
3. Repeated requests should use cached results when appropriate.
4. Failed requests should not be cached.
5. Network errors should be handled correctly.
6. Test the behavior with mock API responses.

Experiment with different proxy compositions and observe how execution order affects the result.

# 🗁 Knowledge Check

**What is the primary purpose of the Proxy Pattern?**

To control access to another object through a substitute that preserves its interface.

**What is lazy initialization?**

Creating or loading an expensive resource only when it is first needed.

**How does a Protection Proxy work?**

It checks permissions before forwarding an operation to the real subject.

**How is Proxy different from Decorator?**

Proxy primarily controls access, while Decorator primarily adds responsibilities.

**Can a proxy communicate with an object on another machine?**

Yes. A Remote Proxy can represent a remote object and forward requests over a network.

**Does JavaScript have a built-in Proxy mechanism?**

Yes. The `Proxy` constructor intercepts operations on an object through configurable traps.

# 🗁 Key Takeaways

* Proxy is a structural design pattern.
* It provides controlled access to another object.
* The proxy implements the same interface as the real subject.
* It supports lazy initialization, authorization, caching, and remote access.
* It separates access-related behavior from core business logic.
* JavaScript provides a native `Proxy` constructor for intercepting object operations.
* Proxy and Decorator may have similar structures but different intentions.
* It is useful when object access requires additional control or management.
