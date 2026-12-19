# SQL String Functions

String functions are built-in SQL functions used to manipulate, transform, search, extract, and analyze text values.

They are essential when working with names, email addresses, descriptions, addresses, product information, and other textual data.

PostgreSQL provides many string functions for common text-processing operations.

Common use cases include:

* Converting text to uppercase or lowercase.
* Combining multiple strings.
* Removing unnecessary spaces.
* Extracting portions of text.
* Replacing specific characters or words.
* Finding text positions.
* Calculating string lengths.
* Formatting text for reports.
* Cleaning and normalizing user input.
* Searching and filtering textual data.

# 🗁 Common SQL String Functions

| Function | Purpose |
| --- | --- |
| `UPPER()` | Converts text to uppercase |
| `LOWER()` | Converts text to lowercase |
| `INITCAP()` | Capitalizes the first letter of words |
| `CONCAT()` | Combines multiple strings |
| `CONCAT_WS()` | Combines strings using a separator |
| `LENGTH()` | Returns the number of characters or bytes, depending on the function |
| `CHAR_LENGTH()` | Returns the number of characters |
| `OCTET_LENGTH()` | Returns the number of bytes |
| `TRIM()` | Removes specified characters from both ends |
| `LTRIM()` | Removes specified characters from the beginning |
| `RTRIM()` | Removes specified characters from the end |
| `SUBSTRING()` | Extracts part of a string |
| `LEFT()` | Extracts characters from the beginning |
| `RIGHT()` | Extracts characters from the end |
| `REPLACE()` | Replaces occurrences of text |
| `POSITION()` | Finds the position of a substring |
| `STRPOS()` | Finds the position of a substring |
| `REPEAT()` | Repeats a string |
| `REVERSE()` | Reverses a string |
| `LPAD()` | Pads a string on the left |
| `RPAD()` | Pads a string on the right |
| `SPLIT_PART()` | Extracts a separated portion of a string |
| `REGEXP_REPLACE()` | Replaces text using a regular expression |
| `REGEXP_MATCHES()` | Finds regular-expression matches |
| `FORMAT()` | Formats a string using placeholders |

# 🗁 Preparing Sample Data

Create a sample table:

```sql
CREATE TABLE users (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    first_name VARCHAR(100),
    last_name VARCHAR(100),
    email VARCHAR(150),
    phone VARCHAR(30),
    city VARCHAR(100),
    description TEXT
);
```

Insert sample records:

```sql
INSERT INTO users
    (first_name, last_name, email, phone, city, description)
VALUES
    (
        'Alice',
        'Johnson',
        'alice@example.com',
        '01712345678',
        'Dhaka',
        'Software Engineer'
    ),
    (
        'Bob',
        'Smith',
        'bob@example.com',
        '01812345678',
        'Gazipur',
        'Database Administrator'
    ),
    (
        'Charlie',
        'Brown',
        'charlie@example.com',
        '01912345678',
        'Chattogram',
        'Web Developer'
    );
```

The examples throughout this document use this table unless otherwise specified.

# 🗁 UPPER()

`UPPER()` converts all alphabetic characters in a string to uppercase.

Syntax:

```sql
UPPER(string)
```

Example:

```sql
SELECT UPPER('hello world');
```

Result:

```text
HELLO WORLD
```

**Using UPPER with a table**

```sql
SELECT
    first_name,
    UPPER(first_name) AS uppercase_name
FROM users;
```

Result:

| first_name | uppercase_name |
| --- | --- |
| Alice | ALICE |
| Bob | BOB |
| Charlie | CHARLIE |

Common use cases:

* Standardizing text for display.
* Case-insensitive comparisons.
* Formatting reports.
* Normalizing search values.

# 🗁 LOWER()

`LOWER()` converts all alphabetic characters in a string to lowercase.

Syntax:

```sql
LOWER(string)
```

Example:

```sql
SELECT LOWER('HELLO WORLD');
```

Result:

```text
hello world
```

**Using LOWER with a table**

