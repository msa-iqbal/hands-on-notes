# Stack Implementation

A stack is an abstract data type that follows the **Last In, First Out (LIFO)** principle. Its implementation determines how elements are stored, accessed, inserted, and removed.

The two most common implementation strategies are:

* **Array-based stack:** Stores elements in a contiguous, dynamically or statically allocated array.
* **Linked-list-based stack:** Stores elements in individually allocated nodes connected through references.

Both implementations provide constant-time insertion and removal at the top when designed correctly.

### 🖆 Learning Objectives

By the end of this document, you should understand:

* How to implement a stack using an array.
* How to implement a stack using a linked list.
* How to implement bounded and dynamically growing stacks.
* How to handle empty-stack conditions.
* How to compare implementation trade-offs.
* How to select an appropriate implementation.

# 🗁 Array-Based Stack

An array-based stack uses an array to store elements and a variable to track the top position.

The top position represents the index of the most recently inserted element.

### 🖆 Internal Structure

Consider the following stack:

```text
Bottom                  Top
  |                      |
  v                      v
+----+----+----+----+----+
| 10 | 20 | 30 | 40 | 50 |
+----+----+----+----+----+
   0    1    2    3    4

top = 4
```

When an element is pushed, it is placed after the current top.

When an element is popped, the current top element is removed and the top position decreases.

### 🖆 Implementation Using a TypeScript Array

JavaScript and TypeScript arrays provide built-in methods that make stack implementation straightforward.

```typescript
class ArrayStack<T> {
  private items: T[] = [];

  push(value: T): void {
    this.items.push(value);
  }

  pop(): T | undefined {
    return this.items.pop();
  }

  peek(): T | undefined {
    return this.items[this.items.length - 1];
  }

  isEmpty(): boolean {
    return this.items.length === 0;
  }

  size(): number {
    return this.items.length;
  }

  clear(): void {
    this.items.length = 0;
  }
}
```

### 🖆 Using the Array-Based Stack

```typescript
const stack = new ArrayStack<number>();

stack.push(10);
stack.push(20);
stack.push(30);

console.log(stack.peek()); // 30
console.log(stack.pop());  // 30
console.log(stack.pop());  // 20

console.log(stack.size());    // 1
console.log(stack.isEmpty()); // false
```

### 🖆 Understanding the Operations

**Push**

Adds an element to the end of the array.

```typescript
push(value: T): void {
  this.items.push(value);
}
```

**Pop**

Removes and returns the last element.

```typescript
pop(): T | undefined {
  return this.items.pop();
}
```

**Peek**

Returns the last element without removing it.

```typescript
peek(): T | undefined {
  return this.items[this.items.length - 1];
}
```

**Clear**

Removes all elements from the stack.

```typescript
clear(): void {
  this.items.length = 0;
}
```

Setting the array length to zero removes its elements and releases references held by the array.

### 🖆 Complexity Analysis

| Operation | Time Complexity |
|---|---|
| Push | O(1) amortized |
| Pop | O(1) |
| Peek | O(1) |
| Is Empty | O(1) |
| Size | O(1) |
| Clear | O(n) in general |

Array insertion is amortized O(1) because an occasional capacity expansion may require copying existing elements.

# 🗁 Dynamically Growing Array Stack

A dynamic array automatically increases its capacity when it becomes full.

This approach allows the stack to grow without requiring the caller to specify a maximum size.

### 🖆 Capacity Expansion

Suppose the initial capacity is four:

```text
Initial capacity:

+----+----+----+----+
| 10 | 20 | 30 | 40 |
+----+----+----+----+
```

When another element is inserted, the implementation allocates a larger array and copies the existing elements.

```text
Expanded capacity:

+----+----+----+----+----+----+----+----+
| 10 | 20 | 30 | 40 | 50 |    |    |    |
+----+----+----+----+----+----+----+----+
```

A common strategy doubles the capacity whenever the array becomes full.

### 🖆 Dynamic Array Stack Implementation

The following implementation manages its own capacity rather than relying on the built-in array's automatic growth.

