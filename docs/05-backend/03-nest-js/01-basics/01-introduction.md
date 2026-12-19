# Introduction to NestJS

NestJS is a progressive Node.js framework for building efficient, scalable, and maintainable server-side applications.

It provides a structured development environment using TypeScript, decorators, modules, controllers, providers, and dependency injection.

NestJS is designed to help developers build backend applications with clear architectural boundaries and reusable components.

It supports several application types, including:

* REST APIs.
* GraphQL APIs.
* WebSocket applications.
* Microservices.
* Real-time applications.
* Enterprise backend systems.

# 🗁 What Is NestJS?

NestJS is an open-source backend framework built on top of Node.js.

It uses Express by default as its HTTP platform, while also supporting Fastify through an alternative adapter.

NestJS provides an abstraction layer that helps developers organize application code into well-defined components.

A basic NestJS application commonly consists of:

```text
NestJS Application
       |
       v
    Modules
       |
       v
   Controllers
       |
       v
    Providers
       |
       v
   Business Logic
       |
       v
    Database
```

Each component has a specific responsibility.

* Modules organize related application components.
* Controllers handle incoming requests.
* Providers contain reusable functionality.
* Services implement application business logic.
* Dependency injection manages relationships between components.

# 🗁 Why Was NestJS Created?

Node.js provides a powerful runtime, but it does not prescribe a specific architecture for backend applications.

Express.js offers routing and middleware, but developers are responsible for deciding how to organize larger applications.

As applications grow, several challenges can appear:

* Inconsistent project structures.
* Controllers containing too much business logic.
* Repeated code across features.
* Difficult dependency management.
* Tightly coupled components.
* Complex testing.
* Inconsistent error handling.
* Difficult collaboration across development teams.

NestJS addresses these challenges by providing an opinionated architecture and a collection of reusable development tools.

Its design is influenced by established architectural patterns and frameworks such as Angular.

# 🗁 Main Features of NestJS

**TypeScript-first development**

NestJS is built with TypeScript support as a core part of its development experience.

Developers benefit from:

* Static type checking.
* Interfaces and type aliases.
* Classes and decorators.
* Generics.
* Better IDE support.
* Improved code maintainability.

**Modular architecture**

Applications are divided into feature modules.

Each module can contain its own controllers, providers, and related components.

**Dependency injection**

NestJS includes a dependency injection container that manages provider creation and dependencies.

This reduces unnecessary coupling and makes components easier to test.

**Decorator-based programming**

Decorators attach metadata to classes, methods, and parameters.

NestJS uses this metadata to configure controllers, routes, providers, guards, pipes, and other components.

**Platform flexibility**

NestJS supports Express and Fastify through platform adapters.

**Built-in application patterns**

It provides abstractions for:

* Middleware.
* Pipes.
* Guards.
* Interceptors.
* Exception filters.
* Lifecycle hooks.

**Testing support**

NestJS provides testing utilities that make it easier to create isolated unit tests and application-level tests.

**Multiple communication technologies**

NestJS supports REST, GraphQL, WebSockets, and microservice communication patterns.

# 🗁 NestJS vs Node.js vs Express.js

These technologies serve different purposes.

| Technology | Description |
| --- | --- |
| Node.js | JavaScript runtime |
| Express.js | Minimal Node.js HTTP framework |
| NestJS | Structured Node.js application framework |

**Node.js**

Node.js executes JavaScript outside the browser and provides APIs for server-side development.

It supplies the runtime foundation.

**Express.js**

Express provides HTTP routing and middleware functionality.

It gives developers considerable architectural freedom.

**NestJS**

NestJS provides a structured application architecture on top of a Node.js HTTP platform.

It helps organize larger backend applications through modules, controllers, providers, and dependency injection.

The relationship can be represented as:

```text
          NestJS
             |
             v
      HTTP Platform Adapter
          /       \
         v         v
     Express    Fastify
          \       /
             |
             v
           Node.js
             |
             v
        Operating System
```

# 🗁 How NestJS Works

NestJS uses metadata and its dependency injection container to construct and connect application components.

Consider a simple request:

```text
Client
  |
  | GET /users
  v
HTTP Server
  |
  v
NestJS Router
  |
  v
UsersController
  |
  v
UsersService
  |
  v
Database
  |
  v
HTTP Response
```

