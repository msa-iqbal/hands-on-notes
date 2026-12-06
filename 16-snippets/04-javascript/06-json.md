# JavaScript JSON

JSON (JavaScript Object Notation) is a lightweight, text-based data format used to store and exchange structured data between applications.

JSON is language-independent and widely used in:

* REST APIs and HTTP communication
* Configuration files
* Data storage and transfer
* Frontend and backend applications
* Database documents
* Application settings
* Logging and event records

JavaScript provides the built-in `JSON` object for converting between JavaScript values and JSON strings.

# 🗁 JSON Syntax

JSON represents structured data using key-value pairs and arrays.

**JSON object**

```json
{
  "name": "Muhammad",
  "age": 30,
  "isDeveloper": true
}
```

**JSON array**

```json
[
  "JavaScript",
  "TypeScript",
  "Python"
]
```

**Nested JSON**

```json
{
  "user": {
    "name": "Muhammad",
    "role": "Software Engineer"
  },
  "skills": [
    "JavaScript",
    "TypeScript",
    "Node.js"
  ]
}
```

# 🗁 JSON Data Types

JSON supports the following data types:

| Data Type | Example |
|---|---|
| String | `"JavaScript"` |
| Number | `100`, `3.14`, `-20` |
| Boolean | `true`, `false` |
| Null | `null` |
| Object | `{"name": "Muhammad"}` |
| Array | `[1, 2, 3]` |

JSON does not directly support:

* `undefined`
* Functions
* Symbols
* `BigInt`
* `Date` objects
* `Map` and `Set`
* Regular expressions
* Circular references

These values require conversion or special handling before they can be represented in JSON.

# 🗁 JSON Syntax Rules

JSON has stricter syntax rules than JavaScript object literals.

**Keys must use double quotes**

```json
{
  "name": "Muhammad",
  "age": 30
}
```

Invalid:

```javascript
{
  name: "Muhammad",
  age: 30
}
```

**Strings must use double quotes**

Valid:

```json
{
  "language": "JavaScript"
}
```

Invalid:

```javascript
{
  "language": 'JavaScript'
}
```

**No trailing commas**

Valid:

```json
{
  "name": "Muhammad",
  "age": 30
}
```

Invalid:

```javascript
{
  "name": "Muhammad",
  "age": 30,
}
```

**No comments**

JSON does not support JavaScript-style comments.

Invalid:

```javascript
{
  // User information
  "name": "Muhammad"
}
```

**Property values must be valid JSON values**

Invalid:

```javascript
{
  "name": undefined,
  "callback": function () {}
}
```

# 🗁 JavaScript Object vs JSON

JavaScript objects and JSON represent data differently.

**JavaScript object**

```javascript
const user = {
  name: "Muhammad",
  age: 30,
  greet() {
    return "Hello";
  }
};
```

**JSON string**

```javascript
const json = `{
  "name": "Muhammad",
  "age": 30
}`;
```

| Feature | JavaScript Object | JSON |
|---|---|---|
| Representation | JavaScript value | Text string |
| Keys | Can be unquoted when valid identifiers | Must use double quotes |
| String quotes | Single or double quotes | Double quotes only |
| Functions | Supported | Not supported |
| `undefined` | Supported as a value | Not supported |
| Comments | Supported in surrounding JavaScript code | Not supported |
| Trailing commas | Allowed in object literals | Not allowed |
| Data exchange | Requires serialization | Designed for data exchange |

JSON is a text format, not a JavaScript object.

# 🗁 JSON.stringify()

`JSON.stringify()` converts a JavaScript value into a JSON string.

**Basic conversion**

```javascript
const user = {
  name: "Muhammad",
  age: 30,
  isDeveloper: true
};

const json = JSON.stringify(user);

console.log(json);
```

Output:

```json
{"name":"Muhammad","age":30,"isDeveloper":true}
```

**Convert an array**

```javascript
const skills = [
  "JavaScript",
  "TypeScript",
  "Node.js"
];

const json = JSON.stringify(skills);

console.log(json);
```

**Convert primitive values**

```javascript
console.log(JSON.stringify("JavaScript"));
console.log(JSON.stringify(100));
console.log(JSON.stringify(true));
console.log(JSON.stringify(null));
```

**Convert nested objects**

