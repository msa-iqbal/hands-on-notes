# MongoDB Text Index

A **text index** is a specialized MongoDB index that supports text search operations on string content.

It allows applications to search documents based on words and phrases rather than requiring exact field-value matches.

Text indexes are useful for applications that need to search:

* Blog posts and articles.
* Product descriptions.
* Documentation.
* News content.
* Comments and reviews.
* User-generated content.
* Other text-based information.

MongoDB text indexes tokenize string values into individual terms and maintain an index that supports text-search queries.

# 🗁 Understanding Text Search

Consider a `articles` collection:

```javascript
db.articles.insertMany([
  {
    title: "Learning MongoDB",
    content: "MongoDB is a document-oriented database."
  },
  {
    title: "Learning PostgreSQL",
    content: "PostgreSQL is a relational database."
  },
  {
    title: "Database Performance",
    content: "Indexes improve database query performance."
  },
  {
    title: "MongoDB Indexing",
    content: "MongoDB supports several types of indexes."
  }
]);
```

Suppose you want to find articles containing the word `MongoDB`.

Without text search, you might use a regular expression:

```javascript
db.articles.find({
  content: {
    $regex: "MongoDB",
    $options: "i"
  }
});
```

This searches the string field using a pattern.

For more efficient word-based searching, create a text index:

```javascript
db.articles.createIndex({
  content: "text"
});
```

Now search using `$text`:

```javascript
db.articles.find({
  $text: {
    $search: "MongoDB"
  }
});
```

MongoDB returns documents containing matching indexed terms.

# 🗁 Creating a Text Index

Use `createIndex()` with the special `"text"` index type.

Syntax:

```javascript
db.collection.createIndex({
  field: "text"
});
```

Example:

```javascript
db.articles.createIndex({
  content: "text"
});
```

A text index can also be created on multiple string fields.

```javascript
db.articles.createIndex({
  title: "text",
  content: "text"
});
```

MongoDB indexes the text values from both fields.

A text search can then match terms found in either indexed field.

# 🗁 Searching with $text

Use the `$text` query operator to search indexed string content.

Syntax:

```javascript
db.collection.find({
  $text: {
    $search: "search terms"
  }
});
```

Example:

```javascript
db.articles.find({
  $text: {
    $search: "MongoDB database"
  }
});
```

By default, MongoDB searches for documents matching at least one of the specified terms.

For example, searching for:

```text
MongoDB database
```

can match documents containing `MongoDB`, `database`, or both.

Text search uses tokenization and language-specific processing rather than simple substring matching.

# 🗁 Searching Multiple Words

MongoDB text search supports different search expressions.

**OR Search**

```javascript
db.articles.find({
  $text: {
    $search: "MongoDB database"
  }
});
```

This searches for documents containing either term.

**Phrase Search**

Use double quotes around a phrase:

```javascript
db.articles.find({
  $text: {
    $search: "\"document database\""
  }
});
```

This searches for the phrase `document database`.

The phrase must appear as a matching sequence of indexed terms.

**Negative Search**

Use a minus sign to exclude a term:

```javascript
db.articles.find({
  $text: {
    $search: "MongoDB -relational"
  }
});
```

This searches for `MongoDB` while excluding documents containing `relational`.

**Combining Terms**

```javascript
db.articles.find({
  $text: {
    $search: "\"MongoDB database\" -relational"
  }
});
```

This searches for the phrase while excluding documents containing the excluded term.

# 🗁 Case Sensitivity

MongoDB text search is generally case-insensitive for ordinary text indexes.

For example:

```javascript
db.articles.find({
  $text: {
    $search: "mongodb"
  }
});
```

Can match text containing:

```text
MongoDB
MONGODB
mongodb
```

Text indexes also perform language-specific text processing, including stemming and stop-word handling.

These behaviors depend on the configured language.

# 🗁 Diacritic Sensitivity

Text indexes support diacritic-insensitive search by default.

Diacritics are marks added to characters, such as accents.

For example:

```text
café
cafe
```

A text search can treat these as equivalent under the default diacritic-insensitive behavior.

You can configure diacritic sensitivity:

```javascript
db.articles.find({
  $text: {
    $search: "cafe",
    $diacriticSensitive: true
  }
});
```

This requests diacritic-sensitive matching.

# 🗁 Text Search Language

MongoDB text indexes support language-specific processing.

This includes:

* Tokenization.
* Stemming.
* Stop-word removal.
* Language-aware word processing.

For example, English stemming can associate related word forms.

```text
running
runs
run
```

These words can be processed according to their common stem.

Create a text index with a default language:

```javascript
db.articles.createIndex(
  {
    content: "text"
  },
  {
    default_language: "english"
  }
);
```

The `default_language` option determines the language used for text processing when a document does not specify another language.

MongoDB supports a collection of language options, including English, French, German, Spanish, and others.

# 🗁 Language Override Field

MongoDB allows individual documents to specify their text-processing language.

Example:

```javascript
db.articles.insertMany([
  {
    title: "English Article",
    language: "english",
    content: "Learning database indexing"
  },
  {
    title: "French Article",
    language: "french",
    content: "Apprendre les bases de données"
  }
]);
```

