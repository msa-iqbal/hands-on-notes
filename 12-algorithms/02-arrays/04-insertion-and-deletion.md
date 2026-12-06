# Array Insertion and Deletion

Array insertion and deletion are fundamental operations used to modify the contents of an array.

**Insertion** adds a new element at a specified position, while **deletion** removes an existing element from a specified position.

Unlike accessing an element by index, inserting or deleting elements in the middle of an array may require shifting other elements to maintain their order.

Understanding these operations is essential for analyzing array performance and selecting appropriate data structures.

# 🗁 Array Insertion

Array insertion means adding a new element to an existing array.

An element can be inserted at different positions:

* At the beginning.
* At the end.
* At a specific index.
* Before or after a particular element.

### 🖆 Insertion at the Beginning

Consider the following array:

```typescript
const numbers: number[] = [20, 30, 40, 50];
```

Insert `10` at index `0`.

Before insertion:

```text
Index:     0      1      2      3
        +------+------+------+------+
Array:  |  20  |  30  |  40  |  50  |
        +------+------+------+------+
```

All existing elements must move one position to the right.

After insertion:

```text
Index:     0      1      2      3      4
        +------+------+------+------+------+
Array:  |  10  |  20  |  30  |  40  |  50  |
        +------+------+------+------+------+
```

### 🖆 Implementation

```typescript
function insertAtBeginning<T>(
    array: T[],
    value: T
): T[] {
    array.unshift(value);

    return array;
}

const numbers = [20, 30, 40, 50];

insertAtBeginning(numbers, 10);

console.log(numbers);
// [10, 20, 30, 40, 50]
```

The `unshift()` method inserts one or more elements at the beginning of an array.

Time complexity: \(O(n)\), because existing elements may need to shift.

### 🖆 Insertion at the End

Appending an element adds it after the last existing element.

Before insertion:

```text
Index:     0      1      2
        +------+------+------+
Array:  |  10  |  20  |  30  |
        +------+------+------+
```

Insert `40`.

After insertion:

```text
Index:     0      1      2      3
        +------+------+------+------+
Array:  |  10  |  20  |  30  |  40  |
        +------+------+------+------+
```

### 🖆 Implementation

```typescript
function insertAtEnd<T>(
    array: T[],
    value: T
): T[] {
    array.push(value);

    return array;
}

const numbers = [10, 20, 30];

insertAtEnd(numbers, 40);

console.log(numbers);
// [10, 20, 30, 40]
```

For a dynamic array, appending is amortized \(O(1)\). An individual append may take \(O(n)\) when resizing occurs.

### 🖆 Insertion at a Specific Index

Suppose we want to insert `25` at index `2`.

Before insertion:

```text
Index:     0      1      2      3
        +------+------+------+------+
Array:  |  10  |  20  |  30  |  40  |
        +------+------+------+------+
```

The elements starting at index `2` must shift one position to the right.

After insertion:

```text
Index:     0      1      2      3      4
        +------+------+------+------+------+
Array:  |  10  |  20  |  25  |  30  |  40  |
        +------+------+------+------+------+
```

### 🖆 Implementation Using splice()

JavaScript provides `splice()` to insert elements at a specified index.

```typescript
function insertAt<T>(
    array: T[],
    index: number,
    value: T
): void {
    if (index < 0 || index > array.length) {
        throw new RangeError("Invalid insertion index.");
    }

    array.splice(index, 0, value);
}

const numbers = [10, 20, 30, 40];

insertAt(numbers, 2, 25);

console.log(numbers);
// [10, 20, 25, 30, 40]
```

The `splice()` method modifies the original array.

Its parameters are:

```typescript
array.splice(start, deleteCount, item1, item2, ...);
```

For insertion:

* `start`: Index where insertion begins.
* `deleteCount`: Number of existing elements to remove.
* Additional arguments: Elements to insert.

Using `deleteCount = 0` inserts elements without deleting existing ones.

### 🖆 Manual Insertion Algorithm

The following implementation demonstrates how insertion works by shifting elements manually.

