# Time Complexity

Time complexity is a measurement of how the number of computational operations performed by an algorithm grows as the input size increases.

It helps developers evaluate algorithm efficiency without depending on a particular computer, processor speed, programming language, or execution environment.

Instead of measuring execution time in milliseconds or seconds, time complexity focuses on the growth rate of an algorithm's operations relative to its input size.

Understanding time complexity is essential for designing efficient algorithms, comparing alternative solutions, and developing applications that can handle large datasets.

# 🗁 What Is Time Complexity?

Time complexity describes the relationship between an algorithm's input size and the amount of work required to complete its execution.

Input size is commonly represented by \(n\).

Consider an algorithm that prints every element of an array:

```typescript
function printElements(numbers: number[]): void {
    for (const number of numbers) {
        console.log(number);
    }
}
```

If the array contains:

* 5 elements, the loop executes 5 times.
* 100 elements, the loop executes 100 times.
* 1,000 elements, the loop executes 1,000 times.

The number of loop iterations grows proportionally to the input size.

Therefore, the time complexity is:

$$
T(n) = O(n)
$$

This is called linear time complexity.

# 🗁 Why Time Complexity Matters

Two algorithms can solve the same problem but require significantly different amounts of computational work.

For example, searching for an element in an unsorted array can be performed using linear search.

If the array is sorted, binary search can repeatedly eliminate half of the remaining search space.

| Algorithm | Time Complexity | Requirement |
|---|---|---|
| Linear Search | \(O(n)\) | Works with unsorted data |
| Binary Search | \(O(\log n)\) | Requires sorted data |

For large datasets, the difference in growth rate can be substantial.

Time complexity helps developers:

* Compare different algorithms.
* Identify inefficient operations.
* Estimate scalability.
* Select appropriate algorithms.
* Understand performance bottlenecks.
* Make informed optimization decisions.

# 🗁 Understanding Input Size

The input size represents the amount of data processed by an algorithm.

It is usually represented by \(n\), but different problems may require different variables.

Examples:

| Input | Input Size |
|---|---|
| Array | Number of elements |
| String | Number of characters |
| Matrix | Number of rows and columns |
| Linked list | Number of nodes |
| Graph | Number of vertices and edges |
| Two arrays | \(n\) and \(m\) |

For an algorithm processing two arrays, complexity may be expressed as \(O(n + m)\) rather than assuming both arrays have the same size.

# 🗁 Common Time Complexity Classes

Time complexity is commonly expressed using asymptotic notation.

The following classes appear frequently in algorithm analysis.

| Complexity | Name | Example |
|---|---|---|
| \(O(1)\) | Constant | Accessing an array element by index |
| \(O(\log n)\) | Logarithmic | Binary search |
| \(O(n)\) | Linear | Traversing an array |
| \(O(n \log n)\) | Linearithmic | Merge sort |
| \(O(n^2)\) | Quadratic | Comparing all pairs |
| \(O(n^3)\) | Cubic | Three nested loops |
| \(O(2^n)\) | Exponential | Generating all subsets |
| \(O(n!)\) | Factorial | Generating all permutations |

These classes describe growth rates rather than exact execution durations.

# 🗁 Constant Time Complexity: O(1)

An algorithm has constant time complexity when its operation count does not grow with the input size.

Consider accessing an array element using its index.

```typescript
function getFirstElement(numbers: number[]): number | undefined {
    return numbers[0];
}
```

The function performs one indexed access regardless of whether the array contains 10 or 10 million elements.

Therefore:

$$
T(n) = O(1)
$$

Other examples include:

* Accessing an object property.
* Assigning a variable.
* Performing a fixed number of arithmetic operations.
* Reading the top element of a stack implemented with an array.

Constant time does not necessarily mean one processor instruction. It means the operation count remains bounded independently of \(n\).

# 🗁 Logarithmic Time Complexity: O(log n)

An algorithm has logarithmic time complexity when it repeatedly reduces the problem size by a constant factor.

Binary search is a common example.

```typescript
function binarySearch(numbers: number[], target: number): number {
    let left = 0;
    let right = numbers.length - 1;

    while (left <= right) {
        const middle = Math.floor((left + right) / 2);
        const value = numbers[middle];

        if (value === target) {
            return middle;
        }

        if (value < target) {
            left = middle + 1;
        } else {
            right = middle - 1;
        }
    }

    return -1;
}
```

Each iteration eliminates approximately half of the remaining search space.

For example:

| Initial Elements | Maximum Approximate Halving Steps |
|---:|---:|
| 8 | 3 |
| 16 | 4 |
| 32 | 5 |
| 64 | 6 |
| 1,024 | 10 |
| 1,048,576 | 20 |

The relationship is logarithmic because:

$$
2^k = n
$$

Solving for \(k\):

$$
k = \log_2 n
$$

Therefore:

$$
T(n) = O(\log n)
$$

Binary search requires sorted input. Its logarithmic complexity does not apply to arbitrary unsorted arrays.

# 🗁 Linear Time Complexity: O(n)

