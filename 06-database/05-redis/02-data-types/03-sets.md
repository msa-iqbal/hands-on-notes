# Redis Sets

Redis Sets are unordered collections of unique string elements.

Unlike Redis Lists, which preserve element order and allow duplicates, Redis Sets automatically prevent duplicate values and do not guarantee element ordering.

Sets are especially useful for managing unique collections, tracking relationships, finding common elements, eliminating duplicates, and implementing membership-based features.

Common use cases include:

* Unique website visitors.
* User roles and permissions.
* Tags and categories.
* Social network relationships.
* Online user tracking.
* Product categories.
* Unique event participants.
* Set-based recommendations.

This document covers Redis Set fundamentals, insertion and removal commands, membership checks, set operations, random selection, and practical application patterns.

# 🗁 What Are Redis Sets?

A Redis Set is an unordered collection of unique strings associated with a key.

Example:

```redis
SADD programming:languages "JavaScript" "Python" "PHP"
```

Retrieve the elements:

```redis
SMEMBERS programming:languages
```

Example output:

```text
1) "JavaScript"
2) "Python"
3) "PHP"
```

The returned order is not guaranteed.

Adding an existing element does not create a duplicate.

Example:

```redis
SADD programming:languages "JavaScript"
```

Output:

```text
(integer) 0
```

The element already exists, so Redis does not add another copy.

# 🗁 Redis Set Characteristics

| Characteristic | Description |
| --- | --- |
| Data structure | Unordered collection |
| Element type | Strings |
| Duplicates | Not allowed |
| Ordering | Not guaranteed |
| Membership checks | Efficient |
| Set operations | Union, intersection, and difference |
| Maximum elements | Up to \(2^{32}-1\) elements per Set |
| Element size | Each string can be up to 512 MB |
| Expiration | Supported at the key level |
| Atomicity | Individual commands execute atomically |

Redis internally uses different representations depending on the dataset.

Small sets containing suitable integer values can use an optimized integer representation. Other sets use a hash-table-based representation.

This allows Redis to optimize memory usage while maintaining efficient set operations.

# 🗁 SADD Command

`SADD` adds one or more elements to a Set.

Syntax:

```redis
SADD key member [member ...]
```

Example:

```redis
SADD users "Alice"
```

Add multiple members:

```redis
SADD users "Alice" "Bob" "Charlie"
```

Output:

```text
(integer) 3
```

The returned integer represents the number of newly added members.

Try adding an existing member:

```redis
SADD users "Alice"
```

Output:

```text
(integer) 0
```

Redis does not insert duplicate elements.

Create a Set of programming languages:

```redis
SADD programming:languages \
  "JavaScript" \
  "TypeScript" \
  "Python" \
  "PHP" \
  "Go"
```

# 🗁 SMEMBERS Command

`SMEMBERS` returns all members of a Set.

Syntax:

```redis
SMEMBERS key
```

Example:

```redis
SMEMBERS programming:languages
```

Possible output:

```text
1) "JavaScript"
2) "TypeScript"
3) "Python"
4) "PHP"
5) "Go"
```

The order can differ between executions.

Important considerations:

* All members are returned.
* The operation has O(N) complexity.
* Large Sets can produce substantial network responses.
* Use `SSCAN` when iterating through large Sets incrementally.

# 🗁 SISMEMBER Command

`SISMEMBER` checks whether a member exists in a Set.

Syntax:

```redis
SISMEMBER key member
```

Example:

```redis
SADD users "Alice" "Bob" "Charlie"

SISMEMBER users "Alice"
```

Output:

```text
(integer) 1
```

Check a nonexistent member:

```redis
SISMEMBER users "David"
```

Output:

```text
(integer) 0
```

Return values:

| Result | Meaning |
| --- | --- |
| `1` | Member exists |
| `0` | Member does not exist or the Set key is missing |

Membership checks are generally O(1), making Sets useful for fast uniqueness and membership validation.

# 🗁 SMISMEMBER Command

`SMISMEMBER` checks multiple members in one command.

Syntax:

```redis
SMISMEMBER key member [member ...]
```

Example:

```redis
SADD users "Alice" "Bob" "Charlie"

SMISMEMBER users "Alice" "David" "Bob"
```

Output:

```text
1) (integer) 1
2) (integer) 0
3) (integer) 1
```

Each result corresponds to the member at the same position in the request.

This is useful when checking several memberships without issuing separate commands.

# 🗁 SCARD Command

`SCARD` returns the number of members in a Set.

Syntax:

```redis
SCARD key
```

Example:

```redis
SADD online:users "Alice" "Bob" "Charlie"

SCARD online:users
```

Output:

```text
(integer) 3
```

If the key does not exist:

```redis
SCARD missing:set
```

Output:

```text
(integer) 0
```

This command has O(1) complexity.

It is useful for counting unique members, participants, visitors, and other distinct entities.

# 🗁 SREM Command

`SREM` removes one or more members from a Set.

Syntax:

```redis
SREM key member [member ...]
```

Example:

```redis
SADD online:users "Alice" "Bob" "Charlie"

SREM online:users "Bob"
```

Output:

```text
(integer) 1
```

Remove multiple members:

```redis
SREM online:users "Alice" "Charlie"
```

The returned integer indicates how many members were removed.

Removing a nonexistent member does not produce an error.

If the last member is removed, Redis deletes the empty Set key.

# 🗁 SPOP Command

`SPOP` removes and returns one or more random members from a Set.

Syntax:

```redis
SPOP key [count]
```

Example:

```redis
SADD participants "Alice" "Bob" "Charlie" "David"

SPOP participants
```

Redis returns one member and removes it from the Set.

Remove multiple random members:

```redis
SPOP participants 2
```

Important characteristics:

* The selected members are removed.
* The selection is random.
* The returned count cannot exceed the number of available members.
* Requesting multiple members returns a collection.

This command is useful for random assignment, selection pools, and sampling workflows where selected members should no longer remain available.

# 🗁 SRANDMEMBER Command

`SRANDMEMBER` returns random members without removing them.

Syntax:

```redis
SRANDMEMBER key [count]
```

Example:

```redis
SADD participants "Alice" "Bob" "Charlie" "David"

SRANDMEMBER participants
```

Return multiple members:

```redis
SRANDMEMBER participants 2
```

The Set remains unchanged.

The behavior of the `count` argument is important:

| Count | Behavior |
| --- | --- |
| Omitted | Returns one random member |
| Positive | Returns up to that many unique members |
| Negative | Returns the requested number of members, allowing duplicates |

Example:

```redis
SRANDMEMBER participants -5
```

This can return five values even when the Set contains fewer than five members because repeated values are allowed in negative-count sampling.

# 🗁 SMOVE Command

`SMOVE` moves a member from one Set to another atomically.

Syntax:

```redis
SMOVE source destination member
```

Example:

```redis
SADD pending:users "Alice" "Bob" "Charlie"

SMOVE pending:users active:users "Alice"
```

The member is removed from the source and added to the destination.

Inspect both Sets:

```redis
SMEMBERS pending:users

SMEMBERS active:users
```

Important behavior:

* Returns `1` if the member was moved.
* Returns `0` if the member was not present in the source.
* Creates the destination Set if necessary.
* If the destination already contains the member, the source member is still removed.
* Deletes the source key when it becomes empty.

This is useful for moving users between groups or transferring items between states.

# 🗁 SUNION Command

`SUNION` returns the union of multiple Sets.

A union contains every distinct member appearing in at least one input Set.

Syntax:

```redis
SUNION key [key ...]
```

Example:

```redis
SADD frontend "JavaScript" "TypeScript" "CSS"

SADD backend "JavaScript" "Python" "PHP"
```

Find all technologies:

```redis
SUNION frontend backend
```

Result:

```text
1) "JavaScript"
2) "TypeScript"
3) "CSS"
4) "Python"
5) "PHP"
```

The output order is not guaranteed.

The duplicate `JavaScript` value appears only once.

# 🗁 SUNIONSTORE Command

`SUNIONSTORE` calculates the union of multiple Sets and stores the result in a destination Set.

Syntax:

```redis
SUNIONSTORE destination key [key ...]
```

Example:

```redis
SADD frontend "JavaScript" "TypeScript" "CSS"

SADD backend "JavaScript" "Python" "PHP"

SUNIONSTORE all:technologies frontend backend
```

Retrieve the result:

```redis
SMEMBERS all:technologies
```

