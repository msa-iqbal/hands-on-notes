# Floyd-Warshall Algorithm

The Floyd-Warshall Algorithm is a dynamic programming algorithm that finds the shortest paths between **all pairs of vertices** in a weighted graph.

Unlike Dijkstra and Bellman-Ford, which calculate shortest paths from a single source, Floyd-Warshall calculates shortest distances between every possible pair of vertices.

It supports negative edge weights but does not produce meaningful finite shortest paths when a negative-weight cycle exists.

Floyd-Warshall is commonly used in:

* All-pairs shortest-path problems.
* Network routing and topology analysis.
* Transportation and road networks.
* Dependency analysis.
* Graph reachability.
* Small and medium-sized dense graphs.
* Finding shortest distances between every pair of locations.

# 🗁 All-Pairs Shortest Path

The All-Pairs Shortest Path (APSP) problem asks us to calculate the shortest distance from every vertex to every other vertex.

Consider a directed weighted graph:

```mermaid
graph LR
    A((A)) -->|3| B((B))
    A -->|10| C((C))
    B -->|2| C((C))
    B -->|7| D((D))
    C -->|1| D((D))
    D -->|4| A((A))
```

The algorithm produces a distance matrix:

| From / To | A | B | C | D |
|---|---:|---:|---:|---:|
| A | 0 | 3 | 5 | 6 |
| B | 7 | 0 | 2 | 3 |
| C | 5 | 8 | 0 | 1 |
| D | 4 | 7 | 9 | 0 |

Each matrix entry represents the shortest known distance between two vertices.

For example:

$$
dist[A][D]=6
$$

The shortest path from A to D is:

```text
A → B → C → D
```

Its total cost is:

$$
3+2+1=6
$$

# 🗁 Dynamic Programming Fundamentals

Floyd-Warshall uses dynamic programming to build shortest paths incrementally.

The central idea is to determine whether a path from vertex \(i\) to vertex \(j\) becomes shorter when an intermediate vertex \(k\) is allowed.

There are two possibilities:

1. The shortest path from \(i\) to \(j\) does not pass through \(k\).
2. The shortest path from \(i\) to \(j\) passes through \(k\).

Therefore:

$$
dist[i][j]=
\min(
dist[i][j],
dist[i][k]+dist[k][j]
)
$$

This recurrence relation is the foundation of Floyd-Warshall.

# 🗁 Distance Matrix Initialization

Floyd-Warshall represents the graph using a two-dimensional distance matrix.

For \(V\) vertices, the matrix has dimensions:

$$
V\times V
$$

Initially:

* The distance from a vertex to itself is zero.
* The distance between directly connected vertices is their edge weight.
* The distance between vertices without a direct edge is infinity.

Example graph:

```mermaid
graph LR
    A((A)) -->|4| B((B))
    A -->|11| C((C))
    B -->|2| C((C))
```

Initial distance matrix:

| From / To | A | B | C |
|---|---:|---:|---:|
| A | 0 | 4 | 11 |
| B | ∞ | 0 | 2 |
| C | ∞ | ∞ | 0 |

The matrix represents only direct edges at this stage.

Floyd-Warshall gradually discovers shorter paths through intermediate vertices.

# 🗁 Floyd-Warshall Recurrence Relation

Let:

$$
D^{(k)}[i][j]
$$

represent the shortest distance from vertex \(i\) to vertex \(j\), using only the first \(k\) vertices as permitted intermediate vertices.

The recurrence is:

$$
D^{(k)}[i][j]
=

\min
\left(
D^{(k-1)}[i][j],
D^{(k-1)}[i][k]+D^{(k-1)}[k][j]
\right)
$$

The two alternatives are:

* Keep the existing shortest distance.
* Use vertex \(k\) as an intermediate vertex.

The initial state is:

$$
D^{(0)}[i][j]
$$

which represents direct edge weights and zero-distance self-paths.

After processing all vertices as possible intermediate vertices, the final matrix contains all-pairs shortest distances, provided no negative-weight cycle exists.

