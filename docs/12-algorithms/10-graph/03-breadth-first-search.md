# Breadth-First Search (BFS)

Breadth-First Search (BFS) is a graph traversal algorithm that explores vertices level by level, visiting all immediate neighbors of a vertex before moving to the next level.

BFS uses a **Queue** data structure to maintain the order in which vertices are processed.

It is commonly used for:

* Finding shortest paths in unweighted graphs.
* Traversing graphs and trees.
* Finding connected components.
* Checking graph connectivity.
* Level-order traversal.
* Finding the minimum number of steps between states.
* Exploring networks and relationships.

# 🗁 BFS Fundamentals

BFS starts from a selected source vertex and explores its neighbors before exploring vertices farther away.

Consider this graph:

```mermaid
graph TD
    A((A)) --- B((B))
    A --- C((C))
    B --- D((D))
    B --- E((E))
    C --- F((F))
    C --- G((G))
```

Starting from vertex A, BFS visits vertices in this order:

```text
A → B → C → D → E → F → G
```

The traversal happens level by level:

| Level | Vertices |
|---|---|
| 0 | A |
| 1 | B, C |
| 2 | D, E, F, G |

The exact order among vertices at the same level depends on the order in which neighbors are stored.

# 🗁 Why BFS Uses a Queue

A Queue follows the First-In, First-Out (FIFO) principle.

The first vertex inserted is the first vertex removed.

BFS uses this behavior to ensure that vertices closer to the source are processed before vertices farther away.

For example:

```text
Initial Queue:
[A]

Process A:
Queue = [B, C]

Process B:
Queue = [C, D, E]

Process C:
Queue = [D, E, F, G]
```

The queue maintains the correct traversal order.

# 🗁 BFS Algorithm Workflow

The general BFS workflow is:

1. Select a starting vertex.
2. Mark the starting vertex as visited.
3. Insert it into the queue.
4. Remove the front vertex from the queue.
5. Process the removed vertex.
6. Visit each unvisited neighbor.
7. Mark each newly discovered neighbor as visited and enqueue it.
8. Repeat until the queue becomes empty.

```mermaid
flowchart TD
    A([Start]) --> B["Select source vertex"]
    B --> C["Mark source as visited"]
    C --> D["Enqueue source"]
    D --> E{"Queue empty?"}
    E -->|Yes| F([End])
    E -->|No| G["Dequeue vertex"]
    G --> H["Process vertex"]
    H --> I["Find unvisited neighbors"]
    I --> J["Mark neighbors visited"]
    J --> K["Enqueue neighbors"]
    K --> E
```

# 🗁 Visited Set

A visited set tracks vertices that have already been discovered.

Without a visited set, BFS may repeatedly process the same vertices.

Consider a cyclic graph:

```mermaid
graph LR
    A((A)) --- B((B))
    B --- C((C))
    C --- A
```

Starting from A:

* A discovers B and C.
* B encounters A, but A is already visited.
* C encounters A, but A is already visited.

The visited set prevents unnecessary repeated processing and infinite traversal.

A vertex should be marked as visited when it is enqueued, not when it is dequeued. This ensures that the same vertex is not inserted multiple times by different neighbors.

# 🗁 BFS Using Adjacency List

The following implementation uses an adjacency list represented by a Map.

```typescript
function bfs<T>(
  graph: Map<T, T[]>,
  start: T
): T[] {
  if (!graph.has(start)) {
    return [];
  }

  const visited = new Set<T>();
  const queue: T[] = [];
  const result: T[] = [];

  let head = 0;

  visited.add(start);
  queue.push(start);

  while (head < queue.length) {
    const vertex = queue[head++];

    result.push(vertex);

    for (const neighbor of graph.get(vertex) ?? []) {
      if (!visited.has(neighbor)) {
        visited.add(neighbor);
        queue.push(neighbor);
      }
    }
  }

  return result;
}
```

Example:

```typescript
const graph = new Map<string, string[]>([
  ["A", ["B", "C"]],
  ["B", ["A", "D", "E"]],
  ["C", ["A", "F", "G"]],
  ["D", ["B"]],
  ["E", ["B"]],
  ["F", ["C"]],
  ["G", ["C"]]
]);

console.log(bfs(graph, "A"));
// ["A", "B", "C", "D", "E", "F", "G"]
```

The implementation uses an array with a moving head index instead of repeatedly calling `shift()`.

Calling `shift()` on a JavaScript array generally requires moving the remaining elements, whereas advancing an index takes constant time.

# 🗁 BFS Using a Generic Graph Class

The following implementation works with the undirected adjacency-list Graph introduced earlier.

```typescript
class Graph<T> {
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

  getNeighbors(vertex: T): T[] {
    return [
      ...(this.adjacencyList.get(vertex) ?? [])
    ];
  }

  getVertices(): T[] {
    return [...this.adjacencyList.keys()];
  }
}

function breadthFirstSearch<T>(
  graph: Graph<T>,
  start: T
): T[] {
  const visited = new Set<T>();
  const queue: T[] = [];
  const traversal: T[] = [];

  let head = 0;

  if (!graph.getVertices().includes(start)) {
    return traversal;
  }

  visited.add(start);
  queue.push(start);

  while (head < queue.length) {
    const current = queue[head++];

    traversal.push(current);

    for (const neighbor of graph.getNeighbors(current)) {
      if (visited.has(neighbor)) {
        continue;
      }

      visited.add(neighbor);
      queue.push(neighbor);
    }
  }

  return traversal;
}
```

Usage:

```typescript
const graph = new Graph<string>();

graph.addEdge("A", "B");
graph.addEdge("A", "C");
graph.addEdge("B", "D");
graph.addEdge("B", "E");
graph.addEdge("C", "F");
graph.addEdge("C", "G");

console.log(breadthFirstSearch(graph, "A"));
// ["A", "B", "C", "D", "E", "F", "G"]
```

For production implementations, the starting vertex can also be validated through a dedicated `hasVertex()` method rather than retrieving and scanning all vertices.

# 🗁 BFS Traversal Example

Consider this graph:

```mermaid
graph TD
    A((A)) --- B((B))
    A --- C((C))
    B --- D((D))
    B --- E((E))
    C --- F((F))
    E --- G((G))
```

Starting from A:

| Step | Current Vertex | Newly Discovered | Queue |
|---:|---|---|---|
| 1 | A | B, C | B, C |
| 2 | B | D, E | C, D, E |
| 3 | C | F | D, E, F |
| 4 | D | None | E, F |
| 5 | E | G | F, G |
| 6 | F | None | G |
| 7 | G | None | Empty |

Final traversal:

```text
A → B → C → D → E → F → G
```

# 🗁 BFS Shortest Path

One of the most important applications of BFS is finding the shortest path in an unweighted Graph.

BFS explores vertices according to their distance from the source.

Therefore, the first time BFS discovers a vertex, it has found a path with the minimum number of edges from the source.

Consider:

```mermaid
graph LR
    A((A)) --- B((B))
    A --- C((C))
    B --- D((D))
    C --- D
    D --- E((E))
    B --- F((F))
```

Possible paths from A to E:

```text
A → B → D → E
A → C → D → E
```

Both paths contain three edges.

BFS finds a shortest path by storing each discovered vertex's predecessor.

# 🗁 Shortest Path Implementation

```typescript
type BFSPathResult<T> = {
  distance: Map<T, number>;
  parent: Map<T, T | null>;
};

function bfsShortestPaths<T>(
  graph: Map<T, T[]>,
  start: T
): BFSPathResult<T> {
  const distance = new Map<T, number>();
  const parent = new Map<T, T | null>();

  if (!graph.has(start)) {
    return { distance, parent };
  }

  const queue: T[] = [start];
  let head = 0;

  distance.set(start, 0);
  parent.set(start, null);

  while (head < queue.length) {
    const current = queue[head++];

    for (const neighbor of graph.get(current) ?? []) {
      if (distance.has(neighbor)) {
        continue;
      }

      distance.set(
        neighbor,
        distance.get(current)! + 1
      );

      parent.set(neighbor, current);
      queue.push(neighbor);
    }
  }

  return { distance, parent };
}
```

