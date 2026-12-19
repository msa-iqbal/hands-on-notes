# JavaScript Objects

JavaScript objects are collections of key-value pairs used to represent structured data and model real-world entities. They allow developers to group related properties and methods into a single value.

Objects are fundamental to JavaScript and are widely used in application development, API communication, configuration, data manipulation, and object-oriented programming.

# 🗁 Creating Objects

The most common way to create an object is with an object literal.

```javascript
const user = {
  name: "Muhammad",
  age: 30,
  email: "user@example.com",
  isActive: true
};

console.log(user);
```

An object contains properties. Each property consists of a key and a value.

```javascript
const product = {
  name: "Laptop",
  price: 85000,
  inStock: true
};
```

Property keys are usually strings or symbols. Property values can be any JavaScript data type, including strings, numbers, booleans, arrays, functions, and other objects.

# 🗁 Accessing Object Properties

JavaScript provides two primary ways to access object properties.

**Dot notation**

Use dot notation when the property name is a valid identifier.

```javascript
const user = {
  name: "Muhammad",
  age: 30
};

console.log(user.name);
console.log(user.age);
```

**Bracket notation**

Use bracket notation when the property name contains spaces, special characters, or is stored in a variable.

```javascript
const user = {
  name: "Muhammad",
  "first name": "Muhammad",
  "user-role": "developer"
};

console.log(user["name"]);
console.log(user["first name"]);
console.log(user["user-role"]);
```

Bracket notation is also useful for dynamic property access.

```javascript
const property = "name";

const user = {
  name: "Muhammad",
  age: 30
};

console.log(user[property]);
```

# 🗁 Adding and Updating Properties

Assign a value to a property to create it or update its existing value.

```javascript
const user = {
  name: "Muhammad"
};

// Add a new property
user.age = 30;

// Update an existing property
user.name = "Iqbal";

console.log(user);
```

Use bracket notation for dynamic property names.

```javascript
const user = {};

const property = "email";

user[property] = "user@example.com";

console.log(user);
```

# 🗁 Removing Properties

Use the `delete` operator to remove an object's property.

```javascript
const user = {
  name: "Muhammad",
  age: 30,
  email: "user@example.com"
};

delete user.email;

console.log(user);
```

The `delete` operator returns `true` when the property is successfully deleted or does not exist. It does not delete variables or local bindings.

```javascript
const user = {
  name: "Muhammad"
};

console.log(delete user.name); // true
console.log(delete user.age);  // true
```

# 🗁 Checking Whether a Property Exists

Use the `in` operator to check whether a property exists in an object or its prototype chain.

```javascript
const user = {
  name: "Muhammad",
  age: 30
};

console.log("name" in user);  // true
console.log("email" in user); // false
```

Use `Object.hasOwn()` to check whether a property belongs directly to the object rather than being inherited.

```javascript
const user = {
  name: "Muhammad"
};

console.log(Object.hasOwn(user, "name"));  // true
console.log(Object.hasOwn(user, "email")); // false
```

This distinction matters when working with objects that inherit properties from other objects.

```javascript
const parent = {
  role: "developer"
};

const child = Object.create(parent);

child.name = "Muhammad";

console.log("role" in child);                  // true
console.log(Object.hasOwn(child, "role"));     // false
console.log(Object.hasOwn(child, "name"));     // true
```

# 🗁 Object Property Values

Object properties can contain different data types.

```javascript
const user = {
  name: "Muhammad",
  age: 30,
  isActive: true,
  skills: ["JavaScript", "TypeScript", "Node.js"],
  address: {
    city: "Dhaka",
    country: "Bangladesh"
  },
  greet: function () {
    console.log("Hello!");
  }
};
```

Access nested properties using chained dot notation.

```javascript
console.log(user.address.city);
console.log(user.skills[0]);

user.greet();
```

# 🗁 Nested Objects

An object can contain another object as a property value.

```javascript
const employee = {
  id: 101,
  name: "Rahim",
  department: {
    name: "IT",
    location: "Dhaka"
  },
  contact: {
    email: "rahim@example.com",
    phone: "0123456789"
  }
};

console.log(employee.department.name);
console.log(employee.contact.email);
```