An algorithm has linear time complexity when its work grows proportionally to the input size.

Consider calculating the sum of an array.

```typescript
function calculateSum(numbers: number[]): number {
    let sum = 0;

    for (const number of numbers) {
        sum += number;
    }

    return sum;
}
```

The loop processes every element exactly once.

If the array contains \(n\) elements, the loop performs \(n\) iterations.

Therefore:

$$
T(n) = O(n)
$$

Common examples include:

* Traversing an array.
* Finding the maximum element.
* Calculating the sum of an array.
* Counting matching elements.
* Traversing a singly linked list.

# 🗁 Linearithmic Time Complexity: O(n log n)

An algorithm has linearithmic complexity when its work combines linear processing with logarithmic levels of operations.

Merge sort is a common example.

```typescript
function mergeSort(numbers: number[]): number[] {
    if (numbers.length <= 1) {
        return numbers;
    }

    const middle = Math.floor(numbers.length / 2);

    const left = mergeSort(numbers.slice(0, middle));
    const right = mergeSort(numbers.slice(middle));

    return merge(left, right);
}

function merge(left: number[], right: number[]): number[] {
    const result: number[] = [];

    let i = 0;
    let j = 0;

    while (i < left.length && j < right.length) {
        if (left[i] <= right[j]) {
            result.push(left[i]);
            i++;
        } else {
            result.push(right[j]);
            j++;
        }
    }

    while (i < left.length) {
        result.push(left[i]);
        i++;
    }

    while (j < right.length) {
        result.push(right[j]);
        j++;
    }

    return result;
}
```

Merge sort divides the input into smaller portions until individual elements remain. It then merges the portions in sorted order.

The number of division levels is approximately \(\log_2 n\), and each level performs \(O(n)\) merging work.

Therefore:

$$
T(n) = O(n \log n)
$$

This implementation uses additional memory for the resulting arrays, which will be examined in space complexity.

# 🗁 Quadratic Time Complexity: O(n²)

An algorithm has quadratic time complexity when its operation count grows proportionally to the square of the input size.

Nested loops frequently produce this complexity.

```typescript
function printAllPairs(numbers: number[]): void {
    for (let i = 0; i < numbers.length; i++) {
        for (let j = 0; j < numbers.length; j++) {
            console.log(numbers[i], numbers[j]);
        }
    }
}
```

For every element, the inner loop processes all \(n\) elements.

The total number of iterations is:

$$
T(n) = n \times n
$$

Therefore:

$$
T(n) = O(n^2)
$$

Examples include:

* Generating all ordered pairs.
* Comparing every element against every other element.
* Basic implementations of bubble sort.
* Basic implementations of selection sort.

Not every nested loop is automatically quadratic. The actual complexity depends on how many times each loop executes and how their iteration counts relate to the input size.

# 🗁 Cubic Time Complexity: O(n³)

An algorithm has cubic time complexity when its work grows proportionally to the cube of the input size.

Three nested loops over the same input commonly produce this complexity.

```typescript
function printAllTriples(numbers: number[]): void {
    for (let i = 0; i < numbers.length; i++) {
        for (let j = 0; j < numbers.length; j++) {
            for (let k = 0; k < numbers.length; k++) {
                console.log(numbers[i], numbers[j], numbers[k]);
            }
        }
    }
}
```

Each of the three loops executes \(n\) times.

The total number of iterations is:

$$
T(n) = n \times n \times n
$$

Therefore:

$$
T(n) = O(n^3)
$$

Cubic algorithms can become expensive even for moderately sized inputs.

# 🗁 Exponential Time Complexity: O(2ⁿ)

An algorithm has exponential time complexity when its work grows exponentially with the input size.

Generating all subsets of a set is a common example.

Each element has two possible choices:

* Include the element.
* Exclude the element.

For \(n\) elements, the total number of subsets is:

$$
2^n
$$

A simple TypeScript implementation is:

```typescript
function generateSubsets<T>(items: T[]): T[][] {
    const result: T[][] = [];

    function backtrack(index: number, current: T[]): void {
        if (index === items.length) {
            result.push([...current]);
            return;
        }

        backtrack(index + 1, current);

        current.push(items[index]);
        backtrack(index + 1, current);
        current.pop();
    }

    backtrack(0, []);

    return result;
}
```

The algorithm explores two branches for each element.

Its time complexity is:

$$
T(n) = O(2^n)
$$

The algorithm also stores all generated subsets, so its output requires substantial memory.

# 🗁 Factorial Time Complexity: O(n!)

Factorial complexity occurs when an algorithm generates or examines all possible permutations of \(n\) distinct elements.

The number of permutations is:

$$
n! = n \times (n-1) \times \cdots \times 1
$$

For example:

| Elements | Number of Permutations |
|---:|---:|
| 1 | 1 |
| 2 | 2 |
| 3 | 6 |
| 4 | 24 |
| 5 | 120 |
| 6 | 720 |
| 7 | 5,040 |

Generating every permutation requires factorial growth in the number of generated results.

Factorial algorithms are generally practical only for small input sizes unless additional optimization or pruning is possible.

