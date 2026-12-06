# Coin Change

The Coin Change problem is a classic Dynamic Programming problem that involves making a target amount using a collection of available coin denominations.

Depending on the objective, the problem has several variations:

* Find the minimum number of coins required to make a target amount.
* Count the number of distinct combinations that produce a target amount.
* Count the number of ordered sequences that produce a target amount.
* Determine whether a target amount can be formed.
* Reconstruct one valid solution using the available coins.

Understanding the differences between these variations is essential because they use different state transitions and iteration orders.

# 🗁 Problem Fundamentals

Suppose the available coin denominations are:

```typescript
const coins = [1, 2, 5];
const amount = 11;
```

The target amount can be formed using:

```text
5 + 5 + 1 = 11
```

The minimum number of coins is three.

Another valid combination is:

```text
2 + 2 + 2 + 2 + 2 + 1 = 11
```

This solution uses six coins.

The objective determines which result the algorithm should calculate.

# 🗁 Important Assumptions

Unless a problem states otherwise, the implementations in this document assume:

* Coin denominations are positive integers.
* The target amount is a non-negative integer.
* An unlimited number of each denomination is available.
* Each denomination represents a distinct value, not a distinct physical coin.
* Duplicate denominations are removed before counting combinations.
* A target of zero can always be formed using zero coins.

If the problem has a limited supply of each coin, it becomes a bounded coin change problem and requires a different state transition.

# 🗁 Coin Change Problem Variants

| Variant | Objective |
|---|---|
| Minimum Coin Change | Minimize the number of coins |
| Combination Count | Count combinations regardless of order |
| Permutation Count | Count ordered sequences |
| Reachability | Determine whether the target is achievable |
| Reconstruction | Return one valid or optimal coin selection |

For example, using denominations `[1, 2]` and target `3`:

**Combinations**

```text
1 + 1 + 1
1 + 2
```

There are two combinations.

**Ordered sequences**

```text
1 + 1 + 1
1 + 2
2 + 1
```

There are three ordered sequences.

The distinction between combinations and permutations comes from whether different coin orders count as different solutions.

# 🗁 Minimum Coin Change

The minimum coin change problem asks:

Given coin denominations and a target amount, find the minimum number of coins needed to produce that amount.

If the amount cannot be formed, return `-1`.

For example:

```typescript
const coins = [1, 2, 5];
const amount = 11;
```

The optimal solution is:

```text
5 + 5 + 1 = 11
```

Minimum number of coins:

\[
2 + 1 = 3
\]

# 🗁 DP State

Define:

\[
DP[x] =
\text{minimum number of coins required to make amount } x
\]

The state represents the optimal answer for each amount from zero through the target.

# 🗁 Base Case

An amount of zero requires no coins.

\[
DP[0] = 0
\]

Every positive amount initially has an unreachable state.

We can represent this using infinity:

\[
DP[x] = \infty
\]

for all positive amounts before processing any transitions.

# 🗁 Recurrence Relation

For each amount `x`, consider every coin denomination `c`.

If:

\[
c \leq x
\]

then using coin `c` leaves a remaining amount:

\[
x-c
\]

The transition is:

\[
DP[x] = \min(DP[x], DP[x-c] + 1)
\]

The complete recurrence is:

\[
DP[x] =
\begin{cases}
0 & \text{if } x = 0 \\
1 + \min\limits_{\substack{c \in Coins\\c \leq x}} DP[x-c]
& \text{otherwise}
\end{cases}
\]

Only reachable previous states should contribute to the minimum.

# 🗁 Minimum Coin Change Implementation

