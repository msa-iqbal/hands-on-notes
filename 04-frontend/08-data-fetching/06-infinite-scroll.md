# Infinite Scroll

Infinite scrolling is a frontend interaction pattern that automatically loads additional content as the user approaches the bottom of a page or scrollable container.

Instead of requiring users to click pagination buttons, the application continuously retrieves and displays more records as needed.

It is commonly used in:

* Social media feeds.
* News feeds.
* Product catalogs.
* Image galleries.
* Activity timelines.
* Chat applications.
* Search results.
* Video platforms.

Infinite scrolling is particularly useful when users consume content sequentially rather than navigating directly to a specific page.

# 🗁 Understanding Infinite Scroll

Consider a social media feed containing thousands of posts.

Loading every post immediately would be inefficient. Instead, the application initially loads a small batch.

```text
Initial Page Load
       |
       v
  Load 10 Posts
       |
       v
  User Scrolls
       |
       v
  Near Bottom?
       |
       v
      Yes
       |
       v
  Load Next 10 Posts
       |
       v
  Append New Posts
       |
       v
  Continue Scrolling
```

The process continues until no additional content is available.

Unlike traditional pagination, users do not explicitly select page numbers.

# 🗁 Infinite Scroll vs Pagination

Both approaches retrieve large datasets in smaller portions, but their interaction patterns differ.

| Feature | Pagination | Infinite Scroll |
| --- | --- | --- |
| Navigation | Explicit page selection | Continuous scrolling |
| User interaction | Click page controls | Scroll |
| Content loading | Usually on page change | Near scroll threshold |
| Direct page access | Straightforward | Requires additional URL/state handling |
| Footer accessibility | Usually predictable | Can be difficult |
| Content discovery | Structured navigation | Continuous exploration |
| Typical use | Admin tables and search results | Feeds and galleries |

**Use pagination when:**

* Users need to access specific pages.
* Data is presented in tables.
* Users compare records across pages.
* Direct page navigation is important.
* The dataset has a meaningful total count.

**Use infinite scrolling when:**

* Content is consumed sequentially.
* Users naturally explore more content.
* The exact position is less important than continuous discovery.
* The interface benefits from uninterrupted browsing.

Infinite scrolling is not automatically better than pagination. The appropriate choice depends on the product's interaction requirements.

# 🗁 Understanding the Loading Trigger

Infinite scrolling needs a mechanism to determine when more content should be loaded.

There are several approaches:

* Scroll event listeners.
* Intersection Observer.
* Virtualization libraries with end-of-list callbacks.

The Intersection Observer API is generally a good choice for detecting when an element enters the viewport.

Instead of continuously calculating scroll positions, the browser observes a target element and reports when its visibility changes.

# 🗁 Understanding Intersection Observer

The Intersection Observer API asynchronously observes the intersection between a target element and its containing viewport or ancestor.

Basic example:

```ts
const observer = new IntersectionObserver(
  (entries) => {
    entries.forEach((entry) => {
      if (entry.isIntersecting) {
        console.log("Target is visible");
      }
    });
  },
);

const target = document.querySelector("#sentinel");

if (target) {
  observer.observe(target);
}
```

The observer callback executes when the target's intersection state changes.

Important configuration options include:

| Option | Description |
| --- | --- |
| `root` | The viewport or ancestor element used as the observation root |
| `rootMargin` | Margin around the root used to expand or shrink its observation area |
| `threshold` | Percentage of target visibility required to trigger an observation |

For infinite scrolling, `rootMargin` can trigger loading before the user reaches the exact bottom.

Example:

```ts
const observer = new IntersectionObserver(
  callback,
  {
    root: null,
    rootMargin: "200px",
    threshold: 0,
  },
);
```

With a positive bottom margin, the sentinel can intersect the expanded observation area before becoming visible inside the actual viewport.

This provides time for the next request to complete.

# 🗁 Understanding the Sentinel Element

A sentinel is a small element placed after the content list.

The observer watches this element.

```tsx
function Feed() {
  return (
    <div>
      <article>Post 1</article>
      <article>Post 2</article>
      <article>Post 3</article>

      <div id="sentinel" />
    </div>
  );
}
```

