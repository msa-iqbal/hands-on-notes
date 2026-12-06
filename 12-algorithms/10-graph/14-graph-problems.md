# Graph Problems

Graph problems involve modeling relationships between objects and applying algorithms to analyze connectivity, paths, cycles, ordering, and network structures.

A graph consists of:

* **Vertices (Nodes):** Represent entities.
* **Edges:** Represent relationships between entities.
* **Weights:** Optional values associated with edges.
* **Direction:** Determines whether an edge can be traversed in one direction or both directions.

Graphs are widely used in computer science because many real-world systems can be represented as networks.

Examples include:

* Social networks.
* Computer networks.
* Road and transportation systems.
* Dependency management.
* Recommendation systems.
* Communication networks.
* Distributed systems.

This document combines common graph problem patterns, algorithm-selection techniques, and practical TypeScript implementations.

# 🗁 Graph Problem Classification

Graph problems can be classified according to the structure and operation being investigated.

| Problem Category | Objective | Common Algorithms |
|---|---|---|
| Traversal | Visit reachable vertices | BFS, DFS |
| Connectivity | Determine connected components | BFS, DFS, DSU |
| Cycle Detection | Identify cycles | DFS, DSU |
| Shortest Path | Find minimum-cost paths | BFS, Dijkstra, Bellman-Ford |
| Minimum Spanning Tree | Minimize total connection weight | Prim, Kruskal |
| Topological Ordering | Order dependencies | Kahn's Algorithm, DFS |
| Bipartite Checking | Divide vertices into two groups | BFS, DFS |
| Strong Connectivity | Find strongly connected components | Kosaraju, Tarjan |
| Network Flow | Maximize flow through a network | Ford-Fulkerson, Edmonds-Karp |

# 🗁 Choosing a Graph Representation

Selecting an appropriate graph representation affects both memory consumption and algorithm performance.

**Adjacency List**

An adjacency list stores the neighbors of each vertex.

```typescript
type Graph<T> = Map<T, T[]>;

const graph: Graph<string> = new Map([
  ["A", ["B", "C"]],
  ["B", ["A", "D"]],
  ["C", ["A", "D"]],
  ["D", ["B", "C"]]
]);
```

Advantages:

* Efficient for sparse graphs.
* Uses \(O(V+E)\) space.
* Iterates over neighbors efficiently.

**Adjacency Matrix**

An adjacency matrix uses a two-dimensional array to represent connections.

```typescript
const matrix = [
  [0, 1, 1, 0],
  [1, 0, 0, 1],
  [1, 0, 0, 1],
  [0, 1, 1, 0]
];
```

Advantages:

* Constant-time edge existence checks.
* Useful for dense graphs.
* Simple representation for small graphs.

Space complexity:

\[
O(V^2)
\]

**Edge List**

An edge list stores each connection as an individual record.

```typescript
type Edge = {
  from: number;
  to: number;
  weight: number;
};

const edges: Edge[] = [
  { from: 0, to: 1, weight: 4 },
  { from: 0, to: 2, weight: 3 },
  { from: 1, to: 3, weight: 5 }
];
```

It is useful for algorithms that process edges globally, such as Kruskal's and Bellman-Ford.

# 🗁 Graph Traversal Problems

Graph traversal is the foundation of many graph algorithms.

The two most common traversal techniques are:

* Breadth-First Search (BFS).
* Depth-First Search (DFS).

**Breadth-First Search**

BFS explores vertices level by level using a queue.

It is particularly useful for finding shortest paths in unweighted graphs.

```typescript
function bfs<T>(
  graph: Map<T, T[]>,
  start: T
): T[] {
  const visited = new Set<T>([start]);
  const queue: T[] = [start];
  const result: T[] = [];

  let head = 0;

  while (head < queue.length) {
    const vertex = queue[head++];

    result.push(vertex);

    for (const neighbor of graph.get(vertex) ?? []) {
      if (!visited.has(neighbor)) {
        visited.add(neighbor);
        queue.push(neighbor);
      }
    }
  }

  return result;
}
```

