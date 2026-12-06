# Graph Fundamentals

Graph Fundamentals cover the mathematical concepts, structural properties, classifications, and terminology required to understand graph-based algorithms.

A Graph consists of vertices and edges that describe relationships between entities. Understanding these relationships is essential for solving problems involving connectivity, traversal, routing, dependencies, and optimization.

# 🗁 Graph Definition

A Graph is mathematically represented as:

$$
G = (V,E)
$$

Where:

* \(G\) is the Graph.
* \(V\) is the set of vertices.
* \(E\) is the set of edges.

For example:

```mermaid id="6m4n8z"
graph LR
    A((A)) --- B((B))
    A --- C((C))
    B --- D((D))
    C --- D
    D --- E((E))
```

The vertex set is:

$$
V = \{A,B,C,D,E\}
$$

The edge set is:

$$
E = \{
(A,B),(A,C),(B,D),(C,D),(D,E)
\}
$$

This is an undirected Graph because its edges do not have directions.

# 🗁 Vertices

A **Vertex** (plural: vertices) represents an individual entity in a Graph.

Vertices are also commonly called nodes.

Examples:

* A person in a social network.
* A computer in a network.
* A city in a navigation system.
* A web page in a search engine.
* A task in a dependency graph.

A Graph can contain any number of vertices, including zero.

The number of vertices is represented by:

$$
|V| = V
$$

For example:

```text id="4n89lp"
Vertices = {A, B, C, D}

Number of vertices = 4
```

# 🗁 Edges

An **Edge** represents a relationship or connection between two vertices.

For an undirected Graph, an edge is an unordered pair:

$$
(A,B) = (B,A)
$$

For a directed Graph, an edge is an ordered pair:

$$
(A,B) \neq (B,A)
$$

Example:

```mermaid id="k1n8fu"
graph LR
    A((A)) --- B((B))
    C((C)) --> D((D))
```

The first connection is undirected, while the second has a direction.

The total number of edges is represented by:

$$
|E| = E
$$

# 🗁 Adjacent Vertices

Two vertices are **Adjacent** if an edge directly connects them.

Example:

```mermaid id="aq6f1y"
graph LR
    A((A)) --- B((B))
    A --- C((C))
    B --- D((D))
    C --- E((E))
```

In this Graph:

* A is adjacent to B and C.
* B is adjacent to A and D.
* C is adjacent to A and E.
* D is adjacent only to B.
* E is adjacent only to C.

Adjacency is an important concept in graph traversal.

# 🗁 Neighbor Vertices

The neighbors of a vertex are the vertices directly connected to it.

For an undirected Graph, adjacency is symmetric.

For a directed Graph, neighbors are usually distinguished by direction:

* Out-neighbors: Vertices reached by outgoing edges.
* In-neighbors: Vertices with incoming edges from the current vertex.

Example:

```mermaid id="r84j0z"
graph LR
    A((A)) --> B((B))
    C((C)) --> A
    A --> D((D))
```

For vertex A:

* Out-neighbors: B and D.
* In-neighbor: C.

# 🗁 Degree of a Vertex

The **Degree** of a vertex in an undirected Graph is the number of edges incident to that vertex.

It is represented as:

$$
deg(v)
$$

Example:

```mermaid id="7q8b0u"
graph LR
    A((A)) --- B((B))
    A --- C((C))
    A --- D((D))
    B --- E((E))
```

The degrees are:

| Vertex | Degree |
|---|---:|
| A | 3 |
| B | 2 |
| C | 1 |
| D | 1 |
| E | 1 |

A self-loop contributes two to the degree of a vertex in an undirected Graph.

# 🗁 In-Degree

The **In-Degree** of a vertex in a directed Graph is the number of edges entering that vertex.

It is represented as:

$$
indeg(v)
$$

Example:

```mermaid id="h0sk8f"
graph LR
    A((A)) --> C((C))
    B((B)) --> C
    D((D)) --> C
```

The in-degree of C is:

$$
indeg(C)=3
$$

# 🗁 Out-Degree

The **Out-Degree** of a vertex in a directed Graph is the number of edges leaving that vertex.

It is represented as:

$$
outdeg(v)
$$

Example:

```mermaid id="x7v3m9"
graph LR
    A((A)) --> B((B))
    A --> C((C))
    A --> D((D))
```

The out-degree of A is:

$$
outdeg(A)=3
$$

