# Redis Set Commands

Redis Sets are unordered collections of unique String elements. They provide efficient operations for adding, removing, checking, and combining values without storing duplicates.

Redis Sets are particularly useful for:

* Managing unique users.
* Tracking tags and categories.
* Maintaining unique visitors.
* Implementing relationships between entities.
* Finding common interests.
* Managing permissions and memberships.
* Performing set-based analytics.

Unlike Redis Lists, Sets do not preserve insertion order and automatically prevent duplicate elements.

# 🗁 Understanding Redis Sets

A Redis Set stores unique String elements under a key.

Example:

```redis
SADD skills "JavaScript" "TypeScript" "Node.js"
```

Conceptually:

```text
+----------------+
| JavaScript     |
| TypeScript     |
| Node.js        |
+----------------+
```

Adding an existing element does not create a duplicate:

```redis
SADD skills "JavaScript"
```

The Set remains unchanged.

Redis Sets are unordered. Their returned element order is not guaranteed.

# 🗁 SADD

`SADD` adds one or more members to a Set.

Syntax:

```redis
SADD key member [member ...]
```

Example:

```redis
SADD skills "JavaScript"
```

Add multiple members:

```redis
SADD skills "TypeScript" "Node.js" "Python"
```

Adding an existing member:

```redis
SADD skills "JavaScript"
```

Redis ignores the duplicate.

Return value:

* Number of newly added members.
* Existing members are not counted.
* If the key does not exist, Redis creates the Set automatically.

Example:

```redis
SADD colors "red" "green" "blue"
```

Result:

```text
3
```

Add an existing member:

```redis
SADD colors "red"
```

Result:

```text
0
```

# 🗁 SMEMBERS

`SMEMBERS` retrieves all members of a Set.

Syntax:

```redis
SMEMBERS key
```

Example:

```redis
SADD skills "JavaScript" "TypeScript" "Node.js"

SMEMBERS skills
```

Possible result:

```text
1) "JavaScript"
2) "Node.js"
3) "TypeScript"
```

The returned order is unspecified.

For very large Sets, retrieving every member at once may consume substantial network bandwidth and application memory. Consider `SSCAN` for incremental iteration.

# 🗁 SISMEMBER

`SISMEMBER` checks whether a member exists in a Set.

Syntax:

```redis
SISMEMBER key member
```

Example:

```redis
SADD skills "JavaScript" "TypeScript" "Node.js"

SISMEMBER skills "JavaScript"
```

Result:

```text
1
```

Check a missing member:

```redis
SISMEMBER skills "PHP"
```

Result:

```text
0
```

Return values:

* `1`: Member exists.
* `0`: Member does not exist or the Set does not exist.

This command is useful for membership checks and authorization-related lookups.

# 🗁 SMISMEMBER

`SMISMEMBER` checks whether multiple members exist in a Set.

Syntax:

```redis
SMISMEMBER key member [member ...]
```

Example:

```redis
SADD skills "JavaScript" "TypeScript" "Node.js"

SMISMEMBER skills "JavaScript" "Python" "Node.js"
```

Result:

```text
1) 1
2) 0
3) 1
```

Each result corresponds to the supplied member at the same position.

This is useful when checking multiple memberships in a single Redis command.

# 🗁 SCARD

`SCARD` returns the number of members in a Set.

Syntax:

```redis
SCARD key
```

Example:

```redis
SADD skills "JavaScript" "TypeScript" "Node.js"

SCARD skills
```

Result:

```text
3
```

If the key does not exist, Redis returns `0`.

# 🗁 SREM

`SREM` removes one or more members from a Set.

Syntax:

```redis
SREM key member [member ...]
```

Example:

```redis
SADD skills "JavaScript" "TypeScript" "Node.js" "Python"

SREM skills "Python"
```

Remove multiple members:

```redis
SREM skills "JavaScript" "Node.js"
```

Return value:

* Number of members actually removed.
* Missing members are ignored.
* If all members are removed, Redis deletes the empty Set key.

# 🗁 SPOP

`SPOP` removes and returns one or more randomly selected members from a Set.

Syntax:

```redis
SPOP key [count]
```

Example:

```redis
SADD lottery:participants "user:1" "user:2" "user:3" "user:4"

SPOP lottery:participants
```

Possible result:

```text
"user:3"
```

Remove multiple members:

```redis
SPOP lottery:participants 2
```

Redis returns up to two randomly selected members and removes them from the Set.

