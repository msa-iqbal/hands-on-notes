# PostgreSQL Full-Text Search

PostgreSQL provides built-in full-text search capabilities that allow applications to search natural-language documents efficiently.

Full-text search is useful when users need to search for words, phrases, or concepts inside large text fields.

For example, an application might need to:

* Search articles by their content.
* Find products by their descriptions.
* Search documentation by keywords.
* Find blog posts containing specific terms.
* Rank search results by relevance.
* Support language-aware text processing.

PostgreSQL full-text search is more powerful than ordinary `LIKE` or `ILIKE` queries because it supports tokenization, normalization, stemming, stop-word removal, query operators, and relevance ranking.

# 🗁 What Is Full-Text Search?

Full-text search is a technique for searching textual content based on linguistic rules rather than simply comparing character sequences.

Consider the following article:

```text
PostgreSQL provides powerful database features.
PostgreSQL supports indexing and full-text search.
```

A simple pattern search might look for a specific sequence of characters.

```sql
SELECT *
FROM articles
WHERE content ILIKE '%database%';
```

A full-text search processes the text into searchable tokens and normalizes them.

For example, words such as:

* `running`
* `runs`
* `run`

may be normalized to a common lexeme depending on the language configuration.

This allows searches to match related word forms without requiring every exact spelling.

# 🗁 LIKE vs ILIKE vs Full-Text Search

PostgreSQL provides different approaches to searching text.

| Feature | LIKE | ILIKE | Full-Text Search |
| --- | --- | --- | --- |
| Pattern matching | Yes | Yes | No |
| Case-insensitive by default | No | Yes | Language-dependent normalization |
| Tokenization | No | No | Yes |
| Stemming | No | No | Yes |
| Stop-word removal | No | No | Yes |
| Relevance ranking | No | No | Yes |
| Specialized indexing | B-tree in suitable patterns, or trigram indexes | Similar options | GIN and GiST |
| Natural-language search | No | No | Yes |

Use `LIKE` or `ILIKE` for simple pattern matching.

Use full-text search when searching meaningful words and phrases across textual documents.

# 🗁 Full-Text Search Components

PostgreSQL full-text search primarily uses two data types:

* `tsvector`: Represents a normalized document as searchable lexemes.
* `tsquery`: Represents a search query as lexemes and logical operators.

The main functions are:

| Function | Purpose |
| --- | --- |
| `to_tsvector()` | Converts text into a searchable document |
| `to_tsquery()` | Converts a query expression into a `tsquery` |
| `plainto_tsquery()` | Converts ordinary text into an AND-based query |
| `phraseto_tsquery()` | Creates a phrase-oriented query |
| `websearch_to_tsquery()` | Parses search text using web-search-style syntax |
| `ts_rank()` | Calculates document relevance |
| `ts_rank_cd()` | Calculates relevance using cover-density ranking |
| `ts_headline()` | Highlights matching terms in text |
| `setweight()` | Assigns weights to document sections |
| `strip()` | Removes positional information from a `tsvector` |

These functions form the foundation of PostgreSQL full-text search.

# 🗁 Understanding tsvector

A `tsvector` stores normalized lexemes extracted from a document.

Convert text into a `tsvector`:

```sql
SELECT to_tsvector(
    'english',
    'PostgreSQL provides powerful database features.'
);
```

A representative result is:

```text
'databas':4 'featur':5 'postgresql':1 'provid':2 'power':3
```

Notice that:

* Words are converted into normalized lexemes.
* Common stop words may be removed.
* Positions are stored for matching and ranking.
* The original punctuation is not retained as searchable content.

For example, `provides` may be normalized to `provid`, and `features` to `featur`.

The exact lexemes depend on the text-search configuration.

# 🗁 Understanding tsquery

A `tsquery` represents the search condition.

Create a query:

```sql
SELECT to_tsquery(
    'english',
    'database & indexing'
);
```

Result:

```text
'database' & 'index'
```

The `&` operator means AND.

A document must contain both matching lexemes.

Another example:

```sql
SELECT to_tsquery(
    'english',
    'database | indexing'
);
```