When the sentinel approaches the viewport, the application requests another batch of records.

The sentinel is not part of the actual dataset. It is simply a trigger for loading more content.

# 🗁 Building an Infinite Scroll Hook

A custom React hook can encapsulate Intersection Observer behavior.

```tsx
import {
  useEffect,
  useRef,
} from "react";

interface InfiniteScrollOptions {
  enabled: boolean;
  onLoadMore: () => void;
  root?: Element | null;
  rootMargin?: string;
}

function useInfiniteScroll({
  enabled,
  onLoadMore,
  root = null,
  rootMargin = "200px",
}: InfiniteScrollOptions) {
  const targetRef = useRef<HTMLDivElement | null>(null);

  const callbackRef = useRef(onLoadMore);

  useEffect(() => {
    callbackRef.current = onLoadMore;
  }, [onLoadMore]);

  useEffect(() => {
    const target = targetRef.current;

    if (!target || !enabled) {
      return;
    }

    const observer = new IntersectionObserver(
      (entries) => {
        const entry = entries[0];

        if (entry?.isIntersecting) {
          callbackRef.current();
        }
      },
      {
        root,
        rootMargin,
        threshold: 0,
      },
    );

    observer.observe(target);

    return () => {
      observer.disconnect();
    };
  }, [enabled, root, rootMargin]);

  return targetRef;
}
```

This hook:

* Creates an observer when loading is enabled.
* Observes the sentinel element.
* Calls the latest `onLoadMore` callback.
* Disconnects the observer during cleanup.
* Avoids repeatedly recreating the observer when the callback changes.

The callback ref keeps the observer connected to the latest callback without requiring the observer effect to be recreated for every callback identity change.

# 🗁 Implementing Basic Infinite Scroll

Now use the custom hook inside a feed component.

```tsx
import { useEffect, useState } from "react";

interface Post {
  id: number;
  title: string;
}

interface PostsResponse {
  data: Post[];
  nextPage: number | null;
  hasNextPage: boolean;
}

async function getPosts(
  page: number,
): Promise<PostsResponse> {
  const response = await fetch(
    `/api/posts?page=${page}&limit=10`,
  );

  if (!response.ok) {
    throw new Error("Unable to load posts");
  }

  return response.json();
}

function InfiniteFeed() {
  const [posts, setPosts] = useState<Post[]>([]);
  const [page, setPage] = useState(1);

  const [hasNextPage, setHasNextPage] = useState(true);
  const [isLoading, setIsLoading] = useState(false);
  const [error, setError] = useState<string | null>(null);

  async function loadMore() {
    if (isLoading || !hasNextPage) {
      return;
    }

    setIsLoading(true);
    setError(null);

    try {
      const result = await getPosts(page);

      setPosts((previous) => [
        ...previous,
        ...result.data,
      ]);

      setPage(result.nextPage ?? page + 1);
      setHasNextPage(result.hasNextPage);
    } catch (error) {
      setError(
        error instanceof Error
          ? error.message
          : "Unexpected error",
      );
    } finally {
      setIsLoading(false);
    }
  }

  const sentinelRef = useInfiniteScroll({
    enabled: hasNextPage && !isLoading,
    onLoadMore: loadMore,
  });

  useEffect(() => {
    loadMore();
  }, []);

  return (
    <div>
      {posts.map((post) => (
        <article key={post.id}>
          <h3>{post.title}</h3>
        </article>
      ))}

      {error && (
        <div role="alert">
          <p>{error}</p>

          <button onClick={loadMore}>
            Retry
          </button>
        </div>
      )}

      {isLoading && <p>Loading more posts...</p>}

      {!hasNextPage && (
        <p>You have reached the end.</p>
      )}

      <div ref={sentinelRef} aria-hidden="true" />
    </div>
  );
}
```

This demonstrates the basic structure, but a production implementation needs stronger request coordination.

For example, multiple observer notifications can occur close together before React commits a loading-state update. A synchronous request lock or a server-state library can help prevent duplicate requests.

Also, the initial request should be coordinated carefully with the observer so that the same page is not requested twice.

# 🗁 Understanding Duplicate Request Problems

