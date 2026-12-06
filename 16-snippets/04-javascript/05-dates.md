# JavaScript Dates

JavaScript provides the built-in `Date` object for working with dates and times. It supports creating dates, retrieving date components, modifying values, comparing dates, formatting output, and converting date values into timestamps.

JavaScript dates represent a specific instant in time as the number of milliseconds elapsed since the Unix epoch:

```text
1970-01-01T00:00:00.000Z
```

The `Date` object uses the system's time zone for many local date and time operations, while also providing methods for working with UTC.

# 🗁 Creating Date Objects

Use the `Date` constructor to create a date object.

**Current date and time**

```javascript
const now = new Date();

console.log(now);
```

Calling `new Date()` without arguments creates a date representing the current instant.

**Using a timestamp**

```javascript
const date = new Date(0);

console.log(date);
```

A timestamp passed to the constructor represents milliseconds since the Unix epoch.

```javascript
const date = new Date(1735689600000);

console.log(date);
```

**Using a date string**

```javascript
const date = new Date("2025-01-15T10:30:00Z");

console.log(date);
```

For predictable parsing, prefer standard ISO 8601 date-time strings.

```javascript
const date = new Date("2025-06-20");
const dateTime = new Date("2025-06-20T14:30:00Z");
```

A date-only ISO string is interpreted as UTC. A date-time string without a time-zone offset is interpreted as local time.

**Using individual components**

```javascript
const date = new Date(2025, 0, 15);

console.log(date);
```

The constructor accepts these components:

```javascript
new Date(year, monthIndex, day, hours, minutes, seconds, milliseconds);
```

Important details:

* Month indexes start at `0`.
* January is `0`.
* December is `11`.
* The day defaults to `1`.
* Time components default to `0`.
* The components are interpreted in the local time zone.

```javascript
const date = new Date(2025, 5, 20, 14, 30, 45);

console.log(date);
```

**Using UTC components**

Use `Date.UTC()` to create a timestamp from UTC components.

```javascript
const timestamp = Date.UTC(2025, 0, 15, 10, 30);

const date = new Date(timestamp);

console.log(date.toISOString());
```

`Date.UTC()` returns a timestamp rather than a `Date` object.

# 🗁 Date Constructor Reference

| Constructor | Description |
|---|---|
| `new Date()` | Current date and time |
| `new Date(timestamp)` | Date from milliseconds since the epoch |
| `new Date(dateString)` | Date parsed from a string |
| `new Date(year, monthIndex)` | Date from local year and month |
| `new Date(year, monthIndex, day)` | Date from local date components |
| `new Date(year, monthIndex, day, hours, minutes, seconds, milliseconds)` | Date from complete local date-time components |
| `Date.now()` | Current timestamp in milliseconds |
| `Date.UTC(year, monthIndex, ...)` | Timestamp from UTC components |

# 🗁 Getting Date Components

The `Date` object provides methods to retrieve individual date and time components.

**Local date methods**

```javascript
const date = new Date(2025, 5, 20, 14, 30, 45);

console.log(date.getFullYear());
console.log(date.getMonth());
console.log(date.getDate());
console.log(date.getDay());
```

| Method | Description |
|---|---|
| `getFullYear()` | Returns the four-digit year |
| `getMonth()` | Returns the month index (`0–11`) |
| `getDate()` | Returns the day of the month (`1–31`) |
| `getDay()` | Returns the weekday (`0–6`, Sunday is `0`) |
| `getHours()` | Returns the hour (`0–23`) |
| `getMinutes()` | Returns the minutes (`0–59`) |
| `getSeconds()` | Returns the seconds (`0–59`) |
| `getMilliseconds()` | Returns the milliseconds (`0–999`) |
| `getTime()` | Returns the timestamp in milliseconds |
| `getTimezoneOffset()` | Returns the local time-zone offset in minutes relative to UTC |

**Important distinction**

`getDate()` returns the day of the month, while `getDay()` returns the day of the week.

```javascript
const date = new Date(2025, 0, 15);

console.log(date.getDate()); // 15
console.log(date.getDay());  // Weekday index
```