```sql
SELECT
    email,
    LOWER(email) AS normalized_email
FROM users;
```

This produces lowercase email values.

**Case-insensitive comparison**

```sql
SELECT *
FROM users
WHERE LOWER(email) = LOWER('ALICE@EXAMPLE.COM');
```

This allows the comparison to match regardless of the input's letter case.

For frequent case-insensitive searches, PostgreSQL also supports the `citext` extension and expression indexes.

# 🗁 INITCAP()

`INITCAP()` converts the first letter of each word to uppercase and the remaining letters to lowercase.

Syntax:

```sql
INITCAP(string)
```

Example:

```sql
SELECT INITCAP('hello world');
```

Result:

```text
Hello World
```

Another example:

```sql
SELECT INITCAP('software ENGINEER');
```

Result:

```text
Software Engineer
```

**Using INITCAP with a table**

```sql
SELECT
    INITCAP(first_name || ' ' || last_name) AS full_name
FROM users;
```

This formats names in title case.

# 🗁 CONCAT()

`CONCAT()` combines two or more values into a single string.

Syntax:

```sql
CONCAT(value1, value2, ...)
```

Example:

```sql
SELECT CONCAT('Hello', ' ', 'World');
```

Result:

```text
Hello World
```

**Combining table columns**

```sql
SELECT
    CONCAT(first_name, ' ', last_name) AS full_name
FROM users;
```

Result:

| full_name |
| --- |
| Alice Johnson |
| Bob Smith |
| Charlie Brown |

**Important:** PostgreSQL's CONCAT converts arguments to text and treats NULL arguments as empty strings.

Example:

```sql
SELECT CONCAT('Hello', NULL, 'World');
```

Result:

```text
HelloWorld
```

# 🗁 CONCAT_WS()

`CONCAT_WS()` means concatenate with separator.

It combines multiple values using a specified separator.

Syntax:

```sql
CONCAT_WS(separator, value1, value2, ...)
```

Example:

```sql
SELECT CONCAT_WS('-', '2026', '11', '24');
```

Result:

```text
2026-11-24
```

**Combining names**

```sql
SELECT
    CONCAT_WS(' ', first_name, last_name) AS full_name
FROM users;
```

**Combining address components**

```sql
SELECT CONCAT_WS(', ', 'House 10', 'Road 5', 'Dhaka');
```

Result:

```text
House 10, Road 5, Dhaka
```

Unlike CONCAT, CONCAT_WS skips NULL arguments after the separator.

The separator itself should not be NULL if you want a normal concatenated result.

# 🗁 String Concatenation Operator

PostgreSQL supports the `||` operator for concatenating strings.

Example:

```sql
SELECT 'Hello' || ' ' || 'World';
```

Result:

```text
Hello World
```

Using table columns:

```sql
SELECT
    first_name || ' ' || last_name AS full_name
FROM users;
```

**Important difference from CONCAT:**

```sql
SELECT 'Hello' || NULL;
```

Result:

```text
NULL
```

The concatenation operator returns NULL when an operand is NULL.

Compare:

```sql
SELECT CONCAT('Hello', NULL);
```

Result:

```text
Hello
```

Use CONCAT or CONCAT_WS when you want NULL arguments treated as empty or skipped.

# 🗁 LENGTH()

`LENGTH()` returns the number of characters in a string in PostgreSQL.

Syntax:

```sql
LENGTH(string)
```

Example:

```sql
SELECT LENGTH('Hello');
```

Result:

```text
5
```

**Using LENGTH with a table**

```sql
SELECT
    first_name,
    LENGTH(first_name) AS name_length
FROM users;
```

Result:

| first_name | name_length |
| --- | ---: |
| Alice | 5 |
| Bob | 3 |
| Charlie | 7 |

For PostgreSQL text values, LENGTH counts characters rather than bytes.

For example:

```sql
SELECT LENGTH('বাংলা');
```

The result depends on the number of characters represented by the string, not its UTF-8 byte size.

