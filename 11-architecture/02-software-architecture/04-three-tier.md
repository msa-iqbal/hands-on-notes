# Three-Tier Architecture

Three-tier architecture is a software architecture pattern that organizes an application into three distinct logical tiers:

* **Presentation tier:** Handles user interaction and displays information.
* **Application tier:** Implements business logic and coordinates application operations.
* **Data tier:** Stores, retrieves, and manages persistent application data.

Each tier has a clearly defined responsibility. This separation improves maintainability, security, scalability, and deployment flexibility.

Three-tier architecture is widely used in web applications, enterprise systems, e-commerce platforms, learning management systems, banking applications, and other systems that require structured separation between user interfaces, business operations, and data persistence.

# 🗁 What Is Three-Tier Architecture?

Three-tier architecture divides an application into three independent logical parts.

```mermaid
flowchart TD
    U["User"]
    P["Presentation Tier"]
    A["Application Tier"]
    D["Data Tier"]

    U --> P
    P --> A
    A --> D
    D --> A
    A --> P
    P --> U
```

A typical web application follows this flow:

1. A user interacts with the frontend.
2. The presentation tier sends a request to the application tier.
3. The application tier validates the request and executes business logic.
4. The application tier communicates with the data tier when information must be stored or retrieved.
5. The application tier processes the result.
6. The presentation tier displays the response to the user.

The tiers are logically separated, but they do not necessarily require separate physical servers.

# 🗁 Tiers vs Layers

The terms *tier* and *layer* are related but represent different architectural concepts.

**Layer** refers to logical separation within an application or codebase.

**Tier** refers to a deployment or runtime separation. Different tiers can run on different machines, containers, or infrastructure environments.

| Concept | Layer | Tier |
|---|---|---|
| Primary concern | Code organization | Runtime and deployment organization |
| Separation | Logical | Logical and potentially physical |
| Deployment | Often deployed together | Can be deployed independently |
| Example | Controller, service, repository | Web server, application server, database server |
| Main benefit | Maintainability | Deployment flexibility and scalability |

A three-tier system can use layered architecture inside each tier.

For example:

```text
Presentation Tier
    ├── Pages
    ├── Components
    └── UI State

Application Tier
    ├── Controllers
    ├── Services
    └── Business Rules

Data Tier
    ├── Repositories
    ├── Database Access
    └── Database
```

The distinction is important: three tiers do not automatically mean three layers of code or three physical servers.

# 🗁 Presentation Tier

The presentation tier is the part of the system responsible for user interaction.

It receives user input, presents application information, and communicates with the application tier.

**Primary responsibilities**

* Displaying application interfaces.
* Collecting user input.
* Managing UI state.
* Performing basic client-side validation.
* Sending HTTP or other application requests.
* Displaying success and error messages.
* Managing navigation and user interaction.
* Rendering data received from the application tier.

**Common technologies**

| Technology | Typical use |
|---|---|
| HTML | Document structure |
| CSS | Presentation and styling |
| JavaScript | Browser interaction |
| TypeScript | Type-safe frontend development |
| React | Component-based interfaces |
| Vue | Progressive frontend framework |
| Angular | Full-featured frontend framework |
| Flutter | Cross-platform application interfaces |
| React Native | Native mobile application interfaces |

**Example**

An e-commerce product page might display:

* Product name.
* Product image.
* Product description.
* Product price.
* Available stock.
* Add-to-cart button.

The presentation tier should not directly execute database queries or independently implement critical business rules.

A frontend may validate that a quantity field contains a positive number, but the application tier must still verify stock availability before accepting an order.

# 🗁 Application Tier

The application tier contains the application's processing logic.

It acts as the central coordinator between the presentation and data tiers.

**Primary responsibilities**

* Processing application requests.
* Executing business rules.
* Validating incoming data.
* Enforcing authorization.
* Coordinating application workflows.
* Managing transactions.
* Calling repositories or data-access services.
* Integrating with external services.
* Producing structured responses.
* Handling application-level errors.

**Common technologies**

| Technology | Typical use |
|---|---|
| Node.js | JavaScript server runtime |
| Express.js | HTTP application framework |
| NestJS | Structured Node.js framework |
| Spring Boot | Java application framework |
| ASP.NET Core | .NET application framework |
| Django | Python web framework |
| Laravel | PHP application framework |
| FastAPI | Python API framework |

