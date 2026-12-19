# Space Complexity

Space complexity measures how much memory an algorithm requires as a function of its input size.

When an algorithm executes, it may need memory to store input data, variables, temporary values, data structures, recursive function calls, and generated output.

Understanding space complexity helps developers design memory-efficient algorithms, especially when working with large datasets, constrained environments, and performance-sensitive applications.

# 🗁 Learning Objectives

After completing this topic, you should be able to:

* Understand the meaning of space complexity.
* Differentiate between input space and auxiliary space.
* Identify constant, linear, and other space complexities.
* Analyze memory usage in TypeScript implementations.
* Understand how arrays and objects affect memory consumption.
* Analyze recursive call stack usage.
* Understand in-place algorithms.
* Evaluate time-space trade-offs.
* Identify unnecessary memory allocations.

# 🗁 What Is Space Complexity?

Space complexity describes how an algorithm's memory requirements grow as the input size increases.

Input size is commonly represented by \(n\).

Consider a function that creates a new array containing the same elements as its input.

```typescript
function copyArray(numbers: number[]): number[] {
    const result: number[] = [];

    for (const number of numbers) {
        result.push(number);
    }

    return result;
}
```

If the input contains 10 elements, the function creates an output array containing 10 elements.

If the input contains 1,000 elements, it creates an output array containing 1,000 elements.

The additional memory grows proportionally to the input size.

Therefore, the auxiliary space complexity is:

$$
O(n)
$$

# 🗁 Types of Space Complexity

Space analysis commonly distinguishes between two categories.

**Input Space**

Input space is the memory occupied by the data provided to an algorithm.

Examples include:

* An input array.
* An input string.
* A linked list.
* A graph supplied to an algorithm.

**Auxiliary Space**

Auxiliary space is the additional memory used by an algorithm during execution, excluding the memory occupied by its input.

Examples include:

* Temporary variables.
* Additional arrays.
* Hash maps and sets.
* Recursion call stacks.
* Temporary objects.

The distinction is important because an algorithm may process a large input without allocating additional memory proportional to that input.

# 🗁 Total Space vs. Auxiliary Space

Total space includes the memory used by the input and the additional memory required by the algorithm.

A simplified model is:

$$
S_{\text{total}}(n) =
S_{\text{input}}(n) +
S_{\text{auxiliary}}(n)
$$

Consider the following function:

```typescript
function findMaximum(numbers: number[]): number {
    let maximum = numbers[0];

    for (const number of numbers) {
        if (number > maximum) {
            maximum = number;
        }
    }

    return maximum;
}
```

The input array contains \(n\) elements.

The algorithm uses only one additional variable, `maximum`.

Therefore:

* Input space: \(O(n)\)
* Auxiliary space: \(O(1)\)
* Total space: \(O(n)\)

When algorithm discussions refer to an algorithm's space complexity, they often mean auxiliary space. Always identify which convention is being used.

# 🗁 Constant Space Complexity: O(1)

An algorithm has constant auxiliary space complexity when its additional memory usage does not grow with input size.

Consider calculating the sum of an array:

```typescript
function calculateSum(numbers: number[]): number {
    let sum = 0;

    for (const number of numbers) {
        sum += number;
    }

    return sum;
}
```

The function uses only one additional variable, `sum`.

Regardless of whether the array contains 10 or 1,000,000 elements, the algorithm maintains a constant number of variables.

Therefore:

$$
S(n) = O(1)
$$

Other examples include:

* Swapping two values using a temporary variable.
* Finding the maximum element in an array.
* Checking whether a number is even.
* Traversing an array without creating additional collections.

# 🗁 Linear Space Complexity: O(n)

An algorithm has linear auxiliary space complexity when its additional memory grows proportionally to the input size.

Consider creating a copy of an array:

```typescript
function duplicateArray(numbers: number[]): number[] {
    const result: number[] = [];

    for (const number of numbers) {
        result.push(number);
    }

    return result;
}
```

The result array contains one element for each input element.

For an input of size \(n\), the additional array stores \(n\) elements.

