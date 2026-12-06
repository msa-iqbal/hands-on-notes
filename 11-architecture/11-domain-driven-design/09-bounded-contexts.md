# Bounded Contexts

A Bounded Context is an explicit boundary within which a particular domain model, terminology, and business rules have a consistent meaning.

It is one of the most important concepts in Domain-Driven Design (DDD), especially when designing large and complex software systems.

Different parts of an organization may use the same business terms but assign different meanings to them.

For example, the term `Customer` may represent:

* A person who places orders in a Sales context.
* A person with outstanding invoices in an Accounting context.
* A person with support tickets in a Customer Support context.

Although all three contexts refer to the same real-world person, their domain models have different responsibilities.

Bounded Contexts make these differences explicit and prevent unrelated models from becoming tightly coupled.

# 🗁 What Is a Bounded Context?

A Bounded Context defines the boundary within which a domain model is valid and consistent.

Inside that boundary:

* Domain terminology has a specific meaning.
* Business rules are consistently applied.
* Entities and Value Objects represent context-specific concepts.
* Model relationships are clearly defined.
* The domain model can evolve independently within its responsibilities.

A Bounded Context is not necessarily a physical application, database, server, or microservice.

It is primarily a boundary around a particular domain model.

# 🗁 Why Bounded Contexts Are Needed

Large business domains contain different responsibilities, workflows, and terminology.

Trying to represent the entire organization using one universal domain model often creates unnecessary complexity.

Bounded Contexts help by:

* Separating models with different meanings.
* Reducing conceptual complexity.
* Preventing terminology conflicts.
* Establishing clear ownership of business capabilities.
* Supporting independent development.
* Reducing unnecessary dependencies.
* Improving communication between development teams.
* Supporting modular monoliths and microservices.

# 🗁 Example: E-Commerce Bounded Contexts

Consider an e-commerce platform.

It may contain several distinct business contexts:

**Sales Context**

Responsible for:

* Customers.
* Shopping carts.
* Orders.
* Discounts.
* Sales pricing.

**Inventory Context**

Responsible for:

* Stock levels.
* Warehouses.
* Product availability.
* Inventory reservations.

**Shipping Context**

Responsible for:

* Delivery addresses.
* Shipments.
* Shipping methods.
* Tracking information.

**Accounting Context**

Responsible for:

* Invoices.
* Payments.
* Refunds.
* Financial records.

Each context models the concepts needed for its own business responsibilities.

```mermaid
flowchart TD
    A[E-Commerce Business Domain]

    A --> B[Sales Context]
    A --> C[Inventory Context]
    A --> D[Shipping Context]
    A --> E[Accounting Context]

    B --> F[Orders and Customers]
    C --> G[Stock and Warehouses]
    D --> H[Shipments and Delivery]
    E --> I[Invoices and Payments]
```

# 🗁 Context-Specific Domain Models

The same business concept may have different representations in different contexts.

For example, a product may have different responsibilities in Sales and Inventory.

**Sales Product**

```typescript
class SalesProduct {
  constructor(
    public readonly productId: string,
    public readonly name: string,
    public readonly sellingPrice: Money,
    public readonly description: string
  ) {}
}
```

**Inventory Product**

```typescript
class InventoryProduct {
  constructor(
    public readonly productId: string,
    public readonly sku: string,
    private availableQuantity: number,
    private reservedQuantity: number
  ) {}

  reserve(quantity: number): void {
    if (quantity > this.availableQuantity) {
      throw new Error("Insufficient inventory.");
    }

    this.availableQuantity -= quantity;
    this.reservedQuantity += quantity;
  }
}
```

The Sales context cares about product information and selling price.

The Inventory context cares about stock quantities and reservations.

Both models represent the same real-world product, but they serve different business purposes.

# 🗁 Ubiquitous Language Within a Bounded Context

Ubiquitous Language is the shared terminology used by domain experts and developers within a Bounded Context.

The language should consistently express the concepts and operations of that context.

For example, the Sales context may use:

* Customer.
* Shopping Cart.
* Order.
* Discount.
* Checkout.

The Accounting context may use:

* Account.
* Invoice.
* Payment.
* Refund.
* Outstanding Balance.

A term should have a clear meaning within its context.

The same word can legitimately have different meanings in different contexts.

# 🗁 Bounded Context vs Subdomain

Bounded Context and Subdomain are related but different concepts.

A Subdomain represents a problem area within the business domain.

A Bounded Context represents the boundary of a particular domain model used to solve a problem.

