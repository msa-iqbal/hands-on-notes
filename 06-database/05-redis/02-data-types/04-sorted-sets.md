# Redis Sorted Sets

Redis Sorted Sets are collections of unique string members, where every member is associated with a numerical score.

Unlike ordinary Redis Sets, which are unordered, Sorted Sets maintain members according to their scores.

Members with lower scores appear before members with higher scores when retrieved in ascending order. Members with equal scores are ordered lexicographically by their member values.

Sorted Sets are particularly useful for:

* Leaderboards and ranking systems.
* Gaming scores.
* Priority queues.
* Ranking products and recommendations.
* Time-based event ordering.
* Trending content.
* Scheduled tasks.
* Rate-limiting systems.
* Real-time analytics.

This document covers Sorted Set fundamentals, insertion and removal commands, score-based retrieval, ranking, range queries, score updates, set operations, and practical application patterns.

# 🗁 What Are Redis Sorted Sets?

A Redis Sorted Set is a collection of unique members, each associated with a floating-point score.

Example:

```redis
ZADD leaderboard 1500 "Alice"
ZADD leaderboard 1200 "Bob"
ZADD leaderboard 1800 "Charlie"
```

Retrieve all members in ascending score order:

```redis
ZRANGE leaderboard 0 -1
```

Output:

```text
1) "Bob"
2) "Alice"
3) "Charlie"
```

Retrieve members with their scores:

```redis
ZRANGE leaderboard 0 -1 WITHSCORES
```

Output:

```text
1) "Bob"
2) "1200"
3) "Alice"
4) "1500"
5) "Charlie"
6) "1800"
```

The members are ordered by their scores.

The member values must be unique within a Sorted Set, but different members can have the same score.

# 🗁 Sorted Set Characteristics

| Characteristic | Description |
| --- | --- |
| Data structure | Ordered collection of unique members |
| Member type | String |
| Score type | Double-precision floating-point number |
| Duplicates | Members cannot be duplicated |
| Ordering | Primarily by score, then lexicographically by member |
| Ranking | Supported |
| Range queries | Supported by rank, score, and lexicographical order |
| Maximum members | Up to \(2^{32}-1\) members per Sorted Set |
| Expiration | Supported at the key level |
| Atomicity | Individual commands execute atomically |

Redis uses an internal combination of a hash table and a skip list for the standard Sorted Set representation.

The hash table supports efficient member lookup, while the skip list maintains score ordering and supports efficient ranking and range operations.

For sufficiently small Sorted Sets, Redis can use a more compact representation.

# 🗁 ZADD Command

`ZADD` adds members with their associated scores to a Sorted Set.

Syntax:

```redis
ZADD key [options] score member [score member ...]
```

Example:

```redis
ZADD leaderboard 1500 "Alice"
```

Add multiple members:

```redis
ZADD leaderboard \
  1500 "Alice" \
  1200 "Bob" \
  1800 "Charlie"
```

Retrieve the members:

```redis
ZRANGE leaderboard 0 -1 WITHSCORES
```

**Important behavior**

* If the member does not exist, Redis inserts it.
* If the member already exists, Redis updates its score.
* A member appears only once in a Sorted Set.
* The returned integer normally indicates how many new members were added, not how many existing members had their scores updated.

Example:

```redis
ZADD leaderboard 2000 "Alice"
```

Alice's score changes from `1500` to `2000`.

The member is not duplicated.

**NX option**

`NX` adds only members that do not already exist.

```redis
ZADD leaderboard NX 1600 "David"
```

If David already exists, his score remains unchanged.

**XX option**

`XX` updates only members that already exist.

```redis
ZADD leaderboard XX 2100 "Alice"
```

If Alice does not exist, Redis does not insert her.

**GT option**

`GT` updates an existing member only when the new score is greater than its current score.

```redis
ZADD leaderboard GT 2200 "Alice"
```

**LT option**

`LT` updates an existing member only when the new score is lower than its current score.

```redis
ZADD leaderboard LT 1400 "Alice"
```

**CH option**

`CH` changes the returned count to include both newly added members and existing members whose scores changed.

```redis
ZADD leaderboard CH 2300 "Alice"
```

**INCR option**

`INCR` increments a member's score instead of assigning an absolute score.

