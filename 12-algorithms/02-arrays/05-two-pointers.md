# Two Pointers

Two Pointers is an algorithmic technique that uses two references or indexes to traverse a data structure, commonly an array or string.

Instead of using nested loops to examine multiple elements, the technique coordinates two pointers to reduce unnecessary comparisons and improve efficiency.

Two Pointers is particularly useful for:

* Finding pairs that satisfy a condition.
* Searching in sorted arrays.
* Removing duplicate elements.
* Reversing arrays and strings.
* Checking palindromes.
* Finding subarrays under specific constraints.
* Partitioning arrays.

The technique often reduces an \(O(n^2)\) solution to \(O(n)\), although the actual complexity depends on the problem and pointer movement.

# 🗁 Understanding Two Pointers

A pointer in this context is a variable that stores an array index. It is not necessarily a memory pointer.

Consider this array:

```typescript
const numbers: number[] = [10, 20, 30, 40, 50];
```

Two pointers can reference different positions:

```text
Index:     0      1      2      3      4
        +------+------+------+------+------+
Array:  |  10  |  20  |  30  |  40  |  50  |
        +------+------+------+------+------+
           ↑                          ↑
         left                       right
```

The pointers can move toward each other, move in the same direction, or follow different movement rules.

### 🖆 Basic Structure

```typescript
let left = 0;
let right = numbers.length - 1;

while (left < right) {
    // Process numbers[left] and numbers[right].

    left++;
    right--;
}
```

The loop continues while the pointers have not crossed.

# 🗁 Types of Two Pointer Techniques

Two Pointers can be classified into several common patterns.

### 🖆 Opposite-Direction Pointers

One pointer starts at the beginning, and the other starts at the end.

```text
left →                         ← right

[10, 20, 30, 40, 50]
```

The pointers move toward each other.

Common applications:

* Pair-sum problems in sorted arrays.
* Reversing arrays.
* Palindrome checking.
* Removing elements under certain conditions.
* Finding pairs with specific relationships.

### 🖆 Same-Direction Pointers

Both pointers start near the beginning and move forward.

```text
slow → fast →

[10, 20, 30, 40, 50]
```

One pointer may represent the position where an element should be written, while the other scans the array.

Common applications:

* Removing duplicates from sorted arrays.
* Moving zeroes.
* In-place filtering.
* Detecting particular sequence patterns.

### 🖆 Fast and Slow Pointers

Two pointers move at different speeds.

```text
slow → 
fast ─────→

[10, 20, 30, 40, 50, 60]
```

This pattern is commonly used with linked lists, but it can also be applied to arrays and sequences.

Common applications:

* Cycle detection.
* Finding a middle position.
* Detecting repeated states in sequences.
* Finding particular positional relationships.

### 🖆 Sliding Window Pointers

Two pointers represent the boundaries of a contiguous range.

```text
[10, 20, 30, 40, 50, 60]
      ↑              ↑
     left           right
```

The window expands or contracts according to a condition.

Common applications:

* Longest substring problems.
* Subarray sums.
* Maximum or minimum window problems.
* Counting valid contiguous ranges.

Sliding Window is closely related to Two Pointers and is covered separately in the next section of the curriculum.

# 🗁 Opposite-Direction Two Pointers

This pattern starts with one pointer at each end of an array.

The pointers move toward each other until they meet or cross.

### 🖆 Pair Sum in a Sorted Array

Problem:

Given a sorted array and a target value, determine whether two elements add up to the target.

Example:

```typescript
const numbers: number[] = [1, 2, 4, 6, 8, 9];
const target = 10;
```

The pair `2 + 8` equals `10`.

A brute-force solution checks every possible pair.

```typescript
function hasPairBruteForce(
    numbers: number[],
    target: number
): boolean {
    for (let i = 0; i < numbers.length; i++) {
        for (let j = i + 1; j < numbers.length; j++) {
            if (numbers[i] + numbers[j] === target) {
                return true;
            }
        }
    }

    return false;
}
```

Time complexity: \(O(n^2)\).

The sorted property allows a more efficient approach.

### 🖆 Two Pointer Solution

```typescript
function hasPairWithSum(
    numbers: number[],
    target: number
): boolean {
    let left = 0;
    let right = numbers.length - 1;

    while (left < right) {
        const sum = numbers[left] + numbers[right];

        if (sum === target) {
            return true;
        }

        if (sum < target) {
            left++;
        } else {
            right--;
        }
    }

    return false;
}

console.log(
    hasPairWithSum([1, 2, 4, 6, 8, 9], 10)
);
// true
```

