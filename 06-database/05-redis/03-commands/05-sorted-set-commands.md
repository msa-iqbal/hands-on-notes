# Redis Sorted Set Commands

Redis Sorted Sets are collections of unique String members, where every member is associated with a numerical score.

Unlike ordinary Sets, Sorted Sets maintain members in score order. This makes them useful for ranking, prioritization, scheduling, and score-based queries.

Redis Sorted Sets are particularly useful for:

* Leaderboards and player rankings.
* Priority queues.
* Scheduled tasks.
* Trending content.
* Product popularity rankings.
* User activity scores.
* Time-based event ordering.

# 🗁 Understanding Sorted Sets

A Sorted Set stores unique members with associated scores.

Example:

```redis
ZADD leaderboard 1500 "player:1001"
ZADD leaderboard 1800 "player:1002"
ZADD leaderboard 1200 "player:1003"
```

Conceptually, Redis orders members by ascending score:

```text
Score       Member
-------------------------
1200        player:1003
1500        player:1001
1800        player:1002
```

Important characteristics:

* Every member is unique within its Sorted Set.
* Every member has one numerical score.
* Members are ordered by score.
* Members with equal scores are ordered lexicographically.
* Scores use double-precision floating-point representation.
* Redis does not guarantee insertion order.

# 🗁 ZADD

`ZADD` adds members to a Sorted Set or updates the scores of existing members.

Syntax:

```redis
ZADD key [NX | XX] [GT | LT] [CH] [INCR] score member [score member ...]
```

Example:

```redis
ZADD leaderboard 1500 "player:1001"
```

Add multiple members:

```redis
ZADD leaderboard 1800 "player:1002" 1200 "player:1003"
```

Retrieve the members:

```redis
ZRANGE leaderboard 0 -1 WITHSCORES
```

Result:

```text
1) "player:1003"
2) "1200"
3) "player:1001"
4) "1500"
5) "player:1002"
6) "1800"
```

By default, `ZADD` returns the number of newly added members. Updating an existing member's score does not increase this count.

### 🖆 NX

Add a member only if it does not already exist.

```redis
ZADD leaderboard NX 2000 "player:1004"
```

Existing members are not updated.

### 🖆 XX

Update a member only if it already exists.

```redis
ZADD leaderboard XX 2100 "player:1001"
```

Missing members are not added.

### 🖆 GT

Update an existing member only when the new score is greater than its current score.

```redis
ZADD leaderboard GT 2200 "player:1001"
```

### 🖆 LT

Update an existing member only when the new score is lower than its current score.

```redis
ZADD leaderboard LT 1400 "player:1001"
```

### 🖆 CH

Count all changed members, including newly added members and existing members whose scores changed.

```redis
ZADD leaderboard CH 2300 "player:1001"
```

Without `CH`, the return value counts only newly added members.

### 🖆 INCR

Increment a member's score by a specified amount.

```redis
ZADD leaderboard INCR 100 "player:1001"
```

This behaves similarly to `ZINCRBY`.

`INCR` mode accepts only one score-member pair.

Important constraints:

* `NX` and `XX` cannot be combined.
* `NX` cannot be combined with `GT` or `LT`.
* `GT` and `LT` cannot be combined.
* `INCR` cannot be used with multiple score-member pairs.

# 🗁 ZSCORE

`ZSCORE` retrieves the score associated with a member.

Syntax:

```redis
ZSCORE key member
```

Example:

```redis
ZSCORE leaderboard "player:1001"
```

Possible result:

```text
"1500"
```

If the member or key does not exist, Redis returns null.

# 🗁 ZMSCORE

`ZMSCORE` retrieves scores for multiple members in one command.

Syntax:

```redis
ZMSCORE key member [member ...]
```

Example:

```redis
ZMSCORE leaderboard "player:1001" "player:1002" "player:9999"
```

Possible result:

```text
1) "1500"
2) "1800"
3) (nil)
```

This is useful when an application needs multiple member scores without executing separate commands.

# 🗁 ZINCRBY

`ZINCRBY` increments the score of a member by a specified amount.

Syntax:

```redis
ZINCRBY key increment member
```

Example:

```redis
ZINCRBY leaderboard 100 "player:1001"
```

If the member previously had a score of `1500`, its new score becomes `1600`.

