# Behavioral Design Patterns

Behavioral design patterns describe how objects and components communicate, collaborate, distribute responsibilities, and coordinate behavior.

While creational patterns focus on object creation and structural patterns focus on object composition, behavioral patterns focus on **interaction and responsibility**.

The Gang of Four (GoF) catalog identifies eleven behavioral design patterns:

* Chain of Responsibility
* Command
* Interpreter
* Iterator
* Mediator
* Memento
* Observer
* State
* Strategy
* Template Method
* Visitor

These patterns help reduce coupling, isolate changing behavior, simplify complex workflows, and make communication between components more manageable.

### 🖆 Learning Objectives

By the end of this document, you should be able to:

* Explain the intent of all eleven behavioral patterns.
* Identify problems that behavioral patterns solve.
* Implement behavioral patterns using TypeScript.
* Understand how objects collaborate within each pattern.
* Compare patterns that appear similar.
* Recognize the trade-offs associated with each pattern.
* Select an appropriate pattern based on a system's requirements.

### 🖆 Behavioral Patterns Overview

| Pattern | Primary responsibility |
|---|---|
| Chain of Responsibility | Pass requests through a sequence of handlers |
| Command | Encapsulate requests as objects |
| Interpreter | Represent and evaluate a language or grammar |
| Iterator | Traverse collections without exposing their internal structure |
| Mediator | Centralize communication between collaborating objects |
| Memento | Capture and restore an object's previous state |
| Observer | Notify subscribers when an object changes |
| State | Change behavior according to an object's internal state |
| Strategy | Encapsulate interchangeable algorithms |
| Template Method | Define an algorithm's structure while allowing selected steps to vary |
| Visitor | Add operations to object structures without modifying their element classes |

### 🖆 How Behavioral Patterns Improve Architecture

Without deliberate interaction design, components can become tightly coupled.

For example, an order-processing component might directly communicate with payment, inventory, notification, shipping, and reporting services.

As the application grows, changing one component may require changes throughout the system.

Behavioral patterns introduce explicit collaboration mechanisms.

```mermaid
flowchart TD
    A[Application Requirements] --> B[Behavioral Design]
    B --> C[Communication Management]
    B --> D[Responsibility Distribution]
    B --> E[Algorithm Encapsulation]
    C --> F[Looser Coupling]
    D --> F
    E --> F
    F --> G[Maintainable Architecture]
```

# 🗁 Chain of Responsibility Pattern

### 🖆 Definition

The Chain of Responsibility pattern passes a request through a sequence of handlers.

Each handler decides whether it can process the request or should forward it to the next handler.

The sender does not need to know which handler will ultimately process the request.

### 🖆 Problem

Suppose an application processes HTTP requests through several stages:

* Authentication
* Authorization
* Rate limiting
* Input validation
* Request execution

A tightly coupled implementation might invoke every processing component directly.

This makes the request-processing flow difficult to extend and reorder.

### 🖆 Solution

Create a chain of handlers. Each handler contains a reference to the next handler.

```mermaid
flowchart LR
    A[Request] --> B[Authentication]
    B --> C[Authorization]
    C --> D[Rate Limiting]
    D --> E[Validation]
    E --> F[Controller]
```

Each handler can:

* Process the request.
* Reject the request.
* Pass the request to the next handler.
* Stop the chain when appropriate.

### 🖆 Participants

| Participant | Responsibility |
|---|---|
| Handler | Defines the common handling contract |
| Concrete Handler | Processes or forwards requests |
| Successor | References the next handler |
| Client | Initiates the request |

### 🖆 TypeScript Implementation

```typescript
interface Request {
  userId?: string;
  role?: string;
  payload: unknown;
}

abstract class Handler {
  private nextHandler?: Handler;

  setNext(handler: Handler): Handler {
    this.nextHandler = handler;
    return handler;
  }

  handle(request: Request): boolean {
    return this.nextHandler?.handle(request) ?? true;
  }
}

class AuthenticationHandler extends Handler {
  handle(request: Request): boolean {
    if (!request.userId) {
      console.log("Authentication failed");
      return false;
    }

    console.log("Authentication successful");

    return super.handle(request);
  }
}

class AuthorizationHandler extends Handler {
  handle(request: Request): boolean {
    if (request.role !== "admin") {
      console.log("Authorization failed");
      return false;
    }

    console.log("Authorization successful");

    return super.handle(request);
  }
}

class ValidationHandler extends Handler {
  handle(request: Request): boolean {
    if (!request.payload) {
      console.log("Invalid payload");
      return false;
    }

    console.log("Payload validated");

    return super.handle(request);
  }
}

const authentication = new AuthenticationHandler();
const authorization = new AuthorizationHandler();
const validation = new ValidationHandler();

authentication
  .setNext(authorization)
  .setNext(validation);

const request: Request = {
  userId: "user-101",
  role: "admin",
  payload: { action: "create" }
};

const accepted = authentication.handle(request);

console.log("Accepted:", accepted);
```

### 🖆 Execution Flow

```mermaid
sequenceDiagram
    participant C as Client
    participant A as Authentication
    participant B as Authorization
    participant V as Validation

    C->>A: handle(request)
    A->>A: Check identity
    A->>B: handle(request)
    B->>B: Check permission
    B->>V: handle(request)
    V->>V: Validate payload
    V-->>B: Success
    B-->>A: Success
    A-->>C: Accepted
```

### 🖆 Real-World Use Cases

* HTTP middleware pipelines.
* Logging and monitoring pipelines.
* Request validation.
* Authorization workflows.
* Customer support escalation.
* Event processing pipelines.
* Exception handling chains.

### 🖆 Advantages

* Reduces coupling between request senders and handlers.
* Makes processing stages independently configurable.
* Allows handlers to be reordered or replaced.
* Supports adding new handlers without modifying the client.

### 🖆 Disadvantages

* A request may pass through many handlers.
* A request may remain unhandled if the chain is incorrectly configured.
* Debugging execution order can become difficult.
* The client may not know which handler processed the request.

### 🖆 When to Use

Use Chain of Responsibility when:

* Multiple components can process or reject a request.
* Processing must happen in a configurable sequence.
* The sender should not depend on specific handlers.
* New processing stages may be added frequently.

# 🗁 Command Pattern

### 🖆 Definition

The Command pattern encapsulates a request as an independent object.

Instead of directly invoking an operation, the client creates a command that contains the information required to execute it.

This separates the object that requests an operation from the object that performs it.

### 🖆 Problem

Imagine an editor application supporting:

* Copy
* Paste
* Delete
* Undo
* Redo

If every button directly invokes editor functionality, interface components become tightly coupled to application logic.

Implementing undo and redo also becomes difficult because the application does not retain a structured representation of executed operations.