The `|` operator means OR.

A document can match either term.

# 🗁 Full-Text Search Operators

PostgreSQL provides operators for combining and comparing text-search values.

| Operator | Meaning |
| --- | --- |
| `@@` | Matches a `tsvector` against a `tsquery` |
| `&` | AND |
| ` | ` | OR |
| `!` | NOT |
| `<->` | Followed by, with an adjacent position |
| `<N>` | Followed by at a specified distance |

The `@@` operator is the main full-text matching operator.

Example:

```sql
SELECT
    to_tsvector(
        'english',
        'PostgreSQL supports full text search'
    )
    @@
    to_tsquery('english', 'postgresql & search');
```

Result:

```text
true
```

# 🗁 Create a Searchable Table

Create an articles table:

```sql
CREATE TABLE articles (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    title VARCHAR(200) NOT NULL,
    content TEXT NOT NULL,
    published BOOLEAN NOT NULL DEFAULT FALSE,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

Insert sample records:

```sql
INSERT INTO articles (title, content, published)
VALUES
(
    'PostgreSQL Indexing',
    'PostgreSQL supports B-tree, GIN, GiST, and other index types.',
    TRUE
),
(
    'Database Performance',
    'Database performance depends on efficient queries, indexing, and proper configuration.',
    TRUE
),
(
    'Full-Text Search',
    'PostgreSQL provides full-text search with ranking and language-aware text processing.',
    TRUE
),
(
    'Database Transactions',
    'Transactions provide atomicity and consistency for database operations.',
    FALSE
);
```

These records will be used throughout the examples.

# 🗁 Search Using to_tsvector and to_tsquery

The simplest full-text search combines `to_tsvector()` and `to_tsquery()`.

```sql
SELECT *
FROM articles
WHERE to_tsvector('english', content)
      @@ to_tsquery('english', 'database');
```

This returns articles whose content matches the normalized search term.

Search for multiple terms:

```sql
SELECT *
FROM articles
WHERE to_tsvector('english', content)
      @@ to_tsquery('english', 'database & indexing');
```

Search for either term:

```sql
SELECT *
FROM articles
WHERE to_tsvector('english', content)
      @@ to_tsquery('english', 'database | transactions');
```

Exclude a term:

```sql
SELECT *
FROM articles
WHERE to_tsvector('english', content)
      @@ to_tsquery('english', 'database & !transactions');
```

The `!` operator negates a search condition.

# 🗁 plainto_tsquery()

`plainto_tsquery()` converts ordinary user text into a query expression.

It automatically treats whitespace-separated terms as AND conditions.

```sql
SELECT plainto_tsquery(
    'english',
    'database indexing performance'
);
```

A representative result:

```text
'database' & 'index' & 'perform'
```

Use it when users enter ordinary search terms rather than PostgreSQL query syntax.

Example:

```sql
SELECT *
FROM articles
WHERE to_tsvector('english', title || ' ' || content)
      @@ plainto_tsquery(
          'english',
          'database performance'
      );
```

Unlike `to_tsquery()`, this function does not require users to provide operators such as `&` or `|`.

# 🗁 phraseto_tsquery()

`phraseto_tsquery()` converts text into a phrase-oriented search query.

```sql
SELECT phraseto_tsquery(
    'english',
    'database performance'
);
```

It uses positional operators to represent the relationship between the terms.

Search for a phrase:

```sql
SELECT *
FROM articles
WHERE to_tsvector('english', content)
      @@ phraseto_tsquery(
          'english',
          'database performance'
      );
```

Phrase matching considers the positions of lexemes, rather than simply checking whether all terms occur somewhere in the document.

Stop words can affect the distance between terms.

# 🗁 websearch_to_tsquery()

`websearch_to_tsquery()` parses search input using syntax familiar from web search engines.

It supports:

* Ordinary words as AND conditions.
* Quoted phrases.
* `OR` for alternatives.
* A leading minus sign for excluding terms.

Example:

```sql
SELECT websearch_to_tsquery(
    'english',
    'database indexing OR performance'
);
```

Search using a phrase:

```sql
SELECT websearch_to_tsquery(
    'english',
    '"database performance"'
);
```

Exclude a term:

```sql
SELECT websearch_to_tsquery(
    'english',
    'database -transactions'
);
```

Use it for search boxes where users enter familiar search expressions.

Example:

```sql
SELECT *
FROM articles
WHERE to_tsvector('english', title || ' ' || content)
      @@ websearch_to_tsquery(
          'english',
          '"database performance" OR indexing'
      );
