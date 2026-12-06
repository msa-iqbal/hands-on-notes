# Programming Terms

Programming is the process of designing and writing instructions that computers execute to perform specific tasks. It involves programming languages, algorithms, data structures, computational logic, memory management, software development techniques, and runtime environments.

This glossary provides definitions of commonly used programming terminology across languages such as C, C++, Java, JavaScript, TypeScript, Python, PHP, Go, Rust, and others.

# 🗁 Programming Fundamentals

| Term | Definition |
|---|---|
| Programming | Process of creating instructions that computers execute |
| Programming Language | Formal language used to express computational instructions |
| Source Code | Human-readable instructions written in a programming language |
| Program | Set of instructions designed to perform a particular task |
| Application | Software designed to provide functionality to users or other systems |
| Script | Program commonly executed by an interpreter or runtime |
| Syntax | Rules governing the valid structure of statements and expressions |
| Semantics | Meaning and behavior of programming constructs |
| Statement | Instruction that performs an operation |
| Expression | Combination of values, variables, and operators that produces a value |
| Literal | Value written directly in source code |
| Identifier | Name assigned to a variable, function, class, or other programming entity |
| Keyword | Reserved word with a predefined meaning in a language |
| Reserved Word | Word that cannot be used as an ordinary identifier in a particular context |
| Token | Smallest meaningful lexical unit recognized by a compiler or interpreter |
| Lexeme | Actual character sequence representing a token |
| Comment | Source-code annotation generally ignored during program execution |
| Whitespace | Spaces, tabs, and line breaks used to separate or format source code |
| Delimiter | Character or sequence that separates or encloses programming constructs |
| Operator | Symbol or keyword that performs an operation |
| Operand | Value or expression on which an operator acts |
| Operand Arity | Number of operands an operator accepts |
| Precedence | Rules determining which operators are evaluated first |
| Associativity | Rules determining how operators of equal precedence are grouped |
| Evaluation | Process of determining the value of an expression |
| Execution | Process of carrying out program instructions |
| Control Flow | Order in which program instructions execute |
| Data Flow | Movement and transformation of data through a program |
| State | Current values and conditions maintained by a program |
| Side Effect | Observable change caused by evaluating an expression or executing an operation beyond producing its result |
| Deterministic Program | Program that produces the same result for the same relevant inputs and execution conditions |
| Non-Deterministic Behavior | Behavior that may produce different execution outcomes under apparently similar conditions |
| Undefined Behavior | Behavior for which a language specification imposes no requirements |
| Implementation-Defined Behavior | Behavior for which a language implementation must document its chosen behavior |
| Unspecified Behavior | Behavior for which a language specification permits multiple possibilities without requiring documentation of the selected one |

# 🗁 Variables and Data Types

| Term | Definition |
|---|---|
| Variable | Named storage location or binding used to represent a value |
| Constant | Value or binding that cannot be reassigned or modified according to language rules |
| Declaration | Introduction of an identifier and its associated properties |
| Definition | Provision of an entity's implementation or storage where required |
| Initialization | Assignment of an initial value during creation |
| Assignment | Operation that stores or associates a value with a variable |
| Reassignment | Replacing a variable's previously associated value |
| Data Type | Classification defining the kind of value and permitted operations |
| Primitive Type | Basic built-in data type provided by a language |
| Composite Type | Type constructed from multiple values or other types |
| Reference Type | Type whose values refer to objects or other entities |
| Value Type | Type whose variables or values represent data directly according to the language's value semantics |
| Integer | Numeric type representing whole numbers |
| Floating-Point Number | Numeric representation supporting fractional values |
| Double Precision | Floating-point representation commonly using 64 bits |
| Boolean | Logical data type representing true or false |
| Character | Data type representing a character or code unit, depending on the language |
| String | Sequence of characters or code units |
| Array | Indexed collection of elements |
| Object | Entity containing properties and potentially associated behavior |
| Enumeration (Enum) | Type defining a set of named constants |
| Structure (Struct) | User-defined type grouping related data fields |
| Union | Type whose members share overlapping storage in languages that support it |
| Tuple | Ordered collection of values that may have different types |
| Record | Structured collection of named fields |
| Nullable Type | Type that permits a null or absent value |
| Optional Type | Type representing either a present value or its absence |
| Dynamic Type | Type whose exact value type may be determined at runtime |
| Static Type | Type information established before program execution |
| Type Annotation | Explicit declaration of a variable, parameter, or expression type |
| Type Inference | Automatic determination of types from context or expressions |
| Type Conversion | Transformation of a value from one type to another |
| Type Casting | Explicit or language-specific conversion or interpretation of a value as another type |
| Implicit Conversion | Conversion performed automatically by language rules |
| Explicit Conversion | Conversion requested directly by the programmer |
| Type Coercion | Automatic conversion of values during language operations |
| Type Safety | Degree to which a language prevents invalid operations involving incompatible types |
| Strong Typing | Informal description of languages or systems that restrict invalid type operations |
| Weak Typing | Informal description of languages or systems that permit more implicit or permissive type operations |
| Static Typing | Type checking performed before execution, commonly during compilation |
| Dynamic Typing | Type checking performed during program execution |
| Nominal Typing | Type compatibility determined primarily by declared type identity or explicit relationships |
| Structural Typing | Type compatibility determined by the structure of values |
| Type Alias | Alternative name for an existing type |
| Generic Type | Type parameterized by other types |
| Union Type | Type allowing a value to belong to one of several specified types |
| Intersection Type | Type requiring a value to satisfy multiple type definitions |
| Bottom Type | Type representing no possible values or unreachable computations in a type system |
| Top Type | Type that can represent all values within a type system's domain |

# 🗁 Variables, Scope, and Lifetime

| Term | Definition |
|---|---|
| Scope | Region of source code where an identifier can be accessed |
| Global Scope | Scope accessible across a broad program or module context |
| Local Scope | Scope limited to a function, block, or other local region |
| Block Scope | Scope limited to a particular code block |
| Function Scope | Scope limited to a function |
| Module Scope | Scope limited to a module |
| Lexical Scope | Scope determined by the program's source-code structure |
| Dynamic Scope | Scope determined by the runtime call chain |
| Shadowing | Declaration of an identifier that hides another identifier with the same name in an enclosing scope |
| Variable Lifetime | Period during which a variable or its associated storage exists |
| Storage Duration | Period during which storage for an object is reserved |
| Static Storage Duration | Storage duration lasting for the program's execution |
| Automatic Storage Duration | Storage duration managed automatically according to scope and language rules |
| Dynamic Storage Duration | Storage duration controlled through dynamic allocation mechanisms |
| Thread-Local Storage | Storage associated with an individual thread |
| Stack Variable | Informal term for a variable commonly stored in a function's stack frame |
| Environment Variable | Named configuration value supplied through an execution environment; distinct from an ordinary programming-language variable |