```redis
ZADD leaderboard INCR 100 "Alice"
```

This increases Alice's score by 100.

The `INCR` option supports one score-member pair per command.

# 🗁 ZSCORE Command

`ZSCORE` returns the score associated with a member.

Syntax:

```redis
ZSCORE key member
```

Example:

```redis
ZSCORE leaderboard "Alice"
```

Output:

```text
"1500"
```

If the member does not exist, Redis returns a null result.

This is useful when an application needs to retrieve an individual member's current score.

# 🗁 ZMSCORE Command

`ZMSCORE` retrieves the scores of multiple members in one command.

Syntax:

```redis
ZMSCORE key member [member ...]
```

Example:

```redis
ZMSCORE leaderboard "Alice" "Bob" "David"
```

Possible output:

```text
1) "1500"
2) "1200"
3) (nil)
```

Each result corresponds to the member at the same position in the request.

This is useful when an application needs several scores without sending separate commands.

# 🗁 ZINCRBY Command

`ZINCRBY` increments a member's score by a specified amount.

Syntax:

```redis
ZINCRBY key increment member
```

Example:

```redis
ZADD leaderboard 1000 "Alice"

ZINCRBY leaderboard 100 "Alice"
```

Output:

```text
"1100"
```

Alice's score increases from 1000 to 1100.

Negative increments are also supported.

```redis
ZINCRBY leaderboard -50 "Alice"
```

The new score becomes 1050.

If the member does not exist, Redis creates it with the increment as its initial score.

This command is especially useful for leaderboards and point-based systems.

# 🗁 ZRANGE Command

`ZRANGE` retrieves members from a Sorted Set.

Syntax:

```redis
ZRANGE key start stop [options]
```

By default, members are returned in ascending score order.

Example:

```redis
ZADD leaderboard \
  1500 "Alice" \
  1200 "Bob" \
  1800 "Charlie" \
  1400 "David"
```

Retrieve every member:

```redis
ZRANGE leaderboard 0 -1
```

Output:

```text
1) "Bob"
2) "David"
3) "Alice"
4) "Charlie"
```

Retrieve the first two members:

```redis
ZRANGE leaderboard 0 1
```

Retrieve the last two members:

```redis
ZRANGE leaderboard -2 -1
```

**WITHSCORES**

Return members together with their scores.

```redis
ZRANGE leaderboard 0 -1 WITHSCORES
```

**REV**

Retrieve members in descending score order.

```redis
ZRANGE leaderboard 0 -1 REV WITHSCORES
```

**BYSCORE**

Retrieve members within a score range.

```redis
ZRANGE leaderboard 1200 1500 BYSCORE
```

**BYLEX**

Retrieve members within a lexicographical range.

```redis
ZRANGE leaderboard - + BYLEX
```

`BYLEX` is meaningful when the members have the same score. Redis documentation recommends assigning every member the same score when using lexicographical ranges.

**LIMIT**

Limit the number of returned members.

```redis
ZRANGE leaderboard 0 -1 BYSCORE LIMIT 0 2
```

This returns at most two members from the selected score range.

# 🗁 ZREVRANGE Command

`ZREVRANGE` retrieves members in descending score order using rank indexes.

Syntax:

```redis
ZREVRANGE key start stop [WITHSCORES]
```

Example:

```redis
ZREVRANGE leaderboard 0 -1 WITHSCORES
```

This returns the highest-scoring members first.

For modern Redis applications, `ZRANGE` with the `REV` option provides the equivalent reverse-order functionality.

# 🗁 ZRANK Command

`ZRANK` returns the zero-based ascending rank of a member.

Syntax:

```redis
ZRANK key member
```

Example:

```redis
ZRANK leaderboard "Alice"
```

If the Sorted Set contains:

```text
Bob       1200
David     1400
Alice     1500
Charlie   1800
```

Alice's rank is:

```text
(integer) 2
```

The lowest-scoring member has rank `0`.

If the member does not exist, Redis returns a null result.

# 🗁 ZREVRANK Command

`ZREVRANK` returns the zero-based rank in descending score order.

Syntax:

```redis
ZREVRANK key member
```

Example:

```redis
ZREVRANK leaderboard "Charlie"
```

Output:

```text
(integer) 0
```

