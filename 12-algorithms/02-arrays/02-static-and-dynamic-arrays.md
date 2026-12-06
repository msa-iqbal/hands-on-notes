# Static and Dynamic Arrays

Arrays are commonly classified by how their storage capacity is managed. A **static array** has a fixed capacity after allocation, while a **dynamic array** can grow when additional elements need to be stored.

Understanding this distinction is important when selecting data structures, designing memory-efficient systems, and analyzing the performance of insertion and deletion operations.

This document explains fixed-capacity and resizable arrays, their memory behavior, resizing strategies, amortized complexity, and a practical dynamic-array implementation in TypeScript.

# 🗁 Static Arrays

A static array is a sequence of elements stored in a fixed-size block of memory. Its capacity is determined when the array is created and cannot be increased without allocating new storage.

Conceptually, if an array has a capacity of five, it can hold at most five elements.

```text
Index:     0      1      2      3      4
        +------+------+------+------+------+
Array:  |  10  |  20  |  30  |  40  |  50  |
        +------+------+------+------+------+
```

Each element can be accessed directly using its index.

### 🖆 Characteristics

* **Fixed capacity:** The number of available element positions is established during allocation.
* **Contiguous storage:** Elements occupy consecutive memory locations in conventional low-level array implementations.
* **Constant-time indexing:** Accessing an element by index takes \(O(1)\) time.
* **No automatic growth:** Inserting an element beyond the allocated capacity requires a different storage allocation.
* **Predictable storage:** The allocated capacity is known in advance.

### 🖆 Memory Address Calculation

In a conventional contiguous array, the address of an element can be calculated using the base address and element size.

\[
Address(A[i]) = BaseAddress + (i \times ElementSize)
\]

For example, suppose:

* Base address = 1000
* Element size = 4 bytes
* Index = 3

Then:

\[
Address(A[3]) = 1000 + (3 \times 4)
\]

\[
Address(A[3]) = 1012
\]

This direct address calculation is why indexed access is constant-time.

### 🖆 Static Array Example

Languages such as C support fixed-size arrays:

```c
#include <stdio.h>

int main(void) {
    int numbers[5] = {10, 20, 30, 40, 50};

    printf("%d\n", numbers[2]);

    return 0;
}
```

The array has five element positions. Its capacity cannot be extended by assigning another element to it.

### 🖆 Static Arrays in TypeScript

JavaScript does not provide a general-purpose, low-level fixed-capacity array equivalent to a C array.

TypeScript can express fixed-length tuples at the type level:

```typescript
const coordinates: [number, number] = [10, 20];

coordinates[0] = 15;

// Compile-time error: the tuple has exactly two positions.
coordinates.push(30);
```

A tuple provides a fixed-length type contract, but it is still backed by a JavaScript array at runtime. It should not be confused with a low-level fixed-size memory allocation.

Typed arrays provide another useful fixed-length representation:

```typescript
const numbers = new Int32Array(5);

numbers[0] = 10;
numbers[1] = 20;
numbers[2] = 30;

console.log(numbers[1]); // 20
console.log(numbers.length); // 5
```

A typed array has a fixed number of elements and a specific numeric element type. Its underlying `ArrayBuffer` has a fixed byte length unless a resizable buffer is explicitly used. A typed array itself does not grow when an element is assigned beyond its existing length.

# 🗁 Dynamic Arrays

A dynamic array is an array-like data structure that can automatically increase its storage capacity when more elements are appended.

Unlike a fixed-capacity array, a dynamic array manages two separate values:

* **Length:** The number of elements currently stored.
* **Capacity:** The number of elements that can be stored before resizing is required.

For example, a dynamic array might have a capacity of eight but contain only five elements.

```text
Length = 5
Capacity = 8

Index:     0      1      2      3      4      5      6      7
        +------+------+------+------+------+------+------+------+
Array:  |  10  |  20  |  30  |  40  |  50  |      |      |      |
        +------+------+------+------+------+------+------+------+
         <------ Used elements ------> <--- Available space --->
```