# 🗁 CHAR_LENGTH()

`CHAR_LENGTH()` returns the number of characters in a string.

It is equivalent to PostgreSQL's `CHARACTER_LENGTH()`.

Example:

```sql
SELECT CHAR_LENGTH('Database');
```

Result:

```text
8
```

This is useful for validating text length.

Example:

```sql
SELECT *
FROM users
WHERE CHAR_LENGTH(first_name) > 5;
```

This retrieves users whose first names contain more than five characters.

# 🗁 OCTET_LENGTH()

`OCTET_LENGTH()` returns the number of bytes used by a string.

Syntax:

```sql
OCTET_LENGTH(string)
```

Example:

```sql
SELECT OCTET_LENGTH('Hello');
```

Result:

```text
5
```

For ASCII characters, the number of bytes generally equals the number of characters in UTF-8.

For multibyte Unicode characters, the values can differ.

Example:

```sql
SELECT
    LENGTH('বাংলা') AS character_count,
    OCTET_LENGTH('বাংলা') AS byte_count;
```

This demonstrates the difference between character count and byte count.

Common use cases:

* Estimating text storage requirements.
* Checking encoded data sizes.
* Understanding Unicode storage.
* Working with protocols and byte limits.

# 🗁 TRIM()

`TRIM()` removes specified characters from the beginning and end of a string.

By default, it removes spaces.

Syntax:

```sql
TRIM([LEADING | TRAILING | BOTH] [characters FROM] string)
```

Example:

```sql
SELECT TRIM('   Hello World   ');
```

Result:

```text
Hello World
```

**Remove a specified character**

```sql
SELECT TRIM(BOTH '-' FROM '---Hello---');
```

Result:

```text
Hello
```

**Remove characters from the beginning**

```sql
SELECT TRIM(LEADING '-' FROM '---Hello---');
```

Result:

```text
Hello---
```

**Remove characters from the end**

```sql
SELECT TRIM(TRAILING '-' FROM '---Hello---');
```

Result:

```text
---Hello
```

TRIM removes matching characters from the specified ends, not arbitrary substrings.

# 🗁 LTRIM()

`LTRIM()` removes specified characters from the left side of a string.

Syntax:

```sql
LTRIM(string [, characters])
```

Example:

```sql
SELECT LTRIM('   Hello');
```

Result:

```text
Hello
```

Remove specified characters:

```sql
SELECT LTRIM('00012345', '0');
```

Result:

```text
12345
```

This can be useful when removing unwanted leading characters from text values.

# 🗁 RTRIM()

`RTRIM()` removes specified characters from the right side of a string.

Syntax:

```sql
RTRIM(string [, characters])
```

Example:

```sql
SELECT RTRIM('Hello   ');
```

Result:

```text
Hello
```

Remove trailing zeros from text:

```sql
SELECT RTRIM('123.45000', '0');
```

Result:

```text
123.45
```

This operates on text characters. It is not a replacement for numeric rounding or formatting.

# 🗁 SUBSTRING()

`SUBSTRING()` extracts a portion of a string.

Syntax:

```sql
SUBSTRING(string FROM start [FOR count])
```

Example:

```sql
SELECT SUBSTRING('Hello World' FROM 1 FOR 5);
```

Result:

```text
Hello
```

**Extract from a specific position**

```sql
SELECT SUBSTRING('Database' FROM 5);
```

Result:

```text
base
```

**Extract part of an email**

```sql
SELECT SUBSTRING(email FROM 1 FOR 5)
FROM users;
```

**Extract domain names**

```sql
SELECT SUBSTRING(email FROM POSITION('@' IN email) + 1)
FROM users;
```

PostgreSQL string positions start at 1.

# 🗁 LEFT()

`LEFT()` extracts a specified number of characters from the beginning of a string.

Syntax:

```sql
LEFT(string, count)
```

Example:

```sql
SELECT LEFT('Database Management', 8);
```

Result:

```text
Database
```

**Using LEFT with a table**