# 🗁 Getting UTC Date Components

UTC methods retrieve date and time components in Coordinated Universal Time.

```javascript
const date = new Date("2025-06-20T14:30:45Z");

console.log(date.getUTCFullYear());
console.log(date.getUTCMonth());
console.log(date.getUTCDate());
console.log(date.getUTCDay());
console.log(date.getUTCHours());
console.log(date.getUTCMinutes());
console.log(date.getUTCSeconds());
console.log(date.getUTCMilliseconds());
```

| Method | Description |
|---|---|
| `getUTCFullYear()` | Returns the UTC year |
| `getUTCMonth()` | Returns the UTC month index |
| `getUTCDate()` | Returns the UTC day of the month |
| `getUTCDay()` | Returns the UTC weekday |
| `getUTCHours()` | Returns the UTC hour |
| `getUTCMinutes()` | Returns the UTC minutes |
| `getUTCSeconds()` | Returns the UTC seconds |
| `getUTCMilliseconds()` | Returns the UTC milliseconds |

Use UTC methods when date calculations or comparisons must be independent of the machine's local time zone.

# 🗁 Setting Date Components

Date objects are mutable. Setter methods modify the existing date object.

**Setting the year**

```javascript
const date = new Date();

date.setFullYear(2030);

console.log(date);
```

**Setting the month**

```javascript
const date = new Date(2025, 0, 15);

date.setMonth(5);

console.log(date);
```

**Setting the day**

```javascript
const date = new Date(2025, 0, 15);

date.setDate(25);

console.log(date);
```

**Setting time components**

```javascript
const date = new Date();

date.setHours(14);
date.setMinutes(30);
date.setSeconds(45);
date.setMilliseconds(500);

console.log(date);
```

**Setter methods reference**

| Method | Description |
|---|---|
| `setFullYear()` | Sets the year |
| `setMonth()` | Sets the month index |
| `setDate()` | Sets the day of the month |
| `setHours()` | Sets the hour |
| `setMinutes()` | Sets the minutes |
| `setSeconds()` | Sets the seconds |
| `setMilliseconds()` | Sets the milliseconds |
| `setTime()` | Sets the timestamp |

Setter methods also have UTC equivalents, such as `setUTCFullYear()`, `setUTCMonth()`, and `setUTCDate()`.

# 🗁 Date Normalization

JavaScript automatically normalizes overflowing date components.

```javascript
const date = new Date(2025, 0, 32);

console.log(date);
```

The extra days are carried into the following month.

Month values can also overflow or become negative.

```javascript
const date = new Date(2025, 12, 1);

console.log(date);
```

Month `12` represents January of the following year.

This normalization behavior is useful for date arithmetic, but it can also hide invalid user input if validation is not performed separately.

# 🗁 Formatting Dates

JavaScript provides several built-in methods for converting dates into strings.

**toString()**

```javascript
const date = new Date("2025-06-20T14:30:00Z");

console.log(date.toString());
```

Returns a human-readable representation using the local time zone.

**toDateString()**

```javascript
const date = new Date();

console.log(date.toDateString());
```

Returns the date portion in a readable format.

**toTimeString()**

```javascript
const date = new Date();

console.log(date.toTimeString());
```

Returns the local time portion and time-zone information.

**toISOString()**

```javascript
const date = new Date("2025-06-20T14:30:00Z");

console.log(date.toISOString());
```

Returns a standardized UTC representation.

Example:

```text
2025-06-20T14:30:00.000Z
```

The trailing `Z` indicates UTC.

**toUTCString()**

```javascript
const date = new Date();

console.log(date.toUTCString());
```

Returns a human-readable UTC representation.

**toJSON()**

```javascript
const date = new Date();

console.log(date.toJSON());
```

Returns an ISO 8601 string representation suitable for JSON serialization.

An invalid date returns `null` from `toJSON()`.

# 🗁 Locale-Based Date Formatting

Use `toLocaleDateString()`, `toLocaleTimeString()`, and `toLocaleString()` to format dates according to a locale.

**Date formatting**