The unused positions are reserved storage. They allow new elements to be appended without allocating a larger storage area on every operation.

### 🖆 Characteristics

* **Resizable capacity:** Storage can grow when the current capacity is exhausted.
* **Efficient indexed access:** Access by index is generally \(O(1)\).
* **Efficient append:** Appending is amortized \(O(1)\) when a geometric growth strategy is used.
* **Occasional expensive resizing:** A resize requires allocating new storage and copying existing elements.
* **Extra allocated space:** Capacity can exceed the current number of elements.

### 🖆 Length Versus Capacity

Length and capacity describe different properties.

| Property | Meaning |
|---|---|
| Length | Number of elements currently stored |
| Capacity | Number of elements the allocated storage can accommodate |
| Available capacity | Capacity minus length |
| Full array | Length equals capacity |
| Empty array | Length equals zero |

For example:

```text
Capacity = 10
Length   = 6

Available capacity = 10 - 6 = 4
```

Four additional elements can be appended before resizing becomes necessary.

### 🖆 Dynamic Arrays in JavaScript and TypeScript

JavaScript's built-in `Array` is a dynamic array-like collection.

```typescript
const numbers: number[] = [];

numbers.push(10);
numbers.push(20);
numbers.push(30);

console.log(numbers.length); // 3

numbers.push(40);

console.log(numbers); // [10, 20, 30, 40]
```

The array can grow as elements are added.

However, JavaScript does not expose the internal storage capacity of a normal array. The `length` property represents its logical length, not necessarily its allocated capacity.

JavaScript engines may use different internal representations and optimization strategies. Therefore, a JavaScript array should not be assumed to behave exactly like a manually managed contiguous array in a low-level language.

# 🗁 How Dynamic Array Resizing Works

When a dynamic array becomes full, it must obtain additional storage before appending another element.

A common strategy is to allocate a new array with twice the previous capacity.

Suppose the initial capacity is four:

```text
Initial capacity = 4

+----+----+----+----+
| 10 | 20 | 30 | 40 |
+----+----+----+----+
```

The array is full. When another element is appended, the implementation allocates storage with capacity eight.

```text
New capacity = 8

+----+----+----+----+----+----+----+----+
| 10 | 20 | 30 | 40 |    |    |    |    |
+----+----+----+----+----+----+----+----+
```

The existing elements are copied into the new storage, and the new element is appended.

```text
After appending 50

+----+----+----+----+----+----+----+----+
| 10 | 20 | 30 | 40 | 50 |    |    |    |
+----+----+----+----+----+----+----+----+
```

The old storage can then be released when it is no longer referenced.

### 🖆 Resizing Process

```mermaid
flowchart TD
    A["Append a new element"] --> B{"Is length equal to capacity?"}
    B -->|No| C["Store element in available position"]
    B -->|Yes| D["Allocate larger storage"]
    D --> E["Copy existing elements"]
    E --> F["Replace old storage"]
    F --> C
    C --> G["Increase logical length"]
    G --> H["Operation complete"]
```

### 🖆 Capacity Growth Strategies

Different growth strategies can be used to determine the next capacity.

**Fixed increment**

Increase capacity by a constant amount.

\[
NewCapacity = OldCapacity + k
\]

For example:

```text
5 → 10 → 15 → 20 → 25
```

This strategy is simple but inefficient for large arrays because it can require frequent copying.

**Geometric growth**

Multiply the current capacity by a constant growth factor.

\[
NewCapacity = OldCapacity \times r
\]

Where \(r\) is greater than one.

Common examples:

```text
Growth factor 2:

4 → 8 → 16 → 32 → 64

Growth factor 1.5:

4 → 6 → 9 → 13 → 20
```

Geometric growth reduces the frequency of resizing and provides amortized constant-time append operations.

### 🖆 Growth Factor Trade-Offs