### 🖆 Pointer Movement Explanation

Suppose the target is `10`.

```text
Array: [1, 2, 4, 6, 8, 9]

Step 1:
left = 1
right = 9
sum = 10

Result: Found
```

Consider another target, `11`.

```text
Array: [1, 2, 4, 6, 8, 9]

Step 1:
1 + 9 = 10
10 < 11
Move left forward.

Step 2:
2 + 9 = 11
11 = 11
Found.
```

If the sum is smaller than the target, moving the right pointer left would make the sum even smaller or equal, because the array is sorted. Therefore, the left pointer moves forward.

If the sum is greater than the target, moving the left pointer right would make the sum even larger or equal. Therefore, the right pointer moves backward.

### 🖆 Flowchart

```mermaid
flowchart TD
    A["Initialize left = 0 and right = n - 1"] --> B{"left < right?"}
    B -->|No| C["Return false"]
    B -->|Yes| D["Calculate sum"]
    D --> E{"sum equals target?"}
    E -->|Yes| F["Return true"]
    E -->|No| G{"sum less than target?"}
    G -->|Yes| H["Increment left"]
    G -->|No| I["Decrement right"]
    H --> B
    I --> B
```

Time complexity: \(O(n)\).

Auxiliary space complexity: \(O(1)\).

The input must be sorted for this pointer movement strategy to be correct.

# 🗁 Reversing an Array

Two Pointers can reverse an array in place without creating another array.

One pointer starts at the beginning, and the other starts at the end.

The values at those positions are swapped, then both pointers move toward the center.

### 🖆 Implementation

```typescript
function reverseArray<T>(array: T[]): void {
    let left = 0;
    let right = array.length - 1;

    while (left < right) {
        const temporary = array[left];

        array[left] = array[right];
        array[right] = temporary;

        left++;
        right--;
    }
}

const numbers = [10, 20, 30, 40, 50];

reverseArray(numbers);

console.log(numbers);
// [50, 40, 30, 20, 10]
```

### 🖆 Execution Visualization

```text
Initial:
[10, 20, 30, 40, 50]
 ↑                  ↑
left              right

After first swap:
[50, 20, 30, 40, 10]
      ↑        ↑

After second swap:
[50, 40, 30, 20, 10]
           ↑
        Pointers meet
```

The middle element of an odd-length array remains in its original position.

Time complexity: \(O(n)\).

Auxiliary space complexity: \(O(1)\).

# 🗁 Palindrome Checking

A palindrome reads the same forward and backward.

Examples:

```text
racecar
madam
level
```

Two Pointers can compare characters from opposite ends.

### 🖆 Implementation

```typescript
function isPalindrome(value: string): boolean {
    let left = 0;
    let right = value.length - 1;

    while (left < right) {
        if (value[left] !== value[right]) {
            return false;
        }

        left++;
        right--;
    }

    return true;
}

console.log(isPalindrome("racecar")); // true
console.log(isPalindrome("hello"));   // false
```

The algorithm stops immediately when it finds a mismatch.

Time complexity:

* Best case: \(O(1)\).
* Worst case: \(O(n)\).

Auxiliary space complexity: \(O(1)\).

This implementation compares exact characters. It does not automatically ignore spaces, punctuation, or letter casing.

### 🖆 Case-Insensitive Palindrome

```typescript
function isNormalizedPalindrome(value: string): boolean {
    const normalized = value
        .toLowerCase()
        .replace(/[^a-z0-9]/g, "");

    let left = 0;
    let right = normalized.length - 1;

    while (left < right) {
        if (normalized[left] !== normalized[right]) {
            return false;
        }

        left++;
        right--;
    }

    return true;
}

console.log(isNormalizedPalindrome("A man, a plan, a canal: Panama"));
// true
```

This implementation creates a normalized string, so its additional space complexity is \(O(n)\).

# 🗁 Removing Duplicates from a Sorted Array

Two Pointers can remove duplicate values from a sorted array in place.

Because the array is sorted, duplicate values appear next to each other.

Use:

* `slow`: Position of the last unique element.
* `fast`: Index scanning the remaining elements.

### 🖆 Implementation

```typescript
function removeDuplicates(numbers: number[]): number {
    if (numbers.length === 0) {
        return 0;
    }

    let slow = 0;

    for (let fast = 1; fast < numbers.length; fast++) {
        if (numbers[fast] !== numbers[slow]) {
            slow++;

            numbers[slow] = numbers[fast];
        }
    }

    return slow + 1;
}

const numbers = [1, 1, 2, 2, 3, 4, 4];

const length = removeDuplicates(numbers);

console.log(length); // 4
console.log(numbers.slice(0, length));
// [1, 2, 3, 4]
```