```sql
SELECT
    email,
    LEFT(email, 5) AS email_prefix
FROM users;
```

This extracts the first five characters of each email address.

# 🗁 RIGHT()

`RIGHT()` extracts a specified number of characters from the end of a string.

Syntax:

```sql
RIGHT(string, count)
```

Example:

```sql
SELECT RIGHT('Database Management', 10);
```

Result:

```text
Management
```

**Extract the email domain**

```sql
SELECT
    email,
    RIGHT(email, LENGTH(email) - POSITION('@' IN email)) AS domain
FROM users;
```

A more direct approach uses SUBSTRING:

```sql
SELECT
    email,
    SUBSTRING(email FROM POSITION('@' IN email) + 1) AS domain
FROM users;
```

# 🗁 REPLACE()

`REPLACE()` replaces all occurrences of a specified substring with another substring.

Syntax:

```sql
REPLACE(string, from_substring, to_substring)
```

Example:

```sql
SELECT REPLACE('Hello World', 'World', 'PostgreSQL');
```

Result:

```text
Hello PostgreSQL
```

**Replace spaces**

```sql
SELECT REPLACE('Hello World', ' ', '-');
```

Result:

```text
Hello-World
```

**Replace text in a table**

```sql
SELECT
    REPLACE(phone, '017', '+88017') AS formatted_phone
FROM users;
```

This replaces matching occurrences of the specified substring.

REPLACE performs literal text replacement, not regular-expression replacement.

# 🗁 POSITION()

`POSITION()` returns the starting position of a substring inside another string.

Syntax:

```sql
POSITION(substring IN string)
```

Example:

```sql
SELECT POSITION('World' IN 'Hello World');
```

Result:

```text
7
```

If the substring is not found, PostgreSQL returns zero.

**Find the @ position in an email**

```sql
SELECT
    email,
    POSITION('@' IN email) AS at_position
FROM users;
```

This is useful when extracting parts of email addresses or parsing structured text.

# 🗁 STRPOS()

`STRPOS()` also finds the position of a substring within a string.

Syntax:

```sql
STRPOS(string, substring)
```

Example:

```sql
SELECT STRPOS('Hello World', 'World');
```

Result:

```text
7
```

POSITION and STRPOS perform the same basic operation but use different argument syntax.

```sql
SELECT POSITION('World' IN 'Hello World');

SELECT STRPOS('Hello World', 'World');
```

# 🗁 REPEAT()

`REPEAT()` repeats a string a specified number of times.

Syntax:

```sql
REPEAT(string, count)
```

Example:

```sql
SELECT REPEAT('Hello ', 3);
```

Result:

```text
Hello Hello Hello
```

Another example:

```sql
SELECT REPEAT('*', 10);
```

Result:

```text
**********
```

Useful for:

* Generating simple text patterns.
* Formatting output.
* Creating test strings.
* Producing placeholder text.

# 🗁 REVERSE()

`REVERSE()` reverses the order of characters in a string.

Syntax:

```sql
REVERSE(string)
```

Example:

```sql
SELECT REVERSE('Database');
```

Result:

```text
esabataD
```

Another example:

```sql
SELECT REVERSE('Hello World');
```

Result:

```text
dlroW olleH
```

It can be useful for experimentation and certain text-processing operations, but it is not a general-purpose method for validating palindromes or processing linguistic text.

# 🗁 LPAD()

`LPAD()` adds characters to the beginning of a string until it reaches a specified length.

Syntax:

```sql
LPAD(string, length, fill)
```

Example:

```sql
SELECT LPAD('123', 6, '0');
```

Result:

```text
000123
```

**Format numeric identifiers**

```sql
SELECT LPAD(id::text, 6, '0')
FROM users;
```

This produces identifiers such as:

```text
000001
000002
000003
```

If the original string is longer than the requested length, PostgreSQL truncates it to the specified length.

# 🗁 RPAD()

`RPAD()` adds characters to the end of a string until it reaches a specified length.

Syntax:

```sql
RPAD(string, length, fill)
```