**Example**

When a customer places an order, the application tier might:

1. Authenticate the customer.
2. Validate the order details.
3. Verify product availability.
4. Calculate the order total.
5. Apply eligible discounts.
6. Create the order.
7. Update inventory.
8. Coordinate payment processing.
9. Return the order confirmation.

These operations belong in the application tier because they represent application behavior and business rules.

# 🗁 Data Tier

The data tier is responsible for persistent data storage and retrieval.

It manages the application's interaction with databases and other persistence systems.

**Primary responsibilities**

* Storing application data.
* Retrieving records.
* Updating persistent information.
* Deleting records.
* Enforcing database constraints.
* Managing indexes.
* Supporting transactions.
* Maintaining data integrity.
* Managing database connections.
* Supporting backup and recovery.

**Common technologies**

| Technology | Category |
|---|---|
| PostgreSQL | Relational database |
| MySQL | Relational database |
| Microsoft SQL Server | Relational database |
| MongoDB | Document database |
| Redis | In-memory data store |
| Elasticsearch | Search and analytics engine |
| Amazon S3 | Object storage |

**Example**

An e-commerce application may store:

* Customers.
* Products.
* Categories.
* Orders.
* Order items.
* Payments.
* Inventory records.

The data tier should not become responsible for presentation behavior or application workflows.

Database constraints and stored procedures may enforce important data-level rules, but the application tier remains responsible for coordinating application operations.

# 🗁 Overall Architecture

The following diagram illustrates the logical structure of a typical three-tier web application.

```mermaid
flowchart TB
    U["User"]

    subgraph PT["Presentation Tier"]
        UI["Frontend Application"]
        VIEW["Pages and Components"]
        CLIENT["API Client"]
        UI --> VIEW
        UI --> CLIENT
    end

    subgraph AT["Application Tier"]
        API["API Controllers"]
        AUTH["Authentication and Authorization"]
        SERVICE["Application Services"]
        DOMAIN["Business Logic"]
        API --> AUTH
        AUTH --> SERVICE
        SERVICE --> DOMAIN
    end

    subgraph DT["Data Tier"]
        REPO["Data Access Layer"]
        DB["Database"]
        CACHE["Cache"]
        REPO --> DB
        REPO --> CACHE
    end

    U --> UI
    CLIENT --> API
    DOMAIN --> REPO
```

The diagram shows logical responsibilities rather than mandatory deployment boundaries. For example, the frontend may be delivered through a CDN, while the application services and database run in separate cloud environments.

# 🗁 Request and Response Flow

Consider a user requesting product details.

```mermaid
sequenceDiagram
    actor User
    participant UI as Presentation Tier
    participant API as Application Tier
    participant DB as Data Tier

    User->>UI: Open product page
    UI->>API: GET /api/products/101
    API->>API: Authenticate and validate request
    API->>DB: Retrieve product
    DB-->>API: Product record
    API->>API: Apply business rules
    API-->>UI: Product JSON response
    UI-->>User: Display product details
```

The application tier acts as the intermediary between the presentation and data tiers.

The frontend does not need to know the database schema or how the product record is retrieved.

# 🗁 Communication Between Tiers

Each tier communicates with another tier through a defined interface or protocol.

| Communication | Common mechanisms |
|---|---|
| User to presentation | Browser interaction, mobile UI |
| Presentation to application | HTTP, HTTPS, REST, GraphQL |
| Application to data | SQL, database drivers, ORM |
| Application to cache | Redis protocol, cache clients |
| Application to external services | HTTP APIs, messaging protocols |

**Presentation-to-application communication**

Common approaches include:

* REST APIs.
* GraphQL APIs.
* WebSocket connections.
* Server-side rendering requests.
* Remote procedure calls.

**Application-to-data communication**

Common approaches include:

* SQL queries.
* Database drivers.
* Object-relational mapping.
* Document database clients.
* Cache clients.

Each interface should expose only the operations needed by its consumer.

# 🗁 Physical Deployment Models

Three-tier architecture describes logical separation, not a fixed infrastructure topology.

The tiers can be deployed in several ways.

# 🗁 Single-Machine Deployment

All three tiers run on the same physical or virtual machine.

```mermaid
flowchart TB
    subgraph SERVER["Single Server"]
        P["Presentation Tier"]
        A["Application Tier"]
        D["Data Tier"]
        P --> A
        A --> D
    end
```

