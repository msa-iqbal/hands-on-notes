# URLSearchParams API

The **URLSearchParams API** is a browser-provided JavaScript API for working with URL query strings.

It provides methods to read, add, update, delete, and serialize query parameters without manually manipulating strings.

A query string is the part of a URL that appears after `?`.

```text
https://example.com/products?category=books&page=2&sort=price
```

In this example:

* `category=books`
* `page=2`
* `sort=price`

These are query parameters.

The URLSearchParams API is useful for:

* Reading query parameters from the current page.
* Building API request URLs.
* Adding and updating query parameters.
* Removing query parameters.
* Handling multiple values for the same parameter.
* Serializing query parameters.
* Working with URL objects and form data.

# 🗁 Creating URLSearchParams

Create a `URLSearchParams` object using its constructor.

**From a query string:**

```javascript
const params = new URLSearchParams(
    "category=books&page=2&sort=price"
);

console.log(params);
```

The leading `?` is optional.

```javascript
const params = new URLSearchParams(
    "?category=books&page=2"
);
```

**From an object:**

```javascript
const params = new URLSearchParams({
    category: "books",
    page: "2",
    sort: "price"
});

console.log(params.toString());

// category=books&page=2&sort=price
```

Object values are converted to strings.

```javascript
const params = new URLSearchParams({
    page: 2,
    active: true
});

console.log(params.toString());

// page=2&active=true
```

**From an array of key-value pairs:**

```javascript
const params = new URLSearchParams([
    ["category", "books"],
    ["page", "2"],
    ["sort", "price"]
]);

console.log(params.toString());
```

This form also supports repeated parameter names.

```javascript
const params = new URLSearchParams([
    ["tag", "javascript"],
    ["tag", "typescript"]
]);

console.log(params.toString());

// tag=javascript&tag=typescript
```

# 🗁 Reading Query Parameters

Use the `get()` method to retrieve a parameter value.

```javascript
const params = new URLSearchParams(
    "category=books&page=2"
);

console.log(params.get("category"));
// books

console.log(params.get("page"));
// 2
```

If the parameter does not exist, `get()` returns `null`.

```javascript
console.log(params.get("sort"));
// null
```

Use `has()` to check whether a parameter exists.

```javascript
console.log(params.has("category"));
// true

console.log(params.has("sort"));
// false
```

# 🗁 Getting All Values of a Parameter

A query string can contain multiple parameters with the same name.

```javascript
const params = new URLSearchParams(
    "tag=javascript&tag=typescript&tag=react"
);
```

The `get()` method returns only the first matching value.

```javascript
console.log(params.get("tag"));
// javascript
```

Use `getAll()` to retrieve every matching value.

```javascript
console.log(params.getAll("tag"));

// ["javascript", "typescript", "react"]
```

This is useful for filters, categories, tags, and multi-select form fields.

# 🗁 Adding Query Parameters

Use `append()` to add a new parameter.

```javascript
const params = new URLSearchParams();

params.append("category", "books");
params.append("page", "2");

console.log(params.toString());

// category=books&page=2
```

Calling `append()` with an existing parameter name adds another value instead of replacing the previous one.

```javascript
params.append("tag", "javascript");
params.append("tag", "typescript");

console.log(params.getAll("tag"));

// ["javascript", "typescript"]
```

# 🗁 Updating Query Parameters

Use `set()` to add or update a parameter.

```javascript
const params = new URLSearchParams(
    "category=books&page=1"
);

params.set("page", "2");

console.log(params.toString());

// category=books&page=2
```

Unlike `append()`, `set()` replaces all existing values for the specified parameter with a single value.

```javascript
const params = new URLSearchParams(
    "tag=javascript&tag=typescript"
);

params.set("tag", "react");

console.log(params.toString());

// tag=react
```

# 🗁 Removing Query Parameters

Use `delete()` to remove a parameter.

```javascript
const params = new URLSearchParams(
    "category=books&page=2&sort=price"
);

params.delete("sort");

console.log(params.toString());

// category=books&page=2
```

If a parameter has multiple values, `delete()` removes all matching entries.

```javascript
const params = new URLSearchParams(
    "tag=javascript&tag=typescript&tag=react"
);

params.delete("tag");

console.log(params.toString());

// Empty string
```

Modern implementations also support deleting a specific name-value pair.

```javascript
const params = new URLSearchParams(
    "tag=javascript&tag=typescript&tag=react"
);

params.delete("tag", "typescript");

console.log(params.toString());

// tag=javascript&tag=react
```

Check browser compatibility when using the optional second argument.

# 🗁 Iterating Over Parameters

`URLSearchParams` is iterable and provides several methods for iteration.

**Using `for...of`:**

```javascript
const params = new URLSearchParams(
    "category=books&page=2&sort=price"
);

for (const [key, value] of params) {
    console.log(key, value);
}
```

**Using `forEach()`:**

```javascript
params.forEach((value, key) => {
    console.log(`${key}: ${value}`);
});
```

**Using `keys()`:**

```javascript
for (const key of params.keys()) {
    console.log(key);
}
```

**Using `values()`:**

