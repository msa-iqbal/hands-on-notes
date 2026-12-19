# Big O Notation

Big O notation is a mathematical tool used to describe the asymptotic upper bound of an algorithm's time or space requirements as its input size grows.

It helps developers understand how an algorithm scales, compare different approaches, and estimate performance for large inputs without depending on a particular machine, programming language, or hardware configuration.

Big O focuses on the growth rate of resource consumption rather than exact execution time or memory usage.

# 🗁 What Is Big O Notation?

Big O describes an upper bound on the growth of a function.

For an algorithm, its resource consumption can be represented by a function of input size:

* **Time complexity:** How the number of operations grows.
* **Space complexity:** How the additional memory requirement grows.

For example, consider an algorithm that processes every element in an array of size `n`.

```typescript
function printElements(items: number[]): void {
  for (const item of items) {
    console.log(item);
  }
}
```

The loop executes once for each element.

If the array contains:

* 10 elements, the loop executes 10 times.
* 100 elements, the loop executes 100 times.
* 1,000 elements, the loop executes 1,000 times.

The number of operations grows linearly with the input size.

Therefore, its time complexity is:

$$
O(n)
$$

# 🗁 Formal Definition

A function \(f(n)\) belongs to \(O(g(n))\) if there exist positive constants \(c\) and \(n_0\) such that:

$$
0 \leq f(n) \leq c \cdot g(n)
$$

for every \(n \geq n_0\), assuming nonnegative functions.

Where:

* \(f(n)\) represents the actual resource-growth function.
* \(g(n)\) represents the comparison or upper-bound function.
* \(c\) is a positive constant multiplier.
* \(n_0\) is the minimum input size from which the bound holds.

In simpler terms, Big O describes a function that grows at least as fast as the algorithm's resource function, up to a constant multiplier, for sufficiently large inputs.

# 🗁 Understanding Big O Through an Example

Consider the following function:

```typescript
function calculateTotal(items: number[]): number {
  let total = 0;

  for (const item of items) {
    total += item;
  }

  return total;
}
```

Assume the function performs approximately:

* One initialization operation.
* One iteration for each element.
* One addition per iteration.
* One return operation.

Its operation count can be represented approximately as:

$$
f(n) = 2n + 2
$$

For large values of \(n\), the linear term dominates the constant terms.

Therefore:

$$
f(n) \in O(n)
$$

The function has linear time complexity.

# 🗁 Common Big O Complexity Classes

The following complexity classes frequently appear in algorithm analysis.

| Complexity | Name | Typical example |
|---|---|---|
| \(O(1)\) | Constant | Array access by index |
| \(O(\log n)\) | Logarithmic | Binary search |
| \(O(n)\) | Linear | Array traversal |
| \(O(n \log n)\) | Linearithmic | Merge sort |
| \(O(n^2)\) | Quadratic | Simple nested-loop comparison |
| \(O(n^3)\) | Cubic | Three nested loops |
| \(O(2^n)\) | Exponential | Generating all subsets |
| \(O(n!)\) | Factorial | Generating all permutations |

These are common growth categories, not a complete list of possible complexity functions.

# 🗁 Constant Time — O(1)

An algorithm has constant time complexity when its operation count remains bounded independently of the input size.

```typescript
function getFirstElement(items: number[]): number | undefined {
  return items[0];
}
```

The function accesses one array position regardless of whether the array contains 10 or 1,000,000 elements.

$$
T(n) = O(1)
$$

Constant time does not necessarily mean that an operation takes exactly the same number of processor cycles in every execution. It means its asymptotic operation count does not grow with input size.

# 🗁 Logarithmic Time — O(log n)

An algorithm has logarithmic complexity when its problem size is reduced by a constant factor during each iteration.

Binary search is a common example.