```javascript
const user = {
  name: "Muhammad",
  address: {
    city: "Gazipur",
    country: "Bangladesh"
  },
  skills: [
    "JavaScript",
    "TypeScript"
  ]
};

const json = JSON.stringify(user);

console.log(json);
```

# 🗁 JSON.stringify() Formatting

`JSON.stringify()` accepts optional parameters for controlling serialization.

```javascript
JSON.stringify(value, replacer, space);
```

| Parameter | Description |
|---|---|
| `value` | Value to serialize |
| `replacer` | Function or array controlling serialized properties |
| `space` | Number or string used for indentation |

**Pretty-print JSON**

```javascript
const user = {
  name: "Muhammad",
  age: 30,
  skills: [
    "JavaScript",
    "TypeScript"
  ]
};

const json = JSON.stringify(user, null, 2);

console.log(json);
```

Output:

```json
{
  "name": "Muhammad",
  "age": 30,
  "skills": [
    "JavaScript",
    "TypeScript"
  ]
}
```

The third argument controls indentation.

```javascript
JSON.stringify(user, null, 4);
JSON.stringify(user, null, "\t");
```

**Using a replacer array**

A replacer array specifies which properties should be included.

```javascript
const user = {
  name: "Muhammad",
  age: 30,
  email: "muhammad@example.com",
  role: "Developer"
};

const json = JSON.stringify(
  user,
  ["name", "email"],
  2
);

console.log(json);
```

Output:

```json
{
  "name": "Muhammad",
  "email": "muhammad@example.com"
}
```

The property selection also applies to matching properties in nested objects.

**Using a replacer function**

A replacer function receives each property key and value.

```javascript
const user = {
  name: "Muhammad",
  password: "secret",
  age: 30
};

const json = JSON.stringify(
  user,
  (key, value) => {
    if (key === "password") {
      return undefined;
    }

    return value;
  },
  2
);

console.log(json);
```

Returning `undefined` excludes an object property from the serialized result.

# 🗁 JSON Serialization Behavior

JavaScript values are not all serialized in the same way.

**Undefined values**

```javascript
const user = {
  name: "Muhammad",
  age: undefined
};

console.log(JSON.stringify(user));
```

The `age` property is omitted.

For arrays, undefined elements become `null`.

```javascript
const values = [
  "JavaScript",
  undefined,
  "TypeScript"
];

console.log(JSON.stringify(values));
```

Output:

```json
["JavaScript",null,"TypeScript"]
```

**Functions and symbols**

Function-valued and symbol-valued object properties are omitted.

```javascript
const user = {
  name: "Muhammad",
  greet() {
    return "Hello";
  },
  id: Symbol("id")
};

console.log(JSON.stringify(user));
```

In arrays, these values become `null`.

**Non-finite numbers**

`NaN`, `Infinity`, and `-Infinity` are serialized as `null`.

```javascript
const values = {
  valid: 100,
  notANumber: NaN,
  positiveInfinity: Infinity,
  negativeInfinity: -Infinity
};

console.log(JSON.stringify(values));
```

Output:

```json
{
  "valid": 100,
  "notANumber": null,
  "positiveInfinity": null,
  "negativeInfinity": null
}
```

**BigInt**

JSON does not natively support `BigInt`.

```javascript
const value = {
  amount: 12345678901234567890n
};

// Throws TypeError
JSON.stringify(value);
```

Convert the value to a string when its precision must be preserved.

```javascript
const value = {
  amount: 12345678901234567890n.toString()
};

console.log(JSON.stringify(value));
```

# 🗁 JSON.parse()

`JSON.parse()` converts a valid JSON string into a JavaScript value.

**Basic conversion**

```javascript
const json = '{"name":"Muhammad","age":30}';

const user = JSON.parse(json);

console.log(user);
console.log(user.name);
console.log(user.age);
```

**Parse an array**

```javascript
const json = '["JavaScript","TypeScript","Node.js"]';

const skills = JSON.parse(json);

console.log(skills);
```

**Parse nested JSON**

```javascript
const json = `{
  "name": "Muhammad",
  "address": {
    "city": "Gazipur",
    "country": "Bangladesh"
  }
}`;

const user = JSON.parse(json);

console.log(user.address.city);
```

**Parse primitive values**