Complexity:

\[
O(V+E)
\]

**Depth-First Search**

DFS explores one path as deeply as possible before backtracking.

It can be implemented recursively or with an explicit stack.

```typescript
function dfs<T>(
  graph: Map<T, T[]>,
  start: T
): T[] {
  const visited = new Set<T>();
  const result: T[] = [];

  function visit(vertex: T): void {
    if (visited.has(vertex)) {
      return;
    }

    visited.add(vertex);
    result.push(vertex);

    for (const neighbor of graph.get(vertex) ?? []) {
      visit(neighbor);
    }
  }

  visit(start);

  return result;
}
```

Complexity:

\[
O(V+E)
\]

Both implementations visit only the vertices reachable from the starting vertex.

# 🗁 Connected Components

A connected component is a maximal group of vertices where every vertex is reachable from every other vertex in the group.

Consider:

```mermaid
graph TD
    A --- B
    B --- C
    D --- E
    F
```

This graph contains three connected components:

* `{A, B, C}`
* `{D, E}`
* `{F}`

**Problem:** Count the number of connected components in an undirected graph.

A DFS can identify every component by starting a traversal from each unvisited vertex.

```typescript
function countComponents(
  vertexCount: number,
  edges: [number, number][]
): number {
  const graph: number[][] = Array.from(
    { length: vertexCount },
    () => []
  );

  for (const [a, b] of edges) {
    graph[a].push(b);
    graph[b].push(a);
  }

  const visited = new Set<number>();
  let components = 0;

  function dfs(vertex: number): void {
    visited.add(vertex);

    for (const neighbor of graph[vertex]) {
      if (!visited.has(neighbor)) {
        dfs(neighbor);
      }
    }
  }

  for (let vertex = 0; vertex < vertexCount; vertex++) {
    if (!visited.has(vertex)) {
      components++;
      dfs(vertex);
    }
  }

  return components;
}
```

Example:

```typescript
const edges: [number, number][] = [
  [0, 1],
  [1, 2],
  [3, 4]
];

console.log(countComponents(6, edges));
// 3
```

The isolated vertex `5` is also counted as a component.

Complexity:

\[
O(V+E)
\]

# 🗁 Cycle Detection Problems

A cycle is a path that starts and ends at the same vertex without repeating intermediate vertices.

Cycle detection depends on whether the graph is directed or undirected.

**Undirected Graph Cycle Detection Using DFS**

In an undirected graph, a visited neighbor indicates a cycle only when that neighbor is not the current vertex's parent.

```typescript
function hasUndirectedCycle(
  graph: Map<number, number[]>
): boolean {
  const visited = new Set<number>();

  function dfs(
    vertex: number,
    parent: number | null
  ): boolean {
    visited.add(vertex);

    for (const neighbor of graph.get(vertex) ?? []) {
      if (!visited.has(neighbor)) {
        if (dfs(neighbor, vertex)) {
          return true;
        }
      } else if (neighbor !== parent) {
        return true;
      }
    }

    return false;
  }

  for (const vertex of graph.keys()) {
    if (!visited.has(vertex)) {
      if (dfs(vertex, null)) {
        return true;
      }
    }
  }

  return false;
}
```

Complexity:

\[
O(V+E)
\]

This implementation assumes a simple undirected graph without parallel edges or self-loops.

**Undirected Graph Cycle Detection Using DSU**

For an edge-list representation, Disjoint Set Union is another efficient approach.

```typescript
function hasCycleUsingDSU(
  vertices: number[],
  edges: [number, number][]
): boolean {
  const dsu = new DisjointSetUnion(vertices);

  for (const [a, b] of edges) {
    if (!dsu.union(a, b)) {
      return true;
    }
  }

  return false;
}
```

The implementation requires the previously introduced `DisjointSetUnion<T>` class.

Complexity:

\[
O(V+E\alpha(V))
\]

**Directed Graph Cycle Detection**

Directed graphs require a different technique because an edge pointing to a previously visited vertex does not necessarily indicate a cycle.

DFS can use three states:

* `0`: Unvisited.
* `1`: Currently being explored.
* `2`: Fully processed.

An edge to a vertex in state `1` indicates a back edge and therefore a directed cycle.

```typescript
function hasDirectedCycle(
  graph: Map<number, number[]>
): boolean {
  const state = new Map<number, number>();

  function dfs(vertex: number): boolean {
    state.set(vertex, 1);

    for (const neighbor of graph.get(vertex) ?? []) {
      const neighborState = state.get(neighbor) ?? 0;

      if (neighborState === 1) {
        return true;
      }

      if (neighborState === 0 && dfs(neighbor)) {
        return true;
      }
    }

    state.set(vertex, 2);

    return false;
  }

  for (const vertex of graph.keys()) {
    if ((state.get(vertex) ?? 0) === 0) {
      if (dfs(vertex)) {
        return true;
      }
    }
  }

  return false;
}
```

Complexity:

\[
O(V+E)
\]

# 🗁 Shortest Path Problems

Shortest-path problems ask for the minimum-cost route between vertices.

The correct algorithm depends on the graph's edge weights and constraints.

| Graph Type | Recommended Algorithm |
|---|---|
| Unweighted graph | BFS |
| Nonnegative edge weights | Dijkstra |
| Negative edge weights | Bellman-Ford |
| All-pairs shortest paths | Floyd-Warshall |
| Directed acyclic graph | Topological-order relaxation |

**Unweighted Shortest Path**

BFS finds the shortest path in terms of the number of edges.

```typescript
function shortestPathBFS(
  graph: Map<number, number[]>,
  start: number,
  target: number
): number[] | null {
  const visited = new Set<number>([start]);
  const parent = new Map<number, number>();

  const queue = [start];
  let head = 0;

  while (head < queue.length) {
    const vertex = queue[head++];

    if (vertex === target) {
      const path = [target];
      let current = target;

      while (current !== start) {
        const previous = parent.get(current);

        if (previous === undefined) {
          return null;
        }

        current = previous;
        path.push(current);
      }

      return path.reverse();
    }

    for (const neighbor of graph.get(vertex) ?? []) {
      if (!visited.has(neighbor)) {
        visited.add(neighbor);
        parent.set(neighbor, vertex);
        queue.push(neighbor);
      }
    }
  }

  return null;
}
```

Complexity:

\[
O(V+E)
\]

**Weighted Shortest Path**

For graphs with nonnegative edge weights, Dijkstra's algorithm is generally appropriate.

For graphs containing negative edge weights, Bellman-Ford can be used, provided negative cycles are handled.

These algorithms are covered in their dedicated graph documentation.

# 🗁 Bipartite Graph Problems

A graph is bipartite if its vertices can be divided into two groups such that every edge connects vertices from different groups.

A bipartite graph cannot contain an odd-length cycle.

Example:

```mermaid
graph TD
    A --- D
    A --- E
    B --- D
    B --- F
    C --- E
    C --- F
```

The vertices can be divided into:

* Group 1: `{A, B, C}`
* Group 2: `{D, E, F}`

**Problem:** Determine whether an undirected graph is bipartite.

Use BFS-based two-coloring.

```typescript
function isBipartite(
  graph: Map<number, number[]>
): boolean {
  const color = new Map<number, number>();

  for (const start of graph.keys()) {
    if (color.has(start)) {
      continue;
    }

    color.set(start, 0);

    const queue = [start];
    let head = 0;

    while (head < queue.length) {
      const vertex = queue[head++];
      const currentColor = color.get(vertex)!;

      for (const neighbor of graph.get(vertex) ?? []) {
        if (!color.has(neighbor)) {
          color.set(neighbor, 1 - currentColor);
          queue.push(neighbor);
        } else if (color.get(neighbor) === currentColor) {
          return false;
        }
      }
    }
  }

  return true;
}
```

