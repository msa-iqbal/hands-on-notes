# Builder Pattern

The Builder pattern is a creational design pattern that separates the construction of a complex object from its final representation.

It allows an object to be constructed step by step, making complex initialization easier to understand, configure, validate, and maintain.

Builder is particularly useful when an object has many optional properties, multiple construction steps, or different representations based on the same construction process.

### 🖆 Learning Objectives

By the end of this document, you should be able to:

* Understand the purpose of the Builder pattern.
* Identify problems caused by complex constructors.
* Implement a basic Builder in TypeScript.
* Understand Fluent Builder interfaces.
* Implement validation and required construction steps.
* Understand Director and Builder collaboration.
* Compare Builder with Factory and Abstract Factory.
* Apply Builder to practical application scenarios.

# 🗁 Understanding the Builder Pattern

### 🖆 What Is the Builder Pattern?

Builder separates the construction process of a complex object from the object itself.

Instead of passing many arguments into a constructor, the client configures the object through a sequence of meaningful operations.

For example, consider creating a server configuration:

* Hostname.
* Port.
* Username.
* Password.
* Database name.
* SSL configuration.
* Connection timeout.
* Connection pool settings.

A constructor with many parameters is difficult to read and easy to misuse.

Builder provides a clearer construction interface.

### 🖆 Problem: Complex Constructors

Consider this example:

```typescript
class DatabaseConfig {
  constructor(
    public host: string,
    public port: number,
    public username: string,
    public password: string,
    public database: string,
    public ssl: boolean,
    public timeout: number,
    public poolSize: number
  ) {}
}

const config = new DatabaseConfig(
  "localhost",
  5432,
  "admin",
  "secret",
  "application",
  true,
  30000,
  10
);
```

Problems include:

* The meaning of each argument may not be obvious.
* Optional parameters complicate the constructor.
* Argument order must be remembered.
* Adding parameters changes the constructor interface.
* Validation becomes difficult to organize.
* Different configurations require many constructor variations.

### 🖆 Builder Solution

Builder introduces a dedicated object responsible for assembling the final configuration.

```mermaid
flowchart TD
    A[Client] --> B[Database Config Builder]
    B --> C[Set Host]
    C --> D[Set Port]
    D --> E[Set Credentials]
    E --> F[Set SSL]
    F --> G[Build]
    G --> H[Database Configuration]
```

The client describes what it wants, while the builder manages how the final object is constructed.

# 🗁 Builder Pattern Participants

| Participant | Responsibility |
|---|---|
| Product | The complex object being constructed |
| Builder | Defines construction operations |
| Concrete Builder | Implements construction steps |
| Director | Optionally controls construction order |
| Client | Configures and requests the final product |

### 🖆 Product

The object that the builder constructs.

```typescript
class Computer {
  constructor(
    public readonly cpu: string,
    public readonly ram: number,
    public readonly storage: number,
    public readonly graphicsCard: string
  ) {}
}
```

### 🖆 Builder

Defines the operations required to configure the product.

```typescript
interface ComputerBuilder {
  setCPU(cpu: string): this;
  setRAM(ram: number): this;
  setStorage(storage: number): this;
  setGraphicsCard(card: string): this;
  build(): Computer;
}
```

### 🖆 Concrete Builder

Implements the construction process.

```typescript
class GamingComputerBuilder
  implements ComputerBuilder {

  private cpu = "Default CPU";
  private ram = 16;
  private storage = 512;
  private graphicsCard = "Integrated Graphics";

  setCPU(cpu: string): this {
    this.cpu = cpu;
    return this;
  }

  setRAM(ram: number): this {
    this.ram = ram;
    return this;
  }

  setStorage(storage: number): this {
    this.storage = storage;
    return this;
  }

  setGraphicsCard(card: string): this {
    this.graphicsCard = card;
    return this;
  }

  build(): Computer {
    return new Computer(
      this.cpu,
      this.ram,
      this.storage,
      this.graphicsCard
    );
  }
}
```

### 🖆 Client

Uses the builder to construct the product.

```typescript
const computer = new GamingComputerBuilder()
  .setCPU("AMD Ryzen 9")
  .setRAM(64)
  .setStorage(2000)
  .setGraphicsCard("NVIDIA RTX")
  .build();

console.log(computer);
```