Example:

```sql
SELECT RPAD('Hello', 10, '.');
```

Result:

```text
Hello.....
```

Another example:

```sql
SELECT RPAD('ID', 8, '-');
```

Result:

```text
ID------
```

Like LPAD, RPAD truncates an input string if it already exceeds the requested length.

# 🗁 SPLIT_PART()

`SPLIT_PART()` splits a string using a delimiter and returns the requested field.

Syntax:

```sql
SPLIT_PART(string, delimiter, field_number)
```

Example:

```sql
SELECT SPLIT_PART('alice@example.com', '@', 1);
```

Result:

```text
alice
```

Extract the email domain:

```sql
SELECT SPLIT_PART('alice@example.com', '@', 2);
```

Result:

```text
example.com
```

**Split a full name**

```sql
SELECT
    SPLIT_PART('Alice Johnson Smith', ' ', 1) AS first_part,
    SPLIT_PART('Alice Johnson Smith', ' ', 2) AS second_part,
    SPLIT_PART('Alice Johnson Smith', ' ', 3) AS third_part;
```

**Extract a portion of a dotted version**

```sql
SELECT SPLIT_PART('1.25.3', '.', 2);
```

Result:

```text
25
```

SPLIT_PART is useful for extracting values from consistently delimited text.

# 🗁 REGEXP_REPLACE()

`REGEXP_REPLACE()` replaces text that matches a regular expression.

Syntax:

```sql
REGEXP_REPLACE(string, pattern, replacement [, flags])
```

Example:

```sql
SELECT REGEXP_REPLACE(
    'Hello123World',
    '[0-9]+',
    ''
);
```

Result:

```text
HelloWorld
```

**Remove all non-digit characters**

```sql
SELECT REGEXP_REPLACE(
    'Phone: 017-1234-5678',
    '[^0-9]',
    '',
    'g'
);
```

Result:

```text
01712345678
```

The `g` flag means global replacement, replacing all matching occurrences.

Without the global flag, only the first match is replaced.

**Replace multiple spaces with one space**

```sql
SELECT REGEXP_REPLACE(
    'Hello     World',
    '\s+',
    ' ',
    'g'
);
```

Result:

```text
Hello World
```

**Extract digits from a string**

```sql
SELECT REGEXP_REPLACE(
    'Order #12345',
    '[^0-9]',
    '',
    'g'
);
```

Result:

```text
12345
```

Regular expressions are powerful but can be more expensive than simple string operations.

Use REPLACE when literal replacement is sufficient.

# 🗁 REGEXP_MATCHES()

`REGEXP_MATCHES()` finds text matching a regular expression.

It returns matching portions as a text array.

Syntax:

```sql
REGEXP_MATCHES(string, pattern [, flags])
```

Example:

```sql
SELECT REGEXP_MATCHES(
    'Order ID: 12345',
    '[0-9]+'
);
```

Result:

```text
{12345}
```

**Extract multiple numbers**

```sql
SELECT REGEXP_MATCHES(
    'Product 12 costs 500',
    '[0-9]+',
    'g'
);
```

This returns each matching number as a separate result row.

**Extract an email-like pattern**

```sql
SELECT REGEXP_MATCHES(
    'Contact alice@example.com today',
    '([A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Za-z]{2,})'
);
```

This demonstrates pattern matching, but it is not a complete email validation strategy.

# 🗁 FORMAT()

`FORMAT()` creates formatted strings using placeholders.

Syntax:

```sql
FORMAT(format_string, argument1, argument2, ...)
```

Example:

```sql
SELECT FORMAT(
    'Hello %s',
    'Alice'
);
```

Result:

```text
Hello Alice
```

**Multiple placeholders**

```sql
SELECT FORMAT(
    'User: %s, Age: %s',
    'Alice',
    25
);
```

Result:

```text
User: Alice, Age: 25
```

**Format database records**

```sql
SELECT
    FORMAT(
        'Employee: %s | Department: %s',
        first_name,
        city
    ) AS employee_info
FROM users;
```