**Characteristics**

* Simple infrastructure.
* Low initial deployment complexity.
* Suitable for prototypes and small applications.
* Limited independent scaling.
* Shared hardware resources.
* A machine failure can affect the entire application.

This model is convenient for development environments and small internal applications.

# 🗁 Multi-Server Deployment

Each tier runs on separate infrastructure.

```mermaid
flowchart LR
    U["Users"]
    P["Web Server"]
    A["Application Server"]
    D["Database Server"]

    U --> P
    P --> A
    A --> D
```

**Characteristics**

* Independent resource allocation.
* Better network isolation.
* Independent deployment opportunities.
* More flexible scaling.
* Additional infrastructure and operational complexity.

This model is common in enterprise applications.

# 🗁 Container-Based Deployment

Each tier can run inside separate containers.

```mermaid
flowchart TB
    subgraph HOST["Container Host or Cluster"]
        subgraph P["Presentation Containers"]
            WEB["Frontend Container"]
        end

        subgraph A["Application Containers"]
            API1["API Container 1"]
            API2["API Container 2"]
        end

        subgraph D["Data Services"]
            DB["Database Service"]
        end
    end

    WEB --> API1
    WEB --> API2
    API1 --> DB
    API2 --> DB
```

Containerization provides:

* Consistent runtime environments.
* Repeatable deployments.
* Resource isolation.
* Easier application scaling.
* Independent container lifecycle management.

The database may run in a managed database service rather than inside the same container cluster.

# 🗁 Independent Deployment

One important benefit of three-tier architecture is the ability to deploy tiers independently when their interfaces remain compatible.

For example:

* A frontend release can update the user interface.
* An application release can update business logic.
* A database migration can modify the data schema.

However, independent deployment does not mean unlimited independence.

A database schema change can break an older application version. An API contract change can break an older frontend version.

Use backward-compatible changes and controlled migrations.

# 🗁 API Contracts Between Tiers

The presentation tier should communicate with the application tier through stable contracts.

An API contract defines:

* Endpoint paths.
* HTTP methods.
* Request formats.
* Response formats.
* Data types.
* Validation requirements.
* Error structures.
* Authentication requirements.
* Versioning rules.

Example:

```http
GET /api/products/101
Accept: application/json
Authorization: Bearer <access-token>
```

Example response:

```json
{
  "id": 101,
  "name": "Mechanical Keyboard",
  "price": 89.99,
  "available": true
}
```

The frontend depends on the API contract, not the internal database table structure.

This allows the application tier to change its internal implementation without requiring frontend changes, provided the external contract remains compatible.

# 🗁 Session and State Management

State management is an important consideration in three-tier applications.

The presentation tier may maintain UI state, while the application tier may process authenticated requests and coordinate workflows.

**Presentation state**

Examples:

* Selected navigation tab.
* Open modal.
* Shopping cart interface state.
* Current search filters.

**Application state**

Examples:

* Authentication context.
* Active workflow.
* Temporary processing state.
* User-specific application preferences.

**Persistent state**

Examples:

* Customer profiles.
* Orders.
* Product information.
* Payment records.

For horizontally scaled application servers, avoid relying exclusively on local server memory for user sessions.

A common approach is to use stateless authentication or shared session storage.

```mermaid
flowchart TB
    U["Client"]
    LB["Load Balancer"]
    A1["Application Server 1"]
    A2["Application Server 2"]
    S["Shared Session Store"]
    DB["Database"]

    U --> LB
    LB --> A1
    LB --> A2
    A1 --> S
    A2 --> S
    A1 --> DB
    A2 --> DB
```

This allows requests from the same user to reach different application instances without losing shared session information.

# 🗁 Database Connection Management

The application tier normally maintains connections to the data tier through a database driver or connection pool.

Creating a new database connection for every request can introduce unnecessary overhead.

A connection pool reuses a controlled number of database connections.

```mermaid
flowchart TB
    R["Application Requests"]
    P["Connection Pool"]
    C1["Connection 1"]
    C2["Connection 2"]
    C3["Connection 3"]
    DB["Database"]

    R --> P
    P --> C1
    P --> C2
    P --> C3
    C1 --> DB
    C2 --> DB
    C3 --> DB
```

**Benefits**