Nested objects are useful for representing hierarchical data.

**Updating nested properties**

```javascript
employee.department.name = "Engineering";

employee.contact.phone = "01999999999";

console.log(employee);
```

**Adding nested properties**

```javascript
employee.department.manager = "Karim";

console.log(employee.department);
```

# 🗁 Optional Chaining

Optional chaining (`?.`) safely accesses nested properties when an intermediate value may be `null` or `undefined`.

Without optional chaining, accessing a property of a missing object can throw a `TypeError`.

```javascript
const user = {
  name: "Muhammad",
  address: null
};

// console.log(user.address.city); // TypeError

console.log(user.address?.city); // undefined
```

It also works with deeply nested properties.

```javascript
const response = {
  data: {
    user: {
      name: "Muhammad"
    }
  }
};

console.log(response.data?.user?.name);
console.log(response.data?.profile?.email); // undefined
```

Optional chaining can be used with methods and array access.

```javascript
const user = {
  greet() {
    return "Hello!";
  }
};

console.log(user.greet?.());

const users = ["Rahim", "Karim"];

console.log(users?.[0]);
```

Optional chaining does not replace validation when a value is required. It simply returns `undefined` when the optional access cannot continue.

# 🗁 Nullish Coalescing with Objects

The nullish coalescing operator (`??`) provides a fallback only when the left-hand value is `null` or `undefined`.

```javascript
const user = {
  name: "Muhammad",
  nickname: null
};

const displayName = user.nickname ?? user.name;

console.log(displayName); // Muhammad
```

Unlike the logical OR operator (`||`), nullish coalescing preserves valid falsy values such as `0`, `false`, and an empty string.

```javascript
const settings = {
  retryCount: 0,
  isEnabled: false,
  theme: ""
};

console.log(settings.retryCount ?? 3); // 0
console.log(settings.isEnabled ?? true); // false
console.log(settings.theme ?? "light"); // ""
```

# 🗁 Object Methods

An object method is a function stored as an object property.

```javascript
const user = {
  name: "Muhammad",

  greet() {
    return `Hello, ${this.name}!`;
  }
};

console.log(user.greet());
```

**Method shorthand**

```javascript
const calculator = {
  add(a, b) {
    return a + b;
  },

  subtract(a, b) {
    return a - b;
  },

  multiply(a, b) {
    return a * b;
  }
};

console.log(calculator.add(10, 5));
console.log(calculator.subtract(10, 5));
console.log(calculator.multiply(10, 5));
```

**Methods using function expressions**

```javascript
const user = {
  name: "Muhammad",

  greet: function () {
    return `Hello, ${this.name}!`;
  }
};

console.log(user.greet());
```

# 🗁 The `this` Keyword

The `this` keyword refers to the object associated with a function invocation. In a regular object method call, `this` refers to the object before the dot.

```javascript
const user = {
  name: "Muhammad",

  greet() {
    console.log(`Hello, ${this.name}!`);
  }
};

user.greet(); // Hello, Muhammad!
```

**Losing the method context**

When a method is assigned to another variable and called independently, its `this` value may no longer refer to the original object.

```javascript
const user = {
  name: "Muhammad",

  greet() {
    return this.name;
  }
};

const greet = user.greet;

console.log(greet()); // undefined in strict mode
```

**Arrow functions and `this`**

Arrow functions do not create their own `this`. They capture `this` from the surrounding lexical scope.

Avoid using arrow functions as object methods when the method needs to access the object through `this`.

```javascript
const user = {
  name: "Muhammad",

  greet: () => {
    console.log(this.name);
  }
};

user.greet(); // Does not refer to user.name
```

Use method shorthand or regular function expressions when object-method `this` behavior is required.

# 🗁 Object Destructuring

Destructuring extracts properties from an object into variables.

```javascript
const user = {
  name: "Muhammad",
  age: 30,
  email: "user@example.com"
};

const { name, age, email } = user;

console.log(name);
console.log(age);
console.log(email);
```

**Renaming variables**

```javascript
const user = {
  name: "Muhammad",
  age: 30
};

const { name: userName, age: userAge } = user;

console.log(userName);
console.log(userAge);
```

