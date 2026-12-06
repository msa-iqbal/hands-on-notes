# Graph Representation

Graph Representation describes how vertices and edges are stored in memory so that graph algorithms can efficiently access and manipulate them.

A Graph is mathematically represented as:

$$
G=(V,E)
$$

However, algorithms need a concrete data structure to represent its vertices, edges, and relationships.

The most common graph representations are:

* Adjacency Matrix
* Adjacency List
* Edge List
* Incidence Matrix

The appropriate representation depends on graph density, memory constraints, and the operations an algorithm performs.

# 🗁 Adjacency Matrix

An **Adjacency Matrix** is a two-dimensional array used to represent connections between vertices.

For a Graph containing \(V\) vertices, the matrix has \(V \times V\) entries.

For an unweighted graph:

* `matrix[i][j] = 1` means an edge exists from vertex `i` to vertex `j`.
* `matrix[i][j] = 0` means no edge exists.

Consider this undirected Graph:

```mermaid
graph LR
    A((A)) --- B((B))
    A --- C((C))
    B --- D((D))
    C --- D
```

Its adjacency matrix is:

| Vertex | A | B | C | D |
|---|---:|---:|---:|---:|
| A | 0 | 1 | 1 | 0 |
| B | 1 | 0 | 0 | 1 |
| C | 1 | 0 | 0 | 1 |
| D | 0 | 1 | 1 | 0 |

The matrix is symmetric because the Graph is undirected.

# 🗁 Adjacency Matrix Implementation

```typescript
class AdjacencyMatrixGraph {
  private readonly matrix: number[][];

  constructor(
    private readonly vertexCount: number
  ) {
    this.matrix = Array.from(
      { length: vertexCount },
      () => Array(vertexCount).fill(0)
    );
  }

  addEdge(source: number, destination: number): void {
    this.validateVertex(source);
    this.validateVertex(destination);

    this.matrix[source][destination] = 1;
    this.matrix[destination][source] = 1;
  }

  removeEdge(source: number, destination: number): void {
    this.validateVertex(source);
    this.validateVertex(destination);

    this.matrix[source][destination] = 0;
    this.matrix[destination][source] = 0;
  }

  hasEdge(source: number, destination: number): boolean {
    this.validateVertex(source);
    this.validateVertex(destination);

    return this.matrix[source][destination] === 1;
  }

  getNeighbors(vertex: number): number[] {
    this.validateVertex(vertex);

    return this.matrix[vertex]
      .flatMap((connected, index) =>
        connected === 1 ? [index] : []
      );
  }

  private validateVertex(vertex: number): void {
    if (
      !Number.isInteger(vertex) ||
      vertex < 0 ||
      vertex >= this.vertexCount
    ) {
      throw new RangeError("Invalid vertex index");
    }
  }
}
```

Usage:

```typescript
const graph = new AdjacencyMatrixGraph(4);

graph.addEdge(0, 1);
graph.addEdge(0, 2);
graph.addEdge(1, 3);
graph.addEdge(2, 3);

console.log(graph.hasEdge(0, 1));
// true

console.log(graph.getNeighbors(0));
// [1, 2]
```

This implementation represents an undirected, unweighted Graph without parallel edges.

# 🗁 Weighted Adjacency Matrix

For a weighted Graph, matrix entries store edge weights instead of Boolean-like values.

Example:

```mermaid
graph LR
    A((A)) ---|5| B((B))
    A ---|8| C((C))
    B ---|3| D((D))
    C ---|6| D
```

Its matrix can be represented as:

| Vertex | A | B | C | D |
|---|---:|---:|---:|---:|
| A | 0 | 5 | 8 | ∞ |
| B | 5 | 0 | ∞ | 3 |
| C | 8 | ∞ | 0 | 6 |
| D | ∞ | 3 | 6 | 0 |

Here:

* A numerical value represents an edge weight.
* Infinity represents the absence of an edge.
* Zero on the diagonal represents the distance from a vertex to itself.

When zero-weight edges are valid, absence must be represented separately, such as with `null` or positive infinity.