If the member does not exist, Redis creates it with the supplied increment as its initial score.

Negative increments are also supported:

```redis
ZINCRBY leaderboard -50 "player:1001"
```

This is useful for updating game scores, popularity scores, and activity rankings.

# 🗁 ZCARD

`ZCARD` returns the total number of members in a Sorted Set.

Syntax:

```redis
ZCARD key
```

Example:

```redis
ZCARD leaderboard
```

Result:

```text
3
```

If the key does not exist, Redis returns `0`.

# 🗁 ZRANGE

`ZRANGE` retrieves members within a specified range.

Syntax:

```redis
ZRANGE key start stop [REV] [BYSCORE | BYLEX] [LIMIT offset count] [WITHSCORES]
```

Example:

```redis
ZRANGE leaderboard 0 -1
```

This retrieves all members in ascending score order.

Retrieve members with their scores:

```redis
ZRANGE leaderboard 0 -1 WITHSCORES
```

Retrieve the first two members:

```redis
ZRANGE leaderboard 0 1
```

Retrieve the highest-scoring members:

```redis
ZRANGE leaderboard 0 2 REV WITHSCORES
```

`REV` reverses the ordering.

For rank-based queries:

* Indexes are zero-based.
* Negative indexes count backward from the end.
* The ending index is inclusive.

# 🗁 ZRANGE BYSCORE

`BYSCORE` retrieves members whose scores fall within a specified range.

Syntax:

```redis
ZRANGE key min max BYSCORE [REV] [LIMIT offset count] [WITHSCORES]
```

Example:

```redis
ZRANGE leaderboard 1200 1800 BYSCORE WITHSCORES
```

Retrieve members scoring at least `1500`:

```redis
ZRANGE leaderboard 1500 +inf BYSCORE WITHSCORES
```

Retrieve members scoring below `1500`:

```redis
ZRANGE leaderboard -inf (1500 BYSCORE WITHSCORES
```

Parentheses make a boundary exclusive.

For example:

```redis
ZRANGE leaderboard (1200 1800 BYSCORE
```

This excludes the score `1200` while including `1800`.

With reverse ordering, the maximum and minimum arguments are supplied in reverse order:

```redis
ZRANGE leaderboard +inf -inf BYSCORE REV WITHSCORES
```

# 🗁 ZRANGE BYLEX

`BYLEX` retrieves members using lexicographical ordering.

This is meaningful when all members have the same score.

Example:

```redis
ZADD names 0 "Alice" 0 "Bob" 0 "Charlie" 0 "David"
```

Retrieve names between `Alice` and `Charlie`:

```redis
ZRANGE names [Alice [Charlie BYLEX
```

Lexicographical boundaries:

| Prefix | Meaning |
| --- | --- |
| `-` | Negative infinity |
| `+` | Positive infinity |
| `[` | Inclusive boundary |
| `(` | Exclusive boundary |

Example:

```redis
ZRANGE names - + BYLEX
```

This retrieves all members in lexicographical order.

Do not use `BYLEX` as a general-purpose secondary sorting mechanism when members have different scores.

# 🗁 ZRANGE LIMIT

`LIMIT` restricts the number of results returned from a range query.

Syntax:

```redis
ZRANGE key min max BYSCORE LIMIT offset count
```

Example:

```redis
ZRANGE leaderboard 1000 +inf BYSCORE LIMIT 0 10
```

This retrieves up to ten members from the matching range.

Retrieve the next ten:

```redis
ZRANGE leaderboard 1000 +inf BYSCORE LIMIT 10 10
```

This is useful for score-based pagination.

# 🗁 ZREVRANGE

`ZREVRANGE` retrieves members in descending score order.

Syntax:

```redis
ZREVRANGE key start stop [WITHSCORES]
```

Example:

```redis
ZREVRANGE leaderboard 0 -1 WITHSCORES
```

This returns the highest-scoring member first.

`ZREVRANGE` is a legacy command. Modern Redis applications can use:

```redis
ZRANGE leaderboard 0 -1 REV WITHSCORES
```

# 🗁 ZRANGEBYSCORE

`ZRANGEBYSCORE` retrieves members within a score range.

Example:

```redis
ZRANGEBYSCORE leaderboard 1500 2000 WITHSCORES
```

This command is deprecated in favor of:

```redis
ZRANGE leaderboard 1500 2000 BYSCORE WITHSCORES
```

Prefer the modern `ZRANGE` syntax.

# 🗁 ZRANK

`ZRANK` returns the zero-based rank of a member in ascending score order.

Syntax:

```redis
ZRANK key member
```

Example:

```redis
ZRANK leaderboard "player:1001"
```

If the member is the second element in ascending order, Redis returns:

```text
1
```

The lowest-scoring member has rank `0`.

If the member does not exist, Redis returns null.

# 🗁 ZREVRANK

`ZREVRANK` returns the zero-based rank of a member in descending score order.

Syntax:

```redis
ZREVRANK key member
```

Example:

```redis
ZREVRANK leaderboard "player:1001"
```

The highest-scoring member has rank `0`.

This is useful for determining a player's leaderboard position.

# 🗁 ZCOUNT

`ZCOUNT` returns the number of members whose scores fall within a specified range.

Syntax:

```redis
ZCOUNT key min max
```

Example:

```redis
ZCOUNT leaderboard 1000 2000
```

Count members scoring at least `1500`:

```redis
ZCOUNT leaderboard 1500 +inf
```

Exclusive boundaries are supported:

```redis
ZCOUNT leaderboard (1000 2000
```

This counts members with scores greater than `1000` and less than or equal to `2000`.

# 🗁 ZREM

`ZREM` removes one or more members from a Sorted Set.

Syntax:

```redis
ZREM key member [member ...]
```

Example:

```redis
ZREM leaderboard "player:1001"
```

Remove multiple members:

```redis
ZREM leaderboard "player:1002" "player:1003"
```

The command returns the number of members removed.

If the last member is removed, Redis deletes the empty key.

# 🗁 ZREMRANGEBYRANK

`ZREMRANGEBYRANK` removes members within a rank range.

Syntax:

```redis
ZREMRANGEBYRANK key start stop
```

Example:

```redis
ZREMRANGEBYRANK leaderboard 0 2
```

This removes the three lowest-ranked members because ranks are ascending.

Remove all but the ten highest-scoring members:

```redis
ZREMRANGEBYRANK leaderboard 0 -11
```

This is useful for maintaining a bounded leaderboard.

# 🗁 ZREMRANGEBYSCORE

`ZREMRANGEBYSCORE` removes members whose scores fall within a range.

Syntax:

```redis
ZREMRANGEBYSCORE key min max
```

Example:

```redis
ZREMRANGEBYSCORE scheduled:tasks -inf 1000
```

This removes all members with scores less than or equal to `1000`.

The command is deprecated in favor of:

```redis
ZRANGE scheduled:tasks -inf 1000 BYSCORE
```

followed by `ZREM`, or an appropriate range-removal command supported by the Redis version in use.

The modern dedicated alternative is not a direct `ZRANGE` replacement for deletion; `ZREMRANGEBYSCORE` remains available and is commonly used for this operation.

# 🗁 ZREMRANGEBYLEX

`ZREMRANGEBYLEX` removes members within a lexicographical range.

Syntax:

```redis
ZREMRANGEBYLEX key min max
```

Example:

```redis
ZREMRANGEBYLEX names [Alice [Charlie
```

This removes members lexicographically between `Alice` and `Charlie`, including both boundaries.

As with other lexicographical Sorted Set operations, members should have equal scores for meaningful results.

# 🗁 ZPOPMIN

`ZPOPMIN` removes and returns the member or members with the lowest scores.

Syntax:

```redis
ZPOPMIN key [count]
```

Example:

```redis
ZPOPMIN priority:queue
```

Possible result:

```text
1) "task:low"
2) "10"
```

Remove the two lowest-scoring members:

```redis
ZPOPMIN priority:queue 2
```

This is useful for priority queues.

# 🗁 ZPOPMAX

`ZPOPMAX` removes and returns the member or members with the highest scores.

Syntax:

```redis
ZPOPMAX key [count]
```

Example:

```redis
ZPOPMAX leaderboard
```

This removes and returns the highest-scoring member.

Use it when the highest-priority or highest-scoring item should be consumed first.

# 🗁 BZPOPMIN

`BZPOPMIN` is the blocking version of `ZPOPMIN`.

Syntax:

```redis
BZPOPMIN key [key ...] timeout
```

