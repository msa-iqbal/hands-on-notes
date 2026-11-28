# MongoDB Client Tools

MongoDB provides several client tools for connecting to, managing, inspecting, and interacting with MongoDB databases.

These tools serve different purposes, from executing database commands in a terminal to managing collections through a graphical interface.

Understanding the available tools helps developers choose the right interface for development, administration, debugging, and database management.

# 🗁 Overview of MongoDB Client Tools

The main MongoDB client tools include:

| Tool | Purpose |
| --- | --- |
| MongoDB Shell (`mongosh`) | Interactive command-line database access |
| MongoDB Compass | Graphical database management |
| MongoDB Database Tools | Backup, restore, import, and export |
| MongoDB VS Code Extension | Database interaction inside Visual Studio Code |
| MongoDB Atlas UI | Cloud database management |
| MongoDB Drivers | Application-level database connectivity |

These tools do not all serve the same purpose. Some are designed for developers, others for administrators, and some for application integration.

# 🗁 MongoDB Shell (`mongosh`)

MongoDB Shell is an interactive JavaScript-based command-line interface for MongoDB.

It allows developers to connect to a MongoDB server and execute database operations directly.

**Start the shell**

```bash
mongosh
```

**Connect using a connection string**

```bash
mongosh "mongodb://localhost:27017"
```

**Connect to a specific database**

```bash
mongosh "mongodb://localhost:27017/learning"
```

**Connect using authentication**

```bash
mongosh "mongodb://username:password@localhost:27017/admin?authSource=admin"
```

Avoid placing real passwords directly in shell commands because they may be exposed through shell history or process information. Prefer secure credential handling.

**Useful shell commands**

```javascript
// Display available databases
show dbs

// Select a database
use learning

// Display current database
db

// Display collections
show collections

// Display server status
db.serverStatus()

// Test server connectivity
db.runCommand({ ping: 1 })
```

**Execute JavaScript expressions**

```javascript
const user = {
  name: "Alice",
  age: 25
};

user.name;
```

**Use database methods**

```javascript
db.users.insertOne({
  name: "John",
  email: "john@example.com"
});

db.users.find();
```

MongoDB Shell supports JavaScript expressions and MongoDB-specific helper methods.

# 🗁 MongoDB Compass

MongoDB Compass is the official graphical user interface for MongoDB.

It provides a visual environment for exploring and managing databases without writing every operation manually.

<text>Key capabilities:</text>

* Browse databases and collections.
* View, insert, edit, and delete documents.
* Build and execute queries.
* Configure projections and sorting.
* Create and inspect indexes.
* Build aggregation pipelines.
* Analyze query performance.
* Manage database connections.

**Connect to a local MongoDB server**

Use this connection string:

```text
mongodb://localhost:27017
```

**Common Compass sections**

| Section | Purpose |
| --- | --- |
| Databases | Browse available databases |
| Collections | Explore collection contents |
| Documents | View and edit documents |
| Aggregations | Build aggregation pipelines |
| Indexes | Inspect and manage indexes |
| Validation | Configure document validation |
| Explain Plan | Analyze query execution |

**Example query in Compass**

```javascript
{
  age: {
    $gte: 18
  }
}
```

This filter retrieves documents where `age` is greater than or equal to 18.

**Example projection**

```javascript
{
  name: 1,
  email: 1,
  _id: 0
}
```

This displays only the `name` and `email` fields while excluding `_id`.

Official documentation:

<https://www.mongodb.com/docs/compass/>

# 🗁 MongoDB Database Tools

MongoDB Database Tools are command-line utilities for database administration and data movement.

They are separate from MongoDB Server and MongoDB Shell.

Important utilities include:

| Tool | Purpose |
| --- | --- |
| `mongodump` | Export database data into BSON backup files |
| `mongorestore` | Restore data from BSON backup files |
| `mongoexport` | Export collection data into JSON or CSV |
| `mongoimport` | Import JSON or CSV data into collections |
| `bsondump` | Convert BSON files into readable Extended JSON |
| `mongostat` | Display server operation statistics |
| `mongotop` | Display collection-level read and write activity |

