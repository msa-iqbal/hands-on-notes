# PostgreSQL Extensions

PostgreSQL extensions allow you to add new functionality to a PostgreSQL database without modifying the PostgreSQL server's core source code.

An extension can provide additional data types, functions, operators, indexes, procedural languages, and other database capabilities.

PostgreSQL includes a powerful extension system that makes it possible to customize a database for different application requirements.

For example:

* `pgcrypto` provides cryptographic functions.
* `uuid-ossp` provides functions for generating UUIDs.
* `hstore` provides key-value storage.
* `pg_trgm` provides trigram-based text similarity and indexing.
* `PostGIS` adds geographic and spatial database capabilities.
* `pg_stat_statements` provides SQL statement execution statistics.

# 🗁 What Is a PostgreSQL Extension?

A PostgreSQL extension is a packaged collection of database objects and supporting files that adds functionality to PostgreSQL.

An extension may contain:

* SQL functions
* Custom data types
* Operators
* Index operator classes
* Casts
* Views
* Procedural language support
* Native compiled modules

For example, PostgreSQL does not provide every specialized geographic operation in its core functionality. PostGIS adds spatial types, functions, and indexing capabilities through an extension.

# 🗁 Why Use Extensions?

Extensions help developers extend PostgreSQL without implementing every feature themselves.

Common reasons include:

* Adding specialized database functionality.
* Supporting new data types.
* Performing advanced text searches.
* Generating UUID values.
* Implementing geographic queries.
* Monitoring database performance.
* Performing cryptographic operations.
* Reusing established PostgreSQL functionality.

Extensions make PostgreSQL adaptable to different application domains.

# 🗁 Extension Availability vs Installation

An important distinction exists between an extension being available on a PostgreSQL server and being installed in a database.

**Available extension**

The extension's required files are installed on the PostgreSQL server and PostgreSQL recognizes its installation scripts and metadata.

**Installed extension**

The extension has been created inside a particular database using `CREATE EXTENSION`.

For example, installing PostgreSQL with the appropriate extension package may make `pgcrypto` available, but it does not automatically create the extension in every database.

Extensions are generally installed separately in each database where they are needed.

# 🗁 List Available Extensions

Use `pg_available_extensions` to inspect extensions available to the PostgreSQL server.

```sql
SELECT
    name,
    default_version,
    installed_version,
    comment
FROM pg_available_extensions
ORDER BY name;
```

Important columns:

| Column | Description |
| --- | --- |
| `name` | Extension name |
| `default_version` | Default version available |
| `installed_version` | Version currently installed in this database |
| `comment` | Description of the extension |

To search for a particular extension:

```sql
SELECT
    name,
    default_version,
    installed_version
FROM pg_available_extensions
WHERE name = 'pgcrypto';
```

An empty `installed_version` indicates that the extension is not currently installed in the connected database.

# 🗁 List Installed Extensions

Use `pg_extension` to inspect extensions installed in the current database.

```sql
SELECT
    extname AS extension_name,
    extversion AS extension_version,
    extnamespace::regnamespace AS extension_schema
FROM pg_extension
ORDER BY extname;
```

You can also use the PSQL meta-command:

```sql
\dx
```

Display additional information:

```sql
\dx+
```

Remember that `pg_extension` describes extensions installed in the current database, not every extension available on the PostgreSQL server.

# 🗁 Install an Extension

Use `CREATE EXTENSION` to install an available extension into the current database.

Syntax:

```sql
CREATE EXTENSION extension_name;
```

Example:

```sql
CREATE EXTENSION pgcrypto;
```

Install an extension only if it does not already exist:

```sql
CREATE EXTENSION IF NOT EXISTS pgcrypto;
```

This prevents an error when the extension is already installed.

However, it does not upgrade an existing extension or change its configuration.

# 🗁 Install an Extension in a Specific Schema

Some extensions support installation into a specified schema.

Example:

```sql
CREATE SCHEMA extensions;

CREATE EXTENSION pgcrypto
WITH SCHEMA extensions;
```

The extension's objects are installed into the specified schema when its installation scripts support that arrangement.

You can inspect the extension's schema:

```sql
SELECT
    extname,
    extnamespace::regnamespace AS schema_name
FROM pg_extension
WHERE extname = 'pgcrypto';
```