The destination key is overwritten with the calculated result.

If the resulting union is empty, Redis removes the destination key.

# 🗁 SINTER Command

`SINTER` returns the intersection of multiple Sets.

An intersection contains only members present in every input Set.

Syntax:

```redis
SINTER key [key ...]
```

Example:

```redis
SADD frontend "JavaScript" "TypeScript" "CSS"

SADD backend "JavaScript" "Python" "PHP"

SINTER frontend backend
```

Result:

```text
1) "JavaScript"
```

This is useful for finding shared interests, common permissions, overlapping categories, or users belonging to multiple groups.

# 🗁 SINTERSTORE Command

`SINTERSTORE` calculates the intersection and stores the result in a destination Set.

Syntax:

```redis
SINTERSTORE destination key [key ...]
```

Example:

```redis
SINTERSTORE shared:technologies frontend backend
```

Retrieve the result:

```redis
SMEMBERS shared:technologies
```

The destination is overwritten with the intersection result.

If no members are shared, the destination key is removed.

# 🗁 SINTERCARD Command

`SINTERCARD` returns the number of members in the intersection of multiple Sets without returning the members themselves.

Syntax:

```redis
SINTERCARD numkeys key [key ...] [LIMIT limit]
```

Example:

```redis
SADD group:frontend "Alice" "Bob" "Charlie"

SADD group:backend "Bob" "Charlie" "David"

SINTERCARD 2 group:frontend group:backend
```

Output:

```text
(integer) 2
```

The shared members are `Bob` and `Charlie`.

Use `LIMIT` to stop counting after a specified number of matches.

Example:

```redis
SINTERCARD 2 group:frontend group:backend LIMIT 1
```

This can be useful when an application only needs to know whether at least one common member exists.

# 🗁 SDIFF Command

`SDIFF` returns members present in the first Set but absent from all subsequent Sets.

Syntax:

```redis
SDIFF key [key ...]
```

Example:

```redis
SADD registered:users "Alice" "Bob" "Charlie" "David"

SADD active:users "Alice" "Charlie"

SDIFF registered:users active:users
```

Result:

```text
1) "Bob"
2) "David"
```

The operation is directional.

Reversing the input order can produce a different result.

```redis
SDIFF active:users registered:users
```

This returns no members because every active user is also registered.

# 🗁 SDIFFSTORE Command

`SDIFFSTORE` calculates a Set difference and stores the result.

Syntax:

```redis
SDIFFSTORE destination key [key ...]
```

Example:

```redis
SDIFFSTORE inactive:users registered:users active:users
```

Retrieve the result:

```redis
SMEMBERS inactive:users
```

This is useful for storing derived groups, such as inactive users or products missing from a particular category.

# 🗁 Set Operation Comparison

| Operation | Purpose | Example |
| --- | --- | --- |
| Union | All unique members from all Sets | `SUNION A B` |
| Intersection | Members shared by all Sets | `SINTER A B` |
| Difference | Members in the first Set but not subsequent Sets | `SDIFF A B` |
| Intersection count | Number of shared members | `SINTERCARD 2 A B` |

Consider:

```text
A = {Alice, Bob, Charlie}

B = {Bob, Charlie, David}
```

Results:

```text
A ∪ B = {Alice, Bob, Charlie, David}

A ∩ B = {Bob, Charlie}

A - B = {Alice}

B - A = {David}
```

These operations are fundamental to Redis Set-based data modeling.

# 🗁 SSCAN Command

`SSCAN` iterates through a Set incrementally.

Syntax:

```redis
SSCAN key cursor [MATCH pattern] [COUNT count]
```

Example:

```redis
SSCAN users 0
```

Redis returns a cursor and a batch of members.

Continue using the returned cursor:

```redis
SSCAN users 17
```

The cursor is illustrative; always use the cursor returned by the previous response.

**MATCH**

Filter returned members by a glob-style pattern.

```redis
SSCAN users 0 MATCH "A*" COUNT 100
```

**COUNT**

Provides a hint about the desired number of elements returned in a batch.

```redis
SSCAN users 0 COUNT 50
```

Important considerations:

* The iteration finishes when Redis returns cursor `0`.
* The returned count is not guaranteed to match the requested `COUNT`.
* A scan can return duplicate elements.
* Elements may be added or removed while iteration is running.
* A complete iteration is not an atomic snapshot.