# 🗁 Floyd-Warshall Workflow

The algorithm uses three nested loops:

1. The outer loop selects an intermediate vertex.
2. The middle loop selects a starting vertex.
3. The inner loop selects a destination vertex.
4. Calculate the distance through the intermediate vertex.
5. Update the matrix if the new path is shorter.
6. Repeat for every intermediate vertex.

```mermaid
flowchart TD
    A([Start]) --> B["Initialize distance matrix"]
    B --> C["Select intermediate vertex k"]
    C --> D["Select source vertex i"]
    D --> E["Select destination vertex j"]
    E --> F["Calculate dist[i][k] + dist[k][j]"]
    F --> G{"New path shorter?"}
    G -->|Yes| H["Update dist[i][j]"]
    G -->|No| I["Keep existing distance"]
    H --> J["Next destination"]
    I --> J
    J --> K{"More destinations?"}
    K -->|Yes| E
    K -->|No| L["Next source"]
    L --> M{"More sources?"}
    M -->|Yes| D
    M -->|No| N{"More intermediate vertices?"}
    N -->|Yes| C
    N -->|No| O["Check negative cycles"]
    O --> P([Return distance matrix])
```

# 🗁 Floyd-Warshall Example

Consider the following directed weighted graph:

```mermaid
graph LR
    A((A)) -->|4| B((B))
    A -->|11| C((C))
    B -->|2| C((C))
    C -->|3| D((D))
    B -->|10| D((D))
```

The initial distance matrix is:

| From / To | A | B | C | D |
|---|---:|---:|---:|---:|
| A | 0 | 4 | 11 | ∞ |
| B | ∞ | 0 | 2 | 10 |
| C | ∞ | ∞ | 0 | 3 |
| D | ∞ | ∞ | ∞ | 0 |

**Pass: A as intermediate vertex**

Check whether paths through A improve any distances.

No improvements occur because no other vertex has a path to A.

The matrix remains unchanged.

**Pass: B as intermediate vertex**

Consider the path from A to C through B:

$$
dist[A][B]+dist[B][C]
$$

$$
4+2=6
$$

The existing distance is 11.

Update:

$$
dist[A][C]=6
$$

Also consider A to D through B:

$$
4+10=14
$$

The current distance is infinity, so update:

$$
dist[A][D]=14
$$

Updated matrix:

| From / To | A | B | C | D |
|---|---:|---:|---:|---:|
| A | 0 | 4 | 6 | 14 |
| B | ∞ | 0 | 2 | 10 |
| C | ∞ | ∞ | 0 | 3 |
| D | ∞ | ∞ | ∞ | 0 |

**Pass: C as intermediate vertex**

Consider A to D through C:

$$
dist[A][C]+dist[C][D]
$$

$$
6+3=9
$$

The previous distance was 14.

Update:

$$
dist[A][D]=9
$$

Also consider B to D through C:

$$
2+3=5
$$

The previous distance was 10.

Update:

$$
dist[B][D]=5
$$

Updated matrix:

| From / To | A | B | C | D |
|---|---:|---:|---:|---:|
| A | 0 | 4 | 6 | 9 |
| B | ∞ | 0 | 2 | 5 |
| C | ∞ | ∞ | 0 | 3 |
| D | ∞ | ∞ | ∞ | 0 |

**Pass: D as intermediate vertex**

No additional paths are improved because D has no outgoing edges.

Final distance matrix:

| From / To | A | B | C | D |
|---|---:|---:|---:|---:|
| A | 0 | 4 | 6 | 9 |
| B | ∞ | 0 | 2 | 5 |
| C | ∞ | ∞ | 0 | 3 |
| D | ∞ | ∞ | ∞ | 0 |

# 🗁 Floyd-Warshall Implementation in TypeScript

The following implementation accepts a square adjacency matrix.

Use `null` to represent the absence of a direct edge. This avoids confusing a missing edge with a valid edge whose weight is zero.