Therefore:

$$
S(n) = O(n)
$$

Other examples include:

* Creating a new array containing transformed values.
* Storing all elements in a hash set.
* Creating a frequency array proportional to input size.
* Generating a collection of results proportional to input size.

# 🗁 Quadratic Space Complexity: O(n²)

An algorithm has quadratic auxiliary space complexity when its additional memory grows proportionally to the square of the input size.

A two-dimensional matrix is a common example.

```typescript
function createMatrix(size: number): number[][] {
    const matrix: number[][] = [];

    for (let row = 0; row < size; row++) {
        const currentRow: number[] = [];

        for (let column = 0; column < size; column++) {
            currentRow.push(0);
        }

        matrix.push(currentRow);
    }

    return matrix;
}
```

The matrix contains:

* \(n\) rows.
* \(n\) columns per row.
* \(n \times n\) elements in total.

Therefore:

$$
S(n) = O(n^2)
$$

For a matrix with different row and column counts, its space complexity is:

$$
O(nm)
$$

where \(n\) is the number of rows and \(m\) is the number of columns.

# 🗁 Understanding Recursion Stack Space

Recursive algorithms use memory to maintain function calls.

Each active recursive call requires a stack frame containing information such as parameters, local variables, and execution state.

Consider a recursive countdown:

```typescript
function countdown(n: number): void {
    if (n <= 0) {
        return;
    }

    countdown(n - 1);
}
```

For an input of \(n\), the function creates approximately \(n\) active recursive calls before reaching the base case.

Therefore:

$$
S(n) = O(n)
$$

This memory usage comes from the call stack rather than an explicitly created array.

# 🗁 Recursive Function with Constant Stack Space

Consider a recursive function that divides the problem size by two on every call:

```typescript
function recursiveSearchDepth(n: number): number {
    if (n <= 1) {
        return 0;
    }

    return 1 + recursiveSearchDepth(Math.floor(n / 2));
}
```

Each recursive call reduces the input size by half.

The number of active calls grows logarithmically.

Therefore:

$$
S(n) = O(\log n)
$$

This example demonstrates that recursion does not always require linear space. Its stack complexity depends on the recursion depth.

# 🗁 Recursion Tree and Call Stack

```mermaid
flowchart TD
    A["countdown(3)"] --> B["countdown(2)"]
    B --> C["countdown(1)"]
    C --> D["countdown(0)"]
    D --> E["Base Case"]
    E --> F["Return to countdown(1)"]
    F --> G["Return to countdown(2)"]
    G --> H["Return to countdown(3)"]
```

Each active function call remains on the call stack until its execution finishes.

# 🗁 In-Place Algorithms

An in-place algorithm modifies its input data directly instead of creating another data structure proportional to the input size.

Consider reversing an array:

```typescript
function reverseArray(numbers: number[]): void {
    let left = 0;
    let right = numbers.length - 1;

    while (left < right) {
        const temporary = numbers[left];

        numbers[left] = numbers[right];
        numbers[right] = temporary;

        left++;
        right--;
    }
}
```

The function swaps elements inside the original array.

It uses only:

* `left`
* `right`
* `temporary`

The additional memory remains constant.

Therefore:

$$
S(n) = O(1)
$$

The algorithm is in-place with respect to auxiliary space.

An in-place algorithm may still use a small amount of additional memory. The term does not necessarily mean that absolutely no additional memory is used.

# 🗁 Out-of-Place Algorithms

An out-of-place algorithm creates additional storage to perform its operations or store its results.

Consider reversing an array using a new array:

```typescript
function reverseArrayCopy(numbers: number[]): number[] {
    const result: number[] = [];

    for (let i = numbers.length - 1; i >= 0; i--) {
        result.push(numbers[i]);
    }

    return result;
}
```

The function creates a new array containing \(n\) elements.

Therefore:

$$
S(n) = O(n)
$$

The original array remains unchanged.

# 🗁 Space Complexity Comparison

