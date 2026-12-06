# Stack Fundamentals

A stack is a fundamental linear data structure that organizes elements according to the **Last In, First Out (LIFO)** principle.

The most recently inserted element is the first one removed. All insertion and removal operations occur at one end of the structure, called the **top**.

Stacks are used extensively in algorithm design, programming language runtimes, expression processing, parsing, browser navigation, and application state management.

# 🗁 Stack Definition

A stack is an abstract data type (ADT) that defines how elements are inserted, accessed, and removed.

The stack does not require a particular internal implementation. It can be implemented using:

* Dynamic arrays.
* Fixed-size arrays.
* Singly linked lists.
* Other structures that support efficient access to the top element.

The defining property is its LIFO behavior, not its underlying storage mechanism.

# 🗁 Understanding LIFO

LIFO stands for Last In, First Out.

Consider inserting three elements:

```typescript
stack.push(10);
stack.push(20);
stack.push(30);
```

The stack becomes:

```text
        TOP
         |
         v
      +------+
      |  30  |
      +------+
      |  20  |
      +------+
      |  10  |
      +------+
```

Removing an element returns `30`, because it was inserted last.

```typescript
const removed = stack.pop();

console.log(removed);
// 30
```

The stack now contains:

```text
        TOP
         |
         v
      +------+
      |  20  |
      +------+
      |  10  |
      +------+
```

The oldest element remains at the bottom until all newer elements have been removed.

# 🗁 Stack Terminology

| Term | Description |
|---|---|
| Stack | The complete linear data structure |
| Top | The position of the most recently inserted element |
| Push | Insert an element |
| Pop | Remove and return the top element |
| Peek | Read the top element without removing it |
| Underflow | Attempt to access or remove an element from an empty stack |
| Overflow | Attempt to exceed the capacity of a bounded stack |
| Capacity | Maximum number of elements a bounded stack can hold |
| Size | Current number of stored elements |
| Empty stack | A stack containing no elements |

# 🗁 Fundamental Stack Operations

A standard stack exposes a small set of operations.

**Push**

Adds a new element to the top.

```typescript
stack.push(40);
```

**Pop**

Removes and returns the top element.

```typescript
const value = stack.pop();
```

If the stack is empty, JavaScript's array `pop()` returns `undefined`.

**Peek**

Returns the top element without modifying the stack.

```typescript
const top = stack.at(-1);
```

**isEmpty**

Checks whether the stack contains any elements.

```typescript
const isEmpty = stack.length === 0;
```

**Size**

Returns the number of elements.

```typescript
const size = stack.length;
```

**Clear**

Removes all elements.

```typescript
stack.length = 0;
```

# 🗁 Stack Operation Flow

```mermaid
flowchart TD
    A["Stack"] --> B{"Requested Operation"}
    B -->|Push| C["Insert at Top"]
    B -->|Pop| D{"Is Stack Empty?"}
    B -->|Peek| E{"Is Stack Empty?"}
    B -->|Size| F["Return Element Count"]
    B -->|isEmpty| G["Check Element Count"]

    D -->|No| H["Remove and Return Top"]
    D -->|Yes| I["Underflow / Empty Result"]

    E -->|No| J["Return Top Without Removing"]
    E -->|Yes| K["Empty Result"]
```

# 🗁 Stack as an Abstract Data Type

An abstract data type describes the behavior of a data structure independently of its implementation.

A generic stack can be described through the following interface:

```typescript
interface Stack<T> {
  push(value: T): void;

  pop(): T | undefined;

  peek(): T | undefined;

  isEmpty(): boolean;

  size(): number;

  clear(): void;
}
```

The interface specifies the expected operations without specifying whether elements are stored in an array or linked list.

This separation is useful in software architecture because application code can depend on the stack contract instead of its internal representation.

# 🗁 Stack Invariants

An invariant is a property that must remain true throughout the operation of a data structure.

Important stack invariants include:

* Only the top element is directly accessible through the stack interface.
* Push adds exactly one element.
* Successful pop removes exactly one element.
* Peek does not change the stack.
* The size never becomes negative.
* An empty stack has no top element.
* The order of elements follows LIFO behavior.

For an array-based stack, the top element is usually located at index `size - 1`.

```typescript
const stack = [10, 20, 30];

const topIndex = stack.length - 1;

console.log(stack[topIndex]);
// 30
```

# 🗁 Stack Implementations

Different implementations provide the same abstract behavior but have different storage characteristics.

**Array-based stack**

Uses an array to store elements.