Use `SSCAN` for iterating through large Sets without retrieving every member in one response.

# 🗁 Redis Sets for Unique Visitors

A common use case is tracking unique website visitors.

Example:

```redis
SADD visitors:2026-11-24 "user:1001"

SADD visitors:2026-11-24 "user:1002"

SADD visitors:2026-11-24 "user:1001"
```

Count unique visitors:

```redis
SCARD visitors:2026-11-24
```

Output:

```text
(integer) 2
```

The repeated visit from `user:1001` does not create another Set member.

This is useful when an application needs exact unique counts for a bounded collection.

For very large cardinalities where approximate counting is acceptable, Redis HyperLogLogs may be more memory-efficient.

# 🗁 Redis Sets for User Relationships

Sets can represent relationships between users.

Example: followers of a user.

```redis
SADD user:1001:followers "user:1002"

SADD user:1001:followers "user:1003"

SADD user:1001:followers "user:1004"
```

Retrieve followers:

```redis
SMEMBERS user:1001:followers
```

Count followers:

```redis
SCARD user:1001:followers
```

Check whether a particular user follows another:

```redis
SISMEMBER user:1001:followers "user:1002"
```

Example: people followed by a user.

```redis
SADD user:1001:following "user:1002" "user:1003"

SADD user:1002:following "user:1001" "user:1003"
```

Find users followed by both accounts:

```redis
SINTER user:1001:following user:1002:following
```

This can help implement simple mutual-interest and recommendation features.

# 🗁 Redis Sets for Permissions

Sets can store unique permissions associated with a user or role.

Example:

```redis
SADD role:admin:permissions \
  "users:read" \
  "users:create" \
  "users:update" \
  "users:delete"
```

Check permission membership:

```redis
SISMEMBER role:admin:permissions "users:delete"
```

Find common permissions between two roles:

```redis
SINTER role:admin:permissions role:editor:permissions
```

This is useful for representing permission collections, although a complete authorization system also needs a clear policy for role inheritance, resource scope, and permission evaluation.

# 🗁 Redis Set Expiration

Redis Sets support expiration at the key level.

Example:

```redis
SADD temporary:participants "Alice" "Bob"

EXPIRE temporary:participants 3600
```

The Set expires after one hour.

Inspect the remaining lifetime:

```redis
TTL temporary:participants
```

Set expiration during a workflow:

```redis
SADD event:participants "user:1001"

EXPIRE event:participants 86400
```

Expiration applies to the entire Set, not to individual members.

# 🗁 Redis Set Performance Considerations

Redis Sets are optimized for membership checks and set operations.

Typical time complexities:

| Command | Time Complexity |
| --- | --- |
| `SADD` | O(1) per member |
| `SREM` | O(1) per member |
| `SISMEMBER` | O(1) |
| `SMISMEMBER` | O(N) for N requested members |
| `SCARD` | O(1) |
| `SMEMBERS` | O(N) |
| `SPOP` | O(1) for one member; O(N) for N returned members |
| `SRANDMEMBER` | O(1) for one member; depends on requested count for multiple members |
| `SMOVE` | O(1) |
| `SUNION` | O(N) across the input Sets |
| `SINTER` | Depends on the sizes of the input Sets |
| `SDIFF` | Depends on the sizes of the input Sets |
| `SSCAN` | O(1) per call on average; O(N) for a complete iteration |

Performance recommendations:

* Use `SISMEMBER` for individual membership checks.
* Use `SMISMEMBER` when checking multiple members.
* Avoid `SMEMBERS` on extremely large Sets when incremental scanning is more appropriate.
* Use `SCARD` for efficient cardinality checks.
* Use Set operations when the application needs exact membership relationships.
* Consider HyperLogLogs for approximate unique counting at very large scale.
* Avoid storing unnecessarily large values as Set members.

# 🗁 Redis Sets vs Redis Lists

| Feature | Redis Sets | Redis Lists |
| --- | --- | --- |
| Ordering | Unordered | Ordered |
| Duplicate elements | Not allowed | Allowed |
| Insertion | Add members | Insert at either end |
| Removal | Remove by value or random selection | Remove from either end or by value |
| Membership check | Efficient | Requires traversal |
| Set operations | Union, intersection, difference | Not available directly |
| Common use | Unique collections | Queues and stacks |

