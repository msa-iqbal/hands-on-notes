# Depth-First Search (DFS)

Depth-First Search (DFS) is a graph traversal algorithm that explores a path as deeply as possible before backtracking to explore other available paths.

DFS is one of the fundamental graph traversal techniques. It is commonly used for:

* Graph traversal.
* Cycle detection.
* Connected component discovery.
* Topological sorting.
* Path finding.
* Strongly connected component algorithms.
* Maze solving.
* Backtracking problems.
* Dependency analysis.

DFS uses a **Stack** to manage traversal order. The stack can be implemented explicitly or through the programming language's function call stack using recursion.

# 🗁 DFS Fundamentals

DFS begins at a selected vertex and repeatedly visits an unvisited neighbor until it cannot continue. It then backtracks to the previous vertex and explores another unvisited neighbor.

Consider this graph:

```mermaid
graph TD
    A((A)) --- B((B))
    A --- C((C))
    B --- D((D))
    B --- E((E))
    C --- F((F))
    C --- G((G))
```

Starting from A, one possible DFS traversal is:

```text
A → B → D → E → C → F → G
```

The exact traversal order depends on the order in which neighbors are stored.

# 🗁 Why DFS Uses a Stack

A Stack follows the Last-In, First-Out (LIFO) principle.

The most recently inserted vertex is processed first.

DFS uses this behavior to continue exploring the newest available path before returning to earlier vertices.

For example:

```text
Initial Stack:
[A]

Visit A:
Push C, then B
Stack = [A, C, B]

Visit B:
Push E, then D
Stack = [A, C, E, D]

Visit D:
No unvisited neighbors
Stack = [A, C, E]

Visit E:
No unvisited neighbors
Stack = [A, C]
```

Here, B is processed before C because it was pushed last.

# 🗁 DFS Algorithm Workflow

The general DFS workflow is:

1. Select a starting vertex.
2. Mark the starting vertex as visited.
3. Process the current vertex.
4. Find an unvisited neighbor.
5. Continue exploring that neighbor.
6. If no unvisited neighbor exists, backtrack.
7. Repeat until all reachable vertices have been visited.

```mermaid
flowchart TD
    A([Start]) --> B["Select source vertex"]
    B --> C["Mark vertex as visited"]
    C --> D["Process current vertex"]
    D --> E{"Unvisited neighbor exists?"}
    E -->|Yes| F["Move to an unvisited neighbor"]
    F --> C
    E -->|No| G["Backtrack"]
    G --> H{"More vertices to explore?"}
    H -->|Yes| G
    H -->|No| I([End])
```

# 🗁 Visited Set

A visited set tracks vertices that have already been discovered.

It prevents DFS from repeatedly exploring the same vertices, especially when the Graph contains cycles.

Consider:

```mermaid
graph LR
    A((A)) --- B((B))
    B --- C((C))
    C --- A
```

Starting from A:

* A discovers B.
* B discovers C.
* C encounters A, which is already visited.
* DFS backtracks and finishes.

Without visited tracking, DFS could repeatedly traverse the cycle.

# 🗁 Recursive DFS

Recursive DFS uses function calls to represent the traversal stack.

Each recursive call explores one vertex and then recursively visits its unvisited neighbors.

```typescript
function dfs<T>(
  graph: Map<T, T[]>,
  start: T
): T[] {
  const visited = new Set<T>();
  const traversal: T[] = [];

  function visit(vertex: T): void {
    visited.add(vertex);
    traversal.push(vertex);

    for (const neighbor of graph.get(vertex) ?? []) {
      if (!visited.has(neighbor)) {
        visit(neighbor);
      }
    }
  }

  if (graph.has(start)) {
    visit(start);
  }

  return traversal;
}
```

Usage:

```typescript
const graph = new Map<string, string[]>([
  ["A", ["B", "C"]],
  ["B", ["A", "D", "E"]],
  ["C", ["A", "F", "G"]],
  ["D", ["B"]],
  ["E", ["B"]],
  ["F", ["C"]],
  ["G", ["C"]]
]);

console.log(dfs(graph, "A"));
// ["A", "B", "D", "E", "C", "F", "G"]
```

The recursive function performs three important operations:

* Marks the current vertex as visited.
* Adds the vertex to the traversal result.
* Recursively explores every unvisited neighbor.

# 🗁 Recursive Call Stack