Charlie has the highest score, so his descending rank is zero.

**Important distinction**

| Command | Rank direction | Rank 0 |
| --- | --- | --- |
| `ZRANK` | Ascending | Lowest score |
| `ZREVRANK` | Descending | Highest score |

Redis uses zero-based ranks. An application displaying human-friendly positions usually adds one to the returned rank.

# 🗁 ZCOUNT Command

`ZCOUNT` returns the number of members whose scores fall within a specified range.

Syntax:

```redis
ZCOUNT key min max
```

Example:

```redis
ZCOUNT leaderboard 1200 1500
```

This counts members with scores between 1200 and 1500, inclusive.

Redis supports exclusive score boundaries using `(`.

Example:

```redis
ZCOUNT leaderboard (1200 1500
```

This excludes members with a score of exactly 1200.

Use `-inf` and `+inf` for unbounded ranges.

```redis
ZCOUNT leaderboard -inf +inf
```

This returns the total number of members.

# 🗁 ZRANGEBYSCORE Command

`ZRANGEBYSCORE` retrieves members within a score range.

This command is deprecated in modern Redis documentation in favor of `ZRANGE` with the `BYSCORE` option.

Example:

```redis
ZRANGEBYSCORE leaderboard 1200 1500
```

Equivalent modern command:

```redis
ZRANGE leaderboard 1200 1500 BYSCORE
```

Retrieve members with scores in descending order:

```redis
ZRANGE leaderboard 1500 1200 BYSCORE REV
```

Retrieve scores as well:

```redis
ZRANGE leaderboard 1500 1200 BYSCORE REV WITHSCORES
```

Use `LIMIT` to retrieve a subset:

```redis
ZRANGE leaderboard 1200 1800 BYSCORE LIMIT 0 10
```

This retrieves at most ten members from the selected score range.

# 🗁 ZREM Command

`ZREM` removes one or more members from a Sorted Set.

Syntax:

```redis
ZREM key member [member ...]
```

Example:

```redis
ZREM leaderboard "Bob"
```

Remove multiple members:

```redis
ZREM leaderboard "Alice" "David"
```

The command returns the number of members removed.

Removing a nonexistent member does not produce an error.

If the last member is removed, Redis deletes the Sorted Set key.

# 🗁 ZREMRANGEBYRANK Command

`ZREMRANGEBYRANK` removes members within a specified rank range.

Syntax:

```redis
ZREMRANGEBYRANK key start stop
```

Example:

```redis
ZREMRANGEBYRANK leaderboard 0 1
```

This removes the two lowest-ranked members because rank indexes are ascending by default.

Negative indexes are supported.

Example:

```redis
ZREMRANGEBYRANK leaderboard -2 -1
```

This removes the two highest-ranked members.

The command returns the number of removed members.

# 🗁 ZREMRANGEBYSCORE Command

`ZREMRANGEBYSCORE` removes members whose scores fall within a specified range.

Syntax:

```redis
ZREMRANGEBYSCORE key min max
```

Example:

```redis
ZREMRANGEBYSCORE leaderboard 0 1000
```

This removes members with scores between 0 and 1000, inclusive.

Use an exclusive boundary:

```redis
ZREMRANGEBYSCORE leaderboard (1000 +inf
```

This removes members with scores greater than 1000.

For modern range-removal workflows, `ZREMRANGEBYSCORE` remains the dedicated command.

# 🗁 ZREMRANGEBYLEX Command

`ZREMRANGEBYLEX` removes members within a lexicographical range.

Syntax:

```redis
ZREMRANGEBYLEX key min max
```

Example:

```redis
ZADD names 0 "Alice" 0 "Bob" 0 "Charlie" 0 "David"

ZREMRANGEBYLEX names "[Alice" "[Charlie"
```

This removes members from Alice through Charlie in lexicographical order, including both boundaries.

Lexicographical range operations should be used with equal scores across the members.

# 🗁 ZCARD Command

`ZCARD` returns the number of members in a Sorted Set.

Syntax:

```redis
ZCARD key
```

Example:

```redis
ZCARD leaderboard
```

Output:

```text
(integer) 4
```

This command has O(1) complexity.

It is useful for counting leaderboard participants and monitoring ranking collections.

