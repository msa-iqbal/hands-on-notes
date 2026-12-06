# Union-Find (Disjoint Set Union)

Union-Find, also known as **Disjoint Set Union (DSU)**, is a data structure that efficiently manages a collection of non-overlapping sets.

It supports two fundamental operations:

* **Find:** Determines which set an element belongs to by identifying its representative.
* **Union:** Merges two sets into one set.

Union-Find is particularly useful for solving connectivity problems in graphs, detecting cycles in undirected graphs, and implementing Kruskal's Minimum Spanning Tree algorithm.

# 🗁 Core Concepts

A disjoint-set structure maintains a collection of sets where:

* Every element belongs to exactly one set.
* Two different sets have no elements in common.
* Each set has a representative element.
* Elements belonging to the same set share the same representative.

For example, consider six elements:

\[
S = \{1,2,3,4,5,6\}
\]

Initially, every element belongs to its own set:

\[
\{1\}, \{2\}, \{3\}, \{4\}, \{5\}, \{6\}
\]

After performing:

```typescript
union(1, 2);
union(2, 3);
union(4, 5);
```

The collection becomes:

\[
\{1,2,3\}, \{4,5\}, \{6\}
\]

The structure can determine whether two elements belong to the same set without traversing every element.

# 🗁 Find Operation

The `find` operation returns the representative of the set containing a given element.

```typescript
find(1);
find(2);
find(3);
```

If elements `1`, `2`, and `3` belong to the same set, their `find` operations return the same representative.

For example:

```typescript
find(1) === find(2); // true
find(2) === find(3); // true
```

The representative is not necessarily the smallest or largest element. It is simply the root of the set's internal tree representation.

# 🗁 Union Operation

The `union` operation combines two sets.

For example:

```typescript
union(1, 2);
union(2, 3);
```

These operations merge the sets containing the specified elements.

A typical implementation first finds both representatives:

```typescript
const rootA = find(1);
const rootB = find(2);
```

If the representatives are different, the two sets can be merged.

If they are already equal, the elements belong to the same set, so no merge is necessary.

# 🗁 Tree-Based Representation

Union-Find commonly represents each set as a rooted tree.

Each element stores a reference to its parent.

The root element is the representative of that set. A root is identified when its parent points to itself.

Consider this representation:

```mermaid
flowchart TD
    A["1 (Root)"] --> B["2"]
    A --> C["3"]
    D["4 (Root)"] --> E["5"]
    F["6 (Root)"]
```

The sets are:

* `{1, 2, 3}`
* `{4, 5}`
* `{6}`

The parent relationship allows the structure to locate a representative by repeatedly following parent references.

# 🗁 Parent Array

A simple Union-Find implementation can use an array to store parent relationships.

For elements represented by integer indexes:

```typescript
const parent = [0, 1, 2, 3, 4, 5];
```

Initially, every element is its own parent:

```mermaid
flowchart TD
    A["0"] --> A
    B["1"] --> B
    C["2"] --> C
    D["3"] --> D
```

After merging some sets, the parent array might look like:

```typescript
const parent = [
  0,
  0,
  0,
  3,
  3,
  5
];
```

This represents:

* `0` as the root of `{0, 1, 2}`.
* `3` as the root of `{3, 4}`.
* `5` as the root of `{5}`.

# 🗁 Basic Find Implementation

A basic `find` operation follows parent references until it reaches a root.

```typescript
function find(
  parent: number[],
  value: number
): number {
  if (parent[value] === value) {
    return value;
  }

  return find(parent, parent[value]);
}
```

This implementation is correct, but it can become inefficient if the tree becomes highly unbalanced.

For example, a chain of parent references may require traversing many elements:

```mermaid
flowchart TD
    A["1 (Root)"] --> B["2"]
    B --> C["3"]
    C --> D["4"]
    D --> E["5"]
```

Finding the root of `5` requires following every parent reference.

Two optimization techniques solve this problem:

* Path Compression.
* Union by Rank or Union by Size.