```javascript
console.log(JSON.parse('"JavaScript"'));
console.log(JSON.parse("100"));
console.log(JSON.parse("true"));
console.log(JSON.parse("null"));
```

# 🗁 Handling JSON Parsing Errors

`JSON.parse()` throws a `SyntaxError` when the input is not valid JSON.

```javascript
const json = '{"name": "Muhammad", age: 30}';

const user = JSON.parse(json);
```

The example fails because the `age` key is not enclosed in double quotes.

Use `try...catch` to handle parsing errors.

```javascript
const json = '{"name": "Muhammad", "age": 30}';

try {
  const user = JSON.parse(json);

  console.log(user);
} catch (error) {
  console.error("Invalid JSON:", error.message);
}
```

**Reusable safe parsing function**

```javascript
function safeJSONParse(value) {
  try {
    return {
      success: true,
      data: JSON.parse(value)
    };
  } catch (error) {
    return {
      success: false,
      error: error.message
    };
  }
}

const result = safeJSONParse('{"name":"Muhammad"}');

if (result.success) {
  console.log(result.data);
} else {
  console.error(result.error);
}
```

A safe parsing function should define an appropriate fallback or error-handling strategy for the application.

# 🗁 JSON.parse() Reviver Function

`JSON.parse()` accepts an optional reviver function.

The reviver can transform values while parsing JSON.

```javascript
JSON.parse(text, reviver);
```

**Transform a property**

```javascript
const json = '{"name":"Muhammad","age":"30"}';

const user = JSON.parse(json, (key, value) => {
  if (key === "age") {
    return Number(value);
  }

  return value;
});

console.log(user);
console.log(typeof user.age);
```

**Convert date strings into Date objects**

JSON does not have a native date type. Dates are commonly serialized as ISO strings.

```javascript
const json = `{
  "name": "Muhammad",
  "createdAt": "2025-06-20T14:30:00.000Z"
}`;

const user = JSON.parse(json, (key, value) => {
  if (key === "createdAt") {
    return new Date(value);
  }

  return value;
});

console.log(user.createdAt);
console.log(user.createdAt instanceof Date);
```

**Remove a property during parsing**

Returning `undefined` from a reviver removes the corresponding property.

```javascript
const json = `{
  "name": "Muhammad",
  "temporary": "remove"
}`;

const user = JSON.parse(json, (key, value) => {
  if (key === "temporary") {
    return undefined;
  }

  return value;
});

console.log(user);
```

# 🗁 JSON with Arrays and Objects

JSON objects and arrays can be accessed and manipulated after parsing.

**Access object properties**

```javascript
const json = `{
  "name": "Muhammad",
  "age": 30,
  "role": "Developer"
}`;

const user = JSON.parse(json);

console.log(user.name);
console.log(user["role"]);
```

**Access array elements**

```javascript
const json = `[
  "JavaScript",
  "TypeScript",
  "Node.js"
]`;

const skills = JSON.parse(json);

console.log(skills[0]);
console.log(skills[1]);
```

**Update an object**

```javascript
const json = '{"name":"Muhammad","age":30}';

const user = JSON.parse(json);

user.age = 31;
user.role = "Software Engineer";

console.log(JSON.stringify(user, null, 2));
```

**Add an array element**

```javascript
const json = '["JavaScript","TypeScript"]';

const skills = JSON.parse(json);

skills.push("Node.js");

console.log(JSON.stringify(skills));
```

# 🗁 Working with Nested JSON

Nested JSON structures contain objects or arrays inside other objects or arrays.

```javascript
const user = {
  id: 101,
  name: "Muhammad",
  profile: {
    role: "Software Engineer",
    location: {
      city: "Gazipur",
      country: "Bangladesh"
    }
  },
  skills: [
    {
      name: "JavaScript",
      level: "Advanced"
    },
    {
      name: "TypeScript",
      level: "Intermediate"
    }
  ]
};
```

**Access nested properties**

```javascript
console.log(user.profile.role);
console.log(user.profile.location.city);
console.log(user.skills[0].name);
```

**Optional chaining**

Use optional chaining to access potentially missing nested properties.

```javascript
console.log(user.profile?.location?.city);
console.log(user.company?.name);
```

**Update nested properties**

```javascript
user.profile.location.city = "Dhaka";

user.skills.push({
  name: "Node.js",
  level: "Intermediate"
});
```

# 🗁 Cloning Objects with JSON

