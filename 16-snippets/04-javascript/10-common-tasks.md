# JavaScript Common Tasks

This document provides practical JavaScript snippets for common programming tasks encountered during web development, application development, data processing, and everyday scripting.

It focuses on reusable solutions using modern JavaScript syntax and built-in APIs.

# 🗁 Working with Variables

**Declare variables**

```javascript
const name = "Muhammad";
let age = 25;
var city = "Dhaka";
```

Prefer `const` by default and use `let` when reassignment is required. Avoid `var` in modern JavaScript.

**Swap two variables**

```javascript
let a = 10;
let b = 20;

[a, b] = [b, a];

console.log(a, b);
```

**Assign a default value**

```javascript
const username = inputName || "Guest";
```

Use nullish coalescing when only `null` and `undefined` should trigger the fallback.

```javascript
const username = inputName ?? "Guest";
```

**Check whether a variable exists**

```javascript
if (typeof username !== "undefined") {
  console.log(username);
}
```

**Check whether a value is null or undefined**

```javascript
if (value == null) {
  console.log("Value is null or undefined");
}
```

The loose equality comparison intentionally matches both `null` and `undefined`.

# 🗁 Working with Strings

**Convert to uppercase**

```javascript
const text = "hello world";

console.log(text.toUpperCase());
```

**Convert to lowercase**

```javascript
const text = "HELLO WORLD";

console.log(text.toLowerCase());
```

**Capitalize the first character**

```javascript
function capitalize(text) {
  if (text.length === 0) {
    return text;
  }

  return text.charAt(0).toUpperCase() + text.slice(1);
}

console.log(capitalize("javascript"));
```

**Capitalize every word**

```javascript
function capitalizeWords(text) {
  return text.replace(/\b\w/g, (character) => {
    return character.toUpperCase();
  });
}

console.log(capitalizeWords("hello javascript world"));
```

**Remove whitespace**

```javascript
const text = "  Hello World  ";

console.log(text.trim());
```

**Remove whitespace from the beginning**

```javascript
const text = "   Hello";

console.log(text.trimStart());
```

**Remove whitespace from the end**

```javascript
const text = "Hello   ";

console.log(text.trimEnd());
```

**Check whether a string contains text**

```javascript
const message = "JavaScript is powerful";

console.log(message.includes("powerful"));
```

**Check the beginning of a string**

```javascript
const url = "https://example.com";

console.log(url.startsWith("https://"));
```

**Check the end of a string**

```javascript
const filename = "document.pdf";

console.log(filename.endsWith(".pdf"));
```

**Replace text**

```javascript
const message = "Hello World";

console.log(message.replace("World", "JavaScript"));
```

**Replace all occurrences**

```javascript
const message = "apple apple apple";

console.log(message.replaceAll("apple", "orange"));
```

**Extract part of a string**

```javascript
const text = "JavaScript Programming";

console.log(text.slice(0, 10));
```

**Reverse a string**

```javascript
function reverseString(text) {
  return Array.from(text).reverse().join("");
}

console.log(reverseString("JavaScript"));
```

`Array.from()` handles Unicode code points better than splitting with `split("")`, although grapheme clusters containing multiple code points may still need `Intl.Segmenter`.

**Count characters**

```javascript
const text = "JavaScript";

console.log(text.length);
```

**Count words**

```javascript
function countWords(text) {
  const trimmed = text.trim();

  return trimmed === "" ? 0 : trimmed.split(/\s+/).length;
}

console.log(countWords("JavaScript is easy to learn"));
```

**Convert a string to an array**

```javascript
const text = "HTML,CSS,JavaScript";

const languages = text.split(",");

console.log(languages);
```

**Convert an array to a string**

```javascript
const languages = ["HTML", "CSS", "JavaScript"];

console.log(languages.join(", "));
```

# 🗁 Working with Numbers

**Convert a string to a number**

```javascript
const value = "150";

console.log(Number(value));
```

**Parse an integer**

```javascript
const value = "150px";

console.log(Number.parseInt(value, 10));
```

**Parse a floating-point number**

```javascript
const value = "19.99";

console.log(Number.parseFloat(value));
```

**Check whether a value is a number**

```javascript
console.log(typeof 100 === "number");
```

For stricter validation, use `Number.isFinite()`.

```javascript
console.log(Number.isFinite(100));
console.log(Number.isFinite(Infinity));
console.log(Number.isFinite(NaN));
```

**Check for an integer**

```javascript
console.log(Number.isInteger(100));
console.log(Number.isInteger(100.5));
```

**Round a number**

```javascript
console.log(Math.round(10.6));
```

**Round down**

```javascript
console.log(Math.floor(10.9));
```

**Round up**

```javascript
console.log(Math.ceil(10.1));
```

**Generate a random number**

```javascript
const random = Math.random();

console.log(random);
```

**Generate a random integer within a range**

```javascript
function randomInteger(min, max) {
  return Math.floor(Math.random() * (max - min + 1)) + min;
}

console.log(randomInteger(1, 100));
```

**Find the minimum and maximum**

```javascript
const numbers = [10, 20, 5, 40, 15];

console.log(Math.min(...numbers));
console.log(Math.max(...numbers));
```

**Calculate a percentage**

