# Stack

A **Stack** is a linear data structure that follows the **Last In, First Out (LIFO)** principle. The last element inserted into the stack is the first element removed.

Stacks are fundamental data structures used in programming languages, operating systems, compilers, browsers, and application development.

They are particularly useful when operations must follow a reverse order, such as function execution, expression evaluation, undo operations, and backtracking.

# 🗁 What Is a Stack?

A stack stores elements in a sequence but restricts insertion and removal to one end, called the **top**.

The two primary operations are:

* **Push:** Add an element to the top.
* **Pop:** Remove the top element.

Another important operation is **Peek**, which returns the top element without removing it.

Example:

```text
Push 10
Push 20
Push 30

       TOP
        |
        v
      +----+
      | 30 |
      +----+
      | 20 |
      +----+
      | 10 |
      +----+
```

When `40` is pushed, it becomes the new top.

```text
       TOP
        |
        v
      +----+
      | 40 |
      +----+
      | 30 |
      +----+
      | 20 |
      +----+
      | 10 |
      +----+
```

When an element is popped, `40` is removed first.

# 🗁 LIFO Principle

LIFO means **Last In, First Out**.

The element added most recently is removed first.

Consider these operations:

```text
Push(10)
Push(20)
Push(30)
Pop()
Push(40)
Pop()
```

The stack changes as follows:

| Operation | Stack (Bottom to Top) | Result |
|---|---|---|
| Push(10) | `[10]` | Inserted |
| Push(20) | `[10, 20]` | Inserted |
| Push(30) | `[10, 20, 30]` | Inserted |
| Pop() | `[10, 20]` | 30 |
| Push(40) | `[10, 20, 40]` | Inserted |
| Pop() | `[10, 20]` | 40 |

The most recently inserted element is always removed first.

# 🗁 Stack Visualization

```mermaid
flowchart TD
    A["Empty Stack"] --> B["Push 10"]
    B --> C["Push 20"]
    C --> D["Push 30"]
    D --> E["Pop"]
    E --> F["30 Removed"]
    F --> G["Stack Contains 10 and 20"]
```

# 🗁 Core Stack Operations

A stack typically provides the following operations:

| Operation | Description | Time Complexity |
|---|---|---:|
| `push(value)` | Add an element to the top | O(1) |
| `pop()` | Remove and return the top element | O(1) |
| `peek()` | Return the top element without removing it | O(1) |
| `isEmpty()` | Check whether the stack is empty | O(1) |
| `size()` | Return the number of elements | O(1) |
| `clear()` | Remove all elements | O(1) or O(n), depending on implementation |
| `search(value)` | Find an element | O(n) |

The complexity of individual operations depends on the underlying implementation.

# 🗁 Stack Implementations

A stack can be implemented using different data structures.

**Array-based stack**

Uses an array to store elements. The end of the array represents the top of the stack.

Advantages:

* Simple implementation.
* Efficient access to the top element.
* Good memory locality.
* Dynamic arrays can grow automatically.

**Linked-list-based stack**

Uses nodes connected through references. The head of the linked list represents the top.

Advantages:

* Dynamic memory allocation.
* No need for contiguous storage.
* Constant-time insertion and removal at the head.

The following diagram illustrates the difference:

```mermaid
flowchart TD
    A["Stack Abstract Data Type"] --> B["Array-Based Implementation"]
    A --> C["Linked-List-Based Implementation"]

    B --> D["Array"]
    D --> E["Top at Array End"]

    C --> F["Linked Nodes"]
    F --> G["Top at Head Node"]
```

# 🗁 Stack in TypeScript

JavaScript and TypeScript arrays already provide the operations needed to implement a stack.

```typescript
const stack: number[] = [];

stack.push(10);
stack.push(20);
stack.push(30);

console.log(stack);
// [10, 20, 30]

console.log(stack.pop());
// 30

console.log(stack.at(-1));
// 20
```

The `push()` method inserts at the end, while `pop()` removes the last element.

Both operations have amortized O(1) time complexity with a dynamic array.

# 🗁 Real-World Applications

Stacks are widely used in software development.

**Function call management**

Programming language runtimes use call stacks to manage function execution, local variables, and return addresses.

**Undo and redo**

