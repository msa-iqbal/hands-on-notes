# Topological Sort

Topological Sort is a graph algorithm that produces a linear ordering of vertices in a **Directed Acyclic Graph (DAG)** such that every directed edge points from an earlier vertex to a later vertex in the ordering.

It is commonly used to solve problems involving dependencies, scheduling, and execution order.

Typical applications include:

* Task scheduling.
* Software package dependency resolution.
* Build systems.
* Course prerequisite planning.
* Workflow execution.
* Database migration ordering.
* Compilation and module dependencies.

# 🗁 Topological Sorting Fundamentals

A topological ordering is a sequence of vertices satisfying this condition:

For every directed edge:

$$
u \rightarrow v
$$

Vertex \(u\) must appear before vertex \(v\) in the ordering.

Consider the following dependency graph:

```mermaid
graph LR
    A["Requirements"] --> C["Design"]
    B["Research"] --> C
    C --> D["Implementation"]
    D --> E["Testing"]
    E --> F["Deployment"]
```

A valid topological ordering is:

```text
Requirements
Research
Design
Implementation
Testing
Deployment
```

Another valid ordering is:

```text
Research
Requirements
Design
Implementation
Testing
Deployment
```

Both are valid because all dependency constraints are satisfied.

# 🗁 Directed Acyclic Graph Requirement

Topological sorting is defined for Directed Acyclic Graphs (DAGs).

A DAG is a directed Graph that contains no directed cycles.

Consider:

```mermaid
graph LR
    A((A)) --> B((B))
    B --> C((C))
    C --> D((D))
```

This graph is acyclic and can be topologically sorted.

Now consider:

```mermaid
graph LR
    A((A)) --> B((B))
    B --> C((C))
    C --> A
```

This graph contains a directed cycle.

There is no valid topological ordering because:

* A must appear before B.
* B must appear before C.
* C must appear before A.

These constraints contradict one another.

Therefore:

**A directed Graph has a topological ordering if and only if it is acyclic.**

# 🗁 Indegree

The **Indegree** of a vertex is the number of incoming directed edges.

It is represented as:

$$
indeg(v)
$$

Example:

```mermaid
graph LR
    A((A)) --> C((C))
    B((B)) --> C
    C --> D((D))
```

The indegrees are:

| Vertex | Indegree |
|---|---:|
| A | 0 |
| B | 0 |
| C | 2 |
| D | 1 |

A vertex with indegree zero has no incoming dependencies.

Such vertices can be processed immediately in Kahn's algorithm.

# 🗁 Kahn's Algorithm

Kahn's Algorithm is a topological sorting algorithm based on indegrees and a Queue.

The main idea is:

1. Calculate the indegree of every vertex.
2. Find all vertices with indegree zero.
3. Insert those vertices into a Queue.
4. Remove a vertex from the Queue.
5. Add it to the topological ordering.
6. Decrease the indegree of each outgoing neighbor.
7. If a neighbor's indegree becomes zero, insert it into the Queue.
8. Continue until the Queue becomes empty.
9. If every vertex was processed, the ordering is valid.
10. Otherwise, the Graph contains a directed cycle.

# 🗁 Kahn's Algorithm Workflow

```mermaid
flowchart TD
    A([Start]) --> B["Calculate indegree of all vertices"]
    B --> C["Enqueue all zero-indegree vertices"]
    C --> D{"Queue empty?"}
    D -->|No| E["Dequeue a vertex"]
    E --> F["Append vertex to result"]
    F --> G["Process outgoing edges"]
    G --> H["Decrease neighbor indegrees"]
    H --> I{"Neighbor indegree is zero?"}
    I -->|Yes| J["Enqueue neighbor"]
    I -->|No| D
    J --> D
    D -->|Yes| K{"Processed all vertices?"}
    K -->|Yes| L["Return topological order"]
    K -->|No| M["Directed cycle detected"]
```

# 🗁 Kahn's Algorithm Implementation

The following implementation uses an adjacency list and an indegree Map.

```typescript
function topologicalSort<T>(
  graph: Map<T, T[]>
): T[] | null {
  const indegree = new Map<T, number>();

  // Initialize every known vertex.
  for (const vertex of graph.keys()) {
    indegree.set(vertex, 0);
  }

  // Include destination-only vertices.
  for (const neighbors of graph.values()) {
    for (const neighbor of neighbors) {
      if (!indegree.has(neighbor)) {
        indegree.set(neighbor, 0);
      }
    }
  }

  // Calculate indegrees.
  for (const neighbors of graph.values()) {
    for (const neighbor of neighbors) {
      indegree.set(
        neighbor,
        indegree.get(neighbor)! + 1
      );
    }
  }

  // Initialize the queue with zero-indegree vertices.
  const queue: T[] = [];

  for (const [vertex, degree] of indegree) {
    if (degree === 0) {
      queue.push(vertex);
    }
  }

  const result: T[] = [];
  let head = 0;

  // Process vertices.
  while (head < queue.length) {
    const vertex = queue[head++];

    result.push(vertex);

    for (const neighbor of graph.get(vertex) ?? []) {
      const updatedDegree =
        indegree.get(neighbor)! - 1;

      indegree.set(neighbor, updatedDegree);

      if (updatedDegree === 0) {
        queue.push(neighbor);
      }
    }
  }

  // Detect a directed cycle.
  if (result.length !== indegree.size) {
    return null;
  }

  return result;
}
```