### 🖆 Solution

Represent each operation as a command object.

```mermaid
flowchart TD
    A[Client] --> B[Invoker]
    B --> C[Command Interface]
    C --> D[Concrete Command]
    D --> E[Receiver]
    E --> F[Operation]
```

### 🖆 Participants

| Participant | Responsibility |
|---|---|
| Command | Defines the execution contract |
| Concrete Command | Implements a specific operation |
| Receiver | Performs the actual business operation |
| Invoker | Executes commands |
| Client | Creates commands and connects receivers |

### 🖆 TypeScript Implementation

```typescript
interface Command {
  execute(): void;
  undo(): void;
}

class TextEditor {
  private content = "";

  write(text: string): void {
    this.content += text;
  }

  remove(length: number): void {
    this.content = this.content.slice(
      0,
      -length
    );
  }

  getContent(): string {
    return this.content;
  }
}

class WriteCommand implements Command {
  constructor(
    private editor: TextEditor,
    private text: string
  ) {}

  execute(): void {
    this.editor.write(this.text);
  }

  undo(): void {
    this.editor.remove(this.text.length);
  }
}

class CommandInvoker {
  private history: Command[] = [];

  execute(command: Command): void {
    command.execute();
    this.history.push(command);
  }

  undo(): void {
    const command = this.history.pop();

    command?.undo();
  }
}

const editor = new TextEditor();
const invoker = new CommandInvoker();

invoker.execute(
  new WriteCommand(editor, "Hello ")
);

invoker.execute(
  new WriteCommand(editor, "World")
);

console.log(editor.getContent());

invoker.undo();

console.log(editor.getContent());
```

### 🖆 Command Execution Flow

```mermaid
sequenceDiagram
    participant C as Client
    participant I as Invoker
    participant CMD as Command
    participant R as Receiver

    C->>I: Execute command
    I->>CMD: execute()
    CMD->>R: Perform operation
    R-->>CMD: Result
    CMD-->>I: Completed
    I-->>C: Return
```

### 🖆 Important Command Capabilities

**Undo and Redo**

Commands can retain enough information to reverse an operation.

**Queueing**

Commands can be stored and executed later.

**Scheduling**

Commands can be scheduled for future execution.

**Logging**

Executed commands can be recorded for auditing.

**Retrying**

Failed commands may be retried when the operation is safe to repeat.

For external side effects, such as charging a payment method, undo is not always a simple inverse operation. A compensating transaction may be more appropriate.

### 🖆 Real-World Use Cases

* Text editors.
* GUI actions.
* Job queues.
* Background task processing.
* Transaction workflows.
* Remote procedure calls.
* Undo and redo systems.
* Audit logging.

### 🖆 Advantages

* Separates request creation from execution.
* Supports undo and redo.
* Enables command queueing and scheduling.
* Makes operations easier to log and test.
* Supports delayed execution.

### 🖆 Disadvantages

* Introduces additional command classes.
* Complex operations may require substantial state management.
* Undo behavior can be difficult for irreversible operations.
* Command histories may consume memory.

### 🖆 When to Use

Use Command when operations need to be represented as independent objects, queued, logged, scheduled, retried, or reversed.

# 🗁 Interpreter Pattern

### 🖆 Definition

The Interpreter pattern defines a representation for a language's grammar and provides an interpreter that evaluates expressions written in that language.

It is useful when an application needs to understand and execute a small, well-defined language.

### 🖆 Problem

Suppose an application supports expressions such as:

```text
10 + 5
20 - 3
```

Hardcoding every possible expression becomes impractical.

A better approach is to represent expressions as objects and define how each expression is evaluated.

### 🖆 Solution

Create an expression interface and concrete expression classes.

```mermaid
flowchart TD
    A[Expression] --> B[Number Expression]
    A --> C[Addition Expression]
    A --> D[Subtraction Expression]
    C --> E[Left Expression]
    C --> F[Right Expression]
```

### 🖆 Participants

| Participant | Responsibility |
|---|---|
| Abstract Expression | Defines the interpretation contract |
| Terminal Expression | Represents basic values |
| Nonterminal Expression | Represents composed expressions |
| Context | Stores interpretation-related information |
| Client | Builds or parses expressions |

### 🖆 TypeScript Implementation

```typescript
interface Expression {
  interpret(): number;
}

class NumberExpression implements Expression {
  constructor(private value: number) {}

  interpret(): number {
    return this.value;
  }
}

class AdditionExpression implements Expression {
  constructor(
    private left: Expression,
    private right: Expression
  ) {}

  interpret(): number {
    return (
      this.left.interpret() +
      this.right.interpret()
    );
  }
}

class SubtractionExpression implements Expression {
  constructor(
    private left: Expression,
    private right: Expression
  ) {}

  interpret(): number {
    return (
      this.left.interpret() -
      this.right.interpret()
    );
  }
}

const expression = new AdditionExpression(
  new NumberExpression(10),
  new SubtractionExpression(
    new NumberExpression(8),
    new NumberExpression(3)
  )
);

console.log(expression.interpret()); // 15
```

### 🖆 Expression Tree

The example represents this expression:

```text
10 + (8 - 3)
```

Its structure is:

```mermaid
flowchart TD
    A[Addition] --> B[10]
    A --> C[Subtraction]
    C --> D[8]
    C --> E[3]
```

### 🖆 Real-World Use Cases

* Mathematical expression evaluators.
* Search query languages.
* Business rule engines.
* Configuration expression evaluators.
* Simple filtering languages.
* Domain-specific languages (DSLs).

### 🖆 Advantages

* Makes grammar rules explicit.
* Supports composition of expressions.
* Individual expression types are independently testable.
* Suitable for small and stable grammars.

### 🖆 Disadvantages

* Large grammars create many classes.
* Complex parsing becomes difficult.
* Grammar changes may require extensive modifications.
* Performance can suffer with deeply nested expression trees.

### 🖆 Interpreter Versus Compiler

An interpreter directly evaluates a representation of expressions.

A compiler transforms source code into another representation, such as machine code or bytecode, which can then be executed.

For production languages with complex grammars, dedicated parser generators or compiler infrastructure are generally more suitable than a manually implemented GoF Interpreter structure.

### 🖆 When to Use

Use Interpreter when:

* The grammar is small.
* Expressions can be represented as composable objects.
* A domain-specific language is required.
* Evaluation rules are relatively stable.

# 🗁 Iterator Pattern

### 🖆 Definition

The Iterator pattern provides a way to traverse elements in a collection without exposing the collection's internal representation.

The traversal mechanism is separated from the underlying data structure.

### 🖆 Problem

Different collections store elements differently.

For example:

* Arrays use numeric indexes.
* Linked lists use node references.
* Trees use hierarchical relationships.
* Graphs use vertices and edges.