**Default values**

```javascript
const user = {
  name: "Muhammad"
};

const { name, role = "Developer" } = user;

console.log(name);
console.log(role);
```

A default value is used when the property is `undefined`, not when it is explicitly `null`.

**Nested destructuring**

```javascript
const employee = {
  name: "Rahim",
  department: {
    name: "IT",
    location: "Dhaka"
  }
};

const {
  department: {
    name: departmentName,
    location
  }
} = employee;

console.log(departmentName);
console.log(location);
```

**Destructuring in function parameters**

```javascript
function displayUser({ name, age }) {
  console.log(`${name} is ${age} years old.`);
}

const user = {
  name: "Muhammad",
  age: 30
};

displayUser(user);
```

**Rest properties**

The rest syntax collects remaining properties into a new object.

```javascript
const user = {
  name: "Muhammad",
  age: 30,
  email: "user@example.com",
  role: "Developer"
};

const { name, ...otherDetails } = user;

console.log(name);
console.log(otherDetails);
```

# 🗁 Object Spread Syntax

The spread syntax (`...`) expands an object's own enumerable properties into another object.

**Copying an object**

```javascript
const user = {
  name: "Muhammad",
  age: 30
};

const copiedUser = { ...user };

console.log(copiedUser);
```

This creates a shallow copy, not a completely independent deep copy.

**Merging objects**

```javascript
const personalInfo = {
  name: "Muhammad",
  age: 30
};

const professionalInfo = {
  role: "Software Engineer",
  experience: 5
};

const user = {
  ...personalInfo,
  ...professionalInfo
};

console.log(user);
```

**Overriding properties**

When multiple objects contain the same property, the later property value takes precedence.

```javascript
const defaultSettings = {
  theme: "light",
  language: "en",
  notifications: true
};

const userSettings = {
  theme: "dark"
};

const settings = {
  ...defaultSettings,
  ...userSettings
};

console.log(settings);
```

**Adding properties while copying**

```javascript
const user = {
  name: "Muhammad",
  age: 30
};

const updatedUser = {
  ...user,
  role: "Developer",
  isActive: true
};

console.log(updatedUser);
```

# 🗁 Object.assign()

`Object.assign()` copies enumerable own properties from one or more source objects into a target object.

```javascript
const source = {
  name: "Muhammad",
  age: 30
};

const target = {};

Object.assign(target, source);

console.log(target);
```

**Merging objects**

```javascript
const defaults = {
  theme: "light",
  language: "en"
};

const preferences = {
  theme: "dark"
};

const settings = Object.assign({}, defaults, preferences);

console.log(settings);
```

Both `Object.assign()` and object spread perform shallow copying.

# 🗁 Object.keys()

`Object.keys()` returns an array containing an object's own enumerable string-keyed property names.

```javascript
const user = {
  name: "Muhammad",
  age: 30,
  role: "Developer"
};

const keys = Object.keys(user);

console.log(keys);
```

**Iterating over keys**

```javascript
const user = {
  name: "Muhammad",
  age: 30,
  role: "Developer"
};

Object.keys(user).forEach((key) => {
  console.log(key);
});
```

# 🗁 Object.values()

`Object.values()` returns an array containing an object's own enumerable string-keyed property values.

```javascript
const user = {
  name: "Muhammad",
  age: 30,
  role: "Developer"
};

const values = Object.values(user);

console.log(values);
```

**Iterating over values**

```javascript
Object.values(user).forEach((value) => {
  console.log(value);
});
```

# 🗁 Object.entries()

`Object.entries()` returns an array of an object's own enumerable string-keyed key-value pairs.

```javascript
const user = {
  name: "Muhammad",
  age: 30,
  role: "Developer"
};

const entries = Object.entries(user);

console.log(entries);
```

Each entry is an array containing the property key and its value.

**Iterating over entries**

```javascript
Object.entries(user).forEach(([key, value]) => {
  console.log(`${key}: ${value}`);
});
```

**Converting entries into another object**

```javascript
const entries = [
  ["name", "Muhammad"],
  ["age", 30],
  ["role", "Developer"]
];

const user = Object.fromEntries(entries);

console.log(user);
```