# 🗁 Directed Adjacency Matrix

For a directed Graph, the matrix is generally not symmetric.

An entry at `matrix[i][j]` represents an edge from vertex `i` to vertex `j`.

Example:

```mermaid
graph LR
    A((A)) --> B((B))
    A --> C((C))
    C --> B
    B --> D((D))
```

Its adjacency matrix is:

| Vertex | A | B | C | D |
|---|---:|---:|---:|---:|
| A | 0 | 1 | 1 | 0 |
| B | 0 | 0 | 0 | 1 |
| C | 0 | 1 | 0 | 0 |
| D | 0 | 0 | 0 | 0 |

For a directed Graph:

* Row entries represent outgoing edges.
* Column entries represent incoming edges.

# 🗁 Adjacency List

An **Adjacency List** stores a collection of neighboring vertices for every vertex.

It is commonly implemented using:

* Arrays of arrays.
* Maps containing arrays.
* Maps containing Sets.

Example Graph:

```mermaid
graph LR
    A((A)) --- B((B))
    A --- C((C))
    B --- D((D))
    C --- D
```

Its adjacency list is:

```text
A: B, C
B: A, D
C: A, D
D: B, C
```

An adjacency list stores only existing connections, making it particularly efficient for sparse Graphs.

# 🗁 Adjacency List Implementation

```typescript
class AdjacencyListGraph<T> {
  private readonly adjacencyList =
    new Map<T, Set<T>>();

  addVertex(vertex: T): void {
    if (!this.adjacencyList.has(vertex)) {
      this.adjacencyList.set(vertex, new Set());
    }
  }

  addEdge(source: T, destination: T): void {
    this.addVertex(source);
    this.addVertex(destination);

    this.adjacencyList.get(source)!.add(destination);
    this.adjacencyList.get(destination)!.add(source);
  }

  removeEdge(source: T, destination: T): void {
    this.adjacencyList.get(source)?.delete(destination);
    this.adjacencyList.get(destination)?.delete(source);
  }

  removeVertex(vertex: T): void {
    if (!this.adjacencyList.has(vertex)) {
      return;
    }

    for (const neighbors of this.adjacencyList.values()) {
      neighbors.delete(vertex);
    }

    this.adjacencyList.delete(vertex);
  }

  hasVertex(vertex: T): boolean {
    return this.adjacencyList.has(vertex);
  }

  hasEdge(source: T, destination: T): boolean {
    return (
      this.adjacencyList.get(source)?.has(destination) ?? false
    );
  }

  getNeighbors(vertex: T): T[] {
    return [
      ...(this.adjacencyList.get(vertex) ?? [])
    ];
  }

  getVertices(): T[] {
    return [...this.adjacencyList.keys()];
  }
}
```

Usage:

```typescript
const graph = new AdjacencyListGraph<string>();

graph.addEdge("A", "B");
graph.addEdge("A", "C");
graph.addEdge("B", "D");
graph.addEdge("C", "D");

console.log(graph.getNeighbors("A"));
// ["B", "C"]

console.log(graph.getVertices());
// ["A", "B", "C", "D"]

console.log(graph.hasEdge("A", "B"));
// true
```

This implementation represents an undirected, unweighted Graph without parallel edges.

# 🗁 Directed Adjacency List

For a directed Graph, each vertex stores only its outgoing neighbors.

Example:

```mermaid
graph LR
    A((A)) --> B((B))
    A --> C((C))
    C --> B
    B --> D((D))
```

Adjacency list:

```text
A: B, C
B: D
C: B
D:
```

TypeScript implementation:

```typescript
class DirectedAdjacencyList<T> {
  private readonly adjacencyList =
    new Map<T, Set<T>>();

  addVertex(vertex: T): void {
    if (!this.adjacencyList.has(vertex)) {
      this.adjacencyList.set(vertex, new Set());
    }
  }

  addEdge(source: T, destination: T): void {
    this.addVertex(source);
    this.addVertex(destination);

    this.adjacencyList.get(source)!.add(destination);
  }

  getOutNeighbors(vertex: T): T[] {
    return [
      ...(this.adjacencyList.get(vertex) ?? [])
    ];
  }

  getInNeighbors(vertex: T): T[] {
    const incoming: T[] = [];

    for (const [current, neighbors] of this.adjacencyList) {
      if (neighbors.has(vertex)) {
        incoming.push(current);
      }
    }

    return incoming;
  }

  hasEdge(source: T, destination: T): boolean {
    return (
      this.adjacencyList.get(source)?.has(destination) ?? false
    );
  }
}
```

Notice that `getInNeighbors()` scans the entire adjacency list. If frequent incoming-neighbor queries are required, a separate reverse adjacency list can be maintained.

# 🗁 Weighted Adjacency List

A weighted adjacency list stores both the destination vertex and the corresponding edge weight.

A common representation is:

```typescript
type WeightedEdge<T> = {
  to: T;
  weight: number;
};

type WeightedAdjacencyList<T> =
  Map<T, WeightedEdge<T>[]>;
```

Example:

```typescript
const weightedGraph: WeightedAdjacencyList<string> =
  new Map([
    [
      "A",
      [
        { to: "B", weight: 5 },
        { to: "C", weight: 8 }
      ]
    ],
    [
      "B",
      [
        { to: "A", weight: 5 },
        { to: "D", weight: 3 }
      ]
    ],
    [
      "C",
      [
        { to: "A", weight: 8 },
        { to: "D", weight: 6 }
      ]
    ],
    [
      "D",
      [
        { to: "B", weight: 3 },
        { to: "C", weight: 6 }
      ]
    ]
  ]);
```

This structure supports multiple edges if the implementation allows duplicate destinations in the neighbor arrays.

# 🗁 Edge List

An **Edge List** stores a Graph as a collection of edges.

Each edge contains its source and destination vertices.

For an unweighted Graph:

```typescript
type Edge<T> = {
  source: T;
  destination: T;
};

const edges: Edge<string>[] = [
  { source: "A", destination: "B" },
  { source: "A", destination: "C" },
  { source: "B", destination: "D" },
  { source: "C", destination: "D" }
];
```

For a weighted Graph:

```typescript
type WeightedEdgeRecord<T> = {
  source: T;
  destination: T;
  weight: number;
};

const weightedEdges: WeightedEdgeRecord<string>[] = [
  { source: "A", destination: "B", weight: 5 },
  { source: "A", destination: "C", weight: 8 },
  { source: "B", destination: "D", weight: 3 },
  { source: "C", destination: "D", weight: 6 }
];
```

An edge list is useful when algorithms process edges directly.

Examples include:

* Kruskal's Minimum Spanning Tree algorithm.
* Bellman-Ford shortest-path algorithm.
* Edge sorting and filtering operations.

An edge list does not provide efficient direct neighbor lookup unless additional indexing is maintained.

# 🗁 Incidence Matrix

An **Incidence Matrix** represents relationships between vertices and edges.

For a Graph with \(V\) vertices and \(E\) edges, the matrix has:

$$
V \times E
$$

entries.

For an undirected Graph:

* `1` indicates that a vertex is incident to an edge.
* `0` indicates that it is not incident to that edge.

Consider:

```mermaid
graph LR
    A((A)) ---|e1| B((B))
    A ---|e2| C((C))
    B ---|e3| C
```

The incidence matrix is:

| Vertex | e1 | e2 | e3 |
|---|---:|---:|---:|
| A | 1 | 1 | 0 |
| B | 1 | 0 | 1 |
| C | 0 | 1 | 1 |

For directed Graphs, a common convention uses:

* `-1` for the source vertex.
* `+1` for the destination vertex.
* `0` for unrelated vertices.

The sign convention can vary by application.

Incidence matrices are more common in mathematical graph theory, network flow, and linear algebra applications than in everyday graph traversal implementations.

# 🗁 Graph Representation Complexity

Let:

* \(V\) represent the number of vertices.
* \(E\) represent the number of edges.

