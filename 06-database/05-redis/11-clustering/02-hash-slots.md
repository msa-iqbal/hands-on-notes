# Redis Cluster Hash Slots

Redis Cluster uses hash slots to distribute keys across multiple primary nodes.

Instead of assigning keys directly to servers, Redis maps every key to one of 16,384 hash slots. Each primary node owns a subset of these slots and manages the keys assigned to them.

Hash slots are the foundation of Redis Cluster's data partitioning, request routing, rebalancing, and multi-key operation constraints.

Understanding hash slots is essential for designing Redis Cluster key structures and distributing workloads efficiently.

# 🗁 What Are Hash Slots?

A hash slot is a logical partition of the Redis Cluster keyspace.

Redis Cluster defines exactly 16,384 hash slots:

\[
0 \leq \text{slot} \leq 16383
\]

Every key belongs to exactly one hash slot.

The cluster assigns these slots to primary nodes.

Example:

```text
                 Redis Cluster
                       |
          +------------+------------+
          |            |            |
          v            v            v
       Primary A    Primary B    Primary C
       Slots        Slots        Slots
       0-5460       5461-10922   10923-16383
```

These ranges are an example of an evenly distributed assignment.

A primary can own multiple non-contiguous slot ranges.

### 🖆 Why Hash Slots Exist

Hash slots provide an abstraction between keys and physical Redis servers.

Without hash slots, moving individual keys between servers would require more complicated key-to-node management.

With hash slots:

* Keys are mapped to logical slots.
* Slots are assigned to primary nodes.
* Nodes can exchange slot ownership.
* Applications can calculate where keys belong.
* The cluster can redistribute data during scaling.

The important distinction is that keys are assigned to slots, while slots are assigned to nodes.

# 🗁 How Redis Calculates Hash Slots

Redis uses CRC16 to calculate the hash slot of a key.

The calculation is:

\[
\text{slot} = \operatorname{CRC16}(\text{key}) \bmod 16384
\]

The process is:

* Read the key.
* Determine whether it contains a valid hash tag.
* Select the complete key or the hash-tag substring.
* Calculate its CRC16 hash.
* Apply modulo 16,384.
* Use the resulting number as the hash slot.

### 🖆 Example

Consider these keys:

```text
user:101:profile
user:102:profile
product:501:details
order:9001:items
```

Redis calculates a slot for each key.

```text
user:101:profile    -> Slot A
user:102:profile    -> Slot B
product:501:details -> Slot C
order:9001:items    -> Slot D
```

The actual slot numbers depend on the CRC16 calculation.

Two different keys can map to the same slot because the number of possible keys is much larger than the number of slots.

This is a normal hash collision at the slot level.

# 🗁 Inspect Hash Slots with Redis Commands

Redis provides the `CLUSTER KEYSLOT` command to calculate a key's slot.

Syntax:

```redis
CLUSTER KEYSLOT key
```

Example:

```redis
CLUSTER KEYSLOT user:101:profile
```

Possible response:

```text
(integer) 12539
```

The number is an illustrative example.

Test multiple keys:

```redis
CLUSTER KEYSLOT user:101:profile

CLUSTER KEYSLOT user:102:profile

CLUSTER KEYSLOT product:501:details
```

You can also inspect how many keys are stored in a slot:

```redis
CLUSTER COUNTKEYSINSLOT 12539
```

Retrieve some keys from a slot:

```redis
CLUSTER GETKEYSINSLOT 12539 10
```

These commands are useful for understanding data distribution and troubleshooting slot assignments.

# 🗁 Hash Slot Distribution

Redis Cluster distributes its hash slots among primary nodes.

A cluster with three primaries may use this assignment:

| Primary | Slot Range | Slot Count |
| --- | --- | ---: |
| Primary A | 0–5460 | 5,461 |
| Primary B | 5461–10922 | 5,462 |
| Primary C | 10923–16383 | 5,461 |
| **Total** | **0–16383** | **16,384** |

The cluster does not require every primary to own one continuous range.

For example:

```text
Primary A:
0-2000
8000-9000

Primary B:
2001-5000
10000-12000

Primary C:
5001-7999
9001-9999
12001-16383
```