Each recursive DFS call creates a stack frame.

Consider:

```text
A → B → D
```

The function call sequence is:

```text
visit(A)
  visit(B)
    visit(D)
```

When D has no unvisited neighbors, its function returns.

Then B continues processing its remaining neighbors.

Finally, A resumes after B's recursive call finishes.

```mermaid
flowchart TD
    A["visit(A)"] --> B["visit(B)"]
    B --> C["visit(D)"]
    C --> D["Return to B"]
    D --> E["Explore remaining neighbors"]
    E --> F["Return to A"]
```

This automatic backtracking is one of the main advantages of recursive DFS.

# 🗁 Iterative DFS

Recursive DFS is concise, but very deep graphs can cause call-stack overflow.

Iterative DFS uses an explicit Stack instead of recursive function calls.

```typescript
function dfsIterative<T>(
  graph: Map<T, T[]>,
  start: T
): T[] {
  if (!graph.has(start)) {
    return [];
  }

  const visited = new Set<T>();
  const stack: T[] = [start];
  const traversal: T[] = [];

  while (stack.length > 0) {
    const vertex = stack.pop()!;

    if (visited.has(vertex)) {
      continue;
    }

    visited.add(vertex);
    traversal.push(vertex);

    const neighbors = graph.get(vertex) ?? [];

    for (let i = neighbors.length - 1; i >= 0; i--) {
      const neighbor = neighbors[i];

      if (!visited.has(neighbor)) {
        stack.push(neighbor);
      }
    }
  }

  return traversal;
}
```

Usage:

```typescript
const graph = new Map<string, string[]>([
  ["A", ["B", "C"]],
  ["B", ["A", "D", "E"]],
  ["C", ["A", "F", "G"]],
  ["D", ["B"]],
  ["E", ["B"]],
  ["F", ["C"]],
  ["G", ["C"]]
]);

console.log(dfsIterative(graph, "A"));
// ["A", "B", "D", "E", "C", "F", "G"]
```

Neighbors are pushed in reverse order so that the first neighbor in the adjacency list is processed first.

This implementation marks vertices visited when they are popped. Consequently, a vertex can be pushed more than once before its first removal in graphs with converging paths. The total number of stack insertions remains \(O(E)\).

An alternative is to mark vertices when pushing them, which prevents duplicate stack entries but can produce a different traversal order.

# 🗁 Iterative DFS with Discovery-Time Marking

```typescript
function dfsIterativeOptimized<T>(
  graph: Map<T, T[]>,
  start: T
): T[] {
  if (!graph.has(start)) {
    return [];
  }

  const visited = new Set<T>([start]);
  const stack: T[] = [start];
  const traversal: T[] = [];

  while (stack.length > 0) {
    const vertex = stack.pop()!;

    traversal.push(vertex);

    const neighbors = graph.get(vertex) ?? [];

    for (let i = neighbors.length - 1; i >= 0; i--) {
      const neighbor = neighbors[i];

      if (!visited.has(neighbor)) {
        visited.add(neighbor);
        stack.push(neighbor);
      }
    }
  }

  return traversal;
}
```

Marking vertices when they are pushed ensures each vertex enters the stack at most once.

However, the exact discovery tree can differ from recursive DFS when multiple paths lead to the same vertex.

# 🗁 DFS Traversal Example

Consider:

```mermaid
graph TD
    A((A)) --- B((B))
    A --- C((C))
    B --- D((D))
    B --- E((E))
    C --- F((F))
    E --- G((G))
```

Assume neighbors are explored in alphabetical order.

The traversal proceeds as follows:

| Step | Current Vertex | Action |
|---:|---|---|
| 1 | A | Visit A, explore B |
| 2 | B | Visit B, explore D |
| 3 | D | Visit D, backtrack to B |
| 4 | B | Explore E |
| 5 | E | Visit E, explore G |
| 6 | G | Visit G, backtrack to E |
| 7 | E | No more unvisited neighbors |
| 8 | B | No more unvisited neighbors |
| 9 | A | Explore C |
| 10 | C | Visit C, explore F |
| 11 | F | Visit F, finish |

Final traversal:

```text
A → B → D → E → G → C → F
```

# 🗁 DFS Tree

A DFS traversal can produce a **DFS Tree**, which records the discovery relationships between vertices.

For the previous example:

```mermaid
graph TD
    A((A)) --> B((B))
    B --> D((D))
    B --> E((E))
    E --> G((G))
    A --> C((C))
    C --> F((F))
```

In a connected undirected Graph, the DFS tree contains every vertex reachable from the source.

In a disconnected Graph, running DFS from one source produces a tree for only that source's connected component.

# 🗁 DFS Discovery and Finishing Times

Advanced DFS implementations often record two timestamps for every vertex:

* Discovery time: When the vertex is first visited.
* Finishing time: When all its outgoing or adjacent vertices have been fully explored.

These timestamps are useful for:

* Topological sorting.
* Cycle detection.
* Strongly connected components.
* Directed graph classification.

```typescript
type DFSMetadata<T> = {
  discovery: Map<T, number>;
  finishing: Map<T, number>;
};

function dfsTimestamps<T>(
  graph: Map<T, T[]>
): DFSMetadata<T> {
  const discovery = new Map<T, number>();
  const finishing = new Map<T, number>();

  let time = 0;

  function visit(vertex: T): void {
    discovery.set(vertex, ++time);

    for (const neighbor of graph.get(vertex) ?? []) {
      if (!discovery.has(neighbor)) {
        visit(neighbor);
      }
    }

    finishing.set(vertex, ++time);
  }

  for (const vertex of graph.keys()) {
    if (!discovery.has(vertex)) {
      visit(vertex);
    }
  }

  return { discovery, finishing };
}
```

The timestamps describe traversal events, not graph distances.

# 🗁 DFS for Disconnected Graphs

A single DFS traversal visits only vertices reachable from its starting vertex.

To traverse every component, iterate over all vertices and start DFS whenever an unvisited vertex is found.

```typescript
function dfsAllComponents<T>(
  graph: Map<T, T[]>
): T[][] {
  const visited = new Set<T>();
  const components: T[][] = [];

  function visit(
    vertex: T,
    component: T[]
  ): void {
    visited.add(vertex);
    component.push(vertex);

    for (const neighbor of graph.get(vertex) ?? []) {
      if (!visited.has(neighbor)) {
        visit(neighbor, component);
      }
    }
  }

  for (const vertex of graph.keys()) {
    if (visited.has(vertex)) {
      continue;
    }

    const component: T[] = [];
    visit(vertex, component);
    components.push(component);
  }

  return components;
}
```

Example:

```typescript
const graph = new Map<string, string[]>([
  ["A", ["B"]],
  ["B", ["A"]],
  ["C", ["D"]],
  ["D", ["C"]],
  ["E", []]
]);

console.log(dfsAllComponents(graph));

// [
//   ["A", "B"],
//   ["C", "D"],
//   ["E"]
// ]
```

For an undirected Graph, this identifies its connected components.

For a directed Graph, this produces DFS traversal groups, not necessarily strongly connected components.

# 🗁 DFS Cycle Detection in Undirected Graphs

DFS can detect cycles in an undirected Graph by tracking the parent vertex.

When DFS encounters an already visited neighbor that is not the current vertex's parent, a cycle exists.

```typescript
function hasUndirectedCycle<T>(
  graph: Map<T, T[]>
): boolean {
  const visited = new Set<T>();

  function visit(
    vertex: T,
    parent: T | null
  ): boolean {
    visited.add(vertex);

    for (const neighbor of graph.get(vertex) ?? []) {
      if (!visited.has(neighbor)) {
        if (visit(neighbor, vertex)) {
          return true;
        }
      } else if (!Object.is(neighbor, parent)) {
        return true;
      }
    }

    return false;
  }

  for (const vertex of graph.keys()) {
    if (!visited.has(vertex) && visit(vertex, null)) {
      return true;
    }
  }

  return false;
}
```

This implementation assumes:

* The Graph is undirected.
* There are no parallel edges.
* Self-loops are handled as cycles.
* Vertices are compared using JavaScript identity semantics through `Object.is`.

For graphs that allow parallel edges, parent tracking by vertex alone is insufficient. The algorithm must track the incoming edge identity instead.

# 🗁 DFS Cycle Detection in Directed Graphs

Directed cycle detection requires distinguishing between:

* Unvisited vertices.
* Vertices currently being explored.
* Fully processed vertices.

A common implementation uses three states:

| State | Meaning |
|---|---|
| 0 | Unvisited |
| 1 | Visiting |
| 2 | Visited and finished |

