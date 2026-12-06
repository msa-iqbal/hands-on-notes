# Dijkstra's Algorithm

Dijkstra's Algorithm is a greedy shortest-path algorithm that finds the minimum-cost paths from a single source vertex to all reachable vertices in a weighted Graph with non-negative edge weights.

It repeatedly selects the unprocessed vertex with the smallest tentative distance and relaxes its outgoing edges.

Dijkstra's Algorithm is widely used in:

* GPS navigation.
* Road and transportation routing.
* Network routing protocols.
* Telecommunications.
* Robotics and path planning.
* Game development.
* Logistics and delivery optimization.

# 🗁 Dijkstra's Algorithm Fundamentals

Dijkstra's Algorithm solves the **Single-Source Shortest Path** problem.

Given a weighted Graph and a source vertex, it calculates the shortest known distance from the source to every reachable vertex.

Consider:

```mermaid id="d8f3ka"
graph LR
    A((A)) ---|4| B((B))
    A ---|2| C((C))
    C ---|1| B
    B ---|5| D((D))
    C ---|8| D
    B ---|3| E((E))
    D ---|2| E
```

Starting from A, the shortest distances are:

| Vertex | Shortest Distance |
|---|---:|
| A | 0 |
| B | 3 |
| C | 2 |
| D | 8 |
| E | 6 |

For example, the shortest path from A to B is:

```text id="n3m9qv"
A → C → B
```

Its total cost is:

$$
2+1=3
$$

The direct edge from A to B has a cost of 4, so the indirect path is shorter.

# 🗁 Greedy Strategy

Dijkstra's Algorithm follows a greedy strategy.

At each iteration, it chooses the unprocessed vertex with the smallest tentative distance.

The selected vertex is considered finalized because, with non-negative edge weights, no alternative path through another unprocessed vertex can produce a smaller distance.

The algorithm then relaxes all outgoing edges of that vertex.

This process continues until all reachable vertices have been finalized or the priority queue becomes empty.

# 🗁 Distance Initialization

Initially, the algorithm does not know the shortest distance to any vertex except the source.

Therefore, distances are initialized as follows:

$$
dist[source]=0
$$

$$
dist[v]=\infty
$$

For every other vertex \(v\).

The predecessor of each vertex is initially undefined.

Example:

```text id="k8n4fr"
Source = A

Distance:

A = 0
B = ∞
C = ∞
D = ∞
E = ∞
```

Infinity represents an unknown or currently unreachable distance.

# 🗁 Edge Relaxation

Relaxation updates a vertex's distance when a shorter path is discovered.

For an edge:

$$
u \rightarrow v
$$

with weight:

$$
w(u,v)
$$

Calculate:

$$
candidate=dist[u]+w(u,v)
$$

If:

$$
candidate<dist[v]
$$

Update:

$$
dist[v]=candidate
$$

And record:

$$
parent[v]=u
$$

Example:

```text id="y42vps"
Current distances:

A = 0
B = ∞
C = ∞

Current vertex:
A

Outgoing edges:

A → B, weight 4
A → C, weight 2

Updated distances:

B = 4
C = 2
```

The algorithm continues by selecting C because it has the smallest tentative distance.

# 🗁 Priority Queue

A Priority Queue efficiently selects the vertex with the smallest tentative distance.

Dijkstra commonly uses a Min-Heap-based Priority Queue.

Each entry contains:

```typescript
type QueueEntry<T> = {
  vertex: T;
  distance: number;
};
```

The queue prioritizes the smallest distance.

Example:

```text id="9qz3xd"
Priority Queue:

[
  { vertex: C, distance: 2 },
  { vertex: B, distance: 4 }
]
```

Vertex C is extracted first.

The priority queue avoids repeatedly scanning every vertex to find the smallest tentative distance.

# 🗁 Dijkstra's Algorithm Workflow

1. Initialize all distances to infinity.
2. Set the source distance to zero.
3. Insert the source into the Min-Heap.
4. Extract the vertex with the smallest distance.
5. Ignore the entry if it is outdated.
6. Relax all outgoing edges.
7. Insert improved distances into the priority queue.
8. Repeat until the queue becomes empty.