```

`websearch_to_tsquery()` is generally convenient for user-facing search because it accepts ordinary input without requiring users to understand PostgreSQL's native query syntax.

# 🗁 Search Across Multiple Columns

Applications often need to search both titles and content.

One approach is to concatenate the columns:

```sql
SELECT *
FROM articles
WHERE to_tsvector(
    'english',
    title || ' ' || content
)
@@ plainto_tsquery(
    'english',
    'database indexing'
);
```

However, direct concatenation can be less convenient when assigning different relevance weights to fields.

A better approach uses `setweight()`.

# 🗁 Assign Weights to Document Fields

Not every field has equal importance.

For example:

* A matching article title should be more important.
* A matching article summary should have medium importance.
* A matching article body should have lower importance.

PostgreSQL supports four weight labels:

| Weight | Meaning |
| --- | --- |
| `A` | Highest weight |
| `B` | High-medium weight |
| `C` | Low-medium weight |
| `D` | Lowest weight |

Example:

```sql
SELECT
    setweight(
        to_tsvector('english', 'PostgreSQL Indexing'),
        'A'
    );
```

Combine weighted fields:

```sql
SELECT
    setweight(
        to_tsvector('english', title),
        'A'
    )
    ||
    setweight(
        to_tsvector('english', content),
        'D'
    )
FROM articles;
```

The `||` operator concatenates `tsvector` values.

This allows PostgreSQL to distinguish matches in different parts of a document.

# 🗁 Rank Search Results

A search engine should ideally return the most relevant documents first.

PostgreSQL provides:

* `ts_rank()`
* `ts_rank_cd()`

`ts_rank()` calculates a relevance score based on matching lexemes and their weights.

Example:

```sql
SELECT
    id,
    title,
    ts_rank(
        to_tsvector('english', title || ' ' || content),
        plainto_tsquery('english', 'database indexing')
    ) AS rank
FROM articles
WHERE to_tsvector('english', title || ' ' || content)
      @@ plainto_tsquery('english', 'database indexing')
ORDER BY rank DESC;
```

The results are ordered by relevance.

Use weighted fields:

```sql
SELECT
    id,
    title,
    ts_rank(
        setweight(to_tsvector('english', title), 'A')
        ||
        setweight(to_tsvector('english', content), 'D'),
        plainto_tsquery('english', 'database indexing')
    ) AS rank
FROM articles
WHERE (
    setweight(to_tsvector('english', title), 'A')
    ||
    setweight(to_tsvector('english', content), 'D')
) @@ plainto_tsquery('english', 'database indexing')
ORDER BY rank DESC;
```

`ts_rank_cd()` considers the proximity of matching lexemes through cover-density ranking.

Example:

```sql
SELECT
    title,
    ts_rank_cd(
        to_tsvector('english', content),
        plainto_tsquery('english', 'database performance')
    ) AS rank
FROM articles
WHERE to_tsvector('english', content)
      @@ plainto_tsquery('english', 'database performance')
ORDER BY rank DESC;
```

Ranking functions produce relative scores, not universal relevance percentages.

# 🗁 Highlight Matching Search Terms

Use `ts_headline()` to generate text snippets with matching terms highlighted.

```sql
SELECT
    title,
    ts_headline(
        'english',
        content,
        plainto_tsquery('english', 'database indexing')
    ) AS highlighted_content
FROM articles
WHERE to_tsvector('english', content)
      @@ plainto_tsquery('english', 'database indexing');