If application code depends directly on each collection's internal structure, changing the collection implementation becomes difficult.

### 🖆 Solution

Provide a common iteration interface.

```mermaid
flowchart TD
    A[Client] --> B[Iterator Interface]
    B --> C[Concrete Iterator]
    C --> D[Collection]
    D --> E[Elements]
```

### 🖆 Participants

| Participant | Responsibility |
|---|---|
| Iterator | Defines traversal operations |
| Concrete Iterator | Maintains traversal state |
| Aggregate | Defines collection access |
| Concrete Aggregate | Creates an iterator |
| Client | Uses the iterator |

### 🖆 TypeScript Implementation

```typescript
interface Iterator<T> {
  hasNext(): boolean;
  next(): T;
}

class NumberIterator implements Iterator<number> {
  private index = 0;

  constructor(
    private readonly items: number[]
  ) {}

  hasNext(): boolean {
    return this.index < this.items.length;
  }

  next(): number {
    if (!this.hasNext()) {
      throw new Error("No more elements");
    }

    return this.items[this.index++];
  }
}

const iterator = new NumberIterator([
  10,
  20,
  30
]);

while (iterator.hasNext()) {
  console.log(iterator.next());
}
```

### 🖆 Modern JavaScript and TypeScript Iteration

JavaScript already provides an iteration protocol.

Objects that implement `Symbol.iterator` can be consumed by:

* `for...of`
* Spread syntax
* Array destructuring
* Many built-in collection operations

A custom iterator can use this protocol:

```typescript
class NumberCollection implements Iterable<number> {
  constructor(
    private readonly values: number[]
  ) {}

  [Symbol.iterator](): Iterator<number> {
    let index = 0;
    const values = this.values;

    return {
      next(): IteratorResult<number> {
        if (index < values.length) {
          return {
            value: values[index++],
            done: false
          };
        }

        return {
          value: undefined,
          done: true
        };
      }
    };
  }
}

const numbers = new NumberCollection([
  10,
  20,
  30
]);

for (const number of numbers) {
  console.log(number);
}
```

In everyday TypeScript development, the built-in iterable protocol is usually sufficient. A separate custom Iterator abstraction is useful when traversal needs additional behavior, such as controlled pagination or specialized navigation.

### 🖆 Real-World Use Cases

* Collection traversal.
* Database cursor iteration.
* Paginated API responses.
* File streaming.
* Tree traversal.
* Graph traversal.
* Lazy data processing.

### 🖆 Advantages

* Hides collection internals.
* Provides a consistent traversal interface.
* Supports multiple traversal strategies.
* Can enable lazy processing.
* Separates traversal from collection storage.

### 🖆 Disadvantages

* Introduces additional abstractions.
* Iterator state must be managed correctly.
* Concurrent modification may cause unexpected results.
* Some traversal operations are inefficient for certain data structures.

### 🖆 When to Use

Use Iterator when clients need a consistent way to traverse different collections without depending on their internal structure.

# 🗁 Mediator Pattern

### 🖆 Definition

The Mediator pattern centralizes communication between related objects through a dedicated mediator object.

Instead of communicating directly with one another, participating components communicate through the mediator.

### 🖆 Problem

Imagine a chat application with multiple users.

If every user object communicates directly with every other user, the number of dependencies grows rapidly.

With many participants, communication becomes difficult to maintain.

### 🖆 Solution

Introduce a mediator responsible for coordinating communication.

```mermaid
flowchart TD
    A[User A] --> M[Mediator]
    B[User B] --> M
    C[User C] --> M
    D[User D] --> M
    M --> A
    M --> B
    M --> C
    M --> D
```

### 🖆 Participants

| Participant | Responsibility |
|---|---|
| Mediator | Defines the communication contract |
| Concrete Mediator | Coordinates interactions |
| Colleague | Participates in communication |
| Client | Creates and connects components |

### 🖆 TypeScript Implementation

```typescript
interface ChatMediator {
  sendMessage(
    message: string,
    sender: User
  ): void;
}

class User {
  constructor(
    private name: string,
    private mediator: ChatMediator
  ) {}

  send(message: string): void {
    this.mediator.sendMessage(
      message,
      this
    );
  }

  receive(message: string): void {
    console.log(
      `${this.name} received: ${message}`
    );
  }
}

class ChatRoom implements ChatMediator {
  private users: User[] = [];

  addUser(user: User): void {
    this.users.push(user);
  }

  sendMessage(
    message: string,
    sender: User
  ): void {
    for (const user of this.users) {
      if (user !== sender) {
        user.receive(message);
      }
    }
  }
}

const chatRoom = new ChatRoom();

const alice = new User("Alice", chatRoom);
const bob = new User("Bob", chatRoom);
const charlie = new User("Charlie", chatRoom);

chatRoom.addUser(alice);
chatRoom.addUser(bob);
chatRoom.addUser(charlie);

alice.send("Hello everyone!");
```

### 🖆 Communication Flow

```mermaid
sequenceDiagram
    participant A as Alice
    participant M as Chat Room
    participant B as Bob
    participant C as Charlie

    A->>M: Send message
    M->>B: Deliver message
    M->>C: Deliver message
```

### 🖆 Real-World Use Cases

* Chat rooms.
* Air traffic coordination systems.
* UI component coordination.
* Workflow orchestration.
* Smart home device coordination.
* Multiplayer game coordination.
* Complex form interactions.

### 🖆 Advantages

* Reduces direct dependencies between components.
* Centralizes coordination logic.
* Makes interaction rules easier to manage.
* Allows components to evolve independently.

### 🖆 Disadvantages

* The mediator can become a large, complex component.
* Centralized coordination may become a bottleneck.
* Debugging can require understanding mediator logic.
* Excessive mediation may hide simple relationships.

### 🖆 When to Use

Use Mediator when many components communicate with one another and their interactions have become difficult to manage.

# 🗁 Memento Pattern

### 🖆 Definition

The Memento pattern captures an object's internal state so that it can be restored later without exposing the object's implementation details.

It is commonly used to implement snapshots, undo operations, and state restoration.

### 🖆 Problem

Suppose a text editor allows users to undo changes.

The editor must preserve previous document states.

However, exposing all internal editor fields to external history-management components would violate encapsulation.

### 🖆 Solution

Create a memento containing a snapshot of the object's state.

```mermaid
flowchart TD
    A[Client] --> B[Originator]
    B --> C[Create Memento]
    C --> D[History / Caretaker]
    D --> E[Restore Memento]
    E --> B
```

### 🖆 Participants

| Participant | Responsibility |
|---|---|
| Originator | Owns and modifies the state |
| Memento | Stores a snapshot |
| Caretaker | Stores and manages snapshots |
| Client | Requests snapshots or restoration |

