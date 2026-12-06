# Context Mapping

Context Mapping is a strategic Domain-Driven Design (DDD) technique used to describe relationships and integration patterns between different Bounded Contexts.

It provides a high-level view of how independent domain models interact, depend on one another, and exchange information.

In a complex system, multiple Bounded Contexts may need to collaborate to support business workflows.

Context Mapping makes these relationships explicit so teams can understand dependencies, manage integration boundaries, and reduce unwanted coupling.

# 🗁 What Is Context Mapping?

Context Mapping is the process of identifying and documenting relationships between Bounded Contexts.

A Context Map describes:

* The Bounded Contexts within a system.
* The relationships between those contexts.
* The direction of dependencies.
* The communication mechanisms.
* The ownership of domain models.
* The integration patterns used between contexts.

For example, an e-commerce platform may contain Sales, Inventory, Shipping, and Accounting contexts.

Sales may depend on Inventory to reserve products, while Shipping depends on Sales to receive shipment requests.

A Context Map makes these relationships visible.

# 🗁 Purpose of Context Mapping

Context Mapping helps teams understand the strategic structure of a domain-driven system.

Its primary purposes include:

* Visualizing relationships between Bounded Contexts.
* Identifying upstream and downstream dependencies.
* Defining integration boundaries.
* Managing model translation.
* Reducing accidental coupling.
* Supporting team communication.
* Identifying architectural risks.
* Guiding modular monolith and microservice design.

# 🗁 Context Map Structure

A Context Map usually contains multiple Bounded Contexts connected by relationships.

Each context represents an independent domain model boundary.

Connections describe how contexts interact.

```mermaid id="x8v4k2"
flowchart LR
    A[Sales Context] --> B[Inventory Context]
    A --> C[Accounting Context]
    B --> D[Shipping Context]
    C --> A
```

This diagram illustrates possible dependencies between business contexts.

A real Context Map should also document the relationship type and relevant integration contract.

# 🗁 Upstream and Downstream Contexts

Upstream and Downstream describe the direction of influence between two Bounded Contexts.

**Upstream Context**

The context that provides a capability, model, or service used by another context.

**Downstream Context**

The context that consumes or depends on the upstream context.

For example:

```mermaid id="6w7h4s"
flowchart LR
    A[Inventory Context] --> B[Sales Context]

    A --- C[Upstream]
    B --- D[Downstream]
```

In this example:

* Inventory provides product availability information.
* Sales consumes that information.
* Inventory is upstream.
* Sales is downstream.

The direction of the relationship should be based on actual dependency and influence, not simply on the direction of an arrow in a diagram.

# 🗁 Shared Kernel

A Shared Kernel is a small, intentionally shared part of the domain model used by multiple Bounded Contexts.

It may contain:

* Shared Value Objects.
* Common domain definitions.
* Carefully selected business concepts.
* Shared model contracts.

For example, Sales and Accounting may share a common definition of a currency value.

```mermaid id="8p4h6x"
flowchart TD
    A[Sales Context] --> C[Shared Kernel]
    B[Accounting Context] --> C
    C --> D[Shared Domain Concepts]
```

Both contexts depend on the shared model.

Changes to the Shared Kernel require coordination because they may affect every participating context.

Use this pattern carefully and keep the shared model small.

# 🗁 Customer-Supplier Relationship

A Customer-Supplier relationship describes a collaboration in which an upstream context provides capabilities to a downstream context.

The downstream context communicates its requirements to the upstream context.

The upstream context considers those requirements when evolving its services or interfaces.

For example:

* Inventory provides availability and reservation capabilities.
* Sales consumes those capabilities.
* Sales communicates the information and operations it requires.

```mermaid id="f3x7qd"
flowchart LR
    A[Inventory Supplier] --> B[Sales Customer]
    B --> C[Requirements]
    C --> A
```

This relationship encourages collaboration between teams while maintaining separate domain models.

# 🗁 Conformist

The Conformist pattern occurs when a downstream context adopts the upstream context's model or interface without introducing an independent translation layer.

The downstream team accepts the upstream model because it has limited influence over its design.

For example, an internal reporting context may consume a third-party billing API using the provider's existing data structures.

Advantages:

* Simple integration.
* Less translation code.
* Faster initial implementation.

Disadvantages:

* Strong dependency on the upstream model.
* Limited control over model evolution.
* External terminology may spread into the downstream domain.

Conformity can be practical when the cost of building an independent model is greater than the integration risk.