Intersection Observer may invoke its callback multiple times while the sentinel remains inside the observation area.

Without proper protection, the application might request the same page several times.

Consider:

```text
Observer Callback
       |
       v
  Request Page 2
       |
       v
  Callback Runs Again
       |
       v
  Request Page 2 Again
```

Possible consequences:

* Duplicate records.
* Unnecessary network traffic.
* Out-of-order responses.
* Incorrect page state.
* Increased backend load.

A loading-state check helps, but React state updates are not synchronous locks.

A ref can provide immediate request protection.

```tsx
const loadingRef = useRef(false);

async function loadMore() {
  if (loadingRef.current || !hasNextPage) {
    return;
  }

  loadingRef.current = true;

  setIsLoading(true);

  try {
    const result = await getPosts(page);

    setPosts((previous) => [
      ...previous,
      ...result.data,
    ]);

    setPage(result.nextPage ?? page + 1);
    setHasNextPage(result.hasNextPage);
  } catch (error) {
    setError(
      error instanceof Error
        ? error.message
        : "Unable to load posts",
    );
  } finally {
    loadingRef.current = false;
    setIsLoading(false);
  }
}
```

The ref changes immediately and prevents another callback from starting the same request while the current request is running.

For complex implementations, use a data-fetching library that already handles pagination state and concurrent requests.

# 🗁 Cursor-Based Infinite Scrolling

Infinite scrolling works particularly well with cursor-based pagination.

Instead of maintaining a numeric page, the frontend maintains a cursor returned by the backend.

Example API response:

```json
{
  "data": [
    {
      "id": 101,
      "title": "Understanding React"
    },
    {
      "id": 102,
      "title": "Advanced TypeScript"
    }
  ],
  "nextCursor": "cursor_102",
  "hasNextPage": true
}
```

The next request uses the returned cursor:

```http
GET /api/posts?limit=10&cursor=cursor_102
```

The process continues until the backend returns:

```json
{
  "data": [],
  "nextCursor": null,
  "hasNextPage": false
}
```

This approach avoids depending on numeric page positions and is often preferable for continuously changing feeds.

# 🗁 Infinite Scrolling with TanStack Query

TanStack Query provides `useInfiniteQuery` specifically for managing paginated data that grows over time.

It handles:

* Page parameter management.
* Fetching additional pages.
* Loading states.
* Error states.
* Query caching.
* Request coordination.
* Refetching.
* Next-page availability.

The basic structure uses three important options:

| Option | Purpose |
| --- | --- |
| `initialPageParam` | Initial page parameter |
| `getNextPageParam` | Determines the parameter for the next request |
| `queryFn` | Fetches the requested page |

Example API service:

```ts
interface Post {
  id: number;
  title: string;
}

interface PostsResponse {
  data: Post[];
  nextCursor: string | null;
  hasNextPage: boolean;
}

async function getPostsByCursor(
  cursor: string | null,
): Promise<PostsResponse> {
  const params = new URLSearchParams({
    limit: "10",
  });

  if (cursor) {
    params.set("cursor", cursor);
  }

  const response = await fetch(
    `/api/posts?${params}`,
  );

  if (!response.ok) {
    throw new Error("Unable to fetch posts");
  }

  return response.json();
}
```

Implement the query:

```tsx
import { useInfiniteQuery } from "@tanstack/react-query";

function PostsFeed() {
  const query = useInfiniteQuery({
    queryKey: ["posts"],

    queryFn: ({ pageParam }) =>
      getPostsByCursor(pageParam),

    initialPageParam: null as string | null,

    getNextPageParam: (lastPage) =>
      lastPage.hasNextPage
        ? lastPage.nextCursor
        : undefined,
  });

  const posts =
    query.data?.pages.flatMap((page) => page.data) ?? [];

  return (
    <div>
      {posts.map((post) => (
        <article key={post.id}>
          <h3>{post.title}</h3>
        </article>
      ))}

      {query.isPending && (
        <p>Loading posts...</p>
      )}

      {query.isError && (
        <p role="alert">
          {query.error.message}
        </p>
      )}

      {query.hasNextPage && (
        <button
          disabled={query.isFetchingNextPage}
          onClick={() => query.fetchNextPage()}
        >
          {query.isFetchingNextPage
            ? "Loading..."
            : "Load more"}
        </button>
      )}

      {!query.hasNextPage && query.data && (
        <p>No more posts.</p>
      )}
    </div>
  );
}
```

