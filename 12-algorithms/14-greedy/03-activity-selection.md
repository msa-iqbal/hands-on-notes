# Activity Selection

Activity Selection is a classic greedy algorithm problem in which the objective is to select the maximum number of mutually compatible activities from a given collection.

Each activity has a start time and a finish time. Only one activity can be performed at a time, so selected activities must not overlap.

The optimal greedy strategy is to repeatedly select the activity that finishes earliest among the activities compatible with those already selected.

# 🗁 Understanding the Problem

Suppose a resource, such as a meeting room, is available for several requested activities.

Each activity is represented by:

* Start time: when the activity begins.
* Finish time: when the activity ends.
* Identifier: a unique value used to distinguish activities.

The objective is to maximize the number of activities that can use the resource without overlapping.

### 🖆 Example Input

Consider the following activities:

| Activity | Start | Finish |
|---|---:|---:|
| A | 1 | 3 |
| B | 2 | 5 |
| C | 3 | 4 |
| D | 4 | 7 |
| E | 6 | 8 |
| F | 8 | 9 |

One optimal selection is:

* A: 1–3
* C: 3–4
* D: 4–7
* F: 8–9

The maximum number of compatible activities is four.

### 🖆 Timeline Visualization

```mermaid id="b3m7qk"
gantt
    title Activity Selection Example
    dateFormat HH:mm
    axisFormat %H:%M
    section Selected
    A :active, 01:00, 2h
    C :active, 03:00, 1h
    D :active, 04:00, 3h
    F :active, 08:00, 1h
    section Not Selected
    B :crit, 02:00, 3h
    E :crit, 06:00, 2h
```

Activities that finish exactly when the next activity starts are considered compatible.

# 🗁 Greedy Strategy

The optimal strategy is to select the activity with the earliest finishing time.

The reasoning is straightforward:

* An activity that finishes earlier releases the resource sooner.
* This leaves more time for future activities.
* Selecting it cannot reduce the maximum number of activities that can subsequently be scheduled.

### 🖆 Algorithm Steps

1. Sort activities by finish time in ascending order.
2. Select the first activity.
3. Record its finish time.
4. Examine each remaining activity.
5. Select an activity if its start time is greater than or equal to the last selected finish time.
6. Update the last selected finish time.
7. Continue until all activities have been examined.

### 🖆 Greedy Workflow

```mermaid id="c9u5ra"
flowchart TD
    A["Receive activities"] --> B["Sort by finish time"]
    B --> C["Select earliest-finishing activity"]
    C --> D["Examine next activity"]
    D --> E{"Start >= last finish?"}
    E -->|Yes| F["Select activity"]
    E -->|No| G["Skip activity"]
    F --> H["Update last finish time"]
    G --> I{"More activities?"}
    H --> I
    I -->|Yes| D
    I -->|No| J["Return selected activities"]
```

# 🗁 TypeScript Implementation

### 🖆 Activity Type

Define a type for activity information.

```typescript
type Activity = {
  id: string;
  start: number;
  finish: number;
};
```

### 🖆 Greedy Activity Selection

```typescript
function activitySelection(
  activities: Activity[]
): Activity[] {
  const sorted = [...activities].sort(
    (a, b) =>
      a.finish - b.finish ||
      a.start - b.start ||
      a.id.localeCompare(b.id)
  );

  const selected: Activity[] = [];
  let lastFinish = Number.NEGATIVE_INFINITY;

  for (const activity of sorted) {
    if (activity.start >= lastFinish) {
      selected.push(activity);
      lastFinish = activity.finish;
    }
  }

  return selected;
}

const activities: Activity[] = [
  { id: "A", start: 1, finish: 3 },
  { id: "B", start: 2, finish: 5 },
  { id: "C", start: 3, finish: 4 },
  { id: "D", start: 4, finish: 7 },
  { id: "E", start: 6, finish: 8 },
  { id: "F", start: 8, finish: 9 }
];

const result = activitySelection(activities);

console.log(result);
console.log("Selected count:", result.length);
```

Expected selected activities:

```text
A: 1–3
C: 3–4
D: 4–7
F: 8–9

Selected count: 4
```