# 🗁 Operators and Expressions

| Term | Definition |
|---|---|
| Arithmetic Operator | Operator performing mathematical operations |
| Assignment Operator | Operator assigning a value to a variable or location |
| Comparison Operator | Operator comparing values |
| Logical Operator | Operator performing logical operations |
| Bitwise Operator | Operator manipulating individual bits |
| Unary Operator | Operator requiring one operand |
| Binary Operator | Operator requiring two operands |
| Ternary Operator | Operator requiring three operands |
| Conditional Operator | Operator selecting a result based on a condition |
| Increment Operator | Operator increasing a value, where supported |
| Decrement Operator | Operator decreasing a value, where supported |
| Modulo Operator | Operator returning a remainder under language-specific arithmetic rules |
| Nullish Coalescing Operator | Operator selecting a fallback when a value is null or undefined, in languages that support it |
| Optional Chaining | Syntax for safely accessing nested properties or operations when an intermediate value may be absent |
| Short-Circuit Evaluation | Evaluation strategy that skips unnecessary operands in logical expressions |
| Bit Shift | Operation moving bits left or right |
| Operator Overloading | Defining or providing different operator behavior for different operand types |
| Expression Evaluation Order | Rules specifying the order in which parts of an expression are evaluated |
| L-value | Expression designating an object or location that can be used in certain assignment contexts |
| R-value | Expression representing a value, often without identifying a persistent assignable object |
| Boolean Expression | Expression producing a logical result |
| Constant Expression | Expression whose value can be determined according to compile-time constant-expression rules |

# 🗁 Control Flow

| Term | Definition |
|---|---|
| Control Structure | Construct that determines the execution path of a program |
| Conditional Statement | Statement that executes code based on a condition |
| If Statement | Conditional construct executing a block when a condition is true |
| If-Else Statement | Conditional construct selecting between alternative blocks |
| Switch Statement | Selection construct choosing among multiple cases |
| Match Expression | Pattern-based construct selecting behavior based on a value or structure |
| Loop | Construct that repeats instructions |
| For Loop | Loop commonly used for controlled iteration |
| While Loop | Loop that continues while a condition remains true |
| Do-While Loop | Loop that executes its body before evaluating its continuation condition |
| Foreach Loop | Iteration construct that processes elements of a collection |
| Infinite Loop | Loop that does not terminate under its current execution conditions |
| Nested Loop | Loop placed inside another loop |
| Break | Statement that exits the nearest applicable loop or switch construct |
| Continue | Statement that skips the remaining work in the current loop iteration |
| Return | Statement that exits a function and may provide a result |
| Goto | Statement that transfers control to a labeled location where supported |
| Fallthrough | Behavior in which execution continues into another switch case or branch under applicable language rules |
| Recursion | Technique in which a function directly or indirectly calls itself |
| Base Case | Condition that stops recursive expansion |
| Tail Recursion | Recursion in which the recursive call is the final operation of a function |
| Tail Call Optimization | Optimization that reuses execution resources for eligible tail calls |
| Iteration | Repeated execution of instructions |
| Branching | Selection of different execution paths |
| Early Return | Returning from a function before reaching its final statement |
| Guard Clause | Conditional check that exits early when a required condition is not satisfied |

# 🗁 Functions and Procedures

| Term | Definition |
|---|---|
| Function | Named or anonymous unit of code that performs an operation and may return a value |
| Procedure | Callable unit of code that performs an operation, commonly without returning a meaningful result |
| Method | Function associated with a class, object, or type |
| Function Declaration | Introduction of a function's name and interface |
| Function Definition | Implementation of a function |
| Function Call | Invocation of a function |
| Function Signature | Function identity information, commonly including its name and parameter types depending on the language |
| Parameter | Named input variable declared by a function |
| Argument | Actual value or expression supplied during a function call |
| Return Type | Type of value a function returns |
| Void Function | Function that does not return a value |
| Pure Function | Function whose result depends only on its inputs and that has no observable side effects |
| Impure Function | Function that reads or changes external state or otherwise produces observable side effects |
| Higher-Order Function | Function that accepts functions as arguments, returns functions, or both |
| First-Class Function | Function treated as a value that can be stored, passed, and returned |
| Anonymous Function | Function without a declared name |
| Lambda Function | Function expression commonly used for concise callable behavior |
| Arrow Function | Concise function syntax available in languages such as JavaScript and TypeScript |
| Callback Function | Function passed to another function for later execution |
| Closure | Function together with access to its captured lexical environment |
| Function Pointer | Pointer referring to a function in languages that support it |
| Function Overloading | Multiple functions sharing a name but differing in parameter signatures where supported |
| Function Overriding | Providing a new implementation of an inherited or otherwise overridable method |
| Default Parameter | Parameter with a predefined value used when an argument is omitted |
| Named Argument | Argument associated with a parameter by name |
| Variadic Function | Function accepting a variable number of arguments |
| Rest Parameter | Parameter that collects remaining arguments into a collection |
| Spread Syntax | Syntax that expands iterable or object values into another expression |
| Recursion Depth | Number of active recursive calls |
| Reentrant Function | Function that can safely be entered again before an earlier invocation completes |
| Memoization | Caching function results to avoid repeated computation |
| Currying | Transforming a function with multiple parameters into a sequence of functions accepting parameters individually |
| Partial Application | Creating a new function by fixing some arguments of an existing function |
| Function Composition | Combining functions so that the output of one becomes the input of another |
| Referential Transparency | Property in which an expression can be replaced by its value without changing program behavior |

# 🗁 Object-Oriented Programming (OOP)