# 🗁 ZPOPMIN Command

`ZPOPMIN` removes and returns the member or members with the lowest scores.

Syntax:

```redis
ZPOPMIN key [count]
```

Example:

```redis
ZADD priorities \
  10 "low" \
  20 "medium" \
  30 "high"
```

Remove the lowest-scoring member:

```redis
ZPOPMIN priorities
```

Output:

```text
1) "low"
2) "10"
```

Remove multiple members:

```redis
ZPOPMIN priorities 2
```

This is useful for processing the lowest-priority or earliest-ranked entries.

# 🗁 ZPOPMAX Command

`ZPOPMAX` removes and returns the member or members with the highest scores.

Syntax:

```redis
ZPOPMAX key [count]
```

Example:

```redis
ZPOPMAX leaderboard
```

This removes the highest-scoring member.

It is useful for workflows that need to consume the highest-ranked entries.

# 🗁 BZPOPMIN and BZPOPMAX Commands

These commands provide blocking versions of the minimum and maximum pop operations.

**BZPOPMIN**

Waits until one of the supplied Sorted Sets contains a member, then removes and returns its lowest-scoring member.

Syntax:

```redis
BZPOPMIN key [key ...] timeout
```

Example:

```redis
BZPOPMIN priorities 30
```

**BZPOPMAX**

Waits until one of the supplied Sorted Sets contains a member, then removes and returns its highest-scoring member.

Syntax:

```redis
BZPOPMAX key [key ...] timeout
```

Example:

```redis
BZPOPMAX leaderboard 30
```

A timeout of `0` means wait indefinitely.

When multiple keys are supplied, Redis checks them in the specified order when selecting a non-empty Sorted Set.

These commands are useful for blocking priority-queue consumers.

# 🗁 ZMPOP and BZMPOP Commands

Redis provides multi-key Sorted Set pop operations.

**ZMPOP**

Removes and returns members from the first non-empty Sorted Set among the specified keys.

Syntax:

```redis
ZMPOP numkeys key [key ...] MIN|MAX [COUNT count]
```

Example:

```redis
ZMPOP 2 queue:1 queue:2 MIN COUNT 3
```

This checks the supplied keys in order and removes up to three lowest-scoring members from the first non-empty Sorted Set.

**BZMPOP**

Provides the blocking equivalent.

Syntax:

```redis
BZMPOP timeout numkeys key [key ...] MIN|MAX [COUNT count]
```

Example:

```redis
BZMPOP 30 2 queue:1 queue:2 MIN COUNT 3
```

This waits for members to become available.

# 🗁 ZUNION Command

`ZUNION` calculates the union of multiple Sorted Sets.

Syntax:

```redis
ZUNION numkeys key [key ...] [WEIGHTS weight ...] [AGGREGATE SUM|MIN|MAX] [WITHSCORES]
```

Example:

```redis
ZADD programming 10 "JavaScript" 20 "Python"

ZADD databases 30 "Redis" 40 "PostgreSQL"

ZUNION 2 programming databases WITHSCORES
```

The resulting Sorted Set contains members from both input Sets.

For members appearing in multiple inputs, Redis combines their scores using the default `SUM` aggregation.

**WEIGHTS**

Adjust the contribution of each input Set.

```redis
ZUNION 2 programming databases WEIGHTS 2 3 WITHSCORES
```

The first input's scores are multiplied by 2 and the second input's scores by 3 before aggregation.

**AGGREGATE**

Choose how duplicate members' weighted scores are combined.

```redis
ZUNION 2 programming databases AGGREGATE MAX WITHSCORES
```

Available aggregation modes:

* `SUM`: Add scores.
* `MIN`: Use the lowest score.
* `MAX`: Use the highest score.

# 🗁 ZUNIONSTORE Command

`ZUNIONSTORE` calculates the union and stores the result in a destination Sorted Set.

Syntax:

```redis
ZUNIONSTORE destination numkeys key [key ...] [WEIGHTS weight ...] [AGGREGATE SUM|MIN|MAX]
```

Example:

```redis
ZUNIONSTORE combined:ranking 2 leaderboard:week1 leaderboard:week2
```

The destination contains the combined members and calculated scores.

The destination key is overwritten.

If the resulting union is empty, Redis removes the destination key.

