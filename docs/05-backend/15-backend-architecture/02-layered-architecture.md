# Layered Architecture

Layered Architecture is a software architectural pattern that organizes an application into separate layers, where each layer has a specific responsibility.

Each layer provides functionality to the layer above it and may depend on services provided by lower layers.

In backend development, Layered Architecture helps separate:

* HTTP request handling.
* Application workflows.
* Business rules.
* Data persistence.
* External infrastructure.

Instead of putting all application logic into controllers or route handlers, responsibilities are distributed across well-defined layers.

This makes applications easier to understand, test, maintain, and extend.

# 🗁 Understanding Layered Architecture

A typical backend application may use four logical layers:

```text
+----------------------------------+
|       Presentation Layer         |
|                                  |
| Routes, Controllers, Middleware  |
+----------------------------------+
                 |
                 v
+----------------------------------+
|        Application Layer         |
|                                  |
| Use Cases, Application Services  |
+----------------------------------+
                 |
                 v
+----------------------------------+
|           Domain Layer           |
|                                  |
| Entities, Business Rules         |
+----------------------------------+
                 |
                 v
+----------------------------------+
|        Infrastructure Layer      |
|                                  |
| Database, Email, Storage, APIs    |
+----------------------------------+
```

Each layer has a distinct purpose.

**Presentation Layer**

Handles communication between the application and external clients.

**Application Layer**

Coordinates operations and implements application workflows.

**Domain Layer**

Contains business concepts, rules, and invariants.

**Infrastructure Layer**

Provides technical implementations such as database access and external integrations.

This four-layer model is a useful design approach, but not every layered application needs exactly four layers.

# 🗁 Presentation Layer

The Presentation Layer is responsible for interacting with clients.

In an HTTP backend, it commonly contains:

* Routes.
* Controllers.
* Request validation.
* Authentication middleware.
* Authorization middleware.
* Response formatting.
* HTTP-specific error handling.

Its responsibilities include:

* Receiving HTTP requests.
* Extracting request parameters.
* Validating request structure.
* Invoking application operations.
* Translating application results into HTTP responses.

Example:

```javascript
// user.controller.js

import {
  getUserById,
} from "../application/get-user.js";

export const getUser = async (req, res, next) => {
  try {
    const user = await getUserById(
      req.params.id
    );

    if (!user) {
      return res.status(404).json({
        message: "User not found",
      });
    }

    res.status(200).json({
      data: user,
    });
  } catch (error) {
    next(error);
  }
};
```

The controller handles HTTP concerns but does not directly implement complex business rules or database queries.

# 🗁 Application Layer

The Application Layer coordinates application operations.

It defines what the application does in response to a request.

Common components include:

* Use cases.
* Application services.
* Command handlers.
* Query handlers.
* Transaction coordination.
* Workflow orchestration.

For example, user registration might require:

* Checking whether an email already exists.
* Hashing the password.
* Creating the user.
* Sending a verification message.

The application layer coordinates these operations.

Example:

```javascript
// register-user.js

export class RegisterUser {
  constructor({
    userRepository,
    passwordHasher,
    emailService,
  }) {
    this.userRepository = userRepository;
    this.passwordHasher = passwordHasher;
    this.emailService = emailService;
  }

  async execute({ name, email, password }) {
    const existingUser =
      await this.userRepository.findByEmail(email);

    if (existingUser) {
      throw new Error("Email already registered");
    }

    const passwordHash =
      await this.passwordHasher.hash(password);

    const user = await this.userRepository.create({
      name,
      email,
      passwordHash,
    });

    await this.emailService.sendVerificationEmail(
      email
    );

    return user;
  }
}
```

The use case coordinates the workflow through injected dependencies.

It does not need to know whether the repository uses PostgreSQL, MongoDB, or another persistence system.

# 🗁 Domain Layer

The Domain Layer represents the business concepts and rules of the application.

It contains the logic that determines what is valid within the business domain.

Common components include:

* Entities.
* Value objects.
* Domain services.
* Domain events.
* Business rules.
* Invariants.

Consider an order-processing system.

A business rule might state:

* An order cannot be paid if it has been cancelled.
* An order cannot contain zero items.
* A completed order cannot return to a pending state.

These rules belong to the domain model rather than HTTP controllers.

Example:

