# Singleton Pattern

The Singleton pattern is a creational design pattern that ensures a class has only one instance and provides a globally accessible point of access to that instance.

It is useful when an application requires one shared object to coordinate access to a resource or maintain a single instance of a particular service.

Common examples include:

* Application configuration.
* Logging services.
* Shared in-memory registries.
* Process-wide resource managers.
* Feature configuration providers.

However, Singleton should be used carefully. A globally accessible mutable object can introduce hidden dependencies, complicate testing, and make application behavior harder to reason about.

# 🗁 Learning Objectives

After completing this document, you should be able to:

* Explain the intent and structure of the Singleton pattern.
* Implement Singleton in TypeScript.
* Understand lazy and eager initialization.
* Prevent ordinary external instantiation.
* Understand module-based Singleton implementations.
* Recognize concurrency and lifecycle considerations.
* Identify situations where dependency injection is preferable.

# 🗁 What Is the Singleton Pattern?

A normal class allows callers to create multiple instances:

```typescript
class Logger {
  log(message: string): void {
    console.log(message);
  }
}

const loggerA = new Logger();
const loggerB = new Logger();

console.log(loggerA === loggerB); // false
```

Each call to `new Logger()` creates a different object.

Singleton changes the construction and access model so that callers receive the same instance.

```typescript
const first = ApplicationConfig.getInstance();
const second = ApplicationConfig.getInstance();

console.log(first === second); // true
```

The key requirement is that repeated access returns the same instance within the intended scope.

# 🗁 Core Characteristics

A typical Singleton implementation has three characteristics:

### 🖆 Single Instance

The class controls instance creation and prevents ordinary callers from creating additional instances.

### 🖆 Controlled Access

The instance is obtained through a public access method or an exported module value.

### 🖆 Shared Identity

Repeated access returns the same object reference within the relevant application runtime or module scope.

# 🗁 Structure

```mermaid
classDiagram
    class Singleton {
        -static instance: Singleton
        -constructor()
        +static getInstance() Singleton
        +operation() void
    }

    class Client

    Client --> Singleton : getInstance()
```

### 🖆 Participants

* **Singleton:** Maintains its instance and controls access to it.
* **Client:** Requests the shared instance.
* **Instance Storage:** Holds the single instance reference.

# 🗁 Problem Without Singleton

Suppose an application creates a separate configuration object in every service.

```typescript
class ApplicationConfig {
  constructor(
    public readonly environment: string,
    public readonly apiUrl: string
  ) {}
}

class UserService {
  private config = new ApplicationConfig(
    "production",
    "https://api.example.com"
  );
}

class PaymentService {
  private config = new ApplicationConfig(
    "production",
    "https://api.example.com"
  );
}
```

This duplicates configuration objects and can lead to inconsistent values when configuration changes.

A shared configuration instance may be more appropriate when the configuration is intended to be process-wide and immutable after initialization.

# 🗁 Basic Singleton Implementation in TypeScript

TypeScript supports private constructors, which prevent ordinary external construction.

```typescript
class ApplicationConfig {
  private static instance: ApplicationConfig;

  private constructor(
    public readonly environment: string,
    public readonly apiUrl: string
  ) {}

  static getInstance(): ApplicationConfig {
    if (!ApplicationConfig.instance) {
      ApplicationConfig.instance = new ApplicationConfig(
        "production",
        "https://api.example.com"
      );
    }

    return ApplicationConfig.instance;
  }
}

const configA = ApplicationConfig.getInstance();
const configB = ApplicationConfig.getInstance();

console.log(configA === configB); // true
console.log(configA.environment); // production
```

### 🖆 How It Works

* The `private constructor` prevents ordinary external calls to `new ApplicationConfig()`.
* The static `instance` property stores the shared object.
* `getInstance()` creates the object when it does not exist.
* Subsequent calls return the stored instance.

# 🗁 Lazy Initialization

Lazy initialization means creating the instance only when it is first requested.

The previous implementation uses lazy initialization.

```mermaid
flowchart TD
    A[Client Requests Instance] --> B{Instance Exists?}
    B -->|No| C[Create Instance]
    C --> D[Store Instance]
    B -->|Yes| E[Return Existing Instance]
    D --> F[Return Instance]
    E --> F
```