```javascript
for (const value of params.values()) {
    console.log(value);
}
```

**Using `entries()`:**

```javascript
for (const [key, value] of params.entries()) {
    console.log(key, value);
}
```

These methods preserve the query parameter order.

# 🗁 Sorting Query Parameters

Use `sort()` to sort parameters by their names.

```javascript
const params = new URLSearchParams(
    "z=last&a=first&m=middle"
);

params.sort();

console.log(params.toString());

// a=first&m=middle&z=last
```

Sorting is performed using the UTF-16 code units of parameter names.

Parameters with the same name retain their relative order.

# 🗁 Counting Query Parameters

Use the `size` property to get the total number of parameter entries.

```javascript
const params = new URLSearchParams(
    "category=books&page=2&tag=javascript&tag=react"
);

console.log(params.size);
// 4
```

Repeated parameter names count as separate entries.

# 🗁 Converting Parameters to a String

Use `toString()` to serialize query parameters.

```javascript
const params = new URLSearchParams();

params.append("category", "books");
params.append("page", "2");

console.log(params.toString());

// category=books&page=2
```

The returned string does not include the leading `?`.

You can add it when constructing a URL manually, although using a `URL` object is usually preferable.

```javascript
const query = params.toString();

console.log(`?${query}`);
```

# 🗁 Working with URL Objects

`URLSearchParams` integrates directly with the `URL` API.

The `searchParams` property of a URL object provides access to its query parameters.

```javascript
const url = new URL(
    "https://example.com/products?category=books&page=1"
);

console.log(url.searchParams.get("category"));
// books

console.log(url.searchParams.get("page"));
// 1
```

Add a parameter through `searchParams`.

```javascript
url.searchParams.append("sort", "price");

console.log(url.href);

// https://example.com/products?category=books&page=1&sort=price
```

Update a parameter.

```javascript
url.searchParams.set("page", "2");

console.log(url.href);
```

Delete a parameter.

```javascript
url.searchParams.delete("sort");

console.log(url.href);
```

Changes made through `url.searchParams` update the URL object automatically.

# 🗁 Reading Parameters from the Current Page

Use `window.location.search` to access the current page's query string.

```javascript
const params = new URLSearchParams(
    window.location.search
);

const page = params.get("page");
const category = params.get("category");

console.log(page);
console.log(category);
```

For example, if the current URL is:

```text
https://example.com/products?page=2&category=books
```

The result is:

```text
page = "2"
category = "books"
```

Remember that query parameter values are strings.

Convert them when numeric or boolean values are required.

```javascript
const params = new URLSearchParams(
    window.location.search
);

const page = Number(params.get("page") ?? 1);

console.log(page);
```

# 🗁 Building API Request URLs

URLSearchParams is especially useful when constructing API endpoints.

```javascript
const params = new URLSearchParams({
    search: "javascript",
    page: "1",
    limit: "10"
});

const url = new URL(
    "/api/articles",
    "https://example.com"
);

url.search = params.toString();

console.log(url.href);

// https://example.com/api/articles?search=javascript&page=1&limit=10
```

You can also assign the parameters through `searchParams` directly.

```javascript
const url = new URL(
    "https://example.com/api/articles"
);

url.searchParams.set("search", "javascript");
url.searchParams.set("page", "1");
url.searchParams.set("limit", "10");

console.log(url.href);
```

# 🗁 Using URLSearchParams with Fetch

Query parameters can be included in a Fetch request.

```javascript
const params = new URLSearchParams({
    category: "books",
    page: "2",
    limit: "20"
});

const url = new URL(
    "https://example.com/api/products"
);

url.search = params.toString();

const response = await fetch(url);

const products = await response.json();

console.log(products);
```

This approach avoids manually concatenating query strings and handles parameter encoding.

# 🗁 Using URLSearchParams with HTML Forms

`URLSearchParams` can be initialized from a `FormData` object.

```html
<form id="searchForm">
    <input name="search" value="javascript">
    <input name="category" value="programming">

    <button type="submit">Search</button>
</form>
```

```javascript
const form = document.querySelector("#searchForm");

form.addEventListener("submit", (event) => {
    event.preventDefault();

    const formData = new FormData(form);
    const params = new URLSearchParams(formData);

    console.log(params.toString());

    // search=javascript&category=programming
});
```

This is useful for converting form fields into a query string.

Keep in mind:

* Only successful form controls are included.
* Disabled controls are excluded.
* Unchecked checkboxes and radio buttons are excluded.
* Multiple selected values can produce repeated parameter names.
* File values are not suitable for ordinary URL query strings.

# 🗁 URL Encoding

`URLSearchParams` automatically encodes parameter names and values when serializing them.

```javascript
const params = new URLSearchParams();

params.set("search", "web development");

console.log(params.toString());

// search=web+development
```

Spaces are represented as `+` in `application/x-www-form-urlencoded` serialization.

Special characters are percent-encoded when necessary.

```javascript
const params = new URLSearchParams({
    message: "Hello & welcome!"
});

console.log(params.toString());

// message=Hello+%26+welcome%21
```