Install the tools using the official installation instructions:

<https://www.mongodb.com/docs/database-tools/installation/>

**Check installed tool versions**

```bash
mongodump --version
mongorestore --version
mongoexport --version
mongoimport --version
```

# 🗁 mongodump

`mongodump` creates a binary backup of MongoDB data in BSON format.

It is useful for logical backups and database migration workflows.

**Back up all databases**

```bash
mongodump \
  --uri="mongodb://localhost:27017" \
  --out=./backup
```

**Back up a specific database**

```bash
mongodump \
  --uri="mongodb://localhost:27017" \
  --db=learning \
  --out=./backup
```

**Back up a specific collection**

```bash
mongodump \
  --uri="mongodb://localhost:27017" \
  --db=learning \
  --collection=users \
  --out=./backup
```

The output directory contains BSON data and metadata files.

For consistent backups in production, select an appropriate backup strategy that accounts for concurrent writes, deployment topology, and required recovery objectives.

# 🗁 mongorestore

`mongorestore` restores MongoDB data from BSON backup files created by `mongodump`.

**Restore all databases from a backup directory**

```bash
mongorestore \
  --uri="mongodb://localhost:27017" \
  ./backup
```

**Restore a specific database**

```bash
mongorestore \
  --uri="mongodb://localhost:27017" \
  --nsInclude="learning.*" \
  ./backup
```

**Drop existing target collections before restoring**

```bash
mongorestore \
  --uri="mongodb://localhost:27017" \
  --drop \
  ./backup
```

The `--drop` option removes existing collections that are being restored before importing their backup data.

Use it carefully because existing data can be replaced.

# 🗁 mongoexport

`mongoexport` exports collection documents into JSON or CSV.

Unlike `mongodump`, it produces human-readable data interchange formats rather than a complete BSON backup.

**Export a collection as JSON**

```bash
mongoexport \
  --uri="mongodb://localhost:27017" \
  --db=learning \
  --collection=users \
  --out=users.json
```

**Export a collection as CSV**

```bash
mongoexport \
  --uri="mongodb://localhost:27017" \
  --db=learning \
  --collection=users \
  --type=csv \
  --fields=name,email,age \
  --out=users.csv
```

CSV export requires specifying the fields.

**Export documents matching a query**

```bash
mongoexport \
  --uri="mongodb://localhost:27017" \
  --db=learning \
  --collection=users \
  --query='{"age":{"$gte":18}}' \
  --out=adult-users.json
```

# 🗁 mongoimport

`mongoimport` imports JSON, CSV, and other supported input formats into a MongoDB collection.

**Import a JSON array**

```bash
mongoimport \
  --uri="mongodb://localhost:27017" \
  --db=learning \
  --collection=users \
  --file=users.json \
  --jsonArray
```

**Import newline-delimited JSON**

```bash
mongoimport \
  --uri="mongodb://localhost:27017" \
  --db=learning \
  --collection=users \
  --file=users.json
```

Newline-delimited JSON contains one JSON document per line.

**Import CSV**

```bash
mongoimport \
  --uri="mongodb://localhost:27017" \
  --db=learning \
  --collection=users \
  --type=csv \
  --headerline \
  --file=users.csv
```

**Import with upsert behavior**

```bash
mongoimport \
  --uri="mongodb://localhost:27017" \
  --db=learning \
  --collection=users \
  --file=users.json \
  --mode=upsert \
  --upsertFields=email
```

This uses `email` as the matching field when determining whether to update an existing document or insert a new one.

# 🗁 bsondump

`bsondump` converts BSON files into readable Extended JSON.

It is useful when inspecting backup files without restoring them into a database.

**Convert a BSON file to JSON**

```bash
bsondump users.bson
```

**Save the output**

```bash
bsondump users.bson > users.json
```

BSON is MongoDB's binary document format. Extended JSON preserves BSON-specific types more accurately than ordinary JSON.

# 🗁 mongostat