### 🖆 How It Works

Initially:

```text
[1, 1, 2, 2, 3, 4, 4]
 ↑  ↑
slow fast
```

When `fast` finds a value different from the value at `slow`, the slow pointer advances and the new unique value is copied into that position.

The algorithm maintains a unique prefix of the array.

```text
Final logical result:

[1, 2, 3, 4, ...]
             ↑
       Logical length = 4
```

The elements beyond the returned logical length are not guaranteed to be removed or meaningful.

Time complexity: \(O(n)\).

Auxiliary space complexity: \(O(1)\).

The input must be sorted for this particular algorithm.

# 🗁 Moving Zeroes to the End

A common array problem requires moving all zeroes to the end while preserving the relative order of nonzero elements.

For example:

```text
Input:
[0, 1, 0, 3, 12]

Output:
[1, 3, 12, 0, 0]
```

The slow pointer identifies the next position for a nonzero element. The fast pointer scans the array.

### 🖆 Implementation

```typescript
function moveZeroes(numbers: number[]): void {
    let slow = 0;

    for (let fast = 0; fast < numbers.length; fast++) {
        if (numbers[fast] !== 0) {
            const temporary = numbers[slow];

            numbers[slow] = numbers[fast];
            numbers[fast] = temporary;

            slow++;
        }
    }
}

const numbers = [0, 1, 0, 3, 12];

moveZeroes(numbers);

console.log(numbers);
// [1, 3, 12, 0, 0]
```

The algorithm preserves the relative order of nonzero elements.

Time complexity: \(O(n)\).

Auxiliary space complexity: \(O(1)\).

# 🗁 Comparing Elements from Two Arrays

Two Pointers can traverse two sorted arrays simultaneously.

This is useful for finding common elements, merging sorted arrays, and comparing sequences.

### 🖆 Finding Common Elements

Given two sorted arrays, find the values that appear in both.

```typescript
function findCommonElements(
    first: number[],
    second: number[]
): number[] {
    const result: number[] = [];

    let left = 0;
    let right = 0;

    while (
        left < first.length &&
        right < second.length
    ) {
        if (first[left] === second[right]) {
            result.push(first[left]);

            left++;
            right++;
        } else if (first[left] < second[right]) {
            left++;
        } else {
            right++;
        }
    }

    return result;
}

const first = [1, 2, 3, 4, 6];
const second = [2, 3, 5, 6, 8];

console.log(findCommonElements(first, second));
// [2, 3, 6]
```

### 🖆 Pointer Movement

* If both values are equal, record the value and advance both pointers.
* If the first value is smaller, advance the first pointer.
* If the second value is smaller, advance the second pointer.
* Stop when either array is exhausted.

Time complexity: \(O(n + m)\), where \(n\) and \(m\) are the lengths of the arrays.

Auxiliary space complexity: \(O(k)\) for the result, where \(k\) is the number of returned elements.

# 🗁 Three Pointers

Some problems require more than two pointers.

A three-pointer approach maintains three indexes to coordinate different regions or sequences.

For example, the Dutch National Flag algorithm partitions an array containing only `0`, `1`, and `2`.

### 🖆 Sort Colors

Given:

```typescript
const colors = [2, 0, 2, 1, 1, 0];
```

Rearrange the array so that all zeroes come first, followed by ones, followed by twos.

```typescript
function sortColors(numbers: number[]): void {
    let low = 0;
    let middle = 0;
    let high = numbers.length - 1;

    while (middle <= high) {
        if (numbers[middle] === 0) {
            [numbers[low], numbers[middle]] =
                [numbers[middle], numbers[low]];

            low++;
            middle++;
        } else if (numbers[middle] === 1) {
            middle++;
        } else {
            [numbers[middle], numbers[high]] =
                [numbers[high], numbers[middle]];

            high--;
        }
    }
}

const colors = [2, 0, 2, 1, 1, 0];

sortColors(colors);

console.log(colors);
// [0, 0, 1, 1, 2, 2]
```

The pointers represent three regions:

* `low`: Boundary of the zero region.
* `middle`: Current element being examined.
* `high`: Boundary of the two region.

The algorithm maintains this invariant:

```text
[ 0 ... 0 ][ 1 ... 1 ][ unknown ... ][ 2 ... 2 ]
            ↑          ↑             ↑
           low       middle         high
```