# 🗁 Comparing Complexity Growth

The following table illustrates how different complexity functions grow.

| Input Size \(n\) | \(\log_2 n\) | \(n\) | \(n \log_2 n\) | \(n^2\) | \(2^n\) |
|---:|---:|---:|---:|---:|---:|
| 4 | 2 | 4 | 8 | 16 | 16 |
| 8 | 3 | 8 | 24 | 64 | 256 |
| 16 | 4 | 16 | 64 | 256 | 65,536 |
| 32 | 5 | 32 | 160 | 1,024 | 4,294,967,296 |

These values illustrate why exponential growth becomes expensive rapidly.

# 🗁 Analyzing Sequential Operations

When independent operations execute one after another, their complexities are added.

Consider:

```typescript
function processArray(numbers: number[]): void {
    for (const number of numbers) {
        console.log(number);
    }

    for (const number of numbers) {
        console.log(number * 2);
    }
}
```

The first loop executes \(n\) times.

The second loop also executes \(n\) times.

Total work:

$$
T(n) = n + n
$$

$$
T(n) = 2n
$$

After removing constant factors:

$$
T(n) = O(n)
$$

# 🗁 Analyzing Nested Operations

Consider two nested loops:

```typescript
function compareArrays(first: number[], second: number[]): void {
    for (const a of first) {
        for (const b of second) {
            console.log(a, b);
        }
    }
}
```

Let:

* \(n\) represent the length of the first array.
* \(m\) represent the length of the second array.

The outer loop executes \(n\) times, while the inner loop executes \(m\) times for each outer iteration.

Therefore:

$$
T(n,m) = O(nm)
$$

If both arrays contain approximately the same number of elements, the complexity becomes:

$$
O(n^2)
$$

However, keeping separate variables is more accurate when input sizes can differ.

# 🗁 Analyzing Loops with Different Growth Rates

Consider a loop that doubles its counter on every iteration.

```typescript
function logarithmicLoop(n: number): void {
    for (let i = 1; i < n; i *= 2) {
        console.log(i);
    }
}
```

The counter follows this sequence:

```text
1, 2, 4, 8, 16, 32, 64, ...
```

After \(k\) iterations:

$$
i = 2^k
$$

The loop stops when:

$$
2^k \geq n
$$

Therefore:

$$
k = O(\log n)
$$

This is logarithmic time complexity.

# 🗁 A Visual Guide to Loop Analysis

```mermaid
flowchart TD
    A["Analyze TypeScript Function"] --> B["Identify Input Size"]
    B --> C["Identify Repeated Operations"]
    C --> D{"How do iterations grow?"}
    D -->|"Fixed count"| E["O(1)"]
    D -->|"Proportional to n"| F["O(n)"]
    D -->|"Repeated halving or doubling"| G["O(log n)"]
    D -->|"Two independent loops"| H["Add their costs"]
    D -->|"Nested loops"| I["Multiply iteration counts"]
    D -->|"Recursive calls"| J["Analyze recurrence"]
    E --> K["Determine Final Complexity"]
    F --> K
    G --> K
    H --> K
    I --> K
    J --> K
```

# 🗁 Important Considerations

Time complexity is a mathematical model of algorithmic growth. Actual execution time can also depend on:

* Processor architecture.
* Memory access patterns.
* Compiler optimizations.
* Runtime environment.
* Input characteristics.
* Operating system scheduling.
* External operations such as network and disk access.

Two algorithms with the same asymptotic complexity may have different practical execution times.

For example, an \(O(n)\) algorithm may perform more expensive operations per element than another \(O(n)\) algorithm.

Complexity analysis describes growth behavior, not every hardware-dependent performance characteristic.

# 🗁 Common Mistakes

**Assuming every nested loop is O(n²)**

A nested loop can have different complexity depending on its iteration conditions.

**Counting only lines of code**

A single line can execute millions of times. Complexity depends on execution behavior, not source-code length.

**Ignoring input size**

Always identify the relevant input variables before analyzing an algorithm.

**Confusing execution time with time complexity**

Time complexity describes asymptotic operation growth. It is not a direct measurement in seconds.

**Ignoring recursive calls**

Recursive algorithms require analysis of their call structure and recurrence relations.

**Removing meaningful input variables**

If an algorithm processes two independent inputs, use both \(n\) and \(m\) when appropriate.

# 🗁 Best Practices

* Identify the input size before analyzing an algorithm.
* Count dominant operations rather than every minor instruction.
* Analyze loops and recursion carefully.
* Distinguish sequential operations from nested operations.
* Keep independent input variables separate.
* Simplify expressions using the appropriate asymptotic notation.
* Consider practical input constraints when selecting algorithms.
* Validate theoretical analysis against actual performance measurements when necessary.

# 🗁 Expected Outcome

After completing this topic, you should be able to identify common time complexity classes, analyze TypeScript loops and nested operations, recognize logarithmic growth, and estimate the computational work required by an algorithm.

You should also understand why efficient algorithms matter when processing increasingly large datasets.