`mongostat` provides a continuously updated overview of MongoDB server activity.

It displays operational metrics such as:

* Insert operations.
* Query operations.
* Update operations.
* Delete operations.
* Commands.
* Connections.
* Network traffic.
* Memory-related information where available.

**Monitor a local MongoDB instance**

```bash
mongostat
```

**Refresh every two seconds**

```bash
mongostat 2
```

**Display a limited number of reports**

```bash
mongostat --rowcount 10 2
```

This displays ten reports with a two-second interval.

`mongostat` is useful for observing server activity during load testing and troubleshooting.

# 🗁 mongotop

`mongotop` reports how much time MongoDB spends reading from and writing to collections.

It helps identify collections experiencing substantial read or write activity.

**Monitor collection activity**

```bash
mongotop
```

**Refresh every two seconds**

```bash
mongotop 2
```

**Display a limited number of reports**

```bash
mongotop --rowcount 10 2
```

Use `mongotop` alongside query profiling, server metrics, and execution plans when investigating performance problems.

# 🗁 MongoDB for VS Code

MongoDB provides a Visual Studio Code extension that allows developers to work with MongoDB from their code editor.

It is useful when developing applications that use MongoDB as their database.

**Common capabilities**

* Connect to MongoDB deployments.
* Browse databases and collections.
* View documents.
* Execute MongoDB queries.
* Work with MongoDB Playground files.
* Explore MongoDB data while developing applications.

**Installation**

* Open Visual Studio Code.
* Open the Extensions panel.
* Search for `MongoDB for VS Code`.
* Install the official MongoDB extension.
* Open the MongoDB panel.
* Add a database connection.

Official documentation:

<https://www.mongodb.com/docs/mongodb-vscode/>

# 🗁 MongoDB Playground

MongoDB Playground is an interactive development environment provided by the MongoDB VS Code extension.

It allows developers to write and execute MongoDB commands in a JavaScript-based file.

Example playground:

```javascript
use("learning");

db.users.insertOne({
  name: "Alice",
  email: "alice@example.com",
  age: 25
});

db.users.find({
  age: {
    $gte: 18
  }
});
```

Playgrounds are useful for:

* Testing queries.
* Exploring MongoDB features.
* Creating sample documents.
* Prototyping aggregation pipelines.
* Sharing database experiments with teammates.

# 🗁 MongoDB Atlas UI

MongoDB Atlas provides a browser-based interface for managing cloud database deployments.

It allows developers and administrators to:

* Create and manage clusters.
* Configure database users.
* Configure network access.
* Browse databases and collections.
* Inspect performance metrics.
* Configure backups.
* Manage database access.
* Monitor deployment health.

Atlas UI is particularly useful when working with managed MongoDB deployments.

Documentation:

<https://www.mongodb.com/docs/atlas/>

# 🗁 MongoDB Drivers

MongoDB drivers allow application code to communicate with MongoDB servers.

Unlike administrative command-line tools, drivers are designed for integration into software applications.

Common drivers include:

| Language | Driver |
| --- | --- |
| JavaScript / Node.js | MongoDB Node.js Driver |
| Python | PyMongo |
| Java | MongoDB Java Driver |
| C# | MongoDB .NET/C# Driver |
| Go | MongoDB Go Driver |
| PHP | MongoDB PHP Library |
| Ruby | MongoDB Ruby Driver |
| Rust | MongoDB Rust Driver |

For example, the official MongoDB Node.js driver can connect a Node.js application to MongoDB.

Install it:

```bash
npm install mongodb
```

Example connection:

```javascript
import { MongoClient } from "mongodb";

const uri = "mongodb://localhost:27017";

const client = new MongoClient(uri);

async function main() {
  try {
    await client.connect();

    const database = client.db("learning");

    const users = database.collection("users");

    const result = await users.find().toArray();

    console.log(result);
  } finally {
    await client.close();
  }
}

main().catch(console.error);
```

Drivers are the foundation of application-level MongoDB connectivity.

Official driver documentation:

<https://www.mongodb.com/docs/drivers/>