# 🗁 Fluent Builder Pattern

### 🖆 Definition

A Fluent Builder provides a chainable interface for configuring an object.

Each configuration method returns the builder itself, allowing multiple operations to be chained together.

This approach improves readability and makes construction code expressive.

### 🖆 Structure

```mermaid
classDiagram
    class Client
    class Builder {
        -cpu
        -ram
        -storage
        +setCPU(cpu) Builder
        +setRAM(ram) Builder
        +setStorage(storage) Builder
        +build() Computer
    }
    class Computer {
        +cpu
        +ram
        +storage
    }

    Client --> Builder
    Builder --> Computer
```

### 🖆 TypeScript Implementation

```typescript
interface UserOptions {
  name: string;
  email: string;
  age?: number;
  address?: string;
  phone?: string;
}

class User {
  constructor(
    public readonly name: string,
    public readonly email: string,
    public readonly age?: number,
    public readonly address?: string,
    public readonly phone?: string
  ) {}
}

class UserBuilder {
  private name?: string;
  private email?: string;
  private age?: number;
  private address?: string;
  private phone?: string;

  setName(name: string): this {
    this.name = name;
    return this;
  }

  setEmail(email: string): this {
    this.email = email;
    return this;
  }

  setAge(age: number): this {
    this.age = age;
    return this;
  }

  setAddress(address: string): this {
    this.address = address;
    return this;
  }

  setPhone(phone: string): this {
    this.phone = phone;
    return this;
  }

  build(): User {
    if (!this.name || !this.email) {
      throw new Error(
        "Name and email are required"
      );
    }

    return new User(
      this.name,
      this.email,
      this.age,
      this.address,
      this.phone
    );
  }
}

const user = new UserBuilder()
  .setName("Alice")
  .setEmail("alice@example.com")
  .setAge(28)
  .setAddress("Dhaka")
  .build();

console.log(user);
```

### 🖆 Benefits of Fluent Interfaces

* Improves readability.
* Makes configuration operations explicit.
* Reduces dependence on constructor argument order.
* Supports optional configuration.
* Makes complex construction easier to understand.

# 🗁 Builder with Validation

### 🖆 Why Validation Matters

A builder should not create an invalid object.

Construction is a natural place to validate relationships between configuration properties.

For example, a database connection configuration may require:

* A non-empty hostname.
* A valid port number.
* A positive connection timeout.
* A valid connection pool size.
* Credentials when authentication is enabled.

### 🖆 TypeScript Implementation

```typescript
interface DatabaseOptions {
  host: string;
  port: number;
  username: string;
  password: string;
  database: string;
  timeout: number;
  poolSize: number;
}

class DatabaseConnectionConfig {
  private constructor(
    public readonly options: DatabaseOptions
  ) {}

  static create(
    options: DatabaseOptions
  ): DatabaseConnectionConfig {
    return new DatabaseConnectionConfig(options);
  }
}

class DatabaseConfigBuilder {
  private host = "localhost";
  private port = 5432;
  private username = "";
  private password = "";
  private database = "";
  private timeout = 30000;
  private poolSize = 10;

  setHost(host: string): this {
    this.host = host;
    return this;
  }

  setPort(port: number): this {
    this.port = port;
    return this;
  }

  setCredentials(
    username: string,
    password: string
  ): this {
    this.username = username;
    this.password = password;
    return this;
  }

  setDatabase(database: string): this {
    this.database = database;
    return this;
  }

  setTimeout(timeout: number): this {
    this.timeout = timeout;
    return this;
  }

  setPoolSize(poolSize: number): this {
    this.poolSize = poolSize;
    return this;
  }

  build(): DatabaseConnectionConfig {
    if (!this.host.trim()) {
      throw new Error("Host is required");
    }

    if (
      !Number.isInteger(this.port) ||
      this.port < 1 ||
      this.port > 65535
    ) {
      throw new Error("Invalid port");
    }

    if (!this.username || !this.password) {
      throw new Error("Credentials are required");
    }

    if (!this.database.trim()) {
      throw new Error("Database is required");
    }

    if (this.timeout <= 0) {
      throw new Error("Timeout must be positive");
    }

    if (
      !Number.isInteger(this.poolSize) ||
      this.poolSize < 1
    ) {
      throw new Error("Invalid pool size");
    }

    return DatabaseConnectionConfig.create({
      host: this.host,
      port: this.port,
      username: this.username,
      password: this.password,
      database: this.database,
      timeout: this.timeout,
      poolSize: this.poolSize
    });
  }
}
```