```javascript
function percentage(value, total) {
  if (total === 0) {
    return 0;
  }

  return (value / total) * 100;
}

console.log(percentage(25, 100));
```

**Format currency**

```javascript
const amount = 12500.5;

const formatted = new Intl.NumberFormat("en-BD", {
  style: "currency",
  currency: "BDT"
}).format(amount);

console.log(formatted);
```

**Format a number with commas**

```javascript
const number = 1234567.89;

console.log(
  new Intl.NumberFormat("en-US").format(number)
);
```

# 🗁 Working with Arrays

**Create an array**

```javascript
const languages = ["JavaScript", "TypeScript", "Python"];
```

**Access the first and last elements**

```javascript
const numbers = [10, 20, 30, 40];

console.log(numbers[0]);
console.log(numbers.at(-1));
```

**Add an element**

```javascript
const numbers = [10, 20];

numbers.push(30);

console.log(numbers);
```

**Remove the last element**

```javascript
const numbers = [10, 20, 30];

numbers.pop();

console.log(numbers);
```

**Add an element at the beginning**

```javascript
const numbers = [20, 30];

numbers.unshift(10);

console.log(numbers);
```

**Remove the first element**

```javascript
const numbers = [10, 20, 30];

numbers.shift();

console.log(numbers);
```

**Remove an element by index**

```javascript
const numbers = [10, 20, 30, 40];

numbers.splice(1, 1);

console.log(numbers);
```

**Find an element**

```javascript
const users = [
  { id: 1, name: "Ali" },
  { id: 2, name: "Sara" }
];

const user = users.find((item) => item.id === 2);

console.log(user);
```

**Find an element index**

```javascript
const numbers = [10, 20, 30];

console.log(numbers.findIndex((number) => number === 20));
```

**Check whether an array contains a value**

```javascript
const languages = ["JavaScript", "Python"];

console.log(languages.includes("JavaScript"));
```

**Remove duplicate values**

```javascript
const numbers = [1, 2, 2, 3, 3, 4];

const uniqueNumbers = [...new Set(numbers)];

console.log(uniqueNumbers);
```

**Merge arrays**

```javascript
const first = [1, 2, 3];
const second = [4, 5, 6];

const merged = [...first, ...second];

console.log(merged);
```

**Flatten a nested array**

```javascript
const numbers = [1, [2, 3], [4, [5, 6]]];

console.log(numbers.flat(Infinity));
```

**Sum array values**

```javascript
const numbers = [10, 20, 30, 40];

const total = numbers.reduce((sum, number) => {
  return sum + number;
}, 0);

console.log(total);
```

**Calculate an average**

```javascript
function average(numbers) {
  if (numbers.length === 0) {
    return 0;
  }

  const total = numbers.reduce((sum, number) => {
    return sum + number;
  }, 0);

  return total / numbers.length;
}

console.log(average([10, 20, 30, 40]));
```

**Find the largest array value**

```javascript
const numbers = [10, 50, 20, 80, 30];

console.log(Math.max(...numbers));
```

**Find the smallest array value**

```javascript
const numbers = [10, 50, 20, 80, 30];

console.log(Math.min(...numbers));
```

**Sort numbers**

```javascript
const numbers = [40, 10, 30, 20];

numbers.sort((a, b) => a - b);

console.log(numbers);
```

**Sort numbers in descending order**

```javascript
const numbers = [40, 10, 30, 20];

numbers.sort((a, b) => b - a);

console.log(numbers);
```

**Shuffle an array**

```javascript
function shuffleArray(array) {
  const result = [...array];

  for (let index = result.length - 1; index > 0; index--) {
    const randomIndex = Math.floor(Math.random() * (index + 1));

    [result[index], result[randomIndex]] = [
      result[randomIndex],
      result[index]
    ];
  }

  return result;
}

console.log(shuffleArray([1, 2, 3, 4, 5]));
```

This is the Fisher–Yates shuffle. For security-sensitive randomness, use `crypto.getRandomValues()` with an unbiased selection method.

# 🗁 Working with Objects

**Create an object**

```javascript
const user = {
  name: "Muhammad",
  age: 25,
  role: "Developer"
};
```

**Access object properties**

```javascript
console.log(user.name);
console.log(user["age"]);
```

**Add a property**

```javascript
user.email = "muhammad@example.com";
```

**Update a property**

```javascript
user.age = 26;
```

**Delete a property**

```javascript
delete user.role;
```

**Check whether a property exists**

```javascript
console.log("name" in user);
```

**Get object keys**

```javascript
console.log(Object.keys(user));
```

**Get object values**

```javascript
console.log(Object.values(user));
```

**Get object entries**

```javascript
console.log(Object.entries(user));
```

**Convert entries into an object**

```javascript
const entries = [
  ["name", "Muhammad"],
  ["role", "Developer"]
];

const user = Object.fromEntries(entries);

console.log(user);
```

**Merge objects**

```javascript
const first = {
  name: "Muhammad"
};

const second = {
  role: "Developer"
};

const user = {
  ...first,
  ...second
};

console.log(user);
```

**Clone an object**

```javascript
const original = {
  name: "Muhammad",
  role: "Developer"
};

const copy = { ...original };

console.log(copy);
```

Spread syntax creates a shallow copy. Nested objects remain shared references.

**Deep clone an object**