| Aspect | Subdomain | Bounded Context |
|---|---|---|
| Focus | Business problem | Domain model boundary |
| Perspective | Business analysis | Software modeling |
| Purpose | Understand business capabilities | Maintain model consistency |
| Example | Inventory Management | Inventory Context |

A Subdomain belongs to the business problem space.

A Bounded Context belongs to the solution design.

They often correspond closely, but a single subdomain may contain multiple bounded contexts, and the boundaries do not have to match exactly.

# 🗁 Core, Supporting, and Generic Subdomains

Domain-Driven Design commonly classifies subdomains into three categories.

**Core Subdomain**

Contains the business capabilities that provide the organization's primary competitive advantage.

Example:

* A custom pricing engine for an online marketplace.

**Supporting Subdomain**

Provides important business capabilities but does not represent the primary competitive advantage.

Example:

* Internal order administration.

**Generic Subdomain**

Provides common capabilities that are not unique to the business.

Example:

* Authentication.
* Email delivery.
* Standard document generation.

This classification helps teams decide where specialized modeling and development effort should be concentrated.

# 🗁 Bounded Context Boundaries

A Bounded Context should have clear boundaries based on business responsibilities.

Useful boundary considerations include:

* Business capabilities.
* Ownership of domain rules.
* Distinct terminology.
* Data ownership.
* Team responsibilities.
* Change frequency.
* Integration requirements.

A context should not be created merely because two classes belong to different folders or database tables.

The boundary should reflect meaningful business separation.

# 🗁 Context Map

A Context Map describes the relationships and integrations between Bounded Contexts.

It provides an overview of how independent domain models communicate and depend on one another.

For example:

```mermaid
flowchart LR
    A[Sales Context] --> B[Inventory Context]
    A --> C[Accounting Context]
    A --> D[Shipping Context]

    B --> D
    C --> A
```

A Context Map helps identify:

* Context ownership.
* Integration dependencies.
* Communication directions.
* Model translation requirements.
* Potential coupling between contexts.

A Context Map is a conceptual representation of relationships, not necessarily a deployment diagram.

# 🗁 Communication Between Bounded Contexts

Bounded Contexts must communicate when business workflows cross their boundaries.

Common communication mechanisms include:

**Synchronous APIs**

One context requests information or an operation from another context through an API.

**Asynchronous Messaging**

A context publishes messages that other contexts process independently.

**Integration Events**

A context publishes business events that communicate important changes to external contexts.

**Data Transfer Objects**

A context exposes explicitly defined data structures rather than exposing its internal domain objects.

Example:

```typescript
interface InventoryReservationRequest {
  orderId: string;
  productId: string;
  quantity: number;
}
```

The Sales context can request inventory reservation without directly accessing Inventory's internal aggregate model.

# 🗁 Anti-Corruption Layer

An Anti-Corruption Layer (ACL) protects one Bounded Context's domain model from the external model of another system or context.

It translates external concepts into the receiving context's own terminology and structures.

For example, an external shipping provider may return:

```typescript
interface ExternalShippingResponse {
  shipment_code: string;
  delivery_state: string;
  estimated_delivery_date: string;
}
```

The Shipping context may translate that response into its own model:

```typescript
interface ShipmentStatus {
  trackingNumber: string;
  status: DeliveryStatus;
  estimatedDelivery: Date;
}
```

The translation layer prevents external data structures from spreading throughout the domain model.

# 🗁 Shared Kernel

A Shared Kernel is a small part of the domain model that two or more Bounded Contexts intentionally share.

It may contain:

* Common Value Objects.
* Shared domain concepts.
* Carefully controlled model definitions.

A Shared Kernel requires coordination between the teams that own the participating contexts.

Changes to shared components can affect multiple contexts, so its scope should remain small.

# 🗁 Customer-Supplier Relationship

In a Customer-Supplier relationship, one Bounded Context provides capabilities or data to another.

The supplier provides the required functionality.

The customer communicates its requirements and depends on the supplier's services or contracts.

For example:

* Sales is the customer.
* Inventory is the supplier.
* Sales requests stock availability and reservations from Inventory.

This relationship requires clear contracts and communication about changes.

# 🗁 Separate Ways

Separate Ways describes a situation where two Bounded Contexts have no meaningful need to integrate.

Instead of forcing integration, each context implements its own solution.

For example, an internal reporting module may maintain its own simplified customer information rather than depending on the full Customer Support domain model.

This approach can reduce unnecessary coupling.

However, duplicated functionality and data should be evaluated against actual business requirements.