### 🖆 Creating a Valid Configuration

```typescript
const databaseConfig = new DatabaseConfigBuilder()
  .setHost("db.example.com")
  .setPort(5432)
  .setCredentials("application", "password")
  .setDatabase("production")
  .setTimeout(60000)
  .setPoolSize(20)
  .build();

console.log(databaseConfig.options);
```

The `build()` method guarantees that the returned configuration satisfies the validation rules implemented by the builder.

# 🗁 Builder with Director

### 🖆 Definition

The Director is an optional component that controls the sequence of construction steps.

It defines reusable construction procedures while delegating individual operations to a builder.

A Director is particularly useful when multiple standard configurations need to be created using the same construction process.

### 🖆 Structure

```mermaid
flowchart TD
    A[Client] --> B[Director]
    B --> C[Builder Interface]
    C --> D[Concrete Builder]
    D --> E[Product]
```

### 🖆 Participants

| Participant | Responsibility |
|---|---|
| Director | Defines reusable construction sequences |
| Builder | Defines construction operations |
| Concrete Builder | Implements construction operations |
| Product | Represents the constructed object |
| Client | Selects the builder and requests construction |

### 🖆 TypeScript Implementation

```typescript
class ComputerProduct {
  constructor(
    public readonly cpu: string,
    public readonly ram: number,
    public readonly storage: number,
    public readonly gpu: string
  ) {}
}

interface ComputerProductBuilder {
  setCPU(cpu: string): this;
  setRAM(ram: number): this;
  setStorage(storage: number): this;
  setGPU(gpu: string): this;
  build(): ComputerProduct;
}

class DesktopBuilder
  implements ComputerProductBuilder {

  private cpu = "";
  private ram = 0;
  private storage = 0;
  private gpu = "";

  setCPU(cpu: string): this {
    this.cpu = cpu;
    return this;
  }

  setRAM(ram: number): this {
    this.ram = ram;
    return this;
  }

  setStorage(storage: number): this {
    this.storage = storage;
    return this;
  }

  setGPU(gpu: string): this {
    this.gpu = gpu;
    return this;
  }

  build(): ComputerProduct {
    if (!this.cpu || !this.gpu) {
      throw new Error(
        "CPU and GPU are required"
      );
    }

    if (this.ram <= 0 || this.storage <= 0) {
      throw new Error(
        "Invalid hardware configuration"
      );
    }

    return new ComputerProduct(
      this.cpu,
      this.ram,
      this.storage,
      this.gpu
    );
  }
}

class ComputerDirector {
  constructor(
    private readonly builder: ComputerProductBuilder
  ) {}

  buildOfficeComputer(): ComputerProduct {
    return this.builder
      .setCPU("Intel Core i5")
      .setRAM(16)
      .setStorage(512)
      .setGPU("Integrated Graphics")
      .build();
  }

  buildGamingComputer(): ComputerProduct {
    return this.builder
      .setCPU("AMD Ryzen 9")
      .setRAM(64)
      .setStorage(2000)
      .setGPU("Dedicated Graphics")
      .build();
  }
}

const director = new ComputerDirector(
  new DesktopBuilder()
);

const officeComputer =
  director.buildOfficeComputer();

const gamingComputer =
  director.buildGamingComputer();
```

### 🖆 Director Execution Flow

```mermaid
sequenceDiagram
    participant C as Client
    participant D as Director
    participant B as Builder
    participant P as Product

    C->>D: buildGamingComputer()
    D->>B: setCPU()
    D->>B: setRAM()
    D->>B: setStorage()
    D->>B: setGPU()
    D->>B: build()
    B->>P: Construct product
    P-->>B: Product
    B-->>D: Product
    D-->>C: Product
```

### 🖆 When to Use a Director

Use a Director when:

* Multiple predefined configurations exist.
* Construction steps must follow a consistent sequence.
* Construction workflows should be reusable.
* The client should select a configuration rather than configure every individual property.