```javascript
const original = {
  name: "Muhammad",
  address: {
    city: "Dhaka"
  }
};

const copy = structuredClone(original);

copy.address.city = "Gazipur";

console.log(original.address.city);
console.log(copy.address.city);
```

`structuredClone()` supports many built-in data types and circular references, but it cannot clone every JavaScript value, such as functions.

**Freeze an object**

```javascript
const user = {
  name: "Muhammad"
};

Object.freeze(user);
```

Freezing prevents modification of an object's own properties, but it is shallow.

**Create an object from variables**

```javascript
const name = "Muhammad";
const role = "Developer";

const user = {
  name,
  role
};

console.log(user);
```

# 🗁 Working with Dates

**Get the current date and time**

```javascript
const now = new Date();

console.log(now);
```

**Get the current year**

```javascript
console.log(new Date().getFullYear());
```

**Get the current month**

```javascript
console.log(new Date().getMonth());
```

JavaScript months are zero-based: January is `0` and December is `11`.

**Get the current day**

```javascript
console.log(new Date().getDate());
```

**Get the weekday**

```javascript
console.log(new Date().getDay());
```

Sunday is `0` and Saturday is `6`.

**Format a date**

```javascript
const date = new Date();

console.log(
  new Intl.DateTimeFormat("en-BD", {
    dateStyle: "long"
  }).format(date)
);
```

**Format date and time**

```javascript
const date = new Date();

const formatted = new Intl.DateTimeFormat("en-BD", {
  dateStyle: "medium",
  timeStyle: "short"
}).format(date);

console.log(formatted);
```

**Convert a date to ISO format**

```javascript
const date = new Date();

console.log(date.toISOString());
```

**Add days to a date**

```javascript
function addDays(date, days) {
  const result = new Date(date);

  result.setDate(result.getDate() + days);

  return result;
}

console.log(addDays(new Date(), 7));
```

**Calculate the difference between dates**

```javascript
function daysBetween(firstDate, secondDate) {
  const difference = Math.abs(
    new Date(secondDate) - new Date(firstDate)
  );

  return Math.floor(difference / (1000 * 60 * 60 * 24));
}

console.log(daysBetween("2026-01-01", "2026-01-10"));
```

This calculates elapsed 24-hour periods, not necessarily calendar-day differences across daylight-saving transitions.

# 🗁 Working with JSON

**Convert an object to JSON**

```javascript
const user = {
  name: "Muhammad",
  age: 25
};

const json = JSON.stringify(user);

console.log(json);
```

**Convert JSON to an object**

```javascript
const json = '{"name":"Muhammad","age":25}';

const user = JSON.parse(json);

console.log(user);
```

**Format JSON with indentation**

```javascript
const user = {
  name: "Muhammad",
  role: "Developer"
};

console.log(JSON.stringify(user, null, 2));
```

**Safely parse JSON**

```javascript
function safeJSONParse(json) {
  try {
    return JSON.parse(json);
  } catch (error) {
    console.error("Invalid JSON:", error.message);

    return null;
  }
}

const result = safeJSONParse('{"name":"Muhammad"}');

console.log(result);
```

# 🗁 Working with Local Storage

Local Storage stores string data in the browser and persists it across browser sessions.

**Save data**

```javascript
localStorage.setItem("username", "Muhammad");
```

**Read data**

```javascript
const username = localStorage.getItem("username");

console.log(username);
```

**Remove data**

```javascript
localStorage.removeItem("username");
```

**Clear all data**

```javascript
localStorage.clear();
```

**Store an object**

```javascript
const user = {
  name: "Muhammad",
  role: "Developer"
};

localStorage.setItem("user", JSON.stringify(user));
```

**Retrieve an object**

```javascript
const storedUser = localStorage.getItem("user");

const user = storedUser ? JSON.parse(storedUser) : null;

console.log(user);
```

**Create reusable storage helpers**

```javascript
const storage = {
  set(key, value) {
    localStorage.setItem(key, JSON.stringify(value));
  },

  get(key) {
    const value = localStorage.getItem(key);

    return value === null ? null : JSON.parse(value);
  },

  remove(key) {
    localStorage.removeItem(key);
  },

  clear() {
    localStorage.clear();
  }
};

storage.set("settings", {
  theme: "dark",
  language: "en"
});

console.log(storage.get("settings"));
```

For production code, consider handling invalid stored JSON and browser storage exceptions.

# 🗁 Working with Session Storage

Session Storage stores string data for the lifetime of a page session.

**Save data**

```javascript
sessionStorage.setItem("token", "temporary-value");
```

**Read data**

```javascript
const token = sessionStorage.getItem("token");
```

**Remove data**

```javascript
sessionStorage.removeItem("token");
```

**Clear session storage**

```javascript
sessionStorage.clear();
```

Session Storage is isolated by origin and browser tab, with specific session behavior when tabs are duplicated or opened with an opener.

# 🗁 Working with Cookies

Cookies store small pieces of data associated with a website.

**Create a cookie**

```javascript
document.cookie = "username=Muhammad; path=/";
```

**Create a cookie with an expiration date**

```javascript
const expires = new Date();

expires.setDate(expires.getDate() + 7);

document.cookie =
  `username=Muhammad; expires=${expires.toUTCString()}; path=/`;
```