### 🖆 TypeScript Implementation

```typescript
class EditorMemento {
  constructor(
    private readonly content: string
  ) {}

  getContent(): string {
    return this.content;
  }
}

class Editor {
  private content = "";

  write(text: string): void {
    this.content += text;
  }

  createSnapshot(): EditorMemento {
    return new EditorMemento(this.content);
  }

  restore(snapshot: EditorMemento): void {
    this.content = snapshot.getContent();
  }

  getContent(): string {
    return this.content;
  }
}

class EditorHistory {
  private snapshots: EditorMemento[] = [];

  save(snapshot: EditorMemento): void {
    this.snapshots.push(snapshot);
  }

  undo(editor: Editor): void {
    const snapshot = this.snapshots.pop();

    if (snapshot) {
      editor.restore(snapshot);
    }
  }
}

const editor = new Editor();
const history = new EditorHistory();

editor.write("Hello");
history.save(editor.createSnapshot());

editor.write(" World");

console.log(editor.getContent());

history.undo(editor);

console.log(editor.getContent());
```

### 🖆 Snapshot Lifecycle

```mermaid
sequenceDiagram
    participant C as Client
    participant E as Editor
    participant H as History

    C->>E: Write content
    C->>E: Create snapshot
    E-->>C: Memento
    C->>H: Save snapshot
    C->>E: Modify content
    C->>H: Undo
    H->>E: Restore snapshot
    E-->>C: Previous state
```

### 🖆 Important Implementation Considerations

**Snapshot Isolation**

A snapshot should not change when the original object changes.

**Deep Versus Shallow Copy**

A shallow copy may retain references to mutable nested objects. Deep snapshots may be necessary for complex state.

**Memory Management**

Keeping every snapshot indefinitely can consume substantial memory.

**Sensitive Information**

Snapshots should not accidentally retain secrets or sensitive data longer than necessary.

**Persistence**

For durable undo or recovery systems, snapshots may need to be stored outside application memory.

### 🖆 Real-World Use Cases

* Text editor undo systems.
* Form state restoration.
* Game save points.
* Configuration rollback.
* Workflow recovery.
* Application checkpoints.
* Version history.

### 🖆 Advantages

* Preserves encapsulation.
* Supports undo and rollback.
* Makes state restoration explicit.
* Allows snapshots to be managed independently.

### 🖆 Disadvantages

* Snapshots can consume significant memory.
* Deep copying can be expensive.
* Managing snapshot history adds complexity.
* Restoring inconsistent external state may require additional coordination.

### 🖆 When to Use

Use Memento when an object needs to restore previous states without exposing its internal implementation.

# 🗁 Observer Pattern

### 🖆 Definition

The Observer pattern defines a one-to-many dependency between objects.

When a subject changes its state, it automatically notifies registered observers.

Observers can then react to the change.

### 🖆 Problem

Suppose an e-commerce application needs to notify several components when an order is placed:

* Email notification.
* Inventory management.
* Analytics.
* Order history.
* Customer dashboard.

If the order service directly depends on all these components, it becomes tightly coupled.

### 🖆 Solution

Introduce a subject that maintains a collection of observers.

```mermaid
flowchart TD
    A[Order Service] --> B[Subject]
    B --> C[Email Observer]
    B --> D[Inventory Observer]
    B --> E[Analytics Observer]
    B --> F[Dashboard Observer]
```

### 🖆 Participants

| Participant | Responsibility |
|---|---|
| Subject | Maintains observers and notifies them |
| Observer | Defines the notification contract |
| Concrete Subject | Maintains the state being observed |
| Concrete Observer | Reacts to notifications |
| Client | Registers observers |

### 🖆 TypeScript Implementation

```typescript
interface Observer {
  update(orderId: string): void;
}

class OrderSubject {
  private observers = new Set<Observer>();

  subscribe(observer: Observer): void {
    this.observers.add(observer);
  }

  unsubscribe(observer: Observer): void {
    this.observers.delete(observer);
  }

  notify(orderId: string): void {
    for (const observer of this.observers) {
      observer.update(orderId);
    }
  }

  placeOrder(orderId: string): void {
    console.log("Order placed:", orderId);

    this.notify(orderId);
  }
}

class EmailObserver implements Observer {
  update(orderId: string): void {
    console.log(
      `Email sent for order ${orderId}`
    );
  }
}

class InventoryObserver implements Observer {
  update(orderId: string): void {
    console.log(
      `Inventory updated for order ${orderId}`
    );
  }
}

const orderService = new OrderSubject();

orderService.subscribe(new EmailObserver());
orderService.subscribe(new InventoryObserver());

orderService.placeOrder("ORD-101");
```

### 🖆 Notification Flow

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Subject
    participant O1 as Email Observer
    participant O2 as Inventory Observer

    C->>S: Place order
    S->>S: Update order state
    S->>O1: Notify
    S->>O2: Notify
    O1-->>S: Completed
    O2-->>S: Completed
```

### 🖆 Observer Versus Publish/Subscribe

These approaches are related but are not identical.

| Observer | Publish/Subscribe |
|---|---|
| Subject usually maintains observer references | Publishers and subscribers are commonly decoupled |
| Notification is often direct | Messages commonly pass through a broker or event bus |
| Often operates within one process | Can operate across processes or services |
| Subscription is tied to a subject | Subscription is often based on topics or event types |

### 🖆 Real-World Use Cases

* Event-driven applications.
* UI state updates.
* Notification systems.
* Stock price monitoring.
* Reactive programming.
* Application event listeners.
* Domain event handling.

### 🖆 Advantages

* Reduces coupling between producers and consumers.
* Supports dynamic subscription.
* Allows multiple observers to react independently.
* Makes event-driven architecture easier to implement.

### 🖆 Disadvantages

* Notification order may become important.
* Too many observers can make execution difficult to trace.
* Memory leaks may occur when subscriptions are not removed.
* Synchronous observers can slow down the subject.
* Exceptions from observers require deliberate handling.

### 🖆 When to Use

Use Observer when multiple components need to react to changes in another component without being directly coupled to it.

# 🗁 State Pattern

### 🖆 Definition

The State pattern allows an object to change its behavior when its internal state changes.

Instead of implementing large conditional statements for every state, behavior is delegated to separate state objects.

### 🖆 Problem

Consider an order-processing system.

An order may have the following states:

* Pending
* Confirmed
* Shipped
* Delivered
* Cancelled

A conditional-heavy implementation can become difficult to maintain as more states and transitions are introduced.

### 🖆 Solution

Represent each state as a separate class implementing a common state interface.

```mermaid
stateDiagram-v2
    [*] --> Pending
    Pending --> Confirmed
    Pending --> Cancelled
    Confirmed --> Shipped
    Confirmed --> Cancelled
    Shipped --> Delivered
    Delivered --> [*]
    Cancelled --> [*]
