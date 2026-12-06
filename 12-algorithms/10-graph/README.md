# Graph

A **Graph** is a non-linear data structure consisting of a collection of vertices (nodes) and edges (connections) that represent relationships between entities.

Graphs are used to model interconnected systems where elements can have complex relationships with one another.

Unlike arrays, linked lists, and trees, graphs do not necessarily follow a hierarchical structure.

They can represent networks, dependencies, routes, relationships, and many other real-world systems.

# 🗁 What Is a Graph?

A Graph is formally represented as:

\[
G = (V, E)
\]

Where:

* \(G\) represents the Graph.
* \(V\) represents the set of vertices.
* \(E\) represents the set of edges connecting vertices.

Consider this example:

```mermaid
graph LR
    A((A)) --- B((B))
    A --- C((C))
    B --- D((D))
    C --- D
    D --- E((E))
```

In this Graph:

* A, B, C, D, and E are vertices.
* The connections between them are edges.
* Vertices represent entities.
* Edges represent relationships between entities.

# 🗁 Real-World Graph Applications

Graphs are used in many software systems.

**Social Networks**

Users represent vertices, while friendships or following relationships represent edges.

```mermaid
graph LR
    A["User A"] --- B["User B"]
    A --- C["User C"]
    B --- D["User D"]
    C --- D
```

**Computer Networks**

Computers, routers, and switches can be represented as vertices, while network connections are represented as edges.

**Navigation Systems**

Locations represent vertices, and roads or transportation routes represent edges.

**Web Search Engines**

Web pages represent vertices, and hyperlinks represent directed edges.

**Dependency Management**

Software packages represent vertices, and dependency relationships represent directed edges.

**Recommendation Systems**

Users, products, and their relationships can be modeled using specialized graphs.

# 🗁 Graph Terminology

Understanding graph terminology is essential before studying graph algorithms.

**Vertex (Node)**

A vertex represents an individual entity in a Graph.

Example:

```text
A, B, C, D
```

**Edge**

An edge represents a connection between two vertices.

Example:

```text
A --- B
```

**Adjacent Vertices**

Two vertices are adjacent if an edge directly connects them.

**Degree**

The degree of a vertex in an undirected Graph is the number of edges incident to that vertex.

For directed Graphs, degree is divided into:

* In-degree: Number of incoming edges.
* Out-degree: Number of outgoing edges.

**Path**

A path is a sequence of vertices connected through edges.

Example:

```text
A → B → D → E
```

**Cycle**

A cycle is a path that starts and ends at the same vertex without repeating intermediate vertices.

**Connected Graph**

An undirected Graph is connected if every vertex can be reached from every other vertex.

**Component**

A connected component is a maximal connected subgraph of an undirected Graph.

**Weight**

A weight is a numerical value associated with an edge, representing distance, cost, time, or another measurement.

# 🗁 Types of Graphs

Graphs can be classified according to their edge direction, weights, connectivity, and structure.

**Undirected Graph**

An undirected Graph has edges without a specified direction.

If A is connected to B, the connection can be traversed in both directions.

```mermaid
graph LR
    A((A)) --- B((B))
    A --- C((C))
    B --- D((D))
    C --- D
```

**Directed Graph**

A directed Graph, also called a Digraph, has edges with specified directions.

```mermaid
graph LR
    A((A)) --> B((B))
    A --> C((C))
    B --> D((D))
    C --> D
```

A directed edge from A to B does not automatically imply an edge from B to A.

**Weighted Graph**

A weighted Graph assigns numerical values to edges.

```mermaid
graph LR
    A((A)) -->|5| B((B))
    A -->|2| C((C))
    B -->|3| D((D))
    C -->|4| D
```

Weights can represent distance, travel time, monetary cost, or other quantities.

**Unweighted Graph**

An unweighted Graph treats every edge equally, without an explicit weight.

**Connected Graph**

An undirected Graph is connected when every vertex is reachable from every other vertex.

**Disconnected Graph**