| Term | Definition |
|---|---|
| Object-Oriented Programming | Programming paradigm organizing software around objects and their interactions |
| Class | Definition describing the structure and behavior of objects |
| Object | Runtime entity created from a class or another object system |
| Instance | Individual object created from a class |
| Attribute | Data associated with an object or class |
| Property | Named value exposed by an object or type |
| Field | Data member declared within a class or structure |
| Method | Function associated with a class or object |
| Constructor | Special initialization mechanism used when creating an object |
| Destructor | Special mechanism used to release or clean up resources in languages that support deterministic destruction |
| Inheritance | Mechanism through which a type derives behavior or structure from another type |
| Single Inheritance | Inheritance from one direct parent class |
| Multiple Inheritance | Inheritance from more than one parent class where supported |
| Multilevel Inheritance | Inheritance across multiple levels of a class hierarchy |
| Hierarchical Inheritance | Multiple child classes inheriting from the same parent |
| Polymorphism | Ability to use a common interface for different underlying implementations |
| Compile-Time Polymorphism | Polymorphic behavior resolved during compilation, such as function overloading or templates |
| Runtime Polymorphism | Polymorphic behavior selected during execution, commonly through dynamic dispatch |
| Encapsulation | Combining data and related behavior while controlling access |
| Abstraction | Exposing essential behavior while hiding implementation details |
| Interface | Contract describing operations that an implementation must provide |
| Abstract Class | Class that cannot be instantiated directly in languages with abstract classes |
| Concrete Class | Class that can be instantiated directly |
| Static Member | Member associated with a class or type rather than a particular instance |
| Instance Member | Member associated with an individual object |
| Access Modifier | Language construct controlling visibility or accessibility |
| Public | Access level allowing use from permitted external contexts |
| Private | Access level restricting use to a defined scope |
| Protected | Access level generally allowing access within a class hierarchy or specified scope |
| Method Overloading | Defining multiple methods with the same name but different signatures |
| Method Overriding | Replacing an inherited or overridable method implementation |
| Dynamic Dispatch | Runtime selection of the implementation to invoke |
| Virtual Method | Method designed to support dynamic dispatch in languages that use this concept |
| Final Class | Class that cannot be subclassed in languages supporting final classes |
| Final Method | Method that cannot be overridden in languages supporting final methods |
| Sealed Class | Class restricting which types may extend or implement it |
| Composition | Building a complex object from other objects |
| Aggregation | Relationship representing a whole-part association with relatively independent lifetimes |
| Association | General relationship between objects |
| Dependency | Relationship in which one component uses another |
| Delegation | Forwarding a responsibility or operation to another object |
| Mix-in | Reusable behavior incorporated into a class through a language-specific mechanism |
| Trait | Reusable set of method definitions or behavioral requirements, depending on the language |
| Prototype-Based Programming | Object-oriented approach in which objects inherit behavior through prototype relationships |
| Prototype | Object used as a template for other objects in prototype-based systems |
| `this` | Language-specific reference to a current object or execution context |
| `self` | Common name for an explicit reference to the current object or instance |
| `super` | Language construct for accessing parent-class behavior or constructors |

# 🗁 Functional Programming

| Term | Definition |
|---|---|
| Functional Programming | Programming paradigm emphasizing functions, expressions, and controlled state changes |
| Pure Function | Function that produces the same output for the same inputs without observable side effects |
| Immutability | Property of data that cannot be modified after creation |
| Mutable State | State that can be changed after initialization |
| Immutable Data | Data that cannot be changed after creation under the applicable programming model |
| First-Class Function | Function treated as a value |
| Higher-Order Function | Function that accepts or returns other functions |
| Lambda | Anonymous function expression |
| Closure | Function that retains access to variables from its lexical environment |
| Function Composition | Combining functions into a larger operation |
| Currying | Converting a multi-argument function into nested single-argument functions |
| Partial Application | Fixing some arguments of a function to produce a new function |
| Map | Transformation that applies a function to each element of a collection |
| Filter | Operation that selects elements satisfying a condition |
| Reduce | Operation that combines collection elements into a single accumulated result |
| Fold | Generalized aggregation operation over a data structure |
| Predicate | Function that returns a Boolean result |
| Functor | Abstraction supporting mapping a function over a contained value or structure |
| Applicative | Abstraction supporting application of wrapped functions to wrapped values |
| Monad | Abstraction providing a structured way to compose computations through a sequencing operation |
| Referential Transparency | Property allowing expressions to be replaced by equivalent values without changing behavior |
| Lazy Evaluation | Evaluation strategy that delays computation until the result is required |
| Eager Evaluation | Evaluation strategy that computes expressions when they are encountered |
| Pattern Matching | Mechanism for selecting behavior based on the structure or value of data |
| Algebraic Data Type | Type formed by combining other types through alternatives or products |
| Sum Type | Type representing one of several alternatives |
| Product Type | Type containing multiple values together |
| Recursion | Repeated function invocation to solve smaller instances of a problem |
| Tail Call | Function call performed as the final operation of another function |
| Persistent Data Structure | Data structure that preserves previous versions when modified |

# 🗁 Memory Management

| Term | Definition |
|---|---|
| Memory Management | Allocation, use, tracking, and release of computer memory |
| Memory Allocation | Reserving memory for data |
| Static Allocation | Memory allocation determined before or independently of runtime allocation operations |
| Stack Allocation | Allocation using a function-call stack or stack-like storage mechanism |
| Heap Allocation | Allocation from a dynamic memory region |
| Dynamic Memory Allocation | Requesting memory during program execution |
| Deallocation | Releasing memory that is no longer needed |
| Garbage Collection (GC) | Automatic reclamation of memory that is no longer reachable or required |
| Garbage Collector | Runtime mechanism responsible for garbage collection |
| Manual Memory Management | Explicit control over allocation and deallocation |
| Automatic Memory Management | Runtime-managed memory reclamation |
| Memory Leak | Memory that remains allocated or retained unnecessarily |
| Dangling Pointer | Pointer referring to memory whose lifetime has ended |
| Wild Pointer | Pointer with an indeterminate or invalid value |
| Null Pointer | Pointer representing no valid object or function target |
| Pointer | Variable or value containing a memory address or reference to an object |
| Reference | Language construct providing access to another object or value |
| Smart Pointer | Object that manages pointer ownership and resource lifetime |
| Ownership | Rule defining responsibility for managing a resource |
| Borrowing | Temporary access to a value without transferring ownership in languages that support the concept |
| Lifetime | Period during which an object or reference remains valid |
| Memory Leak Detection | Process of identifying memory that is not released when no longer required |
| Use-After-Free | Accessing memory after it has been released |
| Double Free | Releasing the same dynamically allocated memory more than once |
| Buffer Overflow | Writing beyond a buffer's allocated boundary |
| Buffer Underflow | Accessing or modifying memory before the valid beginning of a buffer |
| Stack Overflow | Exhausting available stack memory |
| Heap Fragmentation | Condition in which free memory becomes divided into smaller separated regions |
| Memory Alignment | Arrangement of data at memory addresses satisfying alignment requirements |
| Shallow Copy | Copying references or pointer values without duplicating referenced objects |
| Deep Copy | Copying an object and its nested owned data into independent storage |
| Copy Semantics | Rules describing how objects are copied |
| Move Semantics | Transfer of resources from one object to another, where supported |
| Resource Acquisition Is Initialization (RAII) | C++ technique linking resource lifetime to object lifetime |
| Reference Counting | Tracking the number of references to an object |
| Weak Reference | Reference that does not necessarily keep an object alive under a garbage-collected or reference-counted model |