# 🗁 ZINTER Command

`ZINTER` calculates the intersection of multiple Sorted Sets.

Only members present in every input Sorted Set are included.

Syntax:

```redis
ZINTER numkeys key [key ...] [WEIGHTS weight ...] [AGGREGATE SUM|MIN|MAX] [WITHSCORES]
```

Example:

```redis
ZADD users:week1 100 "Alice" 200 "Bob"

ZADD users:week2 150 "Alice" 250 "Charlie"

ZINTER 2 users:week1 users:week2 WITHSCORES
```

Only Alice appears in both Sorted Sets.

Her resulting score is calculated using the default `SUM` aggregation.

# 🗁 ZINTERSTORE Command

`ZINTERSTORE` calculates the intersection and stores the result in a destination Sorted Set.

Syntax:

```redis
ZINTERSTORE destination numkeys key [key ...] [WEIGHTS weight ...] [AGGREGATE SUM|MIN|MAX]
```

Example:

```redis
ZINTERSTORE common:users 2 users:week1 users:week2
```

The resulting Sorted Set contains only common members.

The destination is overwritten with the calculated result.

# 🗁 ZDIFF Command

`ZDIFF` returns members present in the first Sorted Set but absent from all subsequent Sorted Sets.

Syntax:

```redis
ZDIFF numkeys key [key ...] [WITHSCORES]
```

Example:

```redis
ZADD registered 10 "Alice" 20 "Bob" 30 "Charlie"

ZADD active 15 "Alice" 25 "Charlie"

ZDIFF 2 registered active WITHSCORES
```

Result:

```text
1) "Bob"
2) "20"
```

Only Bob exists in the first Sorted Set and not in the second.

# 🗁 ZDIFFSTORE Command

`ZDIFFSTORE` calculates a difference and stores the result.

Syntax:

```redis
ZDIFFSTORE destination numkeys key [key ...]
```

Example:

```redis
ZDIFFSTORE inactive:users 2 registered active
```

This creates a Sorted Set containing members that exist in `registered` but not in `active`, preserving their scores from the first input.

# 🗁 ZINTERCARD Command

`ZINTERCARD` returns the number of members in the intersection of multiple Sorted Sets without returning the actual members.

Syntax:

```redis
ZINTERCARD numkeys key [key ...] [LIMIT limit]
```

Example:

```redis
ZINTERCARD 2 users:week1 users:week2
```

Output:

```text
(integer) 1
```

This is useful when only the number of shared members matters.

# 🗁 Redis Sorted Set Leaderboards

Leaderboards are one of the most common applications of Redis Sorted Sets.

Each player is represented by a unique member, and their score determines their position.

**Create a leaderboard**

```redis
ZADD leaderboard \
  1500 "Alice" \
  1200 "Bob" \
  1800 "Charlie" \
  1600 "David"
```

**Display the leaderboard**

```redis
ZRANGE leaderboard 0 -1 REV WITHSCORES
```

**Get the highest-scoring player**

```redis
ZREVRANGE leaderboard 0 0 WITHSCORES
```

**Get a player's rank**

```redis
ZREVRANK leaderboard "Alice"
```

**Get a player's score**

```redis
ZSCORE leaderboard "Alice"
```

**Increase a player's score**

```redis
ZINCRBY leaderboard 100 "Alice"
```

**Display the top three players**

```redis
ZRANGE leaderboard 0 2 REV WITHSCORES
```

**Count all players**

```redis
ZCARD leaderboard
```

Redis maintains the ranking automatically whenever scores change.

When multiple members have identical scores, Redis orders them lexicographically by member value.

Therefore, a leaderboard's tie-breaking behavior should be considered when designing application ranking rules.

# 🗁 Redis Sorted Sets as Priority Queues

A priority queue processes items according to their priority instead of their insertion order.

A Sorted Set can represent priorities using scores.

Example:

```redis
ZADD tasks:priority \
  1 "critical-task" \
  5 "normal-task" \
  10 "low-priority-task"
```

Retrieve the highest-priority task when lower scores represent higher priority:

```redis
ZPOPMIN tasks:priority
```

For blocking consumption:

```redis
BZPOPMIN tasks:priority 0
```

This waits until an item is available.

