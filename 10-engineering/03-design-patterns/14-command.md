# Command Pattern

The **Command Pattern** is a behavioral design pattern that encapsulates a request as an independent object.

Instead of invoking an operation directly, the client creates a command object containing the requested action and the information needed to execute it.

The command is then passed to an invoker, which triggers its execution without needing to know the details of the operation.

This separates the object that requests an operation from the object that performs it.

# 🗁 Intent

Encapsulate a request as an object, allowing requests to be parameterized, queued, logged, scheduled, and potentially undone.

# 🗁 The Problem

Consider a text editor that supports several operations:

* Copy text.
* Paste text.
* Cut text.
* Undo changes.
* Redo changes.
* Save documents.

A straightforward implementation might directly connect buttons to editor methods:

```typescript
class Editor {
  copy(): void {
    console.log("Copying text");
  }

  paste(): void {
    console.log("Pasting text");
  }

  cut(): void {
    console.log("Cutting text");
  }
}

const editor = new Editor();

editor.copy();
editor.paste();
```

As the application grows, this approach can create problems:

* UI components become tightly coupled to business logic.
* Operations cannot easily be queued or scheduled.
* Undo and redo functionality becomes difficult.
* Request history is difficult to maintain.
* Different invokers need to understand different operations.

# 🗁 Solution

Introduce a common command interface.

Each command encapsulates a specific operation and implements an `execute()` method.

The client creates commands and assigns them to an invoker. The invoker executes commands without knowing their internal implementation.

For example:

* `CopyCommand` performs copying.
* `PasteCommand` performs pasting.
* `CutCommand` performs cutting.
* `UndoCommand` reverses a previous operation.

# 🗁 Structure

The Command Pattern contains five primary participants:

* **Command:** Defines a common execution interface.
* **Concrete Command:** Implements a specific request and maintains the information needed to execute it.
* **Receiver:** Performs the actual business operation.
* **Invoker:** Triggers command execution without knowing the implementation details.
* **Client:** Creates commands and connects them to receivers and invokers.

# 🗁 Class Diagram

```mermaid
classDiagram
    class Command {
        <<interface>>
        +execute()
    }

    class ConcreteCommand {
        -receiver
        +execute()
    }

    class Receiver {
        +action()
    }

    class Invoker {
        -command
        +setCommand(command)
        +executeCommand()
    }

    class Client {
        +configure()
    }

    Command <|.. ConcreteCommand
    ConcreteCommand --> Receiver
    Invoker o--> Command
    Client --> ConcreteCommand
    Client --> Invoker
```

# 🗁 Execution Flow

```mermaid
sequenceDiagram
    participant Client
    participant Invoker
    participant Command
    participant Receiver

    Client->>Command: Create command
    Client->>Invoker: setCommand(command)
    Client->>Invoker: executeCommand()
    Invoker->>Command: execute()
    Command->>Receiver: Perform action
    Receiver-->>Command: Result
    Command-->>Invoker: Completed
    Invoker-->>Client: Completed
```

# 🗁 TypeScript Implementation

Consider a smart home application that controls lights.

**Command interface**

```typescript
interface Command {
  execute(): void;
}
```

**Receiver**

```typescript
class Light {
  turnOn(): void {
    console.log("Light turned ON");
  }

  turnOff(): void {
    console.log("Light turned OFF");
  }
}
```

**Concrete commands**

```typescript
class TurnOnCommand implements Command {
  constructor(
    private readonly light: Light
  ) {}

  execute(): void {
    this.light.turnOn();
  }
}

class TurnOffCommand implements Command {
  constructor(
    private readonly light: Light
  ) {}

  execute(): void {
    this.light.turnOff();
  }
}
```

**Invoker**

```typescript
class RemoteControl {
  private command?: Command;

  setCommand(command: Command): void {
    this.command = command;
  }

  pressButton(): void {
    if (!this.command) {
      throw new Error("No command configured");
    }

    this.command.execute();
  }
}
```

**Client code**