```typescript
function coinChange(
  coins: number[],
  amount: number
): number {
  if (
    !Number.isSafeInteger(amount) ||
    amount < 0
  ) {
    throw new Error("Amount must be a non-negative safe integer.");
  }

  if (
    coins.some(
      coin => !Number.isSafeInteger(coin) || coin <= 0
    )
  ) {
    throw new Error("Coin denominations must be positive safe integers.");
  }

  const denominations = [...new Set(coins)];

  const dp: number[] = new Array(amount + 1).fill(
    Number.POSITIVE_INFINITY
  );

  dp[0] = 0;

  for (let currentAmount = 1; currentAmount <= amount; currentAmount++) {
    for (const coin of denominations) {
      if (coin <= currentAmount) {
        dp[currentAmount] = Math.min(
          dp[currentAmount],
          dp[currentAmount - coin] + 1
        );
      }
    }
  }

  return Number.isFinite(dp[amount])
    ? dp[amount]
    : -1;
}

console.log(coinChange([1, 2, 5], 11)); // 3
console.log(coinChange([2], 3)); // -1
console.log(coinChange([1], 0)); // 0
```

**Complexity analysis**

Let:

* `A` be the target amount.
* `C` be the number of distinct denominations.

Time complexity:

\[
O(A \times C)
\]

Auxiliary space complexity:

\[
O(A)
\]

The algorithm evaluates every amount and considers every denomination.

# 🗁 Understanding the Minimum Coin DP Table

Consider:

```text
Coins:  [1, 2, 5]
Amount: 11
```

The DP array is built as follows:

| Amount | Minimum Coins | One Optimal Selection |
|---:|---:|---|
| 0 | 0 | [] |
| 1 | 1 | [1] |
| 2 | 1 | [2] |
| 3 | 2 | [2, 1] |
| 4 | 2 | [2, 2] |
| 5 | 1 | [5] |
| 6 | 2 | [5, 1] |
| 7 | 2 | [5, 2] |
| 8 | 3 | [5, 2, 1] |
| 9 | 3 | [5, 2, 2] |
| 10 | 2 | [5, 5] |
| 11 | 3 | [5, 5, 1] |

The resulting DP array is:

```text
[0, 1, 1, 2, 2, 1, 2, 2, 3, 3, 2, 3]
```

Therefore:

\[
DP[11] = 3
\]

# 🗁 Reconstructing the Minimum Coin Solution

To recover the actual coins, maintain an additional array that stores the denomination selected for each amount.

Whenever a better transition is found, record the selected coin.

```typescript
type MinimumCoinResult = {
  count: number;
  coins: number[];
};

function minimumCoinsWithReconstruction(
  coins: number[],
  amount: number
): MinimumCoinResult {
  if (
    !Number.isSafeInteger(amount) ||
    amount < 0
  ) {
    throw new Error("Amount must be a non-negative safe integer.");
  }

  if (
    coins.some(
      coin => !Number.isSafeInteger(coin) || coin <= 0
    )
  ) {
    throw new Error("Coin denominations must be positive safe integers.");
  }

  const denominations = [...new Set(coins)];

  const dp: number[] = new Array(amount + 1).fill(
    Number.POSITIVE_INFINITY
  );

  const selectedCoin: number[] = new Array(amount + 1).fill(0);

  dp[0] = 0;

  for (let currentAmount = 1; currentAmount <= amount; currentAmount++) {
    for (const coin of denominations) {
      if (
        coin <= currentAmount &&
        dp[currentAmount - coin] + 1 < dp[currentAmount]
      ) {
        dp[currentAmount] = dp[currentAmount - coin] + 1;
        selectedCoin[currentAmount] = coin;
      }
    }
  }

  if (!Number.isFinite(dp[amount])) {
    return {
      count: -1,
      coins: []
    };
  }

  const result: number[] = [];

  let remaining = amount;

  while (remaining > 0) {
    const coin = selectedCoin[remaining];

    if (coin === 0) {
      throw new Error("Unable to reconstruct the selected solution.");
    }

    result.push(coin);
    remaining -= coin;
  }

  return {
    count: dp[amount],
    coins: result
  };
}

console.log(
  minimumCoinsWithReconstruction([1, 2, 5], 11)
);

// {
//   count: 3,
//   coins: [1, 5, 5]
// }
```