Create a text index:

```javascript
db.articles.createIndex(
  {
    content: "text"
  },
  {
    default_language: "english",
    language_override: "language"
  }
);
```

MongoDB uses the document's `language` field when determining the language for text processing.

The `language_override` option specifies which field contains the language setting.

# 🗁 Text Index Weights

When an index includes multiple fields, you can assign different weights to them.

Weights influence the relative importance of matching terms in each indexed field.

Example:

```javascript
db.articles.createIndex(
  {
    title: "text",
    content: "text"
  },
  {
    weights: {
      title: 10,
      content: 2
    },
    name: "article_text_index"
  }
);
```

Here:

* `title` has a weight of `10`.
* `content` has a weight of `2`.

A matching term in the title contributes more to the text score than the same term in the content field.

Weights affect relevance scoring, not whether a document matches the search expression.

# 🗁 Text Search Relevance Score

MongoDB calculates a text relevance score for matching documents.

You can retrieve the score using the `$meta` expression.

Example:

```javascript
db.articles.find(
  {
    $text: {
      $search: "MongoDB database"
    }
  },
  {
    title: 1,
    content: 1,
    score: {
      $meta: "textScore"
    }
  }
);
```

The returned documents include a `score` field representing their text-search relevance.

Higher scores generally indicate stronger matches according to MongoDB's text scoring algorithm.

# 🗁 Sorting by Text Relevance

Use the text score to sort matching documents.

Example:

```javascript
db.articles.find(
  {
    $text: {
      $search: "MongoDB database"
    }
  },
  {
    title: 1,
    score: {
      $meta: "textScore"
    }
  }
).sort({
  score: {
    $meta: "textScore"
  }
});
```

MongoDB returns the most relevant matching documents first.

This is useful for article search, documentation search, and similar applications.

# 🗁 Text Index on Multiple Fields

A text index can include multiple string fields.

Example:

```javascript
db.products.createIndex({
  name: "text",
  description: "text",
  category: "text"
});
```

Search across all indexed fields:

```javascript
db.products.find({
  $text: {
    $search: "wireless keyboard"
  }
});
```

MongoDB searches the indexed text content across the specified fields.

You can also assign weights to individual fields:

```javascript
db.products.createIndex(
  {
    name: "text",
    description: "text",
    category: "text"
  },
  {
    weights: {
      name: 10,
      category: 5,
      description: 2
    }
  }
);
```

This makes matches in `name` more influential than matches in `description`.

# 🗁 Wildcard Text Index

A wildcard text index can index string content across multiple fields without explicitly listing every field.

Example:

```javascript
db.products.createIndex({
  "$**": "text"
});
```

This creates a wildcard text index.

It can be useful when documents have flexible or changing structures.

However, wildcard text indexes may include more fields than necessary, increasing storage and maintenance costs.

For predictable schemas, explicitly defining the fields is generally preferable.

# 🗁 Text Index Restrictions

MongoDB text indexes have important restrictions.

**One Text Index Per Collection**

A collection can have only one text index.

That index can include multiple fields.

**No Compound Multikey Combination with Other Special Index Types**

Text indexes have restrictions when combined with other index types in the same compound index.

**No Text Index Sorting by Arbitrary Fields**

Text search results can be sorted by their relevance score, but arbitrary sorting may require additional processing or another suitable index strategy.

**No Covered Text Queries**

MongoDB text queries require document retrieval and cannot be covered queries.

**Text Indexes Have Storage Costs**

Text indexing generates entries for individual terms and can consume substantial storage.

**Text Search Requires a Text Index**

The `$text` operator requires an appropriate text index.

**Sharded Collection Restrictions**

Text indexes have additional restrictions on sharded collections, including restrictions involving shard-key fields and index creation.

Review the MongoDB documentation for the exact restrictions applicable to your deployment version.

# 🗁 Inspecting Text Indexes

Use `getIndexes()`:

```javascript
db.articles.getIndexes();
```

Example:

```javascript
[
  {
    v: 2,
    key: {
      _id: 1
    },
    name: "_id_"
  },
  {
    v: 2,
    key: {
      _fts: "text",
      _ftsx: 1
    },
    name: "content_text",
    weights: {
      content: 1
    },
    default_language: "english",
    language_override: "language"
  }
]
```

MongoDB represents text indexes internally using special index metadata.

The displayed key specification may therefore differ from the original `createIndex()` definition.

# 🗁 Dropping a Text Index

Use `dropIndex()` to remove a text index.

Example:

```javascript
db.articles.dropIndex("content_text");
```

You can also use the custom index name:

```javascript
db.articles.dropIndex("article_text_index");
```

Inspect existing indexes before dropping one:

```javascript
db.articles.getIndexes();
```

Dropping a text index removes the ability to execute `$text` queries using that index.

# 🗁 Text Index vs Regular Index