* Reduces connection establishment overhead.
* Controls concurrent database connections.
* Improves resource utilization.
* Helps protect the database from connection exhaustion.

Important configuration options include:

* Minimum pool size.
* Maximum pool size.
* Connection acquisition timeout.
* Idle connection timeout.
* Connection lifetime.
* Connection validation.

The maximum pool size should be considered alongside the number of application instances. If ten application instances each allow 100 database connections, the database may receive up to 1,000 connections.

# 🗁 Caching in Three-Tier Architecture

Caching can be introduced at multiple points.

| Cache location | Example | Purpose |
|---|---|---|
| Presentation tier | Browser cache | Reduce repeated downloads |
| Edge layer | CDN | Serve static content closer to users |
| Application tier | In-memory cache | Reduce repeated processing |
| Shared cache | Redis | Share cached data between instances |
| Data tier | Database buffer cache | Reduce physical disk reads |

Example architecture:

```mermaid
flowchart TB
    U["User"]
    CDN["CDN / Browser Cache"]
    API["Application Tier"]
    CACHE["Shared Cache"]
    DB["Database"]

    U --> CDN
    CDN --> API
    API --> CACHE
    CACHE -->|Cache Miss| DB
    DB --> CACHE
    CACHE --> API
```

Caching should be introduced based on measured performance needs.

Important considerations include:

* Cache invalidation.
* Time-to-live.
* Stale data.
* Cache consistency.
* Cache stampede.
* Cache key design.
* Sensitive information exposure.

# 🗁 Transactions and Data Consistency

The application tier often coordinates transactions involving multiple database operations.

Consider an order creation process:

1. Validate the customer.
2. Check product inventory.
3. Create an order.
4. Create order items.
5. Update inventory.
6. Commit the transaction.

When these operations must succeed or fail together, database transactions help maintain consistency.

```mermaid
flowchart TD
    S["Start Transaction"]
    O["Create Order"]
    I["Create Order Items"]
    U["Update Inventory"]
    C{"All operations successful?"}
    COM["Commit Transaction"]
    R["Rollback Transaction"]

    S --> O
    O --> I
    I --> U
    U --> C
    C -->|Yes| COM
    C -->|No| R
```

For operations involving external systems, such as payment gateways, a single database transaction cannot usually cover the entire workflow.

Such processes may require:

* Sagas.
* Outbox patterns.
* Idempotent operations.
* Compensating transactions.
* Event-driven communication.

# 🗁 Security Across Three Tiers

Each tier has different security responsibilities.

```mermaid
flowchart TB
    U["Untrusted Client"]
    P["Presentation Tier"]
    A["Application Tier"]
    D["Data Tier"]

    U -->|"HTTPS"| P
    P -->|"Authenticated API"| A
    A -->|"Restricted DB Connection"| D

    subgraph SECURITY["Security Controls"]
        S1["TLS and Secure Browser Policies"]
        S2["Authentication, Authorization, Validation"]
        S3["Least Privilege, Encryption, Backups"]
    end

    S1 -.-> P
    S2 -.-> A
    S3 -.-> D
```

**Presentation tier security**

* Use HTTPS.
* Apply secure browser policies.
* Avoid storing sensitive credentials in browser-accessible storage.
* Validate user input for usability.
* Protect against cross-site scripting.
* Use secure cookie attributes when cookies are used.

**Application tier security**

* Authenticate users.
* Authorize operations.
* Validate all incoming data.
* Apply rate limiting.
* Protect against injection attacks.
* Manage secrets securely.
* Enforce business-level permissions.
* Log security-relevant events.

**Data tier security**

* Restrict database network access.
* Use dedicated database accounts.
* Apply least-privilege permissions.
* Encrypt sensitive data where appropriate.
* Enable database auditing.
* Protect backups.
* Avoid exposing database credentials to frontend applications.

The database should generally be inaccessible directly from public client networks.

# 🗁 Network Segmentation

A production deployment should restrict which components can communicate with one another.

For example:

* Public clients can access the presentation tier.
* The presentation tier can access approved application endpoints.
* The application tier can access approved database ports.
* The database tier does not accept arbitrary public connections.

Example network layout:

```mermaid
flowchart TB
    INTERNET["Public Internet"]

    subgraph PUBLIC["Public Network"]
        WAF["WAF / Reverse Proxy"]
        WEB["Presentation Servers"]
    end

    subgraph PRIVATE["Private Application Network"]
        API["Application Servers"]
        CACHE["Shared Cache"]
    end

    subgraph DATA["Restricted Data Network"]
        DB["Database Server"]
    end

    INTERNET --> WAF
    WAF --> WEB
    WEB --> API
    API --> CACHE
    API --> DB
```

Firewall rules and security groups should permit only required traffic.

# 🗁 Scalability of Three-Tier Architecture

Each tier can have different resource requirements.

**Presentation tier scaling**

* CDN distribution.
* Static asset caching.
* Multiple web servers.
* Horizontal scaling.
* Compression and optimized asset delivery.

**Application tier scaling**

* Multiple application instances.
* Load balancing.
* Stateless request handling.
* Shared caching.
* Background processing.

**Data tier scaling**

* Database indexing.
* Query optimization.
* Read replicas.
* Connection pooling.
* Partitioning.
* Sharding.
* Database caching.

```mermaid
flowchart TB
    U["Users"]
    CDN["CDN"]
    LB["Application Load Balancer"]

    subgraph APP["Application Tier"]
        A1["App Instance 1"]
        A2["App Instance 2"]
        A3["App Instance 3"]
    end

    subgraph DATA["Data Tier"]
        P["Primary Database"]
        R1["Read Replica 1"]
        R2["Read Replica 2"]
    end

    U --> CDN
    CDN --> LB
    LB --> A1
    LB --> A2
    LB --> A3

    A1 --> P
    A2 --> P
    A3 --> P

    A1 --> R1
    A2 --> R2
    A3 --> R1
```

The exact database topology depends on the consistency requirements and workload.

Read replicas can improve read capacity, but replication lag may cause recently updated data to be temporarily unavailable on replicas.

# 🗁 Availability and Fault Isolation

Separating tiers can improve fault isolation.

For example:

* A presentation server failure may not affect the database.
* An application instance failure may be handled by a load balancer.
* A database failure may require database failover or recovery.

However, the application can still become unavailable if a critical tier is unavailable.

High availability may require:

* Multiple presentation instances.
* Multiple application instances.
* Health checks.
* Load balancing.
* Database replication.
* Automated failover.
* Backup and recovery procedures.
* Monitoring and alerting.

```mermaid
flowchart TB
    U["Users"]
    LB["Load Balancer"]

    subgraph APP["Application Tier"]
        A1["Healthy Instance"]
        A2["Healthy Instance"]
        A3["Standby Instance"]
    end

    DBP["Primary Database"]
    DBR["Standby Database"]

    U --> LB
    LB --> A1
    LB --> A2
    LB -.-> A3

    A1 --> DBP
    A2 --> DBP
    DBP --> DBR
```

Redundancy does not automatically guarantee availability. Failover procedures, data replication, and recovery objectives must be tested.

# 🗁 Error Handling Across Tiers

Errors should be handled at the tier where they can be understood and managed appropriately.

| Error category | Responsible tier | Example |
|---|---|---|
| Input formatting | Presentation and application | Invalid email format |
| Authentication | Application | Invalid access token |
| Authorization | Application | Insufficient permissions |
| Business validation | Application | Product unavailable |
| Database constraint | Data and application | Duplicate unique key |
| Database connectivity | Application and data | Connection timeout |
| Rendering failure | Presentation | Component rendering error |

The application tier should translate internal errors into stable API responses.

For example:

```json
{
  "error": {
    "code": "PRODUCT_NOT_AVAILABLE",
    "message": "The requested product is currently unavailable."
  }
}
```

Do not expose database credentials, SQL statements, stack traces, or internal infrastructure details in public API responses.

# 🗁 Observability Across Tiers

Monitoring only one tier does not provide a complete view of application behavior.

A request may pass through the frontend, API server, cache, and database before returning to the user.

Observability should include:

* Logs.
* Metrics.
* Distributed traces.
* Health checks.
* Error tracking.
* Performance monitoring.
* Alerting.

```mermaid
flowchart TB
    P["Presentation Tier"]
    A["Application Tier"]
    D["Data Tier"]

    P --> A
    A --> D

    P -.-> O["Observability Platform"]
    A -.-> O
    D -.-> O

    O --> L["Centralized Logs"]
    O --> M["Metrics"]
    O --> T["Distributed Traces"]
    O --> AL["Alerts"]
```