```

### 🖆 Participants

| Participant | Responsibility |
|---|---|
| Context | Maintains the current state |
| State | Defines state-specific behavior |
| Concrete State | Implements behavior for a particular state |
| Client | Initiates operations on the context |

### 🖆 TypeScript Implementation

```typescript
interface OrderState {
  confirm(order: Order): void;
  ship(order: Order): void;
  cancel(order: Order): void;
}

class PendingState implements OrderState {
  confirm(order: Order): void {
    console.log("Order confirmed");
    order.setState(new ConfirmedState());
  }

  ship(order: Order): void {
    throw new Error(
      "Cannot ship a pending order"
    );
  }

  cancel(order: Order): void {
    console.log("Order cancelled");
    order.setState(new CancelledState());
  }
}

class ConfirmedState implements OrderState {
  confirm(): void {
    throw new Error("Already confirmed");
  }

  ship(order: Order): void {
    console.log("Order shipped");
    order.setState(new ShippedState());
  }

  cancel(order: Order): void {
    console.log("Order cancelled");
    order.setState(new CancelledState());
  }
}

class ShippedState implements OrderState {
  confirm(): void {
    throw new Error("Already shipped");
  }

  ship(): void {
    throw new Error("Already shipped");
  }

  cancel(): void {
    throw new Error(
      "Cannot cancel a shipped order"
    );
  }
}

class CancelledState implements OrderState {
  confirm(): void {
    throw new Error("Cancelled order");
  }

  ship(): void {
    throw new Error("Cancelled order");
  }

  cancel(): void {
    throw new Error("Already cancelled");
  }
}

class DeliveredState implements OrderState {
  confirm(): void {
    throw new Error("Already delivered");
  }

  ship(): void {
    throw new Error("Already delivered");
  }

  cancel(): void {
    throw new Error("Already delivered");
  }
}

class Order {
  private state: OrderState = new PendingState();

  setState(state: OrderState): void {
    this.state = state;
  }

  confirm(): void {
    this.state.confirm(this);
  }

  ship(): void {
    this.state.ship(this);
  }

  cancel(): void {
    this.state.cancel(this);
  }

  markDelivered(): void {
    if (!(this.state instanceof ShippedState)) {
      throw new Error(
        "Only shipped orders can be delivered"
      );
    }

    console.log("Order delivered");
    this.setState(new DeliveredState());
  }
}

const order = new Order();

order.confirm();
order.ship();
order.markDelivered();
```

### 🖆 State Transition Flow

```mermaid
flowchart TD
    A[Pending] --> B[Confirmed]
    A --> C[Cancelled]
    B --> D[Shipped]
    B --> C
    D --> E[Delivered]
```

### 🖆 State Versus Strategy

These patterns both use composition and interchangeable implementations, but their intent differs.

| State | Strategy |
|---|---|
| Represents the current condition of an object | Represents a selectable algorithm |
| Behavior changes as the object transitions between states | Behavior changes when a strategy is selected |
| State transitions are part of the domain model | Strategy selection is commonly controlled by the client or application |
| States may know about other states | Strategies are usually independent |

### 🖆 Real-World Use Cases

* Order lifecycle management.
* Payment processing.
* Workflow engines.
* Document approval.
* Authentication sessions.
* Network connection states.
* Media player states.

### 🖆 Advantages

* Removes complex conditional logic.
* Keeps state-specific behavior organized.
* Makes transitions easier to reason about.
* Supports adding new states.

### 🖆 Disadvantages

* Introduces additional classes.
* State transitions require careful design.
* Shared state may need coordination.
* Simple state machines can become unnecessarily complex if implemented with many objects.

### 🖆 When to Use

Use State when an object's behavior depends heavily on its current state and the number of conditional branches is becoming difficult to maintain.

# 🗁 Strategy Pattern

### 🖆 Definition

The Strategy pattern defines a family of algorithms, encapsulates each algorithm, and makes them interchangeable.

The client can use different algorithms without changing the component that depends on them.

### 🖆 Problem

An e-commerce application may support different shipping-cost calculations:

* Standard shipping.
* Express shipping.
* International shipping.

Implementing every calculation inside one method creates conditional logic and makes new shipping methods difficult to add.

### 🖆 Solution

Define a strategy interface and implement each algorithm independently.

```mermaid
flowchart TD
    A[Checkout Service] --> B[Shipping Strategy]
    B --> C[Standard Shipping]
    B --> D[Express Shipping]
    B --> E[International Shipping]
```

### 🖆 Participants

| Participant | Responsibility |
|---|---|
| Strategy | Defines the algorithm contract |
| Concrete Strategy | Implements an algorithm |
| Context | Uses a selected strategy |
| Client | Chooses or configures the strategy |

### 🖆 TypeScript Implementation

```typescript
interface ShippingStrategy {
  calculate(weight: number): number;
}

class StandardShipping implements ShippingStrategy {
  calculate(weight: number): number {
    return weight * 5;
  }
}

class ExpressShipping implements ShippingStrategy {
  calculate(weight: number): number {
    return weight * 10 + 20;
  }
}

class InternationalShipping implements ShippingStrategy {
  calculate(weight: number): number {
    return weight * 25 + 100;
  }
}

class CheckoutService {
  constructor(
    private shippingStrategy: ShippingStrategy
  ) {}

  setStrategy(strategy: ShippingStrategy): void {
    this.shippingStrategy = strategy;
  }

  calculateShipping(weight: number): number {
    return this.shippingStrategy.calculate(weight);
  }
}

const checkout = new CheckoutService(
  new StandardShipping()
);

console.log(checkout.calculateShipping(5));

checkout.setStrategy(
  new ExpressShipping()
);

console.log(checkout.calculateShipping(5));
```

### 🖆 Runtime Strategy Selection

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Checkout Service
    participant A as Shipping Strategy

    C->>S: Select express shipping
    S->>S: Replace strategy
    C->>S: Calculate shipping
    S->>A: calculate(weight)
    A-->>S: Shipping cost
    S-->>C: Return cost
```

### 🖆 Real-World Use Cases

* Payment calculation.
* Shipping calculation.
* Sorting algorithms.
* Compression algorithms.
* Authentication mechanisms.
* Pricing rules.
* Tax calculation.
* Data serialization.

### 🖆 Advantages

* Encapsulates algorithms independently.
* Eliminates complex conditional logic.
* Supports runtime algorithm selection.
* Makes algorithms independently testable.
* Follows the Open/Closed Principle when new strategies can be introduced without modifying the context.

### 🖆 Disadvantages

* Introduces additional strategy implementations.
* The client must select an appropriate strategy.
* Simple algorithms may not justify the abstraction.
* Strategy configuration can become complex.