# 🗁 Pointers and References

| Term | Definition |
|---|---|
| Pointer | Value that stores an address or reference to another entity |
| Pointer Variable | Variable containing a pointer value |
| Pointer Arithmetic | Arithmetic operations on pointers according to language rules |
| Dereferencing | Accessing the object or value referenced by a pointer |
| Address-of Operator | Operator obtaining an object's address where supported |
| Null Pointer | Pointer that does not refer to a valid object or function |
| Void Pointer | Generic object pointer type in C and C++ |
| Function Pointer | Pointer that refers to a function |
| Pointer to Pointer | Pointer whose target is another pointer |
| Constant Pointer | Pointer whose stored address cannot be changed after initialization, depending on language syntax |
| Pointer to Constant | Pointer through which the referenced value cannot be modified |
| Reference Variable | Alias or reference to an existing object in languages with reference variables |
| L-value Reference | C++ reference type that normally binds to l-values |
| R-value Reference | C++ reference type designed to bind to r-values |
| Smart Pointer | Pointer-like object that manages ownership and resource lifetime |
| Unique Pointer | C++ smart pointer providing exclusive ownership |
| Shared Pointer | C++ smart pointer supporting shared ownership |
| Weak Pointer | C++ smart pointer observing an object managed by shared ownership without extending its lifetime |
| Pointer Aliasing | Situation in which multiple pointers or references can access the same memory location |
| Strict Aliasing | Compiler optimization rule in C and C++ concerning access through compatible object types |

# 🗁 Arrays, Strings, and Collections

| Term | Definition |
|---|---|
| Array | Collection of elements accessed using indexes |
| One-Dimensional Array | Linear sequence of elements |
| Multidimensional Array | Array organized across multiple dimensions |
| Matrix | Two-dimensional arrangement of values |
| Jagged Array | Array whose nested arrays may have different lengths |
| Dynamic Array | Resizable array structure |
| Static Array | Array with a size fixed according to its declaration or type |
| Array Index | Position used to access an element |
| Zero-Based Indexing | Indexing system in which the first element has index zero |
| One-Based Indexing | Indexing system in which the first element has index one |
| Out-of-Bounds Access | Accessing an index outside the valid range |
| Array Traversal | Visiting array elements systematically |
| String | Sequence of textual characters or code units |
| String Literal | String value written directly in source code |
| String Concatenation | Joining multiple strings |
| String Interpolation | Inserting expressions or variable values into a string |
| String Formatting | Producing a string according to a defined format |
| Substring | Contiguous portion of a string |
| String Parsing | Analyzing a string to extract structured information |
| String Encoding | Representation of text using a character encoding |
| Unicode | Standard for representing characters across writing systems |
| ASCII | Character encoding standard based on a seven-bit character set |
| UTF-8 | Variable-width Unicode encoding using one to four bytes per code point |
| UTF-16 | Unicode encoding using one or two 16-bit code units per code point |
| Code Point | Numeric value assigned to a Unicode character |
| Grapheme Cluster | Sequence of code points representing a user-perceived character |
| Collection | General-purpose container for multiple values |
| Iterable | Object or value that can provide elements through iteration |
| Iterator | Object or mechanism that produces elements sequentially |
| Generator | Function or construct that can produce a sequence of values over time |
| Sequence | Ordered collection of elements |
| List | Ordered collection, often supporting insertion and removal |
| Set | Collection of unique elements |
| Map | Collection of key-value associations |
| Dictionary | Key-value data structure |
| Multiset | Collection allowing multiple occurrences of the same element |
| Queue | First In, First Out (FIFO) collection |
| Stack | Last In, First Out (LIFO) collection |
| Deque | Double-ended queue supporting operations at both ends |

# 🗁 Data Structures

| Term | Definition |
|---|---|
| Data Structure | Method of organizing and storing data for efficient operations |
| Linear Data Structure | Data structure in which elements are organized sequentially |
| Non-Linear Data Structure | Data structure in which elements form hierarchical or network relationships |
| Linked List | Sequence of nodes connected through references |
| Singly Linked List | Linked list in which each node points to the next node |
| Doubly Linked List | Linked list in which each node references both previous and next nodes |
| Circular Linked List | Linked list whose final node connects back to an earlier node, commonly the first |
| Stack | Collection following Last In, First Out ordering |
| Queue | Collection following First In, First Out ordering |
| Circular Queue | Queue implemented using a circular arrangement of storage |
| Priority Queue | Collection that retrieves elements according to priority |
| Deque | Double-ended queue |
| Hash Table | Data structure using hashing to associate keys with values |
| Hash Map | Map implemented using a hash-based lookup mechanism |
| Hash Set | Set implemented using a hash-based membership mechanism |
| Hash Function | Function mapping input values to hash values |
| Hash Collision | Situation in which different inputs produce the same hash value |
| Collision Resolution | Technique for handling hash collisions |
| Tree | Hierarchical structure consisting of nodes and edges |
| Binary Tree | Tree in which each node has at most two children |
| Binary Search Tree (BST) | Binary tree with an ordering rule for node values |
| Balanced Tree | Tree maintained to avoid excessive height |
| AVL Tree | Self-balancing binary search tree using height-balance rules |
| Red-Black Tree | Self-balancing binary search tree using node colors and balancing properties |
| B-Tree | Balanced search tree designed for efficient storage and retrieval, often in external memory |
| B+ Tree | Tree structure commonly used in database and filesystem indexing |
| Heap | Tree-based structure satisfying a heap-order property |
| Min Heap | Heap in which the minimum element is at the root |
| Max Heap | Heap in which the maximum element is at the root |
| Trie | Tree structure used for prefix-based lookup |
| Graph | Structure consisting of vertices and edges |
| Directed Graph | Graph whose edges have direction |
| Undirected Graph | Graph whose edges have no direction |
| Weighted Graph | Graph whose edges have associated weights |
| Adjacency List | Graph representation storing neighboring vertices |
| Adjacency Matrix | Graph representation using a matrix to represent connections |
| Disjoint Set Union (DSU) | Data structure managing a collection of non-overlapping sets |
| Union-Find | Alternative name for the disjoint-set data structure |
| Segment Tree | Tree structure supporting efficient range queries and updates |
| Fenwick Tree | Binary Indexed Tree supporting efficient prefix-sum operations |

