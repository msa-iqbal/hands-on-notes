# Algorithms

Algorithms are the foundation of computer science and software development. They provide systematic procedures for solving computational problems through a sequence of well-defined instructions.

Every software application relies on algorithms to process data, perform calculations, make decisions, search information, organize records, and execute complex operations.

Understanding algorithms is essential for writing efficient, scalable, and maintainable software.

This documentation provides a structured learning path covering algorithm fundamentals, complexity analysis, data structures, searching, sorting, recursion, greedy algorithms, dynamic programming, and problem-solving techniques.

# 🗁 Learning Objectives

By completing this curriculum, you should be able to:

* Understand fundamental algorithmic concepts.
* Analyze time and space complexity.
* Understand Big O, Big Omega, and Big Theta notation.
* Implement common data structures using TypeScript.
* Understand searching and sorting algorithms.
* Apply recursion and backtracking techniques.
* Solve problems using greedy algorithms.
* Understand dynamic programming and optimization.
* Recognize common algorithmic patterns.
* Analyze algorithm correctness and performance.
* Develop efficient solutions to practical programming problems.

# 🗁 Curriculum Structure

The curriculum is divided into sixteen sections.

| Section | Topic | Description |
|---|---|---|
| 01 | Complexity | Time complexity, space complexity, asymptotic notation, and complexity analysis |
| 02 | Arrays | Array fundamentals, traversal, insertion, deletion, two pointers, sliding window, and prefix sums |
| 03 | Strings | String fundamentals, traversal, manipulation, searching, palindromes, and anagrams |
| 04 | Linked List | Singly, doubly, and circular linked lists, operations, and pointer techniques |
| 05 | Stack | Stack operations, implementation, monotonic stacks, and expression evaluation |
| 06 | Queue | Queue operations, circular queues, deques, and priority queues |
| 07 | Hash Table | Hash functions, collision handling, chaining, open addressing, maps, and sets |
| 08 | Tree | Binary trees, tree traversal, BST, AVL, red-black trees, tries, and advanced trees |
| 09 | Heap | Min-heaps, max-heaps, priority queues, and heap sort |
| 10 | Graph | Graph representation, BFS, DFS, shortest paths, and spanning trees |
| 11 | Sorting | Fundamental sorting algorithms and performance comparisons |
| 12 | Searching | Linear search, binary search, interpolation search, and search on answer |
| 13 | Recursion | Recursive fundamentals, call stack, tail recursion, and backtracking |
| 14 | Greedy | Greedy-choice strategy, scheduling, knapsack, and Huffman coding |
| 15 | Dynamic Programming | Memoization, tabulation, and optimization problems |
| 16 | Problem Solving | Problem analysis, algorithmic patterns, invariants, edge cases, and optimization |

# 🗁 Structure

The notes progress from **complexity analysis → fundamental data structures → core algorithms → algorithmic paradigms → problem solving**.

The first section establishes how to analyze algorithm performance through time and space complexity. The next sections cover fundamental data structures, including arrays, strings, linked lists, stacks, queues, hash tables, trees, heaps, and graphs.

Sorting and searching then introduce core algorithmic techniques for organizing and locating data. Recursion, greedy algorithms, and dynamic programming build on these foundations to introduce increasingly powerful approaches for solving complex problems.

The final section focuses on practical problem solving, combining analysis, reusable techniques, correctness, edge-case handling, and optimization into a systematic approach.

Each topic is separated into focused notes for easier learning, implementation, revision, reference, and problem solving.

# 🗁 Learning Path

Follow the sections in their original order.

```mermaid
flowchart TD
    A["Complexity Analysis"] --> B["Arrays"]
    B --> C["Strings"]
    C --> D["Linked Lists"]
    D --> E["Stacks"]
    E --> F["Queues"]
    F --> G["Hash Tables"]
    G --> H["Trees"]
    H --> I["Heaps"]
    I --> J["Graphs"]
    J --> K["Sorting"]
    K --> L["Searching"]
    L --> M["Recursion"]
    M --> N["Greedy Algorithms"]
    N --> O["Dynamic Programming"]
    O --> P["Problem Solving"]
```

# 🗁 Programming Language

TypeScript is the primary implementation language throughout this curriculum.

TypeScript is suitable because it provides:

* Static type checking.
* Interfaces for defining data structures.
* Generics for reusable algorithms.
* Classes for object-oriented implementations.
* Clear function input and return types.
* Strong integration with modern JavaScript development.

Algorithmic concepts remain language-independent. The examples will focus on TypeScript without making the explanations dependent on a particular language.

# 🗁 Recommended Prerequisites

Before studying this curriculum, you should understand:

* Variables and data types.
* Operators and expressions.
* Conditional statements.
* Loops and iteration.
* Functions and parameters.
* Arrays and objects.
* Basic TypeScript syntax.
* Basic mathematical operations.

# 🗁 How to Study Each Topic

For every algorithm or data structure:

1. Understand the fundamental concept.
2. Study how it works internally.
3. Trace the algorithm using examples.
4. Implement it using TypeScript.
5. Analyze time complexity.
6. Analyze space complexity.
7. Test different input scenarios.
8. Evaluate edge cases.
9. Solve related programming problems.
10. Compare alternative implementations.

# 🗁 Implementation Standards

The examples in this curriculum will follow these conventions:

* Use TypeScript for practical implementations.
* Prefer explicit types for inputs and outputs.
* Use interfaces and generics where appropriate.
* Explain important implementation decisions.
* Include complete and understandable code examples.
* Avoid unnecessary dependencies.
* Implement fundamental data structures manually when learning their internals.
* Include time and space complexity for algorithm implementations.
* Use Mermaid for diagrams when they improve understanding.

# 🗁 Expected Outcome

After completing this curriculum, you should be able to understand, implement, analyze, and optimize common algorithms and data structures.

You will develop the ability to approach programming problems systematically, select appropriate solutions, evaluate their computational efficiency, and apply algorithmic thinking to real-world software development.