**Read cookies**

```javascript
console.log(document.cookie);
```

**Delete a cookie**

```javascript
document.cookie =
  "username=; expires=Thu, 01 Jan 1970 00:00:00 GMT; path=/";
```

JavaScript cannot read cookies marked `HttpOnly`. Authentication cookies should generally be managed by the server with appropriate `HttpOnly`, `Secure`, and `SameSite` attributes.

# 🗁 Working with the DOM

**Select an element**

```javascript
const element = document.querySelector("#app");
```

**Select multiple elements**

```javascript
const elements = document.querySelectorAll(".item");
```

**Change text content**

```javascript
document.querySelector("#title").textContent = "Hello JavaScript";
```

**Change HTML content**

```javascript
document.querySelector("#content").innerHTML = "<strong>Hello</strong>";
```

Only use `innerHTML` with trusted or properly sanitized HTML. Prefer `textContent` for plain text.

**Change an element's style**

```javascript
const element = document.querySelector("#box");

element.style.backgroundColor = "blue";
element.style.color = "white";
```

**Add a CSS class**

```javascript
element.classList.add("active");
```

**Remove a CSS class**

```javascript
element.classList.remove("active");
```

**Toggle a CSS class**

```javascript
element.classList.toggle("active");
```

**Check a CSS class**

```javascript
console.log(element.classList.contains("active"));
```

**Create an element**

```javascript
const heading = document.createElement("h1");

heading.textContent = "JavaScript";

document.body.appendChild(heading);
```

**Remove an element**

```javascript
document.querySelector("#message")?.remove();
```

**Add an attribute**

```javascript
const image = document.querySelector("img");

image.setAttribute("alt", "Profile image");
```

**Read an attribute**

```javascript
console.log(image.getAttribute("alt"));
```

# 🗁 Working with Events

**Handle a click event**

```javascript
const button = document.querySelector("#button");

button.addEventListener("click", () => {
  console.log("Button clicked");
});
```

**Handle input changes**

```javascript
const input = document.querySelector("#username");

input.addEventListener("input", (event) => {
  console.log(event.target.value);
});
```

**Handle form submission**

```javascript
const form = document.querySelector("#userForm");

form.addEventListener("submit", (event) => {
  event.preventDefault();

  console.log("Form submitted");
});
```

**Remove an event listener**

```javascript
function handleClick() {
  console.log("Clicked");
}

button.addEventListener("click", handleClick);

button.removeEventListener("click", handleClick);
```

The same function reference must be supplied when removing an event listener.

**Event delegation**

```javascript
const list = document.querySelector("#list");

list.addEventListener("click", (event) => {
  const button = event.target.closest("button");

  if (!button || !list.contains(button)) {
    return;
  }

  console.log("Clicked item:", button.dataset.id);
});
```

Event delegation is useful when handling events for many dynamically created child elements.

# 🗁 Working with Forms

**Get form values**

```javascript
const form = document.querySelector("#userForm");

const formData = new FormData(form);

const name = formData.get("name");
const email = formData.get("email");

console.log({ name, email });
```

**Convert form data to an object**

```javascript
const form = document.querySelector("#userForm");

const formData = new FormData(form);

const data = Object.fromEntries(formData.entries());

console.log(data);
```

This simple conversion does not preserve repeated field values. Use `formData.getAll(name)` when a field can have multiple values.

**Reset a form**

```javascript
document.querySelector("#userForm").reset();
```

**Validate an email format**

```javascript
function isValidEmail(email) {
  return /^[^\s@]+@[^\s@]+\.[^\s@]+$/.test(email);
}

console.log(isValidEmail("user@example.com"));
```

This is a basic format check, not complete email-address validation.

**Validate required fields**

```javascript
function validateForm(data) {
  const errors = {};

  if (!data.name?.trim()) {
    errors.name = "Name is required";
  }

  if (!data.email?.trim()) {
    errors.email = "Email is required";
  } else if (!isValidEmail(data.email)) {
    errors.email = "Invalid email format";
  }

  return errors;
}
```

# 🗁 Working with Regular Expressions

**Check whether a string contains only digits**

```javascript
const value = "123456";

console.log(/^\d+$/.test(value));
```

**Check an alphanumeric value**

```javascript
const value = "User123";

console.log(/^[a-zA-Z0-9]+$/.test(value));
```

**Extract numbers from a string**

```javascript
const text = "Order 123 costs 500 taka";

const numbers = text.match(/\d+/g);

console.log(numbers);
```

**Replace multiple spaces**

```javascript
const text = "Hello    JavaScript";

console.log(text.replace(/\s+/g, " "));
```

**Remove special characters**

```javascript
const text = "Hello@World!123";

console.log(text.replace(/[^a-zA-Z0-9 ]/g, ""));
```

**Validate a Bangladesh mobile number format**

```javascript
function isValidBangladeshMobile(number) {
  return /^01[3-9]\d{8}$/.test(number);
}

console.log(isValidBangladeshMobile("01712345678"));
```

This checks a common local mobile-number format, not whether the number is currently assigned or active.

# 🗁 Working with URLs

**Create a URL**

```javascript
const url = new URL("https://example.com/products");

console.log(url.hostname);
console.log(url.pathname);
console.log(url.protocol);
```