# 🗁 Algorithms and Complexity

| Term | Definition |
|---|---|
| Algorithm | Finite sequence of well-defined steps for solving a problem |
| Algorithm Design | Process of developing a method to solve a computational problem |
| Algorithm Analysis | Evaluation of algorithm efficiency and correctness |
| Time Complexity | Measure of how execution time or operation count grows with input size |
| Space Complexity | Measure of memory usage relative to input size |
| Big O Notation | Asymptotic upper-bound notation commonly used to describe algorithm growth |
| Big Omega Notation | Asymptotic lower-bound notation |
| Big Theta Notation | Asymptotically tight-bound notation |
| Best Case | Minimum resource requirement for a defined input-size category |
| Average Case | Expected resource requirement under an assumed input distribution |
| Worst Case | Maximum resource requirement for a defined input-size category |
| Amortized Analysis | Analysis of average operation cost over a sequence of operations |
| Brute Force | Direct method that explores possible solutions without specialized optimization |
| Divide and Conquer | Technique that divides a problem into smaller subproblems, solves them, and combines their results |
| Greedy Algorithm | Algorithm that repeatedly makes locally optimal choices |
| Dynamic Programming | Technique that stores and reuses solutions to overlapping subproblems |
| Memoization | Caching results of previously evaluated computations |
| Tabulation | Solving dynamic programming subproblems iteratively, commonly using a table |
| Backtracking | Search technique that explores candidates and abandons invalid or unpromising paths |
| Branch and Bound | Optimization technique that uses bounds to prune candidate solution spaces |
| Recursion | Solving a problem through smaller instances of itself |
| Iteration | Repeated execution of operations |
| Searching | Finding an element or solution within a search space |
| Linear Search | Searching by examining elements sequentially |
| Binary Search | Searching a sorted search space by repeatedly halving the remaining interval |
| Sorting | Arranging elements according to an ordering rule |
| Bubble Sort | Sorting algorithm that repeatedly swaps adjacent out-of-order elements |
| Selection Sort | Sorting algorithm that repeatedly selects the next minimum or maximum element |
| Insertion Sort | Sorting algorithm that inserts each element into its correct position within a sorted portion |
| Merge Sort | Divide-and-conquer sorting algorithm that merges sorted subarrays |
| Quick Sort | Sorting algorithm that partitions elements around a pivot |
| Heap Sort | Sorting algorithm using a heap data structure |
| Counting Sort | Sorting algorithm using counts of discrete key values |
| Radix Sort | Sorting algorithm processing keys by individual digits or groups of digits |
| Stable Sort | Sorting algorithm that preserves the relative order of equal-key elements |
| In-Place Algorithm | Algorithm that uses limited additional storage relative to input size |
| Two Pointers | Technique using two positions to process a sequence |
| Sliding Window | Technique maintaining a moving range over a sequence |
| Prefix Sum | Precomputed cumulative sum used for efficient range-sum queries |
| Difference Array | Technique representing range updates through differences between adjacent values |
| Hashing | Transformation of data into hash values for efficient lookup or comparison |
| Graph Traversal | Systematic exploration of graph vertices and edges |
| Breadth-First Search (BFS) | Graph traversal exploring vertices level by level |
| Depth-First Search (DFS) | Graph traversal exploring a path deeply before backtracking |
| Topological Sorting | Ordering of vertices in a directed acyclic graph according to dependency constraints |
| Shortest Path | Path minimizing total distance or cost under a defined graph model |
| Dijkstra's Algorithm | Algorithm for shortest paths from a source in graphs with non-negative edge weights |
| Bellman-Ford Algorithm | Shortest-path algorithm that supports negative edge weights and detects reachable negative cycles |
| Floyd-Warshall Algorithm | Dynamic programming algorithm for all-pairs shortest paths |
| Minimum Spanning Tree (MST) | Minimum-weight spanning tree of a connected weighted undirected graph |
| Kruskal's Algorithm | Minimum spanning tree algorithm based on selecting edges in increasing weight order |
| Prim's Algorithm | Minimum spanning tree algorithm that grows a tree from an initial vertex |
| Kahn's Algorithm | Topological sorting algorithm based on incoming-edge counts |
| Sliding Window Maximum | Problem of finding maximum values within fixed-size or variable-size windows |
| Kadane's Algorithm | Linear-time algorithm for finding a maximum-sum contiguous subarray |
| Knapsack Problem | Optimization problem involving item selection under a capacity constraint |
| Longest Common Subsequence (LCS) | Longest sequence appearing in two sequences in the same relative order |
| Longest Increasing Subsequence (LIS) | Longest subsequence whose elements are strictly increasing, or non-decreasing in a specified variant |
| Traveling Salesperson Problem (TSP) | Optimization problem of finding a minimum-cost tour visiting each specified city once and returning to the start |
| NP-Complete | Class of decision problems that are both in NP and NP-hard |
| NP-Hard | Class of problems at least as hard as every problem in NP under the relevant reduction |
| P | Class of decision problems solvable in polynomial time by a deterministic algorithm |
| NP | Class of decision problems whose proposed solutions can be verified in polynomial time by a deterministic algorithm |

# 🗁 Compilation and Execution

