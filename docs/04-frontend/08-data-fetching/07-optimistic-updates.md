# Optimistic Updates

Optimistic updates are a frontend technique in which the application updates its interface immediately after a user performs an action, without waiting for the server to confirm the operation.

The application assumes that the operation will succeed and temporarily displays the expected result.

If the server confirms the operation, the updated interface remains unchanged. If the operation fails, the application can restore the previous state or display an appropriate error.

Optimistic updates are commonly used for:

* Liking and unliking posts.
* Following and unfollowing users.
* Adding and removing favorites.
* Updating profile information.
* Editing comments.
* Changing task status.
* Adding items to shopping carts.
* Marking notifications as read.
* Messaging applications.

The main objective is to make applications feel responsive while maintaining consistency with server data.

# 🗁 Understanding Optimistic Updates

Consider a user clicking a Like button.

In a traditional implementation:

```text
User Clicks Like
       |
       v
Send API Request
       |
       v
Wait for Server
       |
       v
Server Response
       |
       v
Update Interface
```

The user may experience a noticeable delay before the button changes.

With optimistic updates:

```text
User Clicks Like
       |
       v
Update Interface Immediately
       |
       v
Send API Request
       |
       v
Wait for Server
       |
       v
   Request Result
       |
       +----------------+
       |                |
       v                v
   Success            Failure
       |                |
       v                v
 Keep Update       Roll Back State
```

The interface responds immediately, while the server request runs in the background.

# 🗁 Understanding Optimistic UI

An optimistic UI displays the expected result of an operation before receiving server confirmation.

For example, consider a post with 100 likes.

Before the user clicks:

```text
[ Like ] 100 likes
```

Immediately after clicking:

```text
[ Liked ] 101 likes
```

The application updates the button and count without waiting for the network.

If the request succeeds, the optimistic state is confirmed.

If the request fails, the application restores the previous state:

```text
[ Like ] 100 likes
```

This creates a faster interaction experience.

# 🗁 Optimistic Updates vs Pessimistic Updates

There are two common approaches to handling server mutations.

**Pessimistic updates**

The application waits for the server response before updating the interface.

```text
User Action
    |
    v
API Request
    |
    v
Server Response
    |
    v
Update UI
```

**Optimistic updates**

The application updates the interface immediately and reconciles the result afterward.

```text
User Action
    |
    +----------+
    |          |
    v          v
Update UI   API Request
               |
               v
         Server Response
               |
               v
       Confirm or Roll Back
```

| Feature | Optimistic Updates | Pessimistic Updates |
| --- | --- | --- |
| UI response | Immediate | After server response |
| Perceived speed | Usually faster | Depends on network latency |
| Failure handling | Requires rollback or reconciliation | Usually simpler |
| Implementation | More complex | Relatively simple |
| User experience | Responsive | Predictable |
| Suitable operations | Likes, favorites, simple edits | Payments, sensitive operations |

Optimistic updates are useful when the expected operation is likely to succeed and temporary inconsistency is acceptable.

Pessimistic updates are more appropriate when an action must be confirmed before the interface presents it as successful.

# 🗁 Understanding Mutations

A mutation is an operation that changes data on the server.

Common HTTP methods used for mutations include:

| Method | Typical purpose |
| --- | --- |
| POST | Create a resource or trigger an operation |
| PUT | Replace a resource |
| PATCH | Partially update a resource |
| DELETE | Remove a resource |

Example:

```http
PATCH /api/posts/101/like
```

A possible response:

```json
{
  "id": 101,
  "liked": true,
  "likesCount": 101
}
```

The frontend can optimistically update its local representation while this request is running.

# 🗁 Implementing a Basic Optimistic Update in React

Consider a Like button.

First, define the state:

```tsx
import { useState } from "react";

function LikeButton() {
  const [liked, setLiked] = useState(false);
  const [likesCount, setLikesCount] = useState(100);

  return (
    <button>
      {liked ? "Liked" : "Like"} ({likesCount})
    </button>
  );
}
```

Now create an API service:

```ts
async function updateLike(
  postId: number,
  liked: boolean,
) {
  const response = await fetch(
    `/api/posts/${postId}/like`,
    {
      method: "PATCH",
      headers: {
        "Content-Type": "application/json",
      },
      body: JSON.stringify({ liked }),
    },
  );

  if (!response.ok) {
    throw new Error("Unable to update like");
  }

  return response.json();
}
```

Implement the optimistic behavior:

```tsx
import { useState } from "react";

function LikeButton({ postId }: { postId: number }) {
  const [liked, setLiked] = useState(false);
  const [likesCount, setLikesCount] = useState(100);
  const [error, setError] = useState<string | null>(null);

  async function handleLike() {
    const previousLiked = liked;
    const previousCount = likesCount;

    const nextLiked = !previousLiked;

    setLiked(nextLiked);

    setLikesCount(
      previousCount + (nextLiked ? 1 : -1),
    );

    setError(null);

    try {
      const result = await updateLike(
        postId,
        nextLiked,
      );

      setLiked(result.liked);
      setLikesCount(result.likesCount);
    } catch {
      setLiked(previousLiked);
      setLikesCount(previousCount);

      setError("Unable to update like.");
    }
  }

  return (
    <div>
      <button onClick={handleLike}>
        {liked ? "Liked" : "Like"} ({likesCount})
      </button>

      {error && <p role="alert">{error}</p>}
    </div>
  );
}
```

The important steps are:

* Capture the previous state.
* Calculate the expected new state.
* Update the interface immediately.
* Send the mutation request.
* Accept the server result on success.
* Restore the previous state on failure.

This is the basic optimistic update pattern.

# 🗁 Understanding Rollback

Rollback means restoring the previous state when an optimistic operation fails.

Consider:

```ts
const previousValue = value;

setValue(newValue);

try {
  await updateValue(newValue);
} catch {
  setValue(previousValue);
}
```

The rollback restores the state that existed before the operation.

A rollback is necessary because the frontend temporarily assumed the server operation would succeed.

Without rollback, the interface could display information that was never persisted.

However, simple rollback becomes more complicated when multiple mutations happen before earlier requests finish.

# 🗁 Handling Concurrent Optimistic Updates

Consider a user clicking Like and then Unlike before the first request completes.

```text
Initial State: Not Liked

First Click:
Liked = true
Request A starts

Second Click:
Liked = false
Request B starts

Request A fails
```

If Request A restores the original state blindly, it may overwrite the newer user action.

This is a concurrency problem.

A naive rollback assumes that no newer operation has changed the state.

There are several ways to handle this.

**Prevent overlapping mutations**

Disable the control while a request is running.

```tsx
<button
  disabled={isPending}
  onClick={handleLike}
>
  {liked ? "Liked" : "Like"}
</button>
```

This is simple but restricts interaction.

**Use operation identifiers**

Track which mutation is responsible for a state update.

Only allow the latest operation to modify the visible state.

**Use server-authoritative reconciliation**

After mutations complete, retrieve the latest server state and reconcile the interface.

**Use a mutation queue**

Execute operations sequentially when their order matters.

The right approach depends on the operation and the consistency requirements.

# 🗁 Understanding the Source of Truth

Optimistic updates introduce temporary differences between frontend state and server state.

Consider:

```text
Frontend State:
Liked = true

Server State:
Liked = false
```

This difference is temporary while the request is running.

After a successful request:

```text
Frontend State:
Liked = true

Server State:
Liked = true
```

After a failed request and rollback:

```text
Frontend State:
Liked = false

Server State:
Liked = false
```

The server remains the authoritative source of persisted application data.

Optimistic updates do not change that architectural principle.

# 🗁 Optimistic Updates with TanStack Query

TanStack Query provides mutation lifecycle callbacks that support optimistic updates.

The important mutation options include:

| Option | Responsibility |
| --- | --- |
| `mutationFn` | Performs the server mutation |
| `onMutate` | Runs before the mutation function |
| `onError` | Handles mutation failures |
| `onSuccess` | Handles successful mutations |
| `onSettled` | Runs after success or failure |

A common implementation follows this sequence:

```text
User Action
    |
    v
onMutate
    |
    v
Cancel Relevant Queries
    |
    v
Save Previous Cache
    |
    v
Update Cache Optimistically
    |
    v
mutationFn
    |
    v
Server Response
    |
    +----------------+
    |                |
    v                v
 Success           Error
    |                |
    v                v
onSuccess         onError
    |                |
    v                v
Update Cache     Restore Cache
    |                |
    +--------+-------+
             |
             v
         onSettled
             |
             v
      Invalidate Query
```

# 🗁 Implementing Optimistic Updates with useMutation

Consider a list of posts stored in the TanStack Query cache.

Define the post type:

```ts
interface Post {
  id: number;
  title: string;
  liked: boolean;
  likesCount: number;
}
```

Create the mutation service:

```ts
async function updatePostLike({
  postId,
  liked,
}: {
  postId: number;
  liked: boolean;
}) {
  const response = await fetch(
    `/api/posts/${postId}/like`,
    {
      method: "PATCH",
      headers: {
        "Content-Type": "application/json",
      },
      body: JSON.stringify({ liked }),
    },
  );

  if (!response.ok) {
    throw new Error("Unable to update post");
  }

  return response.json() as Promise<Post>;
}
```

Implement the mutation:

```tsx
import {
  useMutation,
  useQueryClient,
} from "@tanstack/react-query";

function useLikePost() {
  const queryClient = useQueryClient();

  return useMutation({
    mutationFn: updatePostLike,

    onMutate: async ({ postId, liked }) => {
      await queryClient.cancelQueries({
        queryKey: ["posts"],
      });

      const previousPosts =
        queryClient.getQueryData<Post[]>(["posts"]);

      queryClient.setQueryData<Post[]>(
        ["posts"],
        (oldPosts) =>
          oldPosts?.map((post) =>
            post.id === postId
              ? {
                  ...post,
                  liked,
                  likesCount:
                    post.likesCount + (liked ? 1 : -1),
                }
              : post,
          ),
      );

      return { previousPosts };
    },

    onError: (_error, _variables, context) => {
      if (context?.previousPosts) {
        queryClient.setQueryData(
          ["posts"],
          context.previousPosts,
        );
      }
    },

    onSettled: () => {
      queryClient.invalidateQueries({
        queryKey: ["posts"],
      });
    },
  });
}
```

This implementation demonstrates the standard cache-based optimistic update pattern.

The `onMutate` callback:

* Cancels relevant ongoing queries.
* Saves the previous cached data.
* Updates the cached post immediately.
* Returns the previous data as mutation context.

The `onError` callback restores the previous cache.

The `onSettled` callback invalidates the posts query so that the application can reconcile with the server.

# 🗁 Using the Optimistic Mutation in a Component

```tsx
function PostLikeButton({
  post,
}: {
  post: Post;
}) {
  const mutation = useLikePost();

  function handleLike() {
    mutation.mutate({
      postId: post.id,
      liked: !post.liked,
    });
  }

  return (
    <button
      onClick={handleLike}
      disabled={mutation.isPending}
    >
      {post.liked ? "Liked" : "Like"}
      {" "}
      ({post.likesCount})
    </button>
  );
}
```

This component triggers the mutation.

The cached post updates immediately, so components reading from the same query cache can display the optimistic result.

In a real application, avoid passing a potentially stale `post` object into the mutation handler when multiple components can update the same resource. Derive the next state from the latest authoritative cached value or use a server operation designed to be idempotent.

# 🗁 Understanding Query Cancellation

Before applying an optimistic update, it is often useful to cancel ongoing queries for the affected data.

```ts
await queryClient.cancelQueries({
  queryKey: ["posts"],
});
```

Why?

Consider:

```text
Query Starts
     |
     v
Old Server Data Being Retrieved
     |
     v
Optimistic Update Changes Cache
     |
     v
Old Query Completes
     |
     v
Cache Gets Replaced by Old Data
```

The previous query may overwrite the optimistic state.

Cancelling relevant queries reduces this risk.

The query function should consume TanStack Query's provided `AbortSignal` when the underlying request supports cancellation.

Example:

```ts
async function getPosts({
  signal,
}: {
  signal: AbortSignal;
}) {
  const response = await fetch("/api/posts", {
    signal,
  });

  if (!response.ok) {
    throw new Error("Unable to fetch posts");
  }

  return response.json();
}
```

# 🗁 Understanding Cache Snapshots

A cache snapshot is a copy of the data before an optimistic modification.

It allows the application to restore the previous cache if the operation fails.

Example:

```ts
const previousPosts =
  queryClient.getQueryData<Post[]>(["posts"]);
```

Then update the cache:

```ts
queryClient.setQueryData<Post[]>(
  ["posts"],
  (posts) =>
    posts?.map((post) =>
      post.id === updatedPost.id
        ? updatedPost
        : post,
    ),
);
```

If the request fails:

```ts
queryClient.setQueryData(
  ["posts"],
  previousPosts,
);
```

Always update cached objects immutably.

Do not modify existing cache objects directly.

# 🗁 Updating Multiple Queries

The same resource may appear in multiple cached queries.

For example, a post may exist in:

```text
["posts"]
["posts", "popular"]
["posts", "following"]
["posts", 101]
```

