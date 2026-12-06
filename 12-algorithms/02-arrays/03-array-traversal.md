# Array Traversal

Array traversal is the process of visiting elements in an array one by one to perform an operation on each element.

Traversal is one of the most fundamental array operations. Searching, filtering, updating, counting, aggregation, and many other algorithms rely on traversing arrays.

For example, consider an array containing five numbers:

```typescript
const numbers: number[] = [10, 20, 30, 40, 50];
```

Traversing the array means visiting each element, typically from the first index to the last.

```text
Index:     0      1      2      3      4
        +------+------+------+------+------+
Array:  |  10  |  20  |  30  |  40  |  50  |
        +------+------+------+------+------+
           ↓      ↓      ↓      ↓      ↓
        Visit  Visit  Visit  Visit  Visit
```

# 🗁 Understanding Array Traversal

An array stores elements at indexed positions. Traversal uses these indexes to access each element.

For an array with length \(n\), valid indexes are:

\[
0, 1, 2, \ldots, n-1
\]

A basic traversal starts at index zero and continues until the final valid index.

### 🖆 Basic Traversal Example

```typescript
const numbers: number[] = [10, 20, 30, 40, 50];

for (let i = 0; i < numbers.length; i++) {
    console.log(numbers[i]);
}
```

Output:

```text
10
20
30
40
50
```

The loop performs the following operations:

1. Initialize the index to zero.
2. Check whether the index is smaller than the array length.
3. Access the element at the current index.
4. Perform the required operation.
5. Increment the index.
6. Repeat until the condition becomes false.

### 🖆 Traversal Flowchart

```mermaid
flowchart TD
    A["Start"] --> B["Initialize index = 0"]
    B --> C{"index < array.length?"}
    C -->|Yes| D["Access array[index]"]
    D --> E["Process current element"]
    E --> F["Increment index"]
    F --> C
    C -->|No| G["End"]
```

# 🗁 Forward Traversal

Forward traversal visits elements from the first index to the last index.

It is the most common traversal direction.

### 🖆 Using a For Loop

```typescript
function traverseForward<T>(items: T[]): void {
    for (let i = 0; i < items.length; i++) {
        console.log(items[i]);
    }
}

traverseForward<number>([10, 20, 30, 40, 50]);
```

### 🖆 Using a For...of Loop

JavaScript and TypeScript provide `for...of` for iterating over iterable values.

```typescript
function traverse<T>(items: T[]): void {
    for (const item of items) {
        console.log(item);
    }
}

traverse<string>(["JavaScript", "TypeScript", "Python"]);
```

This approach directly provides each element without requiring manual index management.

Use an indexed loop when the algorithm needs the current position. Use `for...of` when only the values are required.

### 🖆 Using forEach()

The `forEach()` method executes a callback for each array element.

```typescript
const numbers: number[] = [10, 20, 30, 40, 50];

numbers.forEach((value, index) => {
    console.log(`Index: ${index}, Value: ${value}`);
});
```

Output:

```text
Index: 0, Value: 10
Index: 1, Value: 20
Index: 2, Value: 30
Index: 3, Value: 40
Index: 4, Value: 50
```

The callback receives:

* `value`: The current element.
* `index`: The current index.
* `array`: The original array.

```typescript
numbers.forEach((value, index, array) => {
    console.log({
        value,
        index,
        arrayLength: array.length
    });
});
```

`forEach()` does not return a new array and does not support stopping iteration early with `break`. Use a loop or another iteration method when early termination is necessary.

# 🗁 Backward Traversal

Backward traversal visits elements from the last index to the first index.

It is useful when processing elements in reverse order or when the algorithm requires access to the most recently stored elements first.

### 🖆 Implementation

```typescript
function traverseBackward<T>(items: T[]): void {
    for (let i = items.length - 1; i >= 0; i--) {
        console.log(items[i]);
    }
}

traverseBackward<number>([10, 20, 30, 40, 50]);
```

Output:

```text
50
40
30
20
10
```

### 🖆 Traversal Visualization