```typescript
class DynamicArrayStack<T> {
  private items: (T | undefined)[];
  private count = 0;

  constructor(initialCapacity = 4) {
    if (!Number.isInteger(initialCapacity) || initialCapacity < 1) {
      throw new Error("Initial capacity must be a positive integer.");
    }

    this.items = new Array<T | undefined>(initialCapacity);
  }

  push(value: T): void {
    if (this.count === this.items.length) {
      this.resize(this.items.length * 2);
    }

    this.items[this.count] = value;
    this.count++;
  }

  pop(): T | undefined {
    if (this.isEmpty()) {
      return undefined;
    }

    this.count--;

    const value = this.items[this.count];
    this.items[this.count] = undefined;

    return value;
  }

  peek(): T | undefined {
    if (this.isEmpty()) {
      return undefined;
    }

    return this.items[this.count - 1];
  }

  isEmpty(): boolean {
    return this.count === 0;
  }

  size(): number {
    return this.count;
  }

  capacity(): number {
    return this.items.length;
  }

  clear(): void {
    this.items.fill(undefined);
    this.count = 0;
  }

  private resize(newCapacity: number): void {
    const newItems = new Array<T | undefined>(newCapacity);

    for (let i = 0; i < this.count; i++) {
      newItems[i] = this.items[i];
    }

    this.items = newItems;
  }
}
```

### 🖆 Why Track Size Separately?

The `count` variable represents the number of elements currently stored.

The array length represents allocated capacity.

These values are different:

```text
Capacity = 8
Count    = 5

+----+----+----+----+----+----+----+----+
| 10 | 20 | 30 | 40 | 50 |    |    |    |
+----+----+----+----+----+----+----+----+
  <------ Active elements ------>

  <--------- Allocated capacity --------->
```

This separation allows the implementation to distinguish occupied positions from unused storage.

### 🖆 Amortized Analysis

When capacity doubles, resizing requires copying all existing elements.

However, resizing does not happen on every insertion.

For example:

| Insertion | Capacity | Resize Required |
|---|---:|---|
| 1 | 4 | No |
| 2 | 4 | No |
| 3 | 4 | No |
| 4 | 4 | No |
| 5 | 8 | Yes |
| 6 | 8 | No |
| 7 | 8 | No |
| 8 | 8 | No |
| 9 | 16 | Yes |

Although an individual push can take O(n) during resizing, the amortized time complexity of push remains O(1).

# 🗁 Linked-List-Based Stack

A linked-list-based stack stores elements in nodes.

Each node contains:

* A value.
* A reference to the next node.

The stack maintains a reference to its top node.

### 🖆 Internal Structure

```text
Top
 |
 v
+------+------+
|  30  |   o-----> +------+------+
+------+------+   |  20  |   o-----> +------+------+
                  +------+------+   |  10  | null |
                                   +------+------+
```

The first node represents the top of the stack.

New elements are inserted at the beginning of the linked list.

Removing an element also removes the first node.

### 🖆 Node Implementation

```typescript
class StackNode<T> {
  constructor(
    public value: T,
    public next: StackNode<T> | null = null
  ) {}
}
```

The node stores its value and a reference to the next node.

### 🖆 Linked-List Stack Implementation

```typescript
class LinkedListStack<T> {
  private top: StackNode<T> | null = null;
  private count = 0;

  push(value: T): void {
    const newNode = new StackNode(value, this.top);

    this.top = newNode;
    this.count++;
  }

  pop(): T | undefined {
    if (this.top === null) {
      return undefined;
    }

    const value = this.top.value;

    this.top = this.top.next;
    this.count--;

    return value;
  }

  peek(): T | undefined {
    return this.top?.value;
  }

  isEmpty(): boolean {
    return this.top === null;
  }

  size(): number {
    return this.count;
  }

  clear(): void {
    this.top = null;
    this.count = 0;
  }
}
```

### 🖆 Using the Linked-List Stack

```typescript
const stack = new LinkedListStack<string>();

stack.push("A");
stack.push("B");
stack.push("C");

console.log(stack.peek()); // C
console.log(stack.pop());  // C
console.log(stack.pop());  // B

console.log(stack.size()); // 1

stack.clear();

console.log(stack.isEmpty()); // true
```

### 🖆 How Push Works

A new node is created and connected to the current top node.

```typescript
push(value: T): void {
  const newNode = new StackNode(value, this.top);

  this.top = newNode;
  this.count++;
}
```

Before insertion:

```text
top
 |
 v
[20] -> [10] -> null
```

After pushing `30`:

```text
top
 |
 v
[30] -> [20] -> [10] -> null
```

### 🖆 How Pop Works

The current top node is removed by moving the top reference to the next node.

```typescript
pop(): T | undefined {
  if (this.top === null) {
    return undefined;
  }

  const value = this.top.value;

  this.top = this.top.next;
  this.count--;

  return value;
}
```

Before removal:

```text
top
 |
 v
[30] -> [20] -> [10] -> null
```

After removal:

```text
top
 |
 v
[20] -> [10] -> null
```

The removed node becomes eligible for garbage collection when no other references point to it.

### 🖆 Complexity Analysis

| Operation | Time Complexity |
|---|---|
| Push | O(1) |
| Pop | O(1) |
| Peek | O(1) |
| Is Empty | O(1) |
| Size | O(1) |
| Clear | O(1) to release the stack's references |

The `clear()` operation disconnects the stack from its nodes in O(1). Actual memory reclamation is handled by the garbage collector and may happen later.

# 🗁 Bounded Stack

A bounded stack has a predefined maximum capacity.

Unlike a dynamically growing stack, it cannot accept additional elements after reaching its limit.

Bounded stacks are useful when memory usage must remain predictable.

### 🖆 Bounded Stack Implementation

```typescript
class BoundedStack<T> {
  private items: (T | undefined)[];
  private count = 0;

  constructor(private readonly maxSize: number) {
    if (!Number.isInteger(maxSize) || maxSize < 1) {
      throw new Error("Maximum size must be a positive integer.");
    }

    this.items = new Array<T | undefined>(maxSize);
  }

  push(value: T): void {
    if (this.isFull()) {
      throw new Error("Stack overflow: maximum capacity reached.");
    }

    this.items[this.count] = value;
    this.count++;
  }

  pop(): T | undefined {
    if (this.isEmpty()) {
      return undefined;
    }

    this.count--;

    const value = this.items[this.count];
    this.items[this.count] = undefined;

    return value;
  }

  peek(): T | undefined {
    if (this.isEmpty()) {
      return undefined;
    }

    return this.items[this.count - 1];
  }

  isEmpty(): boolean {
    return this.count === 0;
  }

  isFull(): boolean {
    return this.count === this.maxSize;
  }

  size(): number {
    return this.count;
  }

  capacity(): number {
    return this.maxSize;
  }
}
```

### 🖆 Overflow and Underflow

**Stack overflow** occurs when an insertion is attempted on a full bounded stack.

**Stack underflow** occurs when a removal is attempted on an empty stack.

This implementation throws an error for overflow and returns `undefined` for underflow.

```typescript
const stack = new BoundedStack<number>(2);

stack.push(10);
stack.push(20);

// Throws an error because the stack is full.
stack.push(30);
```

# 🗁 Error Handling Strategies

Stack implementations need a clearly defined policy for empty-stack operations and capacity violations.

Common strategies include:

| Strategy | Behavior |
|---|---|
| Return `undefined` | Indicates that no element is available |
| Return `null` | Uses a distinct empty-result value |
| Throw an exception | Signals an invalid operation |
| Return a result object | Separates success and failure explicitly |

### 🖆 Result-Based Error Handling

For applications where `undefined` could be a valid stored value, a result object provides an unambiguous way to represent success and failure.

```typescript
type StackResult<T> =
  | { success: true; value: T }
  | { success: false };

class SafeStack<T> {
  private items: T[] = [];

  push(value: T): void {
    this.items.push(value);
  }

  pop(): StackResult<T> {
    if (this.items.length === 0) {
      return { success: false };
    }

    return {
      success: true,
      value: this.items.pop()!
    };
  }

  peek(): StackResult<T> {
    if (this.items.length === 0) {
      return { success: false };
    }

    return {
      success: true,
      value: this.items[this.items.length - 1]
    };
  }
}
```

Usage:

```typescript
const stack = new SafeStack<number>();

stack.push(100);

const result = stack.pop();

if (result.success) {
  console.log(result.value);
} else {
  console.log("Stack is empty.");
}
```

The discriminated union allows TypeScript to narrow the result type automatically.

# 🗁 Array vs Linked-List Implementation

Both implementations satisfy the stack abstract data type, but their memory layouts and performance characteristics differ.

### 🖆 Comparison

