# Tail Recursion

**Tail recursion** is a form of recursion in which the recursive function call is the final operation performed by the current function invocation.

After the recursive call returns, the current invocation has no additional computation to perform.

Tail recursion is important because it can sometimes be transformed into iteration or optimized by a runtime to reduce call stack usage.

However, JavaScript and TypeScript developers should not assume that tail-recursive functions automatically execute without growing the call stack.

# 🗁 Understanding Tail Recursion

Consider a recursive function that calculates the factorial of a number.

```typescript
function factorial(n: number): number {
  if (n === 0) {
    return 1;
  }

  return n * factorial(n - 1);
}
```

This function is recursive, but it is not tail-recursive.

The recursive call is part of a multiplication expression:

```typescript
return n * factorial(n - 1);
```

After `factorial(n - 1)` returns, the current invocation must still multiply the result by `n`.

The current function cannot finish immediately when the recursive call returns.

A tail-recursive implementation moves the pending calculation into an accumulator.

```typescript
function factorialTail(
  n: number,
  accumulator = 1
): number {
  if (n === 0) {
    return accumulator;
  }

  return factorialTail(n - 1, accumulator * n);
}

console.log(factorialTail(5)); // 120
```

The recursive call is now the final operation:

```typescript
return factorialTail(n - 1, accumulator * n);
```

The multiplication happens before the recursive call. Once the next invocation returns, the current invocation has nothing left to calculate.

# 🗁 Tail Position

A function call is in **tail position** when its result is returned directly by the current function without additional computation.

### 🖆 Non-Tail-Recursive Example

```typescript
function sumTo(n: number): number {
  if (n === 0) {
    return 0;
  }

  return n + sumTo(n - 1);
}
```

The recursive call is followed by an addition operation.

Conceptually:

\[
S(n)=n+S(n-1)
\]

The current invocation must preserve `n` until the recursive result becomes available.

### 🖆 Tail-Recursive Example

```typescript
function sumToTail(
  n: number,
  accumulator = 0
): number {
  if (n === 0) {
    return accumulator;
  }

  return sumToTail(n - 1, accumulator + n);
}

console.log(sumToTail(5)); // 15
```

The accumulated result is passed to the next invocation.

The recursive call itself becomes the final operation.

### 🖆 Execution Comparison

```mermaid
flowchart TD
    A["Non-tail recursion"] --> B["Make recursive call"]
    B --> C["Wait for result"]
    C --> D["Perform pending operation"]
    D --> E["Return result"]

    F["Tail recursion"] --> G["Update accumulator"]
    G --> H["Make final recursive call"]
    H --> I["Return result directly"]
```

# 🗁 Accumulators in Tail Recursion

An **accumulator** is a parameter that carries the intermediate result from one recursive invocation to the next.

Instead of waiting for recursive calls to return before performing calculations, the function updates the accumulated value before making the next call.

### 🖆 Factorial with an Accumulator

The factorial definition is:

\[
n! = n \times (n-1)!
\]

The accumulator stores the multiplication result as recursion progresses.

```typescript
function factorialTail(
  n: number,
  accumulator = 1
): number {
  if (!Number.isInteger(n) || n < 0) {
    throw new Error("n must be a non-negative integer");
  }

  if (n === 0) {
    return accumulator;
  }

  return factorialTail(
    n - 1,
    accumulator * n
  );
}

console.log(factorialTail(5)); // 120
```

For `factorialTail(5)`:

| Invocation | `n` | Accumulator |
|---|---:|---:|
| Initial | 5 | 1 |
| Next | 4 | 5 |
| Next | 3 | 20 |
| Next | 2 | 60 |
| Next | 1 | 120 |
| Base case | 0 | 120 |

The base case returns the accumulated result.

### 🖆 Sum with an Accumulator

```typescript
function sumToTail(
  n: number,
  accumulator = 0
): number {
  if (!Number.isInteger(n) || n < 0) {
    throw new Error("n must be a non-negative integer");
  }

  if (n === 0) {
    return accumulator;
  }

  return sumToTail(
    n - 1,
    accumulator + n
  );
}

console.log(sumToTail(5)); // 15
```

### 🖆 Array Sum with an Accumulator

```typescript
function arraySumTail(
  values: number[],
  index = 0,
  accumulator = 0
): number {
  if (index >= values.length) {
    return accumulator;
  }

  return arraySumTail(
    values,
    index + 1,
    accumulator + values[index]
  );
}

console.log(arraySumTail([10, 20, 30])); // 60
```

The accumulator carries the sum of all elements processed so far.

# 🗁 Tail-Recursive Algorithms

Tail recursion is useful when a problem can be solved by carrying enough state into the next recursive invocation.

### 🖆 Countdown

```typescript
function countdown(n: number): void {
  if (n <= 0) {
    return;
  }

  console.log(n);

  return countdown(n - 1);
}

countdown(3);
```

Output:

```text
3
2
1
```

The recursive call is the final operation.

### 🖆 Greatest Common Divisor