**Important:** Not every extension supports arbitrary schema placement. Some extensions require or enforce a particular schema.

# 🗁 Inspect Extension Information

PostgreSQL provides additional metadata through `pg_extension`.

```sql
SELECT
    e.extname,
    e.extversion,
    n.nspname AS schema_name,
    e.extrelocatable
FROM pg_extension e
JOIN pg_namespace n
    ON n.oid = e.extnamespace
ORDER BY e.extname;
```

The `extrelocatable` column indicates whether the extension is marked as relocatable.

A relocatable extension can generally be moved to another schema using `ALTER EXTENSION ... SET SCHEMA`, subject to its requirements.

# 🗁 Update an Extension

Extensions can have multiple available versions.

Inspect available versions:

```sql
SELECT
    name,
    version,
    installed
FROM pg_available_extension_versions
WHERE name = 'pgcrypto'
ORDER BY version;
```

Upgrade an installed extension to its default available version:

```sql
ALTER EXTENSION pgcrypto UPDATE;
```

Specify a target version:

```sql
ALTER EXTENSION pgcrypto
UPDATE TO '1.3';
```

The target version must be available, and the extension must provide an appropriate upgrade path.

Check the installed version afterward:

```sql
SELECT
    extname,
    extversion
FROM pg_extension
WHERE extname = 'pgcrypto';
```

**Important:** Extension upgrades can change database behavior or introduce compatibility considerations. Review extension release notes and test upgrades before applying them to production.

# 🗁 Remove an Extension

Use `DROP EXTENSION` to uninstall an extension from the current database.

```sql
DROP EXTENSION pgcrypto;
```

Avoid an error if it does not exist:

```sql
DROP EXTENSION IF EXISTS pgcrypto;
```

Use `CASCADE` to remove dependent objects:

```sql
DROP EXTENSION pgcrypto CASCADE;
```

**Important:** Dropping an extension removes the database objects belonging to it. `CASCADE` may also remove dependent objects that rely on the extension.

Removing an extension from a database does not necessarily remove its files from the PostgreSQL server.

# 🗁 Common PostgreSQL Extensions

The following extensions provide useful functionality for different application requirements.

| Extension | Main Purpose |
| --- | --- |
| `pgcrypto` | Cryptographic functions |
| `uuid-ossp` | UUID generation |
| `hstore` | Key-value data storage |
| `pg_trgm` | Trigram text similarity and indexing |
| `citext` | Case-insensitive character strings |
| `btree_gin` | B-tree-like operator classes for GIN indexes |
| `btree_gist` | B-tree-like operator classes for GiST indexes |
| `pg_stat_statements` | SQL execution statistics |
| `PostGIS` | Geographic and spatial functionality |

The availability of these extensions depends on the PostgreSQL installation, operating system packages, and hosting environment.

# 🗁 pgcrypto

`pgcrypto` provides cryptographic functions.

It supports operations such as:

* Hash generation
* Message authentication codes
* Encryption and decryption
* Random byte generation
* Password hashing

Install it:

```sql
CREATE EXTENSION pgcrypto;
```

Generate a SHA-256 hash:

```sql
SELECT encode(
    digest('hello world', 'sha256'),
    'hex'
);
```

Generate random bytes:

```sql
SELECT encode(
    gen_random_bytes(16),
    'hex'
);
```

Generate a password hash:

```sql
SELECT crypt(
    'my_password',
    gen_salt('bf')
);
```

Verify a password against its stored hash:

```sql
SELECT crypt(
    'my_password',
    stored_hash
) = stored_hash;
```

In this example, `stored_hash` represents a previously stored password hash.

For application authentication, use a password-hashing method with appropriate work factors and security settings. Never store plaintext passwords.

# 🗁 uuid-ossp

The `uuid-ossp` extension provides functions for generating universally unique identifiers.

Install it:

```sql
CREATE EXTENSION "uuid-ossp";
```

Generate a UUID:

```sql
SELECT uuid_generate_v4();
```

Create a table using UUID values:

```sql
CREATE TABLE users (
    id UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
    name VARCHAR(100) NOT NULL,
    email VARCHAR(150) UNIQUE
);
```

Insert a user:

```sql
INSERT INTO users (name, email)
VALUES ('Alice', 'alice@example.com');
```