This is useful for:

* Random participant selection.
* Drawing winners.
* Random task assignment.
* Sampling without replacement.

The selection is random, not cryptographically secure.

# 🗁 SRANDMEMBER

`SRANDMEMBER` retrieves randomly selected members without removing them.

Syntax:

```redis
SRANDMEMBER key [count]
```

Example:

```redis
SADD participants "user:1" "user:2" "user:3" "user:4"

SRANDMEMBER participants
```

Possible result:

```text
"user:2"
```

Retrieve multiple members:

```redis
SRANDMEMBER participants 2
```

When the count is positive, Redis returns up to that many unique members.

When the count is negative, Redis can return repeated members because sampling is performed with replacement.

Example:

```redis
SRANDMEMBER participants -5
```

The result contains five selections, potentially including duplicates.

Unlike `SPOP`, `SRANDMEMBER` does not modify the original Set.

# 🗁 SPOP vs SRANDMEMBER

| Command | Random selection | Removes members | Allows repeated results |
| --- | --- | --- | --- |
| `SPOP` | Yes | Yes | No |
| `SRANDMEMBER` with positive count | Yes | No | No |
| `SRANDMEMBER` with negative count | Yes | No | Yes |

Use `SPOP` when selected members should be consumed.

Use `SRANDMEMBER` when random selection should not modify the Set.

# 🗁 SMOVE

`SMOVE` moves a member from one Set to another atomically.

Syntax:

```redis
SMOVE source destination member
```

Example:

```redis
SADD users:active "user:1" "user:2" "user:3"

SMOVE users:active users:inactive "user:2"
```

The member is removed from the source and added to the destination.

Return values:

* `1`: Member was present in the source and moved.
* `0`: Member was not present in the source.

If the destination does not exist, Redis creates it.

If the destination already contains the member, the source member is still removed and the destination remains unchanged.

# 🗁 SUNION

`SUNION` returns the union of multiple Sets.

The union contains every distinct member present in at least one supplied Set.

Syntax:

```redis
SUNION key [key ...]
```

Example:

```redis
SADD frontend "JavaScript" "TypeScript" "HTML"

SADD backend "Node.js" "Python" "JavaScript"

SUNION frontend backend
```

Possible result:

```text
1) "JavaScript"
2) "TypeScript"
3) "HTML"
4) "Node.js"
5) "Python"
```

The duplicate `"JavaScript"` appears only once.

Conceptually:

```text
Frontend       Backend
+----------+   +----------+
| JavaScript|  | Node.js  |
| TypeScript|  | Python   |
| HTML      |  | JavaScript
+----------+   +----------+

          UNION
             |
             v
+------------+------------+
| JavaScript | TypeScript |
| HTML       | Node.js    |
| Python     |            |
+------------+------------+
```

# 🗁 SUNIONSTORE

`SUNIONSTORE` calculates the union and stores the result in a destination Set.

Syntax:

```redis
SUNIONSTORE destination key [key ...]
```

Example:

```redis
SUNIONSTORE all:skills frontend backend
```

Retrieve the result:

```redis
SMEMBERS all:skills
```

The destination key is overwritten with the calculated result.

The command returns the number of members in the resulting Set.

Use `SUNION` when you only need the result temporarily.

Use `SUNIONSTORE` when you need to preserve the result for subsequent operations.

# 🗁 SINTER

`SINTER` returns the intersection of multiple Sets.

The intersection contains only members that exist in every supplied Set.

Syntax:

```redis
SINTER key [key ...]
```

Example:

```redis
SADD frontend "JavaScript" "TypeScript" "HTML"

SADD backend "JavaScript" "Node.js" "Python"

SINTER frontend backend
```

Result:

```text
1) "JavaScript"
```

This is useful for identifying common memberships, shared interests, and matching categories.

# 🗁 SINTERSTORE

`SINTERSTORE` calculates the intersection and stores the result in a destination Set.

Syntax:

```redis
SINTERSTORE destination key [key ...]
```

Example:

```redis
SINTERSTORE shared:skills frontend backend
```

Retrieve the result:

```redis
SMEMBERS shared:skills
```

The destination key is overwritten.

The command returns the number of members in the resulting Set.

# 🗁 SINTERCARD

`SINTERCARD` returns the number of members in the intersection without returning the actual members.

Syntax:

```redis
SINTERCARD numkeys key [key ...] [LIMIT limit]
```

Example:

```redis
SINTERCARD 2 frontend backend
```

Result:

```text
1
```

Use `LIMIT` to stop counting after a specified number of matching members.

```redis
SINTERCARD 2 frontend backend LIMIT 10
```

A limit of `0` means no limit.

This is useful when an application only needs to know how many shared members exist rather than retrieving them.

# 🗁 SDIFF

`SDIFF` returns the difference between the first Set and all subsequent Sets.

Syntax:

```redis
SDIFF key [key ...]
```

Example:

```redis
SADD frontend "JavaScript" "TypeScript" "HTML"

SADD backend "JavaScript" "Node.js" "Python"

SDIFF frontend backend
```

Result:

```text
1) "TypeScript"
2) "HTML"
```

The result contains members that exist in `frontend` but not in `backend`.

The order of the supplied keys matters.

Compare:

```redis
SDIFF frontend backend
```

With:

```redis
SDIFF backend frontend
```

The results are different.

# 🗁 SDIFFSTORE

`SDIFFSTORE` calculates the difference and stores it in a destination Set.

Syntax:

```redis
SDIFFSTORE destination key [key ...]
```

Example:

```redis
SDIFFSTORE frontend:only frontend backend
```

Retrieve the result:

```redis
SMEMBERS frontend:only
```

The destination key is overwritten with the calculated result.

# 🗁 Set Operation Comparison

Consider these Sets:

```redis
SADD A "JavaScript" "TypeScript" "HTML"

SADD B "JavaScript" "Node.js" "Python"
```

| Operation | Redis command | Result |
| --- | --- | --- |
| Union | `SUNION A B` | JavaScript, TypeScript, HTML, Node.js, Python |
| Intersection | `SINTER A B` | JavaScript |
| Difference | `SDIFF A B` | TypeScript, HTML |
| Reverse difference | `SDIFF B A` | Node.js, Python |

The operations can be understood mathematically:

Union:

\[
A \cup B
\]

Intersection:

\[
A \cap B
\]

Difference:

\[
A - B
\]

These operations are useful for filtering, matching, and analyzing relationships between collections.

# 🗁 SSCAN

`SSCAN` incrementally iterates over members of a Set.

Syntax:

```redis
SSCAN key cursor [MATCH pattern] [COUNT count]
```

Example:

```redis
SSCAN users 0
```

Redis returns a cursor and a batch of members.

Continue the iteration using the returned cursor:

```redis
SSCAN users 12
```

The actual cursor must come from the previous response; `12` here is only illustrative.

Use `MATCH` to filter returned members:

```redis
SSCAN users 0 MATCH "user:1*"
```

Use `COUNT` to provide a work-size hint:

```redis
SSCAN users 0 COUNT 100
```

Important characteristics:

* Iteration can require multiple commands.
* `COUNT` is a hint, not a guaranteed number of returned members.
* A non-zero cursor indicates that iteration should continue.
* A cursor of `0` indicates completion.
* Results can include duplicates if the Set changes during iteration.
* Members added or removed during iteration may or may not appear.

`SSCAN` is useful for processing large Sets without retrieving every member in one response.

# 🗁 Redis Set Command Summary

| Command | Purpose |
| --- | --- |
| `SADD` | Add members |
| `SMEMBERS` | Retrieve all members |
| `SISMEMBER` | Check one member |
| `SMISMEMBER` | Check multiple members |
| `SCARD` | Count members |
| `SREM` | Remove members |
| `SPOP` | Randomly remove members |
| `SRANDMEMBER` | Retrieve random members |
| `SMOVE` | Move a member between Sets |
| `SUNION` | Calculate union |
| `SUNIONSTORE` | Store union |
| `SINTER` | Calculate intersection |
| `SINTERSTORE` | Store intersection |
| `SINTERCARD` | Count intersection members |
| `SDIFF` | Calculate difference |
| `SDIFFSTORE` | Store difference |
| `SSCAN` | Incrementally iterate over members |

# 🗁 Practical Example: Unique Website Visitors

Redis Sets can track unique visitors for a specific day.

Add visitors:

```redis
SADD visitors:2026-11-24 "user:1001"

SADD visitors:2026-11-24 "user:1002"

SADD visitors:2026-11-24 "user:1001"
```

Count unique visitors:

```redis
SCARD visitors:2026-11-24
```

Result:

```text
2
```

Retrieve visitors:

```redis
SMEMBERS visitors:2026-11-24
```

Set a retention period:

```redis
EXPIRE visitors:2026-11-24 2592000
```

This keeps the daily visitor Set for 30 days.

Because duplicate members are ignored, each user contributes only once to the unique visitor count for that day.

# 🗁 Practical Example: User Interests

Suppose an application stores each user's interests in a Set.

```redis
SADD user:1001:interests "technology" "programming" "databases"

SADD user:1002:interests "programming" "design" "technology"
```

Find shared interests:

```redis
SINTER user:1001:interests user:1002:interests
```

Possible result:

```text
1) "technology"
2) "programming"
```

Count shared interests:

```redis
SINTERCARD 2 user:1001:interests user:1002:interests
```

Find interests unique to the first user:

```redis
SDIFF user:1001:interests user:1002:interests
```

This pattern can support simple recommendation and matching systems.

# 🗁 Practical Example: Random Giveaway

Store participants in a Set:

```redis
SADD giveaway:participants "user:1001" "user:1002" "user:1003" "user:1004" "user:1005"
```

Select one winner without removing them:

```redis
SRANDMEMBER giveaway:participants
```

Select and remove one winner:

```redis
SPOP giveaway:participants
```

Count remaining participants:

```redis
SCARD giveaway:participants
```

For a production giveaway, consider the randomness requirements, auditability, and fairness of the selection process.

# 🗁 Practical Example: Node.js Integration

Install the Redis client:

```bash
npm install redis
```

Connect to Redis:

```javascript
import { createClient } from "redis";

const redis = createClient({
  url: "redis://localhost:6379",
});

redis.on("error", (error) => {
  console.error("Redis error:", error);
});

await redis.connect();
```

Add members:

```javascript
const added = await redis.sAdd("skills", [
  "JavaScript",
  "TypeScript",
  "Node.js",
]);

console.log(added);
```

Retrieve all members:

```javascript
const skills = await redis.sMembers("skills");

console.log(skills);
```

Check membership:

```javascript
const exists = await redis.sIsMember(
  "skills",
  "JavaScript"
);

console.log(exists);
```

Check multiple members:

```javascript
const results = await redis.smIsMember("skills", [
  "JavaScript",
  "Python",
  "Node.js",
]);

console.log(results);
```

Count members:

```javascript
const count = await redis.sCard("skills");

console.log(count);
```

Remove members:

```javascript
await redis.sRem("skills", [
  "Node.js",
  "Python",
]);
```

Calculate a union:

```javascript
const allSkills = await redis.sUnion([
  "frontend",
  "backend",
]);

console.log(allSkills);
```

Calculate an intersection:

```javascript
const sharedSkills = await redis.sInter([
  "frontend",
  "backend",
]);

console.log(sharedSkills);
```

Calculate a difference:

```javascript
const frontendOnly = await redis.sDiff([
  "frontend",
  "backend",
]);

console.log(frontendOnly);
```

Select a random member:

```javascript
const participant = await redis.sRandMember(
  "giveaway:participants"
);

console.log(participant);
```

Close the connection:

```javascript
await redis.close();
```

# 🗁 Performance and Best Practices

* Use Sets when uniqueness is a core requirement.
* Use `SISMEMBER` for efficient membership checks.
* Use `SMISMEMBER` when checking multiple members.
* Use `SCARD` to count members without retrieving the entire Set.
* Use `SADD` instead of manually checking for duplicates before inserting.
* Use `SPOP` when selected members should be removed.
* Use `SRANDMEMBER` when random selection should preserve the Set.
* Use `SUNION`, `SINTER`, and `SDIFF` for relationship and membership analysis.
* Use `SSCAN` to process large Sets incrementally.
* Apply expiration to temporary membership Sets when appropriate.
* Remember that Set members are Strings and cannot directly represent nested objects.
* Avoid `SMEMBERS` on extremely large Sets when incremental processing is more appropriate.
* Consider Sorted Sets when members need ranking or score-based ordering.

# 🗁 Common Mistakes

**Expecting insertion order**

Redis Sets are unordered. Use Lists when insertion order matters.

**Expecting duplicate members**

A Set automatically ignores duplicate members. Use Lists when duplicates are required.

**Confusing SPOP and SRANDMEMBER**

`SPOP` removes selected members. `SRANDMEMBER` does not.

**Ignoring SDIFF key order**

`SDIFF A B` and `SDIFF B A` produce different results.

**Retrieving huge Sets unnecessarily**