### 🖆 Advantages

* Avoids creating unused objects.
* Defers initialization until required.
* Can reduce startup work for expensive resources.

### 🖆 Disadvantages

* Initialization occurs during the first access.
* Initialization logic may become more complex.
* Concurrent access must be considered in environments with multiple execution threads.

# 🗁 Eager Initialization

Eager initialization creates the instance when the module or class is initialized rather than waiting for the first request.

```typescript
class ApplicationConfig {
  private static readonly instance = new ApplicationConfig();

  private constructor() {}

  static getInstance(): ApplicationConfig {
    return ApplicationConfig.instance;
  }
}

const config = ApplicationConfig.getInstance();
```

### 🖆 Advantages

* The instance is ready before the first explicit access.
* The access method is simple.
* Initialization does not need a lazy creation check.

### 🖆 Disadvantages

* The object is created even if it is never used.
* Expensive initialization can increase startup time.
* Initialization order can matter when dependencies are involved.

# 🗁 Singleton Using a Module

JavaScript and TypeScript modules provide their own module scope.

A module can create one object and export it for other modules to reuse.

This is often simpler than implementing the classic Singleton class.

### 🖆 Configuration Module

```typescript
// config.ts

export interface AppConfig {
  readonly environment: string;
  readonly apiUrl: string;
}

const config: AppConfig = Object.freeze({
  environment: "production",
  apiUrl: "https://api.example.com",
});

export default config;
```

### 🖆 Using the Configuration

```typescript
// user-service.ts

import config from "./config";

export function getUserApiUrl(): string {
  return `${config.apiUrl}/users`;
}
```

```typescript
// payment-service.ts

import config from "./config";

export function getPaymentApiUrl(): string {
  return `${config.apiUrl}/payments`;
}
```

Within a normal module-loading environment, imports that resolve to the same module instance share the exported object.

`Object.freeze()` prevents changes to the object's own properties at runtime. It is shallow, so nested objects require additional protection if deep immutability is needed.

### 🖆 Module Singleton vs Class Singleton

| Module Singleton | Class Singleton |
|---|---|
| Exports a shared object or value | Controls access through a class |
| Minimal implementation | Explicit instance management |
| Naturally fits module-based applications | Useful when the class API is important |
| Depends on module identity and loader behavior | Depends on the class's runtime scope |
| Can be easier to test through module replacement or injection | Can be difficult to replace if access is globally hard-coded |

# 🗁 Practical Example: Logger Singleton

A logging service is a common example of a shared application-level object.

```typescript
type LogLevel = "INFO" | "WARN" | "ERROR";

class Logger {
  private static instance: Logger;

  private constructor() {}

  static getInstance(): Logger {
    if (!Logger.instance) {
      Logger.instance = new Logger();
    }

    return Logger.instance;
  }

  log(level: LogLevel, message: string): void {
    const timestamp = new Date().toISOString();

    console.log(`[${timestamp}] [${level}] ${message}`);
  }

  info(message: string): void {
    this.log("INFO", message);
  }

  warn(message: string): void {
    this.log("WARN", message);
  }

  error(message: string): void {
    this.log("ERROR", message);
  }
}

const logger = Logger.getInstance();

logger.info("Application started");
logger.warn("Cache is approaching capacity");
logger.error("Database connection failed");
```

### 🖆 Using the Same Logger

```typescript
class UserService {
  private logger = Logger.getInstance();

  createUser(): void {
    this.logger.info("User created");
  }
}

class OrderService {
  private logger = Logger.getInstance();

  createOrder(): void {
    this.logger.info("Order created");
  }
}

const userService = new UserService();
const orderService = new OrderService();

userService.createUser();
orderService.createOrder();
```

Both services obtain the same logger instance.

In a larger application, injecting a logger interface is often preferable because it makes dependencies explicit and simplifies testing.

# 🗁 Singleton and Dependency Injection

Singleton and dependency injection address different concerns.

* Singleton controls how many instances are created and how they are accessed.
* Dependency injection controls how dependencies are supplied to consumers.

A dependency injection container can manage a service with singleton scope without requiring the service itself to implement a Singleton pattern.

### 🖆 Singleton With Global Access