Common placeholders:

| Placeholder | Purpose |
| --- | --- |
| `%s` | String representation |
| `%I` | SQL identifier, safely quoted |
| `%L` | SQL literal, safely quoted |
| `%%` | Literal percent sign |

`%I` and `%L` are especially useful in dynamic SQL construction.

Example:

```sql
SELECT FORMAT(
    'SELECT * FROM %I WHERE email = %L',
    'users',
    'alice@example.com'
);
```

This generates a SQL statement with properly quoted identifiers and literals.

For application code, parameterized queries are still preferable for handling user-provided values.

# 🗁 COALESCE() with String Functions

`COALESCE()` returns the first non-NULL value from its arguments.

It is useful when combining strings that may contain NULL values.

Example:

```sql
SELECT
    COALESCE(first_name, 'Unknown') AS first_name
FROM users;
```

**Combine names safely**

```sql
SELECT
    CONCAT_WS(
        ' ',
        COALESCE(first_name, 'Unknown'),
        COALESCE(last_name, '')
    ) AS full_name
FROM users;
```

**Provide a default description**

```sql
SELECT
    COALESCE(description, 'No description available')
FROM users;
```

This avoids unexpected NULL results in text output.

# 🗁 String Functions with WHERE

String functions can be used inside WHERE conditions.

Example:

```sql
SELECT *
FROM users
WHERE UPPER(city) = 'DHAKA';
```

Find users whose names start with A:

```sql
SELECT *
FROM users
WHERE LEFT(first_name, 1) = 'A';
```

Find emails containing a particular domain:

```sql
SELECT *
FROM users
WHERE POSITION('@example.com' IN email) > 0;
```

Find names longer than five characters:

```sql
SELECT *
FROM users
WHERE LENGTH(first_name) > 5;
```

For case-insensitive pattern matching, PostgreSQL also supports `ILIKE`.

```sql
SELECT *
FROM users
WHERE email ILIKE '%@EXAMPLE.COM';
```

ILIKE performs case-insensitive pattern matching according to the applicable locale and collation behavior.

# 🗁 String Functions with UPDATE

String functions can transform stored values during UPDATE operations.

Example:

```sql
UPDATE users
SET email = LOWER(email);
```

Convert names to title case:

```sql
UPDATE users
SET
    first_name = INITCAP(first_name),
    last_name = INITCAP(last_name);
```

Remove leading and trailing spaces:

```sql
UPDATE users
SET
    first_name = TRIM(first_name),
    last_name = TRIM(last_name);
```

Replace a phone prefix:

```sql
UPDATE users
SET phone = REPLACE(phone, '017', '+88017')
WHERE phone LIKE '017%';
```

Always use an appropriate WHERE condition when updating selected records.

# 🗁 String Functions with ORDER BY

You can sort records based on transformed text.

Example:

```sql
SELECT *
FROM users
ORDER BY LOWER(first_name);
```

This sorts names using lowercase expressions.

Sort by the length of names:

```sql
SELECT
    first_name,
    LENGTH(first_name) AS name_length
FROM users
ORDER BY LENGTH(first_name) DESC;
```

Sort by extracted email domain:

```sql
SELECT
    email,
    SPLIT_PART(email, '@', 2) AS domain
FROM users
ORDER BY domain;
```

# 🗁 NULL Behavior in String Functions

Different string functions handle NULL differently.

Examples:

```sql
SELECT CONCAT('Hello', NULL);
```

Result:

```text
Hello
```

```sql
SELECT 'Hello' || NULL;
```

Result:

```text
NULL
```

```sql
SELECT UPPER(NULL);
```

Result:

```text
NULL
```

```sql
SELECT LENGTH(NULL);
```

Result:

```text
NULL
```

Most ordinary string functions return NULL when their required string input is NULL.

However, functions such as CONCAT and CONCAT_WS have special NULL-handling behavior.

Always understand the NULL semantics of the function being used.

# 🗁 String Functions and Unicode