The implementation assumes finite start and finish times and `start <= finish`.

### 🖆 Count-Only Implementation

If the actual activities are not required, the algorithm can return only the maximum count.

```typescript
function maximumActivityCount(
  activities: Activity[]
): number {
  const sorted = [...activities].sort(
    (a, b) => a.finish - b.finish
  );

  let count = 0;
  let lastFinish = Number.NEGATIVE_INFINITY;

  for (const activity of sorted) {
    if (activity.start >= lastFinish) {
      count++;
      lastFinish = activity.finish;
    }
  }

  return count;
}

console.log(maximumActivityCount(activities)); // 4
```

This version avoids allocating a separate result array, although sorting still requires a copied array.

# 🗁 Step-by-Step Execution

Consider the activities:

| Activity | Start | Finish |
|---|---:|---:|
| A | 1 | 3 |
| B | 2 | 5 |
| C | 3 | 4 |
| D | 4 | 7 |
| E | 6 | 8 |
| F | 8 | 9 |

First, sort them by finishing time:

| Order | Activity | Start | Finish |
|---:|---|---:|---:|
| 1 | A | 1 | 3 |
| 2 | C | 3 | 4 |
| 3 | B | 2 | 5 |
| 4 | D | 4 | 7 |
| 5 | E | 6 | 8 |
| 6 | F | 8 | 9 |

Now process the activities.

| Activity | Compatibility | Decision | Last finish |
|---|---|---|---:|
| A | First activity | Select | 3 |
| C | 3 >= 3 | Select | 4 |
| B | 2 < 4 | Skip | 4 |
| D | 4 >= 4 | Select | 7 |
| E | 6 < 7 | Skip | 7 |
| F | 8 >= 7 | Select | 9 |

Final selection:

\[
S=\{A,C,D,F\}
\]

Maximum activity count:

\[
|S|=4
\]

# 🗁 Correctness Proof

The earliest-finishing-time strategy is optimal.

The proof uses an exchange argument followed by optimal substructure.

### 🖆 Greedy Choice Is Safe

Let `g` be the activity with the earliest finishing time.

Consider an arbitrary optimal schedule whose first selected activity is `a`.

Since `g` finishes no later than `a`:

\[
finish(g)\leq finish(a)
\]

Replace `a` with `g`.

Every activity selected after `a` begins at or after `finish(a)`.

Since `g` finishes no later than `a`, those activities also begin at or after `finish(g)`.

Therefore:

* The replacement preserves compatibility.
* The number of selected activities remains unchanged.
* The resulting schedule is still optimal.

Thus, there exists an optimal schedule containing the greedy choice `g`.

### 🖆 Optimal Substructure

After selecting `g`, only activities satisfying:

\[
start(activity)\geq finish(g)
\]

can be selected next.

These remaining activities form another activity-selection problem.

Because the greedy choice is safe, an optimal solution can be constructed by selecting `g` and then optimally solving the remaining problem.

Applying the same reasoning repeatedly proves that the greedy algorithm produces an optimal schedule.

# 🗁 Complexity Analysis

Let `n` represent the number of activities.

### 🖆 Time Complexity

Sorting:

\[
O(n\log n)
\]

Scanning all activities:

\[
O(n)
\]

Total:

\[
O(n\log n)+O(n)=O(n\log n)
\]

For an already sorted collection, the selection scan takes O(n).

### 🖆 Space Complexity

The implementation creates:

* A copied array for sorting: O(n).
* A selected result array: O(n).
* A constant number of variables: O(1).

Total auxiliary storage, including the returned result:

\[
O(n)
\]

If input is already sorted and the algorithm uses a streaming iterator without collecting results, the selection process itself requires O(1) additional working space.

# 🗁 Important Variations

### 🖆 Activities Sorted by Start Time

Sorting by earliest start time does not generally maximize the number of selected activities.

Consider:

| Activity | Start | Finish |
|---|---:|---:|
| A | 1 | 10 |
| B | 2 | 3 |
| C | 3 | 4 |
| D | 4 | 5 |

Choosing the earliest-starting activity A leaves no opportunity for the other activities.

Selecting B, C, and D gives three compatible activities.