The order of returned coins does not matter because coin selection is not an ordered sequence.

**Complexity analysis**

* Time complexity: \(O(A \times C)\).
* Auxiliary space complexity: \(O(A)\), including reconstruction data.

# 🗁 Why Greedy Does Not Always Work

A greedy approach repeatedly chooses the largest coin that does not exceed the remaining amount.

This strategy is optimal for some denomination systems, but not for every system.

Consider:

```typescript
const coins = [1, 3, 4];
const amount = 6;
```

A greedy algorithm chooses:

```text
4 + 1 + 1 = 6
```

It uses three coins.

However, the optimal solution is:

```text
3 + 3 = 6
```

It uses only two coins.

Dynamic Programming evaluates all relevant possibilities instead of committing to the locally largest coin.

# 🗁 Counting Coin Change Combinations

The combination-counting variant asks:

How many different combinations can produce a target amount when coin order does not matter?

For example:

```typescript
const coins = [1, 2, 5];
const amount = 5;
```

The combinations are:

```text
1 + 1 + 1 + 1 + 1
1 + 1 + 1 + 2
1 + 2 + 2
5
```

There are four combinations.

# 🗁 DP State for Combinations

Define:

\[
DP[x] =
\text{number of combinations that produce amount } x
\]

The initial state is:

\[
DP[0] = 1
\]

There is exactly one way to make zero: choose no coins.

All other states begin at zero.

# 🗁 Recurrence Relation

For each denomination `c`, update every amount that can include that denomination:

\[
DP[x] = DP[x] + DP[x-c]
\]

where:

\[
x \geq c
\]

The key is processing coin denominations in the outer loop and amounts in ascending order.

This ensures that combinations are counted without treating different coin orders as separate solutions.

# 🗁 Combination Count Implementation

```typescript
function countCoinCombinations(
  coins: number[],
  amount: number
): number {
  if (
    !Number.isSafeInteger(amount) ||
    amount < 0
  ) {
    throw new Error("Amount must be a non-negative safe integer.");
  }

  if (
    coins.some(
      coin => !Number.isSafeInteger(coin) || coin <= 0
    )
  ) {
    throw new Error("Coin denominations must be positive safe integers.");
  }

  const denominations = [...new Set(coins)];

  const dp: number[] = new Array(amount + 1).fill(0);

  dp[0] = 1;

  for (const coin of denominations) {
    for (let currentAmount = coin; currentAmount <= amount; currentAmount++) {
      dp[currentAmount] += dp[currentAmount - coin];
    }
  }

  return dp[amount];
}

console.log(
  countCoinCombinations([1, 2, 5], 5)
); // 4

console.log(
  countCoinCombinations([2], 3)
); // 0
```

**Complexity analysis**

Let `A` be the target and `C` the number of distinct denominations.

* Time complexity: \(O(A \times C)\).
* Auxiliary space complexity: \(O(A)\).

The algorithm uses a one-dimensional DP array.

# 🗁 Understanding Combination Counting

Consider:

```text
Coins: [1, 2]
Amount: 4
```

The valid combinations are:

```text
1 + 1 + 1 + 1
1 + 1 + 2
2 + 2
```

The result is three.

The DP array evolves as follows:

**Initially**

```text
[1, 0, 0, 0, 0]
```

**After processing coin 1**

```text
[1, 1, 1, 1, 1]
```

**After processing coin 2**

```text
[1, 1, 2, 2, 3]
```

Therefore:

\[
DP[4] = 3
\]

# 🗁 Counting Ordered Coin Sequences

The permutation-counting variant treats different coin orders as different solutions.

For example:

```text
Coins: [1, 2]
Amount: 3
```

The valid ordered sequences are:

```text
1 + 1 + 1
1 + 2
2 + 1
```

The answer is three.

# 🗁 DP State for Ordered Sequences

Define:

\[
DP[x] =
\text{number of ordered sequences that produce amount } x
\]