Example:

```redis
BZPOPMIN priority:high priority:normal 10
```

Redis checks the supplied Sorted Sets in order and removes the lowest-scoring member from the first non-empty key.

If all supplied Sets are empty, the client waits until an element becomes available or the timeout expires.

A timeout of `0` means wait indefinitely.

# 🗁 BZPOPMAX

`BZPOPMAX` is the blocking version of `ZPOPMAX`.

Syntax:

```redis
BZPOPMAX key [key ...] timeout
```

Example:

```redis
BZPOPMAX priority:queue 10
```

It waits for an element and removes the highest-scoring member.

# 🗁 ZMPOP

`ZMPOP` removes and returns members from the first non-empty Sorted Set among several keys.

Syntax:

```redis
ZMPOP numkeys key [key ...] MIN | MAX [COUNT count]
```

Example:

```redis
ZMPOP 2 priority:high priority:normal MIN COUNT 3
```

Redis checks the supplied keys in order and removes up to three lowest-scoring members from the first non-empty Sorted Set.

This is useful for batch processing across multiple priority queues.

# 🗁 BZMPOP

`BZMPOP` is the blocking version of `ZMPOP`.

Syntax:

```redis
BZMPOP timeout numkeys key [key ...] MIN | MAX [COUNT count]
```

Example:

```redis
BZMPOP 10 2 priority:high priority:normal MIN COUNT 3
```

If every supplied Sorted Set is empty, Redis waits until an element becomes available or the timeout expires.

# 🗁 ZUNION

`ZUNION` calculates the union of multiple Sorted Sets.

Unlike ordinary Set union, Sorted Set union combines scores for members appearing in multiple input Sets.

Syntax:

```redis
ZUNION numkeys key [key ...] [WEIGHTS weight ...] [AGGREGATE SUM | MIN | MAX] [WITHSCORES]
```

Example:

```redis
ZADD scores:math 90 "user:1" 80 "user:2"

ZADD scores:science 85 "user:1" 95 "user:3"

ZUNION 2 scores:math scores:science WITHSCORES
```

By default, Redis sums the scores of matching members.

Conceptual result:

```text
user:1 → 175
user:2 → 80
user:3 → 95
```

# 🗁 ZUNIONSTORE

`ZUNIONSTORE` calculates the union and stores the result in a destination Sorted Set.

Syntax:

```redis
ZUNIONSTORE destination numkeys key [key ...] [WEIGHTS weight ...] [AGGREGATE SUM | MIN | MAX]
```

Example:

```redis
ZUNIONSTORE scores:total 2 scores:math scores:science
```

Retrieve the result:

```redis
ZRANGE scores:total 0 -1 WITHSCORES
```

Apply different weights:

```redis
ZUNIONSTORE scores:weighted 2 scores:math scores:science WEIGHTS 2 1
```

The first input score is multiplied by `2`, while the second is multiplied by `1`.

# 🗁 ZINTER

`ZINTER` calculates the intersection of multiple Sorted Sets.

Only members present in every input Sorted Set are included.

Syntax:

```redis
ZINTER numkeys key [key ...] [WEIGHTS weight ...] [AGGREGATE SUM | MIN | MAX] [WITHSCORES]
```

Example:

```redis
ZADD scores:math 90 "user:1" 80 "user:2"

ZADD scores:science 85 "user:1" 95 "user:3"

ZINTER 2 scores:math scores:science WITHSCORES
```

Result:

```text
user:1 → 175
```

Only `user:1` exists in both Sorted Sets.

# 🗁 ZINTERSTORE

`ZINTERSTORE` calculates the intersection and stores the result.

Syntax:

```redis
ZINTERSTORE destination numkeys key [key ...] [WEIGHTS weight ...] [AGGREGATE SUM | MIN | MAX]
```

Example:

```redis
ZINTERSTORE scores:shared 2 scores:math scores:science
```

Retrieve the result:

```redis
ZRANGE scores:shared 0 -1 WITHSCORES
```

The destination key is overwritten.

# 🗁 ZDIFF

`ZDIFF` calculates the difference between multiple Sorted Sets.

Only members present in the first Sorted Set and absent from every subsequent Sorted Set are included.

Syntax:

```redis
ZDIFF numkeys key [key ...] [WITHSCORES]
```