# 🗁 Object.fromEntries()

`Object.fromEntries()` transforms an iterable of key-value pairs into an object.

```javascript
const entries = [
  ["name", "Muhammad"],
  ["age", 30],
  ["isActive", true]
];

const user = Object.fromEntries(entries);

console.log(user);
```

It is useful when transforming objects or converting data structures into objects.

**Transforming object values**

```javascript
const prices = {
  laptop: 85000,
  monitor: 25000,
  keyboard: 3000
};

const discountedPrices = Object.fromEntries(
  Object.entries(prices).map(([product, price]) => [
    product,
    price * 0.9
  ])
);

console.log(discountedPrices);
```

# 🗁 Object.freeze()

`Object.freeze()` prevents changes to an object's own properties. It prevents adding, deleting, or modifying existing properties.

```javascript
const user = {
  name: "Muhammad",
  age: 30
};

Object.freeze(user);

user.name = "Rahim";
user.email = "user@example.com";
delete user.age;

console.log(user);
```

The object remains unchanged.

Check whether an object is frozen:

```javascript
console.log(Object.isFrozen(user)); // true
```

**Important:** `Object.freeze()` is shallow. Nested objects are not automatically frozen.

```javascript
const user = {
  name: "Muhammad",
  address: {
    city: "Dhaka"
  }
};

Object.freeze(user);

user.address.city = "Gazipur";

console.log(user.address.city); // Gazipur
```

To freeze nested objects, each nested object must also be frozen.

# 🗁 Object.seal()

`Object.seal()` prevents adding or deleting properties but allows updating existing writable properties.

```javascript
const user = {
  name: "Muhammad",
  age: 30
};

Object.seal(user);

user.name = "Rahim";
user.email = "user@example.com";
delete user.age;

console.log(user);
```

The existing `name` property can be updated, but adding `email` and deleting `age` are prevented.

Check whether an object is sealed:

```javascript
console.log(Object.isSealed(user)); // true
```

Like `Object.freeze()`, sealing is shallow.

# 🗁 Object.preventExtensions()

`Object.preventExtensions()` prevents new properties from being added to an object.

Existing properties can still be updated or deleted if their property descriptors allow it.

```javascript
const user = {
  name: "Muhammad",
  age: 30
};

Object.preventExtensions(user);

user.name = "Rahim";
user.email = "user@example.com";

console.log(user);
```

Check whether an object is extensible:

```javascript
console.log(Object.isExtensible(user)); // false
```

# 🗁 Comparing Object Mutability Methods

| Method | Add properties | Delete properties | Update existing properties |
|---|---|---|---|
| `Object.freeze()` | No | No | No |
| `Object.seal()` | No | No | Yes, if writable |
| `Object.preventExtensions()` | No | Yes, if configurable | Yes, if writable |

These methods affect the object itself. They do not automatically protect nested objects.

# 🗁 Object Property Descriptors

JavaScript properties have descriptors that control their behavior.

A data property descriptor can contain:

* `value`: The property's value.
* `writable`: Whether the value can be changed.
* `enumerable`: Whether the property appears in operations such as `Object.keys()`.
* `configurable`: Whether the property can be deleted or its descriptor changed.

**Getting a property descriptor**

```javascript
const user = {
  name: "Muhammad"
};

const descriptor = Object.getOwnPropertyDescriptor(user, "name");

console.log(descriptor);
```

**Defining a property**

Use `Object.defineProperty()` to define a property with specific descriptor settings.

```javascript
const user = {};

Object.defineProperty(user, "name", {
  value: "Muhammad",
  writable: false,
  enumerable: true,
  configurable: false
});

console.log(user.name);
```

The property cannot be reassigned, deleted, or reconfigured.

**Defining multiple properties**

```javascript
const user = {};

Object.defineProperties(user, {
  name: {
    value: "Muhammad",
    writable: true,
    enumerable: true,
    configurable: true
  },

  role: {
    value: "Developer",
    writable: false,
    enumerable: true,
    configurable: false
  }
});

console.log(user);
```

# 🗁 Getters and Setters

Getters and setters allow properties to execute functions when accessed or assigned.

**Getter**