The score determines priority, while the member identifies the task.

# 🗁 Redis Sorted Sets for Scheduled Tasks

Sorted Sets can represent scheduled tasks using Unix timestamps as scores.

The score indicates when a task should become eligible for execution.

Example:

```redis
ZADD scheduled:tasks \
  1795500000 "send-email" \
  1795503600 "generate-report"
```

Retrieve tasks whose scheduled time has arrived:

```redis
ZRANGE scheduled:tasks -inf 1795500000 BYSCORE
```

A worker can inspect due tasks and process them.

For safe task claiming, use an atomic operation or Lua script to retrieve and remove due tasks rather than separately reading and removing them. Otherwise, concurrent workers can process the same task.

A simple single-worker example:

```redis
ZRANGE scheduled:tasks -inf 1795500000 BYSCORE
```

After processing:

```redis
ZREM scheduled:tasks "send-email"
```

In production, consider failure recovery, retries, duplicate execution, and task acknowledgment.

# 🗁 Redis Sorted Sets for Trending Content

Sorted Sets can rank content by popularity.

Example:

```redis
ZADD trending:posts \
  100 "post:1001" \
  250 "post:1002" \
  180 "post:1003"
```

Increase a post's popularity:

```redis
ZINCRBY trending:posts 1 "post:1001"
```

Retrieve the most popular posts:

```redis
ZRANGE trending:posts 0 9 REV WITHSCORES
```

Remove outdated content:

```redis
ZREM trending:posts "post:1003"
```

This approach is useful for trending feeds and popularity rankings.

# 🗁 Redis Sorted Set Expiration

Sorted Sets support expiration at the key level.

Example:

```redis
ZADD temporary:leaderboard 100 "Alice"

EXPIRE temporary:leaderboard 3600
```

The entire Sorted Set expires after one hour.

Inspect the remaining lifetime:

```redis
TTL temporary:leaderboard
```

Expiration applies to the entire key, not to individual members.

If individual members need time-based expiration, an application can store timestamps as scores and periodically remove expired members using score-range removal commands.

Example:

```redis
ZREMRANGEBYSCORE events -inf 1795500000
```

This removes all members with scores at or below the specified timestamp.

# 🗁 Redis Sorted Set Performance Considerations

Sorted Sets are designed for efficient score ordering, ranking, and range queries.

Typical time complexities:

| Command | Time Complexity |
| --- | --- |
| `ZADD` | O(log N) per member |
| `ZREM` | O(M log N), where M is the number of members removed |
| `ZSCORE` | O(1) |
| `ZMSCORE` | O(M), where M is the number of requested members |
| `ZINCRBY` | O(log N) |
| `ZRANGE` | O(log N + M), where M is the number of returned members |
| `ZRANK` | O(log N) |
| `ZREVRANK` | O(log N) |
| `ZCOUNT` | O(log N) |
| `ZCARD` | O(1) |
| `ZPOPMIN` | O(log N × M), where M is the number of popped members |
| `ZPOPMAX` | O(log N × M), where M is the number of popped members |
| `ZUNION` | Depends on the input cardinalities and number of inputs |
| `ZINTER` | Depends on the input cardinalities and number of inputs |
| `ZDIFF` | Depends on the input cardinalities and number of inputs |

Performance recommendations:

* Use `ZINCRBY` for atomic score increments.
* Use `ZRANGE` with `REV` to retrieve top-ranked members.
* Use `ZRANK` and `ZREVRANK` for individual rankings.
* Use score-range queries for filtering.
* Apply `LIMIT` when only a small subset is needed.
* Avoid retrieving an entire large leaderboard unnecessarily.
* Use `ZPOPMIN` or `ZPOPMAX` for priority-based consumption.
* Keep member identifiers compact when possible.
* Consider the cost of maintaining large Sorted Sets with frequent updates.

# 🗁 Redis Sets vs Sorted Sets

| Feature | Redis Sets | Redis Sorted Sets |
| --- | --- | --- |
| Members | Unique strings | Unique strings |
| Scores | No | Yes |
| Ordering | Unordered | Ordered by score |
| Ranking | No | Yes |
| Membership checks | Supported | Supported |
| Range queries | No score-based ranges | Yes |
| Union and intersection | Yes | Yes |
| Typical use | Unique collections | Leaderboards and priority queues |