```text
Index:     0      1      2      3      4
        +------+------+------+------+------+
Array:  |  10  |  20  |  30  |  40  |  50  |
        +------+------+------+------+------+
           ↑      ↑      ↑      ↑      ↑
         Fifth  Fourth Third Second First
```

The loop starts at `items.length - 1` and decrements the index until it reaches zero.

### 🖆 Common Applications

* Reversing an array.
* Processing recent records first.
* Iterating through a sequence from the end.
* Removing elements safely when iterating backward.
* Processing certain dynamic programming states in reverse order.

# 🗁 Traversal Using Indexes

Indexed traversal is useful when an algorithm needs to read or modify elements based on their positions.

### 🖆 Accessing Elements by Index

```typescript
const fruits: string[] = [
    "Apple",
    "Banana",
    "Orange",
    "Mango"
];

for (let index = 0; index < fruits.length; index++) {
    console.log(fruits[index]);
}
```

### 🖆 Updating Elements During Traversal

```typescript
const numbers: number[] = [1, 2, 3, 4, 5];

for (let i = 0; i < numbers.length; i++) {
    numbers[i] = numbers[i] * 2;
}

console.log(numbers);
// [2, 4, 6, 8, 10]
```

This operation modifies the original array.

### 🖆 Accessing Neighboring Elements

Some algorithms require the current element and its neighboring elements.

```typescript
const numbers: number[] = [10, 20, 30, 40, 50];

for (let i = 0; i < numbers.length - 1; i++) {
    const current = numbers[i];
    const next = numbers[i + 1];

    console.log(`${current} -> ${next}`);
}
```

Output:

```text
10 -> 20
20 -> 30
30 -> 40
40 -> 50
```

The loop stops at `length - 2` because each iteration accesses `i + 1`.

# 🗁 Traversal with Conditional Processing

Traversal becomes more useful when each element is processed according to a condition.

### 🖆 Finding Even Numbers

```typescript
function printEvenNumbers(numbers: number[]): void {
    for (const number of numbers) {
        if (number % 2 === 0) {
            console.log(number);
        }
    }
}

printEvenNumbers([1, 2, 3, 4, 5, 6]);
```

Output:

```text
2
4
6
```

### 🖆 Counting Matching Elements

```typescript
function countPositiveNumbers(numbers: number[]): number {
    let count = 0;

    for (const number of numbers) {
        if (number > 0) {
            count++;
        }
    }

    return count;
}

const result = countPositiveNumbers([-2, 5, 0, 8, -1, 3]);

console.log(result); // 3
```

The algorithm visits every element and increments the counter whenever the condition is satisfied.

### 🖆 Finding the Maximum Element

```typescript
function findMaximum(numbers: number[]): number | undefined {
    if (numbers.length === 0) {
        return undefined;
    }

    let maximum = numbers[0];

    for (let i = 1; i < numbers.length; i++) {
        if (numbers[i] > maximum) {
            maximum = numbers[i];
        }
    }

    return maximum;
}

console.log(findMaximum([12, 45, 7, 89, 23]));
// 89
```

The first element is used as the initial maximum. Every remaining element is compared against it.

Time complexity: \(O(n)\).

Space complexity: \(O(1)\).

### 🖆 Calculating the Sum

```typescript
function calculateSum(numbers: number[]): number {
    let sum = 0;

    for (const number of numbers) {
        sum += number;
    }

    return sum;
}

console.log(calculateSum([10, 20, 30, 40]));
// 100
```

Each element is processed exactly once.

Time complexity: \(O(n)\).

Space complexity: \(O(1)\).

# 🗁 Nested Array Traversal

A nested array contains other arrays as its elements. A two-dimensional array can represent a matrix or table.

For example:

```typescript
const matrix: number[][] = [
    [1, 2, 3],
    [4, 5, 6],
    [7, 8, 9]
];
```

A nested loop can traverse every element.

### 🖆 Two-Dimensional Traversal

```typescript
function traverseMatrix(matrix: number[][]): void {
    for (let row = 0; row < matrix.length; row++) {
        for (let column = 0; column < matrix[row].length; column++) {
            console.log(matrix[row][column]);
        }
    }
}

traverseMatrix(matrix);
```