This arrangement is valid if the slot ownership is consistent across the cluster.

### 🖆 Even Distribution

An even slot count is a useful starting point when primary nodes have similar capacity.

However, equal slot counts do not guarantee equal workloads.

Different slots may contain very different numbers of keys or receive very different request volumes.

A production cluster should consider:

* Dataset size per node.
* Request throughput.
* CPU utilization.
* Memory consumption.
* Network traffic.
* Key access patterns.

# 🗁 Understanding Hash Tags

Redis Cluster supports hash tags to control which part of a key is used for slot calculation.

A hash tag is a substring enclosed in curly braces.

Example:

```redis
SET user:{101}:profile "Alice"
SET user:{101}:settings "dark"
SET user:{101}:sessions "3"
```

All three keys share the same hash tag:

```text
101
```

Redis calculates the hash slot using `101` instead of the complete key.

Therefore, all three keys belong to the same slot.

### 🖆 Hash Tag Rules

Redis identifies a hash tag using the following behavior:

* It looks for the first opening brace `{`.
* It looks for the first closing brace `}` after that opening brace.
* If the substring between them is non-empty, only that substring is hashed.
* Otherwise, Redis hashes the complete key.

Examples:

| Key | Hash Input |
| --- | --- |
| `user:{101}:profile` | `101` |
| `user:{101}:settings` | `101` |
| `order:{9001}:items` | `9001` |
| `user:101:profile` | Entire key |
| `user:{}:profile` | Entire key |
| `user:{101:profile` | Entire key |
| `user:{101}:{profile}` | `101` |

The first valid non-empty brace pair determines the hash tag.

### 🖆 Verify Hash Tag Behavior

Run:

```redis
CLUSTER KEYSLOT user:{101}:profile

CLUSTER KEYSLOT user:{101}:settings

CLUSTER KEYSLOT user:{101}:sessions
```

All three commands should return the same slot number.

Compare with:

```redis
CLUSTER KEYSLOT user:{102}:profile
```

This key uses a different hash tag and will generally map to another slot.

# 🗁 Why Hash Tags Matter

Hash tags are especially important when multiple keys must participate in one operation.

Redis Cluster restricts many multi-key operations to keys that belong to the same hash slot.

For example:

```redis
MSET user:{101}:name "Alice" user:{101}:email "alice@example.com"
```

Both keys share the same slot, so the operation can be handled by one primary.

Without a shared hash tag:

```redis
MSET user:101:name "Alice" user:101:email "alice@example.com"
```

The keys may belong to different slots.

Redis can reject the command with:

```text
CROSSSLOT Keys in request don't hash to the same slot
```

Hash tags make related keys colocated and enable supported multi-key operations.

# 🗁 Multi-Key Operations and Slot Constraints

Redis Cluster distributes data across multiple primary nodes.

A command involving multiple keys cannot generally execute as one atomic operation across arbitrary slots.

Consider:

```redis
MGET user:{101}:name user:{101}:email
```

Both keys share a slot.

The command can be routed to one primary.

However:

```redis
MGET user:{101}:name user:{102}:name
```

The keys may belong to different slots.

The cluster can reject the operation with a `CROSSSLOT` error.

### 🖆 Common Multi-Key Commands

Commands that can require same-slot keys include:

* `MGET`
* `MSET`
* `DEL` with multiple keys
* `EXISTS` with multiple keys
* `RENAME`
* `SUNION`
* `SINTER`
* `SDIFF`
* `PFCOUNT`
* `PFMERGE`
* Transactions involving multiple keys
* Lua scripts and Redis Functions accessing multiple keys

Exact support depends on the command and its key specifications.

### 🖆 Designing Keys for Multi-Key Operations

Suppose an e-commerce application stores customer information:

```redis
SET customer:{5001}:name "Alice"
SET customer:{5001}:email "alice@example.com"
SET customer:{5001}:status "active"
```

All keys share the same hash tag.

A multi-key read can retrieve the related values:

```redis
MGET customer:{5001}:name customer:{5001}:email customer:{5001}:status
```

This design is useful when operations frequently access multiple keys belonging to one customer.