The algorithm checks every connected component, including isolated vertices.

Complexity:

\[
O(V+E)
\]

# 🗁 Topological Sorting Problems

Topological sorting produces a linear ordering of vertices in a Directed Acyclic Graph (DAG).

For every directed edge:

\[
u \rightarrow v
\]

Vertex `u` must appear before vertex `v` in the ordering.

Typical applications include:

* Task scheduling.
* Package dependency resolution.
* Build systems.
* Course prerequisite planning.
* Workflow execution.

**Kahn's Algorithm**

Kahn's algorithm repeatedly processes vertices with an in-degree of zero.

```typescript
function topologicalSort(
  graph: Map<number, number[]>
): number[] | null {
  const indegree = new Map<number, number>();

  for (const vertex of graph.keys()) {
    indegree.set(vertex, 0);
  }

  for (const neighbors of graph.values()) {
    for (const neighbor of neighbors) {
      indegree.set(
        neighbor,
        (indegree.get(neighbor) ?? 0) + 1
      );
    }
  }

  const queue: number[] = [];

  for (const [vertex, degree] of indegree) {
    if (degree === 0) {
      queue.push(vertex);
    }
  }

  const result: number[] = [];
  let head = 0;

  while (head < queue.length) {
    const vertex = queue[head++];
    result.push(vertex);

    for (const neighbor of graph.get(vertex) ?? []) {
      const nextDegree = indegree.get(neighbor)! - 1;

      indegree.set(neighbor, nextDegree);

      if (nextDegree === 0) {
        queue.push(neighbor);
      }
    }
  }

  return result.length === indegree.size
    ? result
    : null;
}
```

If the result contains fewer vertices than the graph, the graph contains a directed cycle and is not a DAG.

Complexity:

\[
O(V+E)
\]

For this implementation, all vertices must be present as keys in the adjacency map, including vertices with no outgoing edges.

# 🗁 Minimum Spanning Tree Problems

A Minimum Spanning Tree connects all vertices of a connected, undirected, weighted graph with minimum total edge weight.

Two primary algorithms are used:

**Prim's Algorithm**

* Starts from a vertex.
* Expands the existing tree.
* Selects the minimum crossing edge.
* Uses a Min-Heap.

Typical complexity:

\[
O(E\log V)
\]

**Kruskal's Algorithm**

* Sorts edges by ascending weight.
* Selects edges that connect different components.
* Uses Disjoint Set Union to prevent cycles.

Typical complexity:

\[
O(E\log E)
\]

Both algorithms are suitable for constructing a Minimum Spanning Tree.

For disconnected graphs, they can produce a Minimum Spanning Forest.

# 🗁 Strongly Connected Components

A strongly connected component (SCC) is a maximal set of vertices in a directed graph where every vertex can reach every other vertex.

Unlike ordinary connected components, strong connectivity requires reachability in both directions.

Consider:

```mermaid
graph TD
    A --> B
    B --> C
    C --> A
    C --> D
    D --> E
    E --> D
    F
```

The strongly connected components are:

* `{A, B, C}`
* `{D, E}`
* `{F}`

Two common algorithms are:

**Kosaraju's Algorithm**

1. Perform DFS to determine finishing order.
2. Reverse all graph edges.
3. Process vertices in decreasing finishing order.
4. Run DFS on the reversed graph to identify components.

Complexity:

\[
O(V+E)
\]

**Tarjan's Algorithm**

Uses DFS discovery times and low-link values to identify SCCs in a single DFS traversal.

Complexity:

\[
O(V+E)
\]

These algorithms are useful in dependency analysis, compiler design, and directed network analysis.

# 🗁 Graph Cloning

Graph cloning means creating a new graph with the same vertices and edges as an existing graph.

The cloned graph must use separate vertex objects while preserving the original graph's connection structure.