A getter calculates or returns a value when a property is accessed.

```javascript
const user = {
  firstName: "Muhammad",
  lastName: "Iqbal",

  get fullName() {
    return `${this.firstName} ${this.lastName}`;
  }
};

console.log(user.fullName);
```

**Setter**

A setter executes a function when a property is assigned.

```javascript
const user = {
  firstName: "Muhammad",
  lastName: "Iqbal",

  get fullName() {
    return `${this.firstName} ${this.lastName}`;
  },

  set fullName(value) {
    const [firstName, ...lastName] = value.split(" ");

    this.firstName = firstName;
    this.lastName = lastName.join(" ");
  }
};

user.fullName = "Rahim Ahmed";

console.log(user.firstName);
console.log(user.lastName);
console.log(user.fullName);
```

Getters and setters are useful for computed properties, validation, and controlled property access.

# 🗁 Computed Property Names

Computed property names allow property keys to be created dynamically using expressions.

```javascript
const property = "name";

const user = {
  [property]: "Muhammad",
  ["user" + "Role"]: "Developer"
};

console.log(user.name);
console.log(user.userRole);
```

They are particularly useful when building objects from dynamic data.

```javascript
function createUser(property, value) {
  return {
    [property]: value
  };
}

const user = createUser("email", "user@example.com");

console.log(user);
```

# 🗁 Object Property Shorthand

When a variable name matches the intended property name, use shorthand syntax.

```javascript
const name = "Muhammad";
const age = 30;
const role = "Developer";

const user = {
  name,
  age,
  role
};

console.log(user);
```

Without shorthand, the same object would require repeating the property names.

```javascript
const user = {
  name: name,
  age: age,
  role: role
};
```

Shorthand is also useful when returning objects from functions.

```javascript
function createUser(name, age) {
  return {
    name,
    age
  };
}

console.log(createUser("Muhammad", 30));
```

# 🗁 Object References

Objects are reference values. When an object is assigned to another variable, both variables refer to the same object.

```javascript
const user1 = {
  name: "Muhammad"
};

const user2 = user1;

user2.name = "Rahim";

console.log(user1.name); // Rahim
console.log(user2.name); // Rahim
```

Changing the object through either reference affects the same underlying object.

**Comparing objects**

Two objects are equal with `===` only when they refer to the same object.

```javascript
const user1 = {
  name: "Muhammad"
};

const user2 = {
  name: "Muhammad"
};

const user3 = user1;

console.log(user1 === user2); // false
console.log(user1 === user3); // true
```

Objects with identical properties are still different objects when created separately.

# 🗁 Shallow Copy

A shallow copy creates a new outer object while retaining references to nested objects.

```javascript
const user = {
  name: "Muhammad",
  address: {
    city: "Dhaka"
  }
};

const copiedUser = { ...user };

copiedUser.name = "Rahim";
copiedUser.address.city = "Gazipur";

console.log(user.name);           // Muhammad
console.log(user.address.city);   // Gazipur
```

The top-level `name` property is independent, but the nested `address` object is shared.

Common shallow-copy techniques include:

```javascript
const copy1 = { ...user };

const copy2 = Object.assign({}, user);
```

# 🗁 Deep Copy

A deep copy creates a new object with independent copies of its nested data.

**Using `structuredClone()`**

```javascript
const user = {
  name: "Muhammad",
  address: {
    city: "Dhaka"
  },
  skills: ["JavaScript", "TypeScript"]
};

const copiedUser = structuredClone(user);

copiedUser.address.city = "Gazipur";
copiedUser.skills.push("Node.js");

console.log(user.address.city); // Dhaka
console.log(user.skills);       // Original array remains unchanged
```

`structuredClone()` supports many built-in data types and circular references, but it does not clone functions or every possible JavaScript value.

**Using JSON serialization**

```javascript
const user = {
  name: "Muhammad",
  address: {
    city: "Dhaka"
  }
};

const copiedUser = JSON.parse(JSON.stringify(user));

console.log(copiedUser);
```

The JSON technique has limitations. It does not preserve functions, `undefined` values, symbols, `Date` objects, `Map`, `Set`, or circular references correctly.

Use `structuredClone()` when its supported data types meet the requirements.

