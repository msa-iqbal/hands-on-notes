# Big Theta Notation

Big Theta notation, represented by \(\Theta\), describes an asymptotically tight bound on the growth of a function.

In algorithm analysis, it is used to express the growth rate of an algorithm's time or space requirements when both an asymptotic upper bound and an asymptotic lower bound are established.

Big Theta combines the concepts of Big O and Big Omega:

* **Big O:** Asymptotic upper bound.
* **Big Omega:** Asymptotic lower bound.
* **Big Theta:** Asymptotically tight bound.

It provides a precise way to describe how an algorithm scales when its upper and lower growth rates match.

# 🗁 What Is Big Theta Notation?

A function belongs to \(\Theta(g(n))\) when it grows at the same asymptotic rate as \(g(n)\), up to positive constant factors.

For example, consider an algorithm that traverses every element of an array exactly once.

```typescript
function calculateTotal(items: number[]): number {
  let total = 0;

  for (const item of items) {
    total += item;
  }

  return total;
}
```

The algorithm performs work proportional to the number of elements.

Its time complexity has:

$$
T(n) \in O(n)
$$

and:

$$
T(n) \in \Omega(n)
$$

Since both bounds match:

$$
T(n) \in \Theta(n)
$$

This means the algorithm has a tight linear asymptotic bound under the specified operation-count model.

# 🗁 Formal Definition

A function \(f(n)\) belongs to \(\Theta(g(n))\) if there exist positive constants \(c_1\), \(c_2\), and \(n_0\) such that:

$$
0 \leq c_1 g(n) \leq f(n) \leq c_2 g(n)
$$

for every \(n \geq n_0\), assuming nonnegative functions and a nonnegative comparison function.

Where:

* \(f(n)\) represents the function being analyzed.
* \(g(n)\) represents the comparison function.
* \(c_1\) is a positive lower-bound constant.
* \(c_2\) is a positive upper-bound constant.
* \(n_0\) is the input-size threshold.

In simpler terms, the function is bounded both above and below by constant multiples of the same comparison function for sufficiently large inputs.

# 🗁 Relationship Between Big O, Big Omega, and Big Theta

Big Theta is established when both the upper and lower bounds use the same asymptotic growth function.

$$
f(n) \in O(g(n))
$$

$$
f(n) \in \Omega(g(n))
$$

Together:

$$
f(n) \in \Theta(g(n))
$$

This relationship can be represented as:

```mermaid
flowchart TD
    A["Analyze function f(n)"] --> B["Establish upper bound"]
    A --> C["Establish lower bound"]
    B --> D["O(g(n))"]
    C --> E["Ω(g(n))"]
    D --> F{"Do both bounds use the same g(n)?"}
    E --> F
    F -->|Yes| G["Θ(g(n)): Tight asymptotic bound"]
    F -->|No| H["Tight bound not established"]
```

A tight bound is a mathematical property of the analyzed function. It does not necessarily mean that the function's exact operation count is known.

# 🗁 Understanding Big Theta Through an Example

Consider the following function:

```typescript
function processItems(items: number[]): number {
  let total = 0;

  for (const item of items) {
    total += item;
  }

  return total;
}
```

Suppose its operation count is represented by:

$$
f(n) = 3n + 2
$$

We want to prove:

$$
f(n) \in \Theta(n)
$$

According to the formal definition, we need to find positive constants \(c_1\), \(c_2\), and \(n_0\) such that:

$$
c_1 n \leq 3n + 2 \leq c_2 n
$$

for all \(n \geq n_0\).

Choose:

$$
c_1 = 3,\quad c_2 = 5,\quad n_0 = 1
$$

For every \(n \geq 1\):

$$
3n \leq 3n + 2 \leq 5n
$$

Both inequalities hold.

Therefore:

$$
f(n) \in \Theta(n)
$$

The function has a tight linear bound.

# 🗁 Common Big Theta Complexity Classes