| Growth factor | Advantage | Disadvantage |
|---|---|---|
| 1.25 | Less unused capacity | More frequent resizing |
| 1.5 | Moderate memory overhead | More copying than doubling |
| 2 | Fewer resizing operations | Potentially more unused capacity |

The best growth factor depends on memory constraints, allocation costs, and workload characteristics.

# 🗁 Amortized Analysis of Dynamic Arrays

Appending to a dynamic array does not always take constant time.

Most append operations simply place an element in an available position. However, when the array is full, resizing requires copying all existing elements.

Consider a dynamic array that doubles its capacity:

| Append operation | Capacity before append | Elements copied |
|---|---:|---:|
| 1 | 1 | 0 |
| 2 | 1 | 1 |
| 3 | 2 | 2 |
| 4 | 4 | 0 |
| 5 | 4 | 4 |
| 6 | 8 | 0 |
| 7 | 8 | 0 |
| 8 | 8 | 0 |
| 9 | 8 | 8 |

Most operations perform no copying. Only occasional operations incur the cost of resizing.

### 🖆 Why Append Is Amortized O(1)

Suppose the initial capacity is one and the array doubles whenever it becomes full.

For \(n\) appended elements, the total number of copied elements is bounded by:

\[
1 + 2 + 4 + 8 + \cdots + 2^k
\]

This is a geometric series.

If the final capacity is approximately \(n\), the total copying cost is bounded by:

\[
1 + 2 + 4 + \cdots < 2n
\]

There are also \(n\) ordinary element insertions.

Therefore, the total work is bounded by a constant multiple of \(n\):

\[
T(n) = O(n)
\]

The average cost per append across the sequence is:

\[
\frac{T(n)}{n} = O(1)
\]

Thus:

* Worst-case cost of an individual append during resizing: \(O(n)\).
* Amortized cost per append over a sequence of operations: \(O(1)\).

Amortized analysis does not mean every append takes constant time. It means the average cost over a sequence of operations is constant under the assumed growth strategy.

# 🗁 Dynamic Array Implementation in TypeScript

JavaScript's built-in arrays already provide dynamic resizing. However, implementing a dynamic array manually helps demonstrate how length, capacity, storage allocation, and resizing work together.

The following implementation uses a generic type so that it can store values of different types.

### 🖆 Implementation

```typescript
class DynamicArray<T> {
    private items: (T | undefined)[];
    private size: number;

    constructor(initialCapacity: number = 4) {
        if (
            !Number.isInteger(initialCapacity) ||
            initialCapacity < 1
        ) {
            throw new Error(
                "Initial capacity must be a positive integer."
            );
        }

        this.items = new Array<T | undefined>(initialCapacity);
        this.size = 0;
    }

    get length(): number {
        return this.size;
    }

    get capacity(): number {
        return this.items.length;
    }

    isEmpty(): boolean {
        return this.size === 0;
    }

    private resize(newCapacity: number): void {
        const newItems: (T | undefined)[] =
            new Array<T | undefined>(newCapacity);

        for (let i = 0; i < this.size; i++) {
            newItems[i] = this.items[i];
        }

        this.items = newItems;
    }

    private ensureCapacity(): void {
        if (this.size < this.capacity) {
            return;
        }

        const newCapacity = this.capacity * 2;

        this.resize(newCapacity);
    }

    append(value: T): void {
        this.ensureCapacity();

        this.items[this.size] = value;
        this.size++;
    }

    get(index: number): T {
        if (index < 0 || index >= this.size) {
            throw new RangeError("Index out of bounds.");
        }

        return this.items[index] as T;
    }

    set(index: number, value: T): void {
        if (index < 0 || index >= this.size) {
            throw new RangeError("Index out of bounds.");
        }

        this.items[index] = value;
    }

    pop(): T | undefined {
        if (this.isEmpty()) {
            return undefined;
        }

        this.size--;

        const value = this.items[this.size];

        // Release the reference held by the unused position.
        this.items[this.size] = undefined;

        return value as T;
    }

    toArray(): T[] {
        return this.items.slice(0, this.size) as T[];
    }
}
```

