# Shortest Path Algorithms

Shortest Path Algorithms find paths between vertices in a Graph while minimizing a specified cost, such as distance, time, or weight.

A shortest path is a path whose total cost is minimum among all possible paths between the source and destination.

Shortest Path Algorithms are fundamental in:

* GPS navigation and route planning.
* Network routing.
* Transportation systems.
* Robotics and path planning.
* Communication networks.
* Game development.
* Dependency and state-space optimization.

# 🗁 Shortest Path Fundamentals

A path connects a source vertex to a destination vertex through a sequence of edges.

In a weighted Graph, each edge has a numerical weight.

The total path cost is the sum of the weights of its edges.

Consider:

```mermaid
graph LR
    A((A)) ---|4| B((B))
    A ---|2| C((C))
    C ---|1| B
    B ---|5| D((D))
    C ---|8| D
```

Possible paths from A to D:

| Path | Total Weight |
|---|---:|
| A → B → D | 9 |
| A → C → D | 10 |
| A → C → B → D | 8 |

The shortest path is:

```text
A → C → B → D
```

Its total cost is:

$$
2+1+5=8
$$

# 🗁 Shortest Path Terminology

**Source Vertex**

The vertex from which pathfinding begins.

**Destination Vertex**

The vertex to which a path is required.

**Path Cost**

The sum of all edge weights along a path.

**Shortest Distance**

The minimum possible path cost between two vertices.

**Predecessor**

The previous vertex on a selected shortest path.

**Relaxation**

The process of checking whether a path through one vertex provides a better distance to another vertex.

**Reachable Vertex**

A vertex that can be reached from the source by following valid edges.

**Unreachable Vertex**

A vertex for which no valid path exists from the source.

# 🗁 Edge Relaxation

Relaxation is the fundamental operation used by many shortest-path algorithms.

Suppose there is an edge:

$$
u \rightarrow v
$$

with weight \(w(u,v)\).

If the current shortest known distance to \(u\) is \(dist[u]\), a path through \(u\) gives a candidate distance to \(v\):

$$
candidate=dist[u]+w(u,v)
$$

If the candidate is smaller than the current distance to \(v\), update it:

$$
dist[v]=dist[u]+w(u,v)
$$

The predecessor is also updated:

$$
parent[v]=u
$$

Example:

```text
Current distances:

A = 0
B = 10
C = ∞

Edge:
A → B, weight = 5

Candidate distance:
0 + 5 = 5

Updated distance:
B = 5
```

The distance improves from 10 to 5.

# 🗁 Shortest Path Problem Categories

Shortest-path problems are commonly divided into four categories.

**Single-Source Shortest Path**

Find shortest paths from one source vertex to every reachable vertex.

Examples:

* Dijkstra's Algorithm.
* Bellman-Ford Algorithm.

**Single-Pair Shortest Path**

Find the shortest path between one specific source and destination.

A single-source algorithm can solve this problem, although specialized approaches may be more efficient.

**All-Pairs Shortest Path**

Find shortest paths between every pair of vertices.

Example:

* Floyd-Warshall Algorithm.

**Multi-Source Shortest Path**

Find minimum distances when multiple source vertices are available.

One common approach is to initialize all source vertices with distance zero and process them together.

# 🗁 Unweighted Shortest Paths

When every edge has equal cost, the shortest path is the path containing the fewest edges.

Breadth-First Search (BFS) solves this problem efficiently.

For an adjacency-list Graph:

$$
T(V,E)=O(V+E)
$$

Example:

```mermaid
graph LR
    A((A)) --- B((B))
    A --- C((C))
    B --- D((D))
    C --- D
    D --- E((E))
```

Starting from A:

| Vertex | Minimum Number of Edges |
|---|---:|
| A | 0 |
| B | 1 |
| C | 1 |
| D | 2 |
| E | 3 |

BFS guarantees minimum edge count because it explores vertices level by level.

# 🗁 Dijkstra's Algorithm

Dijkstra's Algorithm solves the single-source shortest-path problem for graphs with non-negative edge weights.

It repeatedly selects the unprocessed vertex with the smallest known tentative distance and relaxes its outgoing edges.

A priority queue is commonly used to select the next vertex efficiently.

Important characteristics:

* Supports directed and undirected weighted graphs.
* Requires non-negative edge weights.
* Finds shortest distances from one source.
* Can reconstruct shortest paths using predecessor information.
* Does not correctly handle arbitrary negative-weight edges.

Example:

```mermaid
graph LR
    A((A)) ---|4| B((B))
    A ---|2| C((C))
    C ---|1| B
    B ---|5| D((D))
    C ---|8| D
```

Dijkstra's Algorithm is particularly suitable for road networks when edge weights represent non-negative travel distances or costs.

Detailed implementation and analysis are covered in `07-dijkstra.md`.

# 🗁 Bellman-Ford Algorithm

Bellman-Ford solves the single-source shortest-path problem and supports negative edge weights.

It repeatedly relaxes all edges.

For a graph containing \(V\) vertices, it performs up to:

$$
V-1
$$

relaxation passes.

It can also detect reachable negative-weight cycles.

Important characteristics:

* Supports positive edge weights.
* Supports zero-weight edges.
* Supports negative edge weights.
* Detects reachable negative-weight cycles.
* Generally slower than Dijkstra's Algorithm.

Its time complexity is:

$$
O(VE)
$$

Detailed implementation and analysis are covered in `08-bellman-ford.md`.

# 🗁 Floyd-Warshall Algorithm

Floyd-Warshall solves the all-pairs shortest-path problem using dynamic programming.

It checks whether using an intermediate vertex produces a shorter path between two vertices.

The transition is:

$$
dist[i][j]=
\min(dist[i][j],dist[i][k]+dist[k][j])
$$

Its time complexity is:

$$
O(V^3)
$$

Its space complexity is:

$$
O(V^2)
$$

It supports negative edge weights but does not produce meaningful finite shortest paths for vertex pairs affected by reachable negative cycles.

Detailed implementation and analysis are covered in `09-floyd-warshall.md`.

# 🗁 Shortest Path Algorithm Comparison

| Algorithm | Problem Type | Negative Edges | Negative Cycle Detection | Time Complexity |
|---|---|---|---|---|
| BFS | Single-source, unweighted | Not applicable | No | \(O(V+E)\) |
| Dijkstra | Single-source | No | No | \(O((V+E)\log V)\) with a binary heap |
| Bellman-Ford | Single-source | Yes | Yes, reachable cycles | \(O(VE)\) |
| Floyd-Warshall | All-pairs | Yes | Yes, via negative diagonal distances | \(O(V^3)\) |

These are common complexity bounds for adjacency-list implementations and binary heaps where applicable. Actual performance depends on graph density and implementation details.

# 🗁 Choosing the Right Algorithm

The appropriate algorithm depends on graph properties and the required output.

```mermaid
flowchart TD
    A["Shortest Path Problem"] --> B{"All edges have equal cost?"}
    B -->|Yes| C["Use BFS"]
    B -->|No| D{"Negative edge weights?"}
    D -->|No| E{"Single-source or all-pairs?"}
    D -->|Yes| F{"Single-source or all-pairs?"}
    E -->|Single-source| G["Use Dijkstra"]
    E -->|All-pairs| H["Consider Floyd-Warshall"]
    F -->|Single-source| I["Use Bellman-Ford"]
    F -->|All-pairs| J["Use Floyd-Warshall"]
```

For large sparse graphs, algorithms such as Dijkstra and Bellman-Ford are often more practical than Floyd-Warshall.

For small or dense graphs requiring all-pairs distances, Floyd-Warshall can be a straightforward solution.

# 🗁 Shortest Path Data Structures

Different algorithms use different data structures.

| Data Structure | Purpose |
|---|---|
| Adjacency List | Store vertices and outgoing edges |
| Distance Map | Store best-known distances |
| Predecessor Map | Reconstruct shortest paths |
| Priority Queue | Select the smallest tentative distance |
| Queue | Process vertices in BFS |
| Edge List | Iterate through all edges |
| Two-Dimensional Array | Store all-pairs distances |

A weighted adjacency list is a common representation for shortest-path algorithms.

```typescript
type WeightedEdge<T> = {
  to: T;
  weight: number;
};

type WeightedGraph<T> = Map<T, WeightedEdge<T>[]>;
```

Example:

```typescript
const graph: WeightedGraph<string> = new Map([
  [
    "A",
    [
      { to: "B", weight: 4 },
      { to: "C", weight: 2 }
    ]
  ],
  [
    "B",
    [
      { to: "D", weight: 5 }
    ]
  ],
  [
    "C",
    [
      { to: "B", weight: 1 },
      { to: "D", weight: 8 }
    ]
  ],
  ["D", []]
]);
```