Notice that the returned data contains a `pages` array.

Each element represents one successfully fetched page.

The `flatMap()` method combines those individual page arrays into one list for rendering.

# 🗁 Connecting Intersection Observer with TanStack Query

The final step is to replace the manual button interaction with automatic loading.

```tsx
import { useInfiniteQuery } from "@tanstack/react-query";
import { useInfiniteScroll } from "./use-infinite-scroll";

function InfinitePosts() {
  const query = useInfiniteQuery({
    queryKey: ["posts"],

    queryFn: ({ pageParam }) =>
      getPostsByCursor(pageParam),

    initialPageParam: null as string | null,

    getNextPageParam: (lastPage) =>
      lastPage.hasNextPage
        ? lastPage.nextCursor
        : undefined,
  });

  const posts =
    query.data?.pages.flatMap((page) => page.data) ?? [];

  const sentinelRef = useInfiniteScroll({
    enabled:
      query.hasNextPage &&
      !query.isFetchingNextPage,

    onLoadMore: () => {
      void query.fetchNextPage();
    },
  });

  if (query.isPending) {
    return <p>Loading posts...</p>;
  }

  if (query.isError) {
    return (
      <div>
        <p role="alert">
          Unable to load posts.
        </p>

        <button onClick={() => query.refetch()}>
          Retry
        </button>
      </div>
    );
  }

  return (
    <div>
      {posts.map((post) => (
        <article key={post.id}>
          <h3>{post.title}</h3>
        </article>
      ))}

      {query.isFetchingNextPage && (
        <p>Loading more posts...</p>
      )}

      {query.isFetchNextPageError && (
        <button
          onClick={() => query.fetchNextPage()}
        >
          Retry loading more
        </button>
      )}

      {query.hasNextPage ? (
        <div
          ref={sentinelRef}
          aria-hidden="true"
        />
      ) : (
        <p>You have reached the end.</p>
      )}
    </div>
  );
}
```

The `isFetchingNextPage` condition prevents the observer from repeatedly requesting additional pages while another page request is running.

Keeping a visible retry control is useful because an observer-based request may fail after the user has already passed the loading area.

For a production feed, also consider how to handle the case where the sentinel remains visible after a page loads. If the content does not fill the viewport, the observer may immediately trigger another request. This can be useful for filling the screen, but it should be bounded or otherwise controlled.

# 🗁 Understanding Data Accumulation

Infinite scrolling usually appends newly retrieved records to existing records.

```ts
setPosts((previous) => [
  ...previous,
  ...newPosts,
]);
```

The functional state update ensures the operation uses the latest state value.

However, duplicate records can still occur if the backend returns overlapping pages or requests are retried incorrectly.

One way to deduplicate records is by using their unique IDs.

```ts
function mergeUniquePosts(
  existing: Post[],
  incoming: Post[],
): Post[] {
  const posts = new Map<number, Post>();

  for (const post of existing) {
    posts.set(post.id, post);
  }

  for (const post of incoming) {
    posts.set(post.id, post);
  }

  return [...posts.values()];
}
```

Usage:

```ts
setPosts((previous) =>
  mergeUniquePosts(previous, newPosts),
);
```

This preserves one record per ID.

For feeds with mutable content, consider whether newer versions of duplicate records should replace older versions.

# 🗁 Preserving Scroll Position

Infinite scrolling generally keeps existing content in the DOM, so users can continue scrolling naturally.

However, scroll position can change unexpectedly when:

* Records are inserted before existing content.
* Images load and change element dimensions.
* Content is removed.
* The feed is restored after navigation.
* A virtualized list recalculates item sizes.

Useful techniques include:

* Reserving image dimensions with width, height, or aspect ratio.
* Avoiding unnecessary replacement of the entire list.
* Using stable React keys.
* Restoring scroll position when returning to a feed.
* Using virtualization for very large collections.

