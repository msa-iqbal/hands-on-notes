# Kruskal's Algorithm

Kruskal's Algorithm is a greedy algorithm used to find a Minimum Spanning Tree (MST) of a connected, undirected, weighted graph.

It constructs the Minimum Spanning Tree by selecting edges in increasing order of weight while avoiding cycles.

To detect cycles efficiently, Kruskal's Algorithm commonly uses a Disjoint Set Union (DSU), also known as Union-Find.

Kruskal's Algorithm is useful in:

* Computer network design.
* Electrical power distribution.
* Road and railway construction.
* Telecommunications infrastructure.
* Pipeline network planning.
* Cost-optimized infrastructure connections.

# 🗁 Kruskal's Algorithm Fundamentals

Kruskal's Algorithm follows a greedy strategy.

It repeatedly selects the lowest-weight edge that connects two different components.

If adding an edge would create a cycle, the edge is rejected.

The algorithm continues until the Minimum Spanning Tree contains:

\[
V-1
\]

edges, where \(V\) is the number of vertices in a connected graph.

Consider the following graph:

```mermaid id="p9z7wm"
graph LR
    A((A)) ---|4| B((B))
    A ---|3| C((C))
    B ---|2| C
    B ---|5| D((D))
    C ---|7| D
    C ---|6| E((E))
    D ---|4| E
```

Kruskal's Algorithm sorts the edges and processes them from the smallest weight to the largest.

# 🗁 Greedy Strategy

The algorithm makes a locally optimal choice at each step.

The smallest available edge is selected if its endpoints belong to different connected components.

This choice is safe because of the Minimum Spanning Tree cut property.

The algorithm never selects an edge that creates a cycle.

The selected edges gradually form a forest that eventually becomes a Minimum Spanning Tree.

# 🗁 Kruskal's Algorithm Workflow

1. Collect all vertices and edges.
2. Sort edges by increasing weight.
3. Initialize a Disjoint Set Union structure.
4. Process edges in sorted order.
5. Find the component containing each endpoint.
6. If both endpoints belong to the same component, skip the edge.
7. Otherwise, select the edge and merge the components.
8. Stop after selecting \(V-1\) edges.
9. Return the selected edges and their total weight.

```mermaid id="9yr4fn"
flowchart TD
    A([Start]) --> B["Collect vertices and edges"]
    B --> C["Sort edges by increasing weight"]
    C --> D["Initialize Disjoint Set Union"]
    D --> E{"MST contains V - 1 edges?"}
    E -->|Yes| F["Return MST"]
    E -->|No| G["Get next smallest edge"]
    G --> H{"Both endpoints in same set?"}
    H -->|Yes| I["Reject edge"]
    I --> E
    H -->|No| J["Add edge to MST"]
    J --> K["Union both components"]
    K --> E
```

# 🗁 Sorting Edges

The first major operation is sorting all graph edges by increasing weight.

Consider:

| Edge | Weight |
|---|---:|
| A - B | 4 |
| A - C | 3 |
| B - C | 2 |
| B - D | 5 |
| C - D | 7 |
| C - E | 6 |
| D - E | 4 |

After sorting:

| Order | Edge | Weight |
|---:|---|---:|
| 1 | B - C | 2 |
| 2 | A - C | 3 |
| 3 | A - B | 4 |
| 4 | D - E | 4 |
| 5 | B - D | 5 |
| 6 | C - E | 6 |
| 7 | C - D | 7 |

The algorithm processes edges in this order.

# 🗁 Disjoint Set Union

Disjoint Set Union (DSU) maintains a collection of non-overlapping sets.

It supports two fundamental operations:

**Find**

Determines which set contains an element by returning its representative.

**Union**

Combines two different sets into one set.

Kruskal uses these operations to determine whether an edge connects two different components.

If:

\[
find(u)=find(v)
\]

Both vertices belong to the same component.

Adding the edge would create a cycle.

If:

\[
find(u)\neq find(v)
\]

The vertices belong to different components, so the edge can safely be selected.

# 🗁 Kruskal's Algorithm Example

Consider the following graph:

```mermaid id="p4q7kt"
graph LR
    A((A)) ---|4| B((B))
    A ---|3| C((C))
    B ---|2| C
    B ---|5| D((D))
    C ---|7| D
    C ---|6| E((E))
    D ---|4| E
```

Vertices:

```text
A, B, C, D, E
```

The Minimum Spanning Tree requires:

\[
V-1=5-1=4
\]

edges.

Sorted edges:

```text
B - C = 2
A - C = 3
A - B = 4
D - E = 4
B - D = 5
C - E = 6
C - D = 7
```

**Step: Select B - C**

Weight:

\[
2
\]

A and B belong to separate components initially.

Select the edge.

```mermaid id="8uyv20"
graph LR
    A((A))
    B((B)) ---|2| C((C))
    D((D))
    E((E))
```

Current components:

```text
{A}
{B, C}
{D}
{E}
```

**Step: Select A - C**

Weight:

\[
3
\]

A and C belong to different components.

Select the edge.