```typescript
function binarySearch(
  items: number[],
  target: number
): number {
  let left = 0;
  let right = items.length - 1;

  while (left <= right) {
    const middle = Math.floor((left + right) / 2);
    const value = items[middle];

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

$$
T(n) = O(\log n)
$$

Binary search requires sorted input.

# 🗁 Linear Time — O(n)

An algorithm has linear complexity when its operation count grows proportionally to the input size.

```typescript
function findMaximum(items: number[]): number {
  if (items.length === 0) {
    throw new Error("Array must not be empty");
  }

  let maximum = items[0];

  for (const item of items) {
    if (item > maximum) {
      maximum = item;
    }
  }

  return maximum;
}
```

The algorithm examines every element once.

$$
T(n) = O(n)
$$

# 🗁 Linearithmic Time — O(n log n)

Linearithmic complexity commonly appears in efficient comparison-based sorting algorithms.

For example, merge sort divides the input into smaller portions and merges the sorted results.

```typescript
function mergeSort(items: number[]): number[] {
  if (items.length <= 1) {
    return items;
  }

  const middle = Math.floor(items.length / 2);

  const left = mergeSort(items.slice(0, middle));
  const right = mergeSort(items.slice(middle));

  return merge(left, right);
}

function merge(
  left: number[],
  right: number[]
): number[] {
  const result: number[] = [];

  let i = 0;
  let j = 0;

  while (i < left.length && j < right.length) {
    if (left[i] <= right[j]) {
      result.push(left[i++]);
    } else {
      result.push(right[j++]);
    }
  }

  while (i < left.length) {
    result.push(left[i++]);
  }

  while (j < right.length) {
    result.push(right[j++]);
  }

  return result;
}
```

Merge sort has:

$$
T(n) = O(n \log n)
$$

Its recursive division creates logarithmic levels, while merging across each level processes a total of \(O(n)\) elements.

This implementation also creates additional arrays through `slice()` and merging, so its auxiliary space usage is \(O(n)\), excluding the recursion stack.

# 🗁 Quadratic Time — O(n²)

An algorithm has quadratic complexity when its operation count grows proportionally to the square of the input size.

```typescript
function printPairs(items: number[]): void {
  for (let i = 0; i < items.length; i++) {
    for (let j = 0; j < items.length; j++) {
      console.log(items[i], items[j]);
    }
  }
}
```

For an input of size \(n\), the inner loop executes \(n\) times for each of the \(n\) outer-loop iterations.

$$
T(n) = n \times n
$$

$$
T(n) = O(n^2)
$$

# 🗁 Exponential Time — O(2ⁿ)

Exponential complexity occurs when the number of operations grows exponentially with input size.

Generating every possible subset of an array is a common example.

```typescript
function generateSubsets(
  items: number[]
): number[][] {
  const result: number[][] = [];
  const total = 1 << items.length;

  for (let mask = 0; mask < total; mask++) {
    const subset: number[] = [];

    for (let i = 0; i < items.length; i++) {
      if ((mask & (1 << i)) !== 0) {
        subset.push(items[i]);
      }
    }

    result.push(subset);
  }

  return result;
}
```

An array containing \(n\) elements has \(2^n\) possible subsets.

The function generates \(2^n\) subsets, but also spends time examining up to \(n\) positions per subset.

Therefore, its total time complexity is:

$$
O(n \cdot 2^n)
$$

The number of generated subsets alone grows as \(O(2^n)\).

# 🗁 Factorial Time — O(n!)

Factorial complexity commonly appears when an algorithm generates every possible ordering of a collection.

For \(n\) distinct elements, the number of permutations is:

$$
n! = n \times (n-1) \times \cdots \times 1
$$

For example:

* 3 elements produce 6 permutations.
* 4 elements produce 24 permutations.
* 5 elements produce 120 permutations.
* 6 elements produce 720 permutations.

An algorithm that generates all permutations has at least \(O(n!)\) output count. If it constructs and stores every permutation, the total output size is \(O(n \cdot n!)\).

# 🗁 Rules for Simplifying Big O Expressions

Big O analysis commonly simplifies expressions by removing constant multipliers and lower-order terms.

**Remove constant multipliers**

$$
O(5n) = O(n)
$$

$$
O(100n) = O(n)
$$

**Remove lower-order terms**

$$
O(n^2 + n + 10) = O(n^2)
$$

**Keep the fastest-growing term**

$$
O(n^3 + n^2 + n) = O(n^3)
$$

**Combine sequential operations**

If two independent operations execute one after another:

$$
O(n) + O(n^2) = O(n^2)
$$

**Multiply nested operations**

If one loop performs \(n\) iterations and another performs \(n\) iterations for each outer iteration:

$$
O(n) \times O(n) = O(n^2)
$$

These simplifications describe asymptotic growth, not exact execution costs.

# 🗁 Big O with Multiple Input Sizes

Not every algorithm has only one input variable.

Consider an algorithm that processes two arrays independently.

```typescript
function processArrays(
  first: number[],
  second: number[]
): void {
  for (const item of first) {
    console.log(item);
  }

  for (const item of second) {
    console.log(item);
  }
}
```

Let:

* \(n\) represent the size of the first array.
* \(m\) represent the size of the second array.

The first loop performs \(O(n)\) work, and the second performs \(O(m)\) work.

Therefore:

$$
T(n,m) = O(n+m)
$$

Now consider a nested loop that compares every element of the first array with every element of the second array.

```typescript
function compareArrays(
  first: number[],
  second: number[]
): void {
  for (const a of first) {
    for (const b of second) {
      console.log(a, b);
    }
  }
}
```

Its complexity is:

$$
T(n,m) = O(n \cdot m)
$$

Do not replace multiple independent input variables with one variable unless their relationship is explicitly established.

# 🗁 Big O for Space Complexity

Big O can describe memory growth as well as execution time.

Consider an algorithm that creates a new array containing every input element.

```typescript
function duplicate(items: number[]): number[] {
  const result: number[] = [];

  for (const item of items) {
    result.push(item);
  }

  return result;
}
```

The additional array grows proportionally to the input size.

Its auxiliary space complexity is:

$$
S(n) = O(n)
$$

By contrast, an algorithm that uses only a fixed number of variables has:

$$
S(n) = O(1)
$$

When analyzing space complexity, distinguish input storage, auxiliary memory, output storage, and recursive call-stack usage according to the measurement convention being used.

# 🗁 Visualizing Growth Rates

The following conceptual diagram shows how common complexity classes grow as input size increases.

```mermaid
xychart-beta
    title "Conceptual Complexity Growth"
    x-axis "Input size" [1, 2, 3, 4, 5, 6]
    y-axis "Relative operations" 0 --> 40
    line [1, 1, 1, 1, 1, 1]
    line [0, 1, 2, 2, 2, 3]
    line [1, 2, 3, 4, 5, 6]
    line [1, 4, 9, 16, 25, 36]