If a mutation changes that post, several cached views may become outdated.

There are two general strategies.

**Update every affected cache**

```ts
queryClient.setQueryData<Post[]>(
  ["posts", "popular"],
  (posts) =>
    posts?.map((post) =>
      post.id === updatedPost.id
        ? updatedPost
        : post,
    ),
);
```

**Invalidate related queries**

```ts
queryClient.invalidateQueries({
  queryKey: ["posts"],
});
```

Invalidation is often simpler when multiple views depend on the same resource.

However, updating the cache directly can provide a smoother experience when the affected data and update logic are predictable.

# 🗁 Optimistic Updates for Creating Records

Optimistic updates are not limited to modifying existing records.

They can also create temporary records before the server confirms their creation.

Consider a comment submission.

```tsx
interface Comment {
  id: number | string;
  text: string;
  pending?: boolean;
}
```

The application can immediately add a temporary comment:

```ts
const optimisticComment: Comment = {
  id: `temp-${crypto.randomUUID()}`,
  text: commentText,
  pending: true,
};

setComments((previous) => [
  optimisticComment,
  ...previous,
]);
```

Then send the request:

```ts
const savedComment = await createComment(commentText);
```

Replace the temporary comment with the server response:

```ts
setComments((previous) =>
  previous.map((comment) =>
    comment.id === optimisticComment.id
      ? savedComment
      : comment,
  ),
);
```

If the request fails, remove the temporary record:

```ts
setComments((previous) =>
  previous.filter(
    (comment) => comment.id !== optimisticComment.id,
  ),
);
```

Temporary identifiers should be unique and should never be confused with persistent server identifiers.

# 🗁 Optimistic Updates for Deleting Records

Deleting records can also use optimistic updates.

The record disappears immediately, even though the server request is still running.

```tsx
async function deletePost(postId: number) {
  const previousPosts = posts;

  setPosts((current) =>
    current.filter((post) => post.id !== postId),
  );

  try {
    await deletePostRequest(postId);
  } catch {
    setPosts(previousPosts);
  }
}
```

This implementation provides immediate feedback.

However, it can create problems when multiple deletions occur concurrently because restoring an entire previous array may overwrite newer changes.

A more robust approach stores the removed record and its original position, then restores only that record if the deletion fails.

# 🗁 Optimistic Updates and Idempotency

An operation is idempotent when repeating it produces the same intended result as performing it once.

For example:

```http
PUT /api/users/10/favorite
```

Setting a favorite state to `true` can be designed to be idempotent.

Repeating the same request should not increase a counter repeatedly.

By contrast, an operation such as:

```http
POST /api/posts/10/toggle-like
```

may be dangerous if retries cause the state to toggle multiple times.

A safer API design often expresses the desired final state:

```json
{
  "liked": true
}
```

The backend can then persist that state rather than blindly toggling it.

Idempotency is particularly important when requests are retried or when multiple clients can update the same resource.

# 🗁 Handling Server Conflicts

An optimistic update can fail because another user or process modified the same resource.

For example:

```text
Frontend Reads:
Available Stock = 1

User Adds Item to Cart

Another User Purchases:
Available Stock = 1

Frontend Optimistically Displays:
Item Added

Server Rejects:
Out of Stock
```

The application must reconcile the optimistic state with the server's authoritative result.

Useful backend mechanisms include:

* Resource version numbers.
* Conditional requests with ETags.
* Optimistic concurrency control.
* Database transactions.
* Conflict responses such as HTTP 409.

The frontend should display a meaningful result rather than silently preserving an invalid optimistic state.

# 🗁 Optimistic Updates and Network Failures

Network requests can fail for several reasons:

* Network disconnection.
* Request timeout.
* Server errors.
* Authentication expiration.
* Authorization failures.
* Validation errors.
* Concurrent modifications.

A robust optimistic update implementation should distinguish between failure types where possible.

For example:

```ts
try {
  await updateProfile(data);
} catch (error) {
  if (
    error instanceof Error &&
    error.message === "Validation failed"
  ) {
    // Display validation feedback.
  } else {
    // Restore the previous state and show an error.
  }
}
```

The rollback strategy should match the operation.

For a failed favorite action, restore the previous favorite state.

For a failed payment, never leave the interface presenting an unconfirmed payment as completed.

# 🗁 Optimistic Updates and Server State Architecture

Optimistic updates are especially useful when server state is managed through a dedicated data-fetching library.