# 🗁 Handshaking Lemma

The Handshaking Lemma states that the sum of the degrees of all vertices in an undirected Graph equals twice the number of edges.

$$
\sum_{v \in V} deg(v) = 2|E|
$$

Every undirected edge contributes one degree to each of its two endpoints.

Example:

```mermaid id="0l4c1w"
graph LR
    A((A)) --- B((B))
    A --- C((C))
    B --- C
```

The degrees are:

$$
deg(A)=2
$$

$$
deg(B)=2
$$

$$
deg(C)=2
$$

Therefore:

$$
2+2+2=6
$$

There are three edges:

$$
2|E|=2 \times 3=6
$$

The equality holds.

For a directed Graph, the corresponding identities are:

$$
\sum_{v \in V} indeg(v)=|E|
$$

$$
\sum_{v \in V} outdeg(v)=|E|
$$

# 🗁 Paths

A **Path** is a sequence of vertices where consecutive vertices are connected by edges.

Example:

```mermaid id="q2g4xv"
graph LR
    A((A)) --- B((B))
    B --- C((C))
    C --- D((D))
    A --- E((E))
    E --- D
```

Possible paths from A to D include:

```text id="4j5a9z"
A → B → C → D
A → E → D
```

A simple path does not repeat vertices.

A path's length is generally measured by its number of edges.

For weighted Graphs, the path weight is the sum of its edge weights.

# 🗁 Walk

A **Walk** is a sequence of vertices connected by edges in which vertices and edges may be repeated.

Example:

```text id="x7x5m1"
A → B → C → B → D
```

The vertex B is visited twice.

Every path is a walk, but not every walk is a path.

# 🗁 Trail

A **Trail** is a walk that does not repeat edges.

Vertices may be repeated, but each edge can appear only once.

Example:

```text id="x8r2a3"
A → B → C → A → D
```

This is a trail if the edges used are distinct.

# 🗁 Cycle

A **Cycle** is a closed path that starts and ends at the same vertex.

Example:

```mermaid id="n5p2lz"
graph LR
    A((A)) --- B((B))
    B --- C((C))
    C --- A
    C --- D((D))
```

The sequence:

```text id="x4g1qr"
A → B → C → A
```

forms a cycle.

A simple cycle does not repeat vertices except for the starting and ending vertex.

# 🗁 Connectivity

Connectivity describes whether vertices can reach one another.

**Connected Undirected Graph**

An undirected Graph is connected if every pair of vertices has a path between them.

```mermaid id="o4u5lm"
graph LR
    A((A)) --- B((B))
    B --- C((C))
    C --- D((D))
    D --- A
```

**Disconnected Undirected Graph**

A disconnected Graph contains vertices that cannot reach some other vertices.

```mermaid id="3d8z4y"
graph LR
    A((A)) --- B((B))
    B --- C((C))
    D((D)) --- E((E))
```

# 🗁 Connected Components

A **Connected Component** is a maximal connected subgraph of an undirected Graph.

A disconnected Graph may contain multiple connected components.

Example:

```mermaid id="f8m4wz"
graph TD
    subgraph Component1["Component 1"]
        A((A)) --- B((B))
        B --- C((C))
    end

    subgraph Component2["Component 2"]
        D((D)) --- E((E))
    end

    subgraph Component3["Component 3"]
        F((F))
    end
```

This Graph contains three connected components:

* Component 1: A, B, C.
* Component 2: D, E.
* Component 3: F.

Connected components are commonly identified using BFS or DFS.

# 🗁 Strong Connectivity

In a directed Graph, a vertex can reach another vertex by following the direction of edges.

A directed Graph is **Strongly Connected** if every vertex can reach every other vertex.

Example:

```mermaid id="g5c2zd"
graph LR
    A((A)) --> B((B))
    B --> C((C))
    C --> A
```

Every vertex can reach the other vertices.

A **Strongly Connected Component (SCC)** is a maximal strongly connected subgraph.

Strong connectivity is important in dependency analysis, communication networks, and directed graph algorithms.

# 🗁 Weak Connectivity

A directed Graph is **Weakly Connected** if it becomes connected after ignoring the directions of its edges.

Example:

```mermaid id="u1v7df"
graph LR
    A((A)) --> B((B))
    C((C)) --> B
    C --> D((D))
```

Ignoring the directions, all vertices belong to one connected component.