A Director is unnecessary when clients need complete control over construction or when the construction sequence is simple.

# 🗁 Type-Safe Builder

### 🖆 Definition

A Type-Safe Builder uses the type system to enforce construction requirements before an object can be built.

Instead of discovering missing required fields only at runtime, the API makes incomplete construction difficult or impossible to express.

TypeScript can implement this using staged interfaces.

### 🖆 Problem

A conventional builder may allow:

```typescript
const user = new UserBuilder().build();
```

If required values are missing, the application only discovers the problem at runtime.

### 🖆 Solution

Use separate interfaces representing construction stages.

```typescript
interface NameStage {
  setName(name: string): EmailStage;
}

interface EmailStage {
  setEmail(email: string): OptionalStage;
}

interface OptionalStage {
  setAge(age: number): OptionalStage;
  build(): BuiltUser;
}

interface BuiltUser {
  readonly name: string;
  readonly email: string;
  readonly age?: number;
}

class TypeSafeUserBuilder
  implements NameStage, EmailStage, OptionalStage {

  private name = "";
  private email = "";
  private age?: number;

  setName(name: string): EmailStage {
    this.name = name;
    return this;
  }

  setEmail(email: string): OptionalStage {
    this.email = email;
    return this;
  }

  setAge(age: number): OptionalStage {
    this.age = age;
    return this;
  }

  build(): BuiltUser {
    return {
      name: this.name,
      email: this.email,
      age: this.age
    };
  }
}

const builtUser = new TypeSafeUserBuilder()
  .setName("Alice")
  .setEmail("alice@example.com")
  .setAge(28)
  .build();
```

### 🖆 Construction Stages

```mermaid
flowchart LR
    A[Name Stage] --> B[Email Stage]
    B --> C[Optional Configuration]
    C --> D[Build]
    D --> E[Valid User]
```

The builder's public API exposes only the operations valid for each stage.

### 🖆 Advantages

* Required construction steps are enforced by TypeScript.
* Invalid construction sequences become compile-time errors.
* The API communicates construction requirements.
* Runtime validation can be reduced for requirements already guaranteed by the type system.

### 🖆 Disadvantages

* Introduces more interfaces and types.
* Can make builder implementations harder to understand.
* Changes to construction requirements may require changes across multiple stages.
* Runtime validation is still necessary for untrusted external data.

# 🗁 Immutable Object Construction

### 🖆 Definition

Builder is often used to construct immutable objects.

The builder remains mutable during configuration, but the final product exposes read-only properties.

This separates the temporary construction process from the lifetime of the final object.

### 🖆 TypeScript Implementation

```typescript
interface ServerOptions {
  readonly host: string;
  readonly port: number;
  readonly environment: string;
}

class ServerConfig {
  private constructor(
    public readonly host: string,
    public readonly port: number,
    public readonly environment: string
  ) {}

  static builder(): ServerConfigBuilder {
    return new ServerConfigBuilder();
  }

  static create(
    options: ServerOptions
  ): ServerConfig {
    return new ServerConfig(
      options.host,
      options.port,
      options.environment
    );
  }
}

class ServerConfigBuilder {
  private host = "localhost";
  private port = 3000;
  private environment = "development";

  setHost(host: string): this {
    this.host = host;
    return this;
  }

  setPort(port: number): this {
    this.port = port;
    return this;
  }

  setEnvironment(environment: string): this {
    this.environment = environment;
    return this;
  }

  build(): ServerConfig {
    if (!this.host.trim()) {
      throw new Error("Host is required");
    }

    if (
      !Number.isInteger(this.port) ||
      this.port < 1 ||
      this.port > 65535
    ) {
      throw new Error("Invalid port");
    }

    return ServerConfig.create({
      host: this.host,
      port: this.port,
      environment: this.environment
    });
  }
}

const server = ServerConfig.builder()
  .setHost("api.example.com")
  .setPort(8080)
  .setEnvironment("production")
  .build();
```

### 🖆 Why Immutability Helps

* Prevents accidental modification after construction.
* Makes configuration easier to reason about.
* Reduces unexpected shared-state changes.
* Improves suitability for concurrent application code.
* Supports predictable testing.

TypeScript's `readonly` provides compile-time restrictions. It does not automatically deep-freeze nested objects at runtime.