# 🗁 Open Host Service

An Open Host Service provides a well-defined protocol or interface through which other contexts can access a Bounded Context's capabilities.

For example, an Inventory context may expose a stable API for:

* Checking product availability.
* Reserving inventory.
* Releasing reservations.

The interface acts as a public integration contract.

# 🗁 Published Language

A Published Language is a shared, explicitly defined language used for communication between Bounded Contexts.

It may be represented through:

* API schemas.
* Event schemas.
* Message contracts.
* Standardized data formats.

For example, an organization may define a versioned `OrderPlaced` event schema for use by Sales, Inventory, and Shipping.

A Published Language reduces ambiguity and provides a stable integration contract.

# 🗁 Bounded Contexts in a Modular Monolith

Bounded Contexts can be implemented within a single deployable application.

Each context can have its own:

* Domain model.
* Application services.
* Repository interfaces.
* Infrastructure implementations.
* Business rules.

```mermaid
flowchart TD
    A[Modular Monolith]

    A --> B[Sales Module]
    A --> C[Inventory Module]
    A --> D[Accounting Module]

    B --> E[Sales Domain Model]
    C --> F[Inventory Domain Model]
    D --> G[Accounting Domain Model]
```

A modular monolith can preserve strong domain boundaries without introducing distributed-system complexity.

Communication may happen through explicit module interfaces or internal application contracts.

# 🗁 Bounded Contexts in Microservices

Bounded Contexts can also guide microservice boundaries.

A microservice may implement one Bounded Context or a carefully defined part of one.

For example:

```mermaid
flowchart TD
    A[Business Domain]

    A --> B[Sales Service]
    A --> C[Inventory Service]
    A --> D[Shipping Service]
    A --> E[Accounting Service]

    B <--> C
    B <--> D
    B <--> E
```

This is a possible architectural mapping, not a rule that every Bounded Context must become a separate microservice.

A Bounded Context can remain inside a modular monolith when independent deployment is not required.

# 🗁 Database Ownership Across Contexts

Each Bounded Context should own its domain data and control how other contexts access it.

For example:

| Context | Data Ownership |
|---|---|
| Sales | Orders and sales records |
| Inventory | Stock and reservations |
| Shipping | Shipments and delivery status |
| Accounting | Invoices and financial records |

A shared database server is possible, but direct access to another context's private tables can undermine domain boundaries.

Other contexts should use explicit interfaces, APIs, or integration events.

# 🗁 Identifying Bounded Contexts

A practical approach to identifying Bounded Contexts includes:

**Understand the Business Domain**

Identify business capabilities, processes, and organizational responsibilities.

**Discover Domain Terminology**

Find terms that have different meanings across teams or business functions.

**Identify Business Rules**

Determine which rules belong together and which must remain independent.

**Identify Model Boundaries**

Group concepts that share consistent meanings and responsibilities.

**Define Ownership**

Establish which context owns each model and its data.

**Define Integration Relationships**

Identify how contexts communicate and what contracts they require.

**Validate With Domain Experts**

Review the boundaries with people who understand the business processes.

# 🗁 Common Bounded Context Mistakes

* Creating one universal domain model for the entire organization.
* Treating every database table as a separate Bounded Context.
* Assuming every Bounded Context must become a microservice.
* Sharing internal domain entities between unrelated contexts.
* Allowing direct access to another context's private database.
* Using inconsistent terminology within a context.
* Creating too many small contexts without meaningful business boundaries.
* Creating overly large contexts that combine unrelated responsibilities.
* Ignoring integration contracts and ownership.
* Sharing too much code through a Shared Kernel.

# 🗁 Best Practices

* Define boundaries around business responsibilities.
* Maintain consistent Ubiquitous Language within each context.
* Give every context clear ownership of its domain model.
* Separate models that have different meanings.
* Use explicit contracts for communication.
* Introduce translation layers when external models differ.
* Avoid unnecessary sharing of domain entities.
* Keep Shared Kernels small and controlled.
* Use Context Maps to understand dependencies.
* Consider modular monoliths before introducing distributed deployment complexity.
* Review boundaries as business requirements evolve.

# 🗁 Summary

A Bounded Context defines the boundary within which a domain model and its terminology have a consistent meaning.

It allows complex business domains to be divided into manageable, independently modeled areas.

Each context owns its business rules and domain model while communicating with other contexts through explicit contracts.

Bounded Contexts are fundamental to strategic Domain-Driven Design and provide a strong foundation for modular monoliths and microservices.