The `distance` Map stores the minimum number of edges from the source to each reachable vertex.

The `parent` Map stores the predecessor used to discover each vertex.

# 🗁 Reconstructing a Shortest Path

The predecessor information can be used to reconstruct a path from the source to a destination.

```typescript
function reconstructPath<T>(
  parent: Map<T, T | null>,
  destination: T
): T[] {
  if (!parent.has(destination)) {
    return [];
  }

  const path: T[] = [];
  let current: T | null = destination;

  while (current !== null) {
    path.push(current);
    current = parent.get(current) ?? null;
  }

  return path.reverse();
}
```

Usage:

```typescript
const graph = new Map<string, string[]>([
  ["A", ["B", "C"]],
  ["B", ["A", "D"]],
  ["C", ["A", "D"]],
  ["D", ["B", "C", "E"]],
  ["E", ["D"]]
]);

const result = bfsShortestPaths(graph, "A");

console.log(result.distance.get("E"));
// 3

console.log(reconstructPath(result.parent, "E"));
// ["A", "B", "D", "E"]
```

If multiple shortest paths exist, the reconstructed path depends on the order in which neighbors are processed.

# 🗁 BFS Level-Order Traversal

BFS naturally processes vertices level by level.

This makes it useful for tree level-order traversal and finding the minimum number of steps between states.

A level-order traversal can group vertices by their distance from the source.

```typescript
function bfsLevels<T>(
  graph: Map<T, T[]>,
  start: T
): T[][] {
  if (!graph.has(start)) {
    return [];
  }

  const visited = new Set<T>([start]);
  const queue: T[] = [start];
  const levels: T[][] = [];

  let head = 0;

  while (head < queue.length) {
    const levelSize = queue.length - head;
    const currentLevel: T[] = [];

    for (let i = 0; i < levelSize; i++) {
      const current = queue[head++];

      currentLevel.push(current);

      for (const neighbor of graph.get(current) ?? []) {
        if (!visited.has(neighbor)) {
          visited.add(neighbor);
          queue.push(neighbor);
        }
      }
    }

    levels.push(currentLevel);
  }

  return levels;
}
```

Usage:

```typescript
const graph = new Map<string, string[]>([
  ["A", ["B", "C"]],
  ["B", ["A", "D", "E"]],
  ["C", ["A", "F"]],
  ["D", ["B"]],
  ["E", ["B"]],
  ["F", ["C"]]
]);

console.log(bfsLevels(graph, "A"));

// [
//   ["A"],
//   ["B", "C"],
//   ["D", "E", "F"]
// ]
```

The `levelSize` variable ensures that only vertices belonging to the current level are processed during each iteration.

# 🗁 BFS for Disconnected Graphs

A standard BFS starting from one vertex visits only the vertices reachable from that source.

If a Graph is disconnected, some vertices may remain unvisited.

To traverse every component, iterate over all vertices and start a new BFS whenever an unvisited vertex is encountered.

```typescript
function bfsAllComponents<T>(
  graph: Map<T, T[]>
): T[][] {
  const visited = new Set<T>();
  const components: T[][] = [];

  for (const start of graph.keys()) {
    if (visited.has(start)) {
      continue;
    }

    const queue: T[] = [start];
    const component: T[] = [];

    let head = 0;

    visited.add(start);

    while (head < queue.length) {
      const current = queue[head++];

      component.push(current);

      for (const neighbor of graph.get(current) ?? []) {
        if (!visited.has(neighbor)) {
          visited.add(neighbor);
          queue.push(neighbor);
        }
      }
    }

    components.push(component);
  }

  return components;
}
```