A disconnected Graph contains at least two separate connected components.

```mermaid
graph LR
    A((A)) --- B((B))
    B --- C((C))
    D((D)) --- E((E))
```

**Cyclic Graph**

A cyclic Graph contains at least one cycle.

**Acyclic Graph**

An acyclic Graph contains no cycles.

A directed acyclic graph is commonly called a DAG.

**Complete Graph**

A simple undirected Graph is complete when every pair of distinct vertices is connected by an edge.

For a complete undirected Graph with \(V\) vertices, the number of edges is:

\[
E = \frac{V(V-1)}{2}
\]

**Bipartite Graph**

A bipartite Graph can have its vertices divided into two disjoint sets such that every edge connects vertices from different sets.

```mermaid
graph LR
    subgraph Left["Set A"]
        A((A))
        B((B))
        C((C))
    end

    subgraph Right["Set B"]
        X((X))
        Y((Y))
    end

    A --- X
    A --- Y
    B --- X
    C --- Y
```

# 🗁 Graph vs Tree

A Tree is a special type of Graph.

A tree is an undirected, connected, acyclic Graph.

| Feature | Graph | Tree |
|---|---|---|
| Structure | General network | Hierarchical or connected acyclic structure |
| Cycles | May contain cycles | Cannot contain cycles |
| Connectivity | May be disconnected | Always connected |
| Number of edges | Varies | V - 1 |
| Multiple paths | Possible | Exactly one simple path between any two vertices |
| Direction | Directed or undirected | Commonly undirected |
| Root | Not required | Root may be designated |

Every tree is a graph, but not every graph is a tree.

# 🗁 Graph Representation

A Graph must be stored in a suitable data structure before algorithms can operate on it.

The most common representations are:

* Adjacency Matrix.
* Adjacency List.
* Edge List.

Each representation has different memory and performance characteristics.

The following sections of this curriculum explore these representations in detail.

# 🗁 Graph Traversal

Graph traversal is the process of visiting vertices in a systematic way.

Two fundamental traversal algorithms are:

**Breadth-First Search (BFS)**

BFS explores vertices level by level, typically using a Queue.

**Depth-First Search (DFS)**

DFS explores as far as possible along a path before backtracking, typically using recursion or a Stack.

```mermaid
flowchart TD
    A["Graph Traversal"] --> B["Breadth-First Search"]
    A --> C["Depth-First Search"]
    B --> D["Queue"]
    C --> E["Stack or Recursion"]
```

Both algorithms are foundational techniques for solving graph problems.

# 🗁 Graph Algorithms

Graph algorithms solve problems involving connectivity, paths, ordering, and optimization.

Important algorithms include:

| Algorithm | Purpose |
|---|---|
| BFS | Explore a Graph level by level |
| DFS | Explore a Graph depth-first |
| Topological Sort | Order vertices in a DAG |
| Dijkstra | Find shortest paths with non-negative edge weights |
| Bellman-Ford | Find shortest paths with negative edges and detect reachable negative cycles |
| Floyd-Warshall | Find shortest paths between all vertex pairs |
| Kruskal | Construct a minimum spanning tree |
| Prim | Construct a minimum spanning tree |
| Union-Find | Track connected components efficiently |

These algorithms are covered in subsequent documents.

# 🗁 Graph Complexity Fundamentals

Graph algorithms are commonly analyzed using:

* \(V\): Number of vertices.
* \(E\): Number of edges.

For adjacency-list-based representations:

| Operation | Typical Complexity |
|---|---|
| Iterate through all vertices | O(V) |
| Iterate through all edges | O(V + E) |
| BFS | O(V + E) |
| DFS | O(V + E) |
| Store Graph | O(V + E) |

For adjacency matrices:

| Operation | Complexity |
|---|---|
| Check whether an edge exists | O(1) |
| Iterate over neighbors of a vertex | O(V) |
| Store Graph | O(V²) |

The choice of representation significantly affects algorithm performance.

# 🗁 Graph Problem-Solving Workflow