Example:

```redis
ZDIFF 2 scores:math scores:science WITHSCORES
```

This returns members found in `scores:math` but not in `scores:science`.

# 🗁 ZDIFFSTORE

`ZDIFFSTORE` calculates the difference and stores the result in a destination Sorted Set.

Syntax:

```redis
ZDIFFSTORE destination numkeys key [key ...]
```

Example:

```redis
ZDIFFSTORE scores:math:only 2 scores:math scores:science
```

The destination key is overwritten with the resulting members and scores.

# 🗁 ZINTERCARD

`ZINTERCARD` returns the number of members in the intersection of multiple Sorted Sets.

Syntax:

```redis
ZINTERCARD numkeys key [key ...] [LIMIT limit]
```

Example:

```redis
ZINTERCARD 2 scores:math scores:science
```

This returns the number of members present in both Sorted Sets without returning the members themselves.

A positive `LIMIT` allows Redis to stop once that many matching members have been found.

A limit of `0` means no limit.

# 🗁 Sorted Set Command Summary

| Command | Purpose |
| --- | --- |
| `ZADD` | Add members or update scores |
| `ZSCORE` | Retrieve one member's score |
| `ZMSCORE` | Retrieve multiple member scores |
| `ZINCRBY` | Increment a member's score |
| `ZCARD` | Count members |
| `ZRANGE` | Retrieve members by rank, score, or lexicographical range |
| `ZREVRANGE` | Retrieve members in reverse rank order |
| `ZRANGEBYSCORE` | Legacy score-range retrieval |
| `ZRANK` | Retrieve ascending rank |
| `ZREVRANK` | Retrieve descending rank |
| `ZCOUNT` | Count members in a score range |
| `ZREM` | Remove members |
| `ZREMRANGEBYRANK` | Remove members by rank |
| `ZREMRANGEBYSCORE` | Remove members by score |
| `ZREMRANGEBYLEX` | Remove members by lexicographical range |
| `ZPOPMIN` | Remove lowest-scoring members |
| `ZPOPMAX` | Remove highest-scoring members |
| `BZPOPMIN` | Blocking lowest-score removal |
| `BZPOPMAX` | Blocking highest-score removal |
| `ZMPOP` | Remove members from the first non-empty Sorted Set |
| `BZMPOP` | Blocking multi-key removal |
| `ZUNION` | Calculate union |
| `ZUNIONSTORE` | Store union |
| `ZINTER` | Calculate intersection |
| `ZINTERSTORE` | Store intersection |
| `ZDIFF` | Calculate difference |
| `ZDIFFSTORE` | Store difference |
| `ZINTERCARD` | Count intersection members |

# 🗁 Practical Example: Leaderboard

Create a leaderboard:

```redis
ZADD leaderboard 1500 "player:1001"
ZADD leaderboard 1800 "player:1002"
ZADD leaderboard 1200 "player:1003"
ZADD leaderboard 2100 "player:1004"
```

Retrieve the top three players:

```redis
ZRANGE leaderboard 0 2 REV WITHSCORES
```

Retrieve the player's score:

```redis
ZSCORE leaderboard "player:1001"
```

Increment a player's score:

```redis
ZINCRBY leaderboard 100 "player:1001"
```

Retrieve the player's rank:

```redis
ZREVRANK leaderboard "player:1001"
```

Count players:

```redis
ZCARD leaderboard
```

Remove a player:

```redis
ZREM leaderboard "player:1003"
```

# 🗁 Practical Example: Scheduled Tasks

Sorted Sets can represent scheduled tasks by storing execution timestamps as scores.

Add tasks:

```redis
ZADD scheduled:tasks 1795555200 "task:1001"

ZADD scheduled:tasks 1795555300 "task:1002"

ZADD scheduled:tasks 1795555400 "task:1003"
```

Retrieve tasks ordered by execution time:

```redis
ZRANGE scheduled:tasks 0 -1 WITHSCORES
```

Retrieve tasks due before a given Unix timestamp:

```redis
ZRANGE scheduled:tasks -inf 1795555250 BYSCORE
```

A worker can retrieve due tasks and remove them using an atomic operation or a Lua script.

For example, a script can retrieve due members and remove them in one atomic execution:

```lua
local tasks = redis.call(
    "ZRANGE",
    KEYS[1],
    "-inf",
    ARGV[1],
    "BYSCORE",
    "LIMIT",
    0,
    ARGV[2]
)

if #tasks > 0 then
    redis.call("ZREM", KEYS[1], unpack(tasks))
end

return tasks
```

Execute:

```redis
EVAL "<script>" 1 scheduled:tasks 1795555250 10
```

Here, `<script>` represents the Lua script above.

This provides atomic claiming within Redis, but a production scheduler still needs recovery and retry policies for workers that fail after claiming tasks.

# 🗁 Practical Example: Trending Content

Store content popularity as scores.

```redis
ZADD trending:posts 100 "post:1001"

ZADD trending:posts 250 "post:1002"

ZADD trending:posts 180 "post:1003"
```

Increase popularity:

```redis
ZINCRBY trending:posts 1 "post:1001"
```

Retrieve the most popular posts:

```redis
ZRANGE trending:posts 0 9 REV WITHSCORES
```

Remove content below a popularity threshold:

```redis
ZREMRANGEBYSCORE trending:posts -inf 10
```

This can support simple trending lists and popularity-based discovery.

# 🗁 Practical Example: Node.js Integration

Install the Redis client:

```bash
npm install redis
```

Connect:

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
await redis.zAdd("leaderboard", [
  { score: 1500, value: "player:1001" },
  { score: 1800, value: "player:1002" },
  { score: 1200, value: "player:1003" },
]);
```

Retrieve the leaderboard:

```javascript
const leaderboard = await redis.zRangeWithScores(
  "leaderboard",
  0,
  -1,
  { REV: true }
);

console.log(leaderboard);
```

Retrieve a player's score:

```javascript
const score = await redis.zScore(
  "leaderboard",
  "player:1001"
);

console.log(score);
```

Increment a score:

```javascript
const newScore = await redis.zIncrBy(
  "leaderboard",
  100,
  "player:1001"
);

console.log(newScore);
```

Retrieve a player's rank:

```javascript
const rank = await redis.zRevRank(
  "leaderboard",
  "player:1001"
);

console.log(rank);
```

Retrieve the top five players:

```javascript
const topPlayers = await redis.zRangeWithScores(
  "leaderboard",
  0,
  4,
  { REV: true }
);

console.log(topPlayers);
```

Remove a player:

```javascript
await redis.zRem("leaderboard", "player:1003");
```

Close the connection:

```javascript
await redis.close();
```

# 🗁 Performance and Best Practices

* Use Sorted Sets when unique members need score-based ordering.
* Use `ZADD` to create or update member scores.
* Use `ZINCRBY` for atomic score increments.
* Use `ZREVRANK` for descending leaderboard positions.
* Use `ZRANGE` with `REV` for highest-score-first retrieval.
* Use `BYSCORE` for score-based filtering.
* Use `ZCOUNT` when only the number of matching members is required.
* Use `ZPOPMIN` and `ZPOPMAX` for priority-based consumption.
* Use blocking pop commands when consumers should wait for work.
* Use `LIMIT` for bounded score-range retrieval.
* Use `ZUNIONSTORE` and `ZINTERSTORE` when calculated results need to be stored.
* Avoid floating-point scores for calculations requiring exact monetary precision.
* Keep score values within the exact integer range when integer precision matters. IEEE-754 double precision represents integers exactly only up to \(2^{53}\).
* Use a unique secondary ordering strategy when application-level tie-breaking must differ from Redis's lexicographical member ordering.
* Remember that expiration applies to the entire Sorted Set key, not individual members.

# 🗁 Common Mistakes

**Assuming Sorted Sets preserve insertion order**

Members are ordered by score, not by insertion time.

**Expecting duplicate members**

A member can appear only once in a Sorted Set. Adding it again updates its score unless conditional options prevent that update.

**Confusing rank and score**

`ZRANK` returns a member's position, while `ZSCORE` returns its numerical score.

**Using ascending order for a leaderboard**

Use `REV` with `ZRANGE` when highest-scoring members should appear first.

**Ignoring score ties**

Members with equal scores are ordered lexicographically. This may not match the application's desired ranking rules.

**Using floating-point values for exact financial calculations**

Prefer integer minor units when exact arithmetic is required.

**Assuming a Sorted Set key has per-member expiration**

Redis key expiration affects the entire Sorted Set. Individual members need to be removed separately.

**Treating a pop operation as a complete job-processing system**

Removing a task does not provide acknowledgment tracking or automatic recovery. Design those behaviors separately or use Redis Streams.

# 🗁 Hands-on Exercises

**Basic Sorted Set operations**

* Create a Sorted Set named `leaderboard`.
* Add five players with different scores.
* Retrieve all members with their scores.
* Retrieve the highest-scoring player.
* Update a player's score.
* Increment a player's score.
* Retrieve a player's ascending and descending ranks.
* Remove one player.

**Score-based queries**

* Retrieve members scoring between 1000 and 2000.
* Retrieve members scoring above 1500.
* Count members above a threshold.
* Retrieve the top five members.
* Retrieve the bottom five members.
* Remove members below a minimum score.

**Set operations**

Create these Sorted Sets:

```redis
ZADD scores:math 90 "user:1" 80 "user:2"