Example:

```typescript
const graph = new Map<string, string[]>([
  ["A", ["B"]],
  ["B", ["A"]],
  ["C", ["D"]],
  ["D", ["C"]],
  ["E", []]
]);

console.log(bfsAllComponents(graph));

// [
//   ["A", "B"],
//   ["C", "D"],
//   ["E"]
// ]
```

For an undirected Graph, this identifies its connected components.

For a directed Graph, it identifies groups reachable from individual traversal roots, not necessarily strongly connected components.

# 🗁 BFS Complexity Analysis

Let:

* \(V\) represent the number of vertices.
* \(E\) represent the number of edges.

For an adjacency-list representation:

| Operation | Complexity |
|---|---|
| Initialize visited set | \(O(V)\) worst case |
| Enqueue each vertex | \(O(V)\) |
| Dequeue each vertex | \(O(V)\) |
| Examine adjacency lists | \(O(E)\) |
| Total Time Complexity | \(O(V+E)\) |
| Auxiliary Space Complexity | \(O(V)\) |

Therefore:

$$
T(V,E)=O(V+E)
$$

$$
S(V)=O(V)
$$

Each vertex is discovered and enqueued at most once, and each adjacency-list entry is examined at most once.

For an adjacency matrix, examining the neighbors of each vertex requires scanning an entire row.

Therefore:

$$
T(V)=O(V^2)
$$

# 🗁 BFS Applications

**Shortest Path in Unweighted Graphs**

BFS finds a minimum-edge path between a source and reachable destinations.

**Social Network Connections**

BFS can identify users within a specific number of connection levels.

**Network Broadcasting**

A message can be propagated level by level through connected devices.

**Web Crawling**

BFS can explore links from a starting page, prioritizing pages by link distance.

**Puzzle Solving**

BFS can find the minimum number of moves in problems where each move has equal cost.

**Connected Components**

BFS can identify connected components in an undirected Graph.

**Tree Level-Order Traversal**

BFS visits tree nodes one level at a time.

# 🗁 BFS vs DFS

| Feature | BFS | DFS |
|---|---|---|
| Full Name | Breadth-First Search | Depth-First Search |
| Traversal Strategy | Level by level | Depth first |
| Main Data Structure | Queue | Stack or recursion |
| Shortest Path in Unweighted Graph | Yes | Not guaranteed |
| Memory Usage | Can be high for wide graphs | Can be high for deep graphs |
| Time Complexity | \(O(V+E)\) | \(O(V+E)\) |
| Common Applications | Shortest paths, levels | Cycle detection, topological sorting |

Both algorithms are fundamental graph traversal techniques, but they solve different classes of problems efficiently.

# 🗁 Common BFS Mistakes

* Using a Stack instead of a Queue.
* Forgetting to track visited vertices.
* Marking vertices visited only after dequeuing them.
* Using `Array.shift()` repeatedly on large queues.
* Assuming one BFS traversal visits every vertex in a disconnected Graph.
* Assuming BFS finds shortest paths in weighted Graphs with arbitrary edge weights.
* Forgetting to store predecessor information when path reconstruction is required.
* Confusing traversal order with shortest-path distance.
* Assuming a particular order among neighbors without considering adjacency-list ordering.

# 🗁 Summary

Breadth-First Search is a fundamental graph traversal algorithm that explores vertices level by level using a Queue.

Its important characteristics include:

* Uses FIFO queue processing.
* Tracks discovered vertices using a visited set.
* Runs in \(O(V+E)\) time with adjacency lists.
* Uses \(O(V)\) auxiliary space.
* Finds shortest paths in unweighted graphs.
* Supports level-order traversal and connected-component discovery.
* Can be adapted to reconstruct shortest paths and calculate distances.

BFS provides the foundation for more advanced graph algorithms and practical network traversal problems.