| Complexity | Name | Typical example |
|---|---|---|
| \(\Theta(1)\) | Constant | Array index access |
| \(\Theta(\log n)\) | Logarithmic | Binary search worst-case |
| \(\Theta(n)\) | Linear | Complete array traversal |
| \(\Theta(n \log n)\) | Linearithmic | Merge sort |
| \(\Theta(n^2)\) | Quadratic | Comparing all pairs |
| \(\Theta(n^3)\) | Cubic | Three full nested loops |
| \(\Theta(2^n)\) | Exponential | Enumerating all subsets |
| \(\Theta(n!)\) | Factorial | Enumerating all permutations |

These examples assume the relevant operation counts have matching upper and lower bounds.

# 🗁 Constant Time — Θ(1)

An algorithm has constant time complexity when its operation count remains bounded above and below by positive constants, independently of input size.

```typescript
function getElement(
  items: number[],
  index: number
): number | undefined {
  return items[index];
}
```

The function performs a fixed number of operations.

Its complexity is:

$$
T(n) \in \Theta(1)
$$

This assumes ordinary constant-time array indexing in the computational model.

# 🗁 Logarithmic Time — Θ(log n)

Binary search repeatedly reduces its search interval by approximately half.

```typescript
function binarySearch(
  items: number[],
  target: number
): number {
  let left = 0;
  let right = items.length - 1;

  while (left <= right) {
    const middle = Math.floor((left + right) / 2);

    if (items[middle] === target) {
      return middle;
    }

    if (items[middle] < target) {
      left = middle + 1;
    } else {
      right = middle - 1;
    }
  }

  return -1;
}
```

For executions that continue until the search interval is exhausted, the number of iterations grows logarithmically.

The worst-case time complexity is:

$$
T_{\text{worst}}(n) \in \Theta(\log n)
$$

The best case is constant when the middle element matches immediately.

# 🗁 Linear Time — Θ(n)

An algorithm has linear time complexity when its work grows proportionally to the input size.

```typescript
function countOccurrences(
  items: number[],
  target: number
): number {
  let count = 0;

  for (const item of items) {
    if (item === target) {
      count++;
    }
  }

  return count;
}
```

Every element must be examined to calculate the total number of occurrences.

The algorithm performs \(n\) iterations.

Therefore:

$$
T(n) \in \Theta(n)
$$

# 🗁 Linearithmic Time — Θ(n log n)

Merge sort divides an array into smaller parts, sorts them recursively, and merges the results.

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

The recurrence relation is:

$$
T(n) = 2T(n/2) + \Theta(n)
$$

There are logarithmically many levels of recursive division, and each level performs linear total merging work.

Therefore:

$$
T(n) \in \Theta(n \log n)
$$

# 🗁 Quadratic Time — Θ(n²)

An algorithm has quadratic time complexity when it performs work proportional to the square of its input size.

```typescript
function printAllPairs(items: number[]): void {
  for (let i = 0; i < items.length; i++) {
    for (let j = 0; j < items.length; j++) {
      console.log(items[i], items[j]);
    }
  }
}
```

The inner loop executes \(n\) times for each of the \(n\) outer-loop iterations.

The total number of iterations is:

$$
T(n) = n \times n
$$

Therefore:

$$
T(n) \in \Theta(n^2)
$$

# 🗁 Exponential Time — Θ(2ⁿ)

Generating all subsets of an input collection requires producing \(2^n\) subsets.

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

The number of subsets is:

$$
2^n
$$

However, this implementation examines up to \(n\) bits for each subset and constructs the corresponding arrays.

Its total running time is:

$$
T(n) \in \Theta(n \cdot 2^n)
$$

The number of generated subsets itself is:

$$
\Theta(2^n)
$$

This distinction is important when analyzing output count versus total execution time.

# 🗁 Big Theta for Space Complexity

Big Theta can also describe a tight bound on memory consumption.

Consider a function that creates a new array containing every input element.

```typescript
function duplicate(items: number[]): number[] {
  const result: number[] = [];

  for (const item of items) {
    result.push(item);
  }

  return result;
}
```

The additional array contains exactly \(n\) elements.

Its auxiliary space growth is:

$$
S(n) \in \Theta(n)
$$

By contrast, a function that uses only a fixed number of additional variables has:

$$
S(n) \in \Theta(1)
$$

Recursive algorithms must also account for their call-stack usage.