When reading parameters, encoded values are automatically decoded.

```javascript
const params = new URLSearchParams(
    "search=web+development"
);

console.log(params.get("search"));

// web development
```

Do not manually decode values returned by `get()`.

# 🗁 Important Encoding Difference

`URLSearchParams` uses form-style query serialization, where spaces become `+`.

The `URL` API may serialize the same URL differently depending on how its query string was constructed.

For example:

```javascript
const url = new URL("https://example.com");

url.searchParams.set("search", "web development");

console.log(url.search);

// ?search=web+development
```

When assigning `url.search` directly, encoding behavior can differ.

Use `URLSearchParams` when you need predictable query-parameter handling rather than manually encoding an entire query string.

# 🗁 Duplicate Parameters

Query strings can contain duplicate parameter names.

```javascript
const params = new URLSearchParams(
    "role=admin&role=editor&role=user"
);

console.log(params.get("role"));
// admin

console.log(params.getAll("role"));
// ["admin", "editor", "user"]
```

Be aware that different server frameworks may interpret duplicate parameters differently.

For example, a server might:

* Use the first value.
* Use the last value.
* Collect all values into an array.
* Reject duplicate parameters.

When building APIs, define a consistent policy for repeated parameters.

# 🗁 Practical Example: Pagination

```javascript
function buildPaginationUrl(currentUrl, page) {
    const url = new URL(currentUrl);

    url.searchParams.set("page", String(page));

    return url.href;
}

const nextPage = buildPaginationUrl(
    "https://example.com/products?page=1&limit=20",
    2
);

console.log(nextPage);

// https://example.com/products?page=2&limit=20
```

This preserves existing query parameters while updating the page number.

# 🗁 Practical Example: Search Filters

```javascript
function buildSearchUrl(filters) {
    const url = new URL(
        "https://example.com/products"
    );

    for (const [key, value] of Object.entries(filters)) {
        if (value === null || value === undefined || value === "") {
            continue;
        }

        if (Array.isArray(value)) {
            for (const item of value) {
                url.searchParams.append(key, String(item));
            }
        } else {
            url.searchParams.set(key, String(value));
        }
    }

    return url.href;
}

const searchUrl = buildSearchUrl({
    category: "electronics",
    minPrice: 100,
    maxPrice: 500,
    brand: ["apple", "samsung"]
});

console.log(searchUrl);
```

This approach supports both single-value and multi-value filters.

# 🗁 Common Mistakes

**Treating values as numbers automatically**

```javascript
const params = new URLSearchParams("page=2");

console.log(typeof params.get("page"));
// string
```

Convert values explicitly when necessary.

**Expecting `set()` to preserve duplicate values**

```javascript
const params = new URLSearchParams(
    "tag=javascript&tag=react"
);

params.set("tag", "typescript");

console.log(params.getAll("tag"));
// ["typescript"]
```

Use `append()` when you want multiple values.

**Passing a complete URL as the constructor input**

```javascript
const params = new URLSearchParams(
    "https://example.com/products?page=2"
);
```

This does not parse the URL as a URL object. It treats the input as query-string data.

Instead:

```javascript
const url = new URL(
    "https://example.com/products?page=2"
);

const params = url.searchParams;
```

**Manually concatenating query strings**

```javascript
const query = "?search=" + search + "&page=" + page;
```

This can introduce encoding errors and incorrect separators.

Prefer:

```javascript
const params = new URLSearchParams({
    search,
    page: String(page)
});
```

**Assuming query parameter values are trusted**

Query parameters are user-controlled input. Validate and handle them appropriately before using them in database queries, application logic, redirects, or other sensitive operations.

# 🗁 URLSearchParams Best Practices

* Use `URLSearchParams` instead of manually building query strings.
* Use `get()` for the first matching value.
* Use `getAll()` when parameters may have multiple values.
* Use `has()` to check parameter existence.
* Use `append()` to add repeated parameters.
* Use `set()` to replace existing values.
* Use `delete()` to remove parameters.
* Use `URL.searchParams` when working with a URL object.
* Convert values to numbers or booleans explicitly.
* Validate query parameters before using them in application logic.
* Avoid manually decoding values returned by URLSearchParams.
* Define a consistent policy for duplicate parameters in API design.

# 🗁 Summary

The URLSearchParams API provides a clean and reliable way to manipulate URL query strings.

Its important methods and properties include:

| Method / Property | Purpose |
| --- | --- |
| `get()` | Retrieve the first matching value |
| `getAll()` | Retrieve all matching values |
| `has()` | Check whether a parameter exists |
| `append()` | Add a parameter |
| `set()` | Add or replace a parameter |
| `delete()` | Remove a parameter |
| `keys()` | Iterate over parameter names |
| `values()` | Iterate over parameter values |
| `entries()` | Iterate over key-value pairs |
| `forEach()` | Execute a callback for each entry |
| `sort()` | Sort parameters by name |
| `toString()` | Serialize parameters |
| `size` | Count parameter entries |

Together with the `URL` API, URLSearchParams makes URL construction, API requests, pagination, filtering, and browser navigation easier to implement and maintain.