```text
Index:    0    1    2
        +----+----+----+
        | 10 | 20 | 30 |
        +----+----+----+
                       ^
                      TOP
```

Characteristics:

* Elements are stored in indexed positions.
* The top is at the end of the array.
* Push and pop are generally efficient.
* Dynamic arrays may occasionally resize.

**Linked-list-based stack**

Uses nodes connected through references.

```text
TOP
 |
 v
+----+     +----+     +----+
| 30 | --> | 20 | --> | 10 | --> null
+----+     +----+     +----+
```

Characteristics:

* Each node stores a value and a reference to the next node.
* The head represents the top.
* Push and pop operate at the head.
* Additional memory is required for node references.

# 🗁 Stack vs Array

An array is a general-purpose indexed collection, while a stack restricts access according to LIFO behavior.

| Property | Array | Stack |
|---|---|---|
| Access by index | Yes | Not part of the standard interface |
| Insertion location | Flexible | Top only |
| Removal location | Flexible | Top only |
| Ordering | Indexed sequence | LIFO |
| Random access | O(1) | Not supported by the ADT |
| Common implementation | Dynamic or fixed array | Array or linked list |

A stack can be implemented using an array, but an array is not inherently a stack.

# 🗁 Stack vs Queue

Stacks and queues are both linear data structures, but their removal order differs.

<grid columns={2} gap={3}>
  <grid-item>
    **Stack — LIFO**

    <box border radius="lg" padding={2} gap={1}>
      <box background="surface-tertiary" radius="sm" padding={2} align="center">30 — Removed first</box>
      <box background="surface-secondary" radius="sm" padding={2} align="center">20</box>
      <box background="surface-secondary" radius="sm" padding={2} align="center">10 — Added first</box>
      <caption>Insertion and removal at the same end</caption>
    </box>
  </grid-item>
  <grid-item>
    **Queue — FIFO**

    <box border radius="lg" padding={2} gap={1}>
      <box background="surface-secondary" radius="sm" padding={2} align="center">10 — Removed first</box>
      <box background="surface-secondary" radius="sm" padding={2} align="center">20</box>
      <box background="surface-tertiary" radius="sm" padding={2} align="center">30 — Added last</box>
      <caption>Insertion and removal at opposite ends</caption>
    </box>
  </grid-item>
</grid>

| Property | Stack | Queue |
|---|---|---|
| Principle | LIFO | FIFO |
| Insertion | Top | Rear |
| Removal | Top | Front |
| Typical operation | Push / Pop | Enqueue / Dequeue |
| Example | Undo history | Task scheduling |

# 🗁 Stack Overflow

Stack overflow occurs when an operation attempts to exceed the available capacity of a bounded stack.

For example, a fixed-capacity stack with a maximum capacity of three cannot accept a fourth element.

```text
Capacity: 3

       TOP
        |
        v
     +------+
     |  30  |
     +------+
     |  20  |
     +------+
     |  10  |
     +------+

Push(40) -> Overflow
```

In a fixed-size implementation, overflow must be handled explicitly.

Dynamic arrays usually grow when additional capacity is required, so they do not have the same fixed-capacity limitation under normal operation.

However, JavaScript runtimes still impose practical memory and array-size limits.

# 🗁 Stack Underflow

Stack underflow occurs when an operation attempts to remove or access an element from an empty stack.

Example:

```typescript
const stack: number[] = [];

const value = stack.pop();

console.log(value);
// undefined
```

A custom stack can explicitly define its behavior for empty operations.

Possible strategies include:

* Return `undefined`.
* Return a success/failure result.
* Throw an exception.
* Use an optional result type.

The correct approach depends on the application's requirements.

# 🗁 Call Stack

A call stack is a runtime mechanism used by programming languages to manage active function calls.

When a function calls another function, the runtime tracks the execution context of the active calls.

A simplified call-stack frame may contain:

* Return address or continuation information.
* Function arguments.
* Local variables.
* Execution state.
* References to relevant runtime data.

Example:

```typescript
function first(): void {
  second();
}

function second(): void {
  third();
}

function third(): void {
  console.log("Executing third");
}

first();
```

The logical call sequence is:

```text
first()
  |
  v
second()
  |
  v
third()
  |
  v
Return to second()
  |
  v
Return to first()
```

The call stack grows as functions are invoked and unwinds as they return.

```mermaid
flowchart TD
    A["Call first()"] --> B["Call second()"]
    B --> C["Call third()"]
    C --> D["Execute third()"]
    D --> E["Return to second()"]
    E --> F["Return to first()"]
    F --> G["Execution Complete"]
```