The router identifies the appropriate controller method.

The controller delegates the operation to a service.

The service performs the required business logic and may interact with a database.

The result is returned through the controller to the client.

This separation keeps HTTP handling independent from business logic.

# 🗁 Decorators in NestJS

Decorators are an important part of NestJS.

A decorator is a special TypeScript or JavaScript function that can attach metadata or modify a class, method, accessor, property, or parameter, depending on the decorator system being used.

NestJS uses decorators to define application behavior.

Example:

```typescript
import { Controller, Get } from "@nestjs/common";

@Controller("users")
export class UsersController {
  @Get()
  findAll() {
    return [
      { id: 1, name: "John" },
      { id: 2, name: "Sarah" },
    ];
  }
}
```

Explanation:

* `@Controller("users")` declares a controller with the `users` route prefix.
* `@Get()` maps HTTP GET requests to the `findAll()` method.
* `findAll()` returns the response data.

The resulting endpoint is:

```http
GET /users
```

NestJS reads the decorator metadata to register the route.

# 🗁 Modules in NestJS

Modules are the primary organizational building blocks of a NestJS application.

A module groups related components.

Example:

```typescript
import { Module } from "@nestjs/common";

@Module({
  controllers: [],
  providers: [],
})
export class UsersModule {}
```

The `@Module()` decorator defines module metadata.

Its commonly used properties include:

| Property | Purpose |
| --- | --- |
| `imports` | Imports other modules |
| `controllers` | Registers controllers |
| `providers` | Registers providers |
| `exports` | Makes selected providers available to importing modules |

A feature module can contain all components related to a particular domain.

For example:

```text
src/
├── users/
│   ├── users.module.ts
│   ├── users.controller.ts
│   └── users.service.ts
│
├── products/
│   ├── products.module.ts
│   ├── products.controller.ts
│   └── products.service.ts
│
├── app.module.ts
└── main.ts
```

This organization makes the application easier to extend.

# 🗁 Controllers in NestJS

Controllers handle incoming HTTP requests.

They define routes and delegate application operations to providers.

Example:

```typescript
import { Controller, Get, Post } from "@nestjs/common";

@Controller("users")
export class UsersController {
  @Get()
  findAll() {
    return [];
  }

  @Post()
  create() {
    return {
      message: "User created",
    };
  }
}
```

The controller defines two endpoints:

| HTTP Method | Endpoint | Handler |
| --- | --- | --- |
| GET | `/users` | `findAll()` |
| POST | `/users` | `create()` |

Controllers should generally focus on request handling rather than containing extensive business logic.

# 🗁 Providers and Services

Providers are classes or values that NestJS can manage through its dependency injection container.

Services are a common type of provider.

They typically contain reusable application logic.

Example:

```typescript
import { Injectable } from "@nestjs/common";

@Injectable()
export class UsersService {
  findAll() {
    return [
      { id: 1, name: "John" },
      { id: 2, name: "Sarah" },
    ];
  }
}
```

The `@Injectable()` decorator marks the class as available for NestJS dependency injection.

A controller can receive this service through its constructor:

```typescript
import { Controller, Get } from "@nestjs/common";
import { UsersService } from "./users.service";

@Controller("users")
export class UsersController {
  constructor(
    private readonly usersService: UsersService
  ) {}

  @Get()
  findAll() {
    return this.usersService.findAll();
  }
}
```

This separates request handling from business logic.

# 🗁 Dependency Injection

Dependency injection is a design pattern in which a component receives the dependencies it needs instead of creating them directly.

NestJS provides a built-in dependency injection container.

Example:

```typescript
@Injectable()
export class UsersService {
  findAll() {
    return [];
  }
}

@Controller("users")
export class UsersController {
  constructor(
    private readonly usersService: UsersService
  ) {}
}
```

The controller does not instantiate `UsersService` using `new`.

Instead, NestJS resolves the dependency and supplies it through the constructor.

Benefits include:

* Reduced coupling.
* Easier unit testing.
* Reusable services.
* Centralized dependency management.
* More flexible application architecture.

Dependency injection is covered in detail in the Providers section.

# 🗁 NestJS Request Lifecycle

A typical NestJS HTTP request passes through several processing stages.