Stable keys are especially important:

```tsx
{posts.map((post) => (
  <PostCard key={post.id} post={post} />
))}
```

Avoid array indexes as keys when records are inserted, removed, or reordered.

# 🗁 Infinite Scroll and URL Synchronization

Infinite scrolling introduces a navigation problem: the user may have loaded several batches, but the URL still looks like the initial page.

This makes bookmarking, sharing, and browser history more complicated.

Possible strategies include:

**Store a cursor in the URL**

```text
/feed?cursor=cursor_102
```

**Store the selected content identifier**

```text
/feed?post=102
```

**Use route-based content positions**

```text
/feed/posts/102
```

**Restore scroll position**

Save the current position and loaded data when navigating away, then restore them when returning.

The appropriate strategy depends on whether the application needs shareable positions, browser history support, or simple feed continuity.

# 🗁 Infinite Scroll with Search and Filters

Search and filtering must work with the currently loaded dataset.

Suppose the request is:

```text
/api/posts?category=technology&search=react&cursor=cursor_102
```

When search or filter criteria change, the old cursor should not be reused.

The application should start a new pagination sequence.

With TanStack Query, include relevant filters in the query key:

```tsx
const query = useInfiniteQuery({
  queryKey: ["posts", category, search],

  queryFn: ({ pageParam }) =>
    getFilteredPosts({
      category,
      search,
      cursor: pageParam,
    }),

  initialPageParam: null as string | null,

  getNextPageParam: (lastPage) =>
    lastPage.hasNextPage
      ? lastPage.nextCursor
      : undefined,
});
```

Changing the category or search term creates a different query identity.

This prevents pages from unrelated result sets from being combined.

# 🗁 Understanding Virtualization

Infinite scrolling reduces the amount of data initially requested, but it does not automatically limit the number of DOM elements.

Consider a user who scrolls through 1,000 posts.

If every loaded post remains mounted, the browser may eventually have to manage thousands of elements.

Virtualization solves this problem by rendering only the items currently visible, plus a small buffer.

Conceptually:

```text
Loaded Items: 1,000

DOM:
+-------------------------+
| Visible Item 100        |
| Visible Item 101        |
| Visible Item 102        |
| Visible Item 103        |
| Visible Item 104        |
+-------------------------+

Other items remain in the data collection
but are not all mounted in the DOM.
```

Popular libraries include:

* TanStack Virtual.
* react-window.
* react-virtuoso.

Virtualization and infinite scrolling solve different problems:

| Technique | Main responsibility |
| --- | --- |
| Infinite scrolling | Retrieve additional data |
| Virtualization | Limit rendered DOM elements |
| Pagination | Divide data into navigable pages |

They can be combined for large feeds.

# 🗁 Infinite Scroll in a Nested Container

Infinite scrolling does not have to observe the browser viewport.

An application may have an independently scrollable container.

```tsx
function ScrollContainer() {
  return (
    <div
      className="h-96 overflow-y-auto"
      id="feed-container"
    >
      <article>Post 1</article>
      <article>Post 2</article>
      <div id="sentinel" />
    </div>
  );
}
```

In this situation, set the observer's `root` to the scrollable container.

```ts
const container = document.querySelector(
  "#feed-container",
);

const observer = new IntersectionObserver(
  callback,
  {
    root: container,
    rootMargin: "150px",
    threshold: 0,
  },
);
```

The sentinel is now observed relative to the container rather than the browser viewport.

# 🗁 Handling Loading and Error States

A production infinite-scroll implementation should distinguish between different loading situations.

| State | Expected behavior |
| --- | --- |
| Initial loading | Show the initial loading interface |
| Initial error | Display an error with retry |
| Loading next page | Show a loading indicator near the bottom |
| Next-page error | Keep existing content and provide retry |
| No more pages | Display an end-of-feed message |
| Empty dataset | Display an appropriate empty state |

Do not replace the entire feed with a loading screen whenever the next page is requested.

Preserving existing content makes the experience more stable.

# 🗁 Accessibility Considerations

Infinite scrolling can create accessibility challenges because content is inserted dynamically.

Important practices:

* Keep all interactive content keyboard accessible.
* Provide a visible loading indicator.
* Announce meaningful content updates using an appropriate live region.
* Avoid moving keyboard focus automatically when new records load.
* Provide a manual Load More button as an alternative to automatic loading.
* Ensure users can reach the footer.
* Use semantic elements for articles and navigation.
* Preserve a logical reading order.

A manual loading control is particularly useful when automatic loading is unsuitable for certain users or browsing environments.

# 🗁 Common Infinite Scroll Mistakes

**Not preventing duplicate requests**

Repeated observer callbacks can trigger overlapping requests.

**Not disconnecting observers**

Observers should be cleaned up when the component unmounts or observation is no longer required.

**Loading too early**

An excessively large `rootMargin` can download unnecessary content.

**Loading too late**

A small or zero margin may cause visible pauses while users wait for new records.

**Ignoring request failures**

Users need a way to retry loading the next batch.

**Appending duplicate records**

Use stable identifiers and ensure the backend returns consistent page boundaries.

**Keeping unlimited records mounted**

Large feeds may require virtualization.

**Reusing old cursors after filtering**

Changing the query criteria should start a new pagination sequence.

**Ignoring navigation history**

Users may lose their place when navigating away from the feed.

**Making automatic loading the only option**

A manual Load More control provides a useful alternative.

# 🗁 Best Practices

* Prefer Intersection Observer over continuously processing scroll events.
* Use a sentinel element to trigger loading.
* Choose an appropriate `rootMargin` based on content size and network behavior.
* Prevent duplicate requests.
* Clean up observers properly.
* Prefer cursor-based pagination for continuously changing feeds.
* Use TanStack Query's `useInfiniteQuery` for complex server-state management.
* Include search and filter criteria in query keys.
* Reset pagination when query criteria change.
* Keep existing content visible during subsequent requests.
* Handle initial errors and next-page errors separately.
* Deduplicate records when necessary.
* Use stable React keys.
* Combine infinite scrolling with virtualization for large collections.
* Provide a manual loading alternative.
* Consider scroll restoration and URL synchronization.

# 🗁 Practical Exercises

**Exercise: Build a basic infinite feed**

Create a feed containing 100 posts.

Implement:

* Initial loading.
* A sentinel element.
* Intersection Observer.
* Automatic loading.
* An end-of-feed message.

**Exercise: Create a reusable infinite-scroll hook**

Build a custom hook that accepts:

* `enabled`
* `onLoadMore`
* `root`
* `rootMargin`

Add proper observer cleanup.

**Exercise: Implement cursor-based loading**

Create an API that returns:

* Records.
* `nextCursor`.
* `hasNextPage`.

Use the cursor to retrieve subsequent batches.

**Exercise: Integrate TanStack Query**

Implement infinite scrolling using:

* `useInfiniteQuery`.
* `initialPageParam`.
* `getNextPageParam`.
* `fetchNextPage`.
* `isFetchingNextPage`.

**Exercise: Handle duplicate requests**

Use a request lock or TanStack Query to prevent multiple requests for the same page.

**Exercise: Add search and filtering**

Build a feed with category filters and a search field.

Ensure that changing filters resets the pagination sequence.

**Exercise: Add virtualization**

Use TanStack Virtual or another virtualization library to render only visible records.

**Exercise: Implement scroll restoration**

Navigate away from a feed and return without losing the user's previous position.

# 🗁 Key Takeaways

* Infinite scrolling automatically retrieves additional content as users scroll.
* Intersection Observer provides an efficient way to detect when more content should load.
* A sentinel element acts as the loading trigger.
* Cursor-based pagination is particularly suitable for continuously growing feeds.
* TanStack Query's `useInfiniteQuery` manages paginated server state.
* `getNextPageParam` determines how the next batch is retrieved.
* Duplicate requests and duplicate records must be handled carefully.
* Infinite scrolling does not automatically reduce DOM size.
* Virtualization limits the number of rendered elements.
* Search and filter changes should start a new pagination sequence.
* Loading, error, empty, and end-of-feed states are essential.
* Accessibility requires predictable navigation and a manual loading alternative.