### 🖆 Using the Dynamic Array

```typescript
const numbers = new DynamicArray<number>(2);

numbers.append(10);
numbers.append(20);

console.log(numbers.length);   // 2
console.log(numbers.capacity); // 2

// Capacity is full, so appending triggers resizing.
numbers.append(30);

console.log(numbers.length);   // 3
console.log(numbers.capacity); // 4

console.log(numbers.get(0));   // 10
console.log(numbers.get(2));   // 30

numbers.set(1, 25);

console.log(numbers.toArray());
// [10, 25, 30]

const removed = numbers.pop();

console.log(removed);          // 30
console.log(numbers.length);   // 2
console.log(numbers.capacity); // 4
```

### 🖆 Implementation Details

**Internal storage**

```typescript
private items: (T | undefined)[];
```

The internal array represents allocated storage. Positions beyond the logical length are unused.

**Logical size**

```typescript
private size: number;
```

This tracks how many elements are currently stored.

**Capacity**

```typescript
get capacity(): number {
    return this.items.length;
}
```

The backing array's length represents its allocated capacity in this implementation.

**Resizing**

```typescript
private resize(newCapacity: number): void {
    const newItems: (T | undefined)[] =
        new Array<T | undefined>(newCapacity);

    for (let i = 0; i < this.size; i++) {
        newItems[i] = this.items[i];
    }

    this.items = newItems;
}
```

Resizing creates a new backing array, copies the active elements, and replaces the previous storage reference.

**Capacity checking**

```typescript
private ensureCapacity(): void {
    if (this.size < this.capacity) {
        return;
    }

    this.resize(this.capacity * 2);
}
```

The capacity doubles only when the array is full.

**Appending**

```typescript
append(value: T): void {
    this.ensureCapacity();

    this.items[this.size] = value;
    this.size++;
}
```

The implementation ensures enough storage exists before writing the new element.

**Removing the last element**

```typescript
pop(): T | undefined {
    if (this.isEmpty()) {
        return undefined;
    }

    this.size--;

    const value = this.items[this.size];
    this.items[this.size] = undefined;

    return value as T;
}
```

The method reduces the logical size and clears the unused position. It does not shrink the allocated capacity.

**Converting to a normal array**

```typescript
toArray(): T[] {
    return this.items.slice(0, this.size) as T[];
}
```

The `slice()` method creates a shallow copy containing only active elements. It does not expose the unused capacity.

### 🖆 Implementation Complexity

| Operation | Time complexity | Explanation |
|---|---|---|
| `get(index)` | \(O(1)\) | Direct indexed access |
| `set(index, value)` | \(O(1)\) | Direct indexed update |
| `append(value)` | Amortized \(O(1)\) | Occasional resizing and copying |
| `append(value)` during resize | \(O(n)\) | Copies existing elements |
| `pop()` | \(O(1)\) | Removes the last element |
| `resize()` | \(O(n)\) | Copies active elements |
| `toArray()` | \(O(n)\) | Copies active elements |
| `isEmpty()` | \(O(1)\) | Checks logical size |
| `length` | \(O(1)\) | Returns stored size |
| `capacity` | \(O(1)\) | Returns backing storage length |

The backing storage requires \(O(C)\) space, where \(C\) is its capacity. The active elements occupy \(O(n)\) space, where \(n\) is the logical length.

# 🗁 Static Arrays vs Dynamic Arrays

Both structures provide indexed access, but they differ in how storage is allocated and managed.

| Feature | Static array | Dynamic array |
|---|---|---|
| Capacity | Fixed | Resizable |
| Length | Bounded by capacity | Can grow |
| Indexed access | \(O(1)\) | \(O(1)\) |
| Append | Requires available capacity | Amortized \(O(1)\) |
| Resizing | Not automatic | Automatic or explicitly managed |
| Memory allocation | Predictable | May allocate additional storage |
| Memory overhead | Usually minimal unused capacity | May reserve unused capacity |
| Implementation | Simpler | More complex |
| Typical use | Fixed-size data | Variable-size collections |