Base case:

\[
DP[0] = 1
\]

For every amount, consider each coin that can be selected as the final coin.

The recurrence is:

\[
DP[x] =
\sum_{\substack{c \in Coins\\c \leq x}}
DP[x-c]
\]

# 🗁 Ordered Sequence Implementation

```typescript
function countCoinPermutations(
  coins: number[],
  amount: number
): number {
  if (
    !Number.isSafeInteger(amount) ||
    amount < 0
  ) {
    throw new Error("Amount must be a non-negative safe integer.");
  }

  if (
    coins.some(
      coin => !Number.isSafeInteger(coin) || coin <= 0
    )
  ) {
    throw new Error("Coin denominations must be positive safe integers.");
  }

  const denominations = [...new Set(coins)];

  const dp: number[] = new Array(amount + 1).fill(0);

  dp[0] = 1;

  for (let currentAmount = 1; currentAmount <= amount; currentAmount++) {
    for (const coin of denominations) {
      if (coin <= currentAmount) {
        dp[currentAmount] += dp[currentAmount - coin];
      }
    }
  }

  return dp[amount];
}

console.log(
  countCoinPermutations([1, 2], 3)
); // 3

console.log(
  countCoinPermutations([1, 2, 5], 5)
); // 9
```

**Complexity analysis**

* Time complexity: \(O(A \times C)\).
* Auxiliary space complexity: \(O(A)\).

# 🗁 Why Loop Order Changes the Result

The two counting algorithms use the same recurrence but different iteration orders.

**Combinations: coin first**

```typescript
for (const coin of coins) {
  for (let amount = coin; amount <= target; amount++) {
    dp[amount] += dp[amount - coin];
  }
}
```

Each denomination is introduced in a fixed order. This avoids counting different arrangements of the same combination.

**Ordered sequences: amount first**

```typescript
for (let amount = 1; amount <= target; amount++) {
  for (const coin of coins) {
    if (coin <= amount) {
      dp[amount] += dp[amount - coin];
    }
  }
}
```

Every possible final coin is considered for each amount. Different coin orders are counted separately.

For denominations `[1, 2]` and target `3`:

| Variant | Counted Solutions | Total |
|---|---|---:|
| Combinations | `1+1+1`, `1+2` | 2 |
| Ordered sequences | `1+1+1`, `1+2`, `2+1` | 3 |

This loop-order distinction is one of the most important concepts in counting Dynamic Programming problems.

# 🗁 Coin Change Reachability

Sometimes the objective is only to determine whether an amount can be formed.

Define:

\[
DP[x] =
\begin{cases}
true & \text{if amount } x \text{ is achievable} \\
false & \text{otherwise}
\end{cases}
\]

Base case:

\[
DP[0] = true
\]

Transition:

\[
DP[x] =
\bigvee_{\substack{c \in Coins\\c \leq x}}
DP[x-c]
\]

Implementation:

```typescript
function canMakeAmount(
  coins: number[],
  amount: number
): boolean {
  if (
    !Number.isSafeInteger(amount) ||
    amount < 0
  ) {
    throw new Error("Amount must be a non-negative safe integer.");
  }

  if (
    coins.some(
      coin => !Number.isSafeInteger(coin) || coin <= 0
    )
  ) {
    throw new Error("Coin denominations must be positive safe integers.");
  }

  const denominations = [...new Set(coins)];

  const dp: boolean[] = new Array(amount + 1).fill(false);

  dp[0] = true;

  for (let currentAmount = 1; currentAmount <= amount; currentAmount++) {
    for (const coin of denominations) {
      if (
        coin <= currentAmount &&
        dp[currentAmount - coin]
      ) {
        dp[currentAmount] = true;
        break;
      }
    }
  }

  return dp[amount];
}

console.log(canMakeAmount([1, 3, 4], 6)); // true
console.log(canMakeAmount([2, 4], 7)); // false
console.log(canMakeAmount([5, 10], 0)); // true
```