# 🗁 Path Compression

Path compression optimizes the `find` operation by making every visited node point directly to the root.

Before path compression:

```mermaid
flowchart TD
    A["1 (Root)"] --> B["2"]
    B --> C["3"]
    C --> D["4"]
    D --> E["5"]
```

After calling `find(5)` with path compression:

```mermaid
flowchart TD
    A["1 (Root)"]
    A --> B["2"]
    A --> C["3"]
    A --> D["4"]
    A --> E["5"]
```

The recursive implementation is:

```typescript
function find(
  parent: number[],
  value: number
): number {
  if (parent[value] !== value) {
    parent[value] = find(
      parent,
      parent[value]
    );
  }

  return parent[value];
}
```

The assignment:

```typescript
parent[value] = find(parent, parent[value]);
```

updates the current element's parent to the root returned by the recursive call.

This makes subsequent operations significantly faster.

# 🗁 Iterative Path Compression

Path compression can also be implemented iteratively.

```typescript
function find(
  parent: number[],
  value: number
): number {
  let root = value;

  while (parent[root] !== root) {
    root = parent[root];
  }

  while (parent[value] !== value) {
    const next = parent[value];

    parent[value] = root;
    value = next;
  }

  return root;
}
```

The first loop identifies the root.

The second loop compresses the traversed path by connecting each visited element directly to that root.

This approach avoids recursive function calls.

# 🗁 Union by Rank

Union by Rank is an optimization that keeps the internal trees relatively shallow.

Each root maintains a rank representing an upper bound on its tree height.

When merging two sets:

* Attach the lower-rank tree beneath the higher-rank tree.
* If both ranks are equal, choose one root and increase its rank by one.

Example:

```mermaid
flowchart TD
    A["Root A (Rank 2)"] --> B["Child"]
    A --> C["Child"]
    D["Root B (Rank 1)"] --> E["Child"]
```

After merging the second tree beneath the first:

```mermaid
flowchart TD
    A["Root A (Rank 2)"] --> B["Child"]
    A --> C["Child"]
    A --> D["Former Root B"]
    D --> E["Child"]
```

The higher-rank root remains the representative.

# 🗁 Union by Size

Union by Size uses the number of elements in each set instead of rank.

The smaller set is attached beneath the larger set.

For example:

* Set A contains 5 elements.
* Set B contains 3 elements.

When merging them, attach B's root beneath A's root.

The resulting set contains 8 elements.

The root's size is updated:

\[
size(A) = size(A) + size(B)
\]

Union by Size is an alternative to Union by Rank. Both can achieve nearly constant amortized operation costs when combined with path compression.

# 🗁 Optimized Union-Find Implementation

The following implementation supports generic values, path compression, and union by rank.

It also includes a constructor that initializes the structure from an iterable.

```typescript
class DisjointSetUnion<T> {
  private parent = new Map<T, T>();
  private rank = new Map<T, number>();

  constructor(values: Iterable<T>) {
    for (const value of values) {
      this.parent.set(value, value);
      this.rank.set(value, 0);
    }
  }

  find(value: T): T {
    const parent = this.parent.get(value);

    if (parent === undefined) {
      throw new Error("Unknown element");
    }

    if (parent === value) {
      return value;
    }

    const root = this.find(parent);

    this.parent.set(value, root);

    return root;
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

# 🗁 Implementation Explanation

**Parent Map**

```typescript
private parent = new Map<T, T>();
```

Stores each element's parent.

A root points to itself.

**Rank Map**

```typescript
private rank = new Map<T, number>();
```

Stores the rank of each root.

The rank is used to decide which tree should become the child during a merge.

**Constructor**

```typescript
constructor(values: Iterable<T>) {
  for (const value of values) {
    this.parent.set(value, value);
    this.rank.set(value, 0);
  }
}
```

Initially, every element belongs to its own set.

Its parent is itself, and its rank is zero.

**Find**

```typescript
find(value: T): T {
  const parent = this.parent.get(value);

  if (parent === undefined) {
    throw new Error("Unknown element");
  }

  if (parent === value) {
    return value;
  }

  const root = this.find(parent);

  this.parent.set(value, root);

  return root;
}
```

The method recursively finds the root and updates the current element's parent.

This implements path compression.

**Union**

```typescript
union(a: T, b: T): boolean {
  let rootA = this.find(a);
  let rootB = this.find(b);

