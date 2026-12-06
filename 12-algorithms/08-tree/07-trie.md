# Trie

A **Trie**, also called a **Prefix Tree**, is a tree-based data structure used to store and retrieve strings efficiently.

Unlike a Binary Search Tree, which organizes values according to comparisons between complete keys, a Trie organizes strings character by character.

Each path from the root represents a sequence of characters. A node can indicate whether the sequence represented by that path forms a complete stored word.

Tries are particularly useful for:

* Prefix searching.
* Autocomplete systems.
* Dictionary implementations.
* Spell checkers.
* Search suggestions.
* Word games.
* IP routing and longest-prefix matching.

# 🗁 Learning Objectives

By the end of this document, you should understand:

* What a Trie is and how it works.
* How Trie nodes represent characters and prefixes.
* How to insert, search, and delete words.
* How prefix searching works.
* How to implement a Trie in TypeScript.
* How to analyze Trie complexity.
* When to use a Trie instead of a hash table or BST.

# 🗁 Trie Fundamentals

A Trie stores strings by sharing common prefixes.

Consider these words:

```text
car
cat
care
dog
```

A Trie represents their shared prefixes using common nodes.

```mermaid
flowchart TD
    R["Root"] --> C["c"]
    C --> A["a"]
    A --> R1["r"]
    R1 --> E["e · End"]
    A --> T["t · End"]
    R1 --> End["End: car"]
    R --> D["d"]
    D --> O["o"]
    O --> G["g · End"]
```

The diagram illustrates the character paths. A terminal marker indicates that a complete word ends at that node.

The words `car` and `care` share the path `c → a → r`.

The word `cat` shares the prefix `ca` but branches at the next character.

# 🗁 Trie Node Structure

A Trie node generally contains:

* A collection of child nodes.
* A flag indicating whether a complete word ends at the node.

A basic TypeScript representation:

```typescript
class TrieNode {
  children: Map<string, TrieNode> = new Map();

  isEndOfWord = false;
}
```

The root node does not represent a character. It serves as the starting point for every stored word.

Each child edge represents one character.

# 🗁 How a Trie Works

A Trie processes strings one character at a time.

For example, inserting `cat` follows these steps:

1. Start at the root.
2. Find or create the child for `c`.
3. Find or create the child for `a`.
4. Find or create the child for `t`.
5. Mark the final node as the end of a word.

The resulting structure:

```mermaid
flowchart TD
    R["Root"] --> C["c"]
    C --> A["a"]
    A --> T["t · End of word"]
```

If `car` is inserted afterward, the existing `c` and `a` nodes are reused.

Only the missing `r` node needs to be created.

# 🗁 Prefix Sharing

Prefix sharing is the main advantage of a Trie.

Suppose the following words are stored:

```text
app
apple
application
apply
apt
```

Their common prefix `ap` is represented once.

```mermaid
flowchart TD
    R["Root"] --> A["a"]
    A --> P["p"]
    P --> P1["p · End"]
    P1 --> L["l"]
    L --> E["e · End"]
    L --> I["i"]
    I --> C["c"]
    C --> A2["a"]
    A2 --> T["t"]
    T --> I2["i"]
    I2 --> O["o"]
    O --> N["n · End"]
    P1 --> Y["y · End"]
    P --> T2["t"]
    T2 --> End["End: apt"]
```

Common prefixes reduce duplicated character storage compared with storing every word independently.

Actual memory consumption depends on the number of nodes, child references, and the child-container implementation.

# 🗁 Types of Tries

Several Trie variants exist.

**Standard Trie**

Stores one character per node and represents words through character paths.

**Compressed Trie**

Combines chains of single-child nodes into edges containing multiple characters.

**Radix Tree**

A compressed prefix tree that stores keys using variable-length edge labels. It is commonly used for efficient prefix-based indexing.

**Ternary Search Trie**

Stores characters using three references:

* Left: smaller character.
* Middle: next character.
* Right: larger character.

**Binary Trie**

Stores keys as sequences of bits rather than ordinary characters. It is useful in specialized applications such as IP address processing.

# 🗁 Trie Operations

The fundamental Trie operations are:

| Operation | Purpose |
|---|---|
| Insert | Add a word |
| Search | Check whether a complete word exists |
| Starts With | Check whether a prefix exists |
| Delete | Remove a stored word |
| Prefix Search | Find words matching a prefix |
| Enumerate | Retrieve stored words |