A correlation ID or trace ID helps connect events generated by different tiers.

Useful metrics include:

| Tier | Metrics |
|---|---|
| Presentation | Page load time, JavaScript errors, asset failures |
| Application | Request rate, error rate, latency, CPU and memory |
| Data | Query latency, connection count, lock waits, replication lag |
| Infrastructure | Network latency, disk utilization, resource saturation |

# 🗁 Practical Example: E-Commerce Application

Consider an online shopping platform.

**Presentation tier**

The customer:

* Browses products.
* Searches categories.
* Adds items to a cart.
* Enters delivery information.
* Submits an order.

**Application tier**

The backend:

* Authenticates the customer.
* Retrieves product information.
* Calculates prices.
* Validates stock.
* Applies discounts.
* Creates orders.
* Coordinates payment.
* Sends order notifications.

**Data tier**

The database stores:

* Customer records.
* Product records.
* Inventory.
* Shopping carts.
* Orders.
* Payments.
* Delivery information.

```mermaid
flowchart TB
    C["Customer"]

    subgraph P["Presentation Tier"]
        UI["Shopping Website"]
        CART["Cart Interface"]
        CHECKOUT["Checkout Interface"]
    end

    subgraph A["Application Tier"]
        API["E-Commerce API"]
        ORDER["Order Service"]
        PRODUCT["Product Service"]
        PAYMENT["Payment Integration"]
    end

    subgraph D["Data Tier"]
        CUSTOMERDB["Customer Database"]
        PRODUCTDB["Product Database"]
        ORDERDB["Order Database"]
    end

    C --> UI
    UI --> CART
    UI --> CHECKOUT
    CART --> API
    CHECKOUT --> API
    API --> ORDER
    API --> PRODUCT
    ORDER --> PAYMENT
    ORDER --> ORDERDB
    PRODUCT --> PRODUCTDB
    API --> CUSTOMERDB
```

This structure makes it possible to modify the shopping interface without rewriting database operations, provided the application interfaces remain compatible.

# 🗁 Node.js and TypeScript Project Structure

A practical implementation can separate the frontend, backend, and database-related code.

```text
ecommerce/
│
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── services/
│   │   └── main.tsx
│   └── package.json
│
├── backend/
│   ├── src/
│   │   ├── controllers/
│   │   ├── services/
│   │   ├── repositories/
│   │   ├── middleware/
│   │   ├── models/
│   │   ├── config/
│   │   └── server.ts
│   └── package.json
│
├── database/
│   ├── migrations/
│   ├── seeds/
│   └── schema.sql
│
└── README.md
```

In this example:

* `frontend/` implements the presentation tier.
* `backend/` implements the application tier.
* `database/` contains database definitions and migration resources for the data tier.

The repository code inside the backend communicates with the actual database. The `database/` directory is not necessarily a separately deployed application.

# 🗁 Example Application Tier Implementation

A simplified Express controller and service demonstrate the separation of HTTP handling and business logic.

**Controller**

```typescript
import { Request, Response, NextFunction } from "express";
import { ProductService } from "../services/product.service";

export class ProductController {
  constructor(
    private readonly productService: ProductService
  ) {}

  async getById(
    req: Request,
    res: Response,
    next: NextFunction
  ) {
    try {
      const productId = Number(req.params.id);

      if (!Number.isInteger(productId) || productId <= 0) {
        return res.status(400).json({
          error: {
            code: "INVALID_PRODUCT_ID",
            message: "A valid product ID is required."
          }
        });
      }

      const product = await this.productService.getById(productId);

      if (!product) {
        return res.status(404).json({
          error: {
            code: "PRODUCT_NOT_FOUND",
            message: "Product not found."
          }
        });
      }

      return res.status(200).json(product);
    } catch (error) {
      next(error);
    }
  }
}
```

**Service**

```typescript
import { ProductRepository } from "../repositories/product.repository";

export class ProductService {
  constructor(
    private readonly productRepository: ProductRepository
  ) {}

  async getById(id: number) {
    const product = await this.productRepository.findById(id);

    if (!product) {
      return null;
    }

    return {
      id: product.id,
      name: product.name,
      price: Number(product.price),
      available: product.stock > 0
    };
  }
}
```

**Repository**