```javascript
// order.js

export class Order {
  constructor({
    id,
    status = "pending",
    total,
  }) {
    this.id = id;
    this.status = status;
    this.total = total;
  }

  markAsPaid() {
    if (this.status !== "pending") {
      throw new Error(
        "Only pending orders can be paid"
      );
    }

    this.status = "paid";
  }

  cancel() {
    if (this.status === "completed") {
      throw new Error(
        "Completed orders cannot be cancelled"
      );
    }

    this.status = "cancelled";
  }
}
```

The domain model protects business invariants regardless of whether an operation originates from an HTTP request, background worker, or message consumer.

# 🗁 Infrastructure Layer

The Infrastructure Layer contains technical implementations required by the application.

Examples include:

* Database clients.
* Repository implementations.
* Email providers.
* Payment gateways.
* Object storage.
* Message brokers.
* External API clients.
* Cache implementations.

For example, a repository interface may be implemented using PostgreSQL.

```javascript
// postgres-user-repository.js

export class PostgresUserRepository {
  constructor(database) {
    this.database = database;
  }

  async findByEmail(email) {
    const result = await this.database.query(
      "SELECT * FROM users WHERE email = $1",
      [email]
    );

    return result.rows[0] ?? null;
  }

  async create(user) {
    const result = await this.database.query(
      `
        INSERT INTO users (name, email, password_hash)
        VALUES ($1, $2, $3)
        RETURNING *
      `,
      [
        user.name,
        user.email,
        user.passwordHash,
      ]
    );

    return result.rows[0];
  }
}
```

The infrastructure implementation handles the details of communicating with PostgreSQL.

The application workflow should depend on a suitable repository contract rather than the PostgreSQL implementation itself.

# 🗁 Dependency Direction

Dependency direction is one of the most important considerations in layered architecture.

A common traditional layered architecture follows this direction:

```text
Presentation
     |
     v
Application
     |
     v
Domain
     ^
     |
Infrastructure
```

However, this diagram can be misleading if interpreted as a simple rule that all dependencies must point downward.

In a dependency-inverted design, infrastructure implements interfaces defined by the application or domain.

For example:

```text
+--------------------------+
|     Presentation         |
+--------------------------+
             |
             v
+--------------------------+
|      Application         |
|                          |
|   UserRepository Port    |
+--------------------------+
             ^
             |
+--------------------------+
|      Infrastructure      |
|                          |
| PostgreSQL Repository    |
+--------------------------+
```

The application defines what it needs. Infrastructure provides the implementation.

This prevents high-level business policies from becoming dependent on low-level technical details.

# 🗁 Example Complete Request Flow

Consider an API endpoint:

```http
GET /api/users/123
```

A typical request flows through the layers:

```text
HTTP Request
     |
     v
Route
     |
     v
Controller
     |
     v
Application Use Case
     |
     v
User Repository Interface
     |
     v
PostgreSQL Repository
     |
     v
Database
     |
     v
Repository Result
     |
     v
Application Use Case
     |
     v
Controller
     |
     v
HTTP Response
```

Each component performs its own responsibility.

* The route identifies the endpoint.
* The controller handles HTTP input and output.
* The use case coordinates the operation.
* The repository abstracts persistence.
* The infrastructure implementation communicates with the database.

# 🗁 Practical Node.js Project Structure

A backend application using layered architecture might look like this:

```text
backend/
  src/
    presentation/
      routes/
        user.routes.js

      controllers/
        user.controller.js

      middleware/
        authenticate.js
        validate-request.js

    application/
      use-cases/
        register-user.js
        get-user.js

      interfaces/
        user-repository.js
        email-service.js

    domain/
      entities/
        user.js

      value-objects/
        email.js

      services/
        user-domain-service.js

      errors/
        domain-error.js

    infrastructure/
      database/
        postgres-client.js

      repositories/
        postgres-user-repository.js

      email/
        smtp-email-service.js

    config/
      environment.js

    app.js
    server.js

  tests/
    unit/
    integration/
    e2e/

  package.json
```

This structure makes the responsibility of each directory explicit.

The project can use different naming conventions, but the architectural boundaries should remain clear.

# 🗁 Implementing Dependency Injection

Dependency Injection (DI) means providing a component with the dependencies it needs rather than making it create those dependencies internally.

Consider a use case:

```javascript
// get-user.js

export class GetUser {
  constructor(userRepository) {
    this.userRepository = userRepository;
  }

  async execute(id) {
    return this.userRepository.findById(id);
  }
}
```

The use case does not instantiate a database repository.

Instead, the application composition layer provides the dependency.