# 🗁 Advantages and Disadvantages

### 🖆 Static Arrays

**Advantages**

* Predictable capacity and storage requirements.
* Simple memory management.
* Constant-time indexed access.
* No resizing overhead.
* Suitable for fixed-size data structures.

**Disadvantages**

* Capacity cannot grow automatically.
* Choosing a capacity that is too small can limit the application.
* Choosing a capacity that is too large can waste memory.
* Insertion and deletion may require shifting elements.

### 🖆 Dynamic Arrays

**Advantages**

* Adapt to changing collection sizes.
* Provide efficient indexed access.
* Support amortized constant-time append.
* Reduce the need to predict collection size in advance.
* Offer a convenient foundation for lists, stacks, and other structures.

**Disadvantages**

* Resizing occasionally requires copying elements.
* Unused capacity consumes memory.
* Growth strategies introduce implementation complexity.
* A resizing operation can cause a temporary allocation peak because old and new storage coexist during copying.

# 🗁 Practical Applications

### 🖆 Static Array Use Cases

Static arrays are useful when the required number of elements is known and remains fixed.

Examples include:

* Fixed-size coordinate representations.
* Image pixel buffers with predetermined dimensions.
* Embedded systems with strict memory constraints.
* Numeric processing with fixed-size buffers.
* Low-level data structures requiring predictable allocation.

### 🖆 Dynamic Array Use Cases

Dynamic arrays are useful when the collection size changes during execution.

Examples include:

* User-generated lists.
* Search results.
* API response collections.
* Application state collections.
* Stack implementations.
* In-memory caches.
* Collections of records loaded from a database.

# 🗁 Key Takeaways

* A static array has a fixed capacity after allocation.
* A dynamic array can increase its capacity when needed.
* Length represents active elements; capacity represents available storage.
* Geometric growth reduces the frequency of resizing.
* Doubling capacity provides amortized \(O(1)\) append performance.
* An individual append can still take \(O(n)\) time when resizing occurs.
* JavaScript arrays are dynamic array-like collections, but their internal capacity is not exposed.
* Typed arrays provide fixed-length, typed numeric storage.
* A manually implemented dynamic array makes capacity management and amortized analysis explicit.

# 🗁 Practice Exercises

### 🖆 Conceptual Exercises

* Explain the difference between array length and capacity.
* Why does a dynamic array need additional storage when it becomes full?
* Why is doubling capacity more efficient than increasing capacity by one element?
* Explain why an append operation can have \(O(n)\) worst-case time but amortized \(O(1)\) time.
* What is the difference between a TypeScript tuple and a typed array?

### 🖆 Coding Exercises

**Exercise: Track capacity changes**

Create a dynamic array with an initial capacity of two. Append ten elements and record the capacity after every append.

Expected growth pattern:

```text
2 → 2 → 4 → 4 → 8 → 8 → 8 → 8 → 16 → 16
```

**Exercise: Implement automatic shrinking**

Extend the `DynamicArray<T>` implementation so that it reduces capacity when the array becomes sufficiently empty.

Requirements:

* Shrink when the logical size is at most one-quarter of capacity.
* Reduce capacity by half.
* Never shrink below the initial capacity.
* Avoid repeated resizing around the same occupancy threshold.

**Exercise: Compare growth strategies**

Implement two dynamic arrays:

* One that increases capacity by a fixed amount.
* One that doubles capacity.

Append the same number of elements to both and count how many elements each implementation copies during resizing.

**Exercise: Build a fixed-capacity array**

Implement a generic fixed-capacity array in TypeScript with:

* A constructor accepting the capacity.
* `get(index)`.
* `set(index, value)`.
* `length`.
* Bounds validation.
* No automatic resizing.

Compare its behavior with the dynamic-array implementation.