**Add query parameters**

```javascript
const url = new URL("https://example.com/search");

url.searchParams.set("q", "JavaScript");
url.searchParams.set("page", "1");

console.log(url.toString());
```

**Read query parameters**

```javascript
const url = new URL(window.location.href);

const search = url.searchParams.get("search");

console.log(search);
```

**Remove a query parameter**

```javascript
const url = new URL(window.location.href);

url.searchParams.delete("page");

console.log(url.toString());
```

**Check whether a URL uses HTTPS**

```javascript
function isHTTPS(value) {
  try {
    return new URL(value).protocol === "https:";
  } catch {
    return false;
  }
}

console.log(isHTTPS("https://example.com"));
```

# 🗁 Working with Asynchronous Tasks

**Create a delay**

```javascript
function delay(ms) {
  return new Promise((resolve) => {
    setTimeout(resolve, ms);
  });
}

async function execute() {
  console.log("Start");

  await delay(1000);

  console.log("Finished");
}

execute();
```

**Execute multiple tasks concurrently**

```javascript
async function loadData() {
  const [users, posts, products] = await Promise.all([
    fetch("/api/users").then((response) => response.json()),
    fetch("/api/posts").then((response) => response.json()),
    fetch("/api/products").then((response) => response.json())
  ]);

  return {
    users,
    posts,
    products
  };
}
```

For production code, check each response's `ok` property before parsing its body.

**Retry an asynchronous operation**

```javascript
async function retry(operation, attempts = 3) {
  let lastError;

  for (let attempt = 0; attempt < attempts; attempt++) {
    try {
      return await operation();
    } catch (error) {
      lastError = error;
    }
  }

  throw lastError;
}

retry(() => fetch("/api/users"))
  .then(console.log)
  .catch(console.error);
```

This basic helper retries every thrown error. A production implementation should classify retryable failures and avoid repeating non-idempotent operations without an appropriate strategy.

# 🗁 Working with Maps and Sets

**Create a Map**

```javascript
const userRoles = new Map();

userRoles.set("Muhammad", "Developer");
userRoles.set("Ali", "Designer");

console.log(userRoles.get("Muhammad"));
```

**Iterate over a Map**

```javascript
for (const [name, role] of userRoles) {
  console.log(name, role);
}
```

**Create a Set**

```javascript
const numbers = new Set([1, 2, 2, 3, 3, 4]);

console.log(numbers);
```

**Add and remove Set values**

```javascript
const languages = new Set();

languages.add("JavaScript");
languages.add("TypeScript");

languages.delete("JavaScript");

console.log(languages);
```

**Check a Set value**

```javascript
console.log(languages.has("TypeScript"));
```

# 🗁 Working with Clipboard

**Copy text to the clipboard**

```javascript
async function copyText(text) {
  try {
    await navigator.clipboard.writeText(text);

    console.log("Copied successfully");
  } catch (error) {
    console.error("Unable to copy:", error.message);
  }
}

copyText("Hello JavaScript");
```

Clipboard access generally requires a secure context and may require user interaction or browser permission.

**Read clipboard text**

```javascript
async function readClipboard() {
  try {
    const text = await navigator.clipboard.readText();

    console.log(text);
  } catch (error) {
    console.error("Unable to read clipboard:", error.message);
  }
}

readClipboard();
```

# 🗁 Working with the Browser

**Get the current URL**

```javascript
console.log(window.location.href);
```

**Reload the current page**

```javascript
window.location.reload();
```

**Navigate to another page**

```javascript
window.location.assign("https://example.com");
```

**Replace the current history entry**

```javascript
window.location.replace("https://example.com");
```

**Open a new tab**

```javascript
window.open("https://example.com", "_blank", "noopener,noreferrer");
```

**Get browser language**

```javascript
console.log(navigator.language);
```

**Check whether the browser is online**

```javascript
console.log(navigator.onLine);
```

The online property indicates the browser's network connectivity status as reported by the environment. It does not guarantee that a particular server or API is reachable.

**Get viewport dimensions**

```javascript
console.log(window.innerWidth);
console.log(window.innerHeight);
```

# 🗁 Working with Timers

**Execute code after a delay**

```javascript
setTimeout(() => {
  console.log("Executed after one second");
}, 1000);
```

**Execute code repeatedly**

```javascript
const intervalId = setInterval(() => {
  console.log("Running...");
}, 1000);
```

**Stop an interval**

```javascript
clearInterval(intervalId);
```

**Cancel a timeout**

```javascript
const timeoutId = setTimeout(() => {
  console.log("This will not execute");
}, 5000);

clearTimeout(timeoutId);
```

**Create a countdown**

```javascript
function countdown(seconds) {
  let remaining = seconds;

  const intervalId = setInterval(() => {
    console.log(remaining);

    remaining--;

    if (remaining < 0) {
      clearInterval(intervalId);
      console.log("Finished");
    }
  }, 1000);

  return intervalId;
}

countdown(5);
```

# 🗁 Working with Web Workers

Web Workers execute JavaScript in a background thread, separate from the main browser thread.

They are useful for CPU-intensive operations that should not block the user interface.

**Main JavaScript file**