```javascript
// container.js

import {
  GetUser,
} from "./application/get-user.js";

import {
  PostgresUserRepository,
} from "./infrastructure/postgres-user-repository.js";

import {
  database,
} from "./infrastructure/database.js";

const userRepository =
  new PostgresUserRepository(database);

export const getUser =
  new GetUser(userRepository);
```

The controller can use the configured instance:

```javascript
// user.controller.js

import {
  getUser,
} from "../container.js";

export const getUserById = async (req, res, next) => {
  try {
    const user = await getUser.execute(
      req.params.id
    );

    if (!user) {
      return res.status(404).json({
        message: "User not found",
      });
    }

    res.json({
      data: user,
    });
  } catch (error) {
    next(error);
  }
};
```

This approach allows the application to replace the repository implementation without modifying the use case.

# 🗁 Repository Pattern

The Repository Pattern provides an abstraction over data persistence.

It allows application logic to work with domain-oriented operations instead of directly interacting with database queries.

Example repository contract:

```javascript
export class UserRepository {
  async findById(id) {
    throw new Error("Not implemented");
  }

  async findByEmail(email) {
    throw new Error("Not implemented");
  }

  async create(user) {
    throw new Error("Not implemented");
  }
}
```

An implementation can use PostgreSQL:

```javascript
export class PostgresUserRepository
  extends UserRepository {

  constructor(database) {
    super();
    this.database = database;
  }

  async findById(id) {
    const result = await this.database.query(
      "SELECT * FROM users WHERE id = $1",
      [id]
    );

    return result.rows[0] ?? null;
  }
}
```

JavaScript does not enforce interfaces at runtime. TypeScript interfaces or abstract classes can provide stronger compile-time contracts.

The repository pattern is useful when it provides meaningful separation. Avoid creating unnecessary repository abstractions around every simple database operation.

# 🗁 Layered Architecture with TypeScript

TypeScript can express layer contracts using interfaces.

Example:

```typescript
// user-repository.ts

export interface UserRepository {
  findById(id: string): Promise<User | null>;

  findByEmail(email: string): Promise<User | null>;

  create(user: NewUser): Promise<User>;
}
```

The application use case depends on the interface:

```typescript
// get-user.ts

import type {
  UserRepository,
} from "./user-repository";

export class GetUser {
  constructor(
    private readonly userRepository: UserRepository
  ) {}

  execute(id: string) {
    return this.userRepository.findById(id);
  }
}
```

The infrastructure layer provides a compatible implementation:

```typescript
// postgres-user-repository.ts

import type {
  UserRepository,
} from "../../application/user-repository";

export class PostgresUserRepository
  implements UserRepository {

  async findById(id: string) {
    // Database implementation.
    return null;
  }

  async findByEmail(email: string) {
    // Database implementation.
    return null;
  }

  async create(user: NewUser) {
    // Database implementation.
    throw new Error("Not implemented");
  }
}
```

The TypeScript compiler checks that the implementation satisfies the declared interface.

# 🗁 Testing Layered Applications

Layer separation improves testability because components can be tested independently.

**Unit Testing**

Test domain logic without requiring a database or HTTP server.

```javascript
import {
  Order,
} from "./order.js";

test("pending order can be paid", () => {
  const order = new Order({
    id: "order-1",
    total: 100,
  });

  order.markAsPaid();

  expect(order.status).toBe("paid");
});
```

**Application Layer Testing**

Use a fake repository to test a use case.

```javascript
const fakeRepository = {
  async findById(id) {
    return {
      id,
      name: "John",
    };
  },
};

const getUser = new GetUser(fakeRepository);

const user = await getUser.execute("user-1");

console.log(user);
```

**Infrastructure Integration Testing**

Test repository implementations against a real or appropriately isolated database.

**End-to-End Testing**

Test complete HTTP workflows, including middleware, controllers, application operations, and persistence.

# 🗁 Advantages of Layered Architecture

* Clear separation of responsibilities.
* Improved code organization.
* Easier unit testing.
* Better maintainability.
* Reusable application services.
* Easier infrastructure replacement when dependencies are properly inverted.
* More understandable request flows.
* Suitable for many business applications.
* Supports incremental application growth.

# 🗁 Disadvantages of Layered Architecture

* Additional abstraction and boilerplate.
* More files and components to maintain.
* Simple operations can become unnecessarily complicated.
* Poorly designed layers can introduce excessive indirection.
* Strict layer boundaries may create unnecessary mapping code.
* Incorrect dependency direction can couple business logic to infrastructure.
* Large applications may still suffer from weak business-module boundaries.