# 🗁 Hash Tags and Atomic Operations

Redis transactions and scripts can execute supported operations atomically on a single Redis server.

In Redis Cluster, keys accessed by a multi-key transaction or script must satisfy the applicable same-slot requirements.

Example:

```redis
MULTI

SET account:{101}:balance 1000

INCRBY account:{101}:transactions 1

EXEC
```

Both keys use the same hash tag.

They therefore belong to the same slot.

The transaction can be executed by the primary responsible for that slot.

A Lua script can also access related keys:

```lua
local balance = redis.call("GET", KEYS[1])

if tonumber(balance) >= tonumber(ARGV[1]) then
    redis.call("DECRBY", KEYS[1], ARGV[1])
    redis.call("INCR", KEYS[2])

    return 1
end

return 0
```

Call it with keys sharing a hash tag:

```redis
EVAL "<script>" 2 account:{101}:balance account:{101}:transactions 100
```

The script is illustrative; production implementations should validate arguments and handle missing or invalid values.

# 🗁 Choosing Hash Tags for Application Design

Hash tags should reflect application access patterns.

The objective is to colocate related keys without concentrating too much data or traffic on one slot.

### 🖆 User-Based Hash Tags

```redis
user:{101}:profile
user:{101}:settings
user:{101}:sessions
```

Useful when operations frequently access multiple keys belonging to one user.

### 🖆 Order-Based Hash Tags

```redis
order:{9001}:details
order:{9001}:items
order:{9001}:payment
```

Useful when order operations need access to several related keys.

### 🖆 Shopping Cart Hash Tags

```redis
cart:{5001}:items
cart:{5001}:total
cart:{5001}:metadata
```

Useful for atomic updates to a customer's cart.

### 🖆 Tenant-Based Hash Tags

```redis
tenant:{acme}:users
tenant:{acme}:settings
tenant:{acme}:limits
```

Useful when operations frequently access multiple keys within one tenant.

However, tenant-based tags can create hot slots when a tenant has exceptionally high traffic or a large dataset.

# 🗁 Hash Slot Distribution and Hotspots

Equal slot assignment does not guarantee equal traffic distribution.

A slot can become a hotspot when its keys receive disproportionately high request volume.

Example:

```text
Primary A:
Memory: 4 GB
Requests: 20,000/sec

Primary B:
Memory: 4 GB
Requests: 2,000/sec

Primary C:
Memory: 4 GB
Requests: 3,000/sec
```

Although the memory usage may be balanced, Primary A handles significantly more requests.

### 🖆 Causes of Hot Slots

* A popular user account.
* A high-traffic tenant.
* A frequently accessed shopping cart.
* A heavily used global counter.
* A shared application configuration key.
* A popular leaderboard or ranking structure.

### 🖆 Hot Key vs Hot Slot

A hot key is a single key receiving unusually high traffic.

A hot slot is a slot receiving unusually high traffic from one or more keys.

A hot key belongs to one slot, so its traffic remains concentrated on the primary that owns that slot.

Adding more primary nodes does not automatically distribute the requests for a single hot key.

### 🖆 Mitigation Strategies

* Identify hot keys through monitoring.
* Avoid unnecessarily broad hash tags.
* Distribute independent workloads across different keys.
* Use local application caching for suitable read-heavy values.
* Consider sharded counters for extremely hot counters.
* Split independent data structures where application semantics allow it.
* Reconsider key design when one tenant dominates traffic.

Sharding a logical value across multiple keys introduces application-level aggregation and consistency complexity.

# 🗁 Slot Rebalancing

Redis Cluster supports moving hash slots between primary nodes.

This process is called slot migration or rebalancing.

Rebalancing helps redistribute data when:

* A new primary is added.
* A node is removed.
* Memory usage becomes uneven.
* Workload distribution changes.
* Cluster capacity needs adjustment.

Example:

```text
Before:

Primary A: 8,000 slots
Primary B: 4,192 slots
Primary C: 4,192 slots


After:

Primary A: 5,461 slots
Primary B: 5,462 slots
Primary C: 5,461 slots
```

The example shows slot-count balancing, not necessarily workload balancing.

### 🖆 Slot Migration

