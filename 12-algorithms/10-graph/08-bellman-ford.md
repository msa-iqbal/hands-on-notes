# Bellman-Ford Algorithm

The Bellman-Ford Algorithm is a single-source shortest-path algorithm that calculates the shortest distances from a source vertex to all reachable vertices in a weighted directed graph.

Unlike Dijkstra's Algorithm, Bellman-Ford supports **negative edge weights** and can detect reachable negative-weight cycles.

It repeatedly relaxes every edge in the graph. After at most \(V-1\) complete relaxation passes, all shortest paths are guaranteed to be found if no reachable negative-weight cycle exists.

Bellman-Ford is useful in:

* Network routing protocols.
* Graphs containing negative edge weights.
* Currency exchange and arbitrage detection.
* Financial transaction modeling.
* Dependency and cost optimization.
* Detecting negative-weight cycles.

# 🗁 Bellman-Ford Fundamentals

The shortest-path problem asks for the minimum total edge weight required to travel from a source vertex to another vertex.

Consider this weighted directed graph:

```mermaid
graph LR
    A((A)) -->|4| B((B))
    A -->|5| C((C))
    B -->|-2| C
    B -->|6| D((D))
    C -->|3| D
```

Starting from A:

| Vertex | Shortest Distance |
|---|---:|
| A | 0 |
| B | 4 |
| C | 2 |
| D | 5 |

The shortest path from A to C is:

```text
A → B → C
```

Its total cost is:

$$
4+(-2)=2
$$

The negative edge makes this problem unsuitable for Dijkstra's Algorithm in general.

Bellman-Ford handles this situation correctly.

# 🗁 Edge Relaxation

Relaxation is the fundamental operation of Bellman-Ford.

For an edge:

$$
u\rightarrow v
$$

with weight:

$$
w(u,v)
$$

Calculate the candidate distance:

$$
candidate=dist[u]+w(u,v)
$$

If the candidate is smaller than the current distance:

$$
dist[u]+w(u,v)<dist[v]
$$

Update:

$$
dist[v]=dist[u]+w(u,v)
$$

And record the predecessor:

$$
parent[v]=u
$$

Example:

```text
Current distances:

A = 0
B = 4
C = ∞

Edge:

B → C
Weight = -2

Candidate:

4 + (-2) = 2

Updated distance:

C = 2
```

Relaxation progressively improves the known shortest distances.

# 🗁 Why Bellman-Ford Uses V - 1 Passes

A shortest path in a graph without a negative-weight cycle never needs to repeat a vertex.

A simple path containing \(V\) vertices has at most:

$$
V-1
$$

edges.

Each complete pass relaxes every edge.

After the first pass, shortest paths containing one edge can be discovered.

After the second pass, shortest paths containing up to two edges can be discovered.

This continues until the algorithm has processed paths containing up to \(V-1\) edges.

Therefore, at most:

$$
V-1
$$

passes are required to calculate all shortest distances when no reachable negative-weight cycle exists.

# 🗁 Bellman-Ford Initialization

Initially, all vertices have an infinite distance except the source.

$$
dist[source]=0
$$

$$
dist[v]=\infty
$$

For every other vertex \(v\).

The predecessor of each vertex is initially undefined.

Example:

```text
Source = A

A = 0
B = ∞
C = ∞
D = ∞
```

The algorithm then begins relaxing edges.

# 🗁 Bellman-Ford Workflow

The algorithm follows these steps:

1. Initialize all distances to infinity.
2. Set the source distance to zero.
3. Repeat the relaxation process \(V-1\) times.
4. During each pass, examine every edge.
5. Update distances when a shorter path is discovered.
6. Stop early if a complete pass makes no updates.
7. Perform one additional pass to detect negative-weight cycles.
8. Return shortest distances and predecessor information if no reachable negative cycle exists.

```mermaid
flowchart TD
    A([Start]) --> B["Initialize distances"]
    B --> C["Set source distance to zero"]
    C --> D["Repeat up to V - 1 passes"]
    D --> E["Relax every edge"]
    E --> F{"Any distance updated?"}
    F -->|No| G["Stop relaxation early"]
    F -->|Yes| H{"More passes remaining?"}
    H -->|Yes| D
    H -->|No| I["Perform negative-cycle check"]
    G --> I
    I --> J{"Any edge can still be relaxed?"}
    J -->|Yes| K["Reachable negative cycle detected"]
    J -->|No| L["Return shortest distances and paths"]
```

# 🗁 Bellman-Ford Example

Consider the following graph:

```mermaid
graph LR
    A((A)) -->|4| B((B))
    A -->|5| C((C))
    B -->|-2| C
    B -->|6| D((D))
    C -->|3| D
```

Source:

```text
A
```

For demonstration, process edges in this order:

```text
A → B (4)
A → C (5)
B → C (-2)
B → D (6)
C → D (3)
```

**Initial distances**

| Vertex | Distance |
|---|---:|
| A | 0 |
| B | ∞ |
| C | ∞ |
| D | ∞ |

**First pass**

Relax A → B:

$$
0+4=4
$$

Update B to 4.

Relax A → C:

$$
0+5=5
$$

Update C to 5.

Relax B → C:

$$
4+(-2)=2
$$

Update C to 2.

Relax B → D:

$$
4+6=10
$$

Update D to 10.

Relax C → D:

$$
2+3=5
$$

Update D to 5.

Distances after the first pass:

| Vertex | Distance |
|---|---:|
| A | 0 |
| B | 4 |
| C | 2 |
| D | 5 |

**Second pass**

Every edge is examined again.

No edge produces a shorter distance.

Therefore, no updates occur.

The algorithm can stop early.

**Negative-cycle detection**

Examine every edge one more time.

If any reachable edge can still be relaxed, a reachable negative-weight cycle exists.

In this example, no edge can be relaxed.

Final distances:

| Vertex | Shortest Distance |
|---|---:|
| A | 0 |
| B | 4 |
| C | 2 |
| D | 5 |

# 🗁 Bellman-Ford Implementation in TypeScript

A convenient representation for Bellman-Ford is an edge list.

Each edge contains:

* `from`: source vertex.
* `to`: destination vertex.
* `weight`: edge weight.

```typescript
type WeightedEdge<T> = {
  from: T;
  to: T;
  weight: number;
};

type BellmanFordResult<T> = {
  distances: Map<T, number>;
  parents: Map<T, T | null>;
};

function bellmanFord<T>(
  vertices: T[],
  edges: WeightedEdge<T>[],
  start: T
): BellmanFordResult<T> {
  const uniqueVertices = new Set(vertices);

  if (!uniqueVertices.has(start)) {
    throw new Error("Source vertex does not exist");
  }

  for (const edge of edges) {
    if (
      !uniqueVertices.has(edge.from) ||
      !uniqueVertices.has(edge.to)
    ) {
      throw new Error("Edge references an unknown vertex");
    }

    if (!Number.isFinite(edge.weight)) {
      throw new Error("Edge weight must be finite");
    }
  }

  const distances = new Map<T, number>();
  const parents = new Map<T, T | null>();

  for (const vertex of uniqueVertices) {
    distances.set(vertex, Infinity);
    parents.set(vertex, null);
  }

  distances.set(start, 0);

  const vertexCount = uniqueVertices.size;

  // Relax every edge at most V - 1 times.
  for (let i = 0; i < vertexCount - 1; i++) {
    let updated = false;

    for (const edge of edges) {
      const fromDistance = distances.get(edge.from)!;

      // Ignore unreachable vertices.
      if (fromDistance === Infinity) {
        continue;
      }

      const candidate =
        fromDistance + edge.weight;

      if (candidate < distances.get(edge.to)!) {
        distances.set(edge.to, candidate);
        parents.set(edge.to, edge.from);

        updated = true;
      }
    }

    // No updates means all shortest distances are stable.
    if (!updated) {
      break;
    }
  }

  // Detect a negative-weight cycle reachable from the source.
  for (const edge of edges) {
    const fromDistance = distances.get(edge.from)!;

    if (fromDistance === Infinity) {
      continue;
    }

    if (
      fromDistance + edge.weight <
      distances.get(edge.to)!
    ) {
      throw new Error(
        "Reachable negative-weight cycle detected"
      );
    }
  }

  return {
    distances,
    parents
  };
}
```

This implementation:

* Supports positive, zero, and negative finite edge weights.
* Ignores unreachable vertices during relaxation.
* Uses early termination when no distances change.
* Detects negative-weight cycles reachable from the source.
* Tracks predecessors for path reconstruction.

A negative-weight cycle that cannot be reached from the source does not affect the source's shortest-path results and is intentionally ignored.

# 🗁 Bellman-Ford Usage Example

```typescript
const vertices = ["A", "B", "C", "D"];

const edges: WeightedEdge<string>[] = [
  { from: "A", to: "B", weight: 4 },
  { from: "A", to: "C", weight: 5 },
  { from: "B", to: "C", weight: -2 },
  { from: "B", to: "D", weight: 6 },
  { from: "C", to: "D", weight: 3 }
];

const result = bellmanFord(
  vertices,
  edges,
  "A"
);

console.log([...result.distances]);

// [
//   ["A", 0],
//   ["B", 4],
//   ["C", 2],
//   ["D", 5]
// ]
```

# 🗁 Negative-Weight Cycle Detection

A negative-weight cycle is a cycle whose total edge weight is negative.

Consider:

```mermaid
graph LR
    A((A)) -->|2| B((B))
    B -->|-4| C((C))
    C -->|1| A
```

The cycle weight is:

$$
2+(-4)+1=-1
$$

Every traversal around this cycle decreases the total path cost.

Consequently, a shortest path involving this cycle has no finite minimum.

The path cost can continue decreasing:

```text
First traversal:  -1
Second traversal: -2
Third traversal:  -3
Fourth traversal: -4
```

Bellman-Ford detects this condition by checking whether any reachable edge can still be relaxed after \(V-1\) passes.

# 🗁 Why the Additional Pass Detects Negative Cycles

