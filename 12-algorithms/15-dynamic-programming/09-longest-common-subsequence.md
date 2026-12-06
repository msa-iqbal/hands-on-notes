# Longest Common Subsequence

The Longest Common Subsequence (LCS) problem is a classic Dynamic Programming problem that finds the longest sequence of elements shared by two sequences while preserving their relative order.

The selected elements do not need to be adjacent.

LCS is widely used in string comparison, version control, file comparison, text analysis, bioinformatics, and sequence similarity algorithms.

# 🗁 What Is a Subsequence?

A subsequence is a sequence that can be obtained by deleting zero or more elements without changing the relative order of the remaining elements.

Consider:

```text
Original sequence: A B C D E F

Valid subsequences:
A C E
B D F
A B E
A B C D E F
```

The following is not a valid subsequence:

```text
E C A
```

The order of the original elements has changed.

A subsequence differs from a substring:

| Property | Subsequence | Substring |
|---|---|---|
| Contiguous elements | Not required | Required |
| Relative order | Preserved | Preserved |
| Elements can be skipped | Yes | No |
| Example from `ABCDE` | `ACE` | `BCD` |

# 🗁 What Is the Longest Common Subsequence?

Given two sequences, find the longest subsequence that appears in both.

Example:

```text
First sequence:  ABCDE
Second sequence: ACE
```

The longest common subsequence is:

```text
ACE
```

Its length is:

\[
LCS("ABCDE", "ACE") = 3
\]

Another example:

```text
First sequence:  ABCBDAB
Second sequence: BDCABA
```

One valid longest common subsequence is:

```text
BCBA
```

Its length is:

\[
LCS("ABCBDAB", "BDCABA") = 4
\]

There can be multiple valid longest common subsequences with the same maximum length.

# 🗁 LCS Problem Definition

Given two sequences:

\[
X = x_1, x_2, \ldots, x_m
\]

\[
Y = y_1, y_2, \ldots, y_n
\]

Find a sequence `Z` such that:

* `Z` is a subsequence of `X`.
* `Z` is a subsequence of `Y`.
* The length of `Z` is maximum.

The objective is:

\[
\max |Z|
\]

# 🗁 Dynamic Programming State

Define:

\[
DP[i][j] =
\text{length of the LCS of the first } i
\text{ elements of } X
\text{ and first } j \text{ elements of } Y
\]

The two dimensions represent prefixes of the input sequences.

The table has:

\[
(m+1) \times (n+1)
\]

entries because it includes empty prefixes.

# 🗁 LCS Recurrence Relation

There are two possible situations.

**Current elements match**

If:

\[
X[i-1] = Y[j-1]
\]

The matching elements can extend the LCS of the previous prefixes.

\[
DP[i][j] = DP[i-1][j-1] + 1
\]

**Current elements do not match**

If:

\[
X[i-1] \neq Y[j-1]
\]

The optimal solution must exclude at least one of the current elements.

\[
DP[i][j] =
\max(DP[i-1][j], DP[i][j-1])
\]

The complete recurrence is:

\[
DP[i][j] =
\begin{cases}
0 & i=0 \text{ or } j=0\\
DP[i-1][j-1]+1 & X[i-1]=Y[j-1]\\
\max(DP[i-1][j],DP[i][j-1]) & \text{otherwise}
\end{cases}
\]

# 🗁 Base Cases

If either sequence is empty, the LCS length is zero.

\[
DP[0][j] = 0
\]

\[
DP[i][0] = 0
\]

Implementation initialization:

```typescript
const dp: number[][] = Array.from(
  { length: m + 1 },
  () => new Array<number>(n + 1).fill(0)
);
```

# 🗁 LCS Algorithm Visualization

```mermaid
flowchart TD
    A["Start at dp[i][j]"] --> B{"Are current elements equal?"}
    B -->|Yes| C["dp[i][j] = dp[i-1][j-1] + 1"]
    B -->|No| D["Compare dp[i-1][j] and dp[i][j-1]"]
    D --> E["Take the maximum"]
    C --> F["Continue to next state"]
    E --> F
```

# 🗁 LCS Implementation Using TypeScript

The following implementation calculates the length of the longest common subsequence.