**Complexity analysis**

* Time complexity: \(O(A \times C)\).
* Auxiliary space complexity: \(O(A)\).

# 🗁 GCD-Based Reachability Optimization

A useful mathematical property can identify some impossible targets before running Dynamic Programming.

If all coin denominations have a greatest common divisor of `g`, every achievable amount must be divisible by `g`.

For example:

```text
Coins: [6, 10, 14]
GCD:   2
```

Only even amounts can be formed.

Therefore, an odd target is immediately unreachable.

The condition is:

\[
gcd(Coins) \mid Amount
\]

This is a necessary condition, not a sufficient one.

For example, denominations `[4, 6]` have GCD `2`, but target `2` cannot be formed.

Implementation:

```typescript
function gcd(a: number, b: number): number {
  while (b !== 0) {
    const remainder = a % b;
    a = b;
    b = remainder;
  }

  return a;
}

function gcdOfCoins(coins: number[]): number {
  return coins.reduce(
    (result, coin) => gcd(result, coin)
  );
}

function canPassGcdCheck(
  coins: number[],
  amount: number
): boolean {
  if (amount === 0) {
    return true;
  }

  if (coins.length === 0) {
    return false;
  }

  const commonDivisor = gcdOfCoins(coins);

  return amount % commonDivisor === 0;
}

console.log(canPassGcdCheck([6, 10, 14], 18)); // true
console.log(canPassGcdCheck([6, 10, 14], 15)); // false
```

The GCD check takes:

\[
O(C \log M)
\]

where `M` is the largest denomination.

It can be used as a quick rejection test before running a full DP algorithm.

# 🗁 Unlimited vs Limited Coin Supply

The algorithms above assume unlimited availability of each denomination.

For example, with:

```text
Coins: [1, 3, 5]
Amount: 10
```

Any denomination can be reused as many times as needed.

A limited-supply version changes the problem.

Suppose the available physical coins are:

```text
1, 1, 3, 5
```

Now only two coins of denomination `1` are available.

This is a bounded coin change problem.

It can be modeled using:

* Two-dimensional DP over coin types and amounts.
* Binary decomposition of coin quantities.
* More advanced bounded-knapsack optimizations.

The unlimited and limited versions should not be treated as interchangeable.

# 🗁 Common Mistakes

**Confusing combinations with permutations**

`1 + 2` and `2 + 1` are the same combination but different ordered sequences.

**Using the wrong loop order**

Coin-first iteration counts combinations. Amount-first iteration counts ordered sequences.

**Incorrect base case**

For counting problems, `dp[0] = 1`, not zero. There is one way to make zero: select no coins.

**Using greedy for every denomination system**

Greedy selection does not always produce the minimum number of coins.

**Allowing zero or negative denominations**

The standard algorithms require positive coin denominations.

**Counting duplicate denominations more than once**

If denominations represent values, duplicate entries should be removed before counting.

**Confusing unlimited and bounded supply**

Ascending amount iteration in unbounded coin change permits reuse of the current denomination. Limited supply requires a different transition or iteration strategy.

**Ignoring unreachable states**

Minimum coin change must return `-1` when the target cannot be formed.

**Integer overflow in counting problems**

JavaScript `number` cannot represent every integer exactly beyond:

\[
2^{53} - 1
\]

For exact large combination or permutation counts, use `bigint` and initialize the DP array with `0n`.

# 🗁 BigInt for Exact Counting

Counting combinations can produce very large values.

The following implementation uses `bigint` to preserve exact integer results.