`SMEMBERS` returns the complete Set. Use `SSCAN` for incremental processing.

**Assuming COUNT is an exact SSCAN batch size**

`COUNT` is only a hint. The number of returned elements may differ.

**Using Sets for ranked data**

Sets do not provide score-based ordering. Use Sorted Sets for leaderboards, rankings, and priority-based collections.

# 🗁 Hands-on Exercises

**Basic Set operations**

* Create a Set named `programming:languages`.
* Add JavaScript, TypeScript, Python, and PHP.
* Add JavaScript again and observe the result.
* Retrieve all members.
* Check whether TypeScript exists.
* Check whether Java exists.
* Count the members.
* Remove PHP.

**Random operations**

* Create a Set named `participants`.
* Add ten participants.
* Select one using `SRANDMEMBER`.
* Verify that the selected member remains in the Set.
* Select one using `SPOP`.
* Verify that the selected member has been removed.
* Experiment with positive and negative `SRANDMEMBER` counts.

**Set mathematics**

Create these Sets:

```redis
SADD frontend "JavaScript" "TypeScript" "HTML" "CSS"

SADD backend "JavaScript" "Node.js" "Python"

SADD devops "Docker" "Linux" "Git" "Node.js"
```

Then:

* Calculate the union of all three Sets.
* Calculate the intersection of `frontend` and `backend`.
* Calculate the difference between `frontend` and `backend`.
* Calculate the difference between `backend` and `frontend`.
* Store the union in a new Set.
* Store the intersection in a new Set.
* Count the intersection without retrieving its members.

**Application development**

Build a user-interest matching service using Node.js and Redis.

Requirements:

* Store each user's interests in a Set.
* Add and remove interests.
* Retrieve all interests.
* Find shared interests between users.
* Calculate the number of shared interests.
* Find interests unique to each user.
* Implement a simple recommendation endpoint based on shared interests.

# 🗁 Knowledge Check

* What is a Redis Set?
* Are Redis Sets ordered?
* Can Redis Sets contain duplicate members?
* What does `SADD` return?
* What is the difference between `SMEMBERS` and `SSCAN`?
* How does `SISMEMBER` work?
* What is the purpose of `SMISMEMBER`?
* What is the difference between `SPOP` and `SRANDMEMBER`?
* What happens when `SRANDMEMBER` receives a negative count?
* What does `SMOVE` do?
* What is the difference between `SUNION` and `SINTER`?
* Why does the order of keys matter in `SDIFF`?
* What is the purpose of `SINTERCARD`?
* Why might Sorted Sets be more suitable for ranking systems?

# 🗁 Key Takeaways

* Redis Sets store unordered collections of unique String members.
* `SADD` inserts members while automatically preventing duplicates.
* `SMEMBERS` retrieves all members.
* `SISMEMBER` and `SMISMEMBER` check membership.
* `SCARD` counts members.
* `SREM` removes specific members.
* `SPOP` removes random members, while `SRANDMEMBER` preserves them.
* `SMOVE` atomically moves a member between Sets.
* `SUNION`, `SINTER`, and `SDIFF` provide set mathematics.
* `SSCAN` supports incremental iteration.
* Sets are useful for unique visitors, user interests, tags, memberships, and matching systems.
* Sorted Sets should be preferred when ranking or score-based ordering is required.

# 🗁 Further Reading

* [Redis Sets](https://redis.io/docs/latest/develop/data-types/sets/)
* [Redis SADD](https://redis.io/docs/latest/commands/sadd/)
* [Redis SMEMBERS](https://redis.io/docs/latest/commands/smembers/)
* [Redis SISMEMBER](https://redis.io/docs/latest/commands/sismember/)
* [Redis SMISMEMBER](https://redis.io/docs/latest/commands/smismember/)
* [Redis SPOP](https://redis.io/docs/latest/commands/spop/)
* [Redis SRANDMEMBER](https://redis.io/docs/latest/commands/srandmember/)
* [Redis SMOVE](https://redis.io/docs/latest/commands/smove/)
* [Redis SUNION](https://redis.io/docs/latest/commands/sunion/)
* [Redis SINTER](https://redis.io/docs/latest/commands/sinter/)
* [Redis SDIFF](https://redis.io/docs/latest/commands/sdiff/)
* [Redis SINTERCARD](https://redis.io/docs/latest/commands/sintercard/)
* [Redis SSCAN](https://redis.io/docs/latest/commands/sscan/)
