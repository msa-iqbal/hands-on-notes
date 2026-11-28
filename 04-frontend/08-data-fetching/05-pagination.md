# Pagination

Pagination is a technique for dividing a large collection of data into smaller, manageable portions called pages.

Frontend applications frequently display datasets containing hundreds, thousands, or even millions of records. Loading and rendering every record at once can consume excessive memory, increase network traffic, slow down rendering, and create a poor user experience.

Pagination solves this problem by retrieving and displaying a limited number of records at a time.

It is commonly used in:

* Product listings.
* User management dashboards.
* Admin panels.
* Transaction histories.
* Search results.
* Blog archives.
* Order management systems.
* Analytics tables.

Understanding pagination requires knowledge of page state, API parameters, server-side pagination, client-side pagination, navigation, and data consistency.

# 🗁 Understanding Pagination

Consider an API that contains 1,000 users.

Displaying all 1,000 users at once may be unnecessary. Instead, the application can display 20 users per page.

```text
Total Users: 1,000
Page Size: 20

Page 1: Users 1–20
Page 2: Users 21–40
Page 3: Users 41–60
...
Page 50: Users 981–1000
```

The user navigates between pages to access the complete dataset.

A typical pagination interface looks like this:

```text
+--------------------------------------+
|             Users                    |
+--------------------------------------+
| ID  | Name       | Email              |
|-----|------------|--------------------|
| 1   | Alice      | alice@example.com  |
| 2   | Bob        | bob@example.com    |
| 3   | Charlie    | charlie@example.com|
| ... | ...        | ...                |
+--------------------------------------+

       < Previous  1  2  3  4  5  Next >

             Page 1 of 50
```

# 🗁 Understanding Pagination Terminology

| Term | Meaning |
| --- | --- |
| Page | A specific portion of a dataset |
| Page size | Number of records displayed per page |
| Current page | Currently selected page |
| Total items | Total number of records |
| Total pages | Number of available pages |
| Offset | Number of records skipped before retrieving results |
| Limit | Maximum number of records returned |
| Cursor | A reference used to retrieve the next portion of data |
| Next page | The page following the current page |
| Previous page | The page preceding the current page |

These concepts are important when designing pagination interfaces and API contracts.

# 🗁 Understanding Pagination Types

There are several pagination strategies.

**Offset-based pagination**

Uses an offset and a limit to determine which records should be returned.

**Page-based pagination**

Uses a page number and page size.

**Cursor-based pagination**

Uses a cursor that identifies where the next portion of data should begin.

**Keyset pagination**

Uses an ordered field or combination of fields to retrieve records after a specific position.

Each strategy has different performance and usability characteristics.

# 🗁 Client-Side Pagination

Client-side pagination retrieves the complete dataset first and divides it into pages inside the browser.

Example dataset:

```ts
interface User {
  id: number;
  name: string;
  email: string;
}

const users: User[] = [
  { id: 1, name: "Alice", email: "alice@example.com" },
  { id: 2, name: "Bob", email: "bob@example.com" },
  { id: 3, name: "Charlie", email: "charlie@example.com" },
  { id: 4, name: "David", email: "david@example.com" },
  { id: 5, name: "Emma", email: "emma@example.com" },
  { id: 6, name: "Frank", email: "frank@example.com" },
  { id: 7, name: "Grace", email: "grace@example.com" },
  { id: 8, name: "Henry", email: "henry@example.com" },
];
```

Suppose we want to display three users per page.

```ts
const pageSize = 3;
const currentPage = 1;

const startIndex = (currentPage - 1) * pageSize;

const currentUsers = users.slice(
  startIndex,
  startIndex + pageSize,
);
```

The result contains:

```ts
[
  { id: 1, name: "Alice", email: "alice@example.com" },
  { id: 2, name: "Bob", email: "bob@example.com" },
  { id: 3, name: "Charlie", email: "charlie@example.com" },
]
```