# 🗁 Object Iteration

JavaScript provides several ways to iterate over an object's properties.

**Using `for...in`**

The `for...in` loop iterates over enumerable string-keyed properties, including inherited enumerable properties.

```javascript
const user = {
  name: "Muhammad",
  age: 30,
  role: "Developer"
};

for (const key in user) {
  console.log(key, user[key]);
}
```

To iterate only over an object's own properties, combine it with `Object.hasOwn()`.

```javascript
for (const key in user) {
  if (Object.hasOwn(user, key)) {
    console.log(key, user[key]);
  }
}
```

**Using `Object.keys()`**

```javascript
Object.keys(user).forEach((key) => {
  console.log(key, user[key]);
});
```

**Using `Object.entries()`**

```javascript
for (const [key, value] of Object.entries(user)) {
  console.log(`${key}: ${value}`);
}
```

**Choosing an iteration method**

| Method | Returns or iterates |
|---|---|
| `for...in` | Enumerable string-keyed properties, including inherited ones |
| `Object.keys()` | Own enumerable string keys |
| `Object.values()` | Own enumerable string-keyed values |
| `Object.entries()` | Own enumerable string-keyed key-value pairs |
| `Object.getOwnPropertyNames()` | All own string-keyed property names, including non-enumerable ones |
| `Reflect.ownKeys()` | All own string and symbol keys |

# 🗁 Object.create()

`Object.create()` creates a new object using an existing object as its prototype.

```javascript
const person = {
  greet() {
    return `Hello, ${this.name}!`;
  }
};

const user = Object.create(person);

user.name = "Muhammad";

console.log(user.greet());
```

The `user` object inherits the `greet()` method from `person`.

**Creating an object without a prototype**

```javascript
const dictionary = Object.create(null);

dictionary.name = "JavaScript";
dictionary.type = "Programming Language";

console.log(dictionary.name);
```

An object created with `Object.create(null)` does not inherit methods from `Object.prototype`.

This can be useful for specialized dictionaries, but methods such as `toString()` and `hasOwnProperty()` are not available through the prototype chain.

Use `Object.hasOwn()` for property checks.

# 🗁 Prototypes and Inheritance

Every ordinary JavaScript object has an internal prototype reference. Properties and methods can be inherited through the prototype chain.

```javascript
const animal = {
  eat() {
    console.log("Eating...");
  }
};

const dog = {
  bark() {
    console.log("Barking...");
  }
};

Object.setPrototypeOf(dog, animal);

dog.bark();
dog.eat();
```

The `dog` object can access its own `bark()` method and the inherited `eat()` method.

**Checking the prototype**

```javascript
console.log(Object.getPrototypeOf(dog) === animal);
```

**Checking inheritance**

Use `isPrototypeOf()` to determine whether an object exists in another object's prototype chain.

```javascript
console.log(animal.isPrototypeOf(dog)); // true
```

Changing an object's prototype after creation can have performance implications. Prefer `Object.create()` or class-based inheritance when designing object relationships.

# 🗁 Symbols as Object Properties

A symbol is a unique primitive value that can be used as an object property key.

```javascript
const id = Symbol("id");

const user = {
  name: "Muhammad",
  [id]: 101
};

console.log(user.name);
console.log(user[id]);
```

Each call to `Symbol()` creates a unique symbol.

```javascript
const firstId = Symbol("id");
const secondId = Symbol("id");

console.log(firstId === secondId); // false
```

Symbol-keyed properties are not included in `Object.keys()`, `Object.values()`, or `Object.entries()`.

Use `Object.getOwnPropertySymbols()` or `Reflect.ownKeys()` to retrieve them.

```javascript
const id = Symbol("id");

const user = {
  name: "Muhammad",
  [id]: 101
};

console.log(Object.keys(user));
console.log(Object.getOwnPropertySymbols(user));
console.log(Reflect.ownKeys(user));
```

# 🗁 Converting Objects to JSON

JSON (JavaScript Object Notation) is a text format commonly used for exchanging structured data between applications.

**Object to JSON**

Use `JSON.stringify()` to convert a JavaScript value into a JSON string.