```

The result contains matching terms surrounded by default highlighting markers.

Customize the markers:

```sql
SELECT ts_headline(
    'english',
    'PostgreSQL supports database indexing and query optimization.',
    plainto_tsquery('english', 'database indexing'),
    'StartSel=<mark>, StopSel=</mark>, MaxWords=20, MinWords=10'
);
```

`ts_headline()` generates a snippet from the supplied text. Its output should be handled as untrusted text when displayed in a web application, because highlighting markup does not make the underlying content safe HTML.

# 🗁 Create a GIN Index for Full-Text Search

Without a suitable index, PostgreSQL may need to process document text for many rows.

A GIN index can accelerate full-text search.

Create an expression index:

```sql
CREATE INDEX idx_articles_content_fts
ON articles
USING GIN (
    to_tsvector('english', content)
);
```

Use a matching expression in the query:

```sql
SELECT *
FROM articles
WHERE to_tsvector('english', content)
      @@ plainto_tsquery('english', 'database');
```

The indexed expression must match the expression used by the query, including its text-search configuration.

# 🗁 Search Multiple Columns with a GIN Index

If an application searches both titles and content, create an index over the same combined expression.

```sql
CREATE INDEX idx_articles_search
ON articles
USING GIN (
    to_tsvector(
        'english',
        title || ' ' || content
    )
);
```

Query using the same expression:

```sql
SELECT *
FROM articles
WHERE to_tsvector(
    'english',
    title || ' ' || content
)
@@ websearch_to_tsquery(
    'english',
    'database indexing'
);
```

This index can support searches over both fields.

# 🗁 Use a Generated tsvector Column

For larger applications, maintaining a searchable `tsvector` column can make queries and indexing easier.

Create a table:

```sql
CREATE TABLE documents (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    title TEXT NOT NULL,
    content TEXT NOT NULL,
    search_vector TSVECTOR GENERATED ALWAYS AS (
        setweight(
            to_tsvector('english', title),
            'A'
        )
        ||
        setweight(
            to_tsvector('english', content),
            'D'
        )
    ) STORED
);
```

The generated column is automatically calculated from `title` and `content`.

Create its GIN index:

```sql
CREATE INDEX idx_documents_search_vector
ON documents
USING GIN (search_vector);
```

Search documents:

```sql
SELECT
    id,
    title
FROM documents
WHERE search_vector
      @@ websearch_to_tsquery(
          'english',
          'database indexing'
      );
```

PostgreSQL updates the stored generated column when its dependent values change.

This avoids repeating the `to_tsvector()` expression in every query.

# 🗁 Use a Trigger to Maintain a Search Vector

A trigger is another approach for maintaining a dedicated search column.

This is useful when the search document requires custom logic that cannot be expressed as a generated column.

Create the table:

```sql
CREATE TABLE blog_posts (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    title TEXT NOT NULL,
    content TEXT NOT NULL,
    search_vector TSVECTOR
);
```

Create a trigger function:

```sql
CREATE FUNCTION update_blog_search_vector()
RETURNS TRIGGER
LANGUAGE plpgsql
AS $$
BEGIN
    NEW.search_vector :=
        setweight(
            to_tsvector('english', COALESCE(NEW.title, '')),
            'A'
        )
        ||
        setweight(
            to_tsvector('english', COALESCE(NEW.content, '')),
            'D'
        );

    RETURN NEW;
END;
$$;
```

Create the trigger:

```sql
CREATE TRIGGER blog_search_vector_trigger
BEFORE INSERT OR UPDATE OF title, content
ON blog_posts
FOR EACH ROW
EXECUTE FUNCTION update_blog_search_vector();
```

Create the index:

```sql
CREATE INDEX idx_blog_posts_search
ON blog_posts
USING GIN (search_vector);
```

Search:

```sql
SELECT *
FROM blog_posts
WHERE search_vector
      @@ plainto_tsquery('english', 'postgresql indexing');
```

The trigger updates the search vector whenever a relevant row is inserted or its title or content changes.

# 🗁 Text Search Configurations

A text-search configuration determines how PostgreSQL processes natural-language text.

It controls:

* Parser selection.
* Token types.
* Dictionaries.
* Stop-word filtering.
* Stemming.
* Lexeme normalization.

List available configurations:

```sql
SELECT
    cfgname