```typescript id="j7cwca"
function longestCommonSubsequence(
  first: string,
  second: string
): number {
  const m = first.length;
  const n = second.length;

  const dp: number[][] = Array.from(
    { length: m + 1 },
    () => new Array<number>(n + 1).fill(0)
  );

  for (let i = 1; i <= m; i++) {
    for (let j = 1; j <= n; j++) {
      if (first[i - 1] === second[j - 1]) {
        dp[i][j] = dp[i - 1][j - 1] + 1;
      } else {
        dp[i][j] = Math.max(
          dp[i - 1][j],
          dp[i][j - 1]
        );
      }
    }
  }

  return dp[m][n];
}

console.log(
  longestCommonSubsequence("ABCDE", "ACE")
); // 3

console.log(
  longestCommonSubsequence("ABCBDAB", "BDCABA")
); // 4
```

**Complexity analysis**

Let:

* `m` be the length of the first string.
* `n` be the length of the second string.

Then:

* Time complexity: \(O(mn)\).
* Auxiliary space complexity: \(O(mn)\).

Every DP state is calculated once using constant-time operations.

# 🗁 Building the LCS DP Table

Consider:

```text
First:  ABC
Second: AC
```

The DP table is:

| | Empty | A | C |
|---|---:|---:|---:|
| Empty | 0 | 0 | 0 |
| A | 0 | 1 | 1 |
| B | 0 | 1 | 1 |
| C | 0 | 1 | 2 |

The final answer is:

\[
DP[3][2] = 2
\]

The longest common subsequence is:

```text
AC
```

# 🗁 Reconstructing the LCS

The DP table contains enough information to recover an actual longest common subsequence.

Start from:

\[
(i,j) = (m,n)
\]

Follow these rules:

* If the current elements match, include the element and move diagonally.
* If they do not match, move to the neighboring state with the larger value.
* If both neighboring values are equal, either direction can lead to an optimal solution.
* Stop when either index reaches zero.

The collected elements are in reverse order, so reverse them before returning.

Implementation:

```typescript id="0b8ncu"
function getLongestCommonSubsequence(
  first: string,
  second: string
): string {
  const m = first.length;
  const n = second.length;

  const dp: number[][] = Array.from(
    { length: m + 1 },
    () => new Array<number>(n + 1).fill(0)
  );

  for (let i = 1; i <= m; i++) {
    for (let j = 1; j <= n; j++) {
      if (first[i - 1] === second[j - 1]) {
        dp[i][j] = dp[i - 1][j - 1] + 1;
      } else {
        dp[i][j] = Math.max(
          dp[i - 1][j],
          dp[i][j - 1]
        );
      }
    }
  }

  const result: string[] = [];

  let i = m;
  let j = n;

  while (i > 0 && j > 0) {
    if (first[i - 1] === second[j - 1]) {
      result.push(first[i - 1]);
      i--;
      j--;
    } else if (dp[i - 1][j] >= dp[i][j - 1]) {
      i--;
    } else {
      j--;
    }
  }

  return result.reverse().join("");
}

console.log(
  getLongestCommonSubsequence("ABCBDAB", "BDCABA")
); // BCBA
```

One valid result is `BCBA`. Other valid results may exist.

**Complexity analysis**

* Time complexity: \(O(mn)\).
* Auxiliary space complexity: \(O(mn)\).

# 🗁 Reconstructing the DP Path

The reconstruction process moves through the table:

```mermaid
flowchart TD
    A["Start at bottom-right state"] --> B{"Characters match?"}
    B -->|Yes| C["Record matching character"]
    C --> D["Move diagonally"]
    B -->|No| E{"Which neighboring state is larger?"}
    E -->|Above| F["Move up"]
    E -->|Left| G["Move left"]
    F --> H{"Reached first row or column?"}
    G --> H
    D --> H
    H -->|No| B
    H -->|Yes| I["Reverse recorded characters"]
    I --> J["Return LCS"]
```

# 🗁 Space-Optimized LCS

The standard algorithm stores the entire DP table, but each state only depends on:

* The previous row at the same column.
* The current row at the previous column.
* The previous row at the previous column.

Therefore, two arrays are sufficient.

Implementation:

```typescript id="wq4qrx"
function longestCommonSubsequenceOptimized(
  first: string,
  second: string
): number {
  const m = first.length;
  const n = second.length;

  let previous = new Array<number>(n + 1).fill(0);

  for (let i = 1; i <= m; i++) {
    const current = new Array<number>(n + 1).fill(0);

    for (let j = 1; j <= n; j++) {
      if (first[i - 1] === second[j - 1]) {
        current[j] = previous[j - 1] + 1;
      } else {
        current[j] = Math.max(
          previous[j],
          current[j - 1]
        );
      }
    }

    previous = current;
  }

  return previous[n];
}

console.log(
  longestCommonSubsequenceOptimized("ABCDE", "ACE")
); // 3
```