| Term | Definition |
|---|---|
| Compiler | Program that translates source code into another representation, commonly machine code |
| Interpreter | Program or runtime that executes source code or an intermediate representation |
| Assembler | Tool that translates assembly language into machine code or object code |
| Linker | Tool that combines object files and libraries into an executable or library |
| Loader | Operating-system or runtime mechanism that loads a program for execution |
| Compiler Front End | Compiler stage responsible for parsing, semantic analysis, and related source-language processing |
| Compiler Back End | Compiler stage responsible for target-specific code generation and optimization |
| Lexical Analysis | Process of converting source characters into tokens |
| Parser | Component that analyzes token sequences according to a grammar |
| Parsing | Process of analyzing source syntax |
| Abstract Syntax Tree (AST) | Tree representation of the syntactic structure of source code |
| Concrete Syntax Tree (CST) | Tree representation that retains more of the source's grammatical details |
| Semantic Analysis | Analysis of meaning, types, declarations, and language rules |
| Intermediate Representation (IR) | Internal representation used between source processing and code generation |
| Optimization | Transformation intended to improve performance or resource usage while preserving required behavior |
| Code Generation | Production of executable or intermediate code |
| Machine Code | Instructions directly executable by a processor |
| Assembly Language | Human-readable representation of machine instructions |
| Object File | Compiled file containing machine code and related metadata, often requiring linking |
| Executable | Program file or artifact that can be executed in a supported environment |
| Static Linking | Linking required library code into an executable during the build process |
| Dynamic Linking | Resolving library dependencies at runtime or through a dynamic loader |
| Static Library | Library linked into an executable during the linking process |
| Shared Library | Library designed to be used by multiple programs through dynamic linking |
| Just-In-Time Compilation (JIT) | Compilation performed during program execution |
| Ahead-of-Time Compilation (AOT) | Compilation performed before program execution |
| Bytecode | Intermediate instruction representation executed by a virtual machine or runtime |
| Virtual Machine (VM) | Software environment that executes an instruction set or provides virtualized computing |
| Runtime | Environment responsible for executing a program |
| Runtime Environment | Collection of services, libraries, and facilities required during program execution |
| Build System | Tooling that automates compilation, testing, packaging, and related tasks |
| Build Artifact | Output produced by a build process |
| Cross-Compilation | Building software for a target platform different from the build platform |
| Compilation Error | Error detected during compilation |
| Runtime Error | Error occurring during program execution |
| Linker Error | Error occurring during linking, such as an unresolved symbol |

# 🗁 Programming Paradigms

| Term | Definition |
|---|---|
| Programming Paradigm | General approach or style of organizing and expressing programs |
| Imperative Programming | Programming style based on explicit commands that modify program state |
| Declarative Programming | Programming style describing desired results rather than every execution step |
| Procedural Programming | Programming style organizing code into procedures or functions |
| Object-Oriented Programming | Programming style organized around objects and their interactions |
| Functional Programming | Programming style emphasizing functions, expressions, and controlled state changes |
| Logic Programming | Programming style based on facts, rules, and logical inference |
| Event-Driven Programming | Programming style in which program behavior responds to events |
| Reactive Programming | Programming approach centered on propagating changes and responding to data streams or signals |
| Concurrent Programming | Programming in which multiple tasks can make progress during overlapping periods |
| Parallel Programming | Programming in which multiple operations execute simultaneously |
| Asynchronous Programming | Programming model that allows operations to complete without blocking the calling execution flow |
| Structured Programming | Programming approach using well-defined control structures and modular organization |
| Generic Programming | Programming approach using reusable algorithms and components parameterized by types or values |
| Metaprogramming | Writing programs that generate, transform, or inspect other programs or program structures |
| Aspect-Oriented Programming (AOP) | Programming approach separating cross-cutting concerns into aspects |
| Component-Based Programming | Programming approach organizing systems around reusable components |
| Data-Oriented Design | Design approach organizing data to improve processing efficiency and memory behavior |

# 🗁 Object and Memory Concepts

| Term | Definition |
|---|---|
| Heap | Memory region commonly used for dynamic allocation |
| Stack | Memory region commonly used for function calls and automatic storage |
| Stack Frame | Data structure representing an active function call |
| Call Stack | Stack maintaining active function-call information |
| Heap Memory | Dynamically managed memory region |
| Memory Address | Location identifier used to access memory |
| Memory Alignment | Requirement or arrangement of data at particular address boundaries |
| Memory Layout | Organization of program data within memory |
| Endianness | Byte order used to represent multi-byte values |
| Little Endian | Byte ordering in which the least significant byte is stored at the lowest address |
| Big Endian | Byte ordering in which the most significant byte is stored at the lowest address |
| Cache | Storage that keeps frequently or recently accessed data for faster retrieval |
| CPU Cache | Small, fast memory used by processors to reduce access latency |
| Cache Locality | Tendency of programs to access nearby or recently used memory |
| Spatial Locality | Tendency to access memory locations near recently accessed locations |
| Temporal Locality | Tendency to access recently used memory locations again |
| Cache Miss | Event in which requested data is not found in a cache |
| Cache Hit | Event in which requested data is found in a cache |
| Copy-on-Write (CoW) | Technique that delays copying data until modification is required |
| Object Identity | Property distinguishing one object instance from another |
| Object Equality | Comparison determining whether objects are considered equivalent |
| Shallow Equality | Comparison that checks immediate values or references without recursively comparing nested structures |
| Deep Equality | Comparison that recursively examines nested values |
| Serialization | Converting data into a format suitable for storage or transmission |
| Deserialization | Reconstructing data from a serialized representation |
| Marshalling | Converting values into a representation suitable for transfer or storage |
| Unmarshalling | Reconstructing values from a marshalled representation |

# 🗁 Error Handling and Exceptions

| Term | Definition |
|---|---|
| Error | Condition indicating that an operation or program did not behave as intended |
| Exception | Mechanism or event representing an exceptional execution condition |
| Exception Handling | Process of detecting and responding to exceptions |
| Try-Catch | Construct for executing code and handling exceptions |
| Try-Except | Exception-handling construct used in languages such as Python |
| Finally Block | Block intended to execute after try/catch processing, subject to language-specific control-flow rules |
| Throw | Operation that raises or signals an exception |
| Raise | Operation that signals an exception in languages using this terminology |
| Error Code | Value indicating the outcome or failure category of an operation |
| Error Propagation | Passing an error from one execution layer to another |
| Checked Exception | Exception that must be handled or declared under Java's checked-exception rules |
| Unchecked Exception | Exception not subject to Java's checked-exception declaration requirement |
| Panic | Serious runtime failure mechanism in languages such as Go and Rust |
| Result Type | Type representing either a successful value or an error |
| Option Type | Type representing either a present value or the absence of a value |
| Null Reference Exception | Exception caused by invalid access through a null reference in languages with such behavior |
| Assertion Failure | Failure caused by an assertion condition evaluating to false |
| Fail-Fast | Approach that detects invalid conditions early |
| Error Recovery | Process of restoring a program or system to a usable state after an error |

# 🗁 Concurrency and Parallelism