FROM pg_ts_config
ORDER BY cfgname;
```

Common configurations include:

| Configuration | Language |
| --- | --- |
| `english` | English |
| `simple` | Basic processing without language-specific stemming |
| `french` | French |
| `german` | German |
| `spanish` | Spanish |
| `italian` | Italian |
| `portuguese` | Portuguese |

Inspect a configuration:

```sql
SELECT *
FROM ts_debug(
    'english',
    'PostgreSQL provides powerful database features.'
);
```

`ts_debug()` shows how tokens are processed by a text-search configuration.

Use `simple` when you want basic tokenization and normalization without language-specific stemming and stop-word filtering.

Example:

```sql
SELECT to_tsvector(
    'simple',
    'Running runs and running'
);
```

The output differs from the English configuration because the dictionary processing is different.

# 🗁 Stop Words and Stemming

**Stop words**

Stop words are common words that may be excluded from search indexing because they often provide little search value.

Examples include:

* `the`
* `is`
* `and`
* `of`
* `a`

Example:

```sql
SELECT to_tsvector(
    'english',
    'The database is powerful and useful.'
);
```

Some common words are removed from the resulting vector.

**Stemming**

Stemming reduces related word forms to a common searchable representation.

For example, the English stemmer may normalize:

* `connected`
* `connecting`
* `connection`

into related lexemes according to its stemming rules.

This makes natural-language searches more flexible.

Stemming is language-specific and does not perform full semantic understanding.

# 🗁 Custom Text Search Configuration

PostgreSQL allows custom text-search configurations and dictionaries.

For example, create a configuration based on English:

```sql
CREATE TEXT SEARCH CONFIGURATION app_english
(COPY = english);
```

Inspect the configuration:

```sql
\dF+ app_english
```

Use the custom configuration:

```sql
SELECT to_tsvector(
    'app_english',
    'PostgreSQL provides database indexing.'
);
```

Custom configurations are useful when an application needs specialized tokenization, dictionaries, synonyms, or language-processing behavior.

# 🗁 Search Multiple Languages

A multilingual application may need to process documents in different languages.

One approach is to store the language configuration alongside each document.

```sql
CREATE TABLE multilingual_documents (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    title TEXT NOT NULL,
    content TEXT NOT NULL,
    language_config REGCONFIG NOT NULL DEFAULT 'english'
);
```

Search using the selected configuration:

```sql
SELECT
    id,
    title
FROM multilingual_documents
WHERE to_tsvector(
    language_config,
    title || ' ' || content
)
@@ plainto_tsquery(
    language_config,
    'database search'
);
```

The configuration must be compatible with the document's language.

For efficient indexed searches, use an appropriate indexing strategy for the configuration and document structure. A single expression index using one fixed configuration does not automatically support every possible configuration.

# 🗁 Full-Text Search and GIN vs GiST

PostgreSQL supports both GIN and GiST indexes for full-text search.

| Feature | GIN | GiST |
| --- | --- | --- |
| Index type | Inverted index | Generalized search tree |
| Full-text search | Supported | Supported |
| Typical search performance | Often faster | Often slower |
| Index size | Often larger | Often smaller |
| Update characteristics | Can have higher write overhead | Different maintenance tradeoffs |
| Signature behavior | Stores lexeme entries | Uses lossy signatures |

GIN is generally the preferred choice for full-text search workloads.

GiST can be useful when index size and update characteristics are more important than maximum search performance.

GiST full-text indexes use signatures and may return false-positive candidates that require rechecking against the actual document.

# 🗁 Full-Text Search Performance

For good search performance:

* Create GIN indexes for frequently searched `tsvector` values.
* Avoid recalculating the same text vector repeatedly when a stored or generated column is more appropriate.
* Use a consistent text-search configuration.
* Assign weights to important fields.
* Limit returned results.
* Rank only matching documents.
* Keep table statistics up to date.
* Evaluate query plans with `EXPLAIN ANALYZE`.

Example:

```sql
SELECT
    id,
    title,
    ts_rank(
        search_vector,
        websearch_to_tsquery('english', 'database indexing')
    ) AS relevance