```text
Incoming Request
       |
       v
Middleware
       |
       v
Guards
       |
       v
Interceptors (Before)
       |
       v
Pipes
       |
       v
Controller
       |
       v
Service / Provider
       |
       v
Interceptors (After)
       |
       v
HTTP Response
```

Exception filters handle exceptions raised during request processing.

The main responsibilities are:

| Component | Responsibility |
| --- | --- |
| Middleware | Preprocess requests |
| Guards | Decide whether a request can proceed |
| Interceptors | Add behavior around handler execution |
| Pipes | Validate and transform incoming values |
| Controllers | Handle routes |
| Providers | Execute application logic |
| Exception Filters | Handle and format exceptions |

Understanding this lifecycle is important when implementing authentication, validation, logging, and error handling.

# 🗁 NestJS Application Types

NestJS is not limited to traditional REST APIs.

It supports multiple backend application styles.

**REST APIs**

Build HTTP endpoints using controllers and HTTP decorators.

**GraphQL**

Build GraphQL APIs using code-first or schema-first approaches.

**WebSockets**

Create real-time communication systems using gateways.

**Microservices**

Build services that communicate through supported transport mechanisms.

Examples include:

* TCP.
* Redis.
* MQTT.
* NATS.
* RabbitMQ.
* Kafka.

**Hybrid applications**

Combine HTTP endpoints and microservice communication within the same application when needed.

# 🗁 When Should You Use NestJS?

NestJS is particularly useful for:

* Large backend applications.
* Enterprise systems.
* Modular monolith architectures.
* Complex REST APIs.
* GraphQL backends.
* Microservice systems.
* Teams that prefer TypeScript.
* Applications requiring consistent architectural conventions.

It may be unnecessary for a very small service where a minimal framework provides everything required.

The additional architecture also introduces concepts that developers must understand and maintain.

# 🗁 Practical Example

Consider building a user-management API.

The application may contain:

```text
UsersModule
    |
    ├── UsersController
    |
    └── UsersService
             |
             v
        UsersRepository
             |
             v
          Database
```

Responsibilities:

**UsersModule**

Groups user-related components.

**UsersController**

Handles endpoints such as:

* `GET /users`
* `GET /users/:id`
* `POST /users`
* `PATCH /users/:id`
* `DELETE /users/:id`

**UsersService**

Contains business operations such as creating users and retrieving user information.

**UsersRepository**

Encapsulates database access.

This architecture separates HTTP concerns, business rules, and persistence.

It also allows each layer to be tested independently.

# 🗁 Advantages of NestJS

* Structured architecture.
* TypeScript-first development.
* Built-in dependency injection.
* Modular application design.
* Reusable providers.
* Strong testing support.
* Express and Fastify compatibility.
* REST, GraphQL, and WebSocket support.
* Microservice integration.
* Consistent development conventions.
* Suitable for large development teams.

# 🗁 Limitations of NestJS

* More concepts to learn than minimal frameworks.
* Additional architectural abstraction.
* Decorator-heavy programming style.
* Dependency injection can introduce configuration complexity.
* Small applications may not benefit from its full architecture.
* Some third-party libraries may require platform-specific integration.

Understanding these trade-offs helps determine whether NestJS is appropriate for a particular project.

# 🗁 Best Practices

* Organize code around application features.
* Keep controllers focused on HTTP handling.
* Put business logic in providers and services.
* Use dependency injection instead of manually constructing dependencies.
* Keep modules focused and cohesive.
* Validate external input.
* Use DTOs to define request data contracts.
* Handle exceptions consistently.
* Write unit and integration tests.
* Keep configuration outside business logic.
* Avoid unnecessarily global providers.
* Prefer explicit module imports and exports.
* Avoid circular dependencies where possible.

# 🗁 Key Takeaways

* NestJS is a structured Node.js backend framework.
* It uses TypeScript and decorator-based programming extensively.
* Modules organize application features.
* Controllers handle incoming requests.
* Providers contain reusable functionality and business logic.
* Dependency injection manages component dependencies.
* Middleware, guards, pipes, interceptors, and exception filters handle different stages of request processing.
* NestJS supports REST, GraphQL, WebSockets, and microservices.
* Its architecture is particularly useful for maintainable and scalable backend applications.

Understanding NestJS fundamentals provides the foundation for learning its CLI, project structure, modules, controllers, providers, and other advanced capabilities.