**Complexity analysis**

* Time complexity: \(O(mn)\).
* Auxiliary space complexity: \(O(n)\).

The second sequence determines the array width. To minimize memory, the shorter sequence can be used for the column dimension.

This optimization calculates the LCS length but does not retain enough information to reconstruct the sequence directly.

# 🗁 LCS Using Hirschberg's Algorithm

Hirschberg's algorithm reconstructs a longest common subsequence using linear auxiliary space.

It combines:

* Divide and conquer.
* Forward LCS length calculations.
* Backward LCS length calculations.
* Recursive reconstruction.

Instead of retaining the complete DP table, it splits one sequence and determines the best division point in the other sequence.

The algorithm achieves:

* Time complexity: \(O(mn)\).
* Auxiliary working space: \(O(\min(m,n))\), excluding the returned sequence and recursion bookkeeping under the usual implementation assumptions.

It is useful when the sequences are large and storing the complete \(O(mn)\) table is impractical.

# 🗁 LCS for Arrays and Generic Sequences

LCS is not restricted to strings.

It can be applied to arrays, numeric sequences, and other ordered collections.

A generic implementation can accept a comparison function.

```typescript id="k1axjs"
function longestCommonSubsequenceGeneric<T>(
  first: T[],
  second: T[],
  equals: (a: T, b: T) => boolean = (a, b) => a === b
): T[] {
  const m = first.length;
  const n = second.length;

  const dp: number[][] = Array.from(
    { length: m + 1 },
    () => new Array<number>(n + 1).fill(0)
  );

  for (let i = 1; i <= m; i++) {
    for (let j = 1; j <= n; j++) {
      if (equals(first[i - 1], second[j - 1])) {
        dp[i][j] = dp[i - 1][j - 1] + 1;
      } else {
        dp[i][j] = Math.max(
          dp[i - 1][j],
          dp[i][j - 1]
        );
      }
    }
  }

  const result: T[] = [];

  let i = m;
  let j = n;

  while (i > 0 && j > 0) {
    if (equals(first[i - 1], second[j - 1])) {
      result.push(first[i - 1]);
      i--;
      j--;
    } else if (dp[i - 1][j] >= dp[i][j - 1]) {
      i--;
    } else {
      j--;
    }
  }

  return result.reverse();
}

const first = [1, 3, 4, 1, 2, 8];
const second = [3, 4, 1, 2, 7];

console.log(
  longestCommonSubsequenceGeneric(first, second)
); // [3, 4, 1, 2]
```

**Complexity analysis**

* Time complexity: \(O(mn)\), assuming the equality comparison takes constant time.
* Auxiliary space complexity: \(O(mn)\).

For objects, provide an equality function that compares the relevant properties rather than relying on reference equality.

# 🗁 LCS and Diff Algorithms

LCS is useful for identifying common content between two versions of a sequence.

Consider two versions of a document:

```text
Old: A B C D E
New: A C D F E
```

A common subsequence is:

```text
A C D E
```

The LCS helps identify which elements can remain unchanged and which elements were inserted or removed.

A diff algorithm can use this information to determine:

* Elements retained in both versions.
* Elements removed from the original.
* Elements inserted into the new version.

```mermaid
flowchart TD
    A["Original Sequence"] --> C["LCS Algorithm"]
    B["Modified Sequence"] --> C
    C --> D["Find Common Elements"]
    D --> E["Identify Removed Elements"]
    D --> F["Identify Inserted Elements"]
    E --> G["Generate Difference"]
    F --> G
```

Practical diff tools may use additional optimizations and different algorithms depending on their performance requirements.

# 🗁 LCS vs Longest Common Substring

These two problems are related but have different constraints.

| Property | LCS | Longest Common Substring |
|---|---|---|
| Contiguous characters | Not required | Required |
| Relative order | Preserved | Preserved |
| Mismatch transition | Maximum of top and left | Reset to zero |
| State meaning | Best subsequence in two prefixes | Common suffix ending at two positions |
| Typical complexity | \(O(mn)\) | \(O(mn)\) |

For example:

```text
First:  ABCDEF
Second: ACBDEF
```

A common subsequence can be:

```text
ABDEF
```

A common substring can be:

```text
DEF
```

The distinction affects the recurrence relation.

