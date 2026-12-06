# Observer Pattern

The **Observer Pattern** is a behavioral design pattern that defines a one-to-many dependency between objects. When one object changes its state, all registered dependent objects are notified automatically.

The object being observed is called the **Subject** or **Publisher**, while the objects receiving notifications are called **Observers** or **Subscribers**.

The pattern allows objects to communicate without requiring the subject to know the concrete implementations of its observers.

# 🗁 Intent

Define a one-to-many dependency between objects so that when one object changes state, all its dependents are notified and updated automatically.

# 🗁 The Problem

Consider an e-commerce application where customers can subscribe to product availability notifications.

When a product becomes available, the application needs to notify:

* Customers who subscribed to the product.
* Inventory monitoring services.
* Analytics systems.
* Notification services.
* Other interested application components.

A tightly coupled implementation might directly call every dependent service:

```typescript
class Product {
  updateStock(quantity: number): void {
    // Update inventory.

    // Directly notify every dependent service.
    // EmailService.notify();
    // SmsService.notify();
    // AnalyticsService.track();
    // InventoryDashboard.refresh();
  }
}
```

This approach creates several problems:

* The product class depends on multiple unrelated services.
* Adding a new notification destination requires modifying the product.
* Removing a dependent service affects the subject.
* Testing becomes more complicated.
* Communication logic becomes tightly coupled.

# 🗁 Solution

Introduce a common observer interface and allow observers to subscribe to a subject.

When the subject changes, it notifies all registered observers.

The subject only knows the observer interface, not the concrete observer implementations.

Each observer independently decides how to react to the notification.

# 🗁 Structure

The Observer Pattern contains four primary participants:

* **Subject:** Maintains observers and manages subscriptions.
* **Observer:** Defines the notification interface.
* **Concrete Subject:** Maintains the state being observed and sends notifications when appropriate.
* **Concrete Observer:** Implements the notification behavior.

# 🗁 Class Diagram

```mermaid
classDiagram
    class Subject {
        <<interface>>
        +subscribe(observer)
        +unsubscribe(observer)
        +notify()
    }

    class Observer {
        <<interface>>
        +update(data)
    }

    class Product {
        -observers: Observer[]
        -stock: number
        +subscribe(observer)
        +unsubscribe(observer)
        +notify()
        +updateStock(quantity)
    }

    class EmailObserver {
        +update(data)
    }

    class AnalyticsObserver {
        +update(data)
    }

    class DashboardObserver {
        +update(data)
    }

    Subject <|.. Product
    Observer <|.. EmailObserver
    Observer <|.. AnalyticsObserver
    Observer <|.. DashboardObserver
    Product o--> Observer : notifies
```

# 🗁 Execution Flow

```mermaid
sequenceDiagram
    participant Customer
    participant Product as ProductSubject
    participant Email as EmailObserver
    participant Analytics as AnalyticsObserver
    participant Dashboard as DashboardObserver

    Customer->>Product: subscribe(Email)
    Customer->>Product: subscribe(Analytics)
    Customer->>Product: subscribe(Dashboard)

    Product->>Product: updateStock(10)
    Product->>Product: notify()

    Product->>Email: update(stockData)
    Email-->>Product: Completed

    Product->>Analytics: update(stockData)
    Analytics-->>Product: Completed

    Product->>Dashboard: update(stockData)
    Dashboard-->>Product: Completed
```

# 🗁 TypeScript Implementation

Consider a product inventory system that notifies observers when stock becomes available.

**Observer interface**

```typescript
interface Observer<T> {
  update(data: T): void;
}
```

**Subject interface**

```typescript
interface Subject<T> {
  subscribe(observer: Observer<T>): void;

  unsubscribe(observer: Observer<T>): void;

  notify(data: T): void;
}
```

**Concrete subject**

```typescript
interface StockUpdate {
  productId: string;
  quantity: number;
}

class Product implements Subject<StockUpdate> {
  private readonly observers = new Set<
    Observer<StockUpdate>
  >();

  constructor(
    private readonly productId: string,
    private quantity: number
  ) {}

  subscribe(observer: Observer<StockUpdate>): void {
    this.observers.add(observer);
  }

  unsubscribe(observer: Observer<StockUpdate>): void {
    this.observers.delete(observer);
  }

  notify(data: StockUpdate): void {
    for (const observer of [...this.observers]) {
      observer.update(data);
    }
  }

  updateStock(quantity: number): void {
    if (quantity < 0) {
      throw new Error("Stock cannot be negative");
    }

    this.quantity = quantity;

    this.notify({
      productId: this.productId,
      quantity: this.quantity
    });
  }
}
```

**Concrete observers**

```typescript
class EmailObserver implements Observer<StockUpdate> {
  update(data: StockUpdate): void {
    console.log(
      `Email notification: Product ${data.productId} has ${data.quantity} items`
    );
  }
}

class AnalyticsObserver implements Observer<StockUpdate> {
  update(data: StockUpdate): void {
    console.log(
      `Analytics event: Product ${data.productId} stock updated`
    );
  }
}

class DashboardObserver implements Observer<StockUpdate> {
  update(data: StockUpdate): void {
    console.log(
      `Dashboard refreshed: ${data.quantity} items available`
    );
  }
}
```