Layered architecture should simplify the system rather than create layers for their own sake.

# 🗁 Layered Architecture vs Three-Tier Architecture

These terms are related but describe different architectural concerns.

**Layered Architecture**

Organizes software responsibilities and logical dependencies.

**Three-Tier Architecture**

Separates an application into three deployment or runtime tiers, commonly:

* Presentation tier.
* Application tier.
* Data tier.

Comparison:

| Aspect | Layered Architecture | Three-Tier Architecture |
| --- | --- | --- |
| Main focus | Logical code organization | Runtime or deployment separation |
| Structure | Presentation, application, domain, infrastructure, etc. | Presentation, application, data |
| Deployment | Layers may run in one process | Tiers may run on separate systems |
| Main benefit | Separation of responsibilities | Separation of runtime responsibilities |
| Example | Controllers, use cases, domain models, repositories | Browser, application server, database server |

A backend can use layered architecture internally while participating in a three-tier deployed system.

# 🗁 Common Layered Architecture Mistakes

| Mistake | Consequence | Better approach |
| --- | --- | --- |
| Business logic inside controllers | Difficult testing and reuse | Move workflows into application services |
| Database queries inside controllers | Tight coupling to persistence | Use repositories or suitable persistence abstractions |
| Domain layer depending on HTTP frameworks | Business rules become framework-dependent | Keep HTTP concerns in presentation |
| Application services containing all business rules | Anemic domain model in complex domains | Put important invariants in domain models |
| Infrastructure creating business decisions | Business rules become technology-dependent | Keep business policies in domain/application layers |
| Excessive layers | Unnecessary complexity | Use only meaningful boundaries |
| Circular dependencies | Fragile architecture | Define explicit dependency direction |
| Exposing database entities directly through APIs | Persistence and API contracts become coupled | Use response DTOs where appropriate |
| Sharing mutable objects between layers | Unexpected side effects | Define clear data ownership and contracts |
| Testing only through HTTP endpoints | Slow feedback and difficult fault isolation | Test layers at appropriate levels |

# 🗁 Best Practices

* Give every layer a clear responsibility.
* Keep HTTP-specific concerns in the presentation layer.
* Put application workflows in the application layer.
* Keep important business invariants in the domain layer.
* Isolate database and external service implementations.
* Apply dependency inversion where it provides meaningful independence.
* Use dependency injection to manage component dependencies.
* Keep data contracts explicit.
* Avoid unnecessary mapping and abstraction.
* Test business rules independently.
* Test infrastructure integrations separately.
* Document important architectural boundaries.
* Do not confuse logical layers with deployment tiers.

# 🗁 Practical Exercises

* Build a basic Express API using layered architecture.
* Separate routes and controllers.
* Create application use cases for user registration and retrieval.
* Create a domain entity with business rules.
* Implement a repository using PostgreSQL.
* Replace the PostgreSQL repository with an in-memory implementation for testing.
* Introduce dependency injection.
* Write unit tests for domain behavior.
* Write application service tests using fake dependencies.
* Add integration tests for database repositories.
* Add end-to-end tests for HTTP endpoints.
* Refactor a monolithic controller into separate layers.
* Draw the dependency direction of your application.
* Identify unnecessary layers and simplify them.

# 🗁 Key Takeaways

* Layered Architecture organizes backend applications into responsibility-based layers.
* The presentation layer handles external communication.
* The application layer coordinates use cases and workflows.
* The domain layer contains business rules and invariants.
* The infrastructure layer implements technical integrations.
* Dependency direction should protect high-level business policies from infrastructure details.
* Dependency injection makes components easier to replace and test.
* Repository abstractions can isolate persistence concerns.
* Layered architecture improves maintainability when boundaries are meaningful.
* Excessive layers and unnecessary abstractions can make applications harder to maintain.

# 🗁 Further Reading

* Martin Fowler — Patterns of Enterprise Application Architecture: <https://martinfowler.com/eaaCatalog/>
* Microsoft — Common Web Application Architectures: <https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/common-web-application-architectures>
* Martin Fowler — Presentation Domain Data Layering: <https://martinfowler.com/bliki/PresentationDomainDataLayering.html>
* Robert C. Martin — Clean Architecture
* Martin Fowler — Dependency Injection: <https://martinfowler.com/articles/injection.html>
* Microsoft — Dependency Injection: <https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection>