```typescript
class CacheService {
  private static instance: CacheService;

  private constructor() {}

  static getInstance(): CacheService {
    if (!CacheService.instance) {
      CacheService.instance = new CacheService();
    }

    return CacheService.instance;
  }

  get(key: string): string | undefined {
    return undefined;
  }
}

class UserService {
  private cache = CacheService.getInstance();
}
```

The `UserService` directly depends on the concrete `CacheService` access mechanism.

### 🖆 Dependency Injection Approach

```typescript
interface Cache {
  get(key: string): string | undefined;
}

class MemoryCache implements Cache {
  private values = new Map<string, string>();

  get(key: string): string | undefined {
    return this.values.get(key);
  }

  set(key: string, value: string): void {
    this.values.set(key, value);
  }
}

class UserService {
  constructor(private cache: Cache) {}

  getCachedUser(id: string): string | undefined {
    return this.cache.get(`user:${id}`);
  }
}

const sharedCache = new MemoryCache();

const userService = new UserService(sharedCache);
```

The application composition layer controls the cache instance and supplies it to consumers.

This approach preserves shared instance behavior while keeping dependencies explicit.

# 🗁 Thread Safety and Concurrency

A Singleton implementation must be evaluated in the context of its runtime.

### 🖆 JavaScript Runtime

In a typical Node.js process, JavaScript execution on the main event loop is single-threaded. A synchronous lazy initialization method does not normally allow another JavaScript callback to interrupt it halfway through.

However, Node.js applications can use worker threads, and each worker has its own JavaScript execution environment. Module instances and static class properties are not automatically shared across workers.

### 🖆 Other Runtime Environments

In multithreaded environments, two threads could attempt to initialize a lazy Singleton simultaneously.

Without synchronization, both threads may create separate instances.

A thread-safe implementation may require:

* Synchronization primitives.
* Atomic initialization.
* Language-specific static initialization guarantees.
* A carefully designed initialization-on-demand mechanism.

### 🖆 Important Distinction

A Singleton is generally scoped to a particular runtime, class loader, or module instance. It does not automatically guarantee one instance across:

* Multiple processes.
* Multiple containers.
* Multiple server replicas.
* Multiple browser tabs.
* Separate worker environments.

If an application requires a globally unique resource across distributed processes, it needs a distributed coordination mechanism rather than an in-memory Singleton.

# 🗁 Singleton in Backend Applications

Backend applications often use shared services such as:

* Configuration providers.
* Logger instances.
* Database connection pools.
* Cache clients.
* Metrics registries.

These services may be configured with application-wide or process-wide scope.

However, a database connection pool is not the same as a single database connection. A pool manages multiple connections and controls their reuse.

Likewise, a distributed cache client may be a shared local object while the cache data itself is stored in an external system.

# 🗁 Advantages

* Provides controlled access to a shared instance.
* Prevents ordinary callers from constructing additional instances.
* Avoids repeated creation of certain shared resources.
* Provides a straightforward access point for process-scoped services.
* Can simplify coordination around shared in-memory state.

# 🗁 Disadvantages

* Introduces global access and hidden dependencies.
* Makes unit testing and isolation more difficult.
* Can create shared mutable state.
* May complicate initialization and shutdown.
* Can become a source of tight coupling.
* Does not provide distributed uniqueness.
* Can make parallel tests interfere with each other.

# 🗁 When to Use Singleton

Consider Singleton when:

* The application genuinely requires one instance within a defined runtime scope.
* The instance represents a shared resource or registry.
* Its lifecycle is clearly defined.
* Global access does not create unacceptable coupling.
* The implementation can be tested and reset or replaced when necessary.

Avoid Singleton when:

* Multiple independent instances are valid.
* Consumers need different configurations.
* The object contains request-specific or user-specific state.
* Dependencies should be explicitly supplied.
* A dependency injection container already manages the required lifecycle.
* A global mutable object would make the application difficult to test.

# 🗁 Common Mistakes

### 🖆 Treating Singleton as a Distributed Lock

An in-memory Singleton cannot coordinate independent application processes or containers.

Use a distributed lock or coordination service when the requirement spans multiple processes.

### 🖆 Storing Request-Specific State

A process-wide Singleton should not casually store data belonging to an individual HTTP request.