Text editors and design applications use stack-like structures to track previous operations and restore earlier states.

**Browser navigation**

Navigation history can be modeled using stacks to support backward and forward movement.

**Expression evaluation**

Compilers and calculators use stacks to evaluate arithmetic expressions and manage operators.

**Parentheses matching**

Compilers and parsers use stacks to verify properly nested brackets and parentheses.

**Backtracking**

Algorithms use stacks to explore possible solutions and return to previous states.

**Depth-First Search**

Graph and tree traversal algorithms use stacks to explore nodes before returning to earlier branches.

# 🗁 Stack vs Queue

Stacks and queues are both linear data structures, but they follow different ordering principles.

| Property | Stack | Queue |
|---|---|---|
| Ordering principle | LIFO | FIFO |
| Insertion | Top | Rear |
| Removal | Top | Front |
| Primary insertion operation | Push | Enqueue |
| Primary removal operation | Pop | Dequeue |
| Common applications | Undo, recursion, DFS | Scheduling, buffering, BFS |

A stack removes the newest element first, while a queue removes the oldest element first.

# 🗁 Stack Overflow and Underflow

Two important stack conditions are overflow and underflow.

**Stack overflow**

Occurs when an insertion exceeds the stack's capacity.

This is relevant to fixed-capacity stack implementations and runtime call-stack limits.

**Stack underflow**

Occurs when attempting to remove or inspect an element from an empty stack.

A robust implementation should define how these conditions are handled.

For example:

```typescript
const stack: number[] = [];

const value = stack.pop();

if (value === undefined) {
  console.log("Stack is empty");
}
```

# 🗁 Complexity Analysis

For a typical array-based stack:

| Operation | Average / Amortized Time | Auxiliary Space |
|---|---:|---:|
| Push | O(1) amortized | O(1) per insertion |
| Pop | O(1) | O(1) |
| Peek | O(1) | O(1) |
| isEmpty | O(1) | O(1) |
| Size | O(1) | O(1) |
| Search | O(n) | O(1) |

The stack itself requires O(n) storage for `n` elements.

A dynamic array may occasionally resize, making an individual push operation O(n), but the amortized insertion complexity remains O(1).

# 🗁 Stack Learning Roadmap

This section covers stack fundamentals, implementations, algorithms, and practical problem-solving techniques.

| File | Topic | Main Focus |
|---|---|---|
| `01-stack-fundamentals.md` | Stack Fundamentals | LIFO, operations, properties, and applications |
| `02-stack-implementation.md` | Stack Implementation | Array-based and linked-list-based stacks |
| `03-monotonic-stack.md` | Monotonic Stack | Increasing and decreasing stack patterns |
| `04-expression-evaluation.md` | Expression Evaluation | Infix, postfix, prefix, and evaluation |
| `05-parentheses-matching.md` | Parentheses Matching | Balanced brackets and nested expressions |
| `06-undo-and-backtracking.md` | Undo and Backtracking | History management and state restoration |
| `07-stack-problems.md` | Stack Problems | Common algorithmic problems and patterns |

# 🗁 Prerequisites

Before studying stack algorithms, you should understand:

* Arrays and dynamic arrays.
* Linked lists and node references.
* Basic loops and conditional statements.
* Functions and recursion.
* Time and space complexity.
* TypeScript classes, generics, and interfaces.

# 🗁 Learning Objectives

After completing this section, you should be able to:

* Explain the LIFO principle.
* Identify situations where stacks are appropriate.
* Implement stacks using arrays and linked lists.
* Analyze stack operation complexity.
* Understand monotonic stack algorithms.
* Evaluate arithmetic expressions using stacks.
* Validate balanced parentheses and brackets.
* Implement undo and backtracking mechanisms.
* Solve common stack-based algorithmic problems.
* Recognize stack usage in language runtimes and application architecture.

# 🗁 Key Takeaways

* A stack is a linear data structure based on LIFO ordering.
* Push inserts an element at the top.
* Pop removes the top element.
* Peek reads the top element without removing it.
* Array-based and linked-list-based implementations are common.
* Basic stack operations generally take O(1) time.
* Stacks are essential for recursion, expression evaluation, parsing, undo operations, and backtracking.
* Understanding stack behavior provides a foundation for more advanced algorithms.