JSON serialization and parsing can be used to create a deep copy of certain JSON-compatible values.

```javascript
const original = {
  name: "Muhammad",
  address: {
    city: "Gazipur"
  },
  skills: [
    "JavaScript",
    "TypeScript"
  ]
};

const clone = JSON.parse(JSON.stringify(original));

clone.address.city = "Dhaka";

console.log(original.address.city);
console.log(clone.address.city);
```

The nested objects and arrays in the clone are separate from those in the original.

However, this approach has limitations:

* `undefined` object properties are omitted.
* Functions and symbols are omitted.
* `Date` objects become strings.
* `Map` and `Set` do not retain their original types.
* `BigInt` causes serialization to fail unless converted.
* Circular references cause serialization to fail.
* Special object types and prototypes are not preserved.

**Using structuredClone()**

For supported values, `structuredClone()` provides a more capable deep-cloning mechanism.

```javascript
const original = {
  name: "Muhammad",
  createdAt: new Date(),
  skills: new Set([
    "JavaScript",
    "TypeScript"
  ])
};

const clone = structuredClone(original);

console.log(clone.createdAt instanceof Date);
console.log(clone.skills instanceof Set);
```

`structuredClone()` supports many built-in types and circular references, but it does not clone every JavaScript value, such as functions.

# 🗁 JSON with Fetch API

JSON is commonly used when communicating with REST APIs.

**Sending a GET request**

```javascript
async function getUsers() {
  const response = await fetch("/api/users");

  if (!response.ok) {
    throw new Error(`HTTP error: ${response.status}`);
  }

  const users = await response.json();

  console.log(users);
}

getUsers();
```

`response.json()` reads the response body and parses it as JSON. It returns a Promise.

**Sending a POST request**

```javascript
async function createUser() {
  const user = {
    name: "Muhammad",
    role: "Software Engineer"
  };

  const response = await fetch("/api/users", {
    method: "POST",
    headers: {
      "Content-Type": "application/json"
    },
    body: JSON.stringify(user)
  });

  if (!response.ok) {
    throw new Error(`HTTP error: ${response.status}`);
  }

  const result = await response.json();

  console.log(result);
}

createUser();
```

**Sending a PUT request**

```javascript
async function updateUser(id, user) {
  const response = await fetch(`/api/users/${id}`, {
    method: "PUT",
    headers: {
      "Content-Type": "application/json"
    },
    body: JSON.stringify(user)
  });

  if (!response.ok) {
    throw new Error(`HTTP error: ${response.status}`);
  }

  return response.json();
}
```

**Sending a DELETE request**

```javascript
async function deleteUser(id) {
  const response = await fetch(`/api/users/${id}`, {
    method: "DELETE"
  });

  if (!response.ok) {
    throw new Error(`HTTP error: ${response.status}`);
  }

  return true;
}
```

A successful DELETE response may have an empty body. Do not call `response.json()` unless the server actually returns JSON.

# 🗁 JSON with Local Storage

Browser local storage stores string values. JSON serialization makes it possible to store objects and arrays.

**Store an object**

```javascript
const user = {
  name: "Muhammad",
  age: 30,
  role: "Developer"
};

localStorage.setItem("user", JSON.stringify(user));
```

**Retrieve an object**

```javascript
const storedUser = localStorage.getItem("user");

const user = storedUser
  ? JSON.parse(storedUser)
  : null;

console.log(user);
```

**Store an array**

```javascript
const skills = [
  "JavaScript",
  "TypeScript",
  "Node.js"
];

localStorage.setItem("skills", JSON.stringify(skills));
```

**Retrieve an array**

```javascript
const storedSkills = localStorage.getItem("skills");

const skills = storedSkills
  ? JSON.parse(storedSkills)
  : [];

console.log(skills);
```

**Reusable storage functions**

```javascript
function saveJSON(key, value) {
  localStorage.setItem(key, JSON.stringify(value));
}

function loadJSON(key, fallback = null) {
  const value = localStorage.getItem(key);

  if (value === null) {
    return fallback;
  }

  try {
    return JSON.parse(value);
  } catch {
    return fallback;
  }
}

saveJSON("settings", {
  theme: "dark",
  language: "en"
});

const settings = loadJSON("settings", {});

console.log(settings);
```