```javascript
const worker = new Worker("./worker.js");

worker.postMessage({
  type: "calculate",
  value: 1000000
});

worker.addEventListener("message", (event) => {
  console.log("Worker result:", event.data);
});

worker.addEventListener("error", (event) => {
  console.error("Worker error:", event.message);
});
```

**worker.js**

```javascript
self.addEventListener("message", (event) => {
  const { type, value } = event.data;

  if (type === "calculate") {
    let total = 0;

    for (let index = 0; index < value; index++) {
      total += index;
    }

    self.postMessage(total);
  }
});
```

**Terminate a worker**

```javascript
worker.terminate();
```

Workers cannot directly access the DOM. They communicate with the main thread through messages.

# 🗁 Working with Files

**Read a text file**

```javascript
async function readTextFile(file) {
  return file.text();
}

const input = document.querySelector("#fileInput");

input.addEventListener("change", async () => {
  const file = input.files[0];

  if (!file) {
    return;
  }

  const text = await readTextFile(file);

  console.log(text);
});
```

**Read a file as a Data URL**

```javascript
function readFileAsDataURL(file) {
  return new Promise((resolve, reject) => {
    const reader = new FileReader();

    reader.onload = () => resolve(reader.result);
    reader.onerror = () => reject(reader.error);

    reader.readAsDataURL(file);
  });
}
```

**Download generated text**

```javascript
function downloadText(filename, content) {
  const blob = new Blob([content], {
    type: "text/plain"
  });

  const url = URL.createObjectURL(blob);

  const link = document.createElement("a");

  link.href = url;
  link.download = filename;

  document.body.appendChild(link);
  link.click();
  link.remove();

  URL.revokeObjectURL(url);
}

downloadText("notes.txt", "Hello JavaScript");
```

For large files or downloads where the browser needs additional time to consume the object URL, revoke it after the download has safely started or completed.

# 🗁 Working with Error Handling

**Create a custom error**

```javascript
class ValidationError extends Error {
  constructor(message) {
    super(message);

    this.name = "ValidationError";
  }
}

throw new ValidationError("Invalid input");
```

**Handle different error types**

```javascript
try {
  throw new TypeError("Invalid data");
} catch (error) {
  if (error instanceof TypeError) {
    console.error("Type error:", error.message);
  } else {
    console.error("Unexpected error:", error.message);
  }
}
```

**Create a reusable validation function**

```javascript
function validateUsername(username) {
  if (typeof username !== "string") {
    throw new TypeError("Username must be a string");
  }

  if (username.trim().length < 3) {
    throw new Error("Username must contain at least three characters");
  }

  return true;
}

try {
  validateUsername("Muhammad");
  console.log("Valid username");
} catch (error) {
  console.error(error.message);
}
```

# 🗁 Working with Internationalization

The `Intl` API provides locale-sensitive formatting for numbers, dates, currencies, and text.

**Format a number**

```javascript
const number = 1234567.89;

console.log(
  new Intl.NumberFormat("en-US").format(number)
);
```

**Format currency**

```javascript
const amount = 2500;

console.log(
  new Intl.NumberFormat("en-BD", {
    style: "currency",
    currency: "BDT"
  }).format(amount)
);
```

**Format a date**

```javascript
const date = new Date();

console.log(
  new Intl.DateTimeFormat("bn-BD", {
    dateStyle: "full"
  }).format(date)
);
```

**Format a relative time**

```javascript
const relativeTime = new Intl.RelativeTimeFormat("en", {
  numeric: "auto"
});

console.log(relativeTime.format(-1, "day"));
console.log(relativeTime.format(2, "week"));
```

# 🗁 Working with Random Values

**Generate a random array element**

```javascript
function randomElement(array) {
  if (array.length === 0) {
    return undefined;
  }

  const index = Math.floor(Math.random() * array.length);

  return array[index];
}

console.log(randomElement(["Red", "Green", "Blue"]));
```

**Generate a random hexadecimal color**

```javascript
function randomColor() {
  return `#${Math.floor(Math.random() * 16777215)
    .toString(16)
    .padStart(6, "0")}`;
}

console.log(randomColor());
```

**Generate a unique identifier**

```javascript
const id = crypto.randomUUID();

console.log(id);
```

`crypto.randomUUID()` is available in secure contexts in supporting browsers and modern JavaScript runtimes.

**Generate a cryptographically secure random integer**

```javascript
function secureRandomInteger(min, max) {
  if (
    !Number.isSafeInteger(min) ||
    !Number.isSafeInteger(max) ||
    min > max
  ) {
    throw new RangeError("Invalid integer range");
  }

  const range = max - min + 1;

  if (range > 2 ** 32) {
    throw new RangeError("Range is too large");
  }

  const values = new Uint32Array(1);
  const limit = Math.floor(2 ** 32 / range) * range;

  let value;

  do {
    crypto.getRandomValues(values);
    value = values[0];
  } while (value >= limit);

  return min + (value % range);
}

console.log(secureRandomInteger(1, 100));
```

The rejection-sampling approach avoids modulo bias for the supported range.

# 🗁 Working with Data Transformation

**Convert an array of objects into an object keyed by ID**

```javascript
const users = [
  { id: 1, name: "Ali" },
  { id: 2, name: "Sara" },
  { id: 3, name: "John" }
];

const userMap = Object.fromEntries(
  users.map((user) => [user.id, user])
);

console.log(userMap);
```

