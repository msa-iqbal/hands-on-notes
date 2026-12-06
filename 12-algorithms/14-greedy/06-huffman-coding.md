# Huffman Coding

Huffman Coding is a lossless data compression algorithm that assigns variable-length binary codes to symbols according to their frequencies.

Frequently occurring symbols receive shorter codes, while less frequent symbols receive longer codes. This reduces the total number of bits required to represent data without losing information.

Huffman Coding is a classic greedy algorithm because it repeatedly combines the two least-frequent nodes to construct an optimal prefix-code tree.

It is widely used in compression concepts and has influenced formats and systems such as DEFLATE, although practical compression formats often combine Huffman coding with other techniques.

# 🗁 Learning Objectives

By the end of this document, you should be able to:

* Understand lossless compression and prefix codes.
* Explain how Huffman Coding constructs a binary tree.
* Build a Huffman tree using a min-heap.
* Generate binary codes for symbols.
* Encode and decode data.
* Prove the greedy choice behind Huffman Coding.
* Analyze time and space complexity.
* Understand limitations and practical applications.

# 🗁 What Is Huffman Coding?

Huffman Coding is a compression technique that represents symbols using binary codewords of different lengths.

Consider the following text:

```text
AAAAABBBCCDE
```

The symbol frequencies are:

| Symbol | Frequency |
|---|---:|
| A | 5 |
| B | 3 |
| C | 2 |
| D | 1 |
| E | 1 |

A fixed-length encoding for five distinct symbols requires at least three bits per symbol because:

\[
2^2 < 5 \leq 2^3
\]

For 12 symbols, this requires:

\[
12 \times 3 = 36 \text{ bits}
\]

Huffman Coding assigns shorter codes to more frequent symbols and longer codes to less frequent symbols.

One possible Huffman code is:

| Symbol | Code | Frequency |
|---|---|---:|
| A | 11 | 5 |
| B | 00 | 3 |
| C | 10 | 2 |
| D | 010 | 1 |
| E | 011 | 1 |

The total encoded size is:

\[
(5 \times 2) +
(3 \times 2) +
(2 \times 2) +
(1 \times 3) +
(1 \times 3)
= 24 \text{ bits}
\]

This reduces the representation from 36 bits to 24 bits, excluding the additional information required to store or transmit the code tree.

# 🗁 Lossless Compression

Lossless compression reduces data size while preserving the original information exactly.

The original data can be reconstructed from its compressed representation.

Examples include:

* Text compression.
* File compression.
* Structured data compression.
* Image formats that preserve exact pixel values.
* General-purpose compression algorithms.

Huffman Coding is lossless because every symbol receives a uniquely decodable code.

# 🗁 Prefix Codes

A prefix code is a code in which no codeword is the prefix of another codeword.

For example, consider:

```text
A = 0
B = 10
C = 110
D = 111
```

This is a valid prefix code.

No codeword is the beginning of another complete codeword.

An invalid example would be:

```text
A = 0
B = 01
C = 11
```

Here, the code for A is a prefix of the code for B.

Prefix codes allow a decoder to identify symbol boundaries without requiring separators between encoded symbols.

# 🗁 Why Prefix Codes Matter

Consider this encoded sequence:

```text
010110
```

Using the valid prefix code:

```text
A = 0
B = 10
C = 110
D = 111
```

It can be decoded as:

```text
A B C
```

The decoder reads bits from left to right and identifies a symbol whenever it reaches a leaf in the decoding tree.

This property makes Huffman codes unambiguous.

# 🗁 Huffman Tree

Huffman Coding represents codewords using a binary tree.

* Each leaf represents a symbol.
* Each leaf stores its frequency.
* Internal nodes store the sum of their children's frequencies.
* The left edge represents `0`.
* The right edge represents `1`.

A codeword is obtained by following the path from the root to a symbol's leaf.

For example:

```mermaid
flowchart TD
    R["Root: 12"] -->|"0"| L["6"]
    R -->|"1"| A["A: 5"]
    L -->|"0"| B["B: 3"]
    L -->|"1"| C["C: 2"]
```

The resulting codes are:

```text
A = 1
B = 00
C = 01
```

The exact code assignments depend on tie-breaking decisions and left/right child placement. Different valid Huffman trees can produce different codewords while achieving the same optimal encoded length.

# 🗁 Huffman Coding Algorithm

The algorithm uses a min-heap ordered by node frequency.

The steps are:

1. Count the frequency of every symbol.
2. Create one leaf node for each distinct symbol.
3. Insert all leaf nodes into a min-heap.
4. Extract the two nodes with the lowest frequencies.
5. Create a new internal node containing their combined frequency.
6. Set the extracted nodes as its children.
7. Insert the new node back into the heap.
8. Repeat until only one node remains.
9. Treat the remaining node as the root of the Huffman tree.
10. Generate codes by traversing the tree.

The final tree represents an optimal binary prefix code for the given symbol frequencies.

# 🗁 Algorithm Flow

```mermaid
flowchart TD
    A([Start]) --> B[Read input data]
    B --> C[Calculate symbol frequencies]
    C --> D[Create leaf nodes]
    D --> E[Insert nodes into min-heap]
    E --> F{More than one node?}
    F -- No --> G[Remaining node is root]
    F -- Yes --> H[Extract two minimum-frequency nodes]
    H --> I[Create parent with combined frequency]
    I --> J[Insert parent into min-heap]
    J --> F
    G --> K[Traverse tree to generate codes]
    K --> L[Encode input data]
    L --> M([End])
```

# 🗁 Node Representation in TypeScript

Each node contains:

* An optional symbol.
* A frequency.
* A left child.
* A right child.

Leaf nodes represent actual symbols. Internal nodes represent combined frequencies and do not contain symbols.

```typescript
type HuffmanNode = {
  symbol?: string;
  frequency: number;
  left?: HuffmanNode;
  right?: HuffmanNode;
};
```

A node is a leaf when both children are absent.

```typescript
function isLeaf(node: HuffmanNode): boolean {
  return node.left === undefined &&
    node.right === undefined;
}
```

# 🗁 Min-Heap Implementation

A min-heap allows efficient retrieval of the two lowest-frequency nodes.

```typescript
class MinHeap<T> {
  private items: T[] = [];

  constructor(
    private readonly compare: (a: T, b: T) => number,
  ) {}

  get size(): number {
    return this.items.length;
  }

  insert(value: T): void {
    this.items.push(value);
    this.siftUp(this.items.length - 1);
  }

  extract(): T | undefined {
    if (this.items.length === 0) {
      return undefined;
    }

    const root = this.items[0];
    const last = this.items.pop()!;

    if (this.items.length > 0) {
      this.items[0] = last;
      this.siftDown(0);
    }

    return root;
  }

  private siftUp(index: number): void {
    while (index > 0) {
      const parent = Math.floor((index - 1) / 2);

      if (
        this.compare(
          this.items[index],
          this.items[parent],
        ) >= 0
      ) {
        break;
      }

      [
        this.items[index],
        this.items[parent],
      ] = [
        this.items[parent],
        this.items[index],
      ];

      index = parent;
    }
  }

  private siftDown(index: number): void {
    const length = this.items.length;

    while (true) {
      const left = index * 2 + 1;
      const right = index * 2 + 2;

      let smallest = index;

      if (
        left < length &&
        this.compare(
          this.items[left],
          this.items[smallest],
        ) < 0
      ) {
        smallest = left;
      }

      if (
        right < length &&
        this.compare(
          this.items[right],
          this.items[smallest],
        ) < 0
      ) {
        smallest = right;
      }

      if (smallest === index) {
        break;
      }

      [
        this.items[index],
        this.items[smallest],
      ] = [
        this.items[smallest],
        this.items[index],
      ];

      index = smallest;
    }
  }
}
```