Usage:

```typescript
const graph = new Map<string, string[]>([
  ["A", ["C"]],
  ["B", ["C"]],
  ["C", ["D"]],
  ["D", ["E"]],
  ["E", []]
]);

console.log(topologicalSort(graph));
// ["A", "B", "C", "D", "E"]
```

The function returns `null` if the graph contains a directed cycle.

# 🗁 Kahn's Algorithm Example

Consider:

```mermaid
graph LR
    A((A)) --> C((C))
    B((B)) --> C
    C --> D((D))
    C --> E((E))
    D --> F((F))
    E --> F
```

Initial indegrees:

| Vertex | Indegree |
|---|---:|
| A | 0 |
| B | 0 |
| C | 2 |
| D | 1 |
| E | 1 |
| F | 2 |

Initially, A and B are placed in the Queue.

| Step | Processed Vertex | Updated Indegrees | Queue |
|---:|---|---|---|
| Initial | — | A:0, B:0, C:2, D:1, E:1, F:2 | A, B |
| 1 | A | C:1 | B |
| 2 | B | C:0 | C |
| 3 | C | D:0, E:0 | D, E |
| 4 | D | F:1 | E |
| 5 | E | F:0 | F |
| 6 | F | None | Empty |

Final ordering:

```text
A → B → C → D → E → F
```

# 🗁 DFS-Based Topological Sorting

Topological sorting can also be implemented using Depth-First Search.

The main idea is to append each vertex to a result list after all its outgoing neighbors have been processed.

This is called **postorder traversal**.

After DFS completes, reverse the result list to obtain a topological ordering.

# 🗁 DFS-Based Algorithm Workflow

1. Initialize all vertices as unvisited.
2. Start DFS from an unvisited vertex.
3. Mark the current vertex as visiting.
4. Recursively explore unvisited neighbors.
5. Detect a cycle if a visiting vertex is encountered.
6. Mark the current vertex as finished.
7. Append it to the result.
8. Repeat for every unvisited vertex.
9. Reverse the result.

```mermaid
flowchart TD
    A([Start]) --> B["Initialize vertex states"]
    B --> C["Select an unvisited vertex"]
    C --> D["Run DFS"]
    D --> E{"Neighbor state?"}
    E -->|"Unvisited"| D
    E -->|"Visiting"| F["Cycle detected"]
    E -->|"Finished"| G["Continue exploration"]
    G --> H["All neighbors processed"]
    H --> I["Mark vertex finished"]
    I --> J["Append vertex to result"]
    J --> K{"More unvisited vertices?"}
    K -->|Yes| C
    K -->|No| L["Reverse result"]
    L --> M([Return ordering])
```

# 🗁 DFS-Based Implementation

```typescript
function topologicalSortDFS<T>(
  graph: Map<T, T[]>
): T[] | null {
  const state = new Map<T, 0 | 1 | 2>();
  const result: T[] = [];

  // Include vertices that appear only as destinations.
  const vertices = new Set<T>(graph.keys());

  for (const neighbors of graph.values()) {
    for (const neighbor of neighbors) {
      vertices.add(neighbor);
    }
  }

  function visit(vertex: T): boolean {
    const currentState = state.get(vertex) ?? 0;

    if (currentState === 1) {
      return false;
    }

    if (currentState === 2) {
      return true;
    }

    state.set(vertex, 1);

    for (const neighbor of graph.get(vertex) ?? []) {
      if (!visit(neighbor)) {
        return false;
      }
    }

    state.set(vertex, 2);
    result.push(vertex);

    return true;
  }

  for (const vertex of vertices) {
    if (
      (state.get(vertex) ?? 0) === 0 &&
      !visit(vertex)
    ) {
      return null;
    }
  }

  return result.reverse();
}
```

Usage:

```typescript
const graph = new Map<string, string[]>([
  ["A", ["C"]],
  ["B", ["C"]],
  ["C", ["D"]],
  ["D", ["E"]],
  ["E", []]
]);

console.log(topologicalSortDFS(graph));
// ["B", "A", "C", "D", "E"]
```