A deeply recursive function can exceed the runtime's available call-stack capacity and cause a stack overflow error.

# 🗁 Recursion and Stack Behavior

Recursion occurs when a function calls itself.

Each recursive call creates another active execution context.

Example:

```typescript
function countdown(n: number): void {
  if (n <= 0) {
    return;
  }

  console.log(n);

  countdown(n - 1);
}

countdown(3);
```

The calls are:

```text
countdown(3)
  countdown(2)
    countdown(1)
      countdown(0)
```

After reaching the base case, execution returns through the previous calls.

The call stack follows LIFO behavior because the most recent function call finishes first.

For recursion depth `n`, the auxiliary call-stack space is generally O(n).

# 🗁 Common Stack Applications

Stacks solve a wide range of practical programming problems.

**Expression evaluation**

Stacks help evaluate postfix and prefix expressions and convert between expression notations.

**Parentheses matching**

Stacks track opening parentheses, brackets, and braces until their corresponding closing symbols are encountered.

**Undo and redo**

Stacks preserve previous application states or operations.

**Browser history**

Navigation systems can model backward and forward history using stack-like structures.

**Depth-First Search**

DFS uses a stack to explore a path before returning to earlier branches.

**Backtracking**

Stacks preserve previous decisions so an algorithm can return to an earlier state.

**Syntax parsing**

Compilers and interpreters use stack-based techniques to process nested structures and grammar rules.

**Reversing data**

Pushing elements and then popping them naturally reverses their order.

# 🗁 Stack Complexity

For an array-based stack, the typical complexities are:

| Operation | Time Complexity | Auxiliary Space |
|---|---:|---:|
| Push | O(1) amortized | O(1) per insertion |
| Pop | O(1) | O(1) |
| Peek | O(1) | O(1) |
| isEmpty | O(1) | O(1) |
| Size | O(1) | O(1) |
| Clear | O(1) in a logical reset | O(1) |
| Search | O(n) | O(1) |

The complete stack requires O(n) storage for `n` elements.

An individual dynamic-array push can occasionally take O(n) during resizing, but the amortized complexity remains O(1).

# 🗁 When to Use a Stack

A stack is appropriate when:

* The newest item must be processed first.
* Operations must be reversed.
* Previous states need to be restored.
* Nested structures must be processed.
* Recursive execution needs to be modeled iteratively.
* A depth-first traversal is required.
* An algorithm needs to backtrack through previous decisions.

A stack is usually not the right choice when elements must be processed in arrival order. A queue is more suitable for FIFO workflows.

# 🗁 Common Mistakes

* Treating a stack like an unrestricted indexed array.
* Removing an element from the bottom instead of the top.
* Forgetting to handle an empty stack.
* Assuming every stack has unlimited capacity.
* Confusing stack overflow with stack underflow.
* Assuming all stack implementations have identical memory behavior.
* Ignoring call-stack growth in recursive algorithms.
* Using a queue when LIFO behavior is required.

# 🗁 Best Practices

* Define the stack's behavior for empty operations.
* Keep insertion and removal restricted to the top.
* Prefer an explicit stack abstraction when multiple parts of an application share stack behavior.
* Use generics to support different element types.
* Maintain clear size and capacity invariants.
* Analyze amortized complexity for dynamic-array implementations.
* Consider recursion depth when designing recursive algorithms.
* Use a bounded stack when application requirements impose a maximum size.

# 🗁 Key Takeaways

* A stack is a linear abstract data type based on LIFO ordering.
* The top is the only position used for standard insertion and removal.
* Push inserts an element, pop removes it, and peek reads it.
* Stacks can be implemented using arrays or linked lists.
* Standard stack operations generally take O(1) time.
* Stack overflow and underflow represent different failure conditions.
* The runtime call stack manages active function calls.
* Stacks are essential for recursion, parsing, expression evaluation, DFS, undo operations, and backtracking.

# 🗁 Practice Exercises

* Explain the LIFO principle using a sequence of push and pop operations.
* Implement a stack using a TypeScript array.
* Implement a generic stack interface.
* Identify the top element after a sequence of operations.
* Handle pop and peek operations on an empty stack.
* Implement a fixed-capacity stack and detect overflow.
* Trace the call stack of a recursive function.
* Explain why recursion can cause stack overflow.
* Compare array-based and linked-list-based stack implementations.
* Identify real-world problems where a stack is more suitable than a queue.
