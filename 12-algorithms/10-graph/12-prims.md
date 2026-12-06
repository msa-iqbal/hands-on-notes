# Prim's Algorithm

Prim's algorithm is a greedy graph algorithm used to find a **Minimum Spanning Tree (MST)** of a connected, undirected, weighted graph.

A Minimum Spanning Tree connects every vertex in a graph while satisfying three conditions:

* Every vertex is connected.
* The resulting structure contains no cycles.
* The total weight of selected edges is minimized.

Prim's algorithm starts from an arbitrary vertex and repeatedly selects the minimum-weight edge that connects a visited vertex to an unvisited vertex.

Unlike Kruskal's algorithm, which selects edges globally and uses Disjoint Set Union (DSU) to detect cycles, Prim's algorithm grows a single tree by expanding its boundary.

# 🗁 Core Idea

Prim's algorithm maintains two groups of vertices:

* **Visited vertices:** Vertices already included in the growing spanning tree.
* **Unvisited vertices:** Vertices that have not yet been included.

At every step, it selects the lowest-weight edge connecting these two groups.

The process continues until every vertex in the connected component has been visited.

# 🗁 How Prim's Algorithm Works

Consider the following undirected weighted graph:

```mermaid
graph TD
    A ---|2| B
    A ---|3| C
    B ---|1| C
    B ---|4| D
    C ---|5| D
    C ---|6| E
    D ---|2| E
```

Start from vertex `A`.

**Initial state:**

* Visited: `{A}`
* Candidate edges: `A-B (2)`, `A-C (3)`

**Select the minimum edge:**

* Select `A-B (2)`.
* Visited: `{A, B}`.
* Add the edges from `B` to unvisited vertices.

**Continue selecting minimum crossing edges:**

* Select `B-C (1)`.
* Select `B-D (4)`.
* Select `D-E (2)`.

The resulting Minimum Spanning Tree is:

```mermaid
graph TD
    A ---|2| B
    B ---|1| C
    B ---|4| D
    D ---|2| E
```

Total weight:

\[
2 + 1 + 4 + 2 = 9
\]

The resulting tree connects all five vertices using four edges without creating a cycle.

# 🗁 The Cut Property

Prim's algorithm relies on the **cut property** of minimum spanning trees.

A cut divides the vertices of a graph into two disjoint sets.

The cut property states that a minimum-weight edge crossing a cut is safe to include in some Minimum Spanning Tree.

For Prim's algorithm:

* One set contains the visited vertices.
* The other set contains the unvisited vertices.
* The algorithm selects the minimum-weight edge crossing this cut.

This greedy choice allows the spanning tree to grow without requiring the algorithm to examine every possible spanning tree.

# 🗁 Priority Queue in Prim's Algorithm

A Min-Heap is commonly used to efficiently retrieve the minimum-weight candidate edge.

Each heap entry represents an edge connecting a visited vertex to a potential destination.

```typescript
type WeightedEdge<T> = {
  to: T;
  weight: number;
};

type FrontierEdge<T> = {
  from: T;
  to: T;
  weight: number;
};
```

The heap uses edge weight as its priority:

```typescript
const minHeap = new BinaryHeap<FrontierEdge<string>>(
  (a, b) => a.weight - b.weight
);
```

The minimum-weight edge is always available through `peek()` or `extract()`.

# 🗁 Algorithm Steps

1. Choose an arbitrary starting vertex.
2. Mark the starting vertex as visited.
3. Insert all edges from the starting vertex into a Min-Heap.
4. Extract the minimum-weight edge.
5. If its destination is already visited, discard the edge.
6. Otherwise:
   * Add the edge to the Minimum Spanning Tree.
   * Mark its destination as visited.
   * Insert its outgoing edges to unvisited vertices into the heap.
7. Repeat until all vertices in the connected component have been visited.

For a disconnected graph, restart the process from an unvisited vertex to construct a Minimum Spanning Forest.

# 🗁 TypeScript Implementation

The following implementation uses an adjacency list and the previously introduced `BinaryHeap<T>` implementation.

It supports disconnected graphs by constructing a Minimum Spanning Forest.