# 🗁 Builder Versus Factory

### 🖆 Main Difference

Factory focuses on selecting and creating an object.

Builder focuses on constructing an object through a sequence of configuration steps.

| Builder | Factory |
|---|---|
| Constructs complex objects step by step | Creates objects through a creation interface |
| Useful for many optional properties | Useful for varying concrete implementations |
| Emphasizes construction configuration | Emphasizes product selection and creation |
| May use a Director | May use a creator hierarchy or factory function |
| Often produces one configured object | May produce different product implementations |

### 🖆 Example

A database factory may choose between PostgreSQL and MySQL connection implementations.

A database configuration builder may configure the host, port, credentials, timeout, and pool size.

These patterns can work together:

```mermaid
flowchart TD
    A[Application] --> B[Database Factory]
    B --> C[Select Database Implementation]
    C --> D[Database Configuration Builder]
    D --> E[Configured Database Object]
```

# 🗁 Builder Versus Abstract Factory

| Builder | Abstract Factory |
|---|---|
| Constructs a complex object | Creates related families of objects |
| Emphasizes construction steps | Emphasizes product-family consistency |
| Often produces one final product | Usually produces several related product types |
| May expose a fluent configuration API | Exposes methods for creating product families |

Example:

* Builder: Configure a complete HTTP server.
* Abstract Factory: Create a consistent family of light-theme UI components.

# 🗁 Builder Versus Prototype

| Builder | Prototype |
|---|---|
| Creates objects through construction steps | Creates objects by cloning existing instances |
| Useful for complex initialization | Useful when existing objects serve as templates |
| Focuses on configuration | Focuses on copying |
| Can construct a new object from scratch | Usually starts from an existing object |

# 🗁 Real-World Builder Applications

### 🖆 HTTP Request Construction

Builders can configure HTTP requests:

* URL.
* HTTP method.
* Headers.
* Query parameters.
* Request body.
* Timeout.

### 🖆 Database Configuration

Builders can configure:

* Host.
* Port.
* Credentials.
* Database name.
* SSL settings.
* Connection pool settings.

### 🖆 Query Construction

A query builder can construct SQL statements through a fluent API.

```typescript
const query = new QueryBuilder()
  .select("id", "name")
  .from("users")
  .where("active", true)
  .orderBy("name")
  .build();
```

The example illustrates the interface, not a complete SQL implementation. A production query builder should use parameterized values to prevent SQL injection.

### 🖆 UI Component Configuration

A component builder may configure:

* Dimensions.
* Colors.
* Typography.
* Accessibility options.
* Layout behavior.

### 🖆 Infrastructure Configuration

Builders can assemble:

* Container configurations.
* Deployment specifications.
* Cloud resource definitions.
* Network configurations.
* Application startup settings.

# 🗁 Builder Pattern Best Practices

### 🖆 Keep the Product Valid

The final `build()` operation should enforce all construction invariants.

Do not allow invalid objects to escape into the application.

### 🖆 Separate Builder and Product

The builder is a temporary construction mechanism.

The final product should not depend on the builder unless there is a deliberate architectural reason.

### 🖆 Prefer Meaningful Method Names

Prefer:

```typescript
builder
  .setHost("localhost")
  .setPort(5432)
  .enableSSL()
  .build();
```

Over:

```typescript
builder
  .configure("localhost")
  .configure(5432)
  .configure(true)
  .build();
```

### 🖆 Avoid Excessive Builder Methods

A builder with dozens of methods may indicate that the product has too many responsibilities or that its configuration should be divided into smaller objects.

### 🖆 Handle Mutable Collections Carefully

If the product receives arrays, maps, or nested objects, consider copying them during construction.

Otherwise, the caller may modify the product indirectly through shared references.

### 🖆 Decide Whether Builders Are Reusable

A builder may be designed for one-time use or repeated construction.

For reusable builders, reset or copy internal state deliberately.

For one-time builders, document that a builder should not be reused after `build()`.

### 🖆 Avoid Sensitive Configuration Leakage

Do not include passwords, tokens, or secrets in string representations, logs, or debugging output.

### 🖆 Do Not Introduce Builder Without Need

For a simple object with two or three stable fields, a normal constructor or object literal may be clearer.