```javascript
const date = new Date("2025-06-20T14:30:00Z");

console.log(
  date.toLocaleDateString("en-US")
);

console.log(
  date.toLocaleDateString("en-GB")
);

console.log(
  date.toLocaleDateString("bn-BD")
);
```

The displayed result depends on the locale and runtime's internationalization data.

**Time formatting**

```javascript
const date = new Date();

console.log(
  date.toLocaleTimeString("en-US")
);
```

**Date and time formatting**

```javascript
const date = new Date();

console.log(
  date.toLocaleString("en-US")
);
```

**Custom formatting options**

```javascript
const date = new Date("2025-06-20T14:30:00Z");

const formatted = date.toLocaleString("en-US", {
  weekday: "long",
  year: "numeric",
  month: "long",
  day: "numeric",
  hour: "2-digit",
  minute: "2-digit",
  second: "2-digit",
  timeZone: "UTC"
});

console.log(formatted);
```

Common formatting options:

| Option | Values |
|---|---|
| `weekday` | `long`, `short`, `narrow` |
| `year` | `numeric`, `2-digit` |
| `month` | `numeric`, `2-digit`, `long`, `short`, `narrow` |
| `day` | `numeric`, `2-digit` |
| `hour` | `numeric`, `2-digit` |
| `minute` | `numeric`, `2-digit` |
| `second` | `numeric`, `2-digit` |
| `timeZone` | A supported IANA time-zone identifier |
| `hour12` | `true`, `false` |
| `timeZoneName` | Supported time-zone display styles |

# 🗁 Intl.DateTimeFormat

`Intl.DateTimeFormat` provides reusable and configurable locale-aware date formatting.

```javascript
const date = new Date("2025-06-20T14:30:00Z");

const formatter = new Intl.DateTimeFormat("en-US", {
  year: "numeric",
  month: "long",
  day: "numeric"
});

console.log(formatter.format(date));
```

**Formatting with different locales**

```javascript
const date = new Date("2025-06-20T14:30:00Z");

const englishFormatter = new Intl.DateTimeFormat("en-US", {
  dateStyle: "full",
  timeZone: "UTC"
});

const banglaFormatter = new Intl.DateTimeFormat("bn-BD", {
  dateStyle: "full",
  timeZone: "UTC"
});

console.log(englishFormatter.format(date));
console.log(banglaFormatter.format(date));
```

**Formatting with a specific time zone**

```javascript
const date = new Date("2025-06-20T14:30:00Z");

const formatter = new Intl.DateTimeFormat("en-US", {
  dateStyle: "medium",
  timeStyle: "short",
  timeZone: "Asia/Dhaka"
});

console.log(formatter.format(date));
```

**Formatting parts**

Use `formatToParts()` when individual formatted components are needed.

```javascript
const date = new Date("2025-06-20T14:30:00Z");

const formatter = new Intl.DateTimeFormat("en-US", {
  year: "numeric",
  month: "long",
  day: "numeric",
  timeZone: "UTC"
});

console.log(formatter.formatToParts(date));
```

**Formatting a range**

`formatRange()` formats two dates as a localized range.

```javascript
const formatter = new Intl.DateTimeFormat("en-US", {
  month: "short",
  day: "numeric",
  year: "numeric",
  timeZone: "UTC"
});

const start = new Date("2025-06-10T00:00:00Z");
const end = new Date("2025-06-20T00:00:00Z");

console.log(formatter.formatRange(start, end));
```

# 🗁 Date Timestamps

A timestamp represents a date and time as a numeric value.

JavaScript timestamps use milliseconds since the Unix epoch.

**Date.now()**

```javascript
const timestamp = Date.now();

console.log(timestamp);
```

Returns the current timestamp in milliseconds.

**getTime()**

```javascript
const date = new Date();

console.log(date.getTime());
```

Returns the timestamp represented by a date object.

**Converting a timestamp to a date**

```javascript
const timestamp = Date.now();

const date = new Date(timestamp);

console.log(date);
```

**Converting seconds to milliseconds**

Some APIs provide timestamps in seconds rather than milliseconds.