Output:

```text
1
2
3
4
5
6
7
8
9
```

The outer loop visits rows. The inner loop visits the elements within each row.

### 🖆 Matrix Traversal Visualization

```mermaid
flowchart TD
    A["Start outer loop"] --> B["Select current row"]
    B --> C["Initialize column = 0"]
    C --> D{"More columns in current row?"}
    D -->|Yes| E["Process matrix[row][column]"]
    E --> F["Increment column"]
    F --> D
    D -->|No| G{"More rows?"}
    G -->|Yes| B
    G -->|No| H["End"]
```

### 🖆 Complexity Analysis

For a matrix with \(r\) rows and \(c\) columns:

\[
T(r,c) = O(r \times c)
\]

The algorithm visits every matrix element once.

If the matrix is square with \(n\) rows and \(n\) columns:

\[
T(n) = O(n^2)
\]

The nested loops themselves use \(O(1)\) auxiliary space when they do not create additional collections.

# 🗁 Early Termination During Traversal

Some algorithms do not need to visit every element. They can stop as soon as the required result is found.

### 🖆 Using Break

The `break` statement immediately exits the loop.

```typescript
function findNumber(
    numbers: number[],
    target: number
): number {
    for (let i = 0; i < numbers.length; i++) {
        if (numbers[i] === target) {
            return i;
        }
    }

    return -1;
}

console.log(findNumber([10, 20, 30, 40], 30));
// 2
```

This is a linear search.

* Best-case time complexity: \(O(1)\).
* Worst-case time complexity: \(O(n)\).
* Auxiliary space complexity: \(O(1)\).

### 🖆 Using Continue

The `continue` statement skips the remaining statements in the current iteration and proceeds to the next iteration.

```typescript
const numbers: number[] = [1, 2, 3, 4, 5, 6];

for (const number of numbers) {
    if (number % 2 !== 0) {
        continue;
    }

    console.log(number);
}
```

Output:

```text
2
4
6
```

`continue` does not terminate traversal. It only skips processing for the current element.

# 🗁 Modifying Arrays During Traversal

Modifying an array while iterating over it requires care because insertion and deletion can change element positions and array length.

### 🖆 The Forward Deletion Problem

Consider this example:

```typescript
const numbers: number[] = [1, 2, 3, 4, 5, 6];

for (let i = 0; i < numbers.length; i++) {
    if (numbers[i] % 2 === 0) {
        numbers.splice(i, 1);
    }
}

console.log(numbers);
```

The result is:

```text
[1, 3, 5]
```

In this particular example, all even numbers are removed, but the implementation has a potential problem: after deleting an element, the following element shifts into the current index. The loop then increments the index, potentially skipping that shifted element.

For example, consecutive matching elements can expose the problem:

```typescript
const numbers: number[] = [2, 4, 6, 8];

for (let i = 0; i < numbers.length; i++) {
    if (numbers[i] % 2 === 0) {
        numbers.splice(i, 1);
    }
}

console.log(numbers);
// [4, 8]
```

The algorithm skips elements because deletion shifts elements to the left.

### 🖆 Solution: Iterate Backward

```typescript
const numbers: number[] = [2, 4, 6, 8];

for (let i = numbers.length - 1; i >= 0; i--) {
    if (numbers[i] % 2 === 0) {
        numbers.splice(i, 1);
    }
}

console.log(numbers);
// []
```

Backward traversal prevents the deletion of an element from shifting any elements that the loop has yet to visit.

### 🖆 Solution: Use Filter

When a new array is acceptable, `filter()` is often simpler and clearer.

```typescript
const numbers: number[] = [1, 2, 3, 4, 5, 6];

const oddNumbers = numbers.filter(number => number % 2 !== 0);

console.log(oddNumbers);
// [1, 3, 5]
```

`filter()` creates a new array and leaves the original array unchanged.

Time complexity: \(O(n)\).

Additional space complexity: \(O(k)\), where \(k\) is the number of elements retained.

# 🗁 Array Traversal Complexity