### 🖆 When to Use

Use Strategy when multiple algorithms perform the same conceptual operation and need to be interchangeable.

# 🗁 Template Method Pattern

### 🖆 Definition

The Template Method pattern defines the overall structure of an algorithm in a base class while allowing subclasses to implement or override selected steps.

The algorithm's sequence remains controlled by the base class.

### 🖆 Problem

Suppose an application imports data from different sources:

* CSV.
* JSON.
* XML.

Every import operation follows the same general workflow:

* Read the source.
* Parse the content.
* Validate the data.
* Save the records.

However, parsing differs by file format.

Duplicating the entire workflow for every format creates unnecessary repetition.

### 🖆 Solution

Define the workflow in an abstract base class and delegate variable steps to subclasses.

```mermaid
flowchart TD
    A[Data Import Template] --> B[Read]
    B --> C[Parse]
    C --> D[Validate]
    D --> E[Save]
    C --> F[CSV Parser]
    C --> G[JSON Parser]
```

### 🖆 Participants

| Participant | Responsibility |
|---|---|
| Abstract Class | Defines the template algorithm |
| Template Method | Defines the execution sequence |
| Primitive Operations | Represent customizable steps |
| Concrete Class | Implements specific steps |

### 🖆 TypeScript Implementation

```typescript
abstract class DataImporter {
  importData(source: string): void {
    const rawData = this.read(source);

    const parsedData = this.parse(rawData);

    this.validate(parsedData);

    this.save(parsedData);
  }

  protected read(source: string): string {
    console.log("Reading:", source);
    return source;
  }

  protected abstract parse(data: string): unknown;

  protected validate(data: unknown): void {
    if (data === null || data === undefined) {
      throw new Error("Invalid data");
    }

    console.log("Data validated");
  }

  protected save(data: unknown): void {
    console.log("Saving:", data);
  }
}

class JsonImporter extends DataImporter {
  protected parse(data: string): unknown {
    return JSON.parse(data);
  }
}

class CsvImporter extends DataImporter {
  protected parse(data: string): unknown {
    return data
      .split("\n")
      .map(row => row.split(","));
  }
}

const jsonImporter = new JsonImporter();

jsonImporter.importData(
  '{"name":"Alice","role":"Developer"}'
);

const csvImporter = new CsvImporter();

csvImporter.importData(
  "Alice,Developer\nBob,Designer"
);
```

### 🖆 Template Execution Flow

```mermaid
sequenceDiagram
    participant C as Client
    participant T as Template
    participant P as Concrete Parser

    C->>T: importData(source)
    T->>T: read(source)
    T->>P: parse(data)
    P-->>T: Parsed result
    T->>T: validate(result)
    T->>T: save(result)
    T-->>C: Completed
```

### 🖆 Hook Methods

A hook is an optional method that subclasses may override to customize behavior.

For example:

```typescript
abstract class ReportGenerator {
  generate(): void {
    this.loadData();
    this.formatData();

    if (this.shouldIncludeFooter()) {
      this.addFooter();
    }

    this.export();
  }

  protected abstract loadData(): void;

  protected abstract formatData(): void;

  protected shouldIncludeFooter(): boolean {
    return true;
  }

  protected addFooter(): void {
    console.log("Footer added");
  }

  protected export(): void {
    console.log("Report exported");
  }
}
```

### 🖆 Template Method Versus Strategy

| Template Method | Strategy |
|---|---|
| Uses inheritance | Uses composition |
| Base class controls algorithm structure | Context delegates algorithm execution |
| Subclasses customize selected steps | Strategies replace complete algorithms |
| Algorithm sequence is generally fixed | Algorithm implementation is interchangeable |

### 🖆 Real-World Use Cases

* Data import pipelines.
* Report generation.
* Build processes.
* Authentication workflows.
* Framework lifecycle hooks.
* Document generation.
* Test execution workflows.

### 🖆 Advantages

* Reuses common algorithm structure.
* Reduces duplicated workflow logic.
* Keeps execution order consistent.
* Allows controlled customization.

### 🖆 Disadvantages

* Relies on inheritance.
* Subclasses may become coupled to base-class implementation details.
* Changing the template can affect all subclasses.
* Deep inheritance hierarchies can become difficult to understand.

### 🖆 When to Use

Use Template Method when multiple implementations share the same overall algorithm but differ in selected steps.

# 🗁 Visitor Pattern

### 🖆 Definition

The Visitor pattern separates operations from the object structure on which they operate.

It allows new operations to be added to a collection of element types without modifying those element classes.

### 🖆 Problem

Consider an application containing different document elements:

* Text.
* Images.
* Tables.

The application needs multiple operations:

* Export to HTML.
* Calculate document size.
* Generate a text summary.
* Validate document content.

Adding every operation directly to every element class can create increasingly complex classes.

### 🖆 Solution

Define visitor objects that implement operations for each element type.

```mermaid
flowchart TD
    A[Visitor Interface] --> B[HTML Export Visitor]
    A --> C[Size Calculation Visitor]
    A --> D[Validation Visitor]
    E[Element Interface] --> F[Text Element]
    E --> G[Image Element]
    E --> H[Table Element]
    F --> A
    G --> A
    H --> A
```

### 🖆 Participants

| Participant | Responsibility |
|---|---|
| Visitor | Defines operations for element types |
| Concrete Visitor | Implements specific operations |
| Element | Defines the visitor acceptance contract |
| Concrete Element | Accepts a visitor |
| Object Structure | Contains or traverses elements |

### 🖆 TypeScript Implementation

```typescript
interface DocumentVisitor {
  visitText(text: TextElement): void;
  visitImage(image: ImageElement): void;
}

interface DocumentElement {
  accept(visitor: DocumentVisitor): void;
}

class TextElement implements DocumentElement {
  constructor(
    public readonly content: string
  ) {}

  accept(visitor: DocumentVisitor): void {
    visitor.visitText(this);
  }
}

class ImageElement implements DocumentElement {
  constructor(
    public readonly url: string,
    public readonly width: number,
    public readonly height: number
  ) {}

  accept(visitor: DocumentVisitor): void {
    visitor.visitImage(this);
  }
}

class HtmlExportVisitor implements DocumentVisitor {
  visitText(text: TextElement): void {
    console.log(`<p>${text.content}</p>`);
  }

  visitImage(image: ImageElement): void {
    console.log(
      `<img src="${image.url}" ` +
      `width="${image.width}" ` +
      `height="${image.height}">`
    );
  }
}

class SizeVisitor implements DocumentVisitor {
  private totalSize = 0;

  visitText(text: TextElement): void {
    this.totalSize += text.content.length;
  }

  visitImage(image: ImageElement): void {
    this.totalSize +=
      image.width * image.height;
  }

  getTotalSize(): number {
    return this.totalSize;
  }
}

const elements: DocumentElement[] = [
  new TextElement("Hello World"),
  new ImageElement("/images/photo.png", 100, 100)
];

const htmlVisitor = new HtmlExportVisitor();
const sizeVisitor = new SizeVisitor();

for (const element of elements) {
  element.accept(htmlVisitor);
  element.accept(sizeVisitor);
}

console.log(sizeVisitor.getTotalSize());
```