FROM documents
WHERE search_vector
      @@ websearch_to_tsquery('english', 'database indexing')
ORDER BY relevance DESC
LIMIT 20;
```

This searches indexed documents, calculates relevance, and returns the top twenty results.

Remember that ranking can require additional computation even when matching documents are found through an index.

# 🗁 Full-Text Search vs Trigram Search

PostgreSQL also supports trigram-based similarity search through the `pg_trgm` extension.

These approaches solve different problems.

| Feature | Full-Text Search | Trigram Search |
| --- | --- | --- |
| Main purpose | Natural-language search | Character similarity |
| Tokenization | Yes | Character groups |
| Stemming | Supported | No |
| Typo tolerance | Limited without additional techniques | Useful for approximate matching |
| Similarity ranking | Lexeme-based ranking | Trigram similarity |
| Typical use | Articles, documentation, descriptions | Misspellings, fuzzy names, autocomplete |

Enable the extension:

```sql
CREATE EXTENSION IF NOT EXISTS pg_trgm;
```

Create a trigram index:

```sql
CREATE INDEX idx_articles_title_trgm
ON articles
USING GIN (title gin_trgm_ops);
```

Search for similar titles:

```sql
SELECT
    title,
    similarity(title, 'Postgres indexing') AS score
FROM articles
WHERE title % 'Postgres indexing'
ORDER BY score DESC;
```

Use full-text search for language-aware word search and trigram search for approximate character matching.

# 🗁 Practical Example: Article Search System

Create an article table with a generated search vector:

```sql
CREATE TABLE knowledge_articles (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    title TEXT NOT NULL,
    summary TEXT,
    content TEXT NOT NULL,
    published BOOLEAN NOT NULL DEFAULT FALSE,

    search_vector TSVECTOR GENERATED ALWAYS AS (
        setweight(
            to_tsvector('english', COALESCE(title, '')),
            'A'
        )
        ||
        setweight(
            to_tsvector('english', COALESCE(summary, '')),
            'B'
        )
        ||
        setweight(
            to_tsvector('english', COALESCE(content, '')),
            'D'
        )
    ) STORED
);
```

Create the GIN index:

```sql
CREATE INDEX idx_knowledge_articles_search
ON knowledge_articles
USING GIN (search_vector);
```

Insert sample records:

```sql
INSERT INTO knowledge_articles (
    title,
    summary,
    content,
    published
)
VALUES
(
    'PostgreSQL Indexing',
    'Learn about PostgreSQL index types.',
    'PostgreSQL supports B-tree, GIN, GiST, and hash indexes.',
    TRUE
),
(
    'Database Performance',
    'Improve query performance.',
    'Query optimization depends on indexes, statistics, and execution plans.',
    TRUE
),
(
    'Full-Text Search',
    'Build search features with PostgreSQL.',
    'PostgreSQL provides natural-language search, ranking, and text processing.',
    TRUE
),
(
    'Database Transactions',
    'Understand transaction management.',
    'Transactions provide atomicity, consistency, isolation, and durability.',
    FALSE
);
```

Search published articles:

```sql
SELECT
    id,
    title
FROM knowledge_articles
WHERE published = TRUE
AND search_vector
    @@ websearch_to_tsquery(
        'english',
        'PostgreSQL indexing'
    );
```

Search and rank results:

```sql
SELECT
    id,
    title,
    ts_rank(
        search_vector,
        websearch_to_tsquery(
            'english',
            'database performance'
        )
    ) AS relevance
FROM knowledge_articles
WHERE published = TRUE
AND search_vector
    @@ websearch_to_tsquery(
        'english',
        'database performance'
    )
ORDER BY relevance DESC
LIMIT 10;
```

Generate highlighted search snippets:

```sql
SELECT
    title,
    ts_headline(
        'english',
        content,
        websearch_to_tsquery(
            'english',
            'PostgreSQL indexing'
        ),
        'StartSel=<mark>, StopSel=</mark>, MaxWords=25, MinWords=10'
    ) AS snippet
FROM knowledge_articles
WHERE published = TRUE
AND search_vector
    @@ websearch_to_tsquery(
        'english',
        'PostgreSQL indexing'
    );