```javascript
const unixTimestamp = 1735689600;

const date = new Date(unixTimestamp * 1000);

console.log(date.toISOString());
```

Always check the timestamp unit before creating a date object.

# 🗁 Comparing Dates

Date objects can be compared using their numeric timestamps.

**Comparing with relational operators**

```javascript
const firstDate = new Date("2025-01-01");
const secondDate = new Date("2025-06-01");

console.log(firstDate < secondDate);
console.log(firstDate > secondDate);
console.log(firstDate <= secondDate);
console.log(firstDate >= secondDate);
```

JavaScript converts date objects to their numeric timestamps for relational comparisons.

**Checking equality**

Two separate `Date` objects are different object references, even when they represent the same instant.

```javascript
const firstDate = new Date("2025-01-01T00:00:00Z");
const secondDate = new Date("2025-01-01T00:00:00Z");

console.log(firstDate === secondDate); // false
```

Compare timestamps instead.

```javascript
console.log(firstDate.getTime() === secondDate.getTime());
```

**Comparing dates safely**

```javascript
function areDatesEqual(firstDate, secondDate) {
  return firstDate.getTime() === secondDate.getTime();
}

const first = new Date("2025-01-01T00:00:00Z");
const second = new Date("2025-01-01T00:00:00Z");

console.log(areDatesEqual(first, second));
```

Validate dates before comparing them because invalid dates produce `NaN` timestamps.

# 🗁 Date Arithmetic

Date arithmetic involves adding or subtracting time from a date.

**Adding days**

```javascript
const date = new Date("2025-06-20T00:00:00Z");

date.setUTCDate(date.getUTCDate() + 7);

console.log(date.toISOString());
```

**Subtracting days**

```javascript
const date = new Date("2025-06-20T00:00:00Z");

date.setUTCDate(date.getUTCDate() - 7);

console.log(date.toISOString());
```

**Adding months**

```javascript
const date = new Date("2025-01-15T00:00:00Z");

date.setUTCMonth(date.getUTCMonth() + 2);

console.log(date.toISOString());
```

**Adding years**

```javascript
const date = new Date("2025-06-20T00:00:00Z");

date.setUTCFullYear(date.getUTCFullYear() + 1);

console.log(date.toISOString());
```

**Adding hours**

```javascript
const date = new Date("2025-06-20T10:00:00Z");

date.setUTCHours(date.getUTCHours() + 5);

console.log(date.toISOString());
```

Date setters normalize overflowing values automatically. Month arithmetic can therefore produce surprising results near the end of a month.

For example, moving January 31 forward by one month may overflow into March instead of becoming the last day of February.

# 🗁 Adding and Subtracting Milliseconds

For fixed-duration calculations, timestamp arithmetic is often straightforward.

```javascript
const date = new Date("2025-06-20T10:00:00Z");

const oneHour = 60 * 60 * 1000;

const later = new Date(date.getTime() + oneHour);

console.log(later.toISOString());
```

Common duration values:

```javascript
const second = 1000;
const minute = 60 * second;
const hour = 60 * minute;
const day = 24 * hour;

console.log(minute);
console.log(hour);
console.log(day);
```

A fixed duration of 24 hours is not always equivalent to the next local calendar day around daylight saving time transitions.

Use calendar-based date operations when the requirement concerns local calendar days rather than elapsed time.

# 🗁 Calculating the Difference Between Dates

Subtracting two timestamps returns the difference in milliseconds.

```javascript
const start = new Date("2025-01-01T00:00:00Z");
const end = new Date("2025-01-10T00:00:00Z");

const difference = end.getTime() - start.getTime();

console.log(difference);
```

**Difference in seconds**

```javascript
const differenceInSeconds = difference / 1000;

console.log(differenceInSeconds);
```

**Difference in minutes**

```javascript
const differenceInMinutes = difference / (1000 * 60);

console.log(differenceInMinutes);
```

**Difference in hours**

```javascript
const differenceInHours = difference / (1000 * 60 * 60);

console.log(differenceInHours);
```

**Difference in days**

```javascript
const differenceInDays = difference / (1000 * 60 * 60 * 24);

console.log(differenceInDays);
```