# 🗁 Practical Exercises

### 🖆 Exercise: User Builder

Create a user builder.

Requirements:

* Name and email are required.
* Age, phone, and address are optional.
* Validate email format.
* Reject invalid age values.
* Return an immutable user object.

### 🖆 Exercise: Database Configuration Builder

Create a database configuration builder.

Requirements:

* Host and port.
* Username and password.
* Database name.
* SSL configuration.
* Connection timeout.
* Connection pool size.
* Validate all required values.

### 🖆 Exercise: HTTP Request Builder

Create an HTTP request builder.

Requirements:

* Configure URL and HTTP method.
* Add headers.
* Add query parameters.
* Configure timeout.
* Support JSON request bodies.
* Build a final immutable request configuration.

### 🖆 Exercise: Query Builder

Create a simple SQL query builder.

Requirements:

* Support SELECT.
* Support FROM.
* Support WHERE.
* Support ORDER BY.
* Support LIMIT.
* Use parameterized values.
* Prevent invalid query construction.

### 🖆 Exercise: Computer Builder with Director

Create a computer builder.

Requirements:

* CPU.
* RAM.
* Storage.
* Graphics card.
* Motherboard.
* Power supply.

Create Director methods for:

* Office computer.
* Gaming computer.
* Development workstation.

### 🖆 Exercise: Type-Safe Builder

Create a staged builder for a user account.

Requirements:

* Username must be provided first.
* Email must be provided second.
* Password must be provided before building.
* Optional profile information can be configured afterward.
* Invalid construction sequences should fail at compile time.

# 🗁 Knowledge Check

### 🖆 Questions

**What is the primary purpose of the Builder pattern?**

A. Notify multiple objects.

B. Construct complex objects step by step.

C. Clone existing objects.

D. Select interchangeable algorithms.

**Which component represents the object being constructed?**

A. Product.

B. Observer.

C. Mediator.

D. Iterator.

**What does a Fluent Builder return from configuration methods?**

A. A database connection.

B. The builder itself.

C. A new factory.

D. A Director.

**What is the responsibility of a Director?**

A. Validate every application request.

B. Define reusable construction sequences.

C. Store object snapshots.

D. Execute commands.

**Why is validation commonly performed in `build()`?**

A. To ensure the final object satisfies its construction requirements.

B. To notify observers.

C. To select a database driver.

D. To execute background jobs.

**Which technique can enforce required construction steps through TypeScript's type system?**

A. Observer interfaces.

B. Staged or type-safe builders.

C. Memento objects.

D. Iterator interfaces.

**What is the main difference between Builder and Factory?**

A. Builder focuses on step-by-step construction; Factory focuses on object creation and selection.

B. Both patterns are identical.

C. Factory always creates immutable objects.

D. Builder only works with primitive values.

**When should Builder be avoided?**

A. When construction is complex.

B. When many optional configuration values exist.

C. When simple construction is already clear and maintainable.

D. When construction requires validation.

### 🖆 Answers

| Question | Correct Answer |
|---|---|
| Builder purpose | B. Construct complex objects step by step |
| Constructed object | A. Product |
| Fluent Builder return value | B. The builder itself |
| Director responsibility | B. Define reusable construction sequences |
| Build-time validation | A. Ensure construction requirements are satisfied |
| Compile-time construction enforcement | B. Staged or type-safe builders |
| Builder versus Factory | A. They address different construction concerns |
| When to avoid Builder | C. When simple construction is already clear |

# 🗁 Key Takeaways

* Builder separates complex object construction from the final object representation.
* It makes configuration readable and explicit.
* Fluent interfaces support chainable construction operations.
* Validation in `build()` helps ensure that constructed objects satisfy their invariants.
* A Director can define reusable construction sequences.
* Type-safe builders can enforce required construction stages at compile time.
* Builders are commonly used to create immutable configuration objects.
* Builder and Factory solve different object-creation problems and can be combined.
* Nested mutable data requires careful copying and ownership decisions.
* Builders should not be introduced when ordinary constructors or object literals are sufficient.

### 🖆 Final Engineering Principle

A good Builder makes complex construction easy to understand without making simple construction unnecessarily complicated.

The final object should be valid, predictable, and independent of the temporary process used to create it.