The result can differ from Kahn's algorithm because multiple valid topological orderings may exist.

# 🗁 DFS Vertex States

The DFS-based algorithm uses three states:

| State | Value | Meaning |
|---|---:|---|
| Unvisited | 0 | Vertex has not been explored |
| Visiting | 1 | Vertex is currently in the DFS call stack |
| Finished | 2 | All outgoing neighbors have been processed |

Encountering a visiting vertex indicates a back edge and therefore a directed cycle.

The finished state ensures that a vertex is not processed repeatedly.

# 🗁 Topological Sorting Complexity

Let:

* \(V\) represent the number of vertices.
* \(E\) represent the number of directed edges.

Both Kahn's algorithm and DFS-based topological sorting have the following complexity when using adjacency lists:

| Operation | Complexity |
|---|---|
| Initialize vertex information | \(O(V)\) |
| Calculate indegrees | \(O(V+E)\) |
| Process every vertex | \(O(V)\) |
| Process every edge | \(O(E)\) |
| Total Time Complexity | \(O(V+E)\) |
| Auxiliary Space Complexity | \(O(V)\) |

Therefore:

$$
T(V,E)=O(V+E)
$$

$$
S(V)=O(V)
$$

Kahn's algorithm uses a Queue, while DFS-based sorting uses a recursion stack and a result array.

# 🗁 Kahn's Algorithm vs DFS-Based Sorting

| Feature | Kahn's Algorithm | DFS-Based Sorting |
|---|---|---|
| Main Technique | Indegree reduction | DFS postorder |
| Main Data Structure | Queue | Stack / recursion |
| Cycle Detection | Processed vertex count | Visiting state |
| Time Complexity | \(O(V+E)\) | \(O(V+E)\) |
| Auxiliary Space | \(O(V)\) | \(O(V)\) |
| Ordering Strategy | Process zero-indegree vertices | Reverse finishing order |
| Useful Characteristic | Explicit dependency readiness | Natural integration with DFS |

Both approaches are correct for DAGs.

Kahn's algorithm is particularly intuitive for dependency scheduling, while DFS-based sorting is useful when DFS infrastructure already exists.

# 🗁 Topological Sorting Applications

**Task Scheduling**

Tasks can be arranged so that prerequisites are completed before dependent tasks.

**Package Management**

Software packages can be installed in dependency order.

**Build Systems**

A build system can compile dependencies before building the modules that require them.

**Course Prerequisites**

Courses can be ordered so that prerequisite courses appear before dependent courses.

**Database Migrations**

Database migrations can be executed in an order that respects dependencies.

**Workflow Management**

Workflow steps can be arranged according to dependency relationships.

**Compiler Dependency Resolution**

Modules and declarations can be processed according to their dependency requirements.

# 🗁 Practical Example: Task Scheduling

Suppose a software project contains these tasks:

* A: Design database.
* B: Design API.
* C: Implement database.
* D: Implement API.
* E: Integration testing.
* F: Deployment.

Dependencies:

```mermaid
graph TD
    A["Design Database"] --> C["Implement Database"]
    B["Design API"] --> D["Implement API"]
    C --> E["Integration Testing"]
    D --> E
    E --> F["Deployment"]
```

A valid execution order is:

```text
Design Database
Design API
Implement Database
Implement API
Integration Testing
Deployment
```

Tasks A and B can be performed independently.

Tasks C and D can begin after their respective prerequisites are completed.

Integration testing must wait for both implementations.

Deployment must wait for testing.

Topological sorting determines a valid dependency order, but it does not automatically calculate task durations or optimize resource allocation.

# 🗁 Common Topological Sorting Mistakes

* Applying topological sorting to an undirected Graph.
* Ignoring directed cycles.
* Forgetting that multiple valid orderings may exist.
* Confusing indegree with out-degree.
* Adding a vertex to the Queue before its indegree becomes zero.
* Forgetting to include vertices that appear only as edge destinations.
* Returning a partial ordering as a valid result when a cycle exists.
* Reversing DFS finishing order incorrectly.
* Assuming topological ordering automatically produces an optimal schedule.
* Assuming every pair of vertices must have a dependency relationship.

# 🗁 Summary

Topological Sorting arranges the vertices of a Directed Acyclic Graph so that every vertex appears before its dependent vertices.

The two principal approaches are:

* **Kahn's Algorithm:** Uses indegrees and a Queue to process vertices with no remaining incoming dependencies.
* **DFS-Based Sorting:** Uses DFS postorder and reverses the finishing order.

Both approaches provide:

$$
O(V+E)
$$

time complexity and:

$$
O(V)
$$

auxiliary space complexity.

Topological sorting is essential for dependency resolution, task scheduling, build systems, and workflow execution.