| Characteristic | Array-Based | Linked-List-Based |
|---|---|---|
| Storage | Contiguous array storage | Individual nodes |
| Push | O(1) amortized | O(1) |
| Pop | O(1) | O(1) |
| Peek | O(1) | O(1) |
| Memory overhead | Usually lower | Additional node references |
| Capacity | May require resizing | Grows node by node |
| Memory locality | Generally better | Generally poorer |
| Maximum capacity | Limited by array/runtime constraints | Limited by available memory |
| Implementation | Simpler | More pointer management |

### 🖆 When to Use an Array-Based Stack

Choose an array-based implementation when:

* The stack is expected to grow dynamically.
* Memory efficiency and cache locality matter.
* A maximum capacity is known.
* The runtime already provides efficient array operations.
* Simplicity and maintainability are priorities.

### 🖆 When to Use a Linked-List-Based Stack

Choose a linked-list-based implementation when:

* Elements need to be allocated individually.
* Avoiding array resizing is important.
* The number of elements changes frequently.
* The implementation must not depend on contiguous storage.

A linked-list stack does not require resizing, but each element requires additional memory for its node and reference.

# 🗁 Practical Applications

Stack implementations are useful in many software engineering scenarios.

### 🖆 Function Call Management

Programming language runtimes use call stacks to manage function execution contexts.

```typescript
function first(): void {
  second();
}

function second(): void {
  third();
}

function third(): void {
  console.log("Execution completed");
}

first();
```

Conceptual call stack:

```mermaid
flowchart TB
    A["first()"] --> B["second()"]
    B --> C["third()"]
    C --> D["Return"]
```

Each function call adds an execution context, and returning from a function removes it.

### 🖆 Browser Navigation

A browser can use a stack-like structure to represent navigation history.

```typescript
const history = new ArrayStack<string>();

history.push("/home");
history.push("/products");
history.push("/products/123");

console.log(history.pop()); // /products/123
console.log(history.peek()); // /products
```

A complete browser history system generally maintains both backward and forward navigation states rather than relying on only one stack.

### 🖆 Undo Operations

Text editors can store previous actions in a stack.

```typescript
interface EditorAction {
  type: string;
  previousValue: string;
}

const undoStack = new ArrayStack<EditorAction>();

undoStack.push({
  type: "insert",
  previousValue: "Hello"
});

const lastAction = undoStack.pop();

if (lastAction) {
  console.log("Undo:", lastAction.type);
}
```

### 🖆 Expression Evaluation

Compilers and interpreters use stacks for expression evaluation, operand management, and parsing.

For example, postfix expression evaluation:

```text
5 3 + 2 *
```

The stack stores intermediate operands and results.

```mermaid
flowchart TD
    A["Read 5"] --> B["Push 5"]
    B --> C["Read 3"]
    C --> D["Push 3"]
    D --> E["Read +"]
    E --> F["Pop 3 and 5; calculate 8"]
    F --> G["Push 8"]
    G --> H["Read 2 and push"]
    H --> I["Read *; calculate 16"]
    I --> J["Final result: 16"]
```

# 🗁 Best Practices

Follow these practices when implementing stacks in production applications:

* Keep the top of the stack directly accessible.
* Ensure push and pop operate on the same end of the underlying structure.
* Define empty-stack behavior explicitly.
* Avoid exposing the internal storage array.
* Track the element count when it improves access to size information.
* Release references to removed elements when using manually managed array storage.
* Validate bounded-stack capacity.
* Use generic types to support different element types safely.
* Prefer an existing, well-tested implementation when a custom data structure is unnecessary.
* Document whether operations return `undefined`, throw errors, or use result objects.

# 🗁 Summary

A stack can be implemented using arrays or linked lists while preserving the same LIFO behavior.

Key takeaways:

* Array-based stacks use an array and a top position.
* Dynamic arrays grow their capacity when required.
* Linked-list stacks insert and remove nodes at the head.
* Bounded stacks enforce a fixed maximum capacity.
* Push, pop, and peek can all operate in O(1) time.
* Dynamic array insertion is O(1) amortized.
* The appropriate implementation depends on memory requirements, capacity constraints, and application behavior.

Understanding these implementations provides the foundation for more specialized stack techniques, including monotonic stacks, expression evaluation, and backtracking.