```typescript
const light = new Light();

const turnOn = new TurnOnCommand(light);
const turnOff = new TurnOffCommand(light);

const remote = new RemoteControl();

remote.setCommand(turnOn);
remote.pressButton();

remote.setCommand(turnOff);
remote.pressButton();
```

The remote control does not know how the light operates. It only knows how to execute a command.

# 🗁 Implementing Undo Operations

One important application of the Command Pattern is implementing undo functionality.

For reversible operations, define an `undo()` method.

**Command interface**

```typescript
interface ReversibleCommand {
  execute(): void;
  undo(): void;
}
```

**Receiver**

```typescript
class TextEditor {
  private content = "";

  append(text: string): void {
    this.content += text;
  }

  removeLast(length: number): void {
    this.content = this.content.slice(0, -length);
  }

  getContent(): string {
    return this.content;
  }
}
```

**Concrete command**

```typescript
class AppendTextCommand implements ReversibleCommand {
  constructor(
    private readonly editor: TextEditor,
    private readonly text: string
  ) {}

  execute(): void {
    this.editor.append(this.text);
  }

  undo(): void {
    this.editor.removeLast(this.text.length);
  }
}
```

**Invoker with history**

```typescript
class EditorHistory {
  private readonly history: ReversibleCommand[] = [];

  execute(command: ReversibleCommand): void {
    command.execute();

    this.history.push(command);
  }

  undo(): void {
    const command = this.history.pop();

    command?.undo();
  }
}
```

**Client code**

```typescript
const editor = new TextEditor();
const history = new EditorHistory();

history.execute(
  new AppendTextCommand(editor, "Hello")
);

history.execute(
  new AppendTextCommand(editor, " World")
);

console.log(editor.getContent());
// Hello World

history.undo();

console.log(editor.getContent());
// Hello
```

Each command contains enough information to reverse its own operation.

For more complex operations, undo logic may need to preserve previous values, selection ranges, or complete state snapshots rather than simply reversing an appended string.

# 🗁 Redo Operations

Redo functionality can be implemented by maintaining separate undo and redo stacks.

The general workflow is:

1. Execute a command and push it onto the undo stack.
2. Undo the latest command and move it to the redo stack.
3. Redo the latest undone command and move it back to the undo stack.
4. Clear the redo stack when a new command is executed after undoing previous operations.

```mermaid
flowchart TD
    A[Execute Command] --> B[Push to Undo Stack]
    B --> C{User Action}
    C -->|Undo| D[Pop Undo Stack]
    D --> E[Undo Operation]
    E --> F[Push to Redo Stack]
    C -->|Redo| G[Pop Redo Stack]
    G --> H[Execute Again]
    H --> B
    C -->|New Command| I[Clear Redo Stack]
    I --> A
```

# 🗁 Command Queue

Commands can be stored and executed later.

This is useful for:

* Background jobs.
* Task scheduling.
* Batch processing.
* Distributed job execution.
* Retry mechanisms.

Example:

```typescript
class CommandQueue {
  private readonly commands: Command[] = [];

  add(command: Command): void {
    this.commands.push(command);
  }

  executeAll(): void {
    while (this.commands.length > 0) {
      const command = this.commands.shift();

      command?.execute();
    }
  }
}
```

The queue separates command creation from command execution.

For production queues, consider persistence, retries, idempotency, failure handling, and concurrency limits.

# 🗁 Real-World Applications

**Text editors**

* Undo and redo.
* Copy and paste.
* Formatting operations.
* Document editing history.

**GUI applications**

* Button actions.
* Menu operations.
* Keyboard shortcuts.
* Toolbar commands.

**E-commerce systems**

* Place order.
* Cancel order.
* Apply discount.
* Process refund.

**Background processing**

* Send email.
* Generate report.
* Process uploaded file.
* Schedule a task.

**Distributed systems**

* Job queues.
* Event processing.
* Retryable operations.
* Deferred execution.

# 🗁 Command vs Other Patterns