PostgreSQL supports Unicode text, but character count, byte count, and visual character count are not necessarily the same.

Consider:

```sql
SELECT
    LENGTH('A') AS latin_characters,
    OCTET_LENGTH('A') AS latin_bytes;
```

And:

```sql
SELECT
    LENGTH('বাংলা') AS unicode_characters,
    OCTET_LENGTH('বাংলা') AS unicode_bytes;
```

A character may require multiple bytes in UTF-8.

Additionally, some visible symbols consist of multiple Unicode code points.

For example, an emoji may contain multiple code points joined together.

Therefore:

* LENGTH counts database characters.
* OCTET_LENGTH counts bytes.
* Neither necessarily measures the number of user-perceived visual characters.

For advanced Unicode normalization and character-processing requirements, consider the database encoding, collation, and application-level Unicode handling.

# 🗁 Common Mistakes

**Confusing LENGTH with OCTET_LENGTH**

LENGTH counts characters, while OCTET_LENGTH counts bytes.

**Using concatenation without considering NULL**

The `||` operator returns NULL when either operand is NULL.

**Using TRIM to remove text from the middle**

TRIM only removes matching characters from the selected ends.

**Confusing REPLACE with REGEXP_REPLACE**

REPLACE performs literal substring replacement. REGEXP_REPLACE uses regular expressions.

**Assuming POSITION returns one-based indexes for missing values**

POSITION returns zero when the requested substring is not found.

**Using SPLIT_PART on inconsistent data**

SPLIT_PART assumes the delimiter structure is sufficiently consistent for the requested field.

**Ignoring string truncation in LPAD and RPAD**

These functions can truncate input when its length exceeds the requested output length.

**Using LOWER or UPPER without considering indexing**

Applying a function to an indexed column can prevent a normal index from being used directly.

For frequent case-insensitive searches, consider an expression index:

```sql
CREATE INDEX idx_users_lower_email
ON users(LOWER(email));
```

Then:

```sql
SELECT *
FROM users
WHERE LOWER(email) = 'alice@example.com';
```

**Using regular expressions unnecessarily**

Simple functions such as REPLACE, POSITION, and SPLIT_PART are usually easier to understand when they satisfy the requirement.

**Assuming title case handles every personal name correctly**

INITCAP applies general word capitalization rules. It does not understand every language's personal-name conventions.

# 🗁 Practical Exercises

Create a table:

```sql
CREATE TABLE contacts (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    first_name VARCHAR(100),
    last_name VARCHAR(100),
    email VARCHAR(150),
    phone VARCHAR(30),
    address TEXT
);
```

Insert sample records:

```sql
INSERT INTO contacts
    (first_name, last_name, email, phone, address)
VALUES
    (
        ' alice ',
        ' johnson ',
        'ALICE@EXAMPLE.COM',
        '017-1234-5678',
        'House 10, Road 5, Dhaka'
    ),
    (
        'bob',
        'smith',
        'BOB@EXAMPLE.COM',
        '018-9876-5432',
        'House 20, Road 3, Gazipur'
    ),
    (
        'charlie',
        'brown',
        'CHARLIE@EXAMPLE.COM',
        '019-5555-1234',
        'House 5, Road 8, Chattogram'
    );
```

**Exercise: Case Conversion**

* Convert first names to uppercase.
* Convert last names to lowercase.
* Format full names using INITCAP.
* Normalize email addresses to lowercase.

**Exercise: Concatenation**

* Combine first and last names.
* Combine address components using CONCAT_WS.
* Generate formatted contact information.
* Compare CONCAT with the `||` operator when NULL values exist.

**Exercise: String Length**

* Calculate first-name lengths.
* Calculate email lengths.
* Find names containing more than five characters.
* Compare LENGTH with OCTET_LENGTH using Unicode text.

**Exercise: Trimming**

* Remove spaces from first names.
* Remove spaces from last names.
* Remove leading zeros from text identifiers.
* Remove selected characters from both ends.

**Exercise: Extraction**