# 🗁 Choosing the Right Client Tool

Different tools are appropriate for different tasks.

| Task | Recommended Tool |
| --- | --- |
| Execute database commands | `mongosh` |
| Browse documents visually | MongoDB Compass |
| Create BSON backups | `mongodump` |
| Restore BSON backups | `mongorestore` |
| Export JSON or CSV | `mongoexport` |
| Import JSON or CSV | `mongoimport` |
| Inspect BSON files | `bsondump` |
| Monitor server activity | `mongostat` |
| Monitor collection activity | `mongotop` |
| Work inside VS Code | MongoDB for VS Code |
| Manage cloud deployments | MongoDB Atlas UI |
| Connect application code | MongoDB Drivers |

# 🗁 Practical Workflow

A typical development workflow can combine several MongoDB tools.

**Database exploration**

Use MongoDB Compass to browse databases and collections.

**Query development**

Use `mongosh` or MongoDB Playground to write and test queries.

**Application development**

Use an official MongoDB driver to connect your application to the database.

**Database migration**

Use `mongoexport` and `mongoimport` when transferring supported JSON or CSV data.

**Backup and recovery**

Use `mongodump` and `mongorestore` for BSON-based logical backup and restoration.

**Performance monitoring**

Use `mongostat`, `mongotop`, and MongoDB's diagnostic features to investigate database activity.

# 🗁 Practical Exercises

**Exercise: Explore MongoDB Shell**

* Connect to your local MongoDB server.
* Display available databases.
* Create a database named `practice`.
* Create a `users` collection.
* Insert several documents.
* Retrieve the documents.
* Update one document.
* Delete one document.

**Exercise: Explore MongoDB Compass**

* Connect Compass to your local MongoDB server.
* Open the `practice` database.
* Inspect the `users` collection.
* Execute a filter query.
* Create an index.
* Explore the aggregation interface.

**Exercise: Practice Backup and Restore**

* Create a collection containing sample documents.
* Back up the database using `mongodump`.
* Inspect the generated backup files.
* Drop the test collection.
* Restore the database using `mongorestore`.
* Verify that the documents have been restored.

**Exercise: Practice Import and Export**

* Export a collection to JSON.
* Export selected fields to CSV.
* Import the JSON file into another collection.
* Verify the imported documents.

**Exercise: Monitor MongoDB**

* Run `mongostat`.
* Run `mongotop`.
* Execute database operations from another terminal.
* Observe how the reported activity changes.

# 🗁 Knowledge Check

* What is the difference between `mongosh` and MongoDB Compass?
* What is the purpose of MongoDB Database Tools?
* What is the difference between `mongodump` and `mongoexport`?
* Which tool restores BSON backups?
* Which tool imports JSON and CSV files?
* What does `bsondump` do?
* What information does `mongostat` display?
* What is the purpose of MongoDB Playground?
* Why do application developers use MongoDB drivers?
* Which tools would you choose for database backup, restoration, and performance monitoring?

# 🗁 Key Takeaways

* MongoDB provides command-line, graphical, administrative, and application-level tools.
* `mongosh` provides interactive database access.
* MongoDB Compass provides a graphical interface for database management.
* MongoDB Database Tools support backup, restoration, import, export, and monitoring workflows.
* MongoDB Playground supports query development inside Visual Studio Code.
* MongoDB Atlas UI manages cloud database deployments.
* MongoDB drivers connect application code to MongoDB servers.
* Choosing the right tool depends on the task being performed.

# 🗁 Further Reading

* MongoDB Shell: <https://www.mongodb.com/docs/mongodb-shell/>
* MongoDB Compass: <https://www.mongodb.com/docs/compass/>
* MongoDB Database Tools: <https://www.mongodb.com/docs/database-tools/>
* MongoDB VS Code Extension: <https://www.mongodb.com/docs/mongodb-vscode/>
* MongoDB Drivers: <https://www.mongodb.com/docs/drivers/>
* MongoDB Atlas: <https://www.mongodb.com/docs/atlas/>