| Pattern | Primary purpose |
|---|---|
| Command | Encapsulates a request as an object |
| Strategy | Encapsulates interchangeable algorithms |
| Observer | Notifies dependent objects about changes |
| Chain of Responsibility | Passes requests through handlers |
| Mediator | Centralizes communication between objects |

Command represents an operation that can be executed independently. Strategy represents an algorithm selected to perform a particular task.

# 🗁 Advantages

* Decouples request senders from request handlers.
* Encapsulates operations as independent objects.
* Supports undo and redo functionality.
* Enables command queues and scheduling.
* Supports logging and auditing.
* Makes operations easier to test independently.
* Allows commands to be stored and executed later.
* Supports retry mechanisms when operations are designed appropriately.

# 🗁 Disadvantages

* Introduces additional classes and objects.
* Can increase code complexity for simple operations.
* Command history may consume significant memory.
* Undo logic can be difficult for complex operations.
* Queued commands may become invalid if their required state changes.
* Distributed command execution requires additional reliability mechanisms.

# 🗁 When to Use

Use the Command Pattern when:

* Operations need to be represented as independent objects.
* You need undo and redo functionality.
* Requests must be queued or scheduled.
* You want to log or audit operations.
* Request execution should be separated from request creation.
* Different invokers need to execute the same commands.
* Commands need to be serialized or transmitted to another process.

Avoid it when a direct method call provides a simpler and clearer solution.

# 🗁 Best Practices

* Keep commands focused on one operation.
* Separate request execution from receiver business logic.
* Store only the data required to execute or reverse a command.
* Define clear error-handling behavior.
* Make retryable commands idempotent where possible.
* Consider transaction boundaries for operations that modify persistent data.
* Limit command-history memory consumption.
* Clear redo history after a new operation.
* Define behavior for commands that cannot be undone.
* Avoid placing excessive business logic inside invokers.
* Validate commands before execution when necessary.

# 🗁 Testing Command Implementations

Important test cases include:

**Execution**

* Executes the intended receiver operation.
* Passes the correct parameters.
* Handles invalid input.
* Propagates errors correctly.

**Undo and redo**

* Restores the expected previous state.
* Reapplies undone operations.
* Handles empty history correctly.
* Clears redo history after a new command.

**Queue processing**

* Executes commands in the intended order.
* Handles failed commands according to the queue policy.
* Does not silently lose pending commands.
* Supports retry and idempotency where required.

# 🗁 Practical Exercise

Build a command-based task management system.

Create the following commands:

* `CreateTaskCommand`
* `UpdateTaskCommand`
* `DeleteTaskCommand`
* `CompleteTaskCommand`

Implement:

* A `TaskRepository` receiver.
* A `Command` interface.
* An invoker that executes commands.
* A command history manager.

Requirements:

1. Each command should encapsulate its operation.
2. Commands should operate through the task repository.
3. Support undo for create, update, and delete operations.
4. Maintain command execution history.
5. Support redo operations.
6. Validate task identifiers and input data.
7. Write unit tests for execution, undo, and redo.

# 🗁 Knowledge Check

**What is the primary purpose of the Command Pattern?**

To encapsulate a request as an independent object.

**What is a receiver?**

The object that performs the actual operation requested by a command.

**What is an invoker?**

The object responsible for triggering command execution.

**How does Command support undo functionality?**

Commands store the information needed to reverse their operations through an undo method or equivalent mechanism.

**Can commands be queued?**

Yes. Command objects can be stored and executed later.

**How does Command differ from Strategy?**

Command encapsulates an operation or request, while Strategy encapsulates an interchangeable algorithm.

# 🗁 Key Takeaways

* Command is a behavioral design pattern.
* It encapsulates requests as independent objects.
* It separates request creation from request execution.
* It uses commands, receivers, invokers, and clients.
* It supports undo and redo functionality.
* It enables command queues, scheduling, and logging.
* It is useful in editors, GUI applications, job queues, and business workflows.
* Reliable command execution requires thoughtful error handling, idempotency, and transaction management.