**Client code**

```typescript
const product = new Product("P-101", 0);

const email = new EmailObserver();
const analytics = new AnalyticsObserver();
const dashboard = new DashboardObserver();

product.subscribe(email);
product.subscribe(analytics);
product.subscribe(dashboard);

product.updateStock(10);

// Remove an observer when it is no longer interested.
product.unsubscribe(analytics);

product.updateStock(20);
```

The first stock update notifies all three observers. After the analytics observer unsubscribes, subsequent updates no longer notify it.

# 🗁 Push and Pull Models

The Observer Pattern commonly supports two notification models.

**Push Model**

The subject sends the relevant data directly to observers.

```typescript
interface Observer<T> {
  update(data: T): void;
}
```

Advantages:

* Observers receive data immediately.
* No additional query is required.
* Notification handling is straightforward.

Disadvantages:

* The subject must determine which data to send.
* Observers may receive information they do not need.
* Changes to notification data can affect observers.

**Pull Model**

The subject notifies observers that something changed, and observers retrieve the required information from the subject.

```typescript
interface StockObserver {
  update(): void;
}

class StockSubject {
  private observers: StockObserver[] = [];

  private quantity = 0;

  subscribe(observer: StockObserver): void {
    this.observers.push(observer);
  }

  getQuantity(): number {
    return this.quantity;
  }

  updateStock(quantity: number): void {
    this.quantity = quantity;

    for (const observer of this.observers) {
      observer.update();
    }
  }
}
```

Advantages:

* Observers control which information they retrieve.
* The subject can expose a smaller notification interface.

Disadvantages:

* Observers may need additional method calls.
* Observers become dependent on the subject's query interface.

# 🗁 Observer Pattern in JavaScript

JavaScript applications frequently use event-driven communication.

A simple event emitter can implement the same publish-subscribe mechanism:

```javascript
class EventEmitter {
  constructor() {
    this.listeners = new Map();
  }

  on(event, callback) {
    if (!this.listeners.has(event)) {
      this.listeners.set(event, new Set());
    }

    this.listeners.get(event).add(callback);

    return () => {
      this.off(event, callback);
    };
  }

  off(event, callback) {
    this.listeners.get(event)?.delete(callback);
  }

  emit(event, data) {
    const listeners = this.listeners.get(event);

    if (!listeners) return;

    for (const listener of [...listeners]) {
      listener(data);
    }
  }
}

const events = new EventEmitter();

const unsubscribe = events.on(
  "user:created",
  (user) => {
    console.log("New user:", user);
  }
);

events.emit("user:created", {
  id: 1,
  name: "Alex"
});

unsubscribe();
```

The returned unsubscribe function makes it easy to remove a listener.

# 🗁 Observer Pattern in Frontend Development

The Observer Pattern is especially common in frontend applications.

**DOM events**

Browser event listeners observe events such as:

* Click.
* Input.
* Submit.
* Keydown.
* Scroll.
* Resize.

```javascript
const button = document.querySelector("button");

button?.addEventListener("click", () => {
  console.log("Button clicked");
});
```

**Reactive state management**

Reactive frameworks observe state changes and update dependent UI components.

**Form validation**

Multiple validation observers can react when form values change.

**Real-time interfaces**

Applications can notify components when WebSocket messages or server events arrive.

# 🗁 Observer vs Publish-Subscribe

These concepts are closely related but are not identical.

| Observer | Publish-Subscribe |
|---|---|
| Subject maintains observers directly | Publishers and subscribers communicate through a broker or event channel |
| Often uses direct object references | Often supports indirect communication |
| Commonly used within an application | Commonly used across modules, services, or distributed systems |
| Subject controls notifications | Messaging infrastructure manages routing and delivery |

An event emitter often resembles the Observer Pattern. A message broker such as a distributed event system provides a more decoupled publish-subscribe architecture.

# 🗁 Observer vs Other Patterns

| Pattern | Primary purpose |
|---|---|
| Observer | Notifies dependent objects about state changes |
| Mediator | Centralizes communication between objects |
| Event Bus | Provides a shared event communication mechanism |
| Chain of Responsibility | Passes requests through a sequence of handlers |
| Strategy | Encapsulates interchangeable algorithms |

Observer is useful when one subject has multiple interested dependents. Mediator is useful when multiple objects need coordinated communication through a central component.

# 🗁 Advantages

* Reduces direct coupling between subject and observers.
* Supports dynamic subscription and unsubscription.
* Makes it easy to introduce new observers.
* Encourages event-driven architecture.
* Separates state management from reaction logic.
* Supports one-to-many notifications.
* Improves extensibility and testability.

# 🗁 Disadvantages

