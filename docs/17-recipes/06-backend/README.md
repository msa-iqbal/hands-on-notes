# Backend Development Recipes

This section contains practical, step-by-step recipes for building backend applications and APIs. Each recipe focuses on a specific implementation task, from initializing a Node.js API to adding authentication, validation, file uploads, background processing, and API documentation.

The examples emphasize maintainable architecture, secure implementation, clear configuration, and production-oriented development practices.

# 🗁 Learning Objectives

By completing these recipes, you will learn how to:

* Initialize and structure backend projects using Node.js.
* Build REST APIs with Express.js and NestJS.
* Design maintainable backend application architectures.
* Implement authentication and authorization.
* Secure APIs using JSON Web Tokens (JWT).
* Validate and sanitize incoming API data.
* Handle file uploads safely.
* Process asynchronous tasks using background jobs.
* Document APIs using OpenAPI and Swagger.
* Apply backend development best practices.

# 🗁 Recipe Directory

| File | Description |
|---|---|
| `01-setup-node-api.md` | Create a Node.js backend API project with a practical project structure and development configuration. |
| `02-setup-express-api.md` | Build a REST API using Express.js, including routing, middleware, controllers, and error handling. |
| `03-setup-nest-js-api.md` | Create a structured backend application using NestJS modules, controllers, providers, and services. |
| `04-add-authentication.md` | Implement user authentication, password hashing, login, registration, and session management. |
| `05-add-jwt-authentication.md` | Secure API endpoints using access tokens, refresh tokens, and JWT verification. |
| `06-add-api-validation.md` | Validate and sanitize incoming request data using validation libraries and reusable schemas. |
| `07-add-file-upload.md` | Implement secure file uploads, storage handling, and file validation. |
| `08-add-background-job.md` | Process asynchronous tasks using queues, workers, and background job systems. |
| `09-add-api-documentation.md` | Generate interactive API documentation using OpenAPI and Swagger. |

# 🗁 Recommended Learning Path

Follow the recipes in their listed order. Each recipe builds on concepts introduced earlier.

```mermaid
flowchart TD
    A["Node.js API Setup"] --> B["Express.js API"]
    B --> C["NestJS API"]
    C --> D["Authentication"]
    D --> E["JWT Authentication"]
    E --> F["API Validation"]
    F --> G["File Upload"]
    G --> H["Background Jobs"]
    H --> I["API Documentation"]
```

The recipes can also be used independently when you need to implement a particular backend feature.

# 🗁 Technology Stack

The examples primarily use the following technologies and tools:

| Technology | Purpose |
|---|---|
| Node.js | JavaScript runtime for backend applications |
| npm | Package and dependency management |
| Express.js | Lightweight web framework for building APIs |
| NestJS | Structured and modular Node.js framework |
| TypeScript | Static typing and improved maintainability |
| PostgreSQL | Relational database |
| MongoDB | Document-oriented database |
| JWT | Token-based authentication |
| bcrypt | Password hashing |
| Zod / class-validator | Request validation |
| Multer | Multipart file upload handling |
| BullMQ | Background job processing |
| Redis | Queue storage and caching |
| Swagger / OpenAPI | API documentation |

# 🗁 Common Backend Architecture

A typical backend application separates HTTP handling, business logic, data access, and infrastructure concerns.

```mermaid
flowchart TD
    C["Client Application"] --> API["HTTP API"]
    API --> MW["Middleware"]
    MW --> CTRL["Controller"]
    CTRL --> SVC["Service Layer"]
    SVC --> REPO["Repository / Data Access"]
    REPO --> DB[("Database")]
    SVC --> EXT["External Services"]
    SVC --> QUEUE["Background Job Queue"]
    QUEUE --> WORKER["Worker"]
    WORKER --> DB
```

**Core architectural responsibilities:**