Without a reachable negative-weight cycle, every shortest path can be represented using at most \(V-1\) edges.

After \(V-1\) complete relaxation passes, no further improvement should be possible.

If an edge can still improve a distance, the improvement must depend on a path containing a repeated vertex.

That repeated vertex implies a cycle.

For the improvement to continue, the cycle must have a negative total weight.

The additional pass therefore detects reachable negative-weight cycles.

# 🗁 Reconstructing the Shortest Path

The predecessor Map records the previous vertex on the currently best-known path.

A destination's path can be reconstructed by following its predecessors until the source is reached.

```typescript
function reconstructBellmanFordPath<T>(
  parents: Map<T, T | null>,
  destination: T
): T[] {
  if (!parents.has(destination)) {
    return [];
  }

  const path: T[] = [];
  let current: T | null = destination;

  while (current !== null) {
    path.push(current);
    current = parents.get(current) ?? null;
  }

  return path.reverse();
}
```

Usage:

```typescript
const path = reconstructBellmanFordPath(
  result.parents,
  "D"
);

console.log(path);

// ["A", "B", "C", "D"]
```

The total path cost is:

$$
4+(-2)+3=5
$$

An unreachable destination has a null predecessor and therefore produces an empty path with this implementation.

# 🗁 Bellman-Ford Complexity Analysis

Let:

* \(V\) = number of vertices.
* \(E\) = number of edges.

**Time Complexity**

The algorithm performs at most \(V-1\) complete passes over all edges.

Each pass takes:

$$
O(E)
$$

Therefore:

$$
O((V-1)E)
$$

The additional negative-cycle detection pass takes:

$$
O(E)
$$

The total worst-case time complexity is:

$$
\boxed{O(VE)}
$$

Early termination can reduce the actual execution time when distances stabilize quickly, but it does not improve the worst-case complexity.

**Space Complexity**

The distance Map stores one entry per vertex:

$$
O(V)
$$

The predecessor Map also stores one entry per vertex:

$$
O(V)
$$

The algorithm does not need to copy the edge list.

Its auxiliary space complexity is:

$$
\boxed{O(V)}
$$

The input edge list itself requires:

$$
O(E)
$$

space.

# 🗁 Bellman-Ford vs Dijkstra

Both algorithms solve the single-source shortest-path problem, but their supported edge weights and performance differ.

| Characteristic | Bellman-Ford | Dijkstra |
|---|---|---|
| Algorithm strategy | Repeated relaxation | Greedy |
| Negative edges | Supported | Not supported |
| Negative-cycle detection | Yes, reachable cycles | No |
| Typical representation | Edge list | Adjacency list |
| Binary heap required | No | Commonly used |
| Time complexity | \(O(VE)\) | \(O((V+E)\log V)\) |
| Auxiliary space | \(O(V)\) | \(O(V+E)\) with lazy heap |
| Best use | Negative edge weights | Non-negative edge weights |

# 🗁 Bellman-Ford Applications

**Network Routing**

Distance-vector routing protocols use repeated exchange and improvement of route information. The Routing Information Protocol (RIP) is based on the distance-vector approach and uses hop count as its metric.

**Currency Arbitrage**

Currency exchange rates can be transformed into edge weights using:

$$
w(u,v)=-\log(rate(u,v))
$$

A profitable exchange cycle corresponds to a negative-weight cycle, subject to the modeled rates and transaction assumptions.

**Financial Modeling**

Negative costs, credits, discounts, and adjustments can be represented as negative edge weights in a graph.

**Dependency and Cost Optimization**

Bellman-Ford can solve shortest-path problems in systems where transitions have negative costs but reachable negative cycles are absent.

# 🗁 Common Bellman-Ford Mistakes

* Performing fewer than \(V-1\) passes without a valid early-termination condition.
* Forgetting the additional negative-cycle detection pass.
* Treating every negative edge as a negative cycle.
* Reporting an unreachable negative cycle as affecting the source.
* Relaxing edges from vertices whose distances are infinity.
* Forgetting to update predecessor information.
* Assuming edge processing order changes the final correct result.
* Using an undirected negative-weight edge without recognizing that it creates a negative cycle by traversing the edge in both directions.
* Confusing the number of vertices with the number of edges when calculating the pass count.
* Returning ordinary shortest distances when a reachable negative-weight cycle makes them undefined.

# 🗁 Summary

Bellman-Ford is a single-source shortest-path algorithm that supports negative edge weights and detects reachable negative-weight cycles.

Its key characteristics are:

* Initializes the source distance to zero and all other distances to infinity.
* Relaxes every edge repeatedly.
* Requires at most \(V-1\) complete relaxation passes.
* Uses an additional pass to detect reachable negative-weight cycles.
* Supports path reconstruction using predecessor information.
* Has a worst-case time complexity of \(O(VE)\).
* Requires \(O(V)\) auxiliary space.

Use Bellman-Ford when negative edge weights are possible or negative-cycle detection is required. For graphs containing only non-negative edge weights, Dijkstra is generally more efficient.