The calculation determines which records belong to the selected page.

# 🗁 Understanding the Pagination Formula

The starting index is calculated using:

\[
startIndex = (currentPage - 1) \times pageSize
\]

The ending index is:

\[
endIndex = startIndex + pageSize
\]

The number of pages is:

\[
totalPages = \left\lceil \frac{totalItems}{pageSize} \right\rceil
\]

For example:

```ts
const totalItems = 100;
const pageSize = 10;

const totalPages = Math.ceil(totalItems / pageSize);

console.log(totalPages); // 10
```

The number of records on a particular page can be calculated as:

\[
itemsOnPage = \min(pageSize,\ totalItems - startIndex)
\]

For the final page, the number of records may be smaller than the configured page size.

# 🗁 Building a Pagination Utility

Instead of implementing pagination calculations repeatedly, create a reusable utility.

```ts
interface PaginationResult<T> {
  data: T[];
  currentPage: number;
  pageSize: number;
  totalItems: number;
  totalPages: number;
  hasPreviousPage: boolean;
  hasNextPage: boolean;
}

function paginate<T>(
  items: T[],
  currentPage: number,
  pageSize: number,
): PaginationResult<T> {
  if (!Number.isInteger(currentPage) || currentPage < 1) {
    throw new Error("Current page must be a positive integer");
  }

  if (!Number.isInteger(pageSize) || pageSize < 1) {
    throw new Error("Page size must be a positive integer");
  }

  const totalItems = items.length;

  const totalPages = Math.ceil(totalItems / pageSize);

  const safePage = Math.max(
    1,
    Math.min(currentPage, totalPages || 1),
  );

  const startIndex = (safePage - 1) * pageSize;

  const data = items.slice(
    startIndex,
    startIndex + pageSize,
  );

  return {
    data,
    currentPage: safePage,
    pageSize,
    totalItems,
    totalPages,
    hasPreviousPage: safePage > 1,
    hasNextPage: safePage < totalPages,
  };
}
```

Usage:

```ts
const result = paginate(users, 1, 3);

console.log(result.data);
console.log(result.totalPages);
console.log(result.hasNextPage);
```

This utility can be reused for client-side pagination across different datasets.

# 🗁 Implementing Pagination in React

React state can control the currently selected page.

```tsx
import { useState } from "react";

interface User {
  id: number;
  name: string;
}

interface Props {
  users: User[];
}

function UserPagination({ users }: Props) {
  const [currentPage, setCurrentPage] = useState(1);

  const pageSize = 5;

  const totalPages = Math.ceil(users.length / pageSize);

  const startIndex = (currentPage - 1) * pageSize;

  const currentUsers = users.slice(
    startIndex,
    startIndex + pageSize,
  );

  return (
    <div>
      <ul>
        {currentUsers.map((user) => (
          <li key={user.id}>{user.name}</li>
        ))}
      </ul>

      <div>
        <button
          disabled={currentPage === 1}
          onClick={() => {
            setCurrentPage((page) => page - 1);
          }}
        >
          Previous
        </button>

        <span>
          Page {currentPage} of {totalPages}
        </span>

        <button
          disabled={currentPage >= totalPages}
          onClick={() => {
            setCurrentPage((page) => page + 1);
          }}
        >
          Next
        </button>
      </div>
    </div>
  );
}
```

This example demonstrates the basic pagination interaction.

A production implementation should also handle empty datasets, page-size changes, and changes to the underlying collection.

# 🗁 Creating Numbered Pagination

Users often prefer direct navigation to a specific page.