```typescript
function insertManually<T>(
    array: T[],
    index: number,
    value: T
): T[] {
    if (index < 0 || index > array.length) {
        throw new RangeError("Invalid insertion index.");
    }

    const result = new Array<T>(array.length + 1);

    for (let i = 0; i < index; i++) {
        result[i] = array[i];
    }

    result[index] = value;

    for (let i = index; i < array.length; i++) {
        result[i + 1] = array[i];
    }

    return result;
}

const numbers = [10, 20, 30, 40];

const updated = insertManually(numbers, 2, 25);

console.log(updated);
// [10, 20, 25, 30, 40]

console.log(numbers);
// [10, 20, 30, 40]
```

This implementation creates a new array rather than modifying the original array.

Time complexity: \(O(n)\).

Additional space complexity: \(O(n)\).

# 🗁 Array Deletion

Array deletion means removing an element from an existing array.

An element can be deleted from:

* The beginning.
* The end.
* A specific index.
* A position determined by a value or condition.

When an element is removed from the middle or beginning, the elements after it generally shift left to fill the gap.

### 🖆 Deletion from the Beginning

Consider:

```text
Index:     0      1      2      3
        +------+------+------+------+
Array:  |  10  |  20  |  30  |  40  |
        +------+------+------+------+
```

Remove the first element.

After deletion:

```text
Index:     0      1      2
        +------+------+------+
Array:  |  20  |  30  |  40  |
        +------+------+------+
```

### 🖆 Implementation

```typescript
function deleteFromBeginning<T>(
    array: T[]
): T | undefined {
    return array.shift();
}

const numbers = [10, 20, 30, 40];

const removed = deleteFromBeginning(numbers);

console.log(removed); // 10
console.log(numbers); // [20, 30, 40]
```

The `shift()` method removes the first element and shifts the remaining elements toward the beginning.

Time complexity: \(O(n)\).

### 🖆 Deletion from the End

Removing the final element does not require shifting the remaining elements.

Before deletion:

```text
Index:     0      1      2      3
        +------+------+------+------+
Array:  |  10  |  20  |  30  |  40  |
        +------+------+------+------+
```

After deleting the last element:

```text
Index:     0      1      2
        +------+------+------+
Array:  |  10  |  20  |  30  |
        +------+------+------+
```

### 🖆 Implementation

```typescript
function deleteFromEnd<T>(
    array: T[]
): T | undefined {
    return array.pop();
}

const numbers = [10, 20, 30, 40];

const removed = deleteFromEnd(numbers);

console.log(removed); // 40
console.log(numbers); // [10, 20, 30]
```

The `pop()` method removes and returns the last element.

Time complexity: \(O(1)\) for the ordinary array operation.

### 🖆 Deletion at a Specific Index

Suppose we want to remove the element at index `2`.

Before deletion:

```text
Index:     0      1      2      3      4
        +------+------+------+------+------+
Array:  |  10  |  20  |  30  |  40  |  50  |
        +------+------+------+------+------+
```

After removing `30`:

```text
Index:     0      1      2      3
        +------+------+------+------+
Array:  |  10  |  20  |  40  |  50  |
        +------+------+------+------+
```

The elements after the deleted index shift one position to the left.

### 🖆 Implementation Using splice()

```typescript
function deleteAt<T>(
    array: T[],
    index: number
): T | undefined {
    if (index < 0 || index >= array.length) {
        throw new RangeError("Invalid deletion index.");
    }

    return array.splice(index, 1)[0];
}

const numbers = [10, 20, 30, 40, 50];

const removed = deleteAt(numbers, 2);

console.log(removed); // 30
console.log(numbers); // [10, 20, 40, 50]
```

The `splice()` method removes elements and returns them in a new array.

Time complexity: \(O(n)\) in the general case.

### 🖆 Manual Deletion Algorithm

The following implementation demonstrates deletion by shifting elements manually.

```typescript
function deleteManually<T>(
    array: T[],
    index: number
): T[] {
    if (index < 0 || index >= array.length) {
        throw new RangeError("Invalid deletion index.");
    }

    const result = new Array<T>(array.length - 1);

    for (let i = 0; i < index; i++) {
        result[i] = array[i];
    }

    for (let i = index + 1; i < array.length; i++) {
        result[i - 1] = array[i];
    }

    return result;
}

const numbers = [10, 20, 30, 40, 50];

const updated = deleteManually(numbers, 2);

console.log(updated);
// [10, 20, 40, 50]

console.log(numbers);
// [10, 20, 30, 40, 50]
```