Choose Sets when uniqueness and membership operations are important.

Choose Lists when order and sequential processing are important.

# 🗁 Redis Sets vs HyperLogLogs

Both can be used for unique counting, but they have different guarantees.

| Feature | Redis Sets | HyperLogLogs |
| --- | --- | --- |
| Stores individual members | Yes | No, stores probabilistic summaries |
| Unique count | Exact | Approximate |
| Membership checks | Yes | No |
| Union | Yes | Yes, through HLL-specific commands |
| Memory usage | Depends on member count and representation | Approximately 12 KB per structure at full precision |
| Typical use | Unique collections and relationships | Large-scale unique counting |

Use Sets when you need to retrieve members or perform membership checks.

Use HyperLogLogs when approximate cardinality is sufficient and storing every individual member would consume too much memory.

# 🗁 Practical Exercise

Open `redis-cli` and complete the following exercises.

**Create user Sets**

```redis
SADD users "Alice" "Bob" "Charlie" "David"
```

**Create another group**

```redis
SADD premium:users "Alice" "Charlie" "Edward"
```

**Retrieve all users**

```redis
SMEMBERS users
```

**Check membership**

```redis
SISMEMBER users "Alice"

SISMEMBER users "Edward"
```

**Check multiple memberships**

```redis
SMISMEMBER users "Alice" "Bob" "Edward"
```

**Count users**

```redis
SCARD users
```

**Remove a user**

```redis
SREM users "David"
```

**Find all users across both groups**

```redis
SUNION users premium:users
```

**Find shared users**

```redis
SINTER users premium:users
```

**Find users who are not premium**

```redis
SDIFF users premium:users
```

**Store the intersection**

```redis
SINTERSTORE shared:users users premium:users
```

**Move a user between groups**

```redis
SMOVE users blocked:users "Bob"
```

**Select a random user without removing them**

```redis
SRANDMEMBER users
```

**Select and remove a random user**

```redis
SPOP users
```

**Count shared members without retrieving them**

```redis
SINTERCARD 2 users premium:users
```

**Iterate through members**

```redis
SSCAN users 0 COUNT 10
```

Continue scanning with the cursor returned by Redis until it returns `0`.

# 🗁 Mini Project: Redis-Based User Interest Matching

Build a simple interest-matching system using Redis Sets.

**Requirements**

* Store interests for each user.
* Prevent duplicate interests.
* Find shared interests between users.
* Count common interests.
* Find users with a particular interest.
* Recommend users with overlapping interests.

**Create user interest Sets**

```redis
SADD user:1001:interests "JavaScript" "Redis" "Node.js"

SADD user:1002:interests "Redis" "Node.js" "PostgreSQL"

SADD user:1003:interests "Python" "Django" "PostgreSQL"
```

**Find shared interests**

```redis
SINTER user:1001:interests user:1002:interests
```

Expected result:

```text
1) "Redis"
2) "Node.js"
```

**Count shared interests**

```redis
SINTERCARD 2 user:1001:interests user:1002:interests
```

Expected result:

```text
(integer) 2
```

**Find interests unique to one user**

```redis
SDIFF user:1001:interests user:1002:interests
```

Expected result:

```text
1) "JavaScript"
```

**Create an index of users by interest**

```redis
SADD interest:Redis "user:1001" "user:1002"

SADD interest:Node.js "user:1001" "user:1002"

SADD interest:PostgreSQL "user:1002" "user:1003"
```

Find users interested in Redis:

```redis
SMEMBERS interest:Redis
```

Find users interested in both Redis and Node.js:

```redis
SINTER interest:Redis interest:Node.js
```

**Node.js implementation**

Install the Redis client:

```bash
npm install redis
```

Create `interest-matching.js`:

```javascript
import { createClient } from "redis";

const redis = createClient({
  url: "redis://localhost:6379",
});

redis.on("error", (error) => {
  console.error("Redis error:", error);
});

await redis.connect();

async function addInterests(userId, interests) {
  const key = `user:${userId}:interests`;

  if (interests.length > 0) {
    await redis.sAdd(key, interests);
  }
}

async function getInterests(userId) {
  return redis.sMembers(
    `user:${userId}:interests`
  );
}

async function getSharedInterests(userA, userB) {
  return redis.sInter([
    `user:${userA}:interests`,
    `user:${userB}:interests`,
  ]);
}

async function getCommonInterestCount(userA, userB) {
  return redis.sInterCard(
    [
      `user:${userA}:interests`,
      `user:${userB}:interests`,
    ]
  );
}

async function findUsersByInterest(interest) {
  return redis.sMembers(
    `interest:${interest}`
  );
}

async function main() {
  await addInterests(1001, [
    "JavaScript",
    "Redis",
    "Node.js",
  ]);

  await addInterests(1002, [
    "Redis",
    "Node.js",
    "PostgreSQL",
  ]);

  console.log(
    "User 1001:",
    await getInterests(1001)
  );

  console.log(
    "Shared interests:",
    await getSharedInterests(1001, 1002)
  );

  console.log(
    "Common interest count:",
    await getCommonInterestCount(1001, 1002)
  );

  console.log(
    "Redis enthusiasts:",
    await findUsersByInterest("Redis")
  );
}

try {
  await main();
} finally {
  await redis.close();
}
```

Run:

```bash
node interest-matching.js
```

This demonstrates Set membership and intersection operations.

For a complete production implementation, maintain the user-to-interest Sets and interest-to-user Sets together whenever interests are added or removed. Consider atomic updates when consistency between these two indexes is required.

# 🗁 Knowledge Check

* What is a Redis Set?
* Why does Redis Set prevent duplicate members?
* Does Redis Set preserve insertion order?
* What does `SADD` return?
* What is the difference between `SMEMBERS` and `SSCAN`?
* How does `SISMEMBER` work?
* What does `SMISMEMBER` return?
* What does `SCARD` measure?
* What is the difference between `SPOP` and `SRANDMEMBER`?
* What does `SMOVE` do?
* What is a Set union?
* What is a Set intersection?
* What is a Set difference?
* Why does the order of keys matter in `SDIFF`?
* What is the purpose of `SINTERCARD`?
* How does `SSCAN` use cursors?
* Why can `SSCAN` return duplicate members?
* How can Redis Sets track unique website visitors?
* When should HyperLogLogs be preferred over Sets?
* What is the difference between Redis Sets and Lists?

# 🗁 Key Takeaways

* Redis Sets are unordered collections of unique strings.
* Duplicate members are automatically ignored.
* `SADD` adds members and `SREM` removes them.
* `SISMEMBER` and `SMISMEMBER` check membership.
* `SCARD` returns the number of members.
* `SPOP` removes random members, while `SRANDMEMBER` does not remove them.
* `SMOVE` transfers members between Sets atomically.
* `SUNION`, `SINTER`, and `SDIFF` perform fundamental set operations.
* `SSCAN` supports incremental iteration over large Sets.
* Sets are useful for unique visitors, relationships, permissions, and recommendation systems.
* HyperLogLogs provide approximate cardinality when storing every unique member is unnecessary.

# 🗁 Further Reading

* [Redis Sets](https://redis.io/docs/latest/develop/data-types/sets/)
* [SADD Command](https://redis.io/docs/latest/commands/sadd/)
* [SMEMBERS Command](https://redis.io/docs/latest/commands/smembers/)
* [SISMEMBER Command](https://redis.io/docs/latest/commands/sismember/)
* [SMISMEMBER Command](https://redis.io/docs/latest/commands/smismember/)
* [SCARD Command](https://redis.io/docs/latest/commands/scard/)
* [SPOP Command](https://redis.io/docs/latest/commands/spop/)
* [SRANDMEMBER Command](https://redis.io/docs/latest/commands/srandmember/)
* [SMOVE Command](https://redis.io/docs/latest/commands/smove/)
* [SUNION Command](https://redis.io/docs/latest/commands/sunion/)
* [SINTER Command](https://redis.io/docs/latest/commands/sinter/)
* [SDIFF Command](https://redis.io/docs/latest/commands/sdiff/)
* [SINTERCARD Command](https://redis.io/docs/latest/commands/sintercard/)
* [SSCAN Command](https://redis.io/docs/latest/commands/sscan/)
* [Redis HyperLogLogs](https://redis.io/docs/latest/develop/data-types/probabilistic/hyperloglogs/)