```

The lines represent simplified constant, logarithmic, linear, and quadratic growth patterns. The values are illustrative rather than benchmark measurements.

# 🗁 Common Misconceptions

**Big O always means worst-case complexity**

Incorrect. Big O is an asymptotic upper bound. It can describe the upper bound of a best-case, average-case, or worst-case function, depending on which function is being analyzed.

**Big O measures exact execution time**

Incorrect. Big O describes growth rates and ignores constant factors and lower-order terms.

**An algorithm with O(n) is always faster than O(n²)**

Not necessarily for every input size. Constant factors, implementation details, hardware, and input size can affect practical performance.

**Nested loops always mean O(n²)**

Incorrect. The complexity depends on the actual number of iterations and how loop bounds relate to input size.

**O(2n) and O(n²) are equivalent**

Incorrect.

$$
O(2n) = O(n)
$$

But:

$$
O(n^2) \neq O(n)
$$

# 🗁 When to Use Big O Notation

Big O is useful when:

* Comparing alternative algorithms.
* Estimating scalability for large datasets.
* Identifying performance bottlenecks.
* Evaluating time and memory trade-offs.
* Understanding the impact of increasing input size.
* Choosing appropriate data structures and algorithms.
* Reasoning about algorithmic performance independently of hardware.

# 🗁 Practical Analysis Checklist

When analyzing an algorithm, follow these steps:

1. Identify the input size or input dimensions.
2. Determine the dominant operations.
3. Count how frequently those operations execute.
4. Analyze loops, nested loops, and recursive calls.
5. Express the operation count as a mathematical function.
6. Remove constant multipliers and lower-order terms.
7. State the resulting asymptotic upper bound.
8. Analyze auxiliary memory separately when needed.
9. Clearly identify which execution case or resource function is being bounded.

# 🗁 Key Takeaways

* Big O notation describes an asymptotic upper bound.
* It helps analyze how algorithmic resource consumption grows with input size.
* It can describe both time and space complexity.
* Constant multipliers and lower-order terms are ignored when simplifying asymptotic expressions.
* Big O is not inherently synonymous with worst-case complexity.
* Multiple input dimensions must be represented accurately.
* Understanding growth rates helps developers design scalable software.