```tsx
interface PaginationProps {
  currentPage: number;
  totalPages: number;
  onPageChange: (page: number) => void;
}

function Pagination({
  currentPage,
  totalPages,
  onPageChange,
}: PaginationProps) {
  return (
    <nav aria-label="Pagination">
      <button
        disabled={currentPage <= 1}
        onClick={() => onPageChange(currentPage - 1)}
      >
        Previous
      </button>

      {Array.from(
        { length: totalPages },
        (_, index) => index + 1,
      ).map((page) => (
        <button
          key={page}
          aria-current={currentPage === page ? "page" : undefined}
          onClick={() => onPageChange(page)}
        >
          {page}
        </button>
      ))}

      <button
        disabled={currentPage >= totalPages}
        onClick={() => onPageChange(currentPage + 1)}
      >
        Next
      </button>
    </nav>
  );
}
```

Usage:

```tsx
<Pagination
  currentPage={currentPage}
  totalPages={totalPages}
  onPageChange={setCurrentPage}
/>
```

For a dataset with hundreds of pages, rendering every page button is not practical.

A better pagination component displays a limited range of page numbers.

# 🗁 Implementing Page Number Ranges

A reusable helper can generate a smaller set of page numbers.

```ts
function getPageNumbers(
  currentPage: number,
  totalPages: number,
  siblingCount = 1,
): (number | "...")[] {
  if (totalPages <= 0) {
    return [];
  }

  const pages = new Set<number>();

  pages.add(1);
  pages.add(totalPages);

  for (
    let page = currentPage - siblingCount;
    page <= currentPage + siblingCount;
    page++
  ) {
    if (page > 1 && page < totalPages) {
      pages.add(page);
    }
  }

  const sortedPages = [...pages].sort((a, b) => a - b);

  const result: (number | "...")[] = [];

  for (let index = 0; index < sortedPages.length; index++) {
    const current = sortedPages[index];
    const previous = sortedPages[index - 1];

    if (index > 0 && current - previous > 1) {
      result.push("...");
    }

    result.push(current);
  }

  return result;
}
```

Example:

```ts
console.log(getPageNumbers(5, 20, 1));
```

Output:

```ts
[1, "...", 4, 5, 6, "...", 20]
```

This makes navigation more manageable for large datasets.

# 🗁 Server-Side Pagination

Server-side pagination retrieves only the records required for the current page.

Instead of downloading the entire dataset, the frontend sends pagination parameters to the backend.

Example request:

```http
GET /api/users?page=2&limit=10
```

The backend returns only the records belonging to page two.

Example response:

```json
{
  "data": [
    {
      "id": 11,
      "name": "Alice"
    },
    {
      "id": 12,
      "name": "Bob"
    }
  ],
  "pagination": {
    "currentPage": 2,
    "pageSize": 10,
    "totalItems": 100,
    "totalPages": 10
  }
}
```

The response contains both the requested records and metadata needed to build the pagination interface.

# 🗁 Understanding Offset-Based Pagination

Offset-based pagination uses two primary parameters:

* `limit`: Maximum number of records to retrieve.
* `offset`: Number of records to skip.

Example:

```http
GET /api/users?limit=10&offset=20
```

This request skips the first 20 records and returns up to 10 records.

The relationship between page-based and offset-based pagination is:

\[
offset = (page - 1) \times limit
\]

For example:

```ts
const page = 3;
const limit = 10;

const offset = (page - 1) * limit;

console.log(offset); // 20
```

A backend SQL query might look like:

```sql
SELECT *
FROM users
ORDER BY id ASC
LIMIT 10
OFFSET 20;
```

The `ORDER BY` clause is important because pagination requires a predictable ordering.

Without deterministic ordering, records may appear on multiple pages or disappear between requests.

# 🗁 Implementing Server-Side Pagination in React

Create an API service:

```ts
interface User {
  id: number;
  name: string;
}

interface PaginatedResponse<T> {
  data: T[];
  pagination: {
    currentPage: number;
    pageSize: number;
    totalItems: number;
    totalPages: number;
  };
}

async function getUsers(
  page: number,
  limit: number,
): Promise<PaginatedResponse<User>> {
  const params = new URLSearchParams({
    page: String(page),
    limit: String(limit),
  });

  const response = await fetch(`/api/users?${params}`);

  if (!response.ok) {
    throw new Error("Unable to fetch users");
  }

  return response.json();
}
```