ZADD scores:science 85 "user:1" 95 "user:3"
```

Then:

* Calculate the union.
* Calculate the intersection.
* Calculate the difference.
* Store the union in a new Sorted Set.
* Apply weights to the union.
* Count the intersection without retrieving its members.

**Application development**

Build a leaderboard service using Node.js and Redis.

Requirements:

* Add players and initial scores.
* Increment scores.
* Retrieve the top ten players.
* Retrieve an individual player's score and rank.
* Support score-based filtering.
* Remove inactive players.
* Add pagination.
* Handle members with equal scores.

# 🗁 Knowledge Check

* What is a Redis Sorted Set?
* How does a Sorted Set differ from an ordinary Set?
* Can two members have the same score?
* Can two members have the same name within one Sorted Set?
* How are members with equal scores ordered?
* What does `ZADD` return?
* What is the difference between `NX` and `XX`?
* What is the difference between `GT` and `LT`?
* What is the purpose of `CH`?
* What is the difference between `ZSCORE` and `ZRANK`?
* How does `ZRANGE` use `REV`?
* What is the difference between `BYSCORE` and `BYLEX`?
* What is the difference between `ZPOPMIN` and `ZPOPMAX`?
* How do `ZUNION` and `ZINTER` differ?
* Why might a Sorted Set be useful for scheduled tasks?
* Why does Redis use double-precision scores?
* What is the difference between `ZMPOP` and `BZMPOP`?

# 🗁 Key Takeaways

* Redis Sorted Sets store unique String members with numerical scores.
* Members are ordered by score, with lexicographical ordering for equal scores.
* `ZADD` creates members and updates their scores.
* `ZSCORE` and `ZMSCORE` retrieve scores.
* `ZINCRBY` increments scores atomically.
* `ZRANGE` supports rank-based, score-based, and lexicographical queries.
* `ZRANK` and `ZREVRANK` retrieve member positions.
* `ZCOUNT` counts members in a score range.
* `ZPOPMIN` and `ZPOPMAX` support priority-based consumption.
* `ZUNION`, `ZINTER`, and `ZDIFF` perform Sorted Set operations.
* Sorted Sets are useful for leaderboards, scheduled tasks, popularity rankings, and priority queues.
* Use Redis Streams when task processing requires richer delivery and acknowledgment mechanisms.

# 🗁 Further Reading

* [Redis Sorted Sets](https://redis.io/docs/latest/develop/data-types/sorted-sets/)
* [Redis ZADD](https://redis.io/docs/latest/commands/zadd/)
* [Redis ZRANGE](https://redis.io/docs/latest/commands/zrange/)
* [Redis ZSCORE](https://redis.io/docs/latest/commands/zscore/)
* [Redis ZINCRBY](https://redis.io/docs/latest/commands/zincrby/)
* [Redis ZRANK](https://redis.io/docs/latest/commands/zrank/)
* [Redis ZCOUNT](https://redis.io/docs/latest/commands/zcount/)
* [Redis ZPOPMIN](https://redis.io/docs/latest/commands/zpopmin/)
* [Redis ZUNION](https://redis.io/docs/latest/commands/zunion/)
* [Redis ZINTER](https://redis.io/docs/latest/commands/zinter/)
* [Redis ZDIFF](https://redis.io/docs/latest/commands/zdiff/)