Use Sets when uniqueness and membership are the primary requirements.

Use Sorted Sets when uniqueness, ordering, scores, and ranking are required.

# 🗁 Redis Sorted Sets vs Lists

| Feature | Redis Lists | Redis Sorted Sets |
| --- | --- | --- |
| Ordering | Insertion order | Score order |
| Duplicates | Allowed | Members must be unique |
| Score support | No | Yes |
| Index access | Supported | Rank-based access |
| Ranking | No | Yes |
| Priority processing | Requires additional logic | Native score ordering |
| Typical use | Queues and stacks | Leaderboards and priority queues |

A List preserves sequence based on insertion and removal operations.

A Sorted Set maintains sequence according to scores.

# 🗁 Practical Exercise

Open `redis-cli` and complete the following exercises.

**Create a leaderboard**

```redis
ZADD leaderboard \
  1500 "Alice" \
  1200 "Bob" \
  1800 "Charlie" \
  1600 "David"
```

**Retrieve all players**

```redis
ZRANGE leaderboard 0 -1 WITHSCORES
```

**Display the top three players**

```redis
ZRANGE leaderboard 0 2 REV WITHSCORES
```

**Get a player's score**

```redis
ZSCORE leaderboard "Alice"
```

**Get ascending rank**

```redis
ZRANK leaderboard "Alice"
```

**Get descending rank**

```redis
ZREVRANK leaderboard "Alice"
```

**Increase a player's score**

```redis
ZINCRBY leaderboard 250 "Bob"
```

**Retrieve players within a score range**

```redis
ZRANGE leaderboard 1400 1800 BYSCORE WITHSCORES
```

**Count players within a score range**

```redis
ZCOUNT leaderboard 1400 1800
```

**Remove a player**

```redis
ZREM leaderboard "David"
```

**Create a priority queue**

```redis
ZADD tasks:priority \
  1 "critical" \
  5 "normal" \
  10 "low"
```

**Remove the highest-priority task**

```redis
ZPOPMIN tasks:priority
```

**Create another Sorted Set**

```redis
ZADD leaderboard:week2 \
  1700 "Alice" \
  1300 "Bob" \
  1900 "Charlie"
```

**Find common players**

```redis
ZINTER 2 leaderboard leaderboard:week2 WITHSCORES
```

**Find players unique to the first leaderboard**

```redis
ZDIFF 2 leaderboard leaderboard:week2 WITHSCORES
```

**Count common players**

```redis
ZINTERCARD 2 leaderboard leaderboard:week2
```

# 🗁 Mini Project: Redis Gaming Leaderboard

Build a gaming leaderboard using Redis Sorted Sets and Node.js.

**Requirements**

* Register players through score updates.
* Increase player scores.
* Retrieve the top players.
* Retrieve individual player scores.
* Retrieve individual player rankings.
* Display a player's position.
* Remove players from the leaderboard.

**Install the Redis client**

```bash
npm install redis
```

**Create `leaderboard.js`**

```javascript
import { createClient } from "redis";

const redis = createClient({
  url: "redis://localhost:6379",
});

redis.on("error", (error) => {
  console.error("Redis error:", error);
});

await redis.connect();

const LEADERBOARD = "game:leaderboard";

async function addPlayer(playerId, initialScore = 0) {
  await redis.zAdd(LEADERBOARD, {
    score: initialScore,
    value: playerId,
  });
}

async function increaseScore(playerId, points) {
  return redis.zIncrBy(
    LEADERBOARD,
    points,
    playerId
  );
}

async function getPlayerScore(playerId) {
  return redis.zScore(
    LEADERBOARD,
    playerId
  );
}

async function getPlayerRank(playerId) {
  const rank = await redis.zRevRank(
    LEADERBOARD,
    playerId
  );

  return rank === null ? null : rank + 1;
}

async function getTopPlayers(limit = 10) {
  return redis.zRangeWithScores(
    LEADERBOARD,
    0,
    limit - 1,
    { REV: true }
  );
}

async function removePlayer(playerId) {
  return redis.zRem(
    LEADERBOARD,
    playerId
  );
}

async function main() {
  await addPlayer("player:1001", 1500);
  await addPlayer("player:1002", 1200);
  await addPlayer("player:1003", 1800);

  await increaseScore("player:1002", 500);

  console.log(
    "Top players:",
    await getTopPlayers(10)
  );

  console.log(
    "Player score:",
    await getPlayerScore("player:1002")
  );

  console.log(
    "Player rank:",
    await getPlayerRank("player:1002")
  );

  console.log(
    "Total players:",
    await redis.zCard(LEADERBOARD)
  );
}

try {
  await main();
} finally {
  await redis.close();
}
```