Concurrent requests could overwrite or expose each other's state.

Use request-scoped dependencies or explicit request context instead.

### 🖆 Making Everything a Singleton

Not every service needs one shared instance.

Unnecessary Singleton usage increases coupling and reduces flexibility.

### 🖆 Ignoring Lifecycle Management

Some shared services require initialization and cleanup.

Examples include:

* Database pools.
* Background workers.
* Network clients.
* File watchers.

Define when these resources start and stop.

### 🖆 Assuming a Private Constructor Provides Absolute Security

TypeScript's `private` constructor is a compile-time access restriction. It is not a security boundary against arbitrary JavaScript runtime manipulation or reflection.

The pattern is intended to control ordinary application-level construction.

### 🖆 Using Global Mutable State Without Tests

Shared state can cause tests to influence one another.

Prefer explicit dependency injection when test isolation and configurability are important.

# 🗁 Testing Singleton Implementations

A Singleton should be tested for identity and expected behavior.

```typescript
describe("ApplicationConfig", () => {
  it("returns the same instance", () => {
    const first = ApplicationConfig.getInstance();
    const second = ApplicationConfig.getInstance();

    expect(first).toBe(second);
  });
});
```

### 🖆 Testing Considerations

* Verify repeated access returns the same reference.
* Verify initialization happens as expected.
* Verify the instance behaves correctly.
* Ensure tests do not depend on mutable state left by earlier tests.
* Provide a deliberate reset or replacement mechanism only when the design requires one.

A public reset method should not be added automatically just to make tests easier. Dependency injection or an isolated module setup may provide a cleaner testing strategy.

# 🗁 Practical Exercise

### 🖆 Exercise: Build an Application Configuration Manager

Create a configuration manager that provides shared application settings.

### 🖆 Requirements

* Implement an `ApplicationConfig` class.
* Prevent ordinary external construction.
* Provide a static `getInstance()` method.
* Store environment and API configuration.
* Return the same instance for every access.
* Keep configuration immutable after initialization.

### 🖆 Additional Challenges

* Implement a module-based alternative.
* Compare eager and lazy initialization.
* Write unit tests for instance identity.
* Create a consumer that receives the configuration through dependency injection.
* Explain how the design behaves when the application runs in multiple Node.js worker threads.
* Identify which configuration values should be process-wide and which should be request-specific.

# 🗁 Knowledge Check

### 🖆 Questions

1. What is the primary purpose of the Singleton pattern?
2. Why is a private constructor commonly used in TypeScript Singleton implementations?
3. What does lazy initialization mean?
4. How does eager initialization differ from lazy initialization?
5. How can JavaScript modules provide Singleton-like behavior?
6. Does a Singleton automatically guarantee one instance across multiple processes?
7. What is the difference between Singleton and dependency injection?
8. Why can global mutable state make unit testing difficult?
9. Why should request-specific data generally not be stored in a process-wide Singleton?
10. When might a dependency injection container be a better choice?

### 🖆 Answers

1. To control object creation so that one shared instance is available within a defined runtime scope.
2. To prevent ordinary external code from constructing additional instances.
3. Creating the instance only when it is first requested.
4. Eager initialization creates the instance during initialization, while lazy initialization defers creation until access.
5. By creating and exporting one object from a module that consumers import.
6. No. Each process or isolated runtime may have its own instance.
7. Singleton controls instance creation and access; dependency injection controls how dependencies are supplied.
8. Tests can share state and influence one another, making test results order-dependent.
9. Multiple requests may access the same object concurrently, causing state leakage between requests.
10. When explicit dependencies, configurable lifecycles, testability, or different scopes are important.

# 🗁 Key Takeaways

* Singleton is a creational pattern that controls access to one shared instance.
* A private constructor and static access method are common TypeScript implementation techniques.
* Lazy initialization creates the instance on first access.
* Eager initialization creates the instance earlier.
* JavaScript modules can provide simpler Singleton-like behavior.
* Singleton scope is limited to the relevant runtime or module instance.
* It does not guarantee distributed uniqueness.
* Global mutable state can make applications difficult to test and maintain.
* Dependency injection often provides shared instance management with better flexibility.
* Use Singleton only when a single shared instance is a genuine requirement.