If DFS encounters a vertex in the visiting state, it has found a back edge and therefore a directed cycle.

```typescript
function hasDirectedCycle<T>(
  graph: Map<T, T[]>
): boolean {
  const state = new Map<T, 0 | 1 | 2>();

  function visit(vertex: T): boolean {
    state.set(vertex, 1);

    for (const neighbor of graph.get(vertex) ?? []) {
      const neighborState = state.get(neighbor) ?? 0;

      if (neighborState === 1) {
        return true;
      }

      if (
        neighborState === 0 &&
        visit(neighbor)
      ) {
        return true;
      }
    }

    state.set(vertex, 2);
    return false;
  }

  for (const vertex of graph.keys()) {
    if (
      (state.get(vertex) ?? 0) === 0 &&
      visit(vertex)
    ) {
      return true;
    }
  }

  return false;
}
```

This technique is commonly used when validating dependency graphs and detecting circular dependencies.

# 🗁 DFS Complexity Analysis

Let:

* \(V\) represent the number of vertices.
* \(E\) represent the number of edges.

For an adjacency-list representation:

| Operation | Complexity |
|---|---|
| Initialize visited set | \(O(V)\) worst case |
| Visit each vertex | \(O(V)\) |
| Examine adjacency lists | \(O(E)\) |
| Total Time Complexity | \(O(V+E)\) |
| Auxiliary Space Complexity | \(O(V)\) |

Therefore:

$$
T(V,E)=O(V+E)
$$

$$
S(V)=O(V)
$$

The space complexity includes the visited structure and traversal stack.

Recursive DFS can use up to \(O(V)\) call-stack space. Iterative DFS can also require up to \(O(V)\) explicit stack space.

For an adjacency matrix:

$$
T(V)=O(V^2)
$$

because every vertex requires scanning a complete matrix row to find its neighbors.

# 🗁 DFS Applications

**Cycle Detection**

DFS can identify cycles in directed and undirected graphs using different tracking strategies.

**Topological Sorting**

DFS finishing times can produce a topological ordering of a DAG.

**Connected Components**

DFS can identify connected components in undirected graphs.

**Strongly Connected Components**

Algorithms such as Kosaraju's and Tarjan's use DFS to identify strongly connected components.

**Maze Solving**

DFS explores possible routes and backtracks when a route cannot continue.

**Dependency Analysis**

DFS can explore dependencies and detect circular references.

**Backtracking**

DFS provides the foundation for exploring combinations, permutations, and search spaces.

**Bridge and Articulation Point Detection**

DFS discovery times and low-link values can identify critical edges and vertices in undirected graphs.

# 🗁 DFS vs BFS

| Feature | DFS | BFS |
|---|---|---|
| Full Name | Depth-First Search | Breadth-First Search |
| Traversal Strategy | Explore deeply, then backtrack | Explore level by level |
| Main Data Structure | Stack | Queue |
| Recursive Implementation | Common | Less common |
| Shortest Path in Unweighted Graph | Not guaranteed | Guaranteed |
| Cycle Detection | Yes | Yes |
| Topological Sorting | Yes, using DFS finishing order | Possible using other approaches |
| Time Complexity | \(O(V+E)\) | \(O(V+E)\) |
| Auxiliary Space | \(O(V)\) | \(O(V)\) |

# 🗁 Common DFS Mistakes

* Forgetting to track visited vertices.
* Confusing recursion with the only possible DFS implementation.
* Using a Queue instead of a Stack.
* Failing to backtrack correctly in recursive implementations.
* Assuming DFS finds shortest paths.
* Ignoring disconnected components.
* Using the same cycle-detection technique for directed and undirected graphs.
* Forgetting recursion-depth limitations.
* Assuming traversal order is universal.
* Confusing DFS traversal trees with the original Graph.

# 🗁 Summary

Depth-First Search is a fundamental graph traversal algorithm that explores paths deeply before backtracking.

Its important characteristics include:

* Uses a Stack or recursive call stack.
* Tracks discovered vertices using a visited set or state map.
* Runs in \(O(V+E)\) time with adjacency lists.
* Requires \(O(V)\) auxiliary space.
* Supports cycle detection and connected-component discovery.
* Provides the foundation for topological sorting and strongly connected component algorithms.
* Can be implemented recursively or iteratively.

DFS is an essential technique for understanding graph structure and solving advanced graph problems.