The Euclidean algorithm calculates the greatest common divisor using repeated remainder operations.

\[
gcd(a,b)=gcd(b,a\bmod b)
\]

The base case is reached when `b` becomes zero.

```typescript
function gcd(a: number, b: number): number {
  if (!Number.isSafeInteger(a) || !Number.isSafeInteger(b)) {
    throw new Error("Inputs must be safe integers");
  }

  a = Math.abs(a);
  b = Math.abs(b);

  if (b === 0) {
    return a;
  }

  return gcd(b, a % b);
}

console.log(gcd(48, 18)); // 6
```

This implementation is tail-recursive because the recursive call is the final operation.

Its time complexity is O(log(min(a, b))) for positive inputs, and its recursive depth is logarithmic in the smaller input.

### 🖆 Reverse a String

A recursive implementation can build the reversed string using an accumulator.

```typescript
function reverseStringTail(
  value: string,
  index = 0,
  accumulator = ""
): string {
  if (index >= value.length) {
    return accumulator;
  }

  return reverseStringTail(
    value,
    index + 1,
    value[index] + accumulator
  );
}

console.log(reverseStringTail("hello")); // "olleh"
```

The function processes one character per call and prepends it to the accumulator.

This implementation has O(n²) time complexity in typical JavaScript string implementations because repeated string concatenation can copy previously accumulated content. It also uses O(n) recursive depth.

Tail position does not automatically make an algorithm efficient.

# 🗁 Tail Recursion Versus Non-Tail Recursion

The main distinction is whether additional computation remains after the recursive call returns.

| Characteristic | Tail recursion | Non-tail recursion |
|---|---|---|
| Recursive call position | Final operation | Followed by additional work |
| Pending computation | Passed as parameters or completed before recursion | Preserved for after the call |
| Accumulator | Commonly used | Not required |
| Call stack | Can be optimized by suitable runtimes | Usually grows with recursive depth |
| Conversion to iteration | Often straightforward | May require explicit state or a stack |

Consider these implementations:

```typescript
// Non-tail-recursive
function factorial(n: number): number {
  if (n === 0) {
    return 1;
  }

  return n * factorial(n - 1);
}

// Tail-recursive
function factorialTail(
  n: number,
  accumulator = 1
): number {
  if (n === 0) {
    return accumulator;
  }

  return factorialTail(
    n - 1,
    accumulator * n
  );
}
```

Both calculate factorial, but their execution structures differ.

# 🗁 Tail Call Optimization

**Tail Call Optimization (TCO)** is a runtime or compiler optimization that allows a function to execute a tail-position function call without retaining an additional stack frame for the current invocation.

Instead of continually adding new frames, an implementation can reuse the current frame or otherwise maintain bounded call stack usage.

### 🖆 Without Tail Call Optimization

Suppose a tail-recursive function executes with input 1000.

Each recursive call creates another active stack frame.

```text
Top
┌────────────────────┐
│ function(0)        │
├────────────────────┤
│ function(1)        │
├────────────────────┤
│ function(2)        │
├────────────────────┤
│ ...                │
├────────────────────┤
│ function(1000)     │
└────────────────────┘
Bottom
```

The call stack still grows with recursion depth.

### 🖆 With Tail Call Optimization

A runtime that implements proper tail calls can reuse the current execution frame.

Conceptually:

```text
┌────────────────────┐
│ Current invocation │
│ Updated arguments  │
└────────────────────┘
```

The stack space for repeated tail calls can remain bounded.

This optimization does not change the algorithm's logical number of steps. It changes how the runtime manages execution state.

# 🗁 Tail Recursion in JavaScript and TypeScript

JavaScript specifies proper tail calls under strict conditions in its language specification, but practical support is limited and inconsistent across commonly used JavaScript runtimes.

TypeScript does not introduce a separate execution engine. TypeScript code is generally compiled to JavaScript, so its tail-call behavior depends on the JavaScript runtime.

For practical application development:

* Do not assume a tail-recursive function is stack-safe.
* Do not rely on accumulator parameters to prevent stack overflow.
* Do not assume TypeScript compilation automatically converts recursion into loops.
* Prefer iteration for deeply recursive linear algorithms when stack safety matters.
* Use explicit stacks for recursive algorithms that require preserving multiple pending operations.

# 🗁 Converting Tail Recursion into Iteration

Tail-recursive algorithms are often easy to convert into loops because their state is already represented by parameters.

### 🖆 Recursive Factorial

```typescript
function factorialTail(
  n: number,
  accumulator = 1
): number {
  if (!Number.isInteger(n) || n < 0) {
    throw new Error("n must be a non-negative integer");
  }

  if (n === 0) {
    return accumulator;
  }

  return factorialTail(n - 1, accumulator * n);
}
```

### 🖆 Iterative Factorial

```typescript
function factorialIterative(n: number): number {
  if (!Number.isInteger(n) || n < 0) {
    throw new Error("n must be a non-negative integer");
  }

  let accumulator = 1;

  while (n > 0) {
    accumulator *= n;
    n--;
  }

  return accumulator;
}

console.log(factorialIterative(5)); // 120
```

