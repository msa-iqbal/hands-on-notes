# Minimum Spanning Tree

A Minimum Spanning Tree (MST) is a spanning tree of a connected, undirected, weighted graph that has the minimum possible total edge weight.

A spanning tree connects every vertex in the graph without creating cycles.

A Minimum Spanning Tree selects the edges that connect all vertices with the lowest possible total cost.

Minimum Spanning Trees are widely used in:

* Computer network design.
* Electrical power distribution.
* Road and railway construction.
* Telecommunications infrastructure.
* Water pipeline planning.
* Clustering algorithms.
* Infrastructure cost optimization.

# 🗁 Spanning Tree Fundamentals

A spanning tree is a subgraph that:

* Contains every vertex of the original graph.
* Is connected.
* Contains no cycles.
* Has exactly \(V-1\) edges for \(V\) vertices.

Consider the following undirected graph:

```mermaid id="w6m8yp"
graph LR
    A((A)) ---|4| B((B))
    A ---|3| C((C))
    B ---|2| C
    B ---|5| D((D))
    C ---|7| D
```

A possible spanning tree is:

```mermaid id="d4p9zr"
graph LR
    A((A)) ---|3| C((C))
    C ---|2| B((B))
    B ---|5| D((D))
```

It connects all four vertices using exactly three edges.

Its total weight is:

$$
3+2+5=10
$$

A Minimum Spanning Tree is a spanning tree whose total edge weight is no greater than that of any other spanning tree.

# 🗁 Minimum Spanning Tree Properties

**Connectivity**

Every vertex must be reachable from every other vertex through the selected edges.

**Acyclicity**

A spanning tree cannot contain a cycle.

**Edge Count**

A tree containing \(V\) vertices has exactly:

$$
E=V-1
$$

edges.

**Minimum Total Weight**

The sum of selected edge weights must be as small as possible.

$$
MST=\min\sum_{e\in T}w(e)
$$

Where:

* \(T\) is a spanning tree.
* \(w(e)\) is the weight of an edge.

**Uniqueness**

A graph can have:

* One unique Minimum Spanning Tree.
* Multiple Minimum Spanning Trees with the same total weight.

If all edge weights are distinct, the Minimum Spanning Tree is unique.

# 🗁 Minimum Spanning Tree Example

Consider this weighted graph:

```mermaid id="5xv1je"
graph LR
    A((A)) ---|4| B((B))
    A ---|3| C((C))
    B ---|2| C
    B ---|5| D((D))
    C ---|7| D
    C ---|6| E((E))
    D ---|4| E
```

The graph contains five vertices.

A spanning tree must contain:

$$
V-1=5-1=4
$$

edges.

One Minimum Spanning Tree is:

```mermaid id="f6w1zc"
graph LR
    A((A)) ---|3| C((C))
    C ---|2| B((B))
    B ---|5| D((D))
    D ---|4| E((E))
```

Total weight:

$$
3+2+5+4=14
$$

This connects every vertex without creating a cycle.

# 🗁 Cut Property

The cut property is a fundamental principle used to prove the correctness of Minimum Spanning Tree algorithms.

A cut divides the vertices of a graph into two disjoint groups.

An edge crosses the cut when its endpoints belong to different groups.

For a cut that respects a set of already selected MST edges, a minimum-weight crossing edge is safe to add to the Minimum Spanning Tree.

If the minimum crossing edge is unique, it belongs to every Minimum Spanning Tree.

Example:

```mermaid id="jv9t4f"
graph LR
    subgraph Group_A["Group A"]
        A((A))
        B((B))
    end

    subgraph Group_B["Group B"]
        C((C))
        D((D))
    end

    A ---|2| C
    B ---|5| C
    A ---|7| D
    B ---|4| D
```

The crossing edges have weights:

| Edge | Weight |
|---|---:|
| A - C | 2 |
| B - C | 5 |
| A - D | 7 |
| B - D | 4 |

The minimum crossing edge is A - C with weight 2.

It is a safe choice for the cut.

# 🗁 Cycle Property

The cycle property states that if an edge is the unique maximum-weight edge in a cycle, that edge cannot belong to any Minimum Spanning Tree.

Consider:

```mermaid id="r8c1vk"
graph LR
    A((A)) ---|2| B((B))
    B ---|3| C((C))
    C ---|9| A
```

The cycle contains three edges.

Their weights are:

```text id="a4j5eu"
A - B = 2
B - C = 3
C - A = 9
```

The edge C - A has the highest weight.

Removing it preserves connectivity and produces a lower total weight.

Therefore, it cannot belong to an MST when it is the unique maximum-weight edge in that cycle.

# 🗁 Minimum Spanning Tree Algorithms

Two fundamental algorithms are commonly used to construct Minimum Spanning Trees:

**Kruskal's Algorithm**

* Sort all edges by increasing weight.
* Select the smallest edge that does not create a cycle.
* Use Disjoint Set Union (DSU) to detect cycles efficiently.
* Stop after selecting \(V-1\) edges.