```typescript
type DistanceMatrix = number[][];

function floydWarshall(
  adjacencyMatrix: (number | null)[][]
): DistanceMatrix {
  const vertexCount = adjacencyMatrix.length;

  // Validate matrix dimensions and edge weights.
  for (const row of adjacencyMatrix) {
    if (row.length !== vertexCount) {
      throw new Error(
        "Adjacency matrix must be square"
      );
    }

    for (const weight of row) {
      if (
        weight !== null &&
        !Number.isFinite(weight)
      ) {
        throw new Error(
          "Edge weights must be finite numbers"
        );
      }
    }
  }

  // Create an independent distance matrix.
  const distances: DistanceMatrix =
    adjacencyMatrix.map((row, i) =>
      row.map((weight, j) => {
        if (i === j) {
          return Math.min(weight ?? 0, 0);
        }

        return weight ?? Infinity;
      })
    );

  // Consider each vertex as an intermediate vertex.
  for (let k = 0; k < vertexCount; k++) {
    for (let i = 0; i < vertexCount; i++) {
      if (distances[i][k] === Infinity) {
        continue;
      }

      for (let j = 0; j < vertexCount; j++) {
        if (distances[k][j] === Infinity) {
          continue;
        }

        const candidate =
          distances[i][k] + distances[k][j];

        if (candidate < distances[i][j]) {
          distances[i][j] = candidate;
        }
      }
    }
  }

  // A negative diagonal entry indicates a negative cycle.
  for (let i = 0; i < vertexCount; i++) {
    if (distances[i][i] < 0) {
      throw new Error(
        "Negative-weight cycle detected"
      );
    }
  }

  return distances;
}
```

The diagonal initialization uses zero when no negative self-loop exists. A negative self-loop is preserved and subsequently detected.

# 🗁 Floyd-Warshall Usage Example

```typescript
const adjacencyMatrix = [
  [0, 4, 11, null],
  [null, 0, 2, 10],
  [null, null, 0, 3],
  [null, null, null, 0]
];

const distances = floydWarshall(
  adjacencyMatrix
);

console.log(distances);
```

Expected output:

```text
[
  [0, 4, 6, 9],
  [Infinity, 0, 2, 5],
  [Infinity, Infinity, 0, 3],
  [Infinity, Infinity, Infinity, 0]
]
```

The returned matrix contains the shortest distance between every pair of vertices.

# 🗁 Reconstructing Shortest Paths

The distance matrix provides shortest distances, but not the actual sequence of vertices.

To reconstruct paths, maintain a `next` matrix.

Initially:

* `next[i][j] = j` when a direct edge exists.
* `next[i][j] = null` when no direct edge exists.
* `next[i][i] = i`.

Whenever a shorter path through vertex \(k\) is found:

$$
next[i][j]=next[i][k]
$$

This records the first vertex to visit when traveling from \(i\) to \(j\).

```typescript
type FloydWarshallResult = {
  distances: DistanceMatrix;
  next: (number | null)[][];
};

function floydWarshallWithPaths(
  adjacencyMatrix: (number | null)[][]
): FloydWarshallResult {
  const n = adjacencyMatrix.length;

  for (const row of adjacencyMatrix) {
    if (row.length !== n) {
      throw new Error(
        "Adjacency matrix must be square"
      );
    }

    for (const weight of row) {
      if (
        weight !== null &&
        !Number.isFinite(weight)
      ) {
        throw new Error(
          "Edge weights must be finite"
        );
      }
    }
  }

  const distances: DistanceMatrix =
    Array.from({ length: n }, (_, i) =>
      Array.from({ length: n }, (_, j) => {
        if (i === j) {
          return Math.min(
            adjacencyMatrix[i][j] ?? 0,
            0
          );
        }

        return adjacencyMatrix[i][j] ?? Infinity;
      })
    );

  const next: (number | null)[][] =
    Array.from({ length: n }, (_, i) =>
      Array.from({ length: n }, (_, j) => {
        if (i === j) {
          return i;
        }

        return adjacencyMatrix[i][j] !== null
          ? j
          : null;
      })
    );

  for (let k = 0; k < n; k++) {
    for (let i = 0; i < n; i++) {
      if (distances[i][k] === Infinity) {
        continue;
      }

      for (let j = 0; j < n; j++) {
        if (distances[k][j] === Infinity) {
          continue;
        }

        const candidate =
          distances[i][k] + distances[k][j];

        if (candidate < distances[i][j]) {
          distances[i][j] = candidate;
          next[i][j] = next[i][k];
        }
      }
    }
  }

  for (let i = 0; i < n; i++) {
    if (distances[i][i] < 0) {
      throw new Error(
        "Negative-weight cycle detected"
      );
    }
  }

  return {
    distances,
    next
  };
}
```