The recursive parameters become loop variables.

The base-case condition becomes the loop termination condition.

### 🖆 State Transformation

| Tail-recursive operation | Iterative equivalent |
|---|---|
| Recursive parameter | Loop variable |
| Accumulator update | Variable assignment |
| Recursive call | Next loop iteration |
| Base case | Loop termination |
| Returned accumulator | Final return value |

The iterative implementation avoids recursive call stack growth.

# 🗁 Complexity Analysis

Tail recursion does not automatically improve time complexity.

Consider factorial:

```typescript
function factorialTail(
  n: number,
  accumulator = 1
): number {
  if (n === 0) {
    return accumulator;
  }

  return factorialTail(n - 1, accumulator * n);
}
```

For an input `n`:

| Metric | Complexity without TCO |
|---|---|
| Time | O(n) |
| Recursive calls | O(n) |
| Call stack space | O(n) |
| Additional local state per call | O(1) |

If a runtime properly optimizes the tail calls, the call stack usage can become O(1).

The algorithm still performs O(n) work.

For JavaScript and TypeScript, the practical assumption should remain O(n) call stack space unless the execution environment explicitly guarantees the optimization.

# 🗁 Common Tail Recursion Mistakes

### 🖆 Performing Work After the Recursive Call

```typescript
function notTailRecursive(n: number): number {
  if (n === 0) {
    return 0;
  }

  const result = notTailRecursive(n - 1);

  return result + n;
}
```

The addition happens after the recursive call returns. Therefore, this is not tail recursion.

### 🖆 Incorrect Accumulator Update

```typescript
function brokenSum(
  n: number,
  accumulator = 0
): number {
  if (n === 0) {
    return accumulator;
  }

  return brokenSum(n - 1, accumulator);
}
```

The accumulator is never updated, so the function returns zero for every non-negative input.

The correct recursive call is:

```typescript
return brokenSum(n - 1, accumulator + n);
```

### 🖆 Incorrect Initial Accumulator

The initial accumulator must represent the identity value of the operation.

| Operation | Identity value |
|---|---:|
| Addition | 0 |
| Multiplication | 1 |
| Logical AND | true |
| Logical OR | false |

Using an incorrect initial value changes the result.

### 🖆 Assuming Tail Recursion Prevents Stack Overflow

```typescript
function deepTailRecursion(
  n: number,
  accumulator = 0
): number {
  if (n === 0) {
    return accumulator;
  }

  return deepTailRecursion(n - 1, accumulator + 1);
}
```

This is tail-recursive, but in a JavaScript runtime without applicable proper tail-call optimization, a sufficiently large input can still overflow the call stack.

### 🖆 Confusing Tail Recursion with Iteration

Tail recursion remains recursion. It still describes repeated function invocations.

An iterative loop uses explicit control flow rather than recursively invoking the function.

The two approaches may be logically equivalent, but their runtime behavior is not automatically identical.

# 🗁 When to Use Tail Recursion

Tail recursion is useful when:

* The recursive operation naturally carries state forward.
* An accumulator simplifies the algorithm.
* A recursive mathematical definition can be expressed as a final recursive call.
* The algorithm may later be transformed into an iterative implementation.
* The recursive structure improves clarity without creating excessive stack depth.

Consider iteration instead when:

* The input can create very deep recursion.
* The runtime does not guarantee tail-call optimization.
* The algorithm is a straightforward linear process.
* Predictable stack usage is important.
* The implementation needs to support large input sizes.

# 🗁 Practice Exercises

### 🖆 Beginner Exercises

* Convert factorial into a tail-recursive implementation.
* Implement a tail-recursive sum from one to `n`.
* Write a tail-recursive countdown.
* Reverse a string using an accumulator.
* Identify whether a given recursive function is tail-recursive.

### 🖆 Intermediate Exercises

* Implement the Euclidean GCD algorithm using tail recursion.
* Calculate the sum of an array using an accumulator.
* Convert a non-tail-recursive factorial into tail recursion.
* Convert a tail-recursive function into an iterative loop.
* Compare the stack usage of recursive and iterative implementations.

### 🖆 Advanced Exercises

* Implement a tail-recursive list traversal.
* Build a tail-recursive function that counts matching elements.
* Convert a recursive numeric algorithm into an accumulator-based form.
* Analyze a recursive algorithm and identify whether its final call is in tail position.
* Compare tail-recursive and iterative implementations in a JavaScript runtime.

# 🗁 Key Takeaways

* Tail recursion occurs when the recursive call is the final operation of a function invocation.
* An accumulator commonly carries intermediate results between recursive calls.
* Tail recursion differs from non-tail recursion because no additional computation remains after the recursive call.
* Tail Call Optimization can reduce call stack usage by reusing execution frames.
* JavaScript and TypeScript developers should not assume TCO is available.
* Tail-recursive algorithms can often be converted directly into iterative loops.
* Tail recursion does not automatically improve time complexity or guarantee stack safety.