**Group array objects by a property**

```javascript
const users = [
  { name: "Ali", role: "Developer" },
  { name: "Sara", role: "Designer" },
  { name: "John", role: "Developer" }
];

const grouped = Object.groupBy(users, (user) => user.role);

console.log(grouped);
```

`Object.groupBy()` is available in modern JavaScript environments.

**Transform an array into a Map**

```javascript
const users = [
  { id: 1, name: "Ali" },
  { id: 2, name: "Sara" }
];

const userMap = new Map(
  users.map((user) => [user.id, user])
);

console.log(userMap.get(1));
```

**Remove falsy values**

```javascript
const values = [0, 1, false, 2, "", 3, null, undefined];

const filtered = values.filter(Boolean);

console.log(filtered);
```

This removes all falsy values, including `0`, `false`, and empty strings. It should not be used when those values are valid data.

**Convert an array of strings to lowercase**

```javascript
const languages = ["JAVASCRIPT", "TYPESCRIPT", "PYTHON"];

const result = languages.map((language) => {
  return language.toLowerCase();
});

console.log(result);
```

# 🗁 Working with Performance

**Measure execution time**

```javascript
console.time("calculation");

let total = 0;

for (let index = 0; index < 1000000; index++) {
  total += index;
}

console.timeEnd("calculation");
```

**Measure time with performance.now()**

```javascript
const start = performance.now();

let total = 0;

for (let index = 0; index < 1000000; index++) {
  total += index;
}

const end = performance.now();

console.log(`Execution time: ${end - start} ms`);
```

`performance.now()` provides a high-resolution timestamp suitable for measuring elapsed time.

**Debounce a function**

Debouncing delays execution until a specified period has passed without another invocation.

```javascript
function debounce(callback, delay) {
  let timeoutId;

  return function (...args) {
    clearTimeout(timeoutId);

    timeoutId = setTimeout(() => {
      callback.apply(this, args);
    }, delay);
  };
}

const search = debounce((value) => {
  console.log("Searching:", value);
}, 500);

document.querySelector("#search").addEventListener("input", (event) => {
  search(event.target.value);
});
```

**Throttle a function**

Throttling limits how frequently a function can execute.

```javascript
function throttle(callback, delay) {
  let lastExecution = 0;

  return function (...args) {
    const now = Date.now();

    if (now - lastExecution >= delay) {
      lastExecution = now;

      callback.apply(this, args);
    }
  };
}

const handleScroll = throttle(() => {
  console.log("Scroll event handled");
}, 500);

window.addEventListener("scroll", handleScroll);
```

# 🗁 Working with Modules

**Export a function**

```javascript
export function add(a, b) {
  return a + b;
}
```

**Import a function**

```javascript
import { add } from "./math.js";

console.log(add(10, 20));
```

**Default export**

```javascript
export default function greet(name) {
  return `Hello, ${name}`;
}
```

**Import a default export**

```javascript
import greet from "./greet.js";

console.log(greet("Muhammad"));
```

**Dynamic import**

```javascript
async function loadModule() {
  const module = await import("./math.js");

  console.log(module.add(10, 20));
}

loadModule();
```

Dynamic imports are useful for loading modules only when required.

# 🗁 Practical Utility Functions

**Check whether a value is empty**

```javascript
function isEmpty(value) {
  if (value == null) {
    return true;
  }

  if (typeof value === "string" || Array.isArray(value)) {
    return value.length === 0;
  }

  if (value instanceof Map || value instanceof Set) {
    return value.size === 0;
  }

  if (typeof value === "object") {
    return Object.keys(value).length === 0;
  }

  return false;
}

console.log(isEmpty(""));
console.log(isEmpty([]));
console.log(isEmpty({}));
```

This function checks common collection types. It does not treat numbers, booleans, or whitespace-only strings as empty.

**Clamp a number within a range**

```javascript
function clamp(value, min, max) {
  return Math.min(Math.max(value, min), max);
}

console.log(clamp(150, 0, 100));
```

**Convert bytes to a readable size**

```javascript
function formatBytes(bytes, decimals = 2) {
  if (bytes === 0) {
    return "0 Bytes";
  }

  if (!Number.isFinite(bytes) || bytes < 0) {
    throw new RangeError("Bytes must be a non-negative finite number");
  }

  const units = ["Bytes", "KB", "MB", "GB", "TB"];

  const index = Math.min(
    Math.floor(Math.log(bytes) / Math.log(1024)),
    units.length - 1
  );

  const size = bytes / Math.pow(1024, index);

  return `${size.toFixed(decimals)} ${units[index]}`;
}

console.log(formatBytes(1048576));
```

**Convert camelCase to kebab-case**

```javascript
function camelToKebab(text) {
  return text
    .replace(/([a-z0-9])([A-Z])/g, "$1-$2")
    .toLowerCase();
}

console.log(camelToKebab("backgroundColor"));
```

**Convert kebab-case to camelCase**

```javascript
function kebabToCamel(text) {
  return text.replace(/-([a-z])/g, (_, character) => {
    return character.toUpperCase();
  });
}

console.log(kebabToCamel("background-color"));
```

**Convert a value to a slug**