Build the React component:

```tsx
import { useEffect, useState } from "react";

function Users() {
  const [page, setPage] = useState(1);

  const [result, setResult] =
    useState<PaginatedResponse<User> | null>(null);

  const [error, setError] = useState<string | null>(null);

  useEffect(() => {
    const controller = new AbortController();

    async function loadUsers() {
      try {
        setError(null);

        const params = new URLSearchParams({
          page: String(page),
          limit: "10",
        });

        const response = await fetch(
          `/api/users?${params}`,
          { signal: controller.signal },
        );

        if (!response.ok) {
          throw new Error("Unable to load users");
        }

        const data: PaginatedResponse<User> =
          await response.json();

        setResult(data);
      } catch (error) {
        if (
          error instanceof Error &&
          error.name === "AbortError"
        ) {
          return;
        }

        setError(
          error instanceof Error
            ? error.message
            : "Unexpected error",
        );
      }
    }

    loadUsers();

    return () => controller.abort();
  }, [page]);

  if (error) {
    return <p role="alert">{error}</p>;
  }

  if (!result) {
    return <p>Loading users...</p>;
  }

  const { data, pagination } = result;

  return (
    <div>
      <ul>
        {data.map((user) => (
          <li key={user.id}>{user.name}</li>
        ))}
      </ul>

      <button
        disabled={page <= 1}
        onClick={() => setPage((value) => value - 1)}
      >
        Previous
      </button>

      <span>
        Page {pagination.currentPage} of {pagination.totalPages}
      </span>

      <button
        disabled={page >= pagination.totalPages}
        onClick={() => setPage((value) => value + 1)}
      >
        Next
      </button>
    </div>
  );
}
```

This implementation requests new data whenever the page changes.

The `AbortController` prevents an obsolete request from updating the component after a newer request replaces it.

# 🗁 Changing Page Size

Many applications allow users to select how many records appear on each page.

Common choices include:

* 10 records.
* 20 records.
* 50 records.
* 100 records.

Example:

```tsx
function PageSizeSelector({
  pageSize,
  onPageSizeChange,
}: {
  pageSize: number;
  onPageSizeChange: (size: number) => void;
}) {
  return (
    <label>
      Rows per page

      <select
        value={pageSize}
        onChange={(event) => {
          onPageSizeChange(Number(event.target.value));
        }}
      >
        <option value={10}>10</option>
        <option value={20}>20</option>
        <option value={50}>50</option>
        <option value={100}>100</option>
      </select>
    </label>
  );
}
```

When the page size changes, the application should usually return to page one.

```tsx
function handlePageSizeChange(size: number) {
  setPageSize(size);
  setPage(1);
}
```

This avoids requesting a page that may no longer exist after the page size changes.

# 🗁 Cursor-Based Pagination

Cursor-based pagination retrieves records relative to a position represented by a cursor.

Instead of requesting a numeric page, the client sends a cursor that identifies where the next set of records should begin.

Example:

```http
GET /api/users?limit=10&cursor=eyJpZCI6MTAwfQ
```

A response might look like:

```json
{
  "data": [
    {
      "id": 101,
      "name": "Alice"
    },
    {
      "id": 102,
      "name": "Bob"
    }
  ],
  "pagination": {
    "nextCursor": "eyJpZCI6MTAyfQ",
    "hasNextPage": true
  }
}
```

The frontend stores the returned cursor and uses it to retrieve the next batch.

Conceptually:

```text
Initial Request
      |
      v
  First Batch
      |
      v
  Next Cursor
      |
      v
  Next Request
      |
      v
  Second Batch
      |
      v
  Next Cursor
      |
      v
    Continue
```

Cursors are often opaque values. The frontend should treat them as identifiers supplied by the backend rather than trying to interpret or calculate them.

# 🗁 Implementing Cursor-Based Pagination