However, the Graph is not strongly connected because not every vertex can reach every other vertex following edge directions.

# 🗁 Graph Density

Graph density measures how many edges exist compared with the maximum possible number of edges.

For a simple undirected Graph with \(V\) vertices:

$$
D=\frac{2E}{V(V-1)}
$$

For a simple directed Graph without self-loops:

$$
D=\frac{E}{V(V-1)}
$$

The density ranges from zero to one when the corresponding Graph has enough vertices for the formula to be defined.

* A sparse Graph has relatively few edges.
* A dense Graph has relatively many edges.

Graph density can help determine whether an adjacency list or adjacency matrix is more suitable.

# 🗁 Simple Graph

A **Simple Graph** is an undirected Graph that contains:

* No self-loops.
* No multiple edges between the same pair of vertices.

Example:

```mermaid id="5u6j1q"
graph LR
    A((A)) --- B((B))
    A --- C((C))
    B --- D((D))
```

Simple Graphs are common in introductory graph algorithms.

# 🗁 Multigraph

A **Multigraph** permits multiple edges between the same pair of vertices.

Depending on the formal convention being used, a multigraph may or may not permit self-loops.

Example:

```mermaid id="8s4f1w"
graph LR
    A((A)) ---|Route 1| B((B))
    A ---|Route 2| B
    B --- C((C))
```

This is useful when multiple relationships exist between the same entities.

For example, two cities may have multiple transportation routes.

# 🗁 Pseudograph

A **Pseudograph** permits self-loops and may also permit multiple edges between the same pair of vertices.

A self-loop connects a vertex to itself.

```mermaid id="5j7k2m"
graph LR
    A((A)) --> A
    A --- B((B))
    B --- C((C))
```

The exact distinction between multigraphs and pseudographs can vary between mathematical conventions.

# 🗁 Complete Graph

A **Complete Graph** is a simple undirected Graph in which every pair of distinct vertices is connected by an edge.

It is commonly represented as:

$$
K_n
$$

The number of edges is:

$$
E=\frac{n(n-1)}{2}
$$

For example, a complete Graph with four vertices contains:

$$
E=\frac{4(4-1)}{2}=6
$$

```mermaid id="t5j2xn"
graph LR
    A((A)) --- B((B))
    A --- C((C))
    A --- D((D))
    B --- C
    B --- D
    C --- D
```

# 🗁 Bipartite Graph

A **Bipartite Graph** is a Graph whose vertices can be divided into two disjoint sets such that every edge connects vertices belonging to different sets.

There must be no edge connecting two vertices within the same set.

Example:

```mermaid id="s7g1mh"
graph LR
    subgraph Users
        U1((User 1))
        U2((User 2))
        U3((User 3))
    end

    subgraph Products
        P1((Product 1))
        P2((Product 2))
    end

    U1 --- P1
    U1 --- P2
    U2 --- P1
    U3 --- P2
```

Bipartite Graphs are useful in:

* Job assignment.
* Matching problems.
* Recommendation systems.
* Resource allocation.

An undirected Graph is bipartite if and only if it contains no odd-length cycle.

# 🗁 Directed Acyclic Graph

A **Directed Acyclic Graph (DAG)** is a directed Graph that contains no directed cycles.

Example:

```mermaid id="e4f6p9"
graph LR
    A((A)) --> B((B))
    A --> C((C))
    B --> D((D))
    C --> D
    D --> E((E))
```

DAGs are commonly used for:

* Task scheduling.
* Build systems.
* Package dependencies.
* Workflow execution.
* Course prerequisite relationships.

A DAG always has at least one topological ordering when it is finite.

# 🗁 Weighted Graph

A **Weighted Graph** assigns a numerical value to each edge.

Example:

```mermaid id="v5k2rz"
graph LR
    A((A)) ---|10| B((B))
    A ---|5| C((C))
    B ---|3| D((D))
    C ---|7| D
```

Weights may represent:

* Distance.
* Travel time.
* Network latency.
* Financial cost.
* Connection strength.

A weighted Graph may contain positive, zero, or negative weights, depending on the application.

The meaning and constraints of the weights determine which algorithms are appropriate.

# 🗁 Unweighted Graph

An **Unweighted Graph** does not assign explicit numerical weights to its edges.

Every edge is treated equally for algorithms that measure path length by the number of edges.

For an unweighted Graph, BFS can find shortest paths measured by edge count.