```javascript
function slugify(text) {
  return text
    .normalize("NFKD")
    .replace(/[\u0300-\u036f]/g, "")
    .toLowerCase()
    .trim()
    .replace(/[^a-z0-9]+/g, "-")
    .replace(/^-+|-+$/g, "");
}

console.log(slugify("JavaScript Common Tasks"));
```

This example targets Latin-based slugs. Applications that need Bengali or other non-Latin characters should use a Unicode-aware slugging strategy.

**Wait for a condition**

```javascript
async function waitForCondition(
  condition,
  interval = 100,
  timeout = 5000
) {
  const start = Date.now();

  while (!condition()) {
    if (Date.now() - start >= timeout) {
      throw new Error("Condition timed out");
    }

    await new Promise((resolve) => setTimeout(resolve, interval));
  }

  return true;
}
```

Use this utility only when polling is appropriate. Event-driven notification is generally preferable when an API or browser event is available.

# 🗁 Common Mistakes

* Using `var` instead of `const` or `let` unnecessarily.
* Mutating arrays or objects when an immutable transformation is expected.
* Comparing objects by value using `===`.
* Using `==` without understanding type coercion.
* Forgetting that `sort()` mutates an array and sorts values as strings by default.
* Using `JSON.parse()` without handling invalid JSON.
* Forgetting that `localStorage` stores strings.
* Assuming `fetch()` rejects for HTTP error status codes.
* Reading a Fetch response body more than once.
* Using `innerHTML` with untrusted data.
* Forgetting to remove event listeners when they are no longer needed.
* Assuming `setTimeout()` executes at an exact time.
* Using `Math.random()` for security-sensitive values.
* Assuming spread syntax performs a deep copy.
* Ignoring time-zone differences when working with dates.
* Retrying non-idempotent requests without considering duplicate operations.
* Assuming browser APIs are available in Node.js.
* Ignoring browser compatibility when using newer JavaScript features.

# 🗁 Best Practices

* Prefer `const` for values that are not reassigned.
* Use `let` when reassignment is necessary.
* Prefer modern array methods for readable data transformations.
* Use `Map` and `Set` when their semantics fit the problem.
* Use `structuredClone()` when a supported deep clone is required.
* Use `URL` and `URLSearchParams` instead of manually building URL strings.
* Use `Intl` for locale-sensitive formatting.
* Use `async` and `await` for readable asynchronous code.
* Handle errors explicitly.
* Validate external data before processing it.
* Avoid mutating shared state unexpectedly.
* Use event delegation for large or dynamic collections of elements.
* Prefer `textContent` for inserting plain text into the DOM.
* Clean up timers, listeners, object URLs, and other resources when finished.
* Check browser and runtime compatibility for newer APIs.
* Keep utility functions small, reusable, and focused.
* Write tests for functions that handle important application logic.

# 🗁 Quick Reference

| Task | JavaScript API |
|---|---|
| Convert to string | `String(value)` |
| Convert to number | `Number(value)` |
| Parse integer | `Number.parseInt(value, 10)` |
| Parse decimal | `Number.parseFloat(value)` |
| Check finite number | `Number.isFinite(value)` |
| Round number | `Math.round(value)` |
| Generate random value | `Math.random()` |
| Format number | `Intl.NumberFormat()` |
| Format date | `Intl.DateTimeFormat()` |
| Convert to JSON | `JSON.stringify()` |
| Parse JSON | `JSON.parse()` |
| Clone structured data | `structuredClone()` |
| Get object keys | `Object.keys()` |
| Get object values | `Object.values()` |
| Get object entries | `Object.entries()` |
| Convert entries to object | `Object.fromEntries()` |
| Remove duplicates | `new Set(array)` |
| Flatten array | `array.flat()` |
| Find array element | `array.find()` |
| Filter array | `array.filter()` |
| Transform array | `array.map()` |
| Aggregate array | `array.reduce()` |
| Create query parameters | `new URLSearchParams()` |
| Generate UUID | `crypto.randomUUID()` |
| Copy to clipboard | `navigator.clipboard.writeText()` |
| Save browser data | `localStorage.setItem()` |
| Read browser data | `localStorage.getItem()` |
| Select DOM element | `document.querySelector()` |
| Create DOM element | `document.createElement()` |
| Add event listener | `addEventListener()` |
| Delay execution | `setTimeout()` |
| Repeat execution | `setInterval()` |
| Measure performance | `performance.now()` |
| Load module dynamically | `import()` |

# 🗁 Further Reading

* [MDN: JavaScript Guide](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide)
* [MDN: JavaScript Reference](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference)
* [MDN: Array](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array)
* [MDN: String](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/String)
* [MDN: Number](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number)
* [MDN: Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)
* [MDN: Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date)
* [MDN: Map](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Map)
* [MDN: Set](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Set)
* [MDN: Intl](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Intl)
* [MDN: DOM API](https://developer.mozilla.org/en-US/docs/Web/API/Document_Object_Model)
* [MDN: Fetch API](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API)
* [MDN: Web Storage API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Storage_API)
* [MDN: Clipboard API](https://developer.mozilla.org/en-US/docs/Web/API/Clipboard_API)
* [MDN: Web Workers API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Workers_API)
* [MDN: Web APIs](https://developer.mozilla.org/en-US/docs/Web/API)