```

This example demonstrates a practical search implementation with weighted fields, indexing, filtering, ranking, and highlighting.

# 🗁 Practical Exercises

**Exercise: Full-Text Search Basics**

* Create a table containing article titles and content.
* Insert several sample articles.
* Convert text into a `tsvector`.
* Convert search terms into a `tsquery`.
* Search using `@@`.

**Exercise: Query Construction**

* Search using `to_tsquery()`.
* Search using `plainto_tsquery()`.
* Search for phrases using `phraseto_tsquery()`.
* Search using `websearch_to_tsquery()`.
* Test AND, OR, and NOT conditions.

**Exercise: Relevance Ranking**

* Search across title and content.
* Assign different weights to fields.
* Rank results using `ts_rank()`.
* Compare results using `ts_rank_cd()`.
* Return the top ten results.

**Exercise: Search Indexing**

* Create a GIN index on a `tsvector` expression.
* Compare query plans before and after indexing.
* Create a generated `tsvector` column.
* Create a GIN index on the generated column.
* Test searches against both implementations.

**Exercise: Search Result Highlighting**

* Use `ts_headline()`.
* Customize highlighting markers.
* Change the maximum and minimum snippet lengths.
* Display matching snippets in a search result.

**Exercise: Language Processing**

* Inspect English text using `ts_debug()`.
* Compare the `english` and `simple` configurations.
* Investigate stop-word removal.
* Examine stemming behavior.
* Create a custom text-search configuration.

**Exercise: Build a Search Feature**

Build a small article-search system that supports:

* Search input from users.
* Phrase searches.
* AND and OR conditions.
* Search result ranking.
* Highlighted snippets.
* Published-only filtering.
* GIN indexing.

# 🗁 Knowledge Check

* What is PostgreSQL full-text search?
* What is the difference between `tsvector` and `tsquery`?
* What does `to_tsvector()` do?
* What does `to_tsquery()` do?
* What is the purpose of `plainto_tsquery()`?
* When should you use `websearch_to_tsquery()`?
* What is the difference between AND, OR, and NOT search operators?
* What does the `@@` operator do?
* What are stop words?
* What is stemming?
* What is the purpose of a text-search configuration?
* How do `ts_rank()` and `ts_rank_cd()` differ?
* What does `setweight()` do?
* How does `ts_headline()` work?
* Why is a GIN index useful for full-text search?
* When might GiST be an alternative?
* What is the difference between full-text search and trigram search?
* How can a generated `tsvector` column simplify search implementation?

# 🗁 Key Takeaways

* PostgreSQL includes native full-text search functionality.
* `tsvector` represents normalized searchable document content.
* `tsquery` represents search expressions.
* `to_tsvector()` and `to_tsquery()` are fundamental search functions.
* `plainto_tsquery()` and `websearch_to_tsquery()` simplify user input handling.
* `ts_rank()` and `ts_rank_cd()` calculate search relevance.
* `setweight()` gives different importance to document fields.
* `ts_headline()` generates highlighted search snippets.
* GIN indexes are commonly used to accelerate full-text searches.
* Generated columns and triggers can maintain searchable document vectors.
* Text-search configurations control language-aware processing.
* Full-text search and trigram search address different search requirements.

# 🗁 Further Reading

* [PostgreSQL Full-Text Search Documentation](https://www.postgresql.org/docs/current/textsearch.html)
* [PostgreSQL Tables for Full-Text Search](https://www.postgresql.org/docs/current/textsearch-tables.html)
* [PostgreSQL Controls for Text Search](https://www.postgresql.org/docs/current/textsearch-controls.html)
* [PostgreSQL Text Search Dictionaries](https://www.postgresql.org/docs/current/textsearch-dictionaries.html)
* [PostgreSQL Text Search Functions and Operators](https://www.postgresql.org/docs/current/functions-textsearch.html)
* [PostgreSQL GIN Indexes](https://www.postgresql.org/docs/current/gin.html)
* [PostgreSQL pg_trgm Extension](https://www.postgresql.org/docs/current/pgtrgm.html)