```mermaid id="r8j9vp"
graph LR
    A((A)) ---|3| C((C))
    C ---|2| B((B))
    D((D))
    E((E))
```

Current components:

```text
{A, B, C}
{D}
{E}
```

**Step: Examine A - B**

Weight:

\[
4
\]

A and B already belong to the same component.

Reject this edge because it would create a cycle.

**Step: Select D - E**

Weight:

\[
4
\]

D and E belong to different components.

Select the edge.

```mermaid id="h7v4sq"
graph LR
    A((A)) ---|3| C((C))
    C ---|2| B((B))
    D((D)) ---|4| E((E))
```

Current components:

```text
{A, B, C}
{D, E}
```

**Step: Select B - D**

Weight:

\[
5
\]

B and D belong to different components.

Select the edge and merge both components.

```mermaid id="n1f6ck"
graph LR
    A((A)) ---|3| C((C))
    C ---|2| B((B))
    B ---|5| D((D))
    D ---|4| E((E))
```

The selected edge count is now four.

Since:

\[
E_{MST}=V-1
\]

the algorithm terminates.

Final Minimum Spanning Tree:

| Selected Edge | Weight |
|---|---:|
| B - C | 2 |
| A - C | 3 |
| D - E | 4 |
| B - D | 5 |
| **Total** | **14** |

# 🗁 Disjoint Set Union Implementation

A DSU implementation commonly uses:

* A parent array or Map.
* A rank or size structure.
* Path compression.
* Union by rank or size.

**Path Compression**

Path compression makes every visited vertex point directly to the representative during a Find operation.

This reduces the depth of the DSU tree.

**Union by Rank**

Union by rank attaches the shallower tree below the deeper tree.

When both trees have equal rank, one becomes the parent and its rank increases.

Together, these optimizations provide nearly constant amortized operation time.

```typescript
class DisjointSetUnion<T> {
  private parent = new Map<T, T>();
  private rank = new Map<T, number>();

  constructor(values: Iterable<T>) {
    for (const value of values) {
      if (this.parent.has(value)) {
        continue;
      }

      this.parent.set(value, value);
      this.rank.set(value, 0);
    }
  }

  find(value: T): T {
    const parent = this.parent.get(value);

    if (parent === undefined) {
      throw new Error("Unknown DSU element");
    }

    if (parent !== value) {
      const root = this.find(parent);
      this.parent.set(value, root);
    }

    return this.parent.get(value)!;
  }

  union(a: T, b: T): boolean {
    let rootA = this.find(a);
    let rootB = this.find(b);

    if (rootA === rootB) {
      return false;
    }

    const rankA = this.rank.get(rootA)!;
    const rankB = this.rank.get(rootB)!;

    if (rankA < rankB) {
      [rootA, rootB] = [rootB, rootA];
    }

    this.parent.set(rootB, rootA);

    if (rankA === rankB) {
      this.rank.set(rootA, rankA + 1);
    }

    return true;
  }

  connected(a: T, b: T): boolean {
    return this.find(a) === this.find(b);
  }
}
```

The `union` method returns:

* `true` when two different sets are merged.
* `false` when both elements already belong to the same set.

Kruskal uses this return value to determine whether an edge should be selected.

# 🗁 Kruskal's Algorithm Implementation in TypeScript

The following implementation uses the DSU structure.

```typescript
type MSTEdge<T> = {
  from: T;
  to: T;
  weight: number;
};

type MSTResult<T> = {
  edges: MSTEdge<T>[];
  totalWeight: number;
  components: number;
  isConnected: boolean;
};

function kruskal<T>(
  vertices: T[],
  edges: MSTEdge<T>[]
): MSTResult<T> {
  const uniqueVertices = [...new Set(vertices)];

  for (const edge of edges) {
    if (
      !Number.isFinite(edge.weight) ||
      !uniqueVertices.includes(edge.from) ||
      !uniqueVertices.includes(edge.to)
    ) {
      throw new Error("Invalid graph edge");
    }
  }

  const dsu = new DisjointSetUnion(
    uniqueVertices
  );

  // Sort edges without mutating the input array.
  const sortedEdges = [...edges].sort(
    (a, b) => a.weight - b.weight
  );

  const mstEdges: MSTEdge<T>[] = [];
  let totalWeight = 0;

  for (const edge of sortedEdges) {
    if (dsu.union(edge.from, edge.to)) {
      mstEdges.push(edge);
      totalWeight += edge.weight;

      if (mstEdges.length === uniqueVertices.length - 1) {
        break;
      }
    }
  }

  const components =
    uniqueVertices.length === 0
      ? 0
      : uniqueVertices.length - mstEdges.length;

  return {
    edges: mstEdges,
    totalWeight,
    components,
    isConnected: components <= 1
  };
}
```

This implementation returns a Minimum Spanning Tree for connected graphs and a Minimum Spanning Forest for disconnected graphs.

An empty graph is considered connected by this implementation's `isConnected` convention because it contains at most one component.

# 🗁 Kruskal Usage Example