Time complexity: \(O(n)\).

Auxiliary space complexity: \(O(1)\).

# 🗁 Two Pointers vs Nested Loops

Two Pointers often provides a more efficient alternative to nested loops when the problem has useful ordering or structural properties.

Consider finding a pair that sums to a target in a sorted array.

| Approach | Time complexity | Auxiliary space |
|---|---:|---:|
| Brute-force nested loops | \(O(n^2)\) | \(O(1)\) |
| Two Pointers | \(O(n)\) | \(O(1)\) |

For an array with 10,000 elements:

* A nested-loop solution may examine approximately 50 million pairs.
* A Two Pointers solution examines at most approximately 10,000 pointer positions.

The improvement comes from eliminating pairs that cannot satisfy the condition.

However, Two Pointers is not universally better. It relies on properties such as sorted order, monotonic movement, or a maintainable relationship between pointer positions.

# 🗁 Common Mistakes

### 🖆 Incorrect Pointer Conditions

Using `left <= right` instead of `left < right` may cause the middle element to be processed twice in pair-based algorithms.

Choose the condition according to whether both pointers are allowed to reference the same element.

### 🖆 Applying Sorted-Array Logic to Unsorted Data

The pair-sum pointer movement strategy depends on sorted order.

For an unsorted array, moving a pointer based on the sum does not reliably eliminate impossible candidates.

Sort the array first when appropriate, or use another strategy such as a hash set.

Remember that sorting changes the original order and costs \(O(n \log n)\) time for comparison-based sorting.

### 🖆 Moving the Wrong Pointer

For a sorted pair-sum problem:

* Sum smaller than target: move `left` forward.
* Sum greater than target: move `right` backward.

Reversing these rules can skip valid solutions.

### 🖆 Forgetting Boundary Conditions

Always consider:

* Empty arrays.
* Single-element arrays.
* Duplicate values.
* Negative numbers.
* No matching pair.
* Pointers meeting or crossing.
* Arrays containing only zeroes or only nonzero values.

### 🖆 Accidentally Overwriting Elements

When modifying an array in place, understand which values must be preserved before moving or swapping pointers.

Use a temporary variable or a safe destructuring assignment when swapping.

# 🗁 Key Takeaways

* Two Pointers uses two indexes to coordinate array traversal.
* Opposite-direction pointers move toward each other.
* Same-direction pointers scan and maintain a processed region.
* Fast and slow pointers move at different speeds.
* Sliding Window uses two pointers to represent a contiguous range.
* Sorted arrays enable efficient pair-search algorithms.
* Two Pointers can reduce some \(O(n^2)\) algorithms to \(O(n)\).
* The technique can reverse arrays, remove duplicates, move zeroes, and partition data.
* Correct pointer movement depends on the problem's invariants.
* Three-pointer algorithms extend the technique to more complex partitioning problems.

# 🗁 Practice Exercises

### 🖆 Beginner Exercises

**Reverse an Array**

Reverse an array in place using two pointers.

**Palindrome Check**

Determine whether a string is a palindrome using opposite-direction pointers.

**Find Pair with Target Sum**

Given a sorted array, determine whether two distinct elements add up to a target.

**Count Matching Pairs**

Count pairs of equal values in a sorted array.

### 🖆 Intermediate Exercises

**Remove Duplicates**

Remove duplicates from a sorted array in place and return the logical length.

**Move Zeroes**

Move all zeroes to the end while preserving the relative order of nonzero elements.

**Merge Two Sorted Arrays**

Merge two sorted arrays into one sorted array.

**Find Common Elements**

Return the common elements of two sorted arrays.

**Container With Most Water**

Given an array of heights, find two positions that form a container holding the maximum possible amount of water.

### 🖆 Advanced Exercises

**Three Sum**

Find all unique triplets whose sum equals zero.

**Three Sum Closest**

Find the triplet whose sum is closest to a given target.

**Four Sum**

Find unique quadruplets whose sum equals a target.

**Sort Colors**

Sort an array containing only zeroes, ones, and twos using three pointers.

**Trapping Rain Water**

Calculate how much rainwater can be trapped between bars of different heights.

**Minimum Difference Pair**

Given two sorted arrays, find the pair of values with the smallest absolute difference.

### 🖆 Complexity Analysis Exercises

For every exercise:

* Explain the pointer initialization.
* Describe the pointer movement rules.
* Identify the invariant maintained by the algorithm.
* Analyze best-case and worst-case time complexity.
* Determine auxiliary space complexity.
* Compare the solution with a brute-force approach.