| Operation | Adjacency Matrix | Adjacency List | Edge List |
|---|---:|---:|---:|
| Space | \(O(V^2)\) | \(O(V+E)\) | \(O(E)\) |
| Add Edge | \(O(1)\) | \(O(1)\) average | \(O(1)\) |
| Check Edge | \(O(1)\) | \(O(deg(v))\) | \(O(E)\) |
| Get Neighbors | \(O(V)\) | \(O(deg(v))\) | \(O(E)\) |
| Remove Edge | \(O(1)\) | \(O(deg(v))\) | \(O(E)\) |
| Iterate All Edges | \(O(V^2)\) | \(O(V+E)\) | \(O(E)\) |

These complexities assume:

* An adjacency list uses a Set for each vertex's neighbors.
* An edge list uses an unsorted array.
* Edge-list insertion appends to the array.
* The graph is represented without duplicate edges unless stated otherwise.
* `deg(v)` represents the number of neighbors examined for the relevant vertex.

For an undirected graph, the adjacency list stores each edge twice, once for each endpoint. For a directed graph, each edge is stored once in the source vertex's outgoing list.

# 🗁 Choosing a Graph Representation

| Requirement | Recommended Representation |
|---|---|
| Fast edge existence checks | Adjacency Matrix |
| Efficient neighbor traversal | Adjacency List |
| Sparse Graph | Adjacency List |
| Dense Graph | Adjacency Matrix |
| Edge sorting and processing | Edge List |
| Minimum Spanning Tree with Kruskal | Edge List |
| Mathematical incidence analysis | Incidence Matrix |
| Weighted shortest-path algorithms | Weighted Adjacency List |

The choice should be based on the operations performed most frequently rather than on a single universal preference.

# 🗁 Graph Representation Comparison

```mermaid
flowchart TD
    A["Choose Graph Representation"] --> B{"What operation is most important?"}

    B -->|"Fast edge lookup"| C["Adjacency Matrix"]
    B -->|"Neighbor traversal"| D["Adjacency List"]
    B -->|"Process and sort edges"| E["Edge List"]
    B -->|"Vertex-edge relationships"| F["Incidence Matrix"]

    C --> G["O(1) edge lookup"]
    D --> H["O(V + E) storage"]
    E --> I["O(E) storage"]
    F --> J["V × E matrix"]
```

# 🗁 Practical Considerations

**Vertex Identification**

If vertices are represented by strings or objects, a Map can associate each vertex with its adjacency information.

For integer-indexed vertices, arrays can provide simpler and faster access.

**Duplicate Edges**

The data structure determines whether duplicate edges are possible.

* Set-based adjacency lists prevent duplicate neighbors.
* Array-based adjacency lists can allow duplicate neighbors.
* Adjacency matrices typically represent one connection per ordered vertex pair.
* Edge lists can contain repeated edge records.

**Self-Loops**

A self-loop connects a vertex to itself.

Whether self-loops are supported depends on the graph model and implementation.

**Dynamic Graphs**

A dynamic Graph supports modifications while the program runs.

Typical operations include:

* Adding vertices.
* Removing vertices.
* Adding edges.
* Removing edges.
* Updating edge weights.

Adjacency lists are often suitable for dynamic sparse Graphs.

**Memory Usage**

An adjacency matrix reserves space for every possible vertex pair, even when most pairs have no connection.

An adjacency list stores only existing edges, making it preferable for many large sparse Graphs.

# 🗁 Summary

Graph Representation determines how graph data is stored and accessed.

The four principal representations are:

* **Adjacency Matrix:** A two-dimensional structure with efficient edge lookup.
* **Adjacency List:** A neighbor collection for each vertex, efficient for traversal.
* **Edge List:** A collection of edge records, useful for edge-oriented algorithms.
* **Incidence Matrix:** A vertex-to-edge relationship matrix, useful in mathematical applications.

Understanding their memory requirements and operation complexities is essential before implementing BFS, DFS, shortest-path algorithms, and minimum spanning tree algorithms.