* Notification order may become difficult to manage.
* Many observers can increase processing overhead.
* Memory leaks can occur when observers are not unsubscribed.
* Circular event dependencies can create complex behavior.
* Synchronous observers can block the subject.
* Error handling becomes important when one observer fails.
* Debugging event-driven execution can be challenging.

# 🗁 When to Use

Use the Observer Pattern when:

* Multiple objects depend on changes in another object.
* Notifications must be delivered automatically.
* Subscribers can be added or removed dynamically.
* You need event-driven communication.
* Components should react independently to shared events.
* You want to reduce direct dependencies between modules.

Avoid it when direct method calls are simpler or when the notification relationships become unnecessarily complicated.

# 🗁 Best Practices

* Define clear observer and subject interfaces.
* Provide explicit subscription and unsubscription methods.
* Prevent duplicate subscriptions when appropriate.
* Avoid retaining observers longer than necessary.
* Keep notification payloads small and well-defined.
* Define notification ordering requirements explicitly.
* Decide whether notifications are synchronous or asynchronous.
* Handle observer failures so one subscriber does not unintentionally prevent others from receiving updates.
* Avoid circular event dependencies.
* Use event names or typed event definitions consistently.
* Consider backpressure and delivery guarantees for high-volume event systems.

# 🗁 Error Handling and Asynchronous Observers

A synchronous observer can throw an exception while the subject is notifying subscribers.

If one failure should not prevent other observers from receiving notifications, isolate errors:

```typescript
function notifySafely<T>(
  observers: Observer<T>[],
  data: T
): void {
  for (const observer of [...observers]) {
    try {
      observer.update(data);
    } catch (error) {
      console.error("Observer failed:", error);
    }
  }
}
```

For asynchronous observers, define whether notification means that processing has started or that every subscriber has completed.

For example:

```typescript
interface AsyncObserver<T> {
  update(data: T): Promise<void>;
}

async function notifyAll<T>(
  observers: AsyncObserver<T>[],
  data: T
): Promise<void> {
  const results = await Promise.allSettled(
    observers.map(observer => observer.update(data))
  );

  for (const result of results) {
    if (result.status === "rejected") {
      console.error("Observer failed:", result.reason);
    }
  }
}
```

`Promise.allSettled()` waits for every observer operation to finish, regardless of individual failures.

For large-scale distributed systems, in-memory observers alone do not provide durable delivery. Message queues, persistent event logs, retries, and idempotent consumers may be required.

# 🗁 Testing Observer Implementations

Important test cases include:

**Subscription**

* Observers receive notifications after subscribing.
* Duplicate subscriptions behave as intended.
* Unsubscribed observers no longer receive notifications.

**Notification**

* All active observers receive the expected data.
* Notification occurs when the subject's relevant state changes.
* Observers receive consistent event payloads.

**Failure handling**

* One observer failure does not unexpectedly stop other notifications.
* Errors are logged or propagated according to the contract.
* Asynchronous failures are handled correctly.

**Lifecycle**

* Observers are removed when no longer needed.
* Repeated subscriptions and unsubscriptions do not leak resources.
* Components clean up event listeners when disposed.

# 🗁 Practical Exercise

Build a real-time order tracking system using the Observer Pattern.

Create a subject called `Order` with these states:

* `pending`
* `confirmed`
* `processing`
* `shipped`
* `delivered`
* `cancelled`

Implement the following observers:

* `CustomerNotificationObserver`: Notifies the customer.
* `AdminDashboardObserver`: Updates the administrative dashboard.
* `AnalyticsObserver`: Records order status changes.
* `InventoryObserver`: Reacts to relevant order transitions.

Requirements:

1. Allow observers to subscribe and unsubscribe.
2. Notify observers whenever the order status changes.
3. Include the order identifier and new status in notifications.
4. Prevent invalid state transitions.
5. Handle observer failures independently.
6. Write unit tests for subscription and notification behavior.

# 🗁 Knowledge Check

**What is the primary purpose of the Observer Pattern?**

To notify multiple dependent objects automatically when a subject changes state.

**What is a subject?**

The object that maintains observers and sends notifications.

**What is an observer?**

An object that subscribes to a subject and reacts to its notifications.

**What is the difference between push and pull models?**

Push sends data directly to observers, while pull notifies observers that a change occurred and allows them to retrieve the required data.

**What causes memory leaks in observer implementations?**

Observers that remain subscribed after they are no longer needed can continue to be retained by the subject.

**How does Observer differ from Publish-Subscribe?**

Observer commonly uses direct references between subjects and observers, while Publish-Subscribe often uses an intermediary event channel or broker.

# 🗁 Key Takeaways

* Observer is a behavioral design pattern.
* It establishes a one-to-many dependency between objects.
* Subjects notify registered observers when relevant changes occur.
* Observers can subscribe and unsubscribe dynamically.
* Push and pull are two common notification models.
* It supports event-driven and reactive application design.
* Proper lifecycle management prevents memory leaks.
* Error handling is essential when multiple observers are involved.
* It is useful in frontend events, notifications, dashboards, and real-time applications.