```javascript
const user = {
  name: "Muhammad",
  age: 30,
  role: "Developer"
};

const json = JSON.stringify(user);

console.log(json);
```

**Formatted JSON**

The third argument controls indentation.

```javascript
const json = JSON.stringify(user, null, 2);

console.log(json);
```

**JSON to object**

Use `JSON.parse()` to convert valid JSON text into a JavaScript value.

```javascript
const json = '{"name":"Muhammad","age":30}';

const user = JSON.parse(json);

console.log(user.name);
console.log(user.age);
```

**Handling invalid JSON**

Invalid JSON causes `JSON.parse()` to throw a `SyntaxError`.

```javascript
const json = '{"name":"Muhammad",}';

try {
  const user = JSON.parse(json);
  console.log(user);
} catch (error) {
  console.error("Invalid JSON:", error.message);
}
```

# 🗁 Common Object Transformations

**Renaming a property**

```javascript
const user = {
  firstName: "Muhammad",
  age: 30
};

const updatedUser = {
  ...user,
  name: user.firstName
};

delete updatedUser.firstName;

console.log(updatedUser);
```

**Removing a property without modifying the original object**

```javascript
const user = {
  name: "Muhammad",
  age: 30,
  password: "secret"
};

const { password, ...safeUser } = user;

console.log(safeUser);
```

**Selecting specific properties**

```javascript
const user = {
  id: 101,
  name: "Muhammad",
  email: "user@example.com",
  role: "Developer"
};

const selectedUser = (({ id, name, email }) => ({
  id,
  name,
  email
}))(user);

console.log(selectedUser);
```

**Filtering object properties**

```javascript
const user = {
  name: "Muhammad",
  age: 30,
  email: "user@example.com",
  isActive: true
};

const filteredUser = Object.fromEntries(
  Object.entries(user).filter(([key]) => key !== "email")
);

console.log(filteredUser);
```

**Transforming object values**

```javascript
const prices = {
  laptop: 85000,
  monitor: 25000,
  keyboard: 3000
};

const formattedPrices = Object.fromEntries(
  Object.entries(prices).map(([key, value]) => [
    key,
    `৳${value.toLocaleString("en-BD")}`
  ])
);

console.log(formattedPrices);
```

**Swapping keys and values**

```javascript
const roles = {
  admin: "Administrator",
  editor: "Content Editor",
  viewer: "Read Only"
};

const reversedRoles = Object.fromEntries(
  Object.entries(roles).map(([key, value]) => [value, key])
);

console.log(reversedRoles);
```

This transformation assumes the original values are unique. Duplicate values become duplicate keys and later entries overwrite earlier ones.

# 🗁 Practical Object Examples

**User profile**

```javascript
const user = {
  id: 101,
  name: "Muhammad",
  email: "user@example.com",
  role: "Software Engineer",
  isActive: true,

  getProfile() {
    return `${this.name} (${this.role})`;
  },

  updateEmail(newEmail) {
    this.email = newEmail;
  }
};

console.log(user.getProfile());

user.updateEmail("new@example.com");

console.log(user.email);
```

**Application configuration**

```javascript
const config = {
  appName: "My Application",
  version: "1.0.0",

  server: {
    host: "localhost",
    port: 3000
  },

  database: {
    host: "localhost",
    port: 5432,
    name: "app_db"
  },

  features: {
    authentication: true,
    logging: true,
    caching: false
  }
};

console.log(config.server.port);
console.log(config.database.name);
console.log(config.features.authentication);
```

**Product inventory**

```javascript
const inventory = {
  laptop: {
    name: "Laptop",
    price: 85000,
    quantity: 5
  },

  monitor: {
    name: "Monitor",
    price: 25000,
    quantity: 10
  },

  keyboard: {
    name: "Keyboard",
    price: 3000,
    quantity: 20
  }
};

const totalValue = Object.values(inventory).reduce(
  (total, product) => total + product.price * product.quantity,
  0
);

console.log(totalValue);
```

**Counting occurrences**

```javascript
const fruits = [
  "apple",
  "banana",
  "apple",
  "orange",
  "banana",
  "apple"
];

const counts = fruits.reduce((result, fruit) => {
  result[fruit] = (result[fruit] ?? 0) + 1;

  return result;
}, {});

console.log(counts);
```