Local storage is synchronous and stores strings. For larger datasets or structured storage requirements, IndexedDB may be more suitable.

# 🗁 JSON with Node.js

Node.js provides the same built-in `JSON` object available in browsers.

**Convert an object into JSON**

```javascript
const user = {
  name: "Muhammad",
  role: "Software Engineer"
};

const json = JSON.stringify(user, null, 2);

console.log(json);
```

**Read a JSON file**

```javascript
const fs = require("node:fs");

const json = fs.readFileSync("user.json", "utf8");

const user = JSON.parse(json);

console.log(user);
```

**Write a JSON file**

```javascript
const fs = require("node:fs");

const user = {
  name: "Muhammad",
  role: "Software Engineer"
};

fs.writeFileSync(
  "user.json",
  JSON.stringify(user, null, 2),
  "utf8"
);
```

**Asynchronous JSON file operations**

```javascript
const fs = require("node:fs/promises");

async function readUser() {
  const json = await fs.readFile("user.json", "utf8");

  return JSON.parse(json);
}

async function writeUser(user) {
  const json = JSON.stringify(user, null, 2);

  await fs.writeFile("user.json", json, "utf8");
}
```

For production applications, handle file-system errors and invalid JSON explicitly.

# 🗁 JSON Modules

JavaScript applications can import JSON files in supported environments.

In Node.js, JSON modules can be imported using module syntax:

```javascript
import config from "./config.json" with { type: "json" };

console.log(config);
```

The exact module-loading behavior depends on the JavaScript runtime and its configuration.

For browser applications, JSON files can also be fetched as resources:

```javascript
async function loadConfig() {
  const response = await fetch("/config.json");

  if (!response.ok) {
    throw new Error("Unable to load configuration");
  }

  return response.json();
}
```

# 🗁 Circular References

A circular reference occurs when an object references itself directly or indirectly.

```javascript
const user = {
  name: "Muhammad"
};

user.self = user;
```

Calling `JSON.stringify()` on this object throws a `TypeError` because JSON cannot represent circular references.

```javascript
JSON.stringify(user);
```

**Detecting circular references**

A `WeakSet` can track objects already visited during serialization.

```javascript
function safeStringify(value) {
  const seen = new WeakSet();

  return JSON.stringify(value, (key, currentValue) => {
    if (currentValue && typeof currentValue === "object") {
      if (seen.has(currentValue)) {
        return "[Circular]";
      }

      seen.add(currentValue);
    }

    return currentValue;
  }, 2);
}

const user = {
  name: "Muhammad"
};

user.self = user;

console.log(safeStringify(user));
```

This example replaces repeated object references with a marker. It is a simple diagnostic approach, not a complete general-purpose circular-reference serializer.

# 🗁 JSON Schema

JSON Schema is a separate specification used to describe and validate the structure of JSON data.

It can define:

* Required properties
* Data types
* String patterns
* Numeric limits
* Array constraints
* Nested object structures
* Allowed values
* Additional-property rules

Example schema:

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "type": "object",
  "properties": {
    "name": {
      "type": "string"
    },
    "age": {
      "type": "integer",
      "minimum": 0
    },
    "email": {
      "type": "string",
      "format": "email"
    }
  },
  "required": [
    "name",
    "age"
  ],
  "additionalProperties": false
}
```

JavaScript's built-in `JSON.parse()` checks JSON syntax, not application-specific schema rules.

Use a JSON Schema validator when structured data must satisfy a defined contract.

# 🗁 Common JSON Utility Functions

**Convert an object to formatted JSON**

```javascript
function toPrettyJSON(value) {
  return JSON.stringify(value, null, 2);
}

const user = {
  name: "Muhammad",
  age: 30
};

console.log(toPrettyJSON(user));
```

**Parse JSON with a fallback**

```javascript
function parseJSON(value, fallback = null) {
  try {
    return JSON.parse(value);
  } catch {
    return fallback;
  }
}

const result = parseJSON(
  '{"name":"Muhammad"}',
  {}
);

console.log(result);
```

**Check whether a string contains valid JSON**

```javascript
function isValidJSON(value) {
  if (typeof value !== "string") {
    return false;
  }

  try {
    JSON.parse(value);
    return true;
  } catch {
    return false;
  }
}

