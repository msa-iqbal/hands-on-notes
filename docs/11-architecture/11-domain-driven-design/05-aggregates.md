# Aggregates

An Aggregate is a fundamental building block of Domain-Driven Design (DDD) that groups related domain objects into a consistency boundary.

It ensures that business rules and invariants are maintained when multiple objects participate in a single business operation.

An aggregate is accessed through a designated object called the Aggregate Root, which controls changes to the objects inside the aggregate.

# 🗁 What Is an Aggregate?

An aggregate is a cluster of related entities and value objects treated as one unit for consistency and business rule enforcement.

Instead of allowing external components to modify every object independently, an aggregate provides a controlled interface through which changes are performed.

For example, an e-commerce order may contain:

* Order.
* Order Items.
* Shipping Address.
* Order Status.
* Order-level business rules.

These objects work together to represent one business concept: an order.

```mermaid
flowchart TD
    A[Order Aggregate] --> B[Order Root]
    B --> C[Order Items]
    B --> D[Shipping Address]
    B --> E[Order Status]
```

The aggregate protects the consistency of its internal objects.

# 🗁 Why Aggregates Are Important

Without aggregates, different application components may modify related objects independently.

This can produce invalid business states.

For example:

* An order may be confirmed without items.
* An order item may be added after cancellation.
* A payment may be associated with an invalid order.
* An inventory reservation may exceed available stock.

Aggregates provide a boundary for enforcing rules that must remain consistent during a business operation.

Their main benefits include:

* Controlled state changes.
* Consistent business rules.
* Encapsulated domain behavior.
* Clear ownership of related objects.
* Reduced accidental coupling.
* Well-defined transactional boundaries.

# 🗁 Aggregate Root

An Aggregate Root is the primary entity through which external objects interact with an aggregate.

It is responsible for:

* Protecting aggregate invariants.
* Controlling access to internal objects.
* Validating business operations.
* Managing state transitions.
* Maintaining consistency within the aggregate.

For example, an `Order` can be the aggregate root, while `OrderItem` objects belong to it.

External application components should call methods on `Order` instead of modifying its order items directly.

```mermaid
classDiagram
    class Order {
        +orderId
        +status
        +addItem()
        +removeItem()
        +confirm()
        +calculateTotal()
    }

    class OrderItem {
        +productId
        +quantity
        +unitPrice
        +calculateSubtotal()
    }

    Order "1" *-- "1..*" OrderItem
```

The composition relationship indicates that order items belong to the order aggregate.

# 🗁 Aggregate Boundary

An aggregate boundary defines which objects belong to the same consistency unit.

Objects inside the boundary are governed by the aggregate root.

Objects outside the boundary should not directly modify internal aggregate objects.

For example:

```mermaid
flowchart TD
    subgraph OrderAggregate["Order Aggregate"]
        A[Order Root]
        B[Order Item]
        C[Order Item]
        D[Shipping Address]
        A --> B
        A --> C
        A --> D
    end

    E[Customer Aggregate]
    F[Payment Aggregate]

    E -.->|Order Reference| A
    F -.->|Order Reference| A
```

The customer and payment are separate aggregates in this example.

The relationships between aggregates should generally use references rather than direct ownership of their internal objects.

# 🗁 Aggregate Invariants

An invariant is a business condition that must always remain true within the aggregate.

The aggregate root is responsible for protecting its invariants.

Consider an order aggregate.

Possible invariants include:

* An order must contain at least one item before confirmation.
* An order item must have a positive quantity.
* An item price cannot be negative.
* A cancelled order cannot accept new items.
* A confirmed order cannot be modified through ordinary draft-order operations.

These rules should be enforced by aggregate operations.

Example:

```typescript
class Order {
  private readonly items: OrderItem[] = [];
  private status: "draft" | "confirmed" | "cancelled" = "draft";

  addItem(item: OrderItem): void {
    if (this.status !== "draft") {
      throw new Error("Only draft orders can be modified.");
    }

    this.items.push(item);
  }

  confirm(): void {
    if (this.status !== "draft") {
      throw new Error("Only draft orders can be confirmed.");
    }

    if (this.items.length === 0) {
      throw new Error("An order must contain at least one item.");
    }

    this.status = "confirmed";
  }

  getStatus(): string {
    return this.status;
  }
}
```

The aggregate root prevents invalid operations from changing the aggregate state.

# 🗁 Entity and Aggregate