```mermaid id="s3cx8n"
flowchart TD
    A([Start]) --> B["Initialize distances to infinity"]
    B --> C["Set source distance to zero"]
    C --> D["Insert source into Min-Heap"]
    D --> E{"Priority Queue empty?"}
    E -->|Yes| F["Return shortest distances"]
    E -->|No| G["Extract minimum-distance entry"]
    G --> H{"Entry outdated?"}
    H -->|Yes| E
    H -->|No| I["Examine outgoing edges"]
    I --> J["Calculate candidate distances"]
    J --> K{"Candidate improves distance?"}
    K -->|Yes| L["Update distance and parent"]
    L --> M["Insert updated entry"]
    M --> E
    K -->|No| E
```

# 🗁 Dijkstra's Algorithm Example

Consider the following weighted Graph:

```mermaid id="m3x5qd"
graph LR
    A((A)) ---|4| B((B))
    A ---|2| C((C))
    C ---|1| B
    B ---|5| D((D))
    C ---|8| D
    B ---|3| E((E))
    D ---|2| E
```

Source vertex:

```text id="7wr2nq"
A
```

Initial distances:

| Vertex | Distance |
|---|---:|
| A | 0 |
| B | ∞ |
| C | ∞ |
| D | ∞ |
| E | ∞ |

**Step: Process A**

Outgoing edges:

* A → B = 4
* A → C = 2

Updated distances:

| Vertex | Distance |
|---|---:|
| A | 0 |
| B | 4 |
| C | 2 |
| D | ∞ |
| E | ∞ |

Priority queue:

```text id="n4h3gs"
C(2), B(4)
```

**Step: Process C**

C has the smallest tentative distance.

Outgoing edges:

* C → B = 1
* C → D = 8

Relax C → B:

$$
2+1=3
$$

The previous distance to B was 4.

Update:

$$
dist[B]=3
$$

Relax C → D:

$$
2+8=10
$$

Update:

$$
dist[D]=10
$$

Current distances:

| Vertex | Distance |
|---|---:|
| A | 0 |
| B | 3 |
| C | 2 |
| D | 10 |
| E | ∞ |

**Step: Process B**

B has the smallest current tentative distance.

Outgoing edges:

* B → D = 5
* B → E = 3

Relax B → D:

$$
3+5=8
$$

The previous distance was 10.

Update:

$$
dist[D]=8
$$

Relax B → E:

$$
3+3=6
$$

Update:

$$
dist[E]=6
$$

Current distances:

| Vertex | Distance |
|---|---:|
| A | 0 |
| B | 3 |
| C | 2 |
| D | 8 |
| E | 6 |

**Step: Process E**

E has distance 6.

There are no outgoing edges that improve another distance.

The algorithm continues.

**Step: Process D**

D has distance 8.

Its edge to E has weight 2:

$$
8+2=10
$$

The existing distance to E is 6, so no update occurs.

The queue eventually becomes empty.

Final distances:

| Vertex | Shortest Distance |
|---|---:|
| A | 0 |
| B | 3 |
| C | 2 |
| D | 8 |
| E | 6 |

# 🗁 Dijkstra's Algorithm with a Min-Heap

The following implementation uses a binary Min-Heap.

It assumes the `BinaryHeap<T>` implementation introduced in the Heap section:

* Constructor accepts a comparator.
* `insert(value)` adds an element.
* `extract()` removes and returns the highest-priority element, or `undefined` when empty.
* `isEmpty()` checks whether the heap is empty.

The comparator returns a negative value when its first argument has higher priority.