Run the application:

```bash
node leaderboard.js
```

The leaderboard updates automatically whenever a player's score changes.

**Architecture considerations**

For a production leaderboard:

* Use stable player IDs as members.
* Keep score updates atomic with `ZINCRBY`.
* Use reverse ranking for highest-score-first leaderboards.
* Paginate results instead of returning every player.
* Decide how equal scores should be ranked.
* Consider separate Sorted Sets for different games, seasons, regions, or ranking periods.
* Define how and when old leaderboard data is archived or removed.

# 🗁 Knowledge Check

* What is a Redis Sorted Set?
* What makes Sorted Sets different from ordinary Sets?
* What is the purpose of a member's score?
* What happens when the same member is added twice?
* What does `ZADD` return?
* What is the difference between `NX` and `XX`?
* What do the `GT` and `LT` options do?
* What does `ZINCRBY` do?
* How does `ZRANGE` retrieve members?
* What is the purpose of `WITHSCORES`?
* What is the difference between `ZRANK` and `ZREVRANK`?
* What does `ZCOUNT` calculate?
* How do exclusive score boundaries work?
* What does `ZREM` do?
* What is the difference between `ZPOPMIN` and `ZPOPMAX`?
* How do blocking Sorted Set commands work?
* What is the purpose of `ZUNION`?
* How does `ZINTER` differ from `ZDIFF`?
* How can Sorted Sets implement a priority queue?
* How can timestamps be used as Sorted Set scores?
* Why are Sorted Sets suitable for gaming leaderboards?
* What happens when multiple members have the same score?

# 🗁 Key Takeaways

* Redis Sorted Sets contain unique string members associated with numerical scores.
* Members are ordered by score, with lexicographical ordering for equal scores.
* `ZADD` inserts members and updates their scores.
* `ZSCORE` and `ZMSCORE` retrieve scores.
* `ZINCRBY` atomically increments a member's score.
* `ZRANGE` retrieves members by rank, score, or lexicographical range.
* `ZRANK` and `ZREVRANK` retrieve member positions.
* `ZCOUNT` counts members within a score range.
* `ZREM`, `ZPOPMIN`, and `ZPOPMAX` remove members.
* `ZUNION`, `ZINTER`, and `ZDIFF` support set-based calculations.
* Sorted Sets are excellent for leaderboards, ranking systems, priority queues, and scheduled tasks.

# 🗁 Further Reading

* [Redis Sorted Sets](https://redis.io/docs/latest/develop/data-types/sorted-sets/)
* [ZADD Command](https://redis.io/docs/latest/commands/zadd/)
* [ZRANGE Command](https://redis.io/docs/latest/commands/zrange/)
* [ZSCORE Command](https://redis.io/docs/latest/commands/zscore/)
* [ZINCRBY Command](https://redis.io/docs/latest/commands/zincrby/)
* [ZRANK Command](https://redis.io/docs/latest/commands/zrank/)
* [ZREVRANK Command](https://redis.io/docs/latest/commands/zrevrank/)
* [ZCOUNT Command](https://redis.io/docs/latest/commands/zcount/)
* [ZREM Command](https://redis.io/docs/latest/commands/zrem/)
* [ZPOPMIN Command](https://redis.io/docs/latest/commands/zpopmin/)
* [ZPOPMAX Command](https://redis.io/docs/latest/commands/zpopmax/)
* [ZUNION Command](https://redis.io/docs/latest/commands/zunion/)
* [ZINTER Command](https://redis.io/docs/latest/commands/zinter/)
* [ZDIFF Command](https://redis.io/docs/latest/commands/zdiff/)
* [Redis Sorted Set Examples](https://redis.io/docs/latest/develop/data-types/sorted-sets/)