# 🗁 LCS vs Edit Distance

LCS and Edit Distance both compare two sequences, but their objectives differ.

| Property | LCS | Edit Distance |
|---|---|---|
| Objective | Maximize common subsequence length | Minimize transformation operations |
| Operations | Match or skip elements | Insert, delete, replace |
| Result | Common subsequence | Minimum operation count |
| Typical time | \(O(mn)\) | \(O(mn)\) |
| Typical space | \(O(mn)\) | \(O(mn)\) |

For sequences of lengths `m` and `n`, the insertion-deletion-only edit distance is related to LCS:

\[
D = m+n-2L
\]

Where:

* `D` is the minimum number of insertions and deletions.
* `L` is the LCS length.

This relationship does not directly describe standard Levenshtein distance when replacement is allowed at cost one.

# 🗁 Applications of LCS

**Version control**

Comparing different versions of files to identify shared and changed content.

**Text comparison**

Finding common portions of documents and generating differences.

**Bioinformatics**

Comparing DNA, RNA, and protein-related sequences.

**Data synchronization**

Identifying common ordered elements between two versions of a collection.

**Plagiarism and similarity analysis**

Finding shared ordered portions of text, although LCS alone is not a complete plagiarism-detection method.

**File comparison**

Supporting algorithms that identify insertions and deletions between file contents.

# 🗁 Common Mistakes

**Confusing subsequence with substring**

A subsequence may contain gaps. A substring cannot.

**Incorrect indexing**

The DP table uses prefix lengths, so the corresponding array or string index is `i - 1` and `j - 1`.

**Missing empty-prefix initialization**

The first row and first column must contain zero.

**Using the wrong recurrence**

Matching elements use the diagonal state plus one. Nonmatching elements use the maximum of the top and left states.

**Reconstructing in the wrong direction**

Backtracking collects characters from the end toward the beginning. Reverse the collected result.

**Assuming the LCS is unique**

Multiple longest common subsequences can have the same length.

**Ignoring Unicode representation**

JavaScript string indexing operates on UTF-16 code units. If the problem requires Unicode code-point or grapheme-cluster comparison, convert the strings into the appropriate sequence representation before applying LCS.

**Over-optimizing memory**

A rolling-array implementation is suitable for calculating the length, but reconstruction requires additional information or a different algorithm such as Hirschberg's.

# 🗁 Complexity Analysis

Let:

* `m` be the length of the first sequence.
* `n` be the length of the second sequence.

| Implementation | Time Complexity | Auxiliary Space |
|---|---|---|
| Full DP table | \(O(mn)\) | \(O(mn)\) |
| Two-row optimization | \(O(mn)\) | \(O(\min(m,n))\) |
| Hirschberg reconstruction | \(O(mn)\) | \(O(\min(m,n))\) working space under standard assumptions |

The full table is usually the easiest approach to understand and reconstruct from.

Rolling arrays reduce memory when only the LCS length is required.

Hirschberg's algorithm is useful when reconstruction is required but a full DP table is too expensive.

# 🗁 Key Takeaways

* LCS finds the longest ordered sequence shared by two sequences.
* Common elements do not need to be adjacent.
* The DP state represents the LCS length of two prefixes.
* Matching elements extend the diagonal state by one.
* Nonmatching elements use the maximum of the top and left states.
* The standard solution takes \(O(mn)\) time and \(O(mn)\) space.
* Rolling arrays reduce auxiliary space to \(O(\min(m,n))\) when only the length is needed.
* Hirschberg's algorithm reconstructs an LCS with linear working space.
* LCS is useful in sequence comparison, diff algorithms, version control, and bioinformatics.

# 🗁 Practice Exercises

1. Implement LCS length using two-dimensional tabulation.
2. Reconstruct one longest common subsequence.
3. Find all distinct LCS sequences for two short input strings.
4. Implement a generic LCS algorithm for numeric arrays.
5. Optimize LCS space using rolling arrays.
6. Implement Hirschberg's algorithm.
7. Compare LCS and longest common substring.
8. Derive the insertion-deletion-only edit distance from LCS.
9. Use LCS to identify inserted and deleted elements between two sequences.
10. Analyze the effect of repeated characters on the number of possible optimal subsequences.
11. Adapt the algorithm to compare Unicode code-point sequences.
12. Explain why LCS has optimal substructure and overlapping subproblems.

For each exercise, define the DP state, derive the recurrence, explain reconstruction where applicable, and analyze time and auxiliary space complexity.