```typescript
type WeightedEdge<T> = {
  to: T;
  weight: number;
};

type WeightedGraph<T> =
  Map<T, WeightedEdge<T>[]>;

type DijkstraResult<T> = {
  distances: Map<T, number>;
  parents: Map<T, T | null>;
};

type QueueEntry<T> = {
  vertex: T;
  distance: number;
};

function dijkstra<T>(
  graph: WeightedGraph<T>,
  start: T
): DijkstraResult<T> {
  if (!graph.has(start)) {
    throw new Error("Source vertex does not exist");
  }

  const distances = new Map<T, number>();
  const parents = new Map<T, T | null>();

  // Include vertices that appear only as destinations.
  const vertices = new Set<T>(graph.keys());

  for (const edges of graph.values()) {
    for (const edge of edges) {
      vertices.add(edge.to);
    }
  }

  // Initialize distances and validate weights.
  for (const vertex of vertices) {
    distances.set(vertex, Infinity);
    parents.set(vertex, null);
  }

  for (const edges of graph.values()) {
    for (const edge of edges) {
      if (!Number.isFinite(edge.weight) || edge.weight < 0) {
        throw new Error(
          "Dijkstra requires finite, non-negative edge weights"
        );
      }
    }
  }

  distances.set(start, 0);

  const priorityQueue = new BinaryHeap<QueueEntry<T>>(
    (a, b) => a.distance - b.distance
  );

  priorityQueue.insert({
    vertex: start,
    distance: 0
  });

  while (!priorityQueue.isEmpty()) {
    const current = priorityQueue.extract()!;

    const { vertex, distance } = current;

    // Ignore outdated priority-queue entries.
    if (distance !== distances.get(vertex)) {
      continue;
    }

    for (const edge of graph.get(vertex) ?? []) {
      const candidate = distance + edge.weight;

      if (candidate < distances.get(edge.to)!) {
        distances.set(edge.to, candidate);
        parents.set(edge.to, vertex);

        priorityQueue.insert({
          vertex: edge.to,
          distance: candidate
        });
      }
    }
  }

  return {
    distances,
    parents
  };
}
```

This implementation uses lazy deletion: whenever a distance improves, a new queue entry is inserted. Older entries are discarded when extracted.

The implementation validates all graph edge weights, including edges that may not be reachable from the source.

# 🗁 Dijkstra Usage Example

```typescript
const graph: WeightedGraph<string> = new Map([
  [
    "A",
    [
      { to: "B", weight: 4 },
      { to: "C", weight: 2 }
    ]
  ],
  [
    "B",
    [
      { to: "D", weight: 5 },
      { to: "E", weight: 3 }
    ]
  ],
  [
    "C",
    [
      { to: "B", weight: 1 },
      { to: "D", weight: 8 }
    ]
  ],
  [
    "D",
    [
      { to: "E", weight: 2 }
    ]
  ],
  ["E", []]
]);

const result = dijkstra(graph, "A");

console.log([...result.distances]);

// [
//   ["A", 0],
//   ["B", 3],
//   ["C", 2],
//   ["D", 8],
//   ["E", 6]
// ]
```

# 🗁 Reconstructing the Shortest Path

Dijkstra's Algorithm can also return the actual shortest path using the predecessor Map.

```typescript
function reconstructDijkstraPath<T>(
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
const path = reconstructDijkstraPath(
  result.parents,
  "D"
);

console.log(path);
// ["A", "C", "B", "D"]
```

The total path weight is:

$$
2+1+5=8
$$

An empty path indicates that the destination was not present in the predecessor Map.

# 🗁 Dijkstra with an Array-Based Priority Selection

A Min-Heap is not mandatory.

For small or dense graphs, a simple implementation can repeatedly scan all unprocessed vertices and select the one with the smallest tentative distance.

```typescript
function dijkstraArray<T>(
  graph: WeightedGraph<T>,
  start: T
): Map<T, number> {
  if (!graph.has(start)) {
    throw new Error("Source vertex does not exist");
  }

  const vertices = new Set<T>(graph.keys());

  for (const edges of graph.values()) {
    for (const edge of edges) {
      vertices.add(edge.to);

      if (!Number.isFinite(edge.weight) || edge.weight < 0) {
        throw new Error("Invalid Dijkstra edge weight");
      }
    }
  }

  const distances = new Map<T, number>();
  const visited = new Set<T>();

  for (const vertex of vertices) {
    distances.set(vertex, Infinity);
  }

  distances.set(start, 0);

  while (visited.size < vertices.size) {
    let current: T | undefined;
    let minimumDistance = Infinity;

    for (const vertex of vertices) {
      if (
        !visited.has(vertex) &&
        distances.get(vertex)! < minimumDistance
      ) {
        current = vertex;
        minimumDistance = distances.get(vertex)!;
      }
    }

    if (current === undefined) {
      break;
    }

    visited.add(current);

    for (const edge of graph.get(current) ?? []) {
      if (visited.has(edge.to)) {
        continue;
      }

      const candidate =
        minimumDistance + edge.weight;

      if (candidate < distances.get(edge.to)!) {
        distances.set(edge.to, candidate);
      }
    }
  }

  return distances;
}
```