A slot can temporarily be associated with a source and destination node during migration.

The destination node is marked as importing the slot.

The source node is marked as migrating the slot.

The following commands are used during low-level migration workflows:

```redis
CLUSTER SETSLOT 12000 MIGRATING <destination-node-id>
```

On the destination:

```redis
CLUSTER SETSLOT 12000 IMPORTING <source-node-id>
```

Keys are transferred using the appropriate migration procedure.

After migration completes, slot ownership is updated across the cluster.

These commands are administrative operations, not routine application commands. Use cluster-aware migration tools or carefully follow the documented migration procedure.

### 🖆 Redis Cluster Resharding

Resharding moves hash slots between primary nodes.

Redis provides the `redis-cli` cluster management interface for common administrative workflows.

Example:

```bash
redis-cli --cluster reshard 192.168.1.10:6379
```

The command interactively guides the operator through selecting:

* The number of slots to move.
* The destination primary.
* The source primary or primaries.
* Confirmation of the proposed operation.

The cluster must be healthy enough for the operation, and the migration should be monitored.

# 🗁 Hash Slot Migration Commands

Redis provides several commands for inspecting and managing slots.

### 🖆 CLUSTER KEYSLOT

Calculates the slot for a key.

```redis
CLUSTER KEYSLOT user:{101}:profile
```

### 🖆 CLUSTER COUNTKEYSINSLOT

Counts keys assigned to a slot on the current node.

```redis
CLUSTER COUNTKEYSINSLOT 12000
```

### 🖆 CLUSTER GETKEYSINSLOT

Returns a limited number of keys from a slot.

```redis
CLUSTER GETKEYSINSLOT 12000 20
```

### 🖆 CLUSTER SETSLOT

Changes slot migration or ownership state.

```redis
CLUSTER SETSLOT 12000 NODE <node-id>
```

Other supported states include:

* `MIGRATING`
* `IMPORTING`
* `STABLE`

These commands require careful coordination across the relevant nodes.

### 🖆 CLUSTER ADDSLOTS

Assigns specified slots to the current node when they are not already assigned.

```redis
CLUSTER ADDSLOTS 12000 12001 12002
```

### 🖆 CLUSTER DELSLOTS

Removes specified slot assignments from the current node.

```redis
CLUSTER DELSLOTS 12000 12001 12002
```

### 🖆 CLUSTER FLUSHSLOTS

Removes all hash slot assignments from the current node.

```redis
CLUSTER FLUSHSLOTS
```

This is a destructive administrative operation that should only be used when the node's cluster state is intentionally being reset.

# 🗁 Redis Cluster Hash Slot Best Practices

### 🖆 Design Keys Around Access Patterns

Use hash tags when multiple keys frequently participate in the same operation.

### 🖆 Avoid Excessive Hash Tagging

Do not assign unrelated application data to one common hash tag without a clear reason.

This can create a hot slot and reduce the benefits of horizontal distribution.

### 🖆 Monitor Slot Distribution

Track:

* Slot ownership.
* Key counts.
* Memory usage.
* CPU utilization.
* Request throughput.
* Latency per node.

### 🖆 Plan for Multi-Key Commands

Identify commands that operate on multiple keys before designing the key structure.

### 🖆 Keep Capacity Balanced

Distribute slots according to actual node capacity and workload.

### 🖆 Test Migration Procedures

Practice resharding and slot migration in a test environment before production operations.

### 🖆 Understand Hot Key Limitations

Adding nodes cannot automatically split one hot key across multiple primaries.

### 🖆 Use Cluster-Aware Clients

Clients should handle slot discovery, redirections, and topology changes.

# 🗁 Hands-on Practice

### 🖆 Exercise: Calculate Hash Slots

Requirements:

* Start a Redis Cluster.
* Calculate slots for several keys.
* Compare keys with different names.
* Identify keys that map to the same slot.
* Verify the results with `CLUSTER KEYSLOT`.

### 🖆 Exercise: Test Hash Tags

Run:

```redis
CLUSTER KEYSLOT user:{101}:profile

CLUSTER KEYSLOT user:{101}:settings

CLUSTER KEYSLOT user:{102}:profile

CLUSTER KEYSLOT user:{}:profile

CLUSTER KEYSLOT user:{101:profile
```