The exact space bound depends on whether input storage and output storage are included in the measurement.

# 🗁 Big Theta and Different Execution Cases

Best, average, and worst cases describe different execution scenarios. Big Theta describes a tight bound on whichever scenario's function is being analyzed.

Consider linear search:

```typescript
function linearSearch(
  items: number[],
  target: number
): number {
  for (let i = 0; i < items.length; i++) {
    if (items[i] === target) {
      return i;
    }
  }

  return -1;
}
```

Its execution cases have different growth rates:

| Execution case | Operation growth | Tight bound |
|---|---|---|
| Best case | First element matches | \(\Theta(1)\) |
| Average case | Expected number of checks grows linearly under a uniform target-position model | \(\Theta(n)\) |
| Worst case | Last element matches or target is absent | \(\Theta(n)\) |

The important distinction is that Big Theta does not itself identify the execution case.

# 🗁 Simplifying Big Theta Expressions

Big Theta follows the same asymptotic simplification principles used in other asymptotic notations.

**Remove constant multipliers**

$$
\Theta(5n) = \Theta(n)
$$

**Remove lower-order terms**

$$
\Theta(n^2 + n + 10) = \Theta(n^2)
$$

**Keep the dominant growth term**

$$
\Theta(n^3 + n^2 + n) = \Theta(n^3)
$$

**Combine sequential operations**

$$
\Theta(n) + \Theta(n^2) = \Theta(n^2)
$$

**Analyze nested operations**

For two full loops, each executing \(n\) times:

$$
\Theta(n) \times \Theta(n) = \Theta(n^2)
$$

These simplifications assume the relevant functions satisfy the required nonnegative asymptotic bounds.

# 🗁 Comparing Asymptotic Bounds

Consider the function:

$$
f(n) = 4n^2 + 7n + 12
$$

It has the following bounds:

$$
f(n) \in O(n^2)
$$

$$
f(n) \in \Omega(n^2)
$$

Therefore:

$$
f(n) \in \Theta(n^2)
$$

The following diagram summarizes the relationship:

```mermaid
flowchart TD
    A["Function f(n)"] --> B["Upper bound: O(g(n))"]
    A --> C["Lower bound: Ω(g(n))"]
    B --> D["Same asymptotic growth function"]
    C --> D
    D --> E["Tight bound: Θ(g(n))"]
```

# 🗁 Common Misconceptions

**Big Theta means the exact number of operations**

Incorrect. It describes an asymptotically tight growth rate, not an exact operation count.

**Big Theta always means worst-case complexity**

Incorrect. It can describe the best, average, or worst-case function.

**Big Theta is always better than Big O**

Incorrect. They express different mathematical bounds and serve different analytical purposes.

**If an algorithm is O(n), it must be Θ(n)**

Incorrect. A constant-time algorithm is also \(O(n)\), but its tight bound is \(\Theta(1)\).

**Big Theta ignores input size**

Incorrect. It specifically describes how resource consumption grows as input size increases.

# 🗁 Practical Applications

Big Theta is useful when:

* Describing an algorithm's precise asymptotic growth category.
* Comparing algorithms with established matching upper and lower bounds.
* Evaluating scalability.
* Analyzing sorting and searching algorithms.
* Studying time and auxiliary-space requirements.
* Communicating algorithmic performance clearly.
* Establishing whether an upper bound is asymptotically tight.

# 🗁 Practical Analysis Checklist

When establishing a tight asymptotic bound:

1. Identify the function being analyzed.
2. Determine its dominant growth term.
3. Establish a valid upper bound.
4. Establish a valid lower bound.
5. Check whether both bounds use the same comparison function.
6. Identify suitable positive constants and an input threshold.
7. State the tight bound using Big Theta.
8. Specify the execution case and resource being measured.

# 🗁 Key Takeaways

* Big Theta notation represents an asymptotically tight bound.
* It combines matching Big O and Big Omega bounds.
* It can describe both time and space complexity.
* It does not inherently mean best-case or worst-case complexity.
* A tight bound describes growth rate, not exact operation count.
* The analyzed function determines which execution case is being bounded.
* Big Theta provides a concise way to communicate an algorithm's asymptotic growth.