```typescript
function countCoinCombinationsBigInt(
  coins: number[],
  amount: number
): bigint {
  if (
    !Number.isSafeInteger(amount) ||
    amount < 0
  ) {
    throw new Error("Amount must be a non-negative safe integer.");
  }

  if (
    coins.some(
      coin => !Number.isSafeInteger(coin) || coin <= 0
    )
  ) {
    throw new Error("Coin denominations must be positive safe integers.");
  }

  const denominations = [...new Set(coins)];

  const dp: bigint[] = new Array(amount + 1).fill(0n);

  dp[0] = 1n;

  for (const coin of denominations) {
    for (let currentAmount = coin; currentAmount <= amount; currentAmount++) {
      dp[currentAmount] += dp[currentAmount - coin];
    }
  }

  return dp[amount];
}

console.log(
  countCoinCombinationsBigInt([1, 2, 5], 5).toString()
); // "4"
```

**Complexity analysis**

The number of DP transitions remains:

* Time complexity: \(O(A \times C)\), excluding the additional cost of arbitrary-precision arithmetic.
* Auxiliary space complexity: \(O(A)\) BigInt values.

The actual arithmetic cost grows with the number of bits in the stored values.

# 🗁 Choosing the Correct Coin Change Algorithm

```mermaid
flowchart TD
    A["Coin Change Problem"] --> B{"What is the objective?"}
    B -->|"Minimum number of coins"| C["Minimum Coin DP"]
    B -->|"Count combinations"| D["Coin-first DP"]
    B -->|"Count ordered sequences"| E["Amount-first DP"]
    B -->|"Check reachability"| F["Boolean DP"]
    B -->|"Return selected coins"| G["DP with predecessor tracking"]
    C --> H["O(A × C) time"]
    D --> H
    E --> H
    F --> H
    G --> H
```

# 🗁 Complexity Summary

Let:

* `A` represent the target amount.
* `C` represent the number of distinct coin denominations.

| Problem Variant | Time Complexity | Auxiliary Space |
|---|---:|---:|
| Minimum coin count | \(O(A \times C)\) | \(O(A)\) |
| Minimum coin reconstruction | \(O(A \times C)\) | \(O(A)\) |
| Combination counting | \(O(A \times C)\) | \(O(A)\) |
| Ordered sequence counting | \(O(A \times C)\) | \(O(A)\) |
| Reachability | \(O(A \times C)\) | \(O(A)\) |
| GCD pre-check | \(O(C \log M)\) | \(O(1)\) |

These are pseudo-polynomial algorithms because their complexity depends on the numerical target amount, not only on the number of bits needed to represent it.

# 🗁 Key Takeaways

* Coin Change is a family of Dynamic Programming problems.
* Minimum coin change minimizes the number of selected coins.
* Combination counting treats different coin orders as the same solution.
* Permutation counting treats different coin orders as separate solutions.
* The minimum coin problem uses `dp[0] = 0`.
* Counting problems use `dp[0] = 1`.
* Coin-first iteration counts combinations.
* Amount-first iteration counts ordered sequences.
* Unlimited coin supply requires transitions that allow repeated use of denominations.
* Greedy algorithms are not universally optimal for minimum coin change.
* Predecessor tracking reconstructs an optimal coin selection.
* GCD can reject some unreachable targets before DP execution.
* BigInt is useful when exact counting results exceed JavaScript's safe integer range.

# 🗁 Practice Exercises

1. Implement minimum coin change using bottom-up Dynamic Programming.
2. Return the actual coin selection for a minimum coin solution.
3. Count combinations for a target amount.
4. Count ordered sequences for a target amount.
5. Explain why `[1, 2]` with target `3` produces different combination and permutation counts.
6. Implement coin change reachability.
7. Add a GCD-based rejection check.
8. Solve the problem using memoization.
9. Implement a bounded coin change solution where each denomination has a limited quantity.
10. Use BigInt to count combinations exactly.
11. Compare greedy and Dynamic Programming solutions using `[1, 3, 4]` and target `6`.
12. Analyze the effect of changing the coin-first and amount-first loop order.
13. Explain why the coin change algorithms are pseudo-polynomial.
14. Compare the minimum coin, combination counting, and ordered sequence recurrences.

For every implementation, state the input assumptions, define the DP state, establish the base case, derive the transition, and analyze time and auxiliary space complexity.