# 🗁 Anti-Corruption Layer

An Anti-Corruption Layer (ACL) protects a Bounded Context from an external model that does not match its own domain language.

It translates external requests, responses, and data structures into the receiving context's model.

For example, an external payment provider may return:

```typescript
interface ExternalPaymentResponse {
  transaction_reference: string;
  payment_state: string;
  amount_minor_units: number;
}
```

The application can translate this into its own domain representation:

```typescript
interface PaymentResult {
  transactionId: string;
  status: PaymentStatus;
  amount: Money;
}
```

```mermaid id="h8p5sv"
flowchart LR
    A[External Payment Context] --> B[Anti-Corruption Layer]
    B --> C[Internal Payment Context]
```

An ACL is useful when external models are inconsistent with internal domain concepts or when external changes should not directly affect the domain model.

# 🗁 Separate Ways

Separate Ways describes a relationship in which two contexts have no meaningful requirement to integrate.

Each context develops and maintains its own solution.

For example, an internal analytics context may maintain a simplified representation of product information instead of depending on the complete Sales product model.

Advantages:

* Independent development.
* Reduced integration complexity.
* Less coordination between teams.

Disadvantages:

* Possible duplication of functionality.
* Separate data maintenance.
* Potential inconsistency between independently maintained representations.

Separate Ways is appropriate when integration provides little business value.

# 🗁 Open Host Service

An Open Host Service (OHS) is a well-defined interface through which a Bounded Context provides services to other contexts.

The upstream context exposes a stable integration contract.

For example, an Inventory context may provide:

```typescript
interface InventoryApi {
  checkAvailability(
    productId: string
  ): Promise<number>;

  reserve(
    productId: string,
    quantity: number
  ): Promise<ReservationResult>;
}
```

Other contexts can use these operations without accessing Inventory's internal domain model.

Advantages:

* Explicit integration boundaries.
* Consistent access to capabilities.
* Reduced direct dependency on internal implementation.
* Easier integration with multiple consumers.

# 🗁 Published Language

A Published Language is a standardized communication model shared by multiple Bounded Contexts.

It provides a documented format for exchanging information.

Common representations include:

* API schemas.
* JSON message contracts.
* Event schemas.
* Protocol definitions.
* Standardized business data formats.

For example:

```typescript
interface OrderPlacedIntegrationEvent {
  eventId: string;
  orderId: string;
  customerId: string;
  totalAmount: number;
  currency: string;
  occurredAt: string;
}
```

The event schema defines how the Sales context communicates an order placement to other contexts.

A Published Language should be explicit, documented, and versioned when necessary.

# 🗁 Anticorruption and Translation Boundaries

An Anti-Corruption Layer and a Published Language solve different problems.

| Aspect | Anti-Corruption Layer | Published Language |
|---|---|---|
| Main purpose | Protect the internal model | Standardize communication |
| Location | Translation boundary | Integration contract |
| Responsibility | Translate external concepts | Define shared message structures |
| Benefit | Model independence | Consistent communication |

They can be used together.

A context may consume a Published Language through an ACL that translates external data into its internal domain model.

# 🗁 Context Mapping Relationships Overview

The following table summarizes common strategic relationship patterns.

| Pattern | Main Idea | Typical Situation |
|---|---|---|
| Shared Kernel | Share a small domain model | Closely collaborating teams |
| Customer-Supplier | Upstream serves downstream | Business capability dependency |
| Conformist | Downstream adopts upstream model | Limited influence over supplier |
| Anti-Corruption Layer | Translate external models | Protecting an independent domain |
| Separate Ways | Avoid integration | No meaningful collaboration need |
| Open Host Service | Provide a stable service interface | Multiple downstream consumers |
| Published Language | Share a communication format | Cross-context integration |

These patterns describe different integration and collaboration strategies. They are not mutually exclusive in every architecture.

# 🗁 Context Mapping Example: E-Commerce

Consider an e-commerce platform with four Bounded Contexts:

* Sales.
* Inventory.
* Shipping.
* Accounting.

Possible relationships:

**Sales and Inventory**

Sales acts as the downstream customer of Inventory's availability and reservation capabilities.

**Sales and Accounting**

Accounting provides payment and financial information through explicit interfaces or events.

**Sales and Shipping**

Sales sends shipment requests to Shipping through a published integration contract.

**Inventory and Shipping**

Inventory communicates fulfillment readiness to Shipping.