A common solution uses DFS and a Map to track already cloned vertices.

```typescript
class GraphNode {
  value: number;
  neighbors: GraphNode[];

  constructor(value: number) {
    this.value = value;
    this.neighbors = [];
  }
}

function cloneGraph(
  node: GraphNode | null
): GraphNode | null {
  if (node === null) {
    return null;
  }

  const clones = new Map<GraphNode, GraphNode>();

  function clone(current: GraphNode): GraphNode {
    const existing = clones.get(current);

    if (existing) {
      return existing;
    }

    const copy = new GraphNode(current.value);

    clones.set(current, copy);

    for (const neighbor of current.neighbors) {
      copy.neighbors.push(clone(neighbor));
    }

    return copy;
  }

  return clone(node);
}
```

The Map prevents infinite recursion when the graph contains cycles and ensures that each original vertex receives exactly one clone.

Complexity:

\[
O(V+E)
\]

# 🗁 Grid-Based Graph Problems

A two-dimensional grid can be modeled as an implicit graph.

Each cell represents a vertex, and adjacent cells represent edges.

For four-directional movement, neighbors are:

* Up.
* Down.
* Left.
* Right.

```typescript
const directions = [
  [-1, 0],
  [1, 0],
  [0, -1],
  [0, 1]
];
```

**Number of Islands**

Given a grid containing land (`"1"`) and water (`"0"`), count the number of connected land regions.

```typescript
function countIslands(grid: string[][]): number {
  if (grid.length === 0) {
    return 0;
  }

  const rows = grid.length;
  const cols = grid[0].length;

  const visited = Array.from(
    { length: rows },
    () => Array(cols).fill(false)
  );

  const directions = [
    [-1, 0],
    [1, 0],
    [0, -1],
    [0, 1]
  ];

  function dfs(row: number, col: number): void {
    if (
      row < 0 ||
      row >= rows ||
      col < 0 ||
      col >= cols ||
      visited[row][col] ||
      grid[row][col] !== "1"
    ) {
      return;
    }

    visited[row][col] = true;

    for (const [dr, dc] of directions) {
      dfs(row + dr, col + dc);
    }
  }

  let islands = 0;

  for (let row = 0; row < rows; row++) {
    for (let col = 0; col < cols; col++) {
      if (
        grid[row][col] === "1" &&
        !visited[row][col]
      ) {
        islands++;
        dfs(row, col);
      }
    }
  }

  return islands;
}
```

Complexity:

\[
O(R \times C)
\]

Where:

* \(R\) = Number of rows.
* \(C\) = Number of columns.

The algorithm visits each cell at most once.

# 🗁 Graph Problem-Solving Workflow

A systematic approach makes graph problems easier to analyze and implement.

```mermaid
flowchart TD
    A["Read Problem"] --> B["Identify Vertices and Edges"]
    B --> C["Determine Graph Type"]
    C --> D{"Weighted Graph?"}
    D -->|Yes| E["Analyze Edge Weights"]
    D -->|No| F["Analyze Connectivity and Traversal"]
    E --> G["Choose Shortest Path or MST Algorithm"]
    F --> H["Choose BFS, DFS, or DSU"]
    G --> I["Implement Algorithm"]
    H --> I
    I --> J["Analyze Complexity"]
    J --> K["Test Edge Cases"]
```

**Step 1: Identify the Graph Model**

Determine what represents a vertex and what represents an edge.

**Step 2: Identify Graph Properties**

Check whether the graph is:

* Directed or undirected.
* Weighted or unweighted.
* Connected or disconnected.
* Cyclic or acyclic.
* Sparse or dense.

**Step 3: Identify the Required Result**

Determine whether the problem asks for:

* Reachability.
* Connectivity.
* Shortest distance.
* Minimum total connection cost.
* Cycle detection.
* Ordering.
* Component identification.

**Step 4: Choose an Algorithm**

Select an algorithm based on the graph properties and required output.

**Step 5: Select a Representation**