| Term | Definition |
|---|---|
| Concurrency | Ability to manage multiple tasks with overlapping execution progress |
| Parallelism | Execution of multiple operations simultaneously |
| Process | Independent program execution instance with its own process resources |
| Thread | Execution unit within a process |
| Main Thread | Primary thread responsible for starting or coordinating program execution |
| Multithreading | Use of multiple threads within a process |
| Multiprocessing | Use of multiple processes to perform work |
| Context Switching | Switching processor execution between tasks |
| Scheduler | Mechanism that selects which task or thread runs |
| Thread Pool | Reusable collection of worker threads |
| Task | Unit of work scheduled or executed by a program |
| Future | Representation of a result that may become available later |
| Promise | Object representing the eventual result or failure of an asynchronous operation |
| Async/Await | Syntax for expressing asynchronous operations in a sequential-looking style |
| Event Loop | Mechanism that coordinates execution of queued callbacks and asynchronous tasks |
| Callback Queue | Queue containing callbacks waiting for execution |
| Event Queue | Queue containing events or tasks awaiting processing |
| Microtask Queue | Queue for high-priority microtasks in runtimes such as JavaScript |
| Race Condition | Behavior depending on unpredictable timing or ordering of concurrent operations |
| Data Race | Concurrent access to shared memory involving at least one write without proper synchronization, under language-specific definitions |
| Deadlock | Situation in which tasks wait indefinitely for resources held by one another |
| Livelock | Situation in which tasks continue changing state but fail to make useful progress |
| Starvation | Situation in which a task cannot obtain required resources or execution time |
| Mutex | Mutual-exclusion synchronization mechanism |
| Semaphore | Synchronization primitive controlling access to a limited number of resources |
| Lock | Synchronization mechanism protecting shared resources |
| Read-Write Lock | Lock allowing multiple readers or exclusive writing |
| Condition Variable | Synchronization primitive allowing threads to wait for specified conditions |
| Atomic Operation | Operation that appears indivisible to concurrent observers |
| Atomicity | Property that an operation is completed as a single indivisible unit |
| Critical Section | Code region accessing shared resources that requires synchronization |
| Synchronization | Coordination of concurrent operations |
| Thread Safety | Property allowing code to be used safely by multiple threads under defined conditions |
| Reentrancy | Ability of a function or component to be entered again before a previous invocation completes |
| Message Passing | Communication technique in which concurrent components exchange messages |
| Shared Memory | Memory region accessible to multiple execution contexts |
| Actor Model | Concurrency model in which independent actors communicate through messages |
| Parallel Task | Task designed to execute simultaneously with other tasks |
| Work Stealing | Scheduling technique in which idle workers take tasks from busier workers |

# 🗁 Input and Output

| Term | Definition |
|---|---|
| Input | Data provided to a program |
| Output | Data produced by a program |
| Standard Input (stdin) | Default input stream |
| Standard Output (stdout) | Default output stream |
| Standard Error (stderr) | Default stream for error and diagnostic output |
| Stream | Sequence of data processed over time |
| File I/O | Reading from and writing to files |
| Console I/O | Input and output through a terminal or console |
| Buffer | Temporary memory used to hold data during processing |
| Buffered I/O | Input/output operations using intermediate buffers |
| Unbuffered I/O | Input/output operations without the same intermediate buffering behavior |
| Serialization | Conversion of structured data into a storage or transmission format |
| Deserialization | Reconstruction of structured data from a serialized format |
| Parsing | Processing input according to a defined grammar or format |
| Tokenization | Dividing input into tokens |
| Validation | Checking whether input satisfies specified rules |
| Sanitization | Transforming input to remove or neutralize unwanted content |
| File Descriptor | Integer handle identifying an open file or I/O resource in systems using this abstraction |
| File Handle | Reference or identifier used to access an open file |
| End of File (EOF) | Condition indicating that no more input data is available |
| Standard Library | Built-in or officially provided collection of reusable programming facilities |

# 🗁 Software Testing and Debugging

| Term | Definition |
|---|---|
| Debugging | Process of locating and correcting defects |
| Debugger | Tool used to inspect program execution |
| Breakpoint | Marker that pauses execution at a specified location |
| Watchpoint | Debugging feature that pauses execution when a watched value changes or is accessed, depending on the debugger |
| Step Into | Debugging operation that enters a called function |
| Step Over | Debugging operation that executes a function call without entering it |
| Step Out | Debugging operation that continues until the current function returns |
| Stack Trace | Record of active or recent function calls |
| Log | Recorded diagnostic or operational message |
| Logging | Process of recording events and execution information |
| Assertion | Condition used to verify an expected state |
| Unit Test | Test of an individual function or component |
| Integration Test | Test of interactions between components |
| Regression Test | Test verifying that existing behavior remains correct after changes |
| Mock Object | Test double that simulates a dependency and can verify interactions |
| Stub | Test double providing predefined responses |
| Fake Object | Simplified working implementation used in tests |
| Fixture | Prepared data or environment for test execution |
| Test Coverage | Measurement of how much of a defined testing target is exercised |
| Code Coverage | Measurement of source-code elements executed by tests |
| Branch Coverage | Measurement of conditional branches exercised by tests |
| Statement Coverage | Measurement of executable statements exercised by tests |
| Mutation Testing | Technique for evaluating test effectiveness using deliberately modified code |
| Fuzz Testing | Testing with generated or mutated inputs to discover unexpected behavior |
| Property-Based Testing | Testing approach that verifies general properties across many generated inputs |
| Snapshot Testing | Testing that compares output against a previously recorded snapshot |
| Test-Driven Development (TDD) | Development practice based on writing tests before implementation |
| Behavior-Driven Development (BDD) | Practice expressing expected software behavior in a shared language |
| Test Automation | Execution and management of tests using automated tools |

# 🗁 Security-Related Programming Terms

| Term | Definition |
|---|---|
| Secure Coding | Writing software to reduce security weaknesses |
| Input Validation | Checking whether input satisfies expected constraints |
| Output Encoding | Transforming output so that data is interpreted safely in its destination context |
| Authentication | Verification of an identity |
| Authorization | Determination of permitted actions or resource access |
| Encryption | Transformation of data into a form intended to prevent unauthorized reading |
| Decryption | Reversing encryption using the appropriate cryptographic key |
| Hashing | Producing a fixed-size digest from input data |
| Cryptographic Hash | Hash function designed for security properties such as collision resistance |
| Digital Signature | Cryptographic mechanism providing authenticity and integrity verification |
| Secret | Sensitive information such as a password, token, or cryptographic key |
| Hardcoded Secret | Sensitive credential directly embedded in source code |
| Injection | Security weakness caused by treating untrusted input as executable instructions |
| SQL Injection | Injection attack targeting SQL queries |
| Cross-Site Scripting (XSS) | Vulnerability allowing malicious scripts to execute in a user's browser |
| Buffer Overflow | Memory-safety vulnerability caused by accessing beyond a buffer boundary |
| Integer Overflow | Arithmetic result exceeding the representable range of an integer type |
| Integer Underflow | Arithmetic result falling below the representable range of an integer type |
| Path Traversal | Vulnerability allowing access to files outside an intended directory |
| Race Condition Vulnerability | Security issue caused by timing-dependent operations |
| Time-of-Check to Time-of-Use (TOCTOU) | Vulnerability arising when a condition changes between validation and use |
| Least Privilege | Principle of granting only the permissions necessary for a task |
| Defense in Depth | Use of multiple independent security controls |
| Memory Safety | Property preventing invalid memory access and related memory errors |
| Type Safety | Protection against invalid operations on incompatible data types |
| Static Application Security Testing (SAST) | Security analysis of source code without executing the application |
| Dynamic Application Security Testing (DAST) | Security testing of an application while it is running |