The time complexity of traversal depends on how many elements the algorithm visits and how much work it performs per element.

### 🖆 Common Traversal Complexities

| Traversal operation | Time complexity | Auxiliary space |
|---|---:|---:|
| Forward traversal | \(O(n)\) | \(O(1)\) |
| Backward traversal | \(O(n)\) | \(O(1)\) |
| Conditional traversal | \(O(n)\) | \(O(1)\) |
| Finding maximum | \(O(n)\) | \(O(1)\) |
| Calculating sum | \(O(n)\) | \(O(1)\) |
| Linear search | Best: \(O(1)\), worst: \(O(n)\) | \(O(1)\) |
| Two-dimensional traversal | \(O(r \times c)\) | \(O(1)\) |

### 🖆 Important Complexity Considerations

**Single traversal**

Visiting every element exactly once requires linear time.

\[
T(n) = O(n)
\]

**Nested traversal**

When every element is compared with every other element using two independent loops:

\[
T(n) = O(n^2)
\]

**Early termination**

An algorithm that stops when it finds a match may perform less work for some inputs. Its best-case complexity can be \(O(1)\), even when its worst-case complexity is \(O(n)\).

**Additional memory**

A traversal that only reads or updates existing elements usually requires \(O(1)\) auxiliary space. If it creates a new collection, the additional space depends on the number of stored results.

# 🗁 Best Practices

* Use `for...of` when you only need element values.
* Use an indexed loop when indexes are required.
* Use backward traversal when deleting elements by index.
* Avoid modifying array length unexpectedly during iteration.
* Use `break` when the result has already been found.
* Use `continue` to skip unnecessary processing.
* Use `filter()`, `map()`, or `reduce()` when they express the operation more clearly.
* Validate array boundaries when implementing indexed access.
* Avoid unnecessary nested loops because they can increase time complexity.
* Consider empty arrays and single-element arrays when designing traversal algorithms.

# 🗁 Key Takeaways

* Array traversal means visiting array elements to perform operations.
* Forward traversal processes elements from the first index to the last.
* Backward traversal processes elements in reverse order.
* Indexed loops provide direct control over element positions.
* `for...of` provides convenient value-based iteration.
* `forEach()` executes a callback for each element but cannot be stopped using `break`.
* Nested loops are commonly used to traverse multidimensional arrays.
* Early termination can reduce the number of visited elements.
* Modifying an array during traversal can cause skipped elements.
* A complete traversal of \(n\) elements generally takes \(O(n)\) time.

# 🗁 Practice Exercises

### 🖆 Beginner Exercises

**Print All Elements**

Write a function that accepts an array of numbers and prints every element using a `for` loop.

**Reverse Traversal**

Write a function that prints all elements from the last index to the first index without modifying the original array.

**Count Even Numbers**

Write a function that counts how many even numbers exist in an array.

**Calculate Average**

Write a function that calculates the average of all numbers in an array. Handle empty arrays appropriately.

### 🖆 Intermediate Exercises

**Find Minimum and Maximum**

Write a function that returns both the minimum and maximum values in a single traversal.

Expected result:

```typescript
{
    minimum: 5,
    maximum: 90
}
```

**Count Occurrences**

Write a function that counts how many times a target value appears in an array.

**Reverse an Array In Place**

Reverse an array without creating another array.

**Remove All Matching Elements**

Write a function that removes all occurrences of a target value without skipping elements.

### 🖆 Advanced Exercises

**Matrix Row Sum**

Calculate the sum of each row in a two-dimensional array.

**Matrix Column Sum**

Calculate the sum of each column in a rectangular matrix. Handle rows with different lengths separately if your implementation supports jagged arrays.

**Find Duplicate Values**

Traverse an array and identify all values that appear more than once.

**Longest Consecutive Increasing Segment**

Find the length of the longest contiguous segment in which every element is greater than the previous element.

**Single-Pass Statistics**

In one traversal, calculate:

* Total sum.
* Minimum value.
* Maximum value.
* Number of even values.
* Number of odd values.

Explain the time and auxiliary space complexity of your implementation.