Define response types:

```ts
interface CursorResponse<T> {
  data: T[];
  pagination: {
    nextCursor: string | null;
    hasNextPage: boolean;
  };
}
```

Create the API service:

```ts
async function getUsersByCursor(
  cursor: string | null,
): Promise<CursorResponse<User>> {
  const params = new URLSearchParams({
    limit: "10",
  });

  if (cursor) {
    params.set("cursor", cursor);
  }

  const response = await fetch(`/api/users?${params}`);

  if (!response.ok) {
    throw new Error("Unable to fetch users");
  }

  return response.json();
}
```

The frontend can maintain the current cursor:

```tsx
import { useState } from "react";

function CursorPagination() {
  const [users, setUsers] = useState<User[]>([]);
  const [cursor, setCursor] = useState<string | null>(null);
  const [nextCursor, setNextCursor] = useState<string | null>(null);

  async function loadNextPage() {
    const result = await getUsersByCursor(cursor);

    setUsers(result.data);
    setNextCursor(result.pagination.nextCursor);
  }

  function handleNext() {
    if (!nextCursor) {
      return;
    }

    setCursor(nextCursor);
  }

  return (
    <div>
      <button onClick={loadNextPage}>
        Load current page
      </button>

      <ul>
        {users.map((user) => (
          <li key={user.id}>{user.name}</li>
        ))}
      </ul>

      <button
        disabled={!nextCursor}
        onClick={handleNext}
      >
        Next
      </button>
    </div>
  );
}
```

This is a conceptual example. A complete implementation should automatically fetch when the cursor changes, preserve previous cursors when backward navigation is required, and handle loading, errors, and request cancellation.

# 🗁 Understanding Keyset Pagination

Keyset pagination uses an ordered field or combination of fields to retrieve records after a known position.

For example, consider a users table ordered by ID.

```sql
SELECT *
FROM users
WHERE id > 100
ORDER BY id ASC
LIMIT 10;
```

This retrieves the next ten records after ID 100.

For a more complex ordering, a composite key can be used.

Suppose records are ordered by:

```sql
ORDER BY created_at DESC, id DESC
```

The next query can use:

```sql
SELECT *
FROM posts
WHERE
  created_at < :last_created_at
  OR (
    created_at = :last_created_at
    AND id < :last_id
  )
ORDER BY created_at DESC, id DESC
LIMIT 10;
```

The additional ID condition ensures deterministic ordering when multiple records share the same timestamp.

Keyset pagination is particularly useful for large datasets where deep offset queries become expensive.

# 🗁 Offset vs Cursor vs Keyset Pagination

| Feature | Offset-based | Cursor-based | Keyset-based |
| --- | --- | --- | --- |
| Navigation | Page numbers | Sequential cursors | Sequential positions |
| Deep pagination | Can become expensive | Usually efficient | Usually efficient |
| Arbitrary page access | Easy | More difficult | More difficult |
| Data insertion stability | Can shift records | Often better | Often better |
| Implementation | Relatively simple | Requires cursor management | Requires ordered key conditions |
| Typical use | Admin tables | Feeds and APIs | Large database collections |

Cursor-based pagination is an API-level pattern. Keyset pagination is a database retrieval technique often used to implement cursor-based APIs.

The terms are related, but they are not identical.

# 🗁 Pagination with URL Parameters

Pagination state can be stored in URL query parameters.

Example:

```text
/products?page=3&limit=20
```

This provides several benefits:

* Users can bookmark a specific page.
* Browser navigation can restore pagination state.
* Links can be shared.
* Reloading the page preserves the selected page.
* Search and filtering parameters can coexist with pagination.

Read query parameters:

```ts
const params = new URLSearchParams(window.location.search);

const page = Number(params.get("page") ?? 1);
const limit = Number(params.get("limit") ?? 20);
```

Update the URL:

```ts
function updatePaginationUrl(page: number, limit: number) {
  const url = new URL(window.location.href);

  url.searchParams.set("page", String(page));
  url.searchParams.set("limit", String(limit));

  window.history.pushState({}, "", url);
}
```

A production application should validate query parameters and synchronize URL changes with React state.

When using a routing framework, prefer its navigation and search-parameter APIs rather than manipulating browser history independently.

# 🗁 Combining Pagination with Search and Filtering

Pagination frequently works together with search and filtering.

Consider:

```text
/products?page=2&limit=20&category=electronics&search=laptop
```

The backend should apply filtering and searching before pagination.

Conceptually:

```text
Request
   |
   v
Apply Search
   |
   v
Apply Filters
   |
   v
Apply Sorting
   |
   v
Calculate Pagination
   |
   v
Return Results
```

For example:

```sql
SELECT *
FROM products
WHERE category = 'electronics'
  AND name ILIKE '%laptop%'
ORDER BY created_at DESC, id DESC
LIMIT 20
OFFSET 20;
```

The total item count should represent the filtered collection, not the complete unfiltered dataset.

When search or filter criteria change, the current page should generally reset to page one.

# 🗁 Pagination with TanStack Query

TanStack Query supports paginated server-state requests.

A basic implementation:

```tsx
import { useQuery } from "@tanstack/react-query";
import { useState } from "react";

function PaginatedUsers() {
  const [page, setPage] = useState(1);

  const query = useQuery({
    queryKey: ["users", page],
    queryFn: () => getUsers(page, 10),
  });

  if (query.isPending) {
    return <p>Loading users...</p>;
  }

  if (query.isError) {
    return <p>Unable to load users.</p>;
  }

  return (
    <div>
      <ul>
        {query.data.data.map((user) => (
          <li key={user.id}>{user.name}</li>
        ))}
      </ul>

      <button
        disabled={page === 1}
        onClick={() => setPage((value) => value - 1)}
      >
        Previous
      </button>

      <span>
        Page {page} of {query.data.pagination.totalPages}
      </span>

      <button
        disabled={page >= query.data.pagination.totalPages}
        onClick={() => setPage((value) => value + 1)}
      >
        Next
      </button>
    </div>
  );
}
```

The page number is part of the query key.

Therefore, each page has a separate cache entry.

# 🗁 Keeping Previous Data During Pagination

When the page changes, the next request may take time.

Without additional configuration, the previous page may disappear while the new page is loading.

TanStack Query supports retaining previous data during pagination.

```tsx
import {
  keepPreviousData,
  useQuery,
} from "@tanstack/react-query";

const query = useQuery({
  queryKey: ["users", page],
  queryFn: () => getUsers(page, 10),
  placeholderData: keepPreviousData,
});
```

The previous result remains available as placeholder data while the next page is fetched.

The interface can use `isPlaceholderData` to distinguish placeholder results from the latest page response.

```tsx
{query.isFetching && (
  <p>Updating results...</p>
)}
```

This produces smoother page transitions.

# 🗁 Pagination and Accessibility

Pagination controls should be accessible to keyboard and screen-reader users.

Use semantic navigation:

```tsx
<nav aria-label="Pagination">
  <button
    disabled={currentPage === 1}
    aria-label="Go to previous page"
  >
    Previous
  </button>

  <button
    aria-current="page"
    aria-label="Page 2"
  >
    2
  </button>

  <button
    aria-label="Go to next page"
  >
    Next
  </button>
</nav>
```

Important practices:

* Use a `<nav>` element for pagination navigation.
* Provide an accessible label for the navigation region.
* Identify the active page with `aria-current="page"`.
* Disable unavailable previous and next controls.
* Ensure controls are keyboard accessible.
* Use descriptive labels when page numbers are ambiguous.
* Communicate result changes when necessary.

For dynamic result updates, an appropriately placed live region can announce the new page or result count.

# 🗁 Handling Empty Results

Pagination must account for datasets containing no records.