**Prim's Algorithm**

* Start from an arbitrary vertex.
* Repeatedly select the minimum-weight edge connecting the current tree to an unvisited vertex.
* Add the newly reached vertex.
* Continue until every vertex is included.

Both algorithms produce a Minimum Spanning Tree for a connected, undirected, weighted graph.

# 🗁 Kruskal's Algorithm Workflow

```mermaid id="u4j6wo"
flowchart TD
    A([Start]) --> B["Collect all graph edges"]
    B --> C["Sort edges by increasing weight"]
    C --> D["Initialize Disjoint Set Union"]
    D --> E{"Selected edges = V - 1?"}
    E -->|Yes| F["Return Minimum Spanning Tree"]
    E -->|No| G["Select next smallest edge"]
    G --> H{"Endpoints in different sets?"}
    H -->|No| E
    H -->|Yes| I["Add edge to MST"]
    I --> J["Union endpoint sets"]
    J --> E
```

# 🗁 Prim's Algorithm Workflow

```mermaid id="o8r3vm"
flowchart TD
    A([Start]) --> B["Choose a starting vertex"]
    B --> C["Initialize Min-Heap"]
    C --> D["Insert outgoing edges"]
    D --> E{"All vertices visited?"}
    E -->|Yes| F["Return Minimum Spanning Tree"]
    E -->|No| G["Extract minimum-weight edge"]
    G --> H{"Destination already visited?"}
    H -->|Yes| E
    H -->|No| I["Add edge to MST"]
    I --> J["Mark destination visited"]
    J --> K["Insert its outgoing edges"]
    K --> E
```

# 🗁 Minimum Spanning Tree vs Shortest Path Tree

A Minimum Spanning Tree and a Shortest Path Tree are different graph structures.

| Characteristic | Minimum Spanning Tree | Shortest Path Tree |
|---|---|---|
| Main objective | Minimize total selected edge weight | Minimize distance from a source |
| Scope | Connect all vertices | Connect reachable vertices to a source |
| Source required | No | Yes |
| Typical algorithms | Kruskal, Prim | Dijkstra, Bellman-Ford |
| Edge count | \(V-1\) for a connected graph | \(V-1\) for all reachable vertices |
| Optimization | Total tree weight | Individual source-to-vertex distances |

An MST does not necessarily provide the shortest path between every pair of vertices.

Similarly, a shortest-path tree does not necessarily minimize the total weight of all its selected edges.

# 🗁 Minimum Spanning Forest

A Minimum Spanning Tree exists only when the graph is connected.

If the graph is disconnected, it is impossible to connect all vertices using only existing edges.

In that case, a Minimum Spanning Forest consists of a Minimum Spanning Tree for each connected component.

For a graph with \(C\) connected components:

$$
E=V-C
$$

A Minimum Spanning Forest contains exactly \(V-C\) edges.

Example:

```mermaid id="4j2z9b"
graph LR
    A((A)) ---|2| B((B))
    B ---|3| C((C))
    D((D)) ---|1| E((E))
```

This graph has two connected components.

The Minimum Spanning Forest contains:

* One tree connecting A, B, and C.
* One tree connecting D and E.

Total selected edges:

$$
5-2=3
$$

# 🗁 Minimum Spanning Tree Applications

**Computer Network Design**

Connect computers, routers, or network locations while minimizing cable or infrastructure costs.

**Electrical Distribution**

Design power distribution connections while minimizing the total length or installation cost of transmission lines.

**Transportation Infrastructure**

Connect cities or facilities through roads or railways while minimizing construction costs.

**Telecommunications**

Connect communication sites using the lowest-cost network of physical links.

**Clustering**

MST-based clustering can remove selected high-weight edges to divide a graph into smaller clusters.

**Water Distribution**

Design pipeline networks that connect multiple locations while minimizing total installation cost.

# 🗁 Important Limitations

A Minimum Spanning Tree:

* Applies to undirected weighted graphs in its standard formulation.
* Requires connectivity to produce a single spanning tree.
* Minimizes the sum of selected edge weights, not every individual route.
* Does not automatically minimize the longest path.
* Does not guarantee the shortest route between arbitrary vertex pairs.
* Does not account for additional constraints unless the problem formulation is extended.

For directed graphs, the corresponding optimization problem is a minimum spanning arborescence, which requires different algorithms.

# 🗁 Summary

A Minimum Spanning Tree connects every vertex of a connected, undirected, weighted graph using the minimum possible total edge weight.

Its important properties include:

* Contains every vertex.
* Is connected and acyclic.
* Contains exactly \(V-1\) edges.
* Minimizes the total selected edge weight.
* Can be unique or non-unique.
* Is constructed using algorithms such as Kruskal and Prim.
* Can be generalized to a Minimum Spanning Forest for disconnected graphs.

Understanding MST properties provides the foundation for Kruskal's Algorithm and Prim's Algorithm, which are covered in the following documents.