```typescript
import { Pool } from "pg";

export class ProductRepository {
  constructor(private readonly db: Pool) {}

  async findById(id: number) {
    const result = await this.db.query(
      `
        SELECT id, name, price, stock
        FROM products
        WHERE id = $1
      `,
      [id]
    );

    return result.rows[0] ?? null;
  }
}
```

The responsibilities are separated:

* The controller handles HTTP requests and responses.
* The service executes application-level operations.
* The repository handles database access.
* The database stores persistent product information.

This is a layered implementation within the application tier of a three-tier architecture.

# 🗁 Testing Three-Tier Applications

Each tier should be tested independently and together.

**Presentation tier testing**

* Component tests.
* UI interaction tests.
* Form validation tests.
* Accessibility tests.
* End-to-end browser tests.

**Application tier testing**

* Unit tests for business logic.
* Controller tests.
* API integration tests.
* Authentication and authorization tests.
* Error handling tests.

**Data tier testing**

* Repository tests.
* Database constraint tests.
* Migration tests.
* Transaction tests.
* Backup and restore tests.

**Cross-tier testing**

* API integration tests.
* End-to-end workflows.
* Database connectivity tests.
* Failure and recovery tests.
* Performance and load tests.

A useful testing strategy is to mock external dependencies during unit testing and use real infrastructure or representative test services for integration testing.

# 🗁 Advantages of Three-Tier Architecture

**Separation of concerns**

Each tier has a specific responsibility, making the system easier to understand and maintain.

**Independent scalability**

The presentation, application, and data tiers can be scaled according to their resource requirements.

**Improved security**

The database can remain isolated from public networks while the application tier controls access.

**Deployment flexibility**

Tiers can be deployed on separate machines, containers, or managed services.

**Technology flexibility**

Different technologies can be used for different tiers when stable interfaces are maintained.

**Easier maintenance**

Changes to one tier can often be implemented without rewriting the other tiers.

**Improved testability**

Each tier can be tested independently, reducing the complexity of troubleshooting.

# 🗁 Disadvantages of Three-Tier Architecture

**Increased infrastructure complexity**

Multiple tiers may require additional servers, networking, deployment configuration, and monitoring.

**Network latency**

Communication between physically separated tiers introduces network overhead.

**More operational work**

Each tier may require independent configuration, security controls, and operational management.

**Integration complexity**

Changes to APIs and database schemas must be coordinated carefully.

**Potential bottlenecks**

A heavily loaded application server or database can limit the performance of the entire system.

**Overengineering**

Small applications may not benefit enough from strict separation to justify the additional complexity.

# 🗁 Common Architectural Mistakes

**Mixing business logic into the presentation tier**

The frontend should not be the only place where important business rules are enforced.

**Allowing direct database access from the browser**

Database credentials and direct database connectivity should never be exposed to public clients.

**Treating tiers as mandatory separate servers**

Logical separation does not require three physical machines.

**Creating unnecessary network calls**

Excessive communication between tiers increases latency and operational complexity.

**Ignoring API compatibility**

Independent deployment requires stable and backward-compatible interfaces.

**Putting all business logic inside controllers**

Controllers should coordinate HTTP operations rather than contain the entire business domain.

**Ignoring database connection limits**

Multiple application instances can overwhelm a database if connection pools are not configured carefully.

**Assuming separation guarantees security**

Each tier still requires authentication, authorization, network restrictions, secure configuration, and monitoring.

# 🗁 Three-Tier vs Other Architectures

| Architecture | Main structure | Primary distinction |
|---|---|---|
| Two-tier | Client and database/server | Fewer logical tiers |
| Three-tier | Presentation, application, data | Separates business processing |
| N-tier | Multiple logical or deployment tiers | More specialized separation |
| Layered architecture | Logical code layers | Organizes responsibilities within code |
| Client-server | Clients communicate with servers | General communication model |
| Microservices | Independently deployable services | Decomposes application capabilities |

**Two-tier architecture**

A traditional two-tier application may have a client that communicates directly with a database server.

**Three-tier architecture**

An application tier sits between the presentation and data tiers, centralizing business logic and access control.

**N-tier architecture**

N-tier architecture extends the concept by introducing additional tiers or specialized infrastructure, such as:

* API gateway.
* Authentication service.
* Application services.
* Message broker.
* Search service.
* Reporting service.
* Database servers.

**Layered architecture**