This calculates elapsed 24-hour periods, not necessarily the difference between calendar dates.

**Reusable difference function**

```javascript
function getDifferenceInDays(startDate, endDate) {
  const difference = endDate.getTime() - startDate.getTime();

  return difference / (1000 * 60 * 60 * 24);
}

const start = new Date("2025-01-01T00:00:00Z");
const end = new Date("2025-01-10T00:00:00Z");

console.log(getDifferenceInDays(start, end));
```

# 🗁 Finding the Start and End of a Day

To get the beginning of a local day, set its time components to zero.

```javascript
const date = new Date();

date.setHours(0, 0, 0, 0);

console.log(date);
```

To get the end of a local day:

```javascript
const date = new Date();

date.setHours(23, 59, 59, 999);

console.log(date);
```

**UTC start of day**

```javascript
const date = new Date();

date.setUTCHours(0, 0, 0, 0);

console.log(date.toISOString());
```

**UTC end of day**

```javascript
const date = new Date();

date.setUTCHours(23, 59, 59, 999);

console.log(date.toISOString());
```

# 🗁 Finding the Start and End of a Month

The day component can be set to `1` to find the beginning of a month.

```javascript
const date = new Date();

date.setDate(1);
date.setHours(0, 0, 0, 0);

console.log(date);
```

The last day of a month can be found by setting the day component to `0` of the following month.

```javascript
const date = new Date();

date.setMonth(date.getMonth() + 1, 0);

console.log(date);
```

**Reusable days-in-month function**

```javascript
function getDaysInMonth(year, monthIndex) {
  return new Date(year, monthIndex + 1, 0).getDate();
}

console.log(getDaysInMonth(2025, 0));  // January
console.log(getDaysInMonth(2025, 1));  // February
console.log(getDaysInMonth(2024, 1));  // Leap-year February
```

The function uses local date components and returns the number of days in the requested month.

# 🗁 Finding the Start and End of a Year

```javascript
const year = 2025;

const startOfYear = new Date(year, 0, 1);
const endOfYear = new Date(year, 11, 31, 23, 59, 59, 999);

console.log(startOfYear);
console.log(endOfYear);
```

For UTC boundaries:

```javascript
const year = 2025;

const startOfYear = new Date(Date.UTC(year, 0, 1));
const endOfYear = new Date(Date.UTC(year, 11, 31, 23, 59, 59, 999));

console.log(startOfYear.toISOString());
console.log(endOfYear.toISOString());
```

# 🗁 Checking Leap Years

A leap year contains 366 days instead of 365.

The Gregorian calendar follows these rules:

* A year divisible by `400` is a leap year.
* A year divisible by `100` but not `400` is not a leap year.
* A year divisible by `4` but not `100` is a leap year.
* Other years are not leap years.

```javascript
function isLeapYear(year) {
  return (
    year % 400 === 0 ||
    (year % 4 === 0 && year % 100 !== 0)
  );
}

console.log(isLeapYear(2024));
console.log(isLeapYear(1900));
console.log(isLeapYear(2000));
```

An alternative using the number of days in February:

```javascript
function isLeapYear(year) {
  return new Date(year, 2, 0).getDate() === 29;
}

console.log(isLeapYear(2024));
```

# 🗁 Validating Dates

JavaScript can create an invalid `Date` object when a date string cannot be parsed or a timestamp is outside the supported range.

```javascript
const date = new Date("invalid-date");

console.log(date);
console.log(date.getTime());
```

An invalid date produces `NaN` when converted to a timestamp.

**Using Number.isNaN()**

```javascript
function isValidDate(date) {
  return date instanceof Date && !Number.isNaN(date.getTime());
}

console.log(isValidDate(new Date()));
console.log(isValidDate(new Date("invalid")));
```

**Validating a date string**

```javascript
function parseDate(value) {
  const date = new Date(value);

  if (Number.isNaN(date.getTime())) {
    throw new Error("Invalid date");
  }

  return date;
}

console.log(parseDate("2025-06-20"));
```

Date parsing does not guarantee that a string represents a valid calendar date in the format expected by an application. Validate the input format and calendar components when strict validation is required.