This implementation creates a new array and copies every element except the deleted one.

Time complexity: \(O(n)\).

Additional space complexity: \(O(n)\).

# 🗁 How Element Shifting Works

Array insertion and deletion depend heavily on element shifting.

### 🖆 Shifting Elements Right

To insert an element at an existing index, elements must move toward higher indexes.

For example, inserting `25` at index `2`:

```text
Initial:
[10, 20, 30, 40, 50]

Shift right:
[10, 20, 30, 40, 50, _]
         ↑   ↑   ↑
        Move elements right

Insert:
[10, 20, 25, 30, 40, 50]
```

When implementing this operation in an existing fixed-capacity buffer, shifting should happen from right to left. Otherwise, moving an element could overwrite a value that has not yet been moved.

### 🖆 Shifting Elements Left

To delete an element, later elements move toward lower indexes.

For example, deleting the element at index `2`:

```text
Initial:
[10, 20, 30, 40, 50]

Shift left:
[10, 20, 40, 50, _]
         ←   ←

Final:
[10, 20, 40, 50]
```

When manually shifting elements left, iterate from the deleted index toward the end.

### 🖆 Insertion and Deletion Flowchart

```mermaid
flowchart TD
    A["Start"] --> B{"Operation?"}
    B -->|Insert| C["Validate insertion index"]
    B -->|Delete| D["Validate deletion index"]
    C --> E["Shift existing elements right"]
    E --> F["Place new element"]
    D --> G["Save element to remove"]
    G --> H["Shift later elements left"]
    H --> I["Decrease logical length"]
    F --> J["Operation complete"]
    I --> J
```

# 🗁 Array Insertion and Deletion Complexity

The time complexity depends on the position where the operation occurs and whether the array requires shifting or resizing.

### 🖆 Insertion Complexity

| Operation | Time complexity | Reason |
|---|---:|---|
| Insert at beginning | \(O(n)\) | Shifts existing elements |
| Insert at middle | \(O(n)\) | Shifts subsequent elements |
| Append at end | Amortized \(O(1)\) | Usually writes at the next available position |
| Append during resize | \(O(n)\) | Allocates and copies elements |
| Insert into fixed-capacity buffer at end | \(O(1)\) | Writes into an available position |

### 🖆 Deletion Complexity

| Operation | Time complexity | Reason |
|---|---:|---|
| Delete from beginning | \(O(n)\) | Shifts remaining elements |
| Delete from middle | \(O(n)\) | Shifts subsequent elements |
| Delete from end | \(O(1)\) | Removes the final element |
| Delete by value | \(O(n)\) | May require searching and shifting |

### 🖆 Why Beginning Insertion Is O(n)

When inserting at index zero, all \(n\) existing elements may need to move.

\[
T(n) = n + 1
\]

Ignoring constant factors:

\[
T(n) = O(n)
\]

### 🖆 Why End Deletion Is O(1)

Removing the last element does not require shifting any remaining elements.

Only the logical length needs to be updated.

\[
T(n) = O(1)
\]

# 🗁 Optimizing Array Insertion and Deletion

Some applications do not require preserving the order of elements. In those cases, insertion and deletion can sometimes be optimized.

### 🖆 Deletion Without Preserving Order

Suppose we have:

```typescript
const numbers = [10, 20, 30, 40, 50];
```

We want to delete the element at index `1`.

Instead of shifting every later element, we can replace the deleted element with the last element and remove the last position.

```typescript
function deleteUnordered<T>(
    array: T[],
    index: number
): T | undefined {
    if (index < 0 || index >= array.length) {
        throw new RangeError("Invalid deletion index.");
    }

    const removed = array[index];
    const lastIndex = array.length - 1;

    array[index] = array[lastIndex];
    array.pop();

    return removed;
}

const numbers = [10, 20, 30, 40, 50];

const removed = deleteUnordered(numbers, 1);

console.log(removed); // 20
console.log(numbers); // [10, 50, 30, 40]
```

The order of elements changes, but deletion avoids shifting all subsequent elements.