Layered architecture organizes code into logical responsibilities. A three-tier application can use layered architecture internally.

**Microservices architecture**

Microservices can use presentation, application, and data responsibilities, but the application tier is decomposed into multiple independently deployable services. Each service may own its own data.

# 🗁 When to Use Three-Tier Architecture

Three-tier architecture is suitable when:

* The application has multiple types of clients.
* Business logic needs centralized management.
* Database access must be restricted.
* Different tiers have different scaling requirements.
* The system needs independent deployment opportunities.
* Multiple developers or teams work on separate responsibilities.
* The application is expected to grow over time.

It may be unnecessary when:

* The application is a small static website.
* There is almost no business logic.
* A simple prototype is sufficient.
* Infrastructure complexity outweighs the benefits of separation.

The architecture should match the actual requirements rather than introduce tiers merely for the sake of following a pattern.

# 🗁 Implementation Checklist

**Architecture design**

* [ ] Define presentation-tier responsibilities.
* [ ] Define application-tier responsibilities.
* [ ] Define data-tier responsibilities.
* [ ] Document communication boundaries.
* [ ] Decide whether tiers require separate deployment.

**Presentation tier**

* [ ] Implement user interfaces.
* [ ] Use API contracts.
* [ ] Handle UI state.
* [ ] Validate user input for usability.
* [ ] Handle API errors.

**Application tier**

* [ ] Implement business logic.
* [ ] Authenticate users.
* [ ] Authorize operations.
* [ ] Validate incoming requests.
* [ ] Handle application errors.
* [ ] Manage database connections.

**Data tier**

* [ ] Design database schemas.
* [ ] Apply constraints and indexes.
* [ ] Configure access permissions.
* [ ] Configure backups.
* [ ] Test recovery procedures.

**Infrastructure and operations**

* [ ] Configure network segmentation.
* [ ] Enable TLS where appropriate.
* [ ] Configure health checks.
* [ ] Monitor each tier.
* [ ] Implement logging and tracing.
* [ ] Test scaling and failure scenarios.

# 🗁 Summary

Three-tier architecture separates an application into three logical tiers:

* **Presentation tier:** Manages user interaction and interface rendering.
* **Application tier:** Processes requests and executes business logic.
* **Data tier:** Manages persistent storage and retrieval.

Its main benefits include separation of concerns, independent scalability, improved maintainability, deployment flexibility, and stronger security boundaries.

Three-tier architecture is a practical foundation for designing structured web applications and enterprise systems. Its effectiveness depends on clearly defined responsibilities, stable interfaces, appropriate deployment boundaries, and well-managed communication between tiers.

# 🗁 Knowledge Check

1. What are the three tiers of three-tier architecture?
2. What is the primary responsibility of the presentation tier?
3. Why should business logic be centralized in the application tier?
4. What responsibilities belong to the data tier?
5. What is the difference between a tier and a layer?
6. Does three-tier architecture require three physical servers?
7. Why should the frontend avoid direct database access?
8. How does connection pooling improve database communication?
9. Why is stateless application design useful for horizontal scaling?
10. How can caching improve three-tier application performance?
11. What is the purpose of API contracts?
12. How does network segmentation improve security?
13. What is the difference between three-tier and n-tier architecture?
14. How can a database failure affect the entire application?
15. What observability tools help troubleshoot requests across tiers?

# 🗁 Practical Exercises

**Exercise: Design a Three-Tier Application**

Design a simple library management system.

Identify:

* Presentation-tier components.
* Application-tier services.
* Data-tier entities.
* Communication protocols.
* Security boundaries.

**Exercise: Draw the Architecture**

Create a Mermaid architecture diagram containing:

* A web frontend.
* An application API.
* A database.
* A cache.
* A user.

Show the communication direction between components.

**Exercise: Implement an API**

Build a Node.js and TypeScript application with:

* A product endpoint.
* A product service.
* A product repository.
* A PostgreSQL database.

Keep HTTP handling, business logic, and database access separate.

**Exercise: Test Failure Scenarios**

Simulate:

* An unavailable application instance.
* A database connection timeout.
* An invalid API request.
* An unauthorized request.

Document how each tier responds.

**Exercise: Improve Scalability**

Extend the architecture with:

* Two application instances.
* A load balancer.
* A shared Redis cache.
* A database read replica.

Explain which bottlenecks each addition addresses.
