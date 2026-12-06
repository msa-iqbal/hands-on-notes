# Best, Average, and Worst-Case Complexity

Algorithm performance can vary depending on the input data, its arrangement, and the conditions under which an algorithm executes.

Even when an algorithm receives inputs of the same size, it may perform different numbers of operations.

Best-case, average-case, and worst-case analysis describe how an algorithm behaves across different possible inputs of a given size.

These three cases are essential for understanding algorithm performance, evaluating scalability, and making informed decisions when selecting algorithms.

# 🗁 Understanding Input-Dependent Performance

Consider a linear search algorithm that looks for a target value in an array.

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

Consider the following array:

```typescript
const items = [10, 20, 30, 40, 50];
```

The number of operations depends on the target's position.

| Target | Position | Elements examined |
|---|---:|---:|
| `10` | First | 1 |
| `20` | Second | 2 |
| `30` | Third | 3 |
| `40` | Fourth | 4 |
| `50` | Fifth | 5 |
| `100` | Not found | 5 |

The same algorithm and input size can produce different operation counts.

This is why algorithm analysis considers multiple execution cases.

# 🗁 Best-Case Complexity

Best-case complexity describes the minimum amount of work an algorithm performs for any valid input of a particular size.

It represents the most favorable input arrangement or condition.

For linear search, the best case occurs when the target is the first element.