# 🗁 Building the Huffman Tree

The tree-building function accepts a frequency map.

It creates leaf nodes and repeatedly combines the two lowest-frequency nodes.

```typescript
function buildHuffmanTree(
  frequencies: Map<string, number>,
): HuffmanNode | undefined {
  if (frequencies.size === 0) {
    return undefined;
  }

  const heap = new MinHeap<HuffmanNode>(
    (a, b) =>
      a.frequency - b.frequency ||
      (a.symbol ?? "").localeCompare(b.symbol ?? ""),
  );

  for (const [symbol, frequency] of frequencies) {
    if (
      !Number.isSafeInteger(frequency) ||
      frequency <= 0
    ) {
      throw new Error(
        `Invalid frequency for symbol: ${symbol}`,
      );
    }

    heap.insert({
      symbol,
      frequency,
    });
  }

  while (heap.size > 1) {
    const left = heap.extract()!;
    const right = heap.extract()!;

    const parent: HuffmanNode = {
      frequency: left.frequency + right.frequency,
      left,
      right,
    };

    heap.insert(parent);
  }

  return heap.extract();
}
```

The left and right children correspond to the two extracted nodes. Their ordering does not affect optimality, although it affects the exact binary codes generated.

# 🗁 Generating Huffman Codes

Once the tree is constructed, traverse it recursively.

* Moving left appends `0`.
* Moving right appends `1`.
* Reaching a leaf records the code for that symbol.

```typescript
function generateHuffmanCodes(
  root: HuffmanNode,
): Map<string, string> {
  const codes = new Map<string, string>();

  function traverse(
    node: HuffmanNode,
    prefix: string,
  ): void {
    if (isLeaf(node)) {
      if (node.symbol === undefined) {
        throw new Error(
          "Leaf node must contain a symbol.",
        );
      }

      // A single-symbol alphabet needs a non-empty code.
      codes.set(
        node.symbol,
        prefix.length > 0 ? prefix : "0",
      );

      return;
    }

    if (node.left !== undefined) {
      traverse(node.left, prefix + "0");
    }

    if (node.right !== undefined) {
      traverse(node.right, prefix + "1");
    }
  }

  traverse(root, "");

  return codes;
}
```

For a tree with multiple symbols, every leaf receives a unique prefix-free code.

For a single-symbol alphabet, the implementation assigns `0` instead of an empty codeword. This ensures that repeated occurrences can still be represented as a sequence of bits.

# 🗁 Counting Symbol Frequencies

The frequency map stores how many times each symbol appears.

The following implementation operates on Unicode code points rather than UTF-16 code units.

```typescript
function countFrequencies(
  input: string,
): Map<string, number> {
  const frequencies = new Map<string, number>();

  for (const symbol of input) {
    frequencies.set(
      symbol,
      (frequencies.get(symbol) ?? 0) + 1,
    );
  }

  return frequencies;
}
```

For example:

```typescript
const frequencies = countFrequencies(
  "AAAAABBBCCDE",
);

console.log(frequencies);
```

Expected frequencies:

```text
A: 5
B: 3
C: 2
D: 1
E: 1
```

This implementation treats Unicode code points as symbols. It does not automatically normalize Unicode text or combine multiple code points into a single user-perceived grapheme.

# 🗁 Encoding Data

Encoding replaces each input symbol with its corresponding Huffman code.

```typescript
function encodeHuffman(
  input: string,
  codes: Map<string, string>,
): string {
  let encoded = "";

  for (const symbol of input) {
    const code = codes.get(symbol);

    if (code === undefined) {
      throw new Error(
        `No Huffman code for symbol: ${symbol}`,
      );
    }

    encoded += code;
  }

  return encoded;
}
```

Example:

```typescript
const input = "AAAAABBBCCDE";

const frequencies = countFrequencies(input);
const root = buildHuffmanTree(frequencies);

if (root === undefined) {
  throw new Error("Cannot encode an empty tree.");
}

const codes = generateHuffmanCodes(root);
const encoded = encodeHuffman(input, codes);

console.log("Codes:", codes);
console.log("Encoded:", encoded);
```

The exact codewords depend on the tree's tie-breaking order. The encoded result will nevertheless have an optimal bit length for the supplied frequencies.

# 🗁 Decoding Data

Decoding follows the Huffman tree from its root.

* Read a `0` and move left.
* Read a `1` and move right.
* When a leaf is reached, emit its symbol.
* Return to the root and continue.

```typescript
function decodeHuffman(
  encoded: string,
  root: HuffmanNode,
): string {
  if (root.left === undefined && root.right === undefined) {
    if (root.symbol === undefined) {
      throw new Error("Invalid single-symbol tree.");
    }

    if (!/^[01]*$/.test(encoded)) {
      throw new Error("Encoded data contains invalid bits.");
    }

    if (encoded.includes("1")) {
      throw new Error("Invalid bit for single-symbol tree.");
    }

    return root.symbol.repeat(encoded.length);
  }

  let current = root;
  let decoded = "";

  for (const bit of encoded) {
    if (bit === "0") {
      if (current.left === undefined) {
        throw new Error("Invalid encoded bit sequence.");
      }

      current = current.left;
    } else if (bit === "1") {
      if (current.right === undefined) {
        throw new Error("Invalid encoded bit sequence.");
      }

      current = current.right;
    } else {
      throw new Error(
        `Invalid encoded bit: ${bit}`,
      );
    }

    if (isLeaf(current)) {
      if (current.symbol === undefined) {
        throw new Error("Invalid leaf node.");
      }

      decoded += current.symbol;
      current = root;
    }
  }

  if (current !== root) {
    throw new Error(
      "Encoded data ends in the middle of a codeword.",
    );
  }

  return decoded;
}
```

The decoder rejects incomplete codewords and invalid paths through the tree.

# 🗁 Complete Encoding and Decoding Example

```typescript
function huffmanEncode(
  input: string,
): {
  root: HuffmanNode | undefined;
  codes: Map<string, string>;
  encoded: string;
} {
  if (input.length === 0) {
    return {
      root: undefined,
      codes: new Map(),
      encoded: "",
    };
  }

  const frequencies = countFrequencies(input);
  const root = buildHuffmanTree(frequencies);

  if (root === undefined) {
    throw new Error("Failed to build Huffman tree.");
  }

  const codes = generateHuffmanCodes(root);
  const encoded = encodeHuffman(input, codes);

  return {
    root,
    codes,
    encoded,
  };
}

const original = "AAAAABBBCCDE";

const result = huffmanEncode(original);

if (result.root === undefined) {
  throw new Error("No tree was generated.");
}

const decoded = decodeHuffman(
  result.encoded,
  result.root,
);

console.log("Original:", original);
console.log("Codes:", result.codes);
console.log("Encoded:", result.encoded);
console.log("Decoded:", decoded);

console.log("Successful:", original === decoded);
```

The final comparison should return:

```text
Successful: true
```

This demonstrates that the encoded sequence can be decoded without losing the original symbols, provided the decoder has the same Huffman tree.

# 🗁 Why Huffman Coding Is Greedy

Huffman Coding repeatedly combines the two least-frequent nodes.

This is a greedy choice because the algorithm makes a locally optimal decision at each iteration.

The decision is to place the two least-frequent symbols or subtrees as siblings at the greatest available depth.

The key property is that an optimal prefix-code tree exists in which the two least-frequent symbols are siblings at the maximum depth.

Combining those two symbols into one temporary symbol reduces the problem to a smaller prefix-code problem.

The process can then be repeated.

# 🗁 Greedy Correctness Proof

Let the two least-frequent symbols be \(a\) and \(b\), with frequencies \(f(a)\) and \(f(b)\).

For a binary prefix-code tree, the weighted path length is:

\[
C(T) =
\sum_{c \in S} f(c)\cdot depth(c)
\]

where:

* \(S\) is the set of symbols.
* \(f(c)\) is the frequency of symbol \(c\).
* \(depth(c)\) is the depth of its leaf.

A fundamental property of optimal binary prefix-code trees is that there exists an optimal tree in which the two least-frequent symbols are sibling leaves at maximum depth.

Why?

If a least-frequent symbol is not at maximum depth, it can be exchanged with a deeper leaf. Because its frequency is no greater than the deeper leaf's frequency, this exchange does not increase the weighted path length.

The two deepest sibling leaves can therefore be assigned to the two least-frequent symbols without increasing cost.

Now combine \(a\) and \(b\) into a single temporary symbol \(z\):

\[
f(z) = f(a) + f(b)
\]

The temporary symbol represents a parent node whose children are \(a\) and \(b\).

Any code assigned to \(z\) can be expanded by appending one bit for \(a\) and the other for \(b\).

The cost of the expanded tree is:

\[
C(T) =
C(T') + f(a) + f(b)
\]

where \(T'\) is the reduced tree containing \(z\).

Because the reduced problem has fewer symbols and the greedy combination preserves the optimal structure, solving the reduced problem optimally and expanding its solution produces an optimal tree for the original problem.

Repeated application of this reduction proves the correctness of Huffman Coding.

# 🗁 Complexity Analysis

Let:

* \(n\) be the number of input symbols.
* \(k\) be the number of distinct symbols.

| Operation | Complexity |
|---|---|
| Count frequencies | \(O(n)\) |
| Create leaf nodes | \(O(k)\) |
| Build initial heap | \(O(k\log k)\) with repeated insertion |
| Combine nodes | \(O(k\log k)\) |
| Generate codes | \(O(k)\) tree traversal, excluding code-string output costs |
| Encode input | \(O(n)\) expected map lookups, plus output construction |
| Decode encoded bits | \(O(B)\), where \(B\) is the encoded bit count |
| Total tree construction | \(O(k\log k)\) |
| Total encoding pipeline | \(O(n + k\log k + B)\) |

The tree contains \(2k-1\) nodes when there are \(k\) distinct symbols.

The tree-building algorithm performs \(k-1\) combinations, each requiring two heap extractions and one insertion.

Therefore:

\[
O(k\log k)
\]

is the standard time complexity for constructing the tree with a binary min-heap.

The auxiliary tree and heap require \(O(k)\) space. The code map and encoded output require additional space.

# 🗁 Compression Ratio

Compression ratio compares the compressed representation with the original representation.

\[
CompressionRatio =
\frac{OriginalSize}{CompressedSize}
\]

A ratio greater than 1 indicates compression.

Percentage space saved is:

\[
SpaceSaved =
\frac{OriginalSize - CompressedSize}
{OriginalSize}
\times 100
\]

For the example:

* Original fixed-length representation: 36 bits.
* Huffman representation: 24 bits.

\[
CompressionRatio = \frac{36}{24} = 1.5
\]

\[
SpaceSaved =
\frac{36-24}{36}\times100
= 33.33\%
\]

This comparison excludes the overhead of storing the frequency table or tree.

In real compression systems, metadata, headers, alignment, and other encoding costs must be included when calculating the actual compression ratio.

# 🗁 Important Implementation Considerations

**Single-symbol input**

If input contains only one distinct symbol, a normal tree traversal would generate an empty code. Assigning `0` provides a non-empty representation.

**Empty input**

An empty input has no symbols and should produce an empty encoding with no tree.

**Frequency validation**

Frequencies should be positive safe integers when represented using JavaScript numbers.

**Deterministic tie-breaking**

Multiple symbols may have equal frequencies. A stable tie-breaking policy makes generated output reproducible.

**Code-tree transmission**

The encoded bit sequence alone is insufficient for decoding if the decoder does not know the Huffman tree. A real format must provide the tree, a canonical code description, or equivalent metadata.

**Bit packing**

A string such as `"010011"` is a convenient educational representation, but it consumes more memory than a packed binary representation. Production encoders typically store bits in bytes.

**Unicode handling**

A compression system must define its symbol model. Unicode code points, UTF-8 bytes, and grapheme clusters are different units and produce different frequency distributions.

# 🗁 Canonical Huffman Coding

Canonical Huffman Coding is a standardized way to assign codewords using the lengths of Huffman codes.

Instead of transmitting the exact left/right structure of the original tree, a format can transmit code lengths and reconstruct the canonical codes deterministically.

Canonical coding offers several benefits:

* Compact tree metadata.
* Deterministic code assignment.
* Easier code-table construction.
* Efficient decoding implementations.

The code lengths preserve the structure required for a prefix code, while canonical ordering determines the actual bit patterns.

# 🗁 Common Mistakes

**Using a max-heap**

Huffman Coding must repeatedly extract the two lowest frequencies. A min-heap is required.

**Assigning fixed-length codes**

Fixed-length encoding ignores symbol frequency differences and loses the primary compression benefit.

**Forgetting to combine frequencies**

The new internal node must contain the sum of its children's frequencies.

**Assuming a specific code table**

Different valid tie-breaking decisions can generate different Huffman codes. Correctness should be evaluated by prefix-free validity and encoded cost, not by matching one particular table.

**Ignoring the single-symbol case**

A one-symbol alphabet requires special handling to avoid an empty codeword.

**Decoding without metadata**

The decoder needs the same tree or an equivalent code description.

**Treating bit strings as compressed bytes**

A textual string of `0` and `1` characters is not the same as a packed binary stream.

**Confusing Huffman coding with complete compression**

Huffman coding optimizes symbol representation based on frequencies. It does not independently perform every stage of a practical compression pipeline.

# 🗁 Practical Applications

Huffman Coding is useful in systems that need efficient lossless representation.

**File compression**

Huffman coding is used as a component in compression formats such as DEFLATE.

**Image compression**

Some image compression formats use Huffman coding to encode symbols generated by earlier transformation and quantization stages.

**Text compression**

Characters or byte values with higher frequencies can receive shorter codewords.

**Data transmission**

Variable-length prefix codes can reduce the number of bits needed to represent data.

**Multimedia encoding**

Huffman coding can encode symbols produced by more complex audio and image compression algorithms.

# 🗁 Practice Exercises

**Beginner**

* Count the frequencies of symbols in a string.
* Build a Huffman tree from a frequency map.
* Generate codes using tree traversal.
* Verify that no codeword is a prefix of another.

**Intermediate**

* Implement complete encoding and decoding.
* Calculate the encoded bit length without constructing the encoded string.
* Handle empty input and single-symbol input.
* Add deterministic tie-breaking for equal frequencies.
* Compare fixed-length encoding with Huffman encoding.

**Advanced**

* Implement canonical Huffman code generation.
* Build a byte-oriented encoder using `Uint8Array`.
* Serialize and deserialize a Huffman tree.
* Implement a decoder that reads packed bits.
* Compare Huffman Coding with arithmetic coding.
* Investigate how Huffman coding is integrated into DEFLATE.

# 🗁 Key Takeaways

* Huffman Coding is a lossless compression algorithm.
* It assigns variable-length binary codes based on symbol frequencies.
* Frequently occurring symbols receive shorter codes.
* Prefix codes ensure unambiguous decoding.
* A min-heap efficiently selects the two least-frequent nodes.
* Repeatedly combining the two minimum-frequency nodes constructs an optimal binary prefix-code tree.
* Tree construction takes \(O(k\log k)\) time for \(k\) distinct symbols.
* Encoding and decoding are linear in their respective input sizes.
* Different optimal trees may produce different valid codewords.
* Real compression formats must also handle metadata, bit packing, and representation details.