A typical architecture looks like:

```text
React Component
      |
      v
Mutation Hook
      |
      v
Optimistic Cache Update
      |
      v
API Service
      |
      v
Backend
      |
      v
Database
```

The responsibilities are separated:

* React components handle user interactions.
* Mutation hooks coordinate optimistic behavior.
* The query cache stores client-side server-state representations.
* API services communicate with the backend.
* The backend validates and persists changes.

This separation improves reuse and makes optimistic behavior easier to test.

# 🗁 When Not to Use Optimistic Updates

Optimistic updates are not appropriate for every operation.

Avoid or carefully limit them when:

* Failure is relatively common.
* The operation is irreversible.
* The operation has financial consequences.
* The backend must validate complex business rules.
* The operation depends on multiple external systems.
* Temporary inconsistency could mislead users.
* Concurrent modifications are difficult to reconcile.

For example, a payment interface should distinguish between payment submission and confirmed payment completion.

The frontend can show immediate feedback that a payment is being processed without optimistically presenting it as successfully completed.

# 🗁 Common Optimistic Update Mistakes

**Updating the interface without saving the previous state**

Without a snapshot, rollback becomes difficult.

**Restoring stale snapshots**

A failed earlier mutation can overwrite newer successful changes.

**Ignoring concurrent requests**

Multiple mutations can finish in an unexpected order.

**Mutating cached objects directly**

Direct mutation can cause unpredictable UI updates.

**Not cancelling relevant queries**

An older query response may overwrite optimistic data.

**Ignoring server responses**

The server may return normalized or corrected values.

**Invalidating unrelated queries**

Excessive invalidation can create unnecessary network traffic.

**Assuming every mutation will succeed**

Optimistic behavior must include failure handling.

**Using toggle APIs without considering retries**

Repeated requests can produce unintended state changes.

**Applying optimistic updates to high-risk operations**

Some actions should wait for authoritative confirmation.

# 🗁 Best Practices

* Use optimistic updates for predictable, low-risk interactions.
* Capture previous state before modifying it.
* Update the interface immediately.
* Roll back failed operations.
* Use immutable state and cache updates.
* Cancel relevant ongoing queries before modifying cached data.
* Reconcile with the server response.
* Invalidate affected queries when necessary.
* Handle concurrent mutations carefully.
* Prefer idempotent API operations.
* Use temporary identifiers for optimistic record creation.
* Keep optimistic state separate from confirmed business outcomes.
* Provide clear error and retry behavior.
* Avoid optimistic confirmation for payments and other high-impact operations.
* Test success, failure, retry, and concurrency scenarios.

# 🗁 Practical Exercises

**Exercise: Build an optimistic Like button**

Create a Like button that:

* Updates immediately.
* Increments or decrements the count.
* Sends a PATCH request.
* Rolls back on failure.

**Exercise: Implement optimistic favorites**

Create a product listing with favorite controls.

Update the interface immediately and restore the previous state when the API fails.

**Exercise: Implement optimistic comments**

Add a comment immediately using a temporary ID.

Replace it with the server response after successful creation.

**Exercise: Implement optimistic deletion**

Remove a record immediately and restore it if the server rejects the operation.

**Exercise: Integrate TanStack Query**

Use:

* `useMutation`.
* `onMutate`.
* `onError`.
* `onSuccess`.
* `onSettled`.
* `getQueryData`.
* `setQueryData`.
* `invalidateQueries`.

**Exercise: Handle concurrent mutations**

Simulate two overlapping updates and verify that an older failed request cannot overwrite a newer successful result.

**Exercise: Simulate network failures**

Introduce delayed responses, rejected requests, and server errors.

Verify that the interface remains consistent.

**Exercise: Design a mutation architecture**

Separate React components, mutation hooks, query-cache operations, and API services.

# 🗁 Key Takeaways

* Optimistic updates modify the interface before server confirmation.
* They improve perceived responsiveness.
* The previous state must be captured to support rollback.
* Failed operations should restore or reconcile the affected data.
* Concurrent mutations introduce additional consistency challenges.
* The server remains the authoritative source of persisted data.
* TanStack Query supports optimistic updates through mutation lifecycle callbacks.
* Query cancellation helps prevent outdated responses from overwriting optimistic changes.
* Cache updates should be immutable.
* Idempotent API operations make retries safer.
* Optimistic updates are suitable for predictable interactions such as likes, favorites, and simple edits.
* High-impact operations should communicate processing and confirmation separately.