```typescript
function linearSearchBestCase(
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

When the first element matches, the algorithm performs one comparison and returns immediately.

The operation count remains constant regardless of array size.

Therefore:

$$
T_{\text{best}}(n) \in \Theta(1)
$$

Best-case analysis is useful for understanding the most favorable performance an algorithm can achieve.

However, it does not describe how the algorithm behaves on difficult or typical inputs.

# 🗁 Average-Case Complexity

Average-case complexity describes the expected amount of work performed across possible inputs of a particular size, according to a specified probability distribution.

Unlike best-case and worst-case analysis, average-case analysis requires assumptions about how likely different inputs are.

Consider linear search again.

If the target is guaranteed to exist and is equally likely to appear at any position, the expected number of comparisons is:

$$
E[T(n)] = \frac{1}{n}
\sum_{i=1}^{n} i
$$

Using the arithmetic-series formula:

$$
E[T(n)] = \frac{n(n+1)}{2n}
$$

Therefore:

$$
E[T(n)] = \frac{n+1}{2}
$$

The expected number of comparisons grows linearly.

Thus:

$$
T_{\text{average}}(n) \in \Theta(n)
$$

This result depends on the assumption that the target exists and every position is equally likely.

If the target may be absent, the probability distribution must also account for unsuccessful searches.

# 🗁 Worst-Case Complexity

Worst-case complexity describes the maximum amount of work an algorithm performs for any valid input of a particular size.

It represents the most expensive execution scenario.

For linear search, the worst case occurs when:

* The target is the last element.
* The target does not exist in the array.

The algorithm must examine every element before returning.

```typescript
function linearSearchWorstCase(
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

For an array containing \(n\) elements, the algorithm performs \(n\) comparisons in the worst case.

Therefore:

$$
T_{\text{worst}}(n) \in \Theta(n)
$$

Worst-case analysis is particularly important when predictable performance is required.

# 🗁 Comparing the Three Cases

Consider linear search on an array of \(n\) elements.

| Case | Input condition | Comparisons | Complexity |
|---|---|---:|---|
| Best | Target is first | 1 | \(\Theta(1)\) |
| Average | Target is equally likely at any position and exists | \((n+1)/2\) | \(\Theta(n)\) |
| Worst | Target is last or absent | \(n\) | \(\Theta(n)\) |

The following diagram illustrates how linear search behaves under these conditions.

```mermaid
flowchart TD
    A["Start linear search"] --> B["Examine current element"]
    B --> C{"Target found?"}
    C -->|Yes| D["Return current index"]
    C -->|No| E{"More elements?"}
    E -->|Yes| B
    E -->|No| F["Return -1"]
    D --> G["Best case: first element"]
    D --> H["Other successful positions"]
    F --> I["Worst case: target absent"]
```

# 🗁 Best, Average, and Worst Case in Binary Search

Binary search works on sorted data and repeatedly divides the search interval.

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

Its performance varies according to the target's position in the binary search process.

| Case | Condition | Complexity |
|---|---|---|
| Best | Target matches the first middle element | \(\Theta(1)\) |
| Average | Expected number of search steps grows logarithmically under common distribution assumptions | \(\Theta(\log n)\) |
| Worst | Search continues until the interval is exhausted | \(\Theta(\log n)\) |

The worst-case search interval is approximately halved after every iteration.

The number of iterations is proportional to:

$$
\log_2(n)
$$

Therefore:

$$
T_{\text{worst}}(n) \in \Theta(\log n)
$$

# 🗁 Best, Average, and Worst Case in Sorting

Sorting algorithms also exhibit different performance characteristics across input arrangements.

Consider insertion sort.

```typescript
function insertionSort(items: number[]): number[] {
  const result = [...items];

  for (let i = 1; i < result.length; i++) {
    const current = result[i];
    let j = i - 1;

    while (j >= 0 && result[j] > current) {
      result[j + 1] = result[j];
      j--;
    }

    result[j + 1] = current;
  }

  return result;
}
```

Its performance depends heavily on the initial ordering of elements.

| Case | Input arrangement | Time complexity |
|---|---|---|
| Best | Already sorted | \(\Theta(n)\) |
| Average | Randomly ordered | \(\Theta(n^2)\) |
| Worst | Reverse sorted | \(\Theta(n^2)\) |

**Best case**

When the input is already sorted, the inner `while` condition fails immediately for each outer-loop iteration.

The algorithm performs approximately \(n-1\) comparisons.

$$
T_{\text{best}}(n) \in \Theta(n)
$$

**Average case**

For randomly ordered distinct elements, each inserted element shifts an expected number of previously sorted elements proportional to the size of its prefix.

The total work is quadratic.

$$
T_{\text{average}}(n) \in \Theta(n^2)
$$

**Worst case**

When the array is reverse sorted, every new element must move past all previously processed elements.

The number of shifts is:

$$
1 + 2 + 3 + \cdots + (n-1)
$$

Therefore:

$$
T_{\text{worst}}(n) \in \Theta(n^2)
$$

# 🗁 Mathematical Representation of the Three Cases

Let \(A_n\) represent the set of all valid inputs of size \(n\), and let \(T(x)\) represent the algorithm's resource consumption for input \(x\).

**Best case**

The minimum resource consumption:

$$
T_{\text{best}}(n) =
\min_{x \in A_n} T(x)
$$

**Worst case**

The maximum resource consumption:

$$
T_{\text{worst}}(n) =
\max_{x \in A_n} T(x)
$$

**Average case**

The expected resource consumption under a probability distribution \(P\):

$$
T_{\text{average}}(n) =
\sum_{x \in A_n} P(x)T(x)
$$

Where:

$$
\sum_{x \in A_n} P(x) = 1
$$

For continuous input spaces, the expectation is expressed using an integral instead of a finite sum.

These definitions apply to time or another measurable resource, such as memory consumption.

# 🗁 Average-Case Analysis Requires Probability Assumptions

Average-case complexity cannot be determined reliably without defining how inputs are distributed.

Consider linear search.

Suppose a target is equally likely to appear at any of the \(n\) positions and is guaranteed to exist.

The expected comparison count is:

$$
E[T(n)] = \frac{n+1}{2}
$$

Now suppose the target is absent with probability \(p\), and otherwise is equally likely to appear at any position.

An unsuccessful search performs \(n\) comparisons.

The expected comparison count becomes:

$$
E[T(n)] =
(1-p)\frac{n+1}{2} + pn
$$

For any fixed \(p\) between zero and one, this remains linear:

$$
T_{\text{average}}(n) \in \Theta(n)
$$

The probability assumptions affect the expected operation count and its constants.

# 🗁 Worst-Case Versus Average-Case Analysis

Both approaches are important, but they answer different questions.

| Consideration | Average case | Worst case |
|---|---|---|
| Measures | Expected resource consumption | Maximum resource consumption |
| Requires probability model | Yes | No |
| Predictability | Depends on input distribution | Provides an upper guarantee |
| Typical use | Expected practical performance | Performance guarantees |
| Main concern | Typical workload behavior | Most expensive valid input |

Worst-case analysis is especially useful when performance guarantees matter.

Average-case analysis is valuable when realistic input distributions are known or can be modeled.

# 🗁 Relationship with Big O, Big Omega, and Big Theta

Best, average, and worst cases are separate from asymptotic notation.

Big O, Big Omega, and Big Theta describe mathematical bounds on a function.

Best, average, and worst cases identify which function is being analyzed.

For example, linear search has:

| Execution case | Upper bound | Lower bound | Tight bound |
|---|---|---|---|
| Best | \(O(1)\) | \(\Omega(1)\) | \(\Theta(1)\) |
| Average under uniform successful-position assumptions | \(O(n)\) | \(\Omega(n)\) | \(\Theta(n)\) |
| Worst | \(O(n)\) | \(\Omega(n)\) | \(\Theta(n)\) |

This distinction prevents the common mistake of treating Big O as synonymous with worst-case complexity or Big Omega as synonymous with best-case complexity.

# 🗁 Best, Average, and Worst-Case Space Complexity

The same analysis can be applied to memory consumption.

Consider a recursive algorithm whose recursion depth depends on its input.

```typescript
function recursiveSum(
  items: number[],
  index: number = 0
): number {
  if (index >= items.length) {
    return 0;
  }

  return items[index] + recursiveSum(items, index + 1);
}
```

The recursion depth is proportional to the number of elements.

For every nonempty input of size \(n\), the maximum call-stack depth is \(n+1\), including the base case.

Its auxiliary space complexity is:

$$
S(n) \in \Theta(n)
$$

In this example, the best, average, and worst cases all have linear stack usage because every execution follows the same recursive structure.

Not every algorithm has different space complexity across its execution cases.

# 🗁 Choosing the Right Case for Analysis

Use the appropriate case based on the problem being investigated.

**Use best-case analysis when:**

* Understanding the most favorable possible execution.
* Studying algorithms that can terminate early.
* Measuring performance on especially favorable input arrangements.

**Use average-case analysis when:**

* Estimating expected performance for realistic workloads.
* A probability distribution can be defined.
* Comparing algorithms under a known input model.

**Use worst-case analysis when:**

* Establishing an upper performance guarantee.
* Building systems with strict latency requirements.
* Evaluating algorithms against adversarial inputs.
* Avoiding unexpectedly expensive executions.

For many production systems, average-case performance is useful for capacity planning, while worst-case analysis helps identify potential performance limits.

# 🗁 Practical Analysis Checklist

When analyzing an algorithm's execution cases:

1. Identify the input size and valid input space.
2. Determine which input characteristics affect execution.
3. Identify the minimum-work input.
4. Identify the maximum-work input.
5. Define a probability distribution if average-case analysis is required.
6. Count the relevant operations or memory usage.
7. Derive separate functions for each case.
8. Express each function using appropriate asymptotic notation.
9. Document assumptions about input distribution and computational model.

# 🗁 Key Takeaways

* Best case describes minimum resource consumption for a given input size.
* Average case describes expected resource consumption under a defined probability distribution.
* Worst case describes maximum resource consumption for a given input size.
* The same algorithm can have significantly different complexity across these cases.
* Average-case analysis requires explicit probability assumptions.
* Best, average, and worst cases are independent of Big O, Big Omega, and Big Theta.
* Worst-case analysis is useful for establishing performance guarantees.
* Average-case analysis helps estimate expected behavior under realistic workloads.