Choose an adjacency list, adjacency matrix, or edge list.

**Step 6: Analyze Complexity**

Estimate time and auxiliary space requirements.

**Step 7: Test Edge Cases**

Test empty graphs, isolated vertices, disconnected components, self-loops, duplicate edges, cycles, and unusual weights where relevant.

# 🗁 Common Graph Problem Patterns

| Pattern | Main Technique | Typical Problems |
|---|---|---|
| Traversal | BFS / DFS | Reachability |
| Component discovery | BFS / DFS | Number of connected components |
| Connectivity queries | DSU | Redundant connections |
| Cycle detection | DFS / DSU | Detect cycles |
| Level-order exploration | BFS | Minimum steps in an unweighted graph |
| Two-coloring | BFS / DFS | Bipartite graph |
| Dependency ordering | Topological Sort | Course scheduling |
| Greedy edge selection | Prim / Kruskal | Minimum spanning tree |
| Relaxation | Dijkstra / Bellman-Ford | Shortest path |
| Low-link analysis | Tarjan | Bridges and articulation points |
| Grid traversal | BFS / DFS | Islands and maze problems |
| Graph copying | DFS / BFS + Map | Clone graph |

# 🗁 Common Mistakes

* Forgetting to mark vertices as visited.
* Marking vertices visited too late in BFS, allowing duplicate queue entries.
* Using BFS for weighted shortest paths without considering edge weights.
* Applying Dijkstra when negative-weight edges are present.
* Confusing directed and undirected cycle detection.
* Forgetting disconnected components.
* Using a parent check for directed cycle detection.
* Treating a Minimum Spanning Tree as a shortest-path tree.
* Failing to preserve graph structure during cloning.
* Ignoring boundary conditions in grid traversal.
* Assuming every vertex appears as an adjacency-map key.
* Forgetting that a self-loop is a cycle in an undirected graph.

# 🗁 Practice Problems

Practice these problems to strengthen graph algorithm knowledge.

**Fundamentals**

* Implement BFS and DFS.
* Find whether a path exists between two vertices.
* Count connected components.
* Find the size of each connected component.
* Detect cycles in undirected graphs.
* Detect cycles in directed graphs.

**Traversal and Connectivity**

* Number of Islands.
* Flood Fill.
* Clone Graph.
* Max Area of Island.
* Surrounded Regions.
* Number of Provinces.

**Shortest Paths**

* Shortest Path in an Unweighted Graph.
* Network Delay Time.
* Cheapest Flights Within K Stops.
* Path With Minimum Effort.
* Shortest Path in a Binary Matrix.

**Graph Structure**

* Is Graph Bipartite?
* Course Schedule.
* Course Schedule II.
* Find Eventual Safe States.
* Critical Connections in a Network.

**Minimum Spanning Trees**

* Minimum Cost to Connect All Points.
* Connecting Cities With Minimum Cost.
* Find Critical and Pseudo-Critical Edges in Minimum Spanning Tree.

**Advanced Problems**

* Strongly Connected Components.
* Bridges in a Graph.
* Articulation Points.
* Word Ladder.
* Alien Dictionary.
* Maximum Flow.
* Minimum Cut.

# 🗁 Key Takeaways

* Graphs model relationships and connectivity between entities.
* BFS and DFS are fundamental graph traversal algorithms.
* Connected components can be identified using BFS, DFS, or DSU.
* Cycle detection techniques differ between directed and undirected graphs.
* BFS finds shortest paths in unweighted graphs.
* Dijkstra and Bellman-Ford solve weighted shortest-path problems under different edge-weight constraints.
* Bipartite graphs can be checked using two-coloring.
* Topological sorting applies to Directed Acyclic Graphs.
* Prim and Kruskal construct Minimum Spanning Trees.
* Strongly connected components identify mutually reachable groups in directed graphs.
* Grid problems can often be modeled as implicit graphs.
* Choosing the correct graph representation and algorithm is essential for efficient solutions.