An entity represents an object with a distinct identity.

An aggregate groups related entities and value objects into a consistency boundary.

An entity does not automatically become an aggregate root.

| Aspect | Entity | Aggregate |
|---|---|---|
| Meaning | Object with identity | Consistency boundary containing related objects |
| Scope | Individual domain object | Group of domain objects |
| Responsibility | Maintain its own state and behavior | Maintain aggregate-wide invariants |
| Access | Depends on its aggregate membership | Accessed through its root |
| Example | Order Item | Order Aggregate |

An aggregate contains one aggregate root and may contain additional entities and value objects.

# 🗁 Aggregate vs Aggregate Root

These terms are related but not interchangeable.

**Aggregate**

The entire group of related objects within the consistency boundary.

**Aggregate Root**

The designated entity that controls access to the aggregate.

For example:

* Aggregate: Order, Order Items, Shipping Address.
* Aggregate Root: Order.

The root provides the public interface for operations involving the aggregate.

# 🗁 Designing Aggregate Boundaries

Aggregate design is one of the most important decisions in DDD.

An aggregate should be designed around business consistency requirements, not merely around database relationships.

Consider these questions:

* Which objects must remain consistent together?
* Which business rules involve multiple objects?
* Which operations must be atomic?
* Which objects have independent lifecycles?
* Which data can be updated independently?
* How frequently will the aggregate be modified?

A good aggregate boundary protects important invariants without creating unnecessarily large objects.

# 🗁 Small Aggregates

Small aggregates are generally easier to maintain and scale.

They reduce:

* Memory consumption.
* Unnecessary object loading.
* Lock contention.
* Transaction complexity.
* Coupling between domain objects.

For example, an order aggregate may contain its order items but reference a customer by ID instead of embedding the entire customer object.

This avoids loading and modifying unrelated customer information during an order operation.

# 🗁 Aggregate References

Aggregates should generally reference other aggregates through their identities.

For example, an order may store:

* `customerId`
* `paymentId`
* `shippingAddressId`, if the address is independently managed

It should not automatically contain complete copies of every related aggregate.

```typescript
class Order {
  constructor(
    public readonly id: string,
    public readonly customerId: string,
    private paymentId?: string
  ) {}

  assignPayment(paymentId: string): void {
    if (!paymentId.trim()) {
      throw new Error("Payment ID is required.");
    }

    this.paymentId = paymentId;
  }
}
```

This reduces direct dependencies between aggregate boundaries.

A reference by ID does not prevent an application service from loading another aggregate when a business operation requires it.

# 🗁 Transactions and Aggregates

An aggregate defines a logical consistency boundary.

In many DDD implementations, changes to one aggregate are persisted within a single database transaction.

For example, confirming an order may involve:

1. Validating order items.
2. Calculating the total.
3. Changing the order status.
4. Persisting the updated order.

These changes should be committed consistently.

```mermaid
sequenceDiagram
    participant App as Application Service
    participant Order as Order Aggregate
    participant DB as Database

    App->>DB: Begin Transaction
    App->>Order: Confirm Order
    Order->>Order: Validate Invariants
    Order-->>App: Confirmation Result
    App->>DB: Save Aggregate
    App->>DB: Commit Transaction
```

An aggregate does not necessarily require one physical database table. Its persistence representation may span multiple tables or documents.

# 🗁 Cross-Aggregate Consistency

Sometimes a business operation involves multiple aggregates.

For example, placing an order may involve:

* Order Aggregate.
* Inventory Aggregate.
* Payment Aggregate.

These aggregates may have separate consistency boundaries.

A single database transaction may not always be appropriate, especially when aggregates belong to different services or databases.

Common approaches include:

* Application service orchestration.
* Domain events.
* Eventual consistency.
* Saga patterns.
* Process managers.

The appropriate strategy depends on the consistency requirements and architecture.

```mermaid
flowchart TD
    A[Place Order] --> B[Order Aggregate]
    B --> C[Order Placed Event]
    C --> D[Inventory Aggregate]
    D --> E[Stock Reserved Event]
    E --> F[Payment Aggregate]
    F --> G[Payment Completed Event]
```

This is a simplified event-driven workflow. Each aggregate protects its own invariants while the overall business process coordinates changes across boundaries.

# 🗁 Aggregate Design Example

Consider a shopping cart.

A shopping cart aggregate may contain:

* Cart Root.
* Cart Items.
* Cart Status.

Its business rules may include:

* A cart cannot contain a negative quantity.
* An inactive cart cannot accept new items.
* Adding an existing product updates its quantity.
* Removing a product must preserve cart consistency.

Example:

```typescript
type CartStatus = "active" | "checked-out" | "abandoned";

type CartItem = {
  productId: string;
  quantity: number;
  unitPrice: number;
};

class ShoppingCart {
  private readonly items = new Map<string, CartItem>();
  private status: CartStatus = "active";

  constructor(
    public readonly cartId: string,
    public readonly customerId: string
  ) {}

  addItem(item: CartItem): void {
    if (this.status !== "active") {
      throw new Error("Cart is not active.");
    }

    if (item.quantity <= 0 || item.unitPrice < 0) {
      throw new Error("Invalid cart item.");
    }

    const existing = this.items.get(item.productId);

    if (existing) {
      this.items.set(item.productId, {
        ...existing,
        quantity: existing.quantity + item.quantity
      });

      return;
    }

    this.items.set(item.productId, item);
  }

  removeItem(productId: string): void {
    if (this.status !== "active") {
      throw new Error("Cart is not active.");
    }

    this.items.delete(productId);
  }

  checkout(): void {
    if (this.status !== "active") {
      throw new Error("Cart cannot be checked out.");
    }

    if (this.items.size === 0) {
      throw new Error("Cannot checkout an empty cart.");
    }

    this.status = "checked-out";
  }

  getItems(): CartItem[] {
    return [...this.items.values()].map(item => ({ ...item }));
  }
}
```

This example demonstrates how an aggregate root manages its internal collection and enforces business rules.

A production implementation would also need to address pricing changes, inventory validation, concurrency, and persistence.

# 🗁 Aggregate Persistence

An aggregate is commonly loaded and saved as a consistency unit through a repository.

For example:

```typescript
interface OrderRepository {
  findById(id: string): Promise<Order | null>;

  save(order: Order): Promise<void>;
}
```

The repository hides persistence details from the application layer.

The infrastructure implementation may store the aggregate using:

* Multiple relational tables.
* A single document.
* Several documents with transactional support.
* An event store.

The aggregate's domain boundary should remain independent of the persistence strategy.

# 🗁 Concurrency and Aggregate Consistency

When multiple users modify the same aggregate simultaneously, concurrent updates may cause conflicts.

For example:

* Two users update the same shopping cart.
* Two operations attempt to reserve the last available item.
* Two requests attempt to confirm the same order.

Common concurrency-control strategies include:

**Optimistic Concurrency Control**

Detects conflicting updates using a version number or similar mechanism.

**Pessimistic Locking**

Locks relevant data while an operation is being performed.

Example of optimistic concurrency using a version column:

```sql
UPDATE orders
SET status = 'confirmed',
    version = version + 1
WHERE id = 'ORDER-1001'
  AND version = 3;
```

If no row is updated, another operation may have modified the order first.

Concurrency control is essential for maintaining aggregate consistency under concurrent workloads.

# 🗁 Aggregate Design Mistakes

* Creating unnecessarily large aggregates.
* Treating every entity as an aggregate root.
* Allowing external code to modify internal entities directly.
* Using database relationships as the only basis for aggregate boundaries.
* Including unrelated objects in one aggregate.
* Requiring every cross-aggregate operation to run in one transaction.
* Ignoring concurrent modifications.
* Loading entire aggregate graphs for simple operations.
* Exposing mutable internal collections.
* Placing business rules outside the aggregate root.

# 🗁 Best Practices

* Design aggregates around business invariants.
* Keep aggregate boundaries as small as practical.
* Use one clear aggregate root per aggregate.
* Protect internal entities and collections.
* Reference other aggregates by identity.
* Use transactions to persist aggregate changes consistently.
* Apply optimistic concurrency where appropriate.
* Use domain events for communication between aggregates when suitable.
* Avoid unnecessary cross-aggregate dependencies.
* Test aggregate behavior and invariant enforcement.

# 🗁 Summary

An aggregate is a consistency boundary containing related entities and value objects.

The aggregate root controls access to its internal objects and protects the business invariants of the entire aggregate.

Good aggregate design focuses on business consistency rather than simply grouping database tables or related objects.

Small, well-defined aggregates help maintain domain integrity, reduce coupling, and support scalable application architectures.