```typescript
type WeightedEdge<T> = {
  to: T;
  weight: number;
};

type WeightedGraph<T> = Map<T, WeightedEdge<T>[]>;

type MSTEdge<T> = {
  from: T;
  to: T;
  weight: number;
};

type FrontierEdge<T> = {
  from: T;
  to: T;
  weight: number;
};

type MinimumSpanningForest<T> = {
  edges: MSTEdge<T>[];
  totalWeight: number;
  components: number;
};

function prim<T>(
  graph: WeightedGraph<T>
): MinimumSpanningForest<T> {
  const visited = new Set<T>();
  const mstEdges: MSTEdge<T>[] = [];

  const minHeap = new BinaryHeap<FrontierEdge<T>>(
    (a, b) => a.weight - b.weight
  );

  let totalWeight = 0;
  let components = 0;

  function addFrontierEdges(vertex: T): void {
    for (const edge of graph.get(vertex) ?? []) {
      if (!visited.has(edge.to)) {
        minHeap.insert({
          from: vertex,
          to: edge.to,
          weight: edge.weight
        });
      }
    }
  }

  for (const start of graph.keys()) {
    if (visited.has(start)) {
      continue;
    }

    components++;
    visited.add(start);

    addFrontierEdges(start);

    while (!minHeap.isEmpty()) {
      const edge = minHeap.extract();

      if (edge === undefined) {
        break;
      }

      if (visited.has(edge.to)) {
        continue;
      }

      visited.add(edge.to);

      mstEdges.push({
        from: edge.from,
        to: edge.to,
        weight: edge.weight
      });

      totalWeight += edge.weight;

      addFrontierEdges(edge.to);
    }
  }

  return {
    edges: mstEdges,
    totalWeight,
    components
  };
}
```

# 🗁 Implementation Explanation

**Visited Set**

```typescript
const visited = new Set<T>();
```

Tracks vertices already included in the spanning forest.

It prevents:

* Adding a vertex more than once.
* Creating cycles through previously visited vertices.
* Processing unnecessary candidate edges.

**Min-Heap**

```typescript
const minHeap = new BinaryHeap<FrontierEdge<T>>(
  (a, b) => a.weight - b.weight
);
```

Stores candidate edges ordered by ascending weight.

The edge with the smallest weight is extracted first.

**Adding Frontier Edges**

```typescript
function addFrontierEdges(vertex: T): void {
  for (const edge of graph.get(vertex) ?? []) {
    if (!visited.has(edge.to)) {
      minHeap.insert({
        from: vertex,
        to: edge.to,
        weight: edge.weight
      });
    }
  }
}
```

Adds edges from a visited vertex to unvisited neighbors.

Edges leading to already visited vertices are excluded because they cannot expand the spanning tree.

**Selecting an Edge**

```typescript
const edge = minHeap.extract();

if (edge === undefined) {
  break;
}

if (visited.has(edge.to)) {
  continue;
}
```

Extracts the cheapest candidate edge.

An edge may become obsolete after another edge visits its destination. Such an edge is discarded.

**Building the Spanning Forest**

```typescript
visited.add(edge.to);

mstEdges.push({
  from: edge.from,
  to: edge.to,
  weight: edge.weight
});

totalWeight += edge.weight;
```

Accepts the edge, visits its destination, and updates the total weight.

**Handling Disconnected Graphs**

```typescript
for (const start of graph.keys()) {
  if (visited.has(start)) {
    continue;
  }

  components++;
  visited.add(start);

  addFrontierEdges(start);
}
```

Every unvisited vertex starts a new component.

The algorithm therefore handles:

* Connected graphs.
* Disconnected graphs.
* Isolated vertices.
* Multiple connected components.

For a connected graph, the result is an MST. For a disconnected graph, it is a Minimum Spanning Forest.

# 🗁 Graph Construction Example

The graph must represent undirected edges in both adjacency directions.

```typescript
const graph: WeightedGraph<string> = new Map([
  ["A", [
    { to: "B", weight: 2 },
    { to: "C", weight: 3 }
  ]],

  ["B", [
    { to: "A", weight: 2 },
    { to: "C", weight: 1 },
    { to: "D", weight: 4 }
  ]],

  ["C", [
    { to: "A", weight: 3 },
    { to: "B", weight: 1 },
    { to: "D", weight: 5 },
    { to: "E", weight: 6 }
  ]],

  ["D", [
    { to: "B", weight: 4 },
    { to: "C", weight: 5 },
    { to: "E", weight: 2 }
  ]],

  ["E", [
    { to: "C", weight: 6 },
    { to: "D", weight: 2 }
  ]]
]);

const result = prim(graph);

console.log(result);
```

Expected result:

```typescript
{
  edges: [
    { from: "A", to: "B", weight: 2 },
    { from: "B", to: "C", weight: 1 },
    { from: "B", to: "D", weight: 4 },
    { from: "D", to: "E", weight: 2 }
  ],
  totalWeight: 9,
  components: 1
}
```

The exact order of equal-weight edges may vary, but the resulting forest must have a minimum total weight.

# 🗁 Complexity Analysis

Let:

* \(V\) = Number of vertices.
* \(E\) = Number of edges.

Using an adjacency list and a binary Min-Heap:

| Operation | Complexity |
|---|---:|
| Initialize visited set | \(O(V)\) |
| Insert candidate edges | \(O(E \log E)\) |
| Extract minimum edge | \(O(E \log E)\) |
| Visit vertices | \(O(V)\) |
| Construct spanning forest | \(O((V+E)\log E)\) |

**Time Complexity**

\[
O((V+E)\log E)
\]

For a connected simple graph, this is commonly expressed as:

\[
O(E\log V)
\]

**Space Complexity**

\[
O(V+E)
\]

The visited set and resulting forest require \(O(V)\) space. The lazy Min-Heap can contain up to \(O(E)\) candidate edges.

These bounds include the output forest.

# 🗁 Prim's Algorithm vs. Kruskal's Algorithm

Both algorithms find a Minimum Spanning Tree, but they use different greedy strategies.

| Characteristic | Prim's | Kruskal's |
|---|---|---|
| Strategy | Expands a tree | Selects edges globally |
| Main data structure | Min-Heap | Sorting + DSU |
| Selection | Minimum crossing edge | Minimum available edge |
| Cycle detection | Visited vertices | Disjoint Set Union |
| Graph representation | Adjacency list | Edge list |
| Disconnected graph | Requires restarting | Naturally produces a forest |
| Typical complexity | \(O(E\log V)\) | \(O(E\log E)\) |

**When to Use Prim's Algorithm**

* The graph is represented as an adjacency list.
* The graph is dense or moderately dense.
* You want to grow a spanning tree from a particular starting vertex.
* A priority queue is already available.

**When to Use Kruskal's Algorithm**

* The graph is naturally represented as an edge list.
* The graph is sparse.
* You need to construct a Minimum Spanning Forest.
* Sorting edges and using DSU is convenient.

# 🗁 Important Edge Cases

**Single Vertex**

A graph containing one vertex and no edges has an MST with zero edges and total weight zero.

**Disconnected Graph**

Prim's algorithm must restart from every unvisited component to construct a Minimum Spanning Forest.

**Negative Edge Weights**

Prim's algorithm supports negative edge weights. It does not rely on nonnegative weights, unlike Dijkstra's shortest-path algorithm.

**Equal Edge Weights**

Multiple minimum spanning trees may exist. Different valid edge-selection orders can produce different MSTs with the same total weight.

**Self-Loops**

A self-loop cannot contribute to a spanning tree because it does not connect two distinct vertices.

**Parallel Edges**

Multiple edges between the same pair of vertices are supported. The algorithm can select the minimum-weight edge that safely connects the vertices.

**Directed Graphs**

Prim's algorithm is defined for undirected graphs. A directed graph requires a different problem formulation and algorithm.

# 🗁 Common Mistakes

* Treating Prim's algorithm as a shortest-path algorithm.
* Selecting the globally smallest edge without checking whether it crosses the visited/unvisited cut.
* Forgetting to skip edges whose destination has already been visited.
* Representing an undirected edge in only one adjacency direction.
* Assuming a disconnected graph has one spanning tree.
* Confusing a Minimum Spanning Tree with a shortest-path tree.
* Assuming negative weights invalidate Prim's algorithm.

# 🗁 Prim's Algorithm vs. Shortest-Path Algorithms

Prim's algorithm and Dijkstra's algorithm both use Min-Heaps, but solve different optimization problems.

| Property | Prim's | Dijkstra's |
|---|---|---|
| Goal | Minimize total tree weight | Minimize source-to-vertex distances |
| Selection priority | Edge weight | Cumulative path distance |
| Output | Minimum spanning tree | Shortest-path tree |
| Negative weights | Supported | Not supported |
| Starting vertex | Arbitrary for an MST | Defines the source |

Prim's algorithm chooses an edge based on its individual weight. Dijkstra's algorithm chooses a path based on the cumulative distance from the source.

# 🗁 Practical Applications

Prim's algorithm is useful in problems involving minimum-cost connectivity.

Examples include:

* Designing cost-efficient computer networks.
* Connecting buildings with minimum cable cost.
* Planning electrical distribution networks.
* Designing transportation infrastructure.
* Connecting communication towers.
* Constructing low-cost pipeline networks.
* Building network topologies with minimum total connection cost.

# 🗁 Key Takeaways

* Prim's algorithm is a greedy Minimum Spanning Tree algorithm.
* It works on connected, undirected, weighted graphs.
* It expands a spanning tree one vertex at a time.
* It selects the minimum-weight edge crossing the visited/unvisited cut.
* A Min-Heap efficiently manages candidate edges.
* A visited set prevents cycles.
* Negative edge weights are supported.
* Disconnected graphs require restarting from unvisited vertices to produce a Minimum Spanning Forest.
* Its typical time complexity with an adjacency list and binary heap is \(O(E\log V)\) for connected simple graphs.
* Prim's algorithm minimizes total tree weight, not individual shortest-path distances.