**Strict calendar-date validation**

The following example validates a `YYYY-MM-DD` string without relying on implementation-specific date parsing.

```javascript
function isValidDateString(value) {
  const match = /^(\d{4})-(\d{2})-(\d{2})$/.exec(value);

  if (!match) {
    return false;
  }

  const year = Number(match[1]);
  const month = Number(match[2]);
  const day = Number(match[3]);

  const date = new Date(Date.UTC(year, month - 1, day));

  return (
    date.getUTCFullYear() === year &&
    date.getUTCMonth() === month - 1 &&
    date.getUTCDate() === day
  );
}

console.log(isValidDateString("2025-06-20"));
console.log(isValidDateString("2025-02-30"));
console.log(isValidDateString("20-06-2025"));
```

# 🗁 Working with Time Zones

A JavaScript `Date` object represents an instant in time. It does not store a time-zone identifier.

Local date methods interpret that instant using the environment's local time zone.

UTC methods interpret the same instant using UTC.

```javascript
const date = new Date("2025-06-20T14:30:00Z");

console.log(date.toISOString());
console.log(date.toString());
console.log(date.getHours());
console.log(date.getUTCHours());
```

The local and UTC results may differ because of the system's time zone.

**Formatting in a specific time zone**

```javascript
const date = new Date("2025-06-20T14:30:00Z");

const formatter = new Intl.DateTimeFormat("en-GB", {
  dateStyle: "full",
  timeStyle: "long",
  timeZone: "Asia/Dhaka"
});

console.log(formatter.format(date));
```

Other useful time-zone identifiers include:

```javascript
const timeZones = [
  "UTC",
  "Asia/Dhaka",
  "Asia/Kolkata",
  "Europe/London",
  "America/New_York",
  "Asia/Tokyo"
];

const date = new Date();

for (const timeZone of timeZones) {
  const formatter = new Intl.DateTimeFormat("en-US", {
    dateStyle: "medium",
    timeStyle: "short",
    timeZone
  });

  console.log(timeZone, formatter.format(date));
}
```

Use IANA time-zone identifiers rather than hardcoding offsets when working with regional time zones.

# 🗁 Working with UTC

UTC is useful for storing and exchanging date-time values consistently across systems.

**Creating a UTC date**

```javascript
const date = new Date(Date.UTC(2025, 5, 20, 14, 30));

console.log(date.toISOString());
```

**Converting to UTC**

```javascript
const date = new Date();

const utcString = date.toISOString();

console.log(utcString);
```

The `Date` object already represents an instant. Calling `toISOString()` produces its UTC representation; it does not change the underlying instant.

**Reading UTC components**

```javascript
const date = new Date();

const year = date.getUTCFullYear();
const month = date.getUTCMonth() + 1;
const day = date.getUTCDate();

console.log(`${year}-${month}-${day}`);
```

# 🗁 Converting Dates to JSON

Date objects are automatically converted to ISO strings during JSON serialization through their `toJSON()` method.

```javascript
const user = {
  name: "Muhammad",
  createdAt: new Date("2025-06-20T14:30:00Z")
};

const json = JSON.stringify(user);

console.log(json);
```

Example output:

```json
{
  "name": "Muhammad",
  "createdAt": "2025-06-20T14:30:00.000Z"
}
```

Parsing JSON does not automatically convert date strings back into `Date` objects.

```javascript
const json = `{
  "name": "Muhammad",
  "createdAt": "2025-06-20T14:30:00.000Z"
}`;

const user = JSON.parse(json);

console.log(typeof user.createdAt); // string
```

Convert date strings explicitly when necessary.

```javascript
const user = JSON.parse(json);

user.createdAt = new Date(user.createdAt);

console.log(user.createdAt instanceof Date);
```

**Automatic date conversion with a reviver**

```javascript
const user = JSON.parse(json, (key, value) => {
  if (key === "createdAt") {
    return new Date(value);
  }

  return value;
});

console.log(user.createdAt instanceof Date);
```

Use a known schema or explicit field names when converting JSON values into dates. Blindly converting every string that resembles a date can produce unintended results.