# 🗁 Insertion

Insertion creates missing character nodes and marks the final node as a complete word.

TypeScript implementation:

```typescript
class TrieNode {
  children = new Map<string, TrieNode>();
  isEndOfWord = false;
}

class Trie {
  private root = new TrieNode();

  insert(word: string): void {
    let current = this.root;

    for (const character of word) {
      let child = current.children.get(character);

      if (child === undefined) {
        child = new TrieNode();
        current.children.set(character, child);
      }

      current = child;
    }

    current.isEndOfWord = true;
  }
}
```

The implementation reuses existing nodes whenever a prefix is already present.

**Complexity:**

Let `L` be the length of the inserted word.

* Time: O(L) expected with a hash-based child map.
* Auxiliary space: O(L) in the worst case for newly created nodes.

The complexity is independent of the number of stored words, assuming expected constant-time child lookup.

# 🗁 Searching

Searching follows the character path from the root.

If any required child does not exist, the word is absent.

If every character exists, the final node must also have `isEndOfWord === true`.

This distinction is essential because a stored prefix is not necessarily a complete word.

Implementation:

```typescript
search(word: string): boolean {
  let current = this.root;

  for (const character of word) {
    const child = current.children.get(character);

    if (child === undefined) {
      return false;
    }

    current = child;
  }

  return current.isEndOfWord;
}
```

For example, if `apple` is stored:

* Searching `apple` returns `true`.
* Searching `app` returns `false` unless `app` was independently inserted.
* Searching `application` returns `false` unless that complete word exists.

**Complexity:**

* Time: O(L).
* Auxiliary space: O(1).

# 🗁 Prefix Searching

Prefix searching checks whether a character path exists.

Unlike complete-word searching, it does not require the final node to be marked as the end of a word.

Implementation:

```typescript
startsWith(prefix: string): boolean {
  let current = this.root;

  for (const character of prefix) {
    const child = current.children.get(character);

    if (child === undefined) {
      return false;
    }

    current = child;
  }

  return true;
}
```

Suppose the Trie contains:

```text
apple
application
apply
```

Then:

| Prefix | Result |
|---|---|
| `app` | true |
| `appl` | true |
| `apple` | true |
| `application` | true |
| `apt` | false |

**Complexity:**

* Time: O(P), where `P` is the prefix length.
* Auxiliary space: O(1).

# 🗁 Complete Trie Implementation

The following implementation combines insertion, searching, prefix searching, deletion, and prefix-based word enumeration.

```typescript
class TrieNode {
  children = new Map<string, TrieNode>();
  isEndOfWord = false;
}

class Trie {
  private root = new TrieNode();

  insert(word: string): void {
    let current = this.root;

    for (const character of word) {
      let child = current.children.get(character);

      if (child === undefined) {
        child = new TrieNode();
        current.children.set(character, child);
      }

      current = child;
    }

    current.isEndOfWord = true;
  }

  search(word: string): boolean {
    const node = this.findNode(word);

    return node !== undefined && node.isEndOfWord;
  }

  startsWith(prefix: string): boolean {
    return this.findNode(prefix) !== undefined;
  }

  private findNode(
    text: string
  ): TrieNode | undefined {
    let current = this.root;

    for (const character of text) {
      const child = current.children.get(character);

      if (child === undefined) {
        return undefined;
      }

      current = child;
    }

    return current;
  }

  delete(word: string): boolean {
    if (!this.search(word)) {
      return false;
    }

    const remove = (
      node: TrieNode,
      index: number
    ): boolean => {
      if (index === word.length) {
        node.isEndOfWord = false;
      } else {
        const character = word[index];
        const child = node.children.get(character);

        if (child === undefined) {
          return false;
        }

        const shouldRemoveChild = remove(
          child,
          index + 1
        );

        if (shouldRemoveChild) {
          node.children.delete(character);
        }
      }

      return (
        !node.isEndOfWord &&
        node.children.size === 0
      );
    };

    remove(this.root, 0);

    return true;
  }

  wordsWithPrefix(prefix: string): string[] {
    const startNode = this.findNode(prefix);

    if (startNode === undefined) {
      return [];
    }

    const results: string[] = [];

    const collect = (
      node: TrieNode,
      currentWord: string
    ): void => {
      if (node.isEndOfWord) {
        results.push(currentWord);
      }

      for (const [character, child] of node.children) {
        collect(child, currentWord + character);
      }
    };

    collect(startNode, prefix);

    return results;
  }
}
```