### 🖆 Double Dispatch

Visitor uses a technique known as double dispatch.

The operation selected depends on both:

* The concrete element type.
* The concrete visitor type.

The element invokes the visitor method corresponding to its own type.

```mermaid
sequenceDiagram
    participant C as Client
    participant E as Image Element
    participant V as HTML Visitor

    C->>E: accept(visitor)
    E->>V: visitImage(this)
    V->>V: Export image
    V-->>C: Completed
```

### 🖆 Real-World Use Cases

* Abstract syntax tree processing.
* Compiler analysis.
* Document processing.
* Code analysis tools.
* File system operations.
* Report generation.
* Serialization of structured objects.

### 🖆 Advantages

* Separates operations from element classes.
* Makes adding new operations relatively easy.
* Keeps operation-specific logic organized.
* Can improve organization of complex object structures.

### 🖆 Disadvantages

* Adding a new element type requires updating visitor interfaces and implementations.
* Visitor implementations can become large.
* The pattern can be difficult to understand initially.
* It is less suitable when element types change frequently.

### 🖆 Visitor's Main Trade-Off

Visitor makes it easier to add new operations but harder to add new element types.

| Change | Visitor suitability |
|---|---|
| Add a new operation | Good |
| Add a new element type | More expensive |
| Stable element hierarchy | Good |
| Frequently changing element hierarchy | Less suitable |

### 🖆 When to Use

Use Visitor when:

* The object structure has relatively stable element types.
* Many independent operations need to be performed on those elements.
* Adding operations should not require modifying element classes.
* Operations are complex enough to justify separation.

# 🗁 Comparing Behavioral Design Patterns

### 🖆 Command Versus Strategy

Both patterns encapsulate behavior, but their objectives differ.

| Command | Strategy |
|---|---|
| Encapsulates a request | Encapsulates an algorithm |
| Represents an operation as an object | Represents a way to perform an operation |
| Commonly supports queueing and undo | Commonly supports algorithm selection |
| May retain execution history | Usually does not retain execution history |

Example:

* Command: Execute a refund request.
* Strategy: Calculate the refund amount using a selected policy.

### 🖆 Observer Versus Mediator

| Observer | Mediator |
|---|---|
| Distributes notifications | Coordinates interactions |
| One subject can notify many observers | Multiple colleagues communicate through a mediator |
| Focuses on change notifications | Focuses on collaboration rules |
| Often event-oriented | Often interaction-oriented |

Example:

* Observer: Notify users when an order status changes.
* Mediator: Coordinate communication between payment, inventory, and shipping components.

### 🖆 State Versus Strategy

| State | Strategy |
|---|---|
| Models an object's current condition | Models an interchangeable algorithm |
| Behavior changes through state transitions | Behavior changes through strategy selection |
| State is usually part of the domain lifecycle | Strategy is usually an implementation choice |
| Transitions can be managed by state objects | Strategies generally do not control one another |

Example:

* State: A payment moves from pending to completed.
* Strategy: A payment service selects a card or bank-transfer processing algorithm.

### 🖆 Template Method Versus Strategy

| Template Method | Strategy |
|---|---|
| Inheritance-based | Composition-based |
| Reuses an algorithm skeleton | Replaces an algorithm |
| Subclasses customize selected steps | Strategies implement alternative algorithms |
| Base class controls execution | Context delegates execution |

### 🖆 Command Versus Chain of Responsibility

| Command | Chain of Responsibility |
|---|---|
| Encapsulates a request | Routes a request through handlers |
| Usually executes a defined operation | Searches or passes through potential handlers |
| Often supports queueing and history | Often supports sequential processing |
| A command may be handled by one receiver | Multiple handlers may inspect or process a request |

### 🖆 Memento Versus Command

| Memento | Command |
|---|---|
| Stores object state snapshots | Stores operations as objects |
| Restores previous state | Reverses an operation when supported |
| Focuses on state preservation | Focuses on operation encapsulation |
| May consume memory through snapshots | May consume memory through command history |

### 🖆 Pattern Selection Guide

| Requirement | Suitable Pattern |
|---|---|
| Pass a request through multiple handlers | Chain of Responsibility |
| Store and execute operations | Command |
| Evaluate a small custom language | Interpreter |
| Traverse collections consistently | Iterator |
| Coordinate many collaborating components | Mediator |
| Save and restore object state | Memento |
| Notify multiple subscribers | Observer |
| Change behavior based on internal state | State |
| Select interchangeable algorithms | Strategy |
| Reuse a fixed algorithm structure | Template Method |
| Add operations to stable object structures | Visitor |

# 🗁 Applying Behavioral Patterns in Real Applications

### 🖆 Example: E-Commerce Order Processing

An e-commerce application can combine multiple behavioral patterns.

| Requirement | Pattern | Example |
|---|---|---|
| Validate an incoming order | Chain of Responsibility | Authentication and validation |
| Execute a refund | Command | Refund command |
| Coordinate order services | Mediator | Order workflow coordinator |
| Notify customers | Observer | Order status notifications |
| Manage order lifecycle | State | Pending, shipped, delivered |
| Calculate delivery charges | Strategy | Standard or express |
| Restore an editable order draft | Memento | Draft snapshots |

### 🖆 Example Architecture

```mermaid
flowchart TD
    A[API Request] --> B[Request Handler Chain]
    B --> C[Order Application Service]
    C --> D[Command]
    D --> E[Order Domain Model]
    E --> F[Order State]
    C --> G[Mediator]
    G --> H[Payment Service]
    G --> I[Inventory Service]
    G --> J[Shipping Service]
    E --> K[Observer Notifications]
    C --> L[Shipping Strategy]
```

This architecture is illustrative. A real application should introduce patterns only where they solve an actual design problem.

### 🖆 Combining Patterns Carefully

Behavioral patterns can work together, but combining them indiscriminately creates unnecessary abstraction.

For example:

* Command can represent a business operation.
* Mediator can coordinate multiple components involved in that operation.
* Observer can publish notifications after a successful state change.
* State can enforce valid lifecycle transitions.
* Strategy can calculate a variable business rule.

Each pattern should have a clearly defined responsibility.

# 🗁 Behavioral Design Patterns Best Practices