| Algorithm | Auxiliary Space | Explanation |
|---|---|---|
| Finding maximum | \(O(1)\) | Uses a fixed number of variables |
| Summing an array | \(O(1)\) | Uses one accumulator |
| Copying an array | \(O(n)\) | Creates a new array |
| Reversing in place | \(O(1)\) | Uses temporary variables |
| Creating an \(n \times n\) matrix | \(O(n^2)\) | Stores \(n^2\) elements |
| Recursive countdown | \(O(n)\) | Uses \(n\) active stack frames |
| Recursive halving | \(O(\log n)\) | Uses logarithmic recursion depth |

# 🗁 Time-Space Trade-Off

Sometimes an algorithm can use additional memory to reduce execution time.

This is known as a time-space trade-off.

Consider checking whether an array contains duplicate values.

A nested-loop implementation compares each element with the remaining elements.

```typescript
function hasDuplicatesBruteForce(numbers: number[]): boolean {
    for (let i = 0; i < numbers.length; i++) {
        for (let j = i + 1; j < numbers.length; j++) {
            if (numbers[i] === numbers[j]) {
                return true;
            }
        }
    }

    return false;
}
```

Its complexity is:

* Time: \(O(n^2)\)
* Auxiliary space: \(O(1)\)

An alternative uses a `Set`:

```typescript
function hasDuplicates(numbers: number[]): boolean {
    const seen = new Set<number>();

    for (const number of numbers) {
        if (seen.has(number)) {
            return true;
        }

        seen.add(number);
    }

    return false;
}
```

Its expected complexity under typical hash-set behavior is:

* Time: \(O(n)\)
* Auxiliary space: \(O(n)\)

The second implementation uses additional memory to reduce the expected execution time.

# 🗁 Comparing the Two Approaches

| Approach | Time Complexity | Auxiliary Space |
|---|---|---|
| Nested-loop comparison | \(O(n^2)\) | \(O(1)\) |
| Hash-set lookup | Expected \(O(n)\) | \(O(n)\) |

The appropriate solution depends on the application's memory constraints and performance requirements.

# 🗁 Memory Considerations in TypeScript

TypeScript executes through the JavaScript runtime. Its memory behavior is influenced by the runtime environment and JavaScript engine.

When analyzing TypeScript algorithms, consider:

* Arrays and objects allocate memory.
* Creating new collections increases memory usage.
* Recursive calls consume call-stack space.
* Closures may retain references to surrounding variables.
* Temporary objects and arrays contribute to allocation pressure.
* Garbage collection can reclaim unreachable objects.
* Array and object representations have runtime-specific memory overhead.

Complexity analysis generally measures how memory requirements grow, rather than calculating exact bytes.

# 🗁 Common Mistakes

**Counting input memory as auxiliary space**

If the input array is provided by the caller, distinguish its memory from additional memory created by the algorithm.

**Ignoring recursion stack usage**

Recursive calls consume memory even when no additional array or object is created.

**Assuming in-place means zero additional memory**

In-place algorithms can still use temporary variables or a small amount of additional storage.

**Ignoring returned collections**

If an algorithm creates and returns an array proportional to the input size, that output consumes memory.

**Confusing total space with auxiliary space**

Always state which measurement is being analyzed.

**Assuming TypeScript types determine runtime memory size**

Type annotations provide static type information and do not directly specify the exact memory footprint of runtime values.

# 🗁 Best Practices

* Identify input memory separately from additional memory.
* Count dynamically allocated arrays and objects.
* Include recursion stack usage.
* Prefer in-place operations when memory constraints require them.
* Evaluate time-space trade-offs before optimizing.
* Avoid unnecessary temporary collections.
* Consider output size when evaluating algorithms that generate results.
* Use profiling tools when actual memory measurements are required.

# 🗁 Expected Outcome

After completing this topic, you should be able to analyze memory usage in TypeScript algorithms, distinguish input space from auxiliary space, calculate recursion stack requirements, and identify opportunities for memory optimization.

You should also understand how additional memory can sometimes improve execution time and why both time and space complexity must be considered when evaluating an algorithm.