Time complexity: \(O(1)\) for the deletion itself, assuming the index is already known and the array is a standard dynamic array.

This technique is useful when:

* Element order does not matter.
* Fast removal is more important than preserving sequence order.
* The array is used as an unordered collection.

It is not suitable when the application depends on maintaining the original element order.

### 🖆 Choosing the Right Operation

| Requirement | Recommended operation |
|---|---|
| Add an element at the end | `push()` |
| Remove the last element | `pop()` |
| Add an element at the beginning | `unshift()` |
| Remove the first element | `shift()` |
| Insert at an index | `splice()` |
| Delete at an index | `splice()` |
| Remove elements without preserving order | Replace with last element, then `pop()` |
| Create a modified copy | Use copying or transformation methods |

# 🗁 Common Mistakes

### 🖆 Invalid Index Handling

An insertion index can range from zero through the current array length.

A deletion index must be between zero and the last existing index.

For an array of length five:

| Operation | Valid indexes |
|---|---|
| Insertion | 0 through 5 |
| Deletion | 0 through 4 |

Always validate indexes when implementing custom array operations.

### 🖆 Forgetting to Shift Elements

Directly assigning a value to an occupied index replaces the existing element rather than inserting a new one.

```typescript
const numbers = [10, 20, 30];

numbers[1] = 25;

console.log(numbers);
// [10, 25, 30]
```

This is an update, not an insertion.

### 🖆 Ignoring Array Mutation

Methods such as `push()`, `pop()`, `shift()`, `unshift()`, and `splice()` modify the original array.

If the original collection must remain unchanged, create a copy or use a non-mutating approach.

### 🖆 Confusing Length with Capacity

A JavaScript array's `length` property represents its logical length, not an exposed internal storage capacity.

Do not assume that increasing or decreasing `length` directly performs the same operations as a manually managed dynamic-array implementation.

# 🗁 Key Takeaways

* Insertion adds an element to an array.
* Deletion removes an element from an array.
* Inserting at the beginning or middle generally requires shifting elements right.
* Deleting from the beginning or middle generally requires shifting elements left.
* Appending to a dynamic array is amortized \(O(1)\).
* Removing the last element is \(O(1)\).
* Insertion and deletion at arbitrary positions are generally \(O(n)\).
* `splice()` supports insertion and deletion at specific indexes.
* Deletion can be optimized to \(O(1)\) when element order does not matter.
* Index validation prevents out-of-bounds operations.

# 🗁 Practice Exercises

### 🖆 Beginner Exercises

**Insert at the Beginning**

Implement a function that inserts a value at index zero without using `unshift()`.

**Insert at the End**

Implement a function that appends an element without using `push()`.

**Delete the First Element**

Implement a function that removes the first element without using `shift()`.

**Delete the Last Element**

Implement a function that removes the last element without using `pop()`.

### 🖆 Intermediate Exercises

**Insert at Any Position**

Implement an insertion function using an in-place shifting algorithm. Assume the array has enough available capacity in its backing storage.

**Delete at Any Position**

Implement an in-place deletion algorithm that shifts elements left and updates the logical length.

**Insert Multiple Elements**

Implement a function that inserts several elements at a specified index while preserving their original order.

**Remove All Occurrences**

Implement a function that removes every occurrence of a target value from an array.

**Delete Without Preserving Order**

Implement constant-time deletion when the target index is already known and element order does not matter.

### 🖆 Advanced Exercises

**Dynamic Array Insertion**

Extend the `DynamicArray<T>` implementation from the previous document with:

* `insert(index, value)`.
* `delete(index)`.
* Automatic resizing when capacity is exhausted.
* Index validation.
* Correct logical length management.

**Dynamic Array Shrinking**

Extend the dynamic array to reduce capacity when the number of elements becomes sufficiently small.

Requirements:

* Shrink when size is at most one-quarter of capacity.
* Reduce capacity by half.
* Never shrink below the initial capacity.
* Avoid excessive resizing.

**Insertion Performance Comparison**

Compare inserting 1,000, 10,000, and 100,000 elements at the beginning and end of an array.

Explain why the performance differs.

**Deletion Performance Comparison**

Compare ordered deletion with unordered deletion.

Measure the number of elements shifted and explain the trade-offs.