Path reconstruction:

```typescript
function reconstructFloydWarshallPath(
  next: (number | null)[][],
  source: number,
  destination: number
): number[] {
  const n = next.length;

  if (
    source < 0 ||
    destination < 0 ||
    source >= n ||
    destination >= n
  ) {
    throw new Error("Invalid vertex index");
  }

  if (next[source][destination] === null) {
    return [];
  }

  const path = [source];
  let current = source;

  while (current !== destination) {
    const following = next[current][destination];

    if (following === null) {
      return [];
    }

    current = following;
    path.push(current);

    if (path.length > n) {
      throw new Error(
        "Path reconstruction failed"
      );
    }
  }

  return path;
}
```

Example:

```typescript
const result = floydWarshallWithPaths(
  adjacencyMatrix
);

const path = reconstructFloydWarshallPath(
  result.next,
  0,
  3
);

console.log(path);

// [0, 1, 2, 3]
```

The path represents:

```text
A → B → C → D
```

Its shortest distance is:

$$
4+2+3=9
$$

The path reconstruction function assumes that the graph has no negative-weight cycle, as verified by the algorithm before returning.

# 🗁 Negative Edge Weights

Floyd-Warshall supports negative edge weights.

A negative edge can improve a path without necessarily creating a negative-weight cycle.

Example:

```mermaid
graph LR
    A((A)) -->|5| B((B))
    B -->|-3| C((C))
    A -->|8| C((C))
```

The path through B has a total weight:

$$
5+(-3)=2
$$

This is shorter than the direct edge with weight 8.

Therefore:

$$
dist[A][C]=2
$$

Unlike Dijkstra, Floyd-Warshall can correctly process this negative edge.

# 🗁 Negative-Weight Cycle Detection

A negative-weight cycle is a cycle whose total weight is less than zero.

Floyd-Warshall detects negative-weight cycles by examining the diagonal entries of the final distance matrix.

Normally:

$$
dist[i][i]=0
$$

If:

$$
dist[i][i]<0
$$

a negative-weight cycle is reachable from vertex \(i\) back to itself.

Example:

```mermaid
graph LR
    A((A)) -->|2| B((B))
    B -->|-5| C((C))
    C -->|1| A
```

The cycle weight is:

$$
2-5+1=-2
$$

After processing all intermediate vertices, the diagonal entry for vertices participating in the cycle becomes negative.

A negative cycle makes shortest-path distances undefined for pairs that can reach and leave that cycle.

# 🗁 Transitive Closure

Floyd-Warshall can also solve the transitive-closure problem.

Transitive closure determines whether a path exists between every pair of vertices.

Instead of storing numerical distances, use Boolean values:

* `true` means a path exists.
* `false` means no path exists.

The recurrence becomes:

$$
reachable[i][j]
=

reachable[i][j]
\lor
(
reachable[i][k]
\land
reachable[k][j]
)
$$

TypeScript implementation:

```typescript
function transitiveClosure(
  adjacencyMatrix: boolean[][]
): boolean[][] {
  const n = adjacencyMatrix.length;

  if (adjacencyMatrix.some(row => row.length !== n)) {
    throw new Error(
      "Adjacency matrix must be square"
    );
  }

  const reachable = adjacencyMatrix.map(
    (row, i) =>
      row.map((value, j) => value || i === j)
  );

  for (let k = 0; k < n; k++) {
    for (let i = 0; i < n; i++) {
      for (let j = 0; j < n; j++) {
        reachable[i][j] =
          reachable[i][j] ||
          (
            reachable[i][k] &&
            reachable[k][j]
          );
      }
    }
  }

  return reachable;
}
```