```typescript
const vertices = ["A", "B", "C", "D", "E"];

const edges: MSTEdge<string>[] = [
  { from: "A", to: "B", weight: 4 },
  { from: "A", to: "C", weight: 3 },
  { from: "B", to: "C", weight: 2 },
  { from: "B", to: "D", weight: 5 },
  { from: "C", to: "D", weight: 7 },
  { from: "C", to: "E", weight: 6 },
  { from: "D", to: "E", weight: 4 }
];

const result = kruskal(vertices, edges);

console.log(result.edges);
console.log(result.totalWeight);
console.log(result.isConnected);

// Total weight: 14
// Connected: true
```

# 🗁 Kruskal with Duplicate Edge Weights

Kruskal's Algorithm can handle edges with equal weights.

When multiple edges have the same weight, their relative processing order does not affect the minimum total weight.

However, different valid processing orders can produce different Minimum Spanning Trees.

Example:

```mermaid id="e9k0dm"
graph LR
    A((A)) ---|2| B((B))
    A ---|2| C((C))
    B ---|2| C
```

Possible Minimum Spanning Trees include:

```text
A - B
A - C
```

Or:

```text
A - B
B - C
```

Both have the same total weight:

\[
2+2=4
\]

Therefore, an MST is not necessarily unique.

# 🗁 Kruskal for Disconnected Graphs

A disconnected graph cannot have a single spanning tree.

However, Kruskal can still construct a Minimum Spanning Forest.

Consider:

```mermaid id="q7d3ps"
graph LR
    A((A)) ---|2| B((B))
    B ---|3| C((C))
    D((D)) ---|1| E((E))
```

The algorithm processes all edges and selects the minimum spanning tree for each component.

The resulting forest contains:

```text
Component 1:
A - B
B - C

Component 2:
D - E
```

For \(C\) connected components, the selected edge count is:

\[
V-C
\]

# 🗁 Kruskal Complexity Analysis

Let:

* \(V\) = number of vertices.
* \(E\) = number of edges.

**Edge Sorting**

Sorting all edges requires:

\[
O(E\log E)
\]

**DSU Operations**

Kruskal performs at most \(E\) Union and Find operations.

With path compression and union by rank:

\[
O(E\alpha(V))
\]

Where \(\alpha(V)\) is the inverse Ackermann function, which grows extremely slowly.

**Total Time Complexity**

\[
O(E\log E+E\alpha(V)+V)
\]

The dominant operation is edge sorting.

Therefore, the commonly stated complexity is:

\[
\boxed{O(E\log E)}
\]

For a simple graph, \(E\) is at most \(O(V^2)\), so this is also bounded by:

\[
O(E\log V)
\]

**Space Complexity**

The DSU structures require:

\[
O(V)
\]

The sorted edge collection requires:

\[
O(E)
\]

The selected MST edges require:

\[
O(V)
\]

Therefore, total auxiliary and result storage is:

\[
\boxed{O(V+E)}
\]

The input graph itself is not included in auxiliary space.

# 🗁 Kruskal vs Prim

Both algorithms find a Minimum Spanning Tree, but their strategies differ.

| Characteristic | Kruskal | Prim |
|---|---|---|
| Strategy | Select globally smallest valid edge | Expand one growing tree |
| Main structure | DSU | Min-Heap |
| Edge processing | Globally sorted | From visited vertices |
| Cycle detection | DSU | Visited vertices |
| Graph representation | Edge list | Adjacency list |
| Typical complexity | \(O(E\log E)\) | \(O((V+E)\log V)\) with a binary heap |
| Disconnected graph | Produces a forest | Must restart for each component |

Kruskal is often convenient when the graph is naturally represented as an edge list.

Prim is often convenient when the graph is represented using adjacency lists and a growing frontier of edges.

# 🗁 Common Kruskal Mistakes

* Forgetting to sort edges by increasing weight.
* Selecting an edge without checking whether it creates a cycle.
* Using an ordinary array for connectivity checks without an efficient strategy.
* Forgetting path compression or union by rank in large graphs.
* Stopping after the wrong number of selected edges.
* Assuming a disconnected graph always has a Minimum Spanning Tree.
* Assuming equal-weight edges always produce a unique MST.
* Treating a directed graph as an ordinary MST problem.
* Modifying the original edge list unintentionally when sorting.
* Forgetting to include isolated vertices in the DSU initialization.
* Confusing a Minimum Spanning Tree with a shortest-path tree.

# 🗁 Summary

Kruskal's Algorithm is a greedy Minimum Spanning Tree algorithm that selects edges in increasing order of weight while avoiding cycles.

Its important characteristics include:

* Sorts edges by increasing weight.
* Uses Disjoint Set Union to detect cycles.
* Uses path compression and union by rank for efficient connectivity operations.
* Selects exactly \(V-1\) edges for a connected graph.
* Produces a Minimum Spanning Forest for disconnected graphs.
* Has \(O(E\log E)\) time complexity.
* Requires \(O(V+E)\) storage for its DSU, sorted edges, and result.

Kruskal is particularly effective when an edge-list representation is available and selecting globally inexpensive connections is straightforward.