**Grouping records by category**

```javascript
const products = [
  { name: "Laptop", category: "Electronics" },
  { name: "Monitor", category: "Electronics" },
  { name: "Chair", category: "Furniture" },
  { name: "Desk", category: "Furniture" }
];

const groupedProducts = Object.groupBy(
  products,
  (product) => product.category
);

console.log(groupedProducts);
```

`Object.groupBy()` is available in modern JavaScript environments. Check runtime compatibility when supporting older browsers or Node.js versions.

# 🗁 Common Object Mistakes

* Using dot notation with property names containing spaces or special characters.
* Assuming two separately created objects are equal because their properties match.
* Forgetting that assigning an object to another variable copies its reference, not the object.
* Assuming object spread creates a deep copy.
* Modifying nested properties after using `Object.freeze()` and expecting them to remain unchanged.
* Using arrow functions as object methods when the method needs its own `this`.
* Accessing deeply nested properties without checking whether intermediate values exist.
* Using `for...in` without considering inherited enumerable properties.
* Assuming `Object.keys()` returns symbol properties.
* Using JSON serialization as a universal deep-copy solution.
* Forgetting that later properties overwrite earlier properties when merging objects.

# 🗁 Best Practices

* Use `const` when the object variable does not need reassignment.
* Use descriptive property names that clearly communicate their purpose.
* Prefer dot notation for ordinary, statically known property names.
* Use bracket notation for dynamic property names.
* Use optional chaining when nested properties may be missing.
* Use nullish coalescing when providing defaults for `null` or `undefined`.
* Prefer object destructuring when extracting multiple properties.
* Use spread syntax or `Object.assign()` for shallow copies and object merging.
* Use `structuredClone()` when a deep copy is required and the data is supported.
* Avoid unnecessary mutation when working with application state.
* Use `Object.hasOwn()` for reliable own-property checks.
* Use getters and setters when controlled property access provides a clear benefit.
* Keep nested object structures understandable and avoid unnecessary nesting.
* Validate external data before relying on its properties.
* Use `Object.freeze()` when shallow runtime immutability is required, and remember that nested objects need separate protection.

# 🗁 Quick Reference

| Operation | Syntax |
|---|---|
| Create an object | `const user = { name: "Muhammad" }` |
| Access a property | `user.name` |
| Access dynamically | `user[key]` |
| Add a property | `user.age = 30` |
| Update a property | `user.name = "Rahim"` |
| Delete a property | `delete user.age` |
| Check property existence | `"name" in user` |
| Check own property | `Object.hasOwn(user, "name")` |
| Destructure | `const { name } = user` |
| Copy an object | `{ ...user }` |
| Merge objects | `{ ...first, ...second }` |
| Get keys | `Object.keys(user)` |
| Get values | `Object.values(user)` |
| Get entries | `Object.entries(user)` |
| Create from entries | `Object.fromEntries(entries)` |
| Freeze an object | `Object.freeze(user)` |
| Seal an object | `Object.seal(user)` |
| Prevent extensions | `Object.preventExtensions(user)` |
| Get a descriptor | `Object.getOwnPropertyDescriptor(user, "name")` |
| Define a property | `Object.defineProperty(user, "name", descriptor)` |
| Create with a prototype | `Object.create(prototype)` |
| Get prototype | `Object.getPrototypeOf(user)` |
| Convert to JSON | `JSON.stringify(user)` |
| Parse JSON | `JSON.parse(json)` |
| Deep clone supported data | `structuredClone(user)` |

# 🗁 Further Reading

* [MDN: Working with Objects](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Working_with_objects)
* [MDN: Object](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object)
* [MDN: Object Destructuring](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Destructuring)
* [MDN: Spread Syntax](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Spread_syntax)
* [MDN: Optional Chaining](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Optional_chaining)
* [MDN: Property Accessors](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Property_accessors)
* [MDN: Object.freeze()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/freeze)
* [MDN: structuredClone()](https://developer.mozilla.org/en-US/docs/Web/API/Window/structuredClone)
* [MDN: JSON](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/JSON)