# 🗁 Sparse Graph

A **Sparse Graph** contains relatively few edges compared with the maximum possible number.

For example:

```mermaid id="v3b7w2"
graph LR
    A((A)) --- B((B))
    B --- C((C))
    C --- D((D))
    D --- E((E))
```

Sparse Graphs commonly occur in:

* Road networks.
* Dependency graphs.
* Large social networks.
* Communication networks.

Adjacency lists are generally memory-efficient for sparse Graphs.

# 🗁 Dense Graph

A **Dense Graph** contains a relatively large number of edges.

Example:

```mermaid id="h2q6vx"
graph LR
    A((A)) --- B((B))
    A --- C((C))
    A --- D((D))
    B --- C
    B --- D
    C --- D
```

Adjacency matrices can be useful for dense Graphs because edge-existence checks take constant time.

# 🗁 Tree as a Graph

A Tree is a connected, undirected, acyclic Graph.

For a tree with \(V\) vertices:

$$
E=V-1
$$

Other important properties include:

* There is exactly one simple path between every pair of vertices.
* Removing any edge disconnects the tree.
* Adding any new edge creates a cycle.
* Every tree with at least two vertices has at least two leaves.

These properties are useful in spanning-tree algorithms and connectivity problems.

# 🗁 Graph Properties and Formulas

| Concept | Property or Formula |
|---|---|
| Graph Representation | \(G=(V,E)\) |
| Undirected Degree Sum | \(\sum deg(v)=2E\) |
| Directed In-Degree Sum | \(\sum indeg(v)=E\) |
| Directed Out-Degree Sum | \(\sum outdeg(v)=E\) |
| Complete Undirected Graph | \(E=V(V-1)/2\) |
| Complete Directed Graph without Self-Loops | \(E=V(V-1)\) |
| Tree | \(E=V-1\) |
| Undirected Simple Graph Maximum Edges | \(V(V-1)/2\) |
| Directed Simple Graph Maximum Edges | \(V(V-1)\) |

# 🗁 Graph Fundamentals in TypeScript

The following example models a directed, unweighted Graph using an adjacency list.

```typescript id="q9x3ma"
class DirectedGraph<T> {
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

  getNeighbors(vertex: T): T[] {
    return [
      ...(this.adjacencyList.get(vertex) ?? [])
    ];
  }

  getVertices(): T[] {
    return [...this.adjacencyList.keys()];
  }

  hasVertex(vertex: T): boolean {
    return this.adjacencyList.has(vertex);
  }

  hasEdge(source: T, destination: T): boolean {
    return (
      this.adjacencyList
        .get(source)
        ?.has(destination) ?? false
    );
  }
}
```

Usage:

```typescript id="k7p3mc"
const graph = new DirectedGraph<string>();

graph.addEdge("A", "B");
graph.addEdge("A", "C");
graph.addEdge("B", "D");
graph.addEdge("C", "D");

console.log(graph.getNeighbors("A"));
// ["B", "C"]

console.log(graph.hasEdge("A", "B"));
// true

console.log(graph.hasEdge("B", "A"));
// false
```

The implementation uses a Set for each adjacency list, preventing duplicate edges from being inserted.

# 🗁 Common Graph Terminology Mistakes

* Confusing vertices with edges.
* Assuming every Graph is connected.
* Treating directed edges as bidirectional.
* Confusing a walk, trail, and simple path.
* Assuming every cycle is a self-loop.
* Confusing in-degree with out-degree.
* Assuming every acyclic Graph is a tree.
* Confusing a connected component with a strongly connected component.
* Assuming weighted Graphs must have positive weights.
* Assuming every Graph has a root vertex.
* Assuming a Graph must be hierarchical.

# 🗁 Summary

Graph Fundamentals provide the vocabulary and mathematical properties needed to understand graph algorithms.

Important concepts include:

* Vertices, edges, adjacency, and neighbors.
* Degree, in-degree, and out-degree.
* Walks, trails, paths, and cycles.
* Connectivity and connected components.
* Strong and weak connectivity.
* Sparse and dense Graphs.
* Simple Graphs, multigraphs, and pseudographs.
* Complete and bipartite Graphs.
* Weighted and unweighted Graphs.
* Directed Acyclic Graphs.

These concepts form the foundation for graph representation, traversal, shortest-path algorithms, minimum spanning trees, and advanced graph problem-solving.