| Feature | Regular Index | Text Index |
| --- | --- | --- |
| Primary purpose | Field-value lookup | Word-based text search |
| Indexed values | Field values | Individual text terms |
| Equality queries | Yes | Through text-search semantics |
| Range queries | Supported where applicable | Not a general range index |
| Phrase search | No | Yes |
| Relevance scoring | No | Yes |
| Language processing | No | Yes |
| Multiple fields | Compound indexes | Multiple text-index fields |
| Index count | Multiple indexes allowed | One text index per collection |

A regular index is suitable for structured queries, while a text index is designed for word-based search.

# 🗁 Text Index vs Atlas Search

MongoDB provides two different approaches to text search:

* Traditional MongoDB text indexes.
* MongoDB Atlas Search.

**Traditional Text Index**

* Uses the `$text` query operator.
* Supports basic word and phrase search.
* Supports language-aware processing.
* Supports text relevance scoring.
* Has one text index per collection.

**Atlas Search**

* Provides advanced search functionality through a dedicated search engine.
* Supports configurable analyzers and tokenization.
* Supports autocomplete.
* Supports fuzzy matching.
* Supports faceted search.
* Provides advanced relevance tuning.
* Supports more sophisticated search experiences.

Example Atlas Search aggregation stage:

```javascript
db.articles.aggregate([
  {
    $search: {
      index: "default",
      text: {
        query: "MongoDB database",
        path: ["title", "content"]
      }
    }
  },
  {
    $limit: 10
  }
]);
```

Atlas Search is available for supported MongoDB Atlas deployments.

For advanced application search requirements, Atlas Search is generally more suitable than traditional text indexes.

# 🗁 Practical Exercises

Create a sample collection:

```javascript
db.articles.insertMany([
  {
    title: "MongoDB Fundamentals",
    content: "MongoDB is a document database that stores BSON documents.",
    category: "Database"
  },
  {
    title: "Database Indexing",
    content: "Indexes improve database query performance.",
    category: "Performance"
  },
  {
    title: "MongoDB Performance",
    content: "Query optimization and indexing improve MongoDB performance.",
    category: "Performance"
  },
  {
    title: "PostgreSQL Fundamentals",
    content: "PostgreSQL is a relational database management system.",
    category: "Database"
  }
]);
```

**Exercise: Create a Text Index**

* Create a text index on `content`.
* Search for `MongoDB`.
* Search for `database`.
* Compare the returned documents.

**Exercise: Multiple Text Fields**

Create a text index on:

```javascript
{
  title: "text",
  content: "text"
}
```

Search for terms that appear in different fields.

**Exercise: Phrase Search**

Search for:

```text
"document database"
```

Compare the results with an ordinary multi-term search.

**Exercise: Excluding Terms**

Search for:

```text
MongoDB -performance
```

Observe which documents are excluded.

**Exercise: Text Relevance**

* Create a text index on `title` and `content`.
* Assign a higher weight to `title`.
* Search for a common term.
* Return the text relevance score.
* Sort results by relevance.

**Exercise: Language Processing**

* Create an index with English as the default language.
* Insert documents containing related word forms.
* Search for different forms of the same word.
* Observe stemming behavior.

**Exercise: Index Management**

* Inspect the text index using `getIndexes()`.
* Identify its name and weights.
* Drop the index.
* Verify that `$text` queries no longer work without another suitable text index.

# 🗁 Knowledge Check

* What is a MongoDB text index?
* Why is a text index different from a regular index?
* How do you create a text index?
* What does the `$text` operator do?
* How does MongoDB handle multiple search terms?
* How do you perform phrase searches?
* How can search terms be excluded?
* What is stemming?
* What are stop words?
* What is the purpose of `default_language`?
* What does `language_override` do?
* What are text index weights?
* How do you retrieve text relevance scores?
* How do you sort documents by text relevance?
* Can a collection have multiple text indexes?
* What is a wildcard text index?
* What are the limitations of traditional text indexes?
* How is Atlas Search different from traditional text indexes?

# 🗁 Key Takeaways

* Text indexes support word-based searches on string content.
* MongoDB creates text indexes using the `"text"` index type.
* The `$text` operator performs searches against indexed text fields.
* Text search supports multiple terms, phrases, and excluded terms.
* Language processing includes tokenization, stemming, and stop-word handling.
* Text index weights influence relevance scoring.
* `$meta: "textScore"` retrieves text relevance scores.
* A collection can have only one traditional text index, which may include multiple fields.
* Traditional text indexes have limitations compared with Atlas Search.
* Atlas Search is suitable for more advanced search functionality.

# 🗁 Further Reading

* Text Indexes: <https://www.mongodb.com/docs/manual/core/indexes/index-types/index-text/>
* Create Text Indexes: <https://www.mongodb.com/docs/manual/core/indexes/index-types/index-text/create-text-index/>
* Text Search: <https://www.mongodb.com/docs/manual/core/text-search/>
* `$text` Operator: <https://www.mongodb.com/docs/manual/reference/operator/query/text/>
* Text Search Score: <https://www.mongodb.com/docs/manual/reference/operator/aggregation/meta/>
* Text Index Properties: <https://www.mongodb.com/docs/manual/core/indexes/index-types/index-text/specify-text-index-weights/>
* Atlas Search: <https://www.mongodb.com/docs/atlas/atlas-search/>
