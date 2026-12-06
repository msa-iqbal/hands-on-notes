# Complexity Analysis

Complexity analysis is the process of evaluating how efficiently an algorithm uses computational resources as its input size increases.

It helps developers understand how an algorithm performs in terms of execution time and memory consumption. Instead of measuring performance on a particular computer, complexity analysis studies how resource requirements grow relative to the input size.

This section introduces the mathematical foundations of algorithm analysis, including time complexity, space complexity, asymptotic notation, and best, average, and worst-case analysis.

# 🗁 Learning Objectives

After completing this section, you should be able to:

* Understand why algorithm complexity analysis is important.
* Differentiate between time complexity and space complexity.
* Understand how input size affects algorithm performance.
* Interpret Big O, Big Omega, and Big Theta notation.
* Identify best-case, average-case, and worst-case complexity.
* Analyze loops, nested loops, and recursive operations.
* Estimate the complexity of TypeScript implementations.
* Compare algorithms based on their computational requirements.

# 🗁 Topics Covered

| File | Topic | Description |
|---|---|---|
| `01-time-complexity.md` | Time Complexity | Measuring how an algorithm's execution time grows |
| `02-space-complexity.md` | Space Complexity | Measuring memory requirements |
| `03-big-o.md` | Big O Notation | Understanding asymptotic upper bounds |
| `04-big-omega.md` | Big Omega Notation | Understanding asymptotic lower bounds |
| `05-big-theta.md` | Big Theta Notation | Understanding tight asymptotic bounds |
| `06-best-average-worst-case.md` | Case Analysis | Comparing different input scenarios |
| `07-complexity-analysis.md` | Complexity Analysis | Analyzing algorithm implementations systematically |

# 🗁 What Is Algorithm Complexity?

Algorithm complexity describes the relationship between an algorithm's resource requirements and its input size.

Consider an algorithm that searches for a value in an array.

```typescript
function findValue(numbers: number[], target: number): number {
    for (let i = 0; i < numbers.length; i++) {
        if (numbers[i] === target) {
            return i;
        }
    }

    return -1;
}
```

The number of comparisons depends on the array length and the position of the target.

For an array containing 10 elements, the algorithm performs at most 10 comparisons.

For an array containing 1,000 elements, it performs at most 1,000 comparisons.

The algorithm's execution requirements grow with the input size.

# 🗁 Types of Complexity

Algorithm analysis primarily considers two resources.

**Time Complexity**

Time complexity describes how the number of computational operations grows as the input size increases.

**Space Complexity**

Space complexity describes how the memory requirements grow as the input size increases.

Both are important when selecting algorithms for practical applications.

# 🗁 Understanding Input Size

Input size is commonly represented using the variable \(n\).

For example:

* An array containing 5 elements has \(n = 5\).
* An array containing 100 elements has \(n = 100\).
* A string containing 1,000 characters has \(n = 1000\).

For multiple inputs, complexity may depend on more than one variable.

For example, an algorithm processing two arrays may have complexity expressed using \(n\) and \(m\).

# 🗁 Common Complexity Classes

The following table introduces common complexity classes.

| Complexity | Name | General Behavior |
|---|---|---|
| \(O(1)\) | Constant | Does not grow with input size |
| \(O(\log n)\) | Logarithmic | Grows slowly as input increases |
| \(O(n)\) | Linear | Grows proportionally to input size |
| \(O(n \log n)\) | Linearithmic | Common in efficient comparison sorting |
| \(O(n^2)\) | Quadratic | Often produced by two nested loops |
| \(O(n^3)\) | Cubic | Often produced by three nested loops |
| \(O(2^n)\) | Exponential | Grows exponentially |
| \(O(n!)\) | Factorial | Grows extremely rapidly |

These expressions describe asymptotic growth rather than exact execution time.

# 🗁 Complexity Growth Comparison

```mermaid
flowchart TD
    A["Algorithm Complexity"] --> B["Constant: O(1)"]
    A --> C["Logarithmic: O(log n)"]
    A --> D["Linear: O(n)"]
    A --> E["Linearithmic: O(n log n)"]
    A --> F["Polynomial: O(n²), O(n³)"]
    A --> G["Exponential: O(2ⁿ)"]
    A --> H["Factorial: O(n!)"]
```

# 🗁 Why Complexity Analysis Matters

Complexity analysis helps developers:

* Select appropriate algorithms for large datasets.
* Identify inefficient operations.
* Predict how performance changes as input grows.
* Understand time and memory trade-offs.
* Compare alternative implementations.
* Avoid performance bottlenecks.
* Design scalable applications.

An algorithm that works efficiently with 100 records may become impractical with millions of records. Complexity analysis helps identify these limitations before they become serious problems.

# 🗁 TypeScript as the Implementation Language

All practical implementations in this curriculum use TypeScript.

TypeScript provides useful language features for algorithm development:

* Explicit types for inputs and outputs.
* Interfaces for representing data structures.
* Generics for reusable algorithms.
* Classes for implementing complex data structures.
* Compile-time type checking.

However, algorithm complexity is independent of TypeScript. The same mathematical principles apply to JavaScript, Python, Java, C++, and other programming languages.

# 🗁 Recommended Study Sequence

Follow the files in their original order:

1. Time complexity
2. Space complexity
3. Big O notation
4. Big Omega notation
5. Big Theta notation
6. Best, average, and worst cases
7. Complete complexity analysis

Understanding these concepts will establish the foundation needed to analyze the algorithms and data structures covered in subsequent sections.

# 🗁 Expected Outcome

After completing this section, you should be able to evaluate the computational efficiency of basic and intermediate algorithms, explain their asymptotic growth, and make informed decisions when comparing alternative solutions.