This version is simpler but has a higher time complexity for sparse graphs.

# 🗁 Dijkstra Complexity Analysis

Let:

* \(V\) represent the number of vertices.
* \(E\) represent the number of edges.

**Binary Heap Implementation**

Using an adjacency list and a binary Min-Heap with lazy deletion:

$$
T(V,E)=O((V+E)\log V)
$$

For a connected graph, this is commonly expressed as:

$$
O(E\log V)
$$

The distance map, predecessor map, and priority queue require:

$$
S(V,E)=O(V+E)
$$

**Array-Based Implementation**

Selecting the minimum-distance vertex by scanning all vertices requires:

$$
O(V)
$$

per selection.

Across all vertices:

$$
O(V^2)
$$

Edge relaxation adds \(O(E)\), giving:

$$
T(V,E)=O(V^2+E)
$$

Since \(E\leq V^2\) for a simple graph, this is commonly written as:

$$
O(V^2)
$$

# 🗁 Dijkstra with an Adjacency Matrix

When the Graph is dense, an adjacency matrix combined with array-based minimum selection can be practical.

Its main characteristics are:

| Operation | Complexity |
|---|---:|
| Find minimum-distance vertex | \(O(V)\) |
| Repeat for all vertices | \(O(V^2)\) |
| Scan each matrix row | \(O(V^2)\) |
| Total Time | \(O(V^2)\) |
| Matrix Storage | \(O(V^2)\) |

The matrix representation provides constant-time edge-weight lookup.

# 🗁 Dijkstra and Negative Weights

Dijkstra's Algorithm does not correctly support negative edge weights.

Its greedy finalization rule depends on the assumption that extending a path cannot reduce its total cost through a negative edge.

Consider:

```mermaid
graph LR
    A((A)) -->|2| B((B))
    A -->|5| C((C))
    C -->|-10| B
```

Initially, the tentative distances are:

```text
A = 0
B = 2
C = 5
```

Dijkstra selects B first because its tentative distance is 2.

It finalizes B.

Then C is processed, revealing another route to B:

$$
5+(-10)=-5
$$

The newly discovered route is shorter than the previously finalized distance.

This violates Dijkstra's greedy assumption.

Use Bellman-Ford when negative edge weights are allowed.

# 🗁 Early Termination for a Single Destination

If only one destination is required, Dijkstra can stop when that destination is extracted from the priority queue with its current best distance.

The important condition is that the extracted entry must not be outdated.

```typescript
if (distance !== distances.get(vertex)) {
  continue;
}

if (vertex === destination) {
  break;
}
```

At this point, the destination's shortest distance is finalized because all edge weights are non-negative.

This optimization can reduce unnecessary exploration when the destination is reached early.

# 🗁 Common Dijkstra Mistakes

* Using Dijkstra with negative edge weights.
* Forgetting to initialize the source distance to zero.
* Selecting vertices without considering their current tentative distances.
* Forgetting to relax outgoing edges.
* Failing to discard outdated priority-queue entries.
* Updating distances when the candidate is larger than the current distance.
* Confusing tentative distances with finalized distances.
* Forgetting to update predecessor information.
* Using a Max-Heap instead of a Min-Heap.
* Assuming the algorithm returns the actual path without reconstruction.
* Failing to handle unreachable vertices.
* Using `Array.shift()` repeatedly for large priority or traversal queues.
* Forgetting that an undirected weighted edge must be stored in both directions.

# 🗁 Summary

Dijkstra's Algorithm is a greedy single-source shortest-path algorithm for weighted graphs with non-negative edge weights.

Its important characteristics include:

* Uses a Min-Heap or minimum-selection strategy.
* Relaxes outgoing edges to improve tentative distances.
* Finds shortest distances from one source to every reachable vertex.
* Supports path reconstruction using predecessor information.
* Runs in \(O((V+E)\log V)\) time with a binary heap and adjacency list.
* Uses \(O(V+E)\) auxiliary space with a lazy-deletion heap implementation.
* Does not correctly support negative edge weights.

Dijkstra is one of the most important algorithms for practical shortest-path problems and weighted network routing.