```mermaid id="9r5m2c"
flowchart TD
    A[Sales Context]
    B[Inventory Context]
    C[Shipping Context]
    D[Accounting Context]

    A -->|Reservation Request| B
    B -->|Fulfillment Information| C
    A -->|Shipment Request| C
    A -->|Financial Information| D

    C -->|Delivery Status| A
    D -->|Payment Status| A
```

The actual relationship patterns should be documented separately for each connection.

# 🗁 Context Mapping and Team Organization

Context Mapping is also useful for understanding organizational responsibilities.

Each Bounded Context should have clear ownership.

For example:

| Team | Context | Responsibility |
|---|---|---|
| Sales Team | Sales | Orders and pricing |
| Warehouse Team | Inventory | Stock and reservations |
| Logistics Team | Shipping | Delivery and tracking |
| Finance Team | Accounting | Invoices and payments |

Clear ownership reduces conflicts over domain models and helps teams evolve their contexts independently.

However, organizational structure should not be the only factor used to define context boundaries.

Business capabilities and model consistency remain important considerations.

# 🗁 Context Mapping in a Modular Monolith

A modular monolith can use Context Mapping to define dependencies between internal modules.

Each module maintains its own domain model and communicates through explicit interfaces.

```mermaid id="j4t9pv"
flowchart TD
    A[Application]

    A --> B[Sales Module]
    A --> C[Inventory Module]
    A --> D[Accounting Module]

    B -->|Module Interface| C
    B -->|Module Interface| D
```

This approach establishes logical boundaries without requiring network communication between modules.

It also helps prepare the architecture for possible future service extraction.

# 🗁 Context Mapping in Microservices

In a microservices architecture, Context Mapping helps define service integration relationships.

Each service can own its domain model and communicate through APIs or asynchronous messages.

```mermaid id="s8x3nf"
flowchart LR
    A[Sales Service] -->|API| B[Inventory Service]
    A -->|Event| C[Accounting Service]
    B -->|Event| D[Shipping Service]
    D -->|Event| A
```

The diagram shows possible communication mechanisms.

A real implementation must also account for service ownership, failure handling, contract compatibility, and data consistency.

# 🗁 Creating a Context Map

A practical Context Mapping process includes the following steps.

**Identify Bounded Contexts**

List the distinct domain models and their business responsibilities.

**Identify Dependencies**

Determine which contexts consume capabilities or information from other contexts.

**Determine Relationship Types**

Identify whether contexts use a Shared Kernel, Customer-Supplier relationship, Conformist approach, ACL, or another pattern.

**Define Integration Contracts**

Document the APIs, messages, events, and data structures exchanged between contexts.

**Assign Ownership**

Identify the teams responsible for each context and integration boundary.

**Document Risks**

Identify tight coupling, shared data dependencies, unstable contracts, and ownership conflicts.

**Review Continuously**

Update the Context Map as business requirements and system architecture evolve.

# 🗁 Common Context Mapping Mistakes

* Creating Context Maps without understanding actual business dependencies.
* Assuming every context must communicate with every other context.
* Treating a Context Map as a deployment diagram.
* Sharing entire domain models through a Shared Kernel.
* Allowing external models to spread throughout internal domains.
* Ignoring upstream and downstream responsibilities.
* Using direct database access as an integration mechanism.
* Creating unnecessary synchronous dependencies.
* Failing to document integration contracts.
* Ignoring team ownership and coordination.
* Treating all context relationships as permanent.

# 🗁 Best Practices

* Keep Context Maps aligned with actual business responsibilities.
* Clearly identify upstream and downstream contexts.
* Choose relationship patterns based on business and technical needs.
* Protect domain models with translation boundaries when necessary.
* Use explicit and stable integration contracts.
* Keep Shared Kernels small.
* Avoid unnecessary integration between independent contexts.
* Document data ownership and communication mechanisms.
* Review context relationships when organizational or business requirements change.
* Use Context Mapping to guide architecture rather than dictate deployment choices.

# 🗁 Summary

Context Mapping describes the relationships between Bounded Contexts and explains how their independent domain models collaborate.

It identifies upstream and downstream dependencies, integration contracts, and strategic relationship patterns.

Patterns such as Shared Kernel, Customer-Supplier, Conformist, Anti-Corruption Layer, Open Host Service, Published Language, and Separate Ways help teams choose appropriate integration strategies.

A well-maintained Context Map improves architectural clarity, reduces unwanted coupling, and supports the evolution of complex software systems.