# 🗁 Language and Runtime Concepts

| Term | Definition |
|---|---|
| Runtime | Environment in which a program executes |
| Runtime Library | Collection of support functions and facilities used during execution |
| Standard Library | Official collection of common language or platform functionality |
| Framework | Reusable structure providing conventions and components for building software |
| Library | Reusable code that applications can call |
| Package | Distribution unit containing code, metadata, and potentially dependencies |
| Module | Separately organized unit of source code |
| Namespace | Mechanism for organizing identifiers and preventing naming conflicts |
| Import | Mechanism for making functionality from another module available |
| Export | Mechanism for making functionality available to other modules |
| Dependency | External component required by a program |
| Dependency Injection | Technique for supplying dependencies to a component |
| Package Manager | Tool for installing and managing packages |
| Virtual Environment | Isolated environment for managing runtime dependencies and configuration |
| Runtime Compilation | Compilation performed during program execution |
| Bytecode | Intermediate instruction format executed by a virtual machine |
| Garbage Collection | Automatic reclamation of unused memory |
| Reflection | Ability to inspect or interact with program structure at runtime |
| Introspection | Examination of an object's or program's properties and structure |
| Metaprogramming | Programming that generates or manipulates program structures |
| Macro | Language feature for defining reusable syntax or code transformations |
| Preprocessor | Tool that transforms source code before compilation |
| Conditional Compilation | Including or excluding code based on compile-time conditions |
| Feature Flag | Configuration mechanism controlling whether a feature is enabled |
| Runtime Configuration | Settings applied while a program executes |
| Environment Configuration | Settings supplied by the execution environment |
| ABI | Application Binary Interface defining low-level binary compatibility and calling conventions |
| API | Application Programming Interface defining how software components interact |

# 🗁 Common Programming Abbreviations

| Abbreviation | Full Form |
|---|---|
| OOP | Object-Oriented Programming |
| FP | Functional Programming |
| POP | Procedural-Oriented Programming |
| DSA | Data Structures and Algorithms |
| AST | Abstract Syntax Tree |
| API | Application Programming Interface |
| ABI | Application Binary Interface |
| CLI | Command-Line Interface |
| GUI | Graphical User Interface |
| IDE | Integrated Development Environment |
| REPL | Read-Eval-Print Loop |
| JIT | Just-In-Time Compilation |
| AOT | Ahead-of-Time Compilation |
| GC | Garbage Collection |
| CPU | Central Processing Unit |
| RAM | Random Access Memory |
| ROM | Read-Only Memory |
| I/O | Input/Output |
| O(1) | Constant Time Complexity |
| O(n) | Linear Time Complexity |
| O(log n) | Logarithmic Time Complexity |
| O(n²) | Quadratic Time Complexity |
| BFS | Breadth-First Search |
| DFS | Depth-First Search |
| BST | Binary Search Tree |
| AVL | Adelson-Velsky and Landis Tree |
| DSU | Disjoint Set Union |
| DP | Dynamic Programming |
| LCS | Longest Common Subsequence |
| LIS | Longest Increasing Subsequence |
| TDD | Test-Driven Development |
| BDD | Behavior-Driven Development |
| DDD | Domain-Driven Design |
| SOLID | Five object-oriented design principles |
| DRY | Don't Repeat Yourself |
| KISS | Keep It Simple, Stupid |
| YAGNI | You Aren't Gonna Need It |
| RAII | Resource Acquisition Is Initialization |
| MVC | Model-View-Controller |
| MVVM | Model-View-ViewModel |
| CRUD | Create, Read, Update, Delete |
| ORM | Object-Relational Mapping |
| JSON | JavaScript Object Notation |
| XML | Extensible Markup Language |
| YAML | YAML Ain't Markup Language |
| UTF | Unicode Transformation Format |
| ASCII | American Standard Code for Information Interchange |
| UTF-8 | Unicode Transformation Format 8-bit |
| UTF-16 | Unicode Transformation Format 16-bit |
| NP | Nondeterministic Polynomial Time |
| NP-Hard | At least as hard as every problem in NP under the relevant reductions |
| NP-Complete | Problems that are both in NP and NP-hard |

# 🗁 Programming Best Practices

* Use meaningful variable, function, and class names.
* Follow the language's established coding conventions.
* Prefer simple and readable implementations.
* Select appropriate data types and data structures.
* Avoid unnecessary global variables.
* Keep functions focused on well-defined responsibilities.
* Validate untrusted input.
* Handle errors explicitly and consistently.
* Avoid unnecessary mutable state.
* Manage memory and resources correctly.
* Write automated tests for important behavior.
* Use version control for source code.
* Document complex logic and public interfaces.
* Avoid duplicating code unnecessarily.
* Analyze algorithmic complexity.
* Use established libraries instead of implementing complex functionality without a clear reason.
* Keep dependencies maintained and review their security.
* Avoid hardcoding sensitive credentials.
* Profile performance before optimizing.
* Follow language-specific safety and concurrency rules.

# 🗁 References

* [ISO C++](https://isocpp.org/)
* [C Programming Language — WG14](https://www.open-std.org/jtc1/sc22/wg14/)
* [Python Documentation](https://docs.python.org/3/)
* [Java Documentation](https://docs.oracle.com/en/java/)
* [JavaScript — MDN Web Docs](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
* [TypeScript Documentation](https://www.typescriptlang.org/docs/)
* [Rust Documentation](https://www.rust-lang.org/learn)
* [Go Documentation](https://go.dev/doc/)
* [PHP Documentation](https://www.php.net/docs.php)
* [ECMAScript Specification](https://tc39.es/ecma262/)
* [C++ Reference](https://en.cppreference.com/)
* [Python Enhancement Proposals](https://peps.python.org/)
* [OWASP](https://owasp.org/)
* [SWEBOK](https://www.computer.org/education/bodies-of-knowledge/software-engineering)