For a directed Graph, each edge is stored only in its source vertex's adjacency list.

For an undirected Graph, each connection must be stored in both endpoint lists.

# 🗁 Path Reconstruction

Calculating shortest distances is often not enough. Applications also need the actual route.

A predecessor map records the previous vertex used to obtain the best-known distance.

Suppose:

```text
parent[B] = A
parent[C] = A
parent[D] = B
parent[E] = D
```

The path from A to E can be reconstructed by following predecessors backward:

```text
E ← D ← B ← A
```

Reverse the sequence:

```text
A → B → D → E
```

Generic TypeScript implementation:

```typescript
function reconstructPath<T>(
  parent: Map<T, T | null>,
  destination: T
): T[] {
  if (!parent.has(destination)) {
    return [];
  }

  const path: T[] = [];
  let current: T | null = destination;

  while (current !== null) {
    path.push(current);
    current = parent.get(current) ?? null;
  }

  return path.reverse();
}
```

This function assumes the predecessor map was created by a shortest-path algorithm and that its predecessor relationships lead back to the source.

# 🗁 Negative Weight Edges

A negative-weight edge has a weight smaller than zero.

Example:

```mermaid
graph LR
    A((A)) -->|4| B((B))
    A -->|7| C((C))
    B -->|-5| C
```

The path:

```text
A → B → C
```

has a total weight of:

$$
4+(-5)=-1
$$

Negative edges are important in some optimization and financial modeling problems.

Dijkstra's Algorithm assumes that extending a path cannot create a shorter route through a negative edge. Negative weights violate this assumption.

Bellman-Ford and Floyd-Warshall can handle negative edges under their respective constraints.

# 🗁 Negative Weight Cycles

A negative-weight cycle is a cycle whose total edge weight is negative.

Example:

```mermaid
graph LR
    A((A)) -->|2| B((B))
    B -->|-5| C((C))
    C -->|1| A
```

The total cycle weight is:

$$
2-5+1=-2
$$

Traversing this cycle repeatedly reduces the total path cost indefinitely.

Therefore, a finite shortest path does not exist for paths that can reach and repeatedly traverse such a cycle before reaching their destination.

Negative-cycle detection is an important feature of Bellman-Ford and Floyd-Warshall.

# 🗁 Shortest Path Complexity Considerations

Let:

* \(V\) represent the number of vertices.
* \(E\) represent the number of edges.

For adjacency-list graphs:

| Algorithm | Time Complexity | Auxiliary Space |
|---|---|---|
| BFS | \(O(V+E)\) | \(O(V)\) |
| Dijkstra with Binary Heap | \(O((V+E)\log V)\) | \(O(V+E)\) |
| Bellman-Ford | \(O(VE)\) | \(O(V)\) |
| Floyd-Warshall | \(O(V^3)\) | \(O(V^2)\) |

The Dijkstra complexity assumes a binary heap with lazy deletion of outdated priority-queue entries. A Fibonacci heap gives a different theoretical bound.

# 🗁 Common Shortest Path Mistakes

* Using BFS for graphs with arbitrary edge weights.
* Applying Dijkstra to graphs containing negative edges.
* Forgetting to initialize the source distance to zero.
* Initializing unreachable vertices with zero instead of infinity.
* Failing to relax edges correctly.
* Confusing shortest distance with the actual shortest path.
* Forgetting to maintain predecessor information.
* Ignoring unreachable vertices.
* Assuming a negative edge always creates a negative cycle.
* Failing to account for negative-weight cycles.
* Confusing single-source and all-pairs shortest-path problems.

# 🗁 Summary

Shortest Path Algorithms find minimum-cost routes between vertices in a Graph.

The main algorithms include:

* **BFS:** Finds shortest paths in unweighted graphs.
* **Dijkstra:** Finds single-source shortest paths with non-negative edge weights.
* **Bellman-Ford:** Supports negative edges and detects reachable negative-weight cycles.
* **Floyd-Warshall:** Calculates shortest paths between all pairs of vertices.

Understanding graph properties, edge weights, relaxation, and predecessor tracking is essential for selecting and implementing the correct shortest-path algorithm.