# 🗁 Date Input and HTML Forms

HTML date inputs return date strings rather than JavaScript `Date` objects.

```html
<input type="date" id="birthDate">
```

Read the selected value:

```javascript
const input = document.querySelector("#birthDate");

input.addEventListener("change", () => {
  console.log(input.value);
});
```

The value is normally formatted as:

```text
YYYY-MM-DD
```

**Converting a date input value**

```javascript
const input = document.querySelector("#birthDate");

input.addEventListener("change", () => {
  const value = input.value;

  if (!value) {
    return;
  }

  const [year, month, day] = value.split("-").map(Number);

  const date = new Date(year, month - 1, day);

  console.log(date);
});
```

This creates a local date using the selected calendar components.

**Using valueAsDate**

```javascript
const input = document.querySelector("#birthDate");

input.addEventListener("change", () => {
  console.log(input.valueAsDate);
});
```

For an HTML date input, `valueAsDate` represents the selected date at midnight UTC. Be careful when displaying it with local date methods because the calendar day can differ in some time zones.

# 🗁 Date and Time Input

HTML provides a `datetime-local` input for selecting a local date and time without a time-zone offset.

```html
<input type="datetime-local" id="appointment">
```

Read its value:

```javascript
const input = document.querySelector("#appointment");

input.addEventListener("change", () => {
  console.log(input.value);
});
```

Example value:

```text
2025-06-20T14:30
```

This value does not identify a time zone. An application must determine the intended time zone when converting it into a globally meaningful instant.

# 🗁 Measuring Execution Time

`Date.now()` can measure elapsed time in milliseconds.

```javascript
const start = Date.now();

for (let i = 0; i < 1000000; i++) {
  Math.sqrt(i);
}

const end = Date.now();

console.log(`Execution time: ${end - start} ms`);
```

For measuring performance durations, `performance.now()` is generally preferable because it provides a high-resolution timestamp that is not affected by changes to the system clock.

```javascript
const start = performance.now();

for (let i = 0; i < 1000000; i++) {
  Math.sqrt(i);
}

const end = performance.now();

console.log(`Execution time: ${(end - start).toFixed(2)} ms`);
```

# 🗁 Common Date Utility Functions

**Get the current date as ISO string**

```javascript
function getCurrentISODate() {
  return new Date().toISOString();
}

console.log(getCurrentISODate());
```

**Get the current local date**

```javascript
function getLocalDateString() {
  const date = new Date();

  const year = date.getFullYear();
  const month = String(date.getMonth() + 1).padStart(2, "0");
  const day = String(date.getDate()).padStart(2, "0");

  return `${year}-${month}-${day}`;
}

console.log(getLocalDateString());
```

**Add calendar days**

```javascript
function addDays(date, days) {
  const result = new Date(date);

  result.setDate(result.getDate() + days);

  return result;
}

const today = new Date();

console.log(addDays(today, 7));
```

This function uses local calendar-day arithmetic.

**Get the last day of a month**

```javascript
function getLastDayOfMonth(year, monthIndex) {
  return new Date(year, monthIndex + 1, 0).getDate();
}

console.log(getLastDayOfMonth(2025, 1));
```

**Get the weekday name**

```javascript
function getWeekdayName(date, locale = "en-US") {
  return new Intl.DateTimeFormat(locale, {
    weekday: "long"
  }).format(date);
}

console.log(getWeekdayName(new Date()));
```

**Get the month name**

```javascript
function getMonthName(date, locale = "en-US") {
  return new Intl.DateTimeFormat(locale, {
    month: "long"
  }).format(date);
}

console.log(getMonthName(new Date()));
```

**Check whether a date is in the past**

```javascript
function isPastDate(date) {
  return date.getTime() < Date.now();
}

console.log(isPastDate(new Date("2020-01-01")));
```

**Check whether a date is in the future**

```javascript
function isFutureDate(date) {
  return date.getTime() > Date.now();
}

console.log(isFutureDate(new Date("2030-01-01")));
```

# 🗁 Common Date Mistakes