```tsx
if (totalItems === 0) {
  return <p>No records found.</p>;
}
```

Also handle cases where the current page becomes invalid.

For example:

* A user is viewing page five.
* Records are deleted.
* The dataset now contains only three pages.
* Page five no longer exists.

The application should correct the selected page or display an appropriate empty state.

Never assume that the total number of pages remains constant.

# 🗁 Common Pagination Mistakes

**Loading the entire dataset unnecessarily**

Large datasets should generally use server-side pagination.

**Using pagination without deterministic sorting**

Unstable ordering can produce duplicated or missing records.

**Forgetting to reset the page after filtering**

A selected page may no longer exist after search criteria change.

**Incorrect offset calculations**

Remember that page numbers usually begin at one, while array indexes and offsets begin at zero.

**Ignoring empty datasets**

A zero-page dataset should not produce broken navigation controls.

**Displaying too many page buttons**

Large datasets need a limited page-number range.

**Ignoring duplicate requests**

Rapid navigation can trigger overlapping requests.

**Not handling stale responses**

An older request may finish after a newer request and overwrite current data. Cancellation or request sequencing helps prevent this.

**Ignoring URL synchronization**

Users lose their selected page when reloading or sharing a link.

**Using offset pagination for every dataset**

Cursor or keyset pagination may be more appropriate for large, frequently changing collections.

# 🗁 Best Practices

* Choose the pagination strategy according to dataset size and access patterns.
* Prefer server-side pagination for large datasets.
* Use client-side pagination only when the complete collection is reasonably small.
* Use deterministic sorting on the backend.
* Return useful pagination metadata.
* Validate page and page-size parameters.
* Set reasonable maximum page sizes.
* Reset the page when search or filtering criteria change.
* Keep pagination state synchronized with the URL when appropriate.
* Handle empty results and invalid pages.
* Prevent outdated requests from overwriting newer results.
* Consider cursor-based pagination for continuously growing feeds.
* Use TanStack Query or a similar library for complex server-state pagination.
* Make pagination controls accessible.
* Consider retaining previous data for smoother navigation.

# 🗁 Practical Exercises

**Exercise: Build client-side pagination**

Create a user list with:

* 100 sample users.
* A page size of 10.
* Previous and next controls.
* Numbered page navigation.
* A current-page indicator.

**Exercise: Build a reusable pagination component**

Create a component that accepts:

* `currentPage`
* `totalPages`
* `onPageChange`

Add a limited page-number range with ellipses.

**Exercise: Implement server-side pagination**

Create an API endpoint that accepts `page` and `limit`.

Return:

* Current page.
* Page size.
* Total items.
* Total pages.
* Current page records.

**Exercise: Add search and filtering**

Combine pagination with product search and category filters.

Reset the page when search criteria change.

**Exercise: Implement cursor-based pagination**

Build an API that returns a `nextCursor` and use it to retrieve subsequent records.

**Exercise: Integrate TanStack Query**

Implement paginated user fetching with:

* Page-based query keys.
* Cached pages.
* Previous-data placeholders.
* Error handling.
* Request cancellation.

**Exercise: Synchronize pagination with the URL**

Make it possible to reload, bookmark, and share a particular page.

# 🗁 Key Takeaways

* Pagination divides large datasets into smaller portions.
* Client-side pagination divides an already retrieved dataset.
* Server-side pagination retrieves only the required records.
* Offset-based pagination uses `limit` and `offset`.
* Page-based pagination uses a page number and page size.
* Cursor-based pagination uses a reference to retrieve subsequent records.
* Keyset pagination uses ordered fields to efficiently retrieve records after a known position.
* Deterministic sorting is essential for reliable pagination.
* Search and filtering should generally happen before pagination.
* Pagination state can be synchronized with URL query parameters.
* TanStack Query supports page-specific caching and previous-data placeholders.
* Accessible navigation and proper empty-state handling are essential for a polished implementation.