Example usage:

```typescript
const trie = new Trie();

trie.insert("apple");
trie.insert("application");
trie.insert("apply");
trie.insert("app");

console.log(trie.search("app"));
// true

console.log(trie.search("ap"));
// false

console.log(trie.startsWith("appl"));
// true

console.log(trie.wordsWithPrefix("app"));
// ["app", "apple", "application", "apply"]

console.log(trie.delete("apple"));
// true

console.log(trie.search("apple"));
// false

console.log(trie.search("application"));
// true
```

The deletion algorithm removes unnecessary nodes only when they no longer represent a stored word or support another stored word.

# 🗁 Deletion

Deleting a word requires more care than simply removing its final character node.

Consider these stored words:

```text
car
care
cat
```

Deleting `car` must not remove the shared path `c → a → r`, because `care` still depends on it.

The correct procedure is:

1. Confirm that the complete word exists.
2. Remove its terminal marker.
3. Move backward through the word's path.
4. Remove a node only if it has no children and is not the end of another word.
5. Stop when a node is still needed by another word.

Example:

```mermaid
flowchart TD
    R["Root"] --> C["c"]
    C --> A["a"]
    A --> R1["r"]
    R1 --> E["e · End"]
    A --> T["t · End"]
```

After deleting `car`, the node representing `r` remains because it is still required for `care`.

**Complexity:**

Let `L` be the length of the word.

* Time: O(L).
* Auxiliary space: O(L) for recursive traversal.

An iterative implementation can perform deletion using O(1) auxiliary space if it maintains an explicit path structure or uses another suitable traversal strategy.

# 🗁 Prefix-Based Word Enumeration

A Trie can efficiently retrieve all stored words beginning with a particular prefix.

For example:

```text
Stored words:
apple
application
apply
banana
band
```

Query:

```text
Prefix: app
```

Result:

```text
apple
application
apply
```

The algorithm first traverses the prefix, then performs a depth-first traversal of the matching subtree.

Let:

* `P` be the prefix length.
* `K` be the total number of characters visited while enumerating matching words.
* `R` be the number of returned words.

The traversal takes O(P + K) time, excluding the cost of copying result strings. Building the returned strings can add work proportional to their total output length.

# 🗁 Trie Traversal

Trie traversal commonly uses Depth-First Search (DFS).

DFS explores one branch completely before moving to another branch.

```mermaid
flowchart TD
    A["Root"] --> B["a"]
    A --> C["b"]
    B --> D["p"]
    D --> E["p"]
    C --> F["a"]
    F --> G["n"]
```

A traversal can:

* Collect complete words.
* Count stored words.
* Find all words sharing a prefix.
* Identify the longest stored word.
* Support dictionary operations.

The order of results depends on the child-container iteration order. If alphabetical ordering is required, sort child characters before traversing them.

# 🗁 Trie Complexity Analysis

Let:

* `N` be the number of stored words.
* `L` be the length of a word.
* `P` be the length of a prefix.
* `V` be the number of Trie nodes.
* `Σ` be the alphabet size.

| Operation | Time Complexity | Auxiliary Space |
|---|---|---|
| Insert | O(L) expected | O(L) worst case |
| Search | O(L) expected | O(1) |
| Prefix search | O(P) expected | O(1) |
| Delete | O(L) expected | O(L) recursive |
| Prefix enumeration | O(P + K) | Depends on output and traversal |
| Full traversal | O(V) | O(H) recursive |

`H` represents the maximum Trie depth.

The expected-time qualification applies to implementations using hash-based child maps. With fixed-size arrays indexed by characters, child lookup can be O(1), but each node may require more memory.

# 🗁 Trie Space Complexity

Trie memory consumption depends on the number of distinct prefixes rather than simply the number of stored words.

Suppose the stored words are:

```text
car
care
careful
cat
```

Many characters are shared, so the Trie does not need to duplicate every common prefix.

In the worst case, when there are no shared prefixes, the total number of nodes is proportional to the sum of all word lengths.

If `S` is the total number of characters across all inserted words:

$$
V = O(S)
$$