* Forgetting that JavaScript month indexes start at `0`.
* Confusing `getDate()` with `getDay()`.
* Treating timestamps in seconds as milliseconds.
* Assuming a date-only ISO string is interpreted in local time.
* Assuming a date-time string without an offset is interpreted as UTC.
* Comparing two date objects directly with `===`.
* Forgetting that date setter methods mutate the original object.
* Assuming every date string format is parsed consistently across environments.
* Ignoring invalid dates and `NaN` timestamps.
* Mixing local date methods with UTC date methods.
* Assuming a `Date` object stores its original time zone.
* Using fixed 24-hour durations when calendar-day arithmetic is required.
* Ignoring daylight saving time when working with local dates.
* Assuming JSON parsing automatically restores date objects.
* Treating an HTML date input value as a `Date` object.
* Assuming `datetime-local` contains time-zone information.

# 🗁 Best Practices

* Prefer ISO 8601 date-time strings for exchanging date values.
* Store timestamps or UTC date-time values when representing globally meaningful instants.
* Use `Intl.DateTimeFormat` for locale-aware formatting.
* Specify an explicit time zone when output must be consistent across environments.
* Use UTC methods for calculations that must be independent of local time-zone settings.
* Use local calendar operations when the requirement concerns a user's local calendar.
* Validate date input before performing calculations.
* Compare timestamps rather than object references.
* Clone date objects before modifying them when the original value must remain unchanged.
* Distinguish elapsed time from calendar time.
* Avoid manually parsing ambiguous date strings.
* Use a dedicated date-time library when application requirements involve complex time-zone rules, recurring schedules, or extensive calendar calculations.

# 🗁 Quick Reference

| Operation | Syntax |
|---|---|
| Current date | `new Date()` |
| Current timestamp | `Date.now()` |
| Timestamp from date | `date.getTime()` |
| Create from timestamp | `new Date(timestamp)` |
| Create from ISO string | `new Date("2025-06-20T14:30:00Z")` |
| Get year | `date.getFullYear()` |
| Get month | `date.getMonth()` |
| Get day of month | `date.getDate()` |
| Get weekday | `date.getDay()` |
| Get hours | `date.getHours()` |
| Get minutes | `date.getMinutes()` |
| Get seconds | `date.getSeconds()` |
| Get UTC year | `date.getUTCFullYear()` |
| Get UTC month | `date.getUTCMonth()` |
| Set year | `date.setFullYear(year)` |
| Set month | `date.setMonth(monthIndex)` |
| Set day | `date.setDate(day)` |
| Convert to ISO | `date.toISOString()` |
| Convert to UTC string | `date.toUTCString()` |
| Convert to JSON | `date.toJSON()` |
| Local date string | `date.toLocaleDateString()` |
| Local time string | `date.toLocaleTimeString()` |
| Locale formatting | `date.toLocaleString()` |
| UTC timestamp | `Date.UTC(year, monthIndex, day)` |
| Validate date | `!Number.isNaN(date.getTime())` |
| Compare dates | `date1.getTime() === date2.getTime()` |
| Format with time zone | `new Intl.DateTimeFormat(locale, options)` |
| Measure performance | `performance.now()` |

# 🗁 Further Reading

* [MDN: Date](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date)
* [MDN: Date Constructor](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date/Date)
* [MDN: Date.now()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date/now)
* [MDN: Date.parse()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date/parse)
* [MDN: Date.prototype.toISOString()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date/toISOString)
* [MDN: Date.prototype.toLocaleString()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date/toLocaleString)
* [MDN: Intl.DateTimeFormat](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Intl/DateTimeFormat)
* [MDN: Date.prototype.getTime()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date/getTime)
* [MDN: Date.prototype.setDate()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date/setDate)
* [MDN: Date.prototype.getTimezoneOffset()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date/getTimezoneOffset)
* [MDN: Date and Time Formats](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Date#date_time_string_format)
* [MDN: HTML Date Input](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/input/date)
* [MDN: HTML Datetime-local Input](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/input/datetime-local)
* [MDN: performance.now()](https://developer.mozilla.org/en-US/docs/Web/API/Performance/now)