* **API layer:** Receives HTTP requests and returns HTTP responses.
* **Middleware:** Handles cross-cutting concerns such as authentication, logging, and request processing.
* **Controller:** Maps HTTP requests to application operations.
* **Service layer:** Implements business rules and application workflows.
* **Repository layer:** Encapsulates database operations where a repository abstraction is appropriate.
* **Database:** Persists application data.
* **Background workers:** Execute tasks that should not block HTTP requests.
* **External services:** Integrate with third-party APIs, payment gateways, email providers, and other systems.

# 🗁 General Project Structure

A maintainable backend project can use a feature-oriented structure:

```text
backend-api/
├── src/
│   ├── config/
│   ├── modules/
│   │   ├── users/
│   │   │   ├── users.controller.ts
│   │   │   ├── users.service.ts
│   │   │   ├── users.repository.ts
│   │   │   ├── users.routes.ts
│   │   │   └── users.schema.ts
│   │   └── auth/
│   ├── middleware/
│   ├── common/
│   ├── database/
│   ├── jobs/
│   ├── app.ts
│   └── server.ts
├── tests/
├── .env.example
├── .gitignore
├── package.json
├── tsconfig.json
└── README.md
```

The exact structure depends on the framework and application requirements. Express applications generally require more explicit architectural organization, while NestJS provides built-in module, controller, and provider conventions.

# 🗁 Development Best Practices

Apply these practices throughout the recipes:

* Use environment variables for configuration and secrets.
* Keep development, testing, and production configurations separate.
* Never store passwords as plaintext.
* Validate and sanitize untrusted input.
* Use centralized error handling.
* Apply authentication and authorization at appropriate boundaries.
* Avoid exposing internal exceptions and sensitive information in API responses.
* Use database migrations to manage schema changes.
* Add automated tests for business logic and API endpoints.
* Use structured logging and monitoring.
* Apply rate limiting and appropriate security headers.
* Keep dependencies updated and review their security advisories.
* Use graceful shutdown to close database connections and other resources.
* Avoid putting long-running operations directly inside HTTP request handlers.

# 🗁 Security Considerations

Backend applications process untrusted input and often control access to sensitive data. Security must be considered from the beginning.

Important areas include:

| Area | Recommended Practice |
|---|---|
| Authentication | Verify user identity using secure authentication mechanisms. |
| Authorization | Check permissions for every protected operation. |
| Password Storage | Use a dedicated password-hashing algorithm such as Argon2id or bcrypt. |
| Input Validation | Validate request parameters, query strings, headers, and request bodies. |
| Secrets | Store credentials outside source control. |
| Database Access | Use parameterized queries or safe ORM operations. |
| API Protection | Apply rate limiting and request-size limits. |
| File Uploads | Restrict file size, extension, content type, and storage permissions. |
| Error Handling | Avoid exposing stack traces and internal implementation details. |
| Transport Security | Use HTTPS for production API communication. |

# 🗁 Prerequisites

Before starting these recipes, ensure that you have:

* Basic JavaScript and TypeScript knowledge.
* Familiarity with HTTP methods, status codes, headers, and REST principles.
* Basic command-line experience.
* Node.js and npm installed.
* A code editor such as Visual Studio Code.
* Familiarity with JSON and environment variables.
* Basic database knowledge.

Some recipes introduce additional tools, such as PostgreSQL, MongoDB, Redis, Docker, and API testing clients. Their installation requirements will be covered where necessary.

# 🗁 API Development Workflow

A typical backend feature follows this workflow:

```mermaid
flowchart TD
    A["Define Requirement"] --> B["Design API Contract"]
    B --> C["Define Data Model"]
    C --> D["Implement Business Logic"]
    D --> E["Validate Input"]
    E --> F["Apply Authentication and Authorization"]
    F --> G["Implement Error Handling"]
    G --> H["Write Automated Tests"]
    H --> I["Document API"]
    I --> J["Deploy and Monitor"]
```

# 🗁 Expected Outcome

After completing this section, you should be able to create backend APIs, organize application code, implement common backend features, secure endpoints, process asynchronous operations, and document APIs for consumers.

You should also understand how to select appropriate frameworks and supporting technologies based on application complexity, scalability, maintainability, and operational requirements.