  if (rootA === rootB) {
    return false;
  }

  // Merge by rank.
}
```

If both elements already belong to the same set, the method returns `false`.

Otherwise, it merges the sets and returns `true`.

**Rank Comparison**

```typescript
if (rankA < rankB) {
  [rootA, rootB] = [rootB, rootA];
}
```

Ensures that the lower-rank tree is attached beneath the higher-rank tree.

**Rank Update**

```typescript
if (rankA === rankB) {
  this.rank.set(rootA, rankA + 1);
}
```

When both ranks are equal, the resulting tree's rank increases by one.

# 🗁 Using Union-Find

```typescript
const dsu = new DisjointSetUnion([
  "A",
  "B",
  "C",
  "D",
  "E"
]);

dsu.union("A", "B");
dsu.union("B", "C");

dsu.union("D", "E");

console.log(dsu.connected("A", "C"));
// true

console.log(dsu.connected("A", "E"));
// false

console.log(dsu.union("A", "C"));
// false
```

The resulting sets are:

\[
\{A,B,C\}, \{D,E\}
\]

The `connected` operation compares representatives.

The `union` operation returns `false` when no merge is necessary.

# 🗁 Detecting Cycles in an Undirected Graph

Union-Find can detect cycles while processing the edges of an undirected graph.

For every edge:

1. Find the representative of its first endpoint.
2. Find the representative of its second endpoint.
3. If both representatives are equal, the edge connects vertices that are already connected, so it creates a cycle.
4. Otherwise, merge the two sets.

```typescript
type GraphEdge<T> = {
  from: T;
  to: T;
};

function hasCycle<T>(
  vertices: T[],
  edges: GraphEdge<T>[]
): boolean {
  const dsu = new DisjointSetUnion(vertices);

  for (const edge of edges) {
    if (!dsu.union(edge.from, edge.to)) {
      return true;
    }
  }

  return false;
}
```

Example:

```typescript
const vertices = [1, 2, 3, 4];

const edges: GraphEdge<number>[] = [
  { from: 1, to: 2 },
  { from: 2, to: 3 },
  { from: 3, to: 4 },
  { from: 4, to: 1 }
];