The UUID default automatically generates an identifier when a row is inserted without an explicit ID.

PostgreSQL also provides built-in UUID functionality in modern versions, including `gen_random_uuid()`. Therefore, `uuid-ossp` is not always necessary when the only requirement is UUID version 4 generation.

# 🗁 hstore

The `hstore` extension provides a key-value data type that stores multiple key-value pairs in a single column.

Install it:

```sql
CREATE EXTENSION hstore;
```

Create a table:

```sql
CREATE TABLE products (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    attributes HSTORE
);
```

Insert a record:

```sql
INSERT INTO products (name, attributes)
VALUES (
    'Laptop',
    '"brand"=>"Dell", "color"=>"Black", "ram"=>"16GB"'::hstore
);
```

Read a specific key:

```sql
SELECT
    name,
    attributes -> 'brand' AS brand
FROM products;
```

Check whether a key exists:

```sql
SELECT *
FROM products
WHERE attributes ? 'color';
```

Update a key:

```sql
UPDATE products
SET attributes = attributes || '"storage"=>"512GB"'::hstore
WHERE id = 1;
```

`hstore` is useful for flexible key-value attributes. For many modern application requirements, PostgreSQL's `JSONB` type is a more feature-rich alternative.

# 🗁 pg_trgm

`pg_trgm` provides trigram-based text similarity operations.

A trigram is a sequence of three consecutive characters extracted from a string.

For example, the word `postgres` can be represented by overlapping three-character sequences, with boundary padding used by PostgreSQL's trigram implementation.

Install the extension:

```sql
CREATE EXTENSION pg_trgm;
```

Compare string similarity:

```sql
SELECT similarity(
    'postgres',
    'postgre'
);
```

Find similar product names:

```sql
SELECT
    product_name,
    similarity(
        product_name,
        'wireles mouse'
    ) AS similarity_score
FROM products
WHERE product_name % 'wireles mouse'
ORDER BY similarity_score DESC;
```

The `%` operator checks whether similarity exceeds the configured threshold.

Create a GIN trigram index:

```sql
CREATE INDEX idx_products_name_trgm
ON products
USING GIN (product_name gin_trgm_ops);
```

This can improve supported similarity and pattern-matching searches on large text columns.

# 🗁 citext

The `citext` extension provides a case-insensitive character string data type.

Install it:

```sql
CREATE EXTENSION citext;
```

Create a table:

```sql
CREATE TABLE accounts (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    email CITEXT UNIQUE NOT NULL
);
```

Insert an email:

```sql
INSERT INTO accounts (email)
VALUES ('Alice@example.com');
```

A second insert with a case-only variation conflicts with the unique constraint:

```sql
INSERT INTO accounts (email)
VALUES ('alice@EXAMPLE.COM');
```

The `citext` type makes comparisons case-insensitive according to its collation and locale behavior.

It is useful for case-insensitive identifiers such as email addresses, although application-specific normalization rules may still be necessary.

# 🗁 btree_gin and btree_gist

These extensions provide additional operator classes that allow certain B-tree-compatible data types to be used with GIN or GiST indexes.

Install them:

```sql
CREATE EXTENSION btree_gin;

CREATE EXTENSION btree_gist;
```

For example, `btree_gin` can support a multicolumn GIN index containing both a text search vector and an integer value.

```sql
CREATE INDEX idx_products_search
ON products
USING GIN (
    product_name gin_trgm_ops,
    id
);
```

This example requires the relevant operator classes and compatible column types. The exact index design should be based on the operators used by the application's queries.

These extensions are specialized indexing tools, not general replacements for ordinary B-tree indexes.

# 🗁 pg_stat_statements

`pg_stat_statements` tracks planning and execution statistics for SQL statements.

It is useful for identifying expensive queries and understanding database workload patterns.

The extension must be available on the server. It also requires configuration through `shared_preload_libraries`, which requires a PostgreSQL server restart when changed.

Configure the server:

```conf
shared_preload_libraries = 'pg_stat_statements'
```

If other libraries are already configured, preserve them in the setting:

```conf
shared_preload_libraries = 'pg_stat_statements,other_library'
```

Restart PostgreSQL after changing this setting.

Then install the extension in the database where you want to query its statistics:

```sql
CREATE EXTENSION pg_stat_statements;
```

Inspect frequently executed statements:

```sql
SELECT
    query,
    calls,
    total_exec_time,
    mean_exec_time,
    rows
FROM pg_stat_statements
ORDER BY total_exec_time DESC
LIMIT 10;
```

Important columns:

| Column | Description |
| --- | --- |
| `query` | Normalized SQL statement |
| `calls` | Number of executions |
| `total_exec_time` | Total execution time |
| `mean_exec_time` | Average execution time |
| `rows` | Total rows retrieved or affected |

The view provides workload-level statistics that can help prioritize query optimization.

# 🗁 PostGIS

PostGIS extends PostgreSQL with geographic and spatial data capabilities.

It provides:

* Spatial data types.
* Geographic measurements.
* Spatial relationships.
* Spatial indexing.
* Coordinate transformations.
* Geographic analysis functions.

Install it when the PostGIS server package is available:

```sql
CREATE EXTENSION postgis;
```

Check the installed version:

```sql
SELECT PostGIS_Full_Version();
```

Create a table with a geographic point:

```sql
CREATE TABLE locations (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    location GEOGRAPHY(POINT, 4326)
);
```

Insert a location:

```sql
INSERT INTO locations (name, location)
VALUES (
    'Dhaka',
    ST_SetSRID(
        ST_MakePoint(90.4125, 23.8103),
        4326
    )::geography
);
```

Calculate the distance between two geographic points:

```sql
SELECT ST_Distance(
    ST_SetSRID(
        ST_MakePoint(90.4125, 23.8103),
        4326
    )::geography,
    ST_SetSRID(
        ST_MakePoint(91.8000, 22.3500),
        4326
    )::geography
);
```

The result is expressed in meters when using the `geography` type.

PostGIS is especially useful for mapping applications, location-based services, geographic information systems, and spatial analytics.

# 🗁 Extension Dependencies

Some extensions depend on other extensions or supporting server libraries.

For example, an extension might require:

* A compatible PostgreSQL version.
* A server-side shared library.
* Another installed extension.
* Operating-system packages.
* Additional configuration.
* Appropriate database privileges.

Inspect available extension dependencies:

```sql
SELECT
    name,
    version,
    requires
FROM pg_available_extension_versions
WHERE name = 'pgcrypto';
```

The `requires` column identifies extension dependencies declared in the available extension metadata.

An extension may fail to install if its required server files or dependencies are missing.

# 🗁 Extension Installation and Server Configuration

Installing an extension is not always a database-only operation.

Some extensions require server-level configuration before they can be created.

Consider `pg_stat_statements`:

* Its server-side files must be installed.
* It must be included in `shared_preload_libraries`.
* PostgreSQL must be restarted after changing that setting.
* The extension must then be created inside the target database.

This distinction matters when working with managed PostgreSQL services, Docker images, Linux packages, and production environments.

Not every hosting provider allows arbitrary extensions or server configuration changes.

# 🗁 Extension Security and Management

Extensions execute database functionality and may introduce additional code into the database environment.

Follow these practices:

* Install only extensions that your application actually needs.
* Prefer trusted and maintained extensions.
* Check compatibility with your PostgreSQL version.
* Review extension permissions and ownership.
* Understand dependencies before removing extensions.
* Test upgrades in a development environment.
* Monitor extensions that affect query execution or server resources.
* Keep extension versions consistent across environments where appropriate.
* Check hosting-provider restrictions before relying on an extension.

Some extensions can be marked as trusted, allowing non-superuser roles with appropriate database privileges to install them. This depends on the extension's metadata and PostgreSQL version.

Do not assume every extension can be installed by an ordinary database user.

# 🗁 Practical Example: Installing and Using Extensions

The following workflow demonstrates several extensions in a development database.

Create a database:

```sql
CREATE DATABASE extension_demo;
```

Connect to it:

```sql
\c extension_demo
```

Install extensions:

```sql
CREATE EXTENSION IF NOT EXISTS pgcrypto;

CREATE EXTENSION IF NOT EXISTS pg_trgm;

CREATE EXTENSION IF NOT EXISTS citext;
```

Create a user table:

```sql
CREATE TABLE users (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    email CITEXT UNIQUE NOT NULL,
    full_name VARCHAR(150) NOT NULL
);
```

Insert records:

```sql
INSERT INTO users (email, full_name)
VALUES
    ('alice@example.com', 'Alice Johnson'),
    ('bob@example.com', 'Bob Smith'),
    ('charlie@example.com', 'Charlie Brown');
```

Perform a case-insensitive lookup:

```sql
SELECT *
FROM users
WHERE email = 'ALICE@EXAMPLE.COM';
```

Generate a hash:

```sql
SELECT encode(
    digest('sample-data', 'sha256'),
    'hex'
);
```

Check text similarity:

```sql
SELECT
    full_name,
    similarity(full_name, 'Alic Johnson') AS score
FROM users
ORDER BY score DESC;
```

Inspect installed extensions:

```sql
\dx
```

This example demonstrates how multiple extensions can add useful functionality to the same database.

# 🗁 Practical Exercises

**Exercise: Extension Discovery**

* List all available extensions.
* Find the default version of `pgcrypto`.
* Determine whether `pg_trgm` is installed.
* List all installed extensions.
* Inspect their versions and schemas.

**Exercise: Cryptographic Functions**

* Install `pgcrypto`.
* Generate a SHA-256 hash.
* Generate random bytes.
* Generate a password hash using `crypt()`.
* Verify a password against its stored hash.

**Exercise: UUID Generation**

* Install `uuid-ossp`.
* Generate a UUID using `uuid_generate_v4()`.
* Create a table with a UUID primary key.
* Compare it with PostgreSQL's built-in `gen_random_uuid()`.

**Exercise: Text Similarity**

* Install `pg_trgm`.
* Compare two similar strings.
* Query records using the `%` operator.
* Create a GIN trigram index.
* Examine the query plan using `EXPLAIN`.

**Exercise: Extension Management**

* Install an extension.
* Inspect its version.
* Upgrade it when a newer version is available.
* Inspect its schema.
* Remove it from a disposable database.
* Observe what happens when dependent objects exist.

# 🗁 Knowledge Check

* What is a PostgreSQL extension?
* What is the difference between an available extension and an installed extension?
* How do you list available extensions?
* How do you list installed extensions?
* What does `CREATE EXTENSION` do?
* How do you install an extension in a particular schema?
* How do you upgrade an extension?
* What is the purpose of `pgcrypto`?
* What is the purpose of `uuid-ossp`?
* What does `pg_trgm` provide?
* What is the difference between `citext` and `VARCHAR`?
* What is `pg_stat_statements` used for?
* Why does `pg_stat_statements` require `shared_preload_libraries`?
* What is PostGIS used for?
* Why might an extension require server-level configuration?
* What is the difference between dropping an extension and removing its server-side files?

# 🗁 Key Takeaways

* PostgreSQL extensions add functionality to a database.
* Extensions can provide functions, data types, operators, index support, and specialized capabilities.
* `pg_available_extensions` lists extensions available on the server.
* `pg_extension` lists extensions installed in the current database.
* `CREATE EXTENSION` installs an extension into a database.
* `ALTER EXTENSION` can upgrade or relocate supported extensions.
* `DROP EXTENSION` removes an extension from a database.
* `pgcrypto` provides cryptographic functionality.
* `uuid-ossp` provides UUID generation functions.
* `pg_trgm` supports trigram-based text similarity.
* `citext` supports case-insensitive text comparisons.
* `pg_stat_statements` helps analyze SQL workload performance.
* PostGIS adds geographic and spatial database functionality.
* Some extensions require additional server packages or configuration.

# 🗁 Further Reading

* [PostgreSQL Extension Documentation](https://www.postgresql.org/docs/current/extend-extensions.html)
* [PostgreSQL CREATE EXTENSION](https://www.postgresql.org/docs/current/sql-createextension.html)
* [PostgreSQL ALTER EXTENSION](https://www.postgresql.org/docs/current/sql-alterextension.html)
* [PostgreSQL DROP EXTENSION](https://www.postgresql.org/docs/current/sql-dropextension.html)
* [PostgreSQL pgcrypto](https://www.postgresql.org/docs/current/pgcrypto.html)
* [PostgreSQL pg_trgm](https://www.postgresql.org/docs/current/pgtrgm.html)
* [PostgreSQL pg_stat_statements](https://www.postgresql.org/docs/current/pgstatstatements.html)
* [PostGIS Documentation](https://postgis.net/documentation/)