The actual memory cost also includes:

* Node objects.
* Child maps or arrays.
* Character keys.
* References.
* Runtime-specific object overhead.

# 🗁 Trie vs Hash Table

| Feature | Trie | Hash Table |
|---|---|---|
| Exact search | O(L) expected | O(L) expected to hash the key |
| Prefix search | Efficient | Usually requires scanning keys |
| Ordered traversal | Naturally supported with ordered children | Not inherently supported |
| Shared prefixes | Reuses common paths | Usually stores independent keys |
| Memory usage | Can be high for sparse branches | Depends on hashing and capacity |
| Wildcard matching | Can be supported through traversal | Requires additional logic |

A hash table is often preferable for exact-key lookup.

A Trie is more appropriate when prefix-based queries are important.

# 🗁 Trie vs Binary Search Tree

| Feature | Trie | Binary Search Tree |
|---|---|---|
| Organization | Character paths | Key comparisons |
| Search complexity | O(L) expected | O(log N) when balanced |
| Prefix lookup | Efficient | Requires additional traversal |
| Key type | Commonly strings or sequences | Any comparable key |
| Shared prefixes | Explicitly represented | Not explicitly shared |
| Ordering | Character-based traversal | Key comparison order |

A balanced BST is useful for general ordered keys.

A Trie is especially useful for string-oriented workloads.

# 🗁 Compressed Trie

A standard Trie stores one character per edge.

This can create long chains of nodes when many words have few shared prefixes.

A compressed Trie combines consecutive single-child nodes into one edge containing multiple characters.

Standard representation:

```mermaid
flowchart TD
    A["Root"] --> B["c"]
    B --> C["a"]
    C --> D["r"]
    D --> E["e"]
```

Compressed representation:

```mermaid
flowchart TD
    A["Root"] --> B["care"]
```

In practice, branching points and word-ending positions must remain represented so that stored keys can still be distinguished.

**Advantages:**

* Fewer nodes.
* Reduced pointer overhead.
* Potentially lower memory consumption.
* Fewer traversal steps for long non-branching paths.

**Trade-offs:**

* More complicated insertion and deletion.
* Edge splitting and merging.
* More complex prefix matching.

# 🗁 Common Trie Applications

**Autocomplete**

A search interface can locate a prefix and retrieve matching suggestions.

**Dictionary Search**

A Trie supports efficient word lookup and prefix-based word enumeration.

**Spell Checking**

A dictionary Trie can help identify valid words and support prefix-based suggestions.

**Search Engines**

Prefix indexes can support query suggestions as users type.

**IP Routing**

Binary prefix trees and specialized compressed structures can support address-prefix lookup.

**Word Games**

Games involving word construction can use a Trie to determine whether a partial character sequence can lead to a valid word.

# 🗁 Common Mistakes

* Treating every existing character path as a complete word.
* Forgetting to mark the final node as an end of a word.
* Deleting shared prefix nodes that are still required.
* Removing a terminal marker without considering longer words.
* Assuming a Trie always consumes less memory than other structures.
* Ignoring character normalization and case sensitivity.
* Forgetting that Unicode characters can have different representations.
* Assuming child iteration is automatically alphabetical.
* Confusing standard Tries with compressed Tries and Radix Trees.

# 🗁 Best Practices

* Use a `Map` for flexible character sets.
* Use fixed-size child arrays when the alphabet is small and predictable.
* Define case-sensitivity rules explicitly.
* Normalize input consistently when the application requires it.
* Preserve shared prefixes during deletion.
* Separate complete-word search from prefix search.
* Use compressed representations when memory overhead becomes significant.
* Consider iterative traversal when recursion depth could become large.
* Measure actual memory and performance before selecting a Trie over a hash-based alternative.

# 🗁 Summary

A Trie is a tree-based data structure that stores strings through shared character prefixes.

Its main characteristics include:

* Character-by-character organization.
* Shared prefix paths.
* Efficient insertion and searching.
* Efficient prefix lookup.
* Word termination markers.
* Support for prefix-based enumeration.

For a word of length `L`, insertion, search, and deletion take O(L) expected time when child lookup uses a hash map.

Tries are particularly valuable in autocomplete, dictionaries, spell checking, and other applications where prefix operations are central.

The next document explores **Segment Trees**, which efficiently support range queries and updates over arrays.