console.log(hasCycle(vertices, edges));
// true
```

The final edge connects vertices that already belong to the same set, revealing a cycle.

This implementation assumes the graph is undirected and that edges are processed as individual connections. A self-loop also correctly counts as a cycle.

# 🗁 Union-Find in Kruskal's Algorithm

Kruskal's algorithm uses Union-Find to determine whether adding an edge would create a cycle.

When processing edges in ascending order of weight:

* If `union(from, to)` returns `true`, accept the edge.
* If it returns `false`, reject the edge because its endpoints are already connected.

```typescript
function kruskal<T>(
  vertices: T[],
  edges: MSTEdge<T>[]
): {
  edges: MSTEdge<T>[];
  totalWeight: number;
} {
  const sortedEdges = [...edges].sort(
    (a, b) => a.weight - b.weight
  );

  const dsu = new DisjointSetUnion(vertices);

  const mstEdges: MSTEdge<T>[] = [];
  let totalWeight = 0;

  for (const edge of sortedEdges) {
    if (dsu.union(edge.from, edge.to)) {
      mstEdges.push(edge);
      totalWeight += edge.weight;
    }
  }

  return {
    edges: mstEdges,
    totalWeight
  };
}
```

For a connected graph, Kruskal's algorithm selects exactly:

\[
V - 1
\]

edges.

For a disconnected graph, it produces a Minimum Spanning Forest with fewer than \(V-1\) edges.

# 🗁 Complexity Analysis

Let:

* \(V\) = Number of elements.
* \(M\) = Number of Find and Union operations.

With path compression and union by rank, the amortized complexity per operation is:

\[
O(\alpha(V))
\]

Here, \(\alpha(V)\) is the inverse Ackermann function, which grows extremely slowly.

For practical input sizes, it is effectively constant.

| Operation | Complexity |
|---|---:|
| Initialization | \(O(V)\) |
| Find | \(O(\alpha(V))\) amortized |
| Union | \(O(\alpha(V))\) amortized |
| Connected | \(O(\alpha(V))\) amortized |
| \(M\) operations | \(O(M\alpha(V))\) amortized |

**Time Complexity**

\[
O(V + M\alpha(V))
\]

Including initialization and a sequence of operations.

**Space Complexity**

\[
O(V)
\]

The parent and rank maps store one entry per element.

# 🗁 Union by Rank vs. Union by Size

| Characteristic | Union by Rank | Union by Size |
|---|---|---|
| Tracking information | Approximate tree height | Number of elements |
| Merge decision | Lower rank attaches to higher rank | Smaller set attaches to larger set |
| Update | Increment rank when equal | Add sizes |
| Path compression | Supported | Supported |
| Amortized complexity | \(O(\alpha(V))\) | \(O(\alpha(V))\) |

Both approaches are efficient. Choose one based on whether tree-height information or component-size information is more useful to the application.

# 🗁 Important Edge Cases

**Unknown Elements**

An operation involving an element that was not initialized should fail explicitly.

**Repeated Union**

Merging two elements already in the same set must not change the structure.

**Single Element**

A set containing one element is valid and has itself as its representative.

**Empty Collection**

An empty Union-Find structure is valid, but operations cannot be performed until elements are initialized.

**Duplicate Input Values**

A Map stores unique keys. Repeated values in the constructor do not create additional elements.

**Self-Union**

Calling `union(x, x)` returns `false` because both arguments have the same representative.

# 🗁 Common Mistakes

* Confusing the representative with a permanent identifier for a set.
* Forgetting to update parent references during path compression.
* Merging roots without checking whether they are already equal.
* Applying rank updates when ranks are different.
* Assuming rank always represents the exact tree height after path compression.
* Using Union-Find directly for directed-cycle detection.
* Treating a failed union as a successful merge.
* Forgetting to initialize every vertex before processing graph edges.

# 🗁 Applications of Union-Find

Union-Find is useful in many connectivity and grouping problems.

**Graph Algorithms**

* Kruskal's Minimum Spanning Tree algorithm.
* Cycle detection in undirected graphs.
* Connected component identification.
* Dynamic connectivity under edge additions.

**Network Problems**

* Network connectivity verification.
* Grouping connected devices.
* Identifying disconnected network segments.
* Infrastructure connection planning.

**Other Applications**

* Image segmentation.
* Connected-component labeling.
* Grouping equivalent elements.
* Accounts and identity merging.
* Detecting redundant connections.
* Maintaining equivalence relations.

# 🗁 Limitations

Union-Find is optimized for merging sets and checking connectivity, but it does not support every graph operation efficiently.

Important limitations include:

* It does not directly provide the actual path between two connected vertices.
* It does not efficiently support arbitrary edge deletion.
* It does not maintain shortest-path distances.
* It does not directly identify all members of a set without additional processing.
* Standard Union-Find is designed for undirected connectivity, not directed reachability.

# 🗁 Key Takeaways

* Union-Find manages a collection of disjoint sets.
* `find` returns the representative of an element's set.
* `union` merges two different sets.
* Path compression shortens parent paths.
* Union by rank or size prevents unnecessarily tall trees.
* Combining these optimizations gives \(O(\alpha(V))\) amortized operation complexity.
* Union-Find efficiently detects cycles in undirected graphs.
* Kruskal's algorithm uses Union-Find to prevent cycles while constructing a Minimum Spanning Tree.
* It is especially useful for connectivity and grouping problems.