* Extract the first three characters of each name.
* Extract the last four characters of phone numbers.
* Extract email usernames.
* Extract email domains.
* Extract portions of addresses using SUBSTRING.

**Exercise: Replacement**

* Replace spaces with hyphens.
* Replace phone number prefixes.
* Remove unwanted characters.
* Replace specific words in descriptions.

**Exercise: Padding and Formatting**

* Generate six-digit user IDs using LPAD.
* Format identifiers using RPAD.
* Generate formatted contact messages using FORMAT.
* Create repeated text patterns.

**Exercise: String Splitting**

* Extract email usernames using SPLIT_PART.
* Extract email domains.
* Extract address components.
* Split version strings such as `2.5.10`.

**Exercise: Regular Expressions**

* Remove all non-digit characters from phone numbers.
* Replace multiple spaces with one space.
* Extract numbers from descriptions.
* Extract email-like patterns from text.

**Exercise: Data Cleaning**

* Normalize first and last names.
* Convert emails to lowercase.
* Remove unnecessary spaces.
* Standardize phone numbers.
* Compare records before and after transformation.

**Exercise: Performance**

* Create an expression index on LOWER(email).
* Query using LOWER(email).
* Inspect the execution plan.
* Compare the query plan with and without the expression index.

# 🗁 Knowledge Check

* What are SQL string functions?
* What is the difference between UPPER and LOWER?
* What does INITCAP do?
* What is the difference between CONCAT and CONCAT_WS?
* How does the `||` operator handle NULL?
* What is the difference between LENGTH and OCTET_LENGTH?
* What does CHAR_LENGTH return?
* How does TRIM differ from LTRIM and RTRIM?
* What is the purpose of SUBSTRING?
* What is the difference between LEFT and RIGHT?
* What does REPLACE do?
* What is the difference between POSITION and STRPOS?
* What does REPEAT do?
* What does REVERSE do?
* What is the difference between LPAD and RPAD?
* How does SPLIT_PART work?
* What is the difference between REPLACE and REGEXP_REPLACE?
* What does the global regular-expression flag `g` do?
* What does REGEXP_MATCHES return?
* How does FORMAT use placeholders?
* How can COALESCE help with NULL string values?
* How can string functions be used with WHERE and UPDATE?
* Why can functions applied to indexed columns affect query performance?
* What is the difference between character count and byte count?
* Why does Unicode make string-length calculations more complicated?

# 🗁 Key Takeaways

* String functions manipulate and analyze text values.
* UPPER, LOWER, and INITCAP transform letter casing.
* CONCAT and CONCAT_WS combine strings.
* The `||` operator concatenates values but propagates NULL.
* LENGTH and CHAR_LENGTH count characters in PostgreSQL.
* OCTET_LENGTH measures bytes.
* TRIM, LTRIM, and RTRIM remove characters from string boundaries.
* SUBSTRING, LEFT, and RIGHT extract text.
* REPLACE performs literal text replacement.
* POSITION and STRPOS locate substrings.
* LPAD and RPAD format strings using padding.
* SPLIT_PART extracts delimiter-separated fields.
* REGEXP_REPLACE and REGEXP_MATCHES support pattern-based processing.
* FORMAT generates formatted text.
* COALESCE provides fallback values for NULL inputs.
* Expression indexes can improve queries involving transformed text.
* Unicode character counts and byte counts are different concepts.

# 🗁 Further Reading

* [PostgreSQL Documentation — String Functions and Operators](https://www.postgresql.org/docs/current/functions-string.html)
* [PostgreSQL Documentation — Pattern Matching](https://www.postgresql.org/docs/current/functions-matching.html)
* [PostgreSQL Documentation — Collation Support](https://www.postgresql.org/docs/current/collation.html)
* [PostgreSQL Documentation — Indexes on Expressions](https://www.postgresql.org/docs/current/indexes-expressional.html)
* [PostgreSQL Documentation — Character Set Support](https://www.postgresql.org/docs/current/multibyte.html)