### 🖆 Choose Patterns Based on Problems

Do not introduce a pattern simply because it exists in a design-pattern catalog.

Start by identifying:

* What is changing?
* Which components are coupled?
* Which responsibility is difficult to isolate?
* What behavior needs to be interchangeable?
* What communication mechanism is required?

### 🖆 Prefer Composition Where Appropriate

Strategy, Command, Observer, Mediator, and State commonly use composition.

Composition allows components to collaborate without relying on deep inheritance hierarchies.

### 🖆 Avoid Unnecessary Abstraction

A simple conditional statement is often better than introducing several classes for behavior that is unlikely to change.

### 🖆 Define Clear Contracts

Use interfaces to describe collaboration requirements.

Avoid exposing unnecessary internal implementation details.

### 🖆 Handle Errors Explicitly

Behavioral patterns introduce indirect execution paths.

Consider:

* Handler failures.
* Observer exceptions.
* Command execution failures.
* Invalid state transitions.
* Snapshot restoration errors.
* Mediator coordination failures.

### 🖆 Consider Concurrency

In asynchronous or distributed systems, consider:

* Event ordering.
* Duplicate event delivery.
* Retry behavior.
* Idempotency.
* Race conditions.
* Message acknowledgement.
* Transaction boundaries.

### 🖆 Test Collaboration Behavior

Test more than individual methods.

Verify:

* Correct handler order.
* Command execution and undo.
* Observer subscription and unsubscription.
* Valid state transitions.
* Strategy selection.
* Mediator coordination.
* Snapshot restoration.

# 🗁 Practical Exercises

### 🖆 Exercise: Request Processing Pipeline

Implement a request-processing pipeline using Chain of Responsibility.

Requirements:

* Create authentication, authorization, and validation handlers.
* Each handler must either process or reject the request.
* Allow handlers to be reordered.
* Add a logging handler.
* Test successful and unsuccessful requests.

### 🖆 Exercise: Undoable Text Editor

Implement a simple text editor using Command and Memento.

Requirements:

* Write text.
* Delete text.
* Undo the previous operation.
* Redo an undone operation.
* Save and restore document snapshots.
* Test multiple consecutive operations.

### 🖆 Exercise: Notification System

Implement an Observer-based notification system.

Requirements:

* Create an order subject.
* Add email, SMS, and dashboard observers.
* Support subscription and unsubscription.
* Notify observers when order status changes.
* Ensure one observer's failure does not prevent other required notifications.

### 🖆 Exercise: Payment State Machine

Implement a payment lifecycle using State.

Required states:

* Created.
* Pending.
* Authorized.
* Captured.
* Failed.
* Refunded.

Requirements:

* Define valid state transitions.
* Reject invalid transitions.
* Prevent capturing a failed payment.
* Prevent refunding a payment that has not been captured.
* Write tests for valid and invalid transitions.

### 🖆 Exercise: Payment Strategies

Implement a payment calculation module using Strategy.

Required strategies:

* Credit card.
* Bank transfer.
* Digital wallet.

Requirements:

* Define a common strategy interface.
* Implement each strategy independently.
* Allow runtime strategy selection.
* Add unit tests for each strategy.

### 🖆 Exercise: Document Exporter

Implement a document exporter using Visitor.

Required elements:

* Text.
* Image.
* Table.

Required visitors:

* HTML exporter.
* Plain-text exporter.
* Document-size calculator.

Requirements:

* Keep export logic outside element classes.
* Demonstrate double dispatch.
* Add a new operation without modifying existing element implementations.

### 🖆 Exercise: Data Import Workflow

Implement Template Method for data import.

Requirements:

* Define a shared import workflow.
* Implement JSON and CSV parsers.
* Add a validation step.
* Add an optional post-processing hook.
* Ensure subclasses cannot bypass the required workflow through the public API.

# 🗁 Knowledge Check

### 🖆 Questions

**Which pattern passes requests through a sequence of handlers?**

A. Observer

B. Chain of Responsibility

C. Visitor

D. Memento

**Which pattern represents operations as independent objects?**

A. Command

B. Iterator

C. State

D. Mediator

**Which pattern is suitable for evaluating a small domain-specific language?**

A. Strategy

B. Visitor

C. Interpreter

D. Observer

**Which pattern hides collection traversal details?**

A. Iterator

B. Command

C. Mediator

D. State

**Which pattern centralizes communication between collaborating components?**

A. Memento

B. Mediator

C. Strategy

D. Template Method

**Which pattern stores snapshots of an object's internal state?**

A. Command

B. Visitor

C. Memento

D. Interpreter

**Which pattern notifies multiple subscribers when a subject changes?**

A. Observer

B. State

C. Iterator

D. Factory

**Which pattern models behavior that changes according to an object's internal state?**

A. Strategy

B. State

C. Visitor

D. Command

**Which pattern encapsulates interchangeable algorithms?**

A. Observer

B. Strategy

C. Mediator

D. Memento

**Which pattern defines an algorithm skeleton in a base class?**

A. Template Method

B. Chain of Responsibility

C. Command

D. Interpreter

**Which pattern makes it easier to add operations to a stable object structure?**

A. Iterator

B. Visitor

C. Observer

D. State

### 🖆 Answers

| Question | Correct Answer |
|---|---|
| Request handler sequence | B. Chain of Responsibility |
| Encapsulated operations | A. Command |
| Small language evaluation | C. Interpreter |
| Collection traversal | A. Iterator |
| Centralized coordination | B. Mediator |
| Object snapshots | C. Memento |
| Change notifications | A. Observer |
| State-dependent behavior | B. State |
| Interchangeable algorithms | B. Strategy |
| Algorithm skeleton | A. Template Method |
| New operations on stable structures | B. Visitor |

# 🗁 Key Takeaways

* Behavioral patterns organize communication and responsibility between objects.
* Chain of Responsibility creates flexible request-processing pipelines.
* Command encapsulates operations and supports queueing, logging, and undo mechanisms.
* Interpreter evaluates expressions represented by a grammar.
* Iterator separates collection traversal from collection implementation.
* Mediator centralizes communication between collaborating components.
* Memento preserves object snapshots without exposing internal state.
* Observer enables one-to-many change notifications.
* State delegates behavior according to an object's current state.
* Strategy encapsulates interchangeable algorithms.
* Template Method defines a reusable algorithm structure with customizable steps.
* Visitor separates operations from a relatively stable object structure.
* Patterns should be selected according to real architectural requirements rather than applied mechanically.

### 🖆 Final Engineering Principle

A well-designed system makes collaboration explicit while keeping responsibilities focused.

Behavioral design patterns provide reusable techniques for achieving this balance. Their real value is not the number of patterns used, but how effectively they reduce coupling, clarify interactions, and make future changes easier.