console.log(isValidJSON('{"name":"Muhammad"}'));
console.log(isValidJSON("{name: Muhammad}"));
```

This checks syntactic validity, not whether the parsed value matches a particular object structure.

**Clone JSON-compatible data**

```javascript
function cloneJSON(value) {
  return JSON.parse(JSON.stringify(value));
}

const original = {
  name: "Muhammad",
  skills: ["JavaScript", "TypeScript"]
};

const clone = cloneJSON(original);

console.log(clone);
```

Use this only when the value is compatible with JSON serialization.

**Remove undefined object properties**

```javascript
function removeUndefined(value) {
  return Object.fromEntries(
    Object.entries(value).filter(
      ([key, item]) => item !== undefined
    )
  );
}

const user = {
  name: "Muhammad",
  age: undefined,
  role: "Developer"
};

console.log(removeUndefined(user));
```

This example handles only top-level object properties.

# 🗁 Common JSON Mistakes

* Using single quotes around JSON strings.
* Leaving object keys unquoted.
* Adding trailing commas.
* Including comments in JSON documents.
* Attempting to serialize functions or `undefined` values.
* Forgetting that `JSON.parse()` returns JavaScript values, not JSON strings.
* Forgetting that `JSON.stringify()` returns a string.
* Assuming parsed date strings automatically become `Date` objects.
* Using `JSON.stringify()` as a universal deep-cloning solution.
* Ignoring circular references.
* Attempting to serialize `BigInt` without conversion.
* Assuming JSON parsing validates application-specific data structures.
* Calling `response.json()` when an HTTP response has no JSON body.
* Storing objects directly in local storage without serialization.
* Parsing untrusted or malformed JSON without error handling.
* Assuming JSON preserves JavaScript prototypes or special object types.

# 🗁 Best Practices

* Use valid JSON syntax with double-quoted keys and strings.
* Prefer `JSON.stringify()` and `JSON.parse()` over manual string construction.
* Use indentation when generating JSON for configuration files or debugging.
* Handle parsing errors with `try...catch`.
* Validate parsed data against the application's expected structure.
* Use explicit date conversion when restoring dates from JSON.
* Convert `BigInt` values to strings when preserving precision is important.
* Avoid serializing circular object graphs directly.
* Use `structuredClone()` when deep cloning supported JavaScript values.
* Set the `Content-Type: application/json` header when sending JSON in HTTP requests.
* Check HTTP response status before processing the response body.
* Use JSON Schema or another validation approach for external data.
* Avoid storing secrets or sensitive credentials in browser local storage.
* Keep API response structures consistent and predictable.

# 🗁 Quick Reference

| Operation | Syntax |
|---|---|
| Object to JSON | `JSON.stringify(object)` |
| Pretty JSON | `JSON.stringify(object, null, 2)` |
| JSON to object | `JSON.parse(json)` |
| Parse with reviver | `JSON.parse(json, reviver)` |
| Serialize with replacer | `JSON.stringify(value, replacer)` |
| Serialize with indentation | `JSON.stringify(value, null, 4)` |
| Check valid JSON syntax | `try { JSON.parse(value); } catch {}` |
| Deep clone supported values | `structuredClone(value)` |
| Serialize date | `date.toJSON()` |
| Fetch JSON response | `response.json()` |
| Store JSON in local storage | `localStorage.setItem(key, JSON.stringify(value))` |
| Read JSON from local storage | `JSON.parse(localStorage.getItem(key))` |
| Read JSON file in Node.js | `JSON.parse(fs.readFileSync(path, "utf8"))` |
| Write JSON file in Node.js | `fs.writeFileSync(path, JSON.stringify(value, null, 2))` |

# 🗁 Further Reading

* [MDN: JSON](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/JSON)
* [MDN: JSON.stringify()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/JSON/stringify)
* [MDN: JSON.parse()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/JSON/parse)
* [MDN: Working with JSON](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Scripting/JSON)
* [MDN: Using Fetch](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API/Using_Fetch)
* [MDN: structuredClone()](https://developer.mozilla.org/en-US/docs/Web/API/Window/structuredClone)
* [MDN: JSON Modules](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/import/with)
* [JSON Official Website](https://www.json.org/)
* [JSON Schema](https://json-schema.org/)
* [RFC 8259: The JSON Data Interchange Format](https://www.rfc-editor.org/rfc/rfc8259)