Therefore, earliest finishing time is the appropriate greedy criterion for maximizing the number of compatible activities.

### 🖆 Activities Sorted by Shortest Duration

Selecting the shortest activity first is also not guaranteed to be optimal.

A short activity may occur in a location that conflicts with several other activities, while a slightly longer activity may allow more activities overall.

The selection criterion must be supported by a correctness proof.

### 🖆 Weighted Activity Selection

Suppose each activity has an associated profit or value.

The objective becomes maximizing total selected value rather than the number of activities.

The earliest-finishing-time greedy algorithm is no longer generally optimal.

This problem is known as weighted interval scheduling and is commonly solved using dynamic programming.

# 🗁 Edge Cases

A robust implementation should consider:

| Case | Expected behavior |
|---|---|
| Empty activity list | Return an empty selection |
| One activity | Select it |
| All activities overlap | Select one activity |
| No activities overlap | Select all activities |
| Equal finishing times | Any suitable deterministic tie order works |
| Consecutive activities | Select both when one finishes as the other starts |
| Zero-duration activities | Handle according to the problem's interval convention |
| Invalid time values | Reject invalid input |

For production use, validate input explicitly.

```typescript
function validateActivities(
  activities: Activity[]
): void {
  for (const activity of activities) {
    if (
      !Number.isFinite(activity.start) ||
      !Number.isFinite(activity.finish) ||
      activity.start > activity.finish
    ) {
      throw new Error(
        `Invalid activity: ${activity.id}`
      );
    }
  }
}
```

Call this validation before sorting when activity data comes from an untrusted source.

# 🗁 Applications

### 🖆 Meeting Room Scheduling

Select the maximum number of meetings that can use one meeting room.

### 🖆 Resource Allocation

Schedule non-overlapping tasks on a single exclusive resource.

### 🖆 CPU Task Scheduling

Select compatible jobs when each job occupies a fixed time interval and all jobs have equal value.

### 🖆 Event Planning

Choose the maximum number of events that can be attended when each event has a fixed start and finish time.

### 🖆 Classroom Scheduling

Allocate a classroom to the maximum number of compatible sessions.

# 🗁 Activity Selection vs Interval Scheduling

Activity selection and interval scheduling are closely related, but terminology can vary across algorithmic references.

| Problem | Objective | Typical technique |
|---|---|---|
| Activity selection | Maximize number of compatible activities | Earliest finish time |
| Interval scheduling | Often maximize number of compatible intervals | Earliest finish time |
| Weighted interval scheduling | Maximize total interval value | Dynamic programming |
| Interval partitioning | Assign all intervals to minimum resources | Greedy with priority queue |

Understanding the objective is essential because similar-looking interval problems may require different algorithms.

# 🗁 Practice Exercises

### 🖆 Beginner

* Implement activity selection using TypeScript.
* Return only the maximum number of compatible activities.
* Trace the algorithm with five overlapping activities.
* Explain why finishing time is used as the sorting criterion.
* Handle an empty activity list.

### 🖆 Intermediate

* Return the selected activity identifiers in chronological order.
* Implement a version that validates all input activities.
* Compare earliest-finish-time and earliest-start-time strategies.
* Prove the greedy choice using an exchange argument.
* Explain the difference between activity selection and interval partitioning.

### 🖆 Advanced

* Implement weighted interval scheduling using dynamic programming.
* Reconstruct the selected intervals from the DP table.
* Compare the complexity of activity selection and weighted interval scheduling.
* Design an interval partitioning algorithm using a min-heap.
* Explain how interval boundary conventions affect compatibility.

# 🗁 Key Takeaways

* Activity Selection maximizes the number of mutually compatible activities.
* The optimal greedy strategy selects the earliest-finishing compatible activity.
* Sorting takes O(n log n), followed by an O(n) selection scan.
* The greedy choice is justified using an exchange argument.
* The remaining compatible activities form a smaller activity-selection problem.
* Earliest-start-time and shortest-duration strategies are not generally optimal.
* Weighted interval scheduling requires a different approach, typically dynamic programming.
* The problem is a foundational example of greedy-choice property and optimal substructure.