This is closely related to Floyd-Warshall, but it calculates reachability rather than shortest distances.

# 🗁 Floyd-Warshall Complexity Analysis

Let:

$$
V=\text{number of vertices}
$$

The algorithm uses three nested loops, each iterating over all vertices.

Therefore:

$$
T(V)=O(V\times V\times V)
$$

$$
\boxed{O(V^3)}
$$

The distance matrix requires:

$$
O(V^2)
$$

space.

When path reconstruction is enabled, the `next` matrix also requires:

$$
O(V^2)
$$

space.

Therefore:

| Resource | Complexity |
|---|---:|
| Time | \(O(V^3)\) |
| Distance matrix | \(O(V^2)\) |
| Next matrix | \(O(V^2)\) |
| Auxiliary space | \(O(V^2)\) |
| Total matrix storage with paths | \(O(V^2)\) |

The algorithm's time complexity depends on the number of vertices, not directly on the number of edges, because it operates on a matrix.

# 🗁 Floyd-Warshall vs Dijkstra vs Bellman-Ford

These algorithms solve related shortest-path problems but differ in scope and supported edge weights.

| Characteristic | Floyd-Warshall | Dijkstra | Bellman-Ford |
|---|---|---|---|
| Problem | All-pairs shortest paths | Single-source shortest paths | Single-source shortest paths |
| Negative edges | Supported | Not supported | Supported |
| Negative-cycle detection | Yes | No | Yes |
| Common representation | Matrix | Adjacency list | Edge list |
| Time complexity | \(O(V^3)\) | \(O((V+E)\log V)\) | \(O(VE)\) |
| Space complexity | \(O(V^2)\) | \(O(V+E)\) with lazy heap | \(O(V)\) auxiliary |
| Typical use | All-pairs queries | Non-negative weights | Negative weights |

# 🗁 When to Use Floyd-Warshall

Use Floyd-Warshall when:

* Shortest distances are needed between every pair of vertices.
* The graph is relatively small.
* The graph is dense.
* Negative edge weights are possible.
* Many shortest-path queries will be performed against the same graph.
* An all-pairs distance matrix is useful for later computations.

Avoid it for very large sparse graphs when only a few source-destination queries are needed. Running Dijkstra or Bellman-Ford selectively can be more efficient.

# 🗁 Common Floyd-Warshall Mistakes

* Using only two nested loops instead of three.
* Processing the intermediate vertex in the wrong loop position.
* Initializing missing edges as zero instead of infinity.
* Forgetting to initialize diagonal entries to zero.
* Ignoring negative edge weights when the problem permits them.
* Failing to detect negative-weight cycles.
* Updating the path matrix incorrectly.
* Confusing all-pairs shortest paths with single-source shortest paths.
* Assuming a negative edge always creates a negative cycle.
* Using an adjacency list while implementing a matrix-based recurrence without adapting the representation.
* Forgetting that the algorithm requires \(O(V^2)\) matrix storage.

# 🗁 Summary

Floyd-Warshall is a dynamic programming algorithm for calculating shortest distances between every pair of vertices.

Its important characteristics include:

* Uses a two-dimensional distance matrix.
* Considers every vertex as a possible intermediate vertex.
* Uses the recurrence:

$$
dist[i][j]
=

\min(
dist[i][j],
dist[i][k]+dist[k][j]
)
$$

* Supports negative edge weights.
* Detects negative-weight cycles through negative diagonal entries.
* Can reconstruct shortest paths using a next-vertex matrix.
* Can be adapted to calculate transitive closure.
* Has \(O(V^3)\) time complexity and \(O(V^2)\) space complexity.

Floyd-Warshall is particularly useful when shortest distances between all pairs of vertices are required and the graph is small enough for a matrix-based solution.