Requirements:

* Identify which keys share slots.
* Explain empty and incomplete hash tags.
* Test multiple brace pairs.
* Document the resulting slot numbers.

### 🖆 Exercise: Test Cross-Slot Operations

Create keys:

```redis
SET customer:{5001}:name "Alice"
SET customer:{5001}:email "alice@example.com"

SET customer:{5002}:name "Bob"
```

Test:

```redis
MGET customer:{5001}:name customer:{5001}:email
```

Then test:

```redis
MGET customer:{5001}:name customer:{5002}:name
```

Observe the difference.

### 🖆 Exercise: Design an E-Commerce Key Structure

Design Redis keys for:

* Customers.
* Shopping carts.
* Orders.
* Products.
* Payments.
* Inventory.

Identify which keys need to share a hash slot.

Explain which operations may need atomic multi-key behavior.

### 🖆 Exercise: Inspect Slot Distribution

Requirements:

* Run `CLUSTER NODES`.
* Identify slot ranges.
* Run `CLUSTER INFO`.
* Inspect keys per slot.
* Compare slot distribution across primaries.

### 🖆 Exercise: Practice Resharding

Requirements:

* Start a cluster with three primary nodes.
* Add another primary.
* Move a portion of the slots to the new primary.
* Verify the updated slot assignments.
* Test application reads and writes during migration.

### 🖆 Exercise: Identify a Hot Slot

Requirements:

* Create a frequently accessed key.
* Generate concurrent requests against it.
* Observe node-level CPU and latency.
* Compare with requests distributed across multiple keys.
* Propose a mitigation strategy.

# 🗁 Knowledge Check

* What is a Redis Cluster hash slot?
* How many hash slots exist in Redis Cluster?
* How does Redis calculate a key's hash slot?
* What is CRC16?
* Can multiple keys belong to the same slot?
* How are hash slots assigned to primary nodes?
* Can a primary own multiple non-contiguous slot ranges?
* What is a hash tag?
* How does Redis identify a valid hash tag?
* Why do multi-key operations often require the same slot?
* What causes a `CROSSSLOT` error?
* What is the difference between a hot key and a hot slot?
* Why does equal slot distribution not guarantee equal workload?
* What is slot migration?
* What is resharding?
* Which commands help inspect hash slot assignments?
* How can poor hash tag design affect cluster performance?
* Why should application access patterns influence key design?

# 🗁 Key Takeaways

* Redis Cluster divides its keyspace into 16,384 hash slots.
* Every key maps to one slot using CRC16 and modulo 16,384.
* Primary nodes own hash slots and manage their assigned keys.
* Hash tags allow related keys to share a slot.
* Many multi-key commands require all keys to belong to the same slot.
* Poor hash tag design can create hot slots.
* Equal slot counts do not guarantee balanced traffic or memory usage.
* Slot migration allows data to move between primary nodes.
* Resharding redistributes slots across cluster nodes.
* Cluster-aware clients handle slot discovery and redirections.
* Key design should consider both data relationships and workload distribution.

# 🗁 Further Reading

* [Redis Cluster Specification](https://redis.io/docs/latest/operate/oss_and_stack/reference/cluster-spec/)
* [Redis Cluster Documentation](https://redis.io/docs/latest/operate/oss_and_stack/management/scaling/)
* [CLUSTER KEYSLOT](https://redis.io/docs/latest/commands/cluster-keyslot/)
* [CLUSTER NODES](https://redis.io/docs/latest/commands/cluster-nodes/)
* [CLUSTER SLOTS](https://redis.io/docs/latest/commands/cluster-slots/)
* [CLUSTER SHARDS](https://redis.io/docs/latest/commands/cluster-shards/)
* [CLUSTER SETSLOT](https://redis.io/docs/latest/commands/cluster-setslot/)
* [CLUSTER COUNTKEYSINSLOT](https://redis.io/docs/latest/commands/cluster-countkeysinslot/)
* [Redis CLI Cluster Management](https://redis.io/docs/latest/operate/oss_and_stack/management/scaling/)