A systematic approach helps identify the correct graph algorithm.

```mermaid
flowchart TD
    A["Understand the Problem"] --> B["Identify Vertices and Edges"]
    B --> C["Determine Directed or Undirected"]
    C --> D["Determine Weighted or Unweighted"]
    D --> E["Choose Graph Representation"]
    E --> F["Identify Required Operation"]
    F --> G["Select Graph Algorithm"]
    G --> H["Analyze Time and Space Complexity"]
    H --> I["Implement and Test"]
```

Before implementing a Graph solution, identify:

* What represents a vertex?
* What represents an edge?
* Are edges directed?
* Do edges have weights?
* Can the Graph contain cycles?
* Is the Graph connected?
* Are duplicate edges allowed?
* Are self-loops allowed?
* Does the problem require traversal, connectivity, shortest paths, or optimization?

# 🗁 TypeScript Graph Example

A simple adjacency-list representation can be implemented using a Map.

```typescript
class Graph {
  private readonly adjacencyList =
    new Map<string, string[]>();

  addVertex(vertex: string): void {
    if (!this.adjacencyList.has(vertex)) {
      this.adjacencyList.set(vertex, []);
    }
  }

  addEdge(
    source: string,
    destination: string
  ): void {
    this.addVertex(source);
    this.addVertex(destination);

    this.adjacencyList.get(source)!.push(destination);
    this.adjacencyList.get(destination)!.push(source);
  }

  getNeighbors(vertex: string): string[] {
    return [
      ...(this.adjacencyList.get(vertex) ?? [])
    ];
  }

  getVertices(): string[] {
    return [...this.adjacencyList.keys()];
  }
}
```

Usage:

```typescript
const graph = new Graph();

graph.addEdge("A", "B");
graph.addEdge("A", "C");
graph.addEdge("B", "D");
graph.addEdge("C", "D");

console.log(graph.getVertices());
// ["A", "B", "C", "D"]

console.log(graph.getNeighbors("A"));
// ["B", "C"]
```

This implementation represents an undirected Graph.

For directed Graphs, the reverse edge must not be inserted automatically.

This introductory implementation also allows duplicate edges. More advanced implementations can use Sets or additional validation to prevent duplicates.

# 🗁 Graph Learning Roadmap

The Graph section follows this progression:

| Order | Topic | Learning Objective |
|---|---|---|
| Fundamentals | Graph concepts | Understand Graph terminology and types |
| Representation | Adjacency List, Matrix, Edge List | Store Graphs efficiently |
| BFS | Breadth-First Search | Perform level-order traversal |
| DFS | Depth-First Search | Explore paths and components |
| Topological Sort | DAG ordering | Resolve dependency relationships |
| Shortest Path | Path optimization | Understand shortest-path techniques |
| Dijkstra | Non-negative shortest paths | Use a Priority Queue |
| Bellman-Ford | Negative edge weights | Detect negative cycles |
| Floyd-Warshall | All-pairs shortest paths | Use dynamic programming |
| Minimum Spanning Tree | Network optimization | Connect vertices with minimum total weight |
| Kruskal | Edge-based MST | Use sorting and Union-Find |
| Prim | Vertex-based MST | Use a Priority Queue |
| Union-Find | Disjoint sets | Track connected components |
| Graph Problems | Problem-solving patterns | Apply graph algorithms to practical problems |

# 🗁 Summary

A Graph is a non-linear data structure that represents relationships between entities through vertices and edges.

Important concepts include:

* Vertices and edges.
* Directed and undirected Graphs.
* Weighted and unweighted Graphs.
* Connected and disconnected Graphs.
* Cyclic and acyclic Graphs.
* Graph representations.
* BFS and DFS traversal.
* Shortest-path algorithms.
* Minimum spanning trees.
* Union-Find.

Graphs are fundamental to networking, navigation, social platforms, dependency management, distributed systems, and many other areas of computer science.

Understanding their structure and representation is the foundation for learning advanced graph algorithms.
