# Full-Text Index

### 🖆 Learning Objectives

By the end of this document, you will understand:

* What full-text search is and how it differs from ordinary text matching.
* How PostgreSQL represents searchable text using `tsvector`.
* How search expressions work through `tsquery`.
* How to create GIN and GiST indexes for full-text search.
* How to use PostgreSQL's built-in text-search functions.
* How to configure language-specific stemming and stop words.
* How to rank and highlight search results.
* How to implement full-text search in application queries.
* How to inspect and optimize full-text search performance.

# 🗁 Introduction to Full-Text Search

### 🖆 What Is Full-Text Search?

Full-text search is a technique for searching natural-language text efficiently.

It allows applications to search documents, articles, product descriptions, comments, and other textual content based on words and their linguistic forms.

Traditional SQL pattern matching uses expressions such as:

```sql
SELECT *
FROM articles
WHERE title LIKE '%database%';
```

This searches for a character sequence. It does not understand linguistic variations, word relevance, or search operators.

PostgreSQL full-text search provides more advanced capabilities:

* Tokenization of text into searchable lexemes.
* Normalization of words.
* Language-specific stemming.
* Removal of configured stop words.
* Boolean search operators.
* Phrase and proximity searches.
* Search-result ranking.
* Highlighting matching terms.

Example:

A search for `running` may match documents containing `run`, depending on the selected language configuration and stemming rules.

### 🖆 Full-Text Search vs LIKE

| Feature | LIKE / ILIKE | Full-Text Search |
| --- | --- | --- |
| Substring matching | Yes | Not its primary purpose |
| Word-based searching | Limited | Yes |
| Stemming | No | Yes, when configured |
| Stop-word handling | No | Yes |
| Boolean search | Limited to SQL conditions | Built-in query operators |
| Relevance ranking | Not built in | Yes |
| Language configuration | No | Yes |
| Dedicated search indexes | B-tree or trigram for suitable patterns | GIN or GiST |

Use `LIKE` or `ILIKE` for simple pattern matching. Use full-text search when the application needs language-aware word searching and relevance ranking.

# 🗁 PostgreSQL Full-Text Search Architecture

### 🖆 Main Components

PostgreSQL full-text search primarily uses two data types:

* `tsvector`: A normalized representation of searchable text.
* `tsquery`: A representation of a search expression.

The general workflow is:

```text
             Original Text
                  |
                  v
             to_tsvector()
                  |
                  v
               tsvector
                  |
                  v
            GIN / GiST Index
                  |
                  v
             Indexed Search
                  |
                  v
              tsquery
                  |
                  v
                 @@
                  |
                  v
            Matching Documents
                  |
                  v
           Ranking / Highlighting
                  |
                  v
              Search Results
```

### 🖆 What Is a Lexeme?

A lexeme is a normalized representation of a word used by PostgreSQL's text-search system.

For example, depending on the language configuration:

```sql
SELECT to_tsvector(
    'english',
    'The developers are building applications'
);
```

A representative result is:

```text
'applic':5 'build':4 'develop':2
```

The exact positions and lexemes depend on the configured dictionaries.

Notice that:

* `the` is removed as a stop word.
* `developers` may be normalized to `develop`.
* `building` may be normalized to `build`.
* `applications` may be normalized to `applic`.

This normalization allows related word forms to match without requiring exact string equality.

### 🖆 What Is a tsvector?

`tsvector` is PostgreSQL's data type for storing normalized searchable text.

Example:

```sql
SELECT to_tsvector(
    'english',
    'PostgreSQL provides powerful database features'
);
```

The resulting vector contains normalized lexemes and their positions.

Positions are useful for phrase and proximity searches.

You can also combine vectors:

```sql
SELECT
    to_tsvector('english', 'Database systems')
    ||
    to_tsvector('english', 'provide reliable storage');
```

The concatenation operator combines the vectors and adjusts positional information.

### 🖆 What Is a tsquery?

`tsquery` represents a search expression.

Example:

```sql
SELECT to_tsquery(
    'english',
    'database & indexing'
);
```

The expression uses `&` to require both terms.

Other operators include:

| Operator | Meaning |
| --- | --- |
| `&` | AND |
| ` | ` | OR |
| `!` | NOT |
| `<->` | Followed by, at the next position |
| `<N>` | Followed by, with a distance of N positions |

Example:

```sql
SELECT to_tsquery(
    'english',
    'database & indexing'
);
```

This matches documents containing both normalized terms.

# 🗁 Preparing a Table for Full-Text Search

### 🖆 Create an Articles Table

```sql
CREATE TABLE articles (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    title VARCHAR(255) NOT NULL,
    content TEXT NOT NULL,
    published_at TIMESTAMPTZ DEFAULT CURRENT_TIMESTAMP
);
```

### 🖆 Insert Sample Data

```sql
INSERT INTO articles (title, content)
VALUES
(
    'Introduction to PostgreSQL',
    'PostgreSQL is a powerful relational database management system.'
),
(
    'Database Indexing',
    'Indexes improve database query performance and reduce unnecessary data access.'
),
(
    'Full-Text Search',
    'PostgreSQL supports full-text search using normalized text and searchable indexes.'
),
(
    'Backend Development',
    'Backend developers build applications using databases, APIs, and server-side technologies.'
),
(
    'Database Performance',
    'Query optimization and indexing are important for high-performance database applications.'
);
```

### 🖆 Convert Text into a Search Vector

```sql
SELECT
    title,
    to_tsvector('english', title || ' ' || content)
        AS search_document
FROM articles;
```

This converts the title and content into normalized search vectors.

The `english` configuration applies English-language text-search rules.

# 🗁 Searching with Full-Text Search

### 🖆 The Match Operator

PostgreSQL uses `@@` to test whether a `tsvector` matches a `tsquery`.

Example:

```sql
SELECT
    title,
    content
FROM articles
WHERE to_tsvector(
    'english',
    title || ' ' || content
)
@@ to_tsquery('english', 'database');
```

This returns articles containing the normalized search term.

### 🖆 Using AND

The `&` operator requires both terms.

```sql
SELECT title
FROM articles
WHERE to_tsvector(
    'english',
    title || ' ' || content
)
@@ to_tsquery('english', 'database & indexing');
```

### 🖆 Using OR

The `|` operator matches either term.

```sql
SELECT title
FROM articles
WHERE to_tsvector(
    'english',
    title || ' ' || content
)
@@ to_tsquery('english', 'database | backend');
```

### 🖆 Using NOT

The `!` operator excludes a term.

```sql
SELECT title
FROM articles
WHERE to_tsvector(
    'english',
    title || ' ' || content
)
@@ to_tsquery('english', 'database & !mysql');
```

This searches for documents containing `database` but not `mysql`.

### 🖆 Combining Search Conditions

Parentheses can group expressions:

```sql
SELECT title
FROM articles
WHERE to_tsvector(
    'english',
    title || ' ' || content
)
@@ to_tsquery(
    'english',
    '(database | backend) & indexing'
);
```

The query matches documents containing `indexing` and at least one of `database` or `backend`.

# 🗁 PostgreSQL Text-Search Functions

### 🖆 to_tsvector()

Converts text into a normalized search vector.

```sql
SELECT to_tsvector(
    'english',
    'PostgreSQL is a powerful database system'
);
```

General syntax:

```sql
to_tsvector([config,] document)
```

Specifying a configuration explicitly is recommended when consistent language behavior matters.

### 🖆 to_tsquery()

Creates a search query using PostgreSQL's text-search operators.

```sql
SELECT to_tsquery(
    'english',
    'database & indexing'
);
```

The input must follow `tsquery` syntax.

It is useful when the application intentionally exposes advanced search operators or constructs a valid search expression.

### 🖆 plainto_tsquery()

Converts ordinary text into a query where the normalized terms are combined using AND.

```sql
SELECT plainto_tsquery(
    'english',
    'database indexing performance'
);
```

The resulting query requires all normalized terms.

It does not interpret user input as a complete `tsquery` expression.

### 🖆 phraseto_tsquery()

Creates a phrase-oriented query from ordinary text.

```sql
SELECT phraseto_tsquery(
    'english',
    'database indexing performance'
);
```

It preserves word ordering and positional relationships.

Stop words may create positional gaps in the resulting phrase query.

### 🖆 websearch_to_tsquery()

Converts user-friendly search text into a query using web-search-like syntax.

```sql
SELECT websearch_to_tsquery(
    'english',
    '"database indexing" -mysql'
);
```

It supports:

* Quoted phrases.
* `OR`.
* A leading minus sign to exclude terms.

It is useful for search boxes because users do not need to understand PostgreSQL's native `tsquery` syntax.

### 🖆 Comparing Query Functions

| Function | Input Style | Main Purpose |
| --- | --- | --- |
| `to_tsquery()` | PostgreSQL query syntax | Advanced query construction |
| `plainto_tsquery()` | Plain text | AND between normalized terms |
| `phraseto_tsquery()` | Plain text | Ordered phrase searching |
| `websearch_to_tsquery()` | Web-search-like text | User-friendly search syntax |

For application search boxes, `websearch_to_tsquery()` is often a practical choice.

# 🗁 Creating a GIN Full-Text Index

### 🖆 What Is a GIN Index?

GIN stands for Generalized Inverted Index.

It is designed for indexing values that contain multiple searchable elements.

A `tsvector` contains multiple lexemes, so GIN is particularly suitable for PostgreSQL full-text search.

Conceptually, an inverted index maps terms to the documents containing them:

```text
database  -> Document 1, Document 2, Document 5
indexing  -> Document 2, Document 3
postgres -> Document 1, Document 3
backend   -> Document 4
```

This allows PostgreSQL to locate documents containing specific terms without scanning every document.

### 🖆 Create a GIN Expression Index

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

This creates a GIN index over the generated search expression.

### 🖆 Query Using the Expression Index

The query expression must match the indexed expression in a form PostgreSQL can recognize.

```sql
SELECT
    id,
    title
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

PostgreSQL can use the GIN index to find matching documents.

The planner may still choose another plan depending on table size, selectivity, and estimated costs.

### 🖆 Why GIN Is Commonly Preferred

GIN is generally the preferred index type for full-text search because it provides efficient lookup of lexemes.

Advantages:

* Efficient searches for individual terms.
* Good performance for combined search conditions.
* Well suited to large collections of text documents.
* Supports PostgreSQL's full-text search operators.

Trade-offs:

* Indexes can consume substantial storage.
* Insert and update operations require index maintenance.
* GIN indexes do not provide ordinary sorted output.
* Index creation and maintenance can be expensive for large datasets.

# 🗁 Using a Stored tsvector Column

### 🖆 Why Store a Search Vector?

An expression index works well when the indexed expression is manageable.

For more complex applications, storing the search vector in a dedicated column can make the design easier to maintain.

Example:

```sql
ALTER TABLE articles
ADD COLUMN search_vector tsvector;
```

### 🖆 Populate the Search Vector

```sql
UPDATE articles
SET search_vector =
    setweight(
        to_tsvector('english', COALESCE(title, '')),
        'A'
    )
    ||
    setweight(
        to_tsvector('english', COALESCE(content, '')),
        'B'
    );
```

The `COALESCE` function prevents `NULL` values from making the entire expression `NULL`.

The `setweight()` function assigns different importance levels to lexemes.

PostgreSQL supports four weights:

| Weight | Typical Meaning |
| --- | --- |
| A | Highest importance |
| B | High importance |
| C | Moderate importance |
| D | Lowest importance |

Here, title terms receive weight A and content terms receive weight B.

### 🖆 Create a GIN Index on the Column

```sql
CREATE INDEX idx_articles_search_vector
ON articles
USING GIN (search_vector);
```

### 🖆 Search the Stored Vector

```sql
SELECT
    id,
    title
FROM articles
WHERE search_vector
@@ websearch_to_tsquery(
    'english',
    'database indexing'
);
```

This query uses the stored vector directly.

### 🖆 Keeping the Vector Updated

A manually maintained search vector must be updated whenever the source text changes.

One option is a database trigger.

```sql
CREATE OR REPLACE FUNCTION update_article_search_vector()
RETURNS TRIGGER
LANGUAGE plpgsql
AS $$
BEGIN
    NEW.search_vector :=
        setweight(
            to_tsvector(
                'english',
                COALESCE(NEW.title, '')
            ),
            'A'
        )
        ||
        setweight(
            to_tsvector(
                'english',
                COALESCE(NEW.content, '')
            ),
            'B'
        );

    RETURN NEW;
END;
$$;
```

Create the trigger:

```sql
CREATE TRIGGER articles_search_vector_update
BEFORE INSERT OR UPDATE OF title, content
ON articles
FOR EACH ROW
EXECUTE FUNCTION update_article_search_vector();
```

Now PostgreSQL updates the search vector when either source column changes.

For an existing table, populate the vector before relying on it for search.

### 🖆 Using a Stored Generated Column

PostgreSQL also supports stored generated columns.

For example:

```sql
ALTER TABLE articles
ADD COLUMN search_vector tsvector
GENERATED ALWAYS AS (
    setweight(
        to_tsvector(
            'english',
            COALESCE(title, '')
        ),
        'A'
    )
    ||
    setweight(
        to_tsvector(
            'english',
            COALESCE(content, '')
        ),
        'B'
    )
) STORED;
```

Then create the index:

```sql
CREATE INDEX idx_articles_search_vector
ON articles
USING GIN (search_vector);
```

A generated column avoids manually maintaining the derived value.

The generation expression must satisfy PostgreSQL's generated-column restrictions, including immutability requirements. Do not use a generated column for an expression that depends on mutable external configuration or non-immutable functions.

# 🗁 Relevance Ranking

### 🖆 What Is Search Ranking?

Search ranking orders matching documents by relevance.

A full-text query may match many documents, but not all matches are equally useful.

For example, an article containing the search term in its title may be more relevant than an article containing it only once in a long body.

PostgreSQL provides ranking functions:

* `ts_rank()`
* `ts_rank_cd()`

### 🖆 Using ts_rank()

`ts_rank()` calculates a relevance score using the matching lexemes and their weights or frequency information.

Example:

```sql
SELECT
    id,
    title,
    ts_rank(
        search_vector,
        websearch_to_tsquery(
            'english',
            'database indexing'
        )
    ) AS rank
FROM articles
WHERE search_vector
@@ websearch_to_tsquery(
    'english',
    'database indexing'
)
ORDER BY rank DESC;
```

The results are ordered from higher to lower rank.

### 🖆 Using ts_rank_cd()

`ts_rank_cd()` calculates cover-density ranking.

It considers the proximity of matching lexemes within a document.

Example:

```sql
SELECT
    id,
    title,
    ts_rank_cd(
        search_vector,
        websearch_to_tsquery(
            'english',
            'database indexing'
        )
    ) AS rank
FROM articles
WHERE search_vector
@@ websearch_to_tsquery(
    'english',
    'database indexing'
)
ORDER BY rank DESC;
```

It can be useful when closely grouped search terms should contribute more strongly to relevance.

### 🖆 Ranking with Weighted Fields

Recall the weighted search vector:

* Title: weight A.
* Content: weight B.

The ranking functions can use these weights.

Example:

```sql
SELECT
    id,
    title,
    ts_rank(
        ARRAY[0.1, 0.2, 0.4, 1.0],
        search_vector,
        websearch_to_tsquery(
            'english',
            'database indexing'
        )
    ) AS rank
FROM articles
WHERE search_vector
@@ websearch_to_tsquery(
    'english',
    'database indexing'
)
ORDER BY rank DESC;
```

The weight array corresponds to D, C, B, and A respectively.

A larger weight gives matching lexemes more influence on the score.

Ranking is not automatically a measure of global document popularity or quality. Applications can combine text relevance with additional business signals.

# 🗁 Highlighting Search Results

### 🖆 What Is ts_headline()?

`ts_headline()` generates a highlighted excerpt from a text document.

It is useful for showing search-result previews.

Example:

```sql
SELECT
    title,
    ts_headline(
        'english',
        content,
        websearch_to_tsquery(
            'english',
            'database indexing'
        )
    ) AS excerpt
FROM articles
WHERE search_vector
@@ websearch_to_tsquery(
    'english',
    'database indexing'
);
```

The default highlighting markers are typically:

```text
<strong>database</strong> <strong>indexing</strong>
```

### 🖆 Custom Highlighting Options

You can configure the output markers and excerpt behavior:

```sql
SELECT ts_headline(
    'english',
    content,
    websearch_to_tsquery(
        'english',
        'database indexing'
    ),
    'StartSel=<mark>, StopSel=</mark>, MaxWords=30, MinWords=10'
)
FROM articles;
```

Common options include:

| Option | Purpose |
| --- | --- |
| `StartSel` | Opening highlight marker |
| `StopSel` | Closing highlight marker |
| `MaxWords` | Maximum excerpt word count |
| `MinWords` | Minimum excerpt word count |
| `ShortWord` | Controls short-word handling |
| `FragmentDelimiter` | Separates generated fragments |

The returned excerpt is text containing configured markers. Applications should treat it as untrusted content and escape or sanitize it appropriately before rendering HTML.

# 🗁 Language Configuration

### 🖆 What Is a Text-Search Configuration?

A text-search configuration controls how PostgreSQL transforms text into lexemes and how search queries are normalized.

It can define:

* Parser behavior.
* Token types.
* Dictionaries.
* Stop words.
* Stemming rules.
* Language-specific normalization.

PostgreSQL provides configurations for several languages.

Examples:

```sql
SELECT to_tsvector('english', 'The databases are running');
```

```sql
SELECT to_tsvector('simple', 'The databases are running');
```

The `simple` configuration does not apply English stemming rules in the same way as `english`.

### 🖆 Listing Available Configurations

```sql
SELECT
    cfgname,
    cfgnamespace::regnamespace AS schema_name
FROM pg_ts_config
ORDER BY cfgname;
```

### 🖆 Inspecting a Configuration

```sql
SELECT *
FROM ts_debug(
    'english',
    'PostgreSQL databases are powerful'
);
```

`ts_debug()` displays the tokens produced by the parser, their token types, selected dictionaries, and normalized lexemes.

This is useful for understanding why a particular word matches or does not match.

### 🖆 Stop Words

Stop words are common words that a text-search configuration may ignore.

Examples in English include:

* the
* is
* are
* a
* an

Their removal reduces unnecessary searchable terms.

However, stop-word removal affects phrase positions and search behavior. Test phrases carefully when exact word relationships matter.

### 🖆 Stemming

Stemming reduces related word forms to a common normalized representation.

Examples may include:

```text
running -> run
runs    -> run
```

Exact results depend on the configured language dictionaries.

Stemming is language-specific. A configuration suitable for English should not automatically be used for Bangla or another language.

# 🗁 GIN vs GiST for Full-Text Search

### 🖆 GIN Index

GIN is generally the preferred index type for PostgreSQL full-text search.

Example:

```sql
CREATE INDEX idx_articles_search_gin
ON articles
USING GIN (search_vector);
```

Characteristics:

* Stores searchable lexemes in an inverted structure.
* Efficient for matching terms.
* Often provides excellent search performance.
* Requires index maintenance when source text changes.
* Does not provide sorted output by relevance.

### 🖆 GiST Index

GiST stands for Generalized Search Tree.

It supports flexible indexing strategies through operator classes.

Example:

```sql
CREATE INDEX idx_articles_search_gist
ON articles
USING GIST (search_vector);
```

For PostgreSQL full-text search, the GiST `tsvector` operator class uses a lossy representation. Candidate matches may require rechecking against the original vector.

GiST can be useful in some workloads, but GIN is usually the preferred starting point for full-text search.

### 🖆 Comparison

| Feature | GIN | GiST |
| --- | --- | --- |
| Full-text support | Yes | Yes |
| Search behavior | Inverted index | Lossy signature-based representation |
| False-positive candidates | Not typical for lexeme matching | Possible; requires rechecking |
| Search performance | Often faster for text lookup | Workload-dependent |
| Index size | Often larger | Can be smaller |
| Maintenance characteristics | Pending-list and update considerations | Different tree-maintenance behavior |

Choose based on representative benchmarks rather than assuming one index type is always superior.

# 🗁 Full-Text Search and Application Development

### 🖆 Search API Example

A backend application may expose an endpoint:

```text
GET /api/articles/search?q=database+indexing
```

The application should pass the search phrase as a query parameter rather than concatenating user input into SQL.

Example SQL:

```sql
SELECT
    id,
    title,
    ts_headline(
        'english',
        content,
        websearch_to_tsquery(
            'english',
            $1
        )
    ) AS excerpt,
    ts_rank(
        search_vector,
        websearch_to_tsquery(
            'english',
            $1
        )
    ) AS rank
FROM articles
WHERE search_vector
@@ websearch_to_tsquery(
    'english',
    $1
)
ORDER BY rank DESC
LIMIT 20;
```

Here, `$1` is a bound parameter supplied by the database driver.

### 🖆 Node.js Example

Using the `pg` package:

```javascript
import pg from "pg";

const { Pool } = pg;

const pool = new Pool({
  connectionString: process.env.DATABASE_URL,
});

async function searchArticles(searchTerm) {
  const query = `
    SELECT
      id,
      title,
      ts_headline(
        'english',
        content,
        websearch_to_tsquery('english', $1)
      ) AS excerpt,
      ts_rank(
        search_vector,
        websearch_to_tsquery('english', $1)
      ) AS rank
    FROM articles
    WHERE search_vector
      @@ websearch_to_tsquery('english', $1)
    ORDER BY rank DESC
    LIMIT 20;
  `;

  const result = await pool.query(query, [searchTerm]);

  return result.rows;
}
```

The parameterized query separates SQL structure from user input.

### 🖆 Pagination

For a small result set, ordinary pagination may use:

```sql
SELECT
    id,
    title
FROM articles
WHERE search_vector
@@ websearch_to_tsquery(
    'english',
    'database'
)
ORDER BY id
LIMIT 20 OFFSET 40;
```

For large result sets, large offsets can become expensive.

Keyset pagination can be useful when the ordering is stable and the application has a suitable cursor.

For relevance-based search, pagination is more complicated because ranking can change when documents or their contents change. A stable secondary ordering key is important:

```sql
ORDER BY rank DESC, id DESC
```

The application should preserve the search expression and cursor values when implementing keyset pagination.

# 🗁 Full-Text Search Performance

### 🖆 Use GIN for Common Search Workloads

For most PostgreSQL full-text search applications, start with GIN:

```sql
CREATE INDEX idx_articles_search
ON articles
USING GIN (search_vector);
```

Measure actual query performance before considering alternative index types.

### 🖆 Keep Search Vectors Updated

If search vectors are stored manually, keep them synchronized with their source columns.

A stale vector can cause documents to become unsearchable or produce incorrect results.

Generated columns and triggers are two ways to maintain derived search data.

### 🖆 Avoid Unnecessary Text Processing

Avoid repeatedly calculating expensive search expressions in unrelated parts of an application query.

A stored `tsvector` column can simplify queries and index definitions.

### 🖆 Limit Search Results

Use an appropriate result limit:

```sql
SELECT
    id,
    title
FROM articles
WHERE search_vector
@@ websearch_to_tsquery(
    'english',
    'database indexing'
)
LIMIT 20;
```

For relevance ordering, use `ORDER BY` with a ranking function and an appropriate limit.

### 🖆 Monitor Index Size

```sql
SELECT
    indexrelname,
    pg_size_pretty(
        pg_relation_size(indexrelid)
    ) AS index_size
FROM pg_stat_user_indexes
WHERE relname = 'articles';
```

Full-text indexes can become large when documents contain many distinct lexemes.

### 🖆 Inspect Execution Plans

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT
    id,
    title
FROM articles
WHERE search_vector
@@ websearch_to_tsquery(
    'english',
    'database indexing'
);
```

Inspect:

* Whether the GIN index is used.
* Estimated versus actual row counts.
* Buffer hits and reads.
* Bitmap index and heap scans.
* Rows removed by recheck conditions.
* Execution time.

A GIN index search commonly appears as a `Bitmap Index Scan` followed by a `Bitmap Heap Scan`.

This is normal: PostgreSQL identifies matching tuple locations through the index and then accesses heap pages to retrieve rows and perform necessary rechecks.

### 🖆 GIN Pending List

GIN indexes can use a pending list to improve write performance.

With `fastupdate` enabled, PostgreSQL can initially place index entries into a pending list rather than immediately updating the main GIN structure.

Pending entries are later merged into the main index through cleanup operations.

Relevant index options include:

```sql
CREATE INDEX idx_articles_search
ON articles
USING GIN (search_vector)
WITH (fastupdate = on);
```

The pending-list cleanup process can affect write latency and query performance.

PostgreSQL provides settings such as `gin_pending_list_limit` to control pending-list behavior.

Do not disable `fastupdate` or change pending-list settings without measuring the workload.

# 🗁 Common Mistakes

### 🖆 Using Different Configurations

**Problem:** The index is built using one text-search configuration, while the query uses another.

**Solution:** Use a consistent configuration for vector generation and query construction.

### 🖆 Incorrect Expression Matching

**Problem:** The query expression differs from the expression used in the expression index.

**Solution:** Keep the indexed expression and query expression consistent, or use a stored `tsvector` column.

### 🖆 Forgetting to Update Search Vectors

**Problem:** The original text changes but a manually maintained search vector remains stale.

**Solution:** Use a trigger or another reliable synchronization mechanism.

### 🖆 Using to_tsquery() Directly with Untrusted Input

**Problem:** User input contains invalid `tsquery` syntax.

**Solution:** Use `websearch_to_tsquery()` or `plainto_tsquery()` for ordinary user-entered text.

### 🖆 Expecting Substring Matching

**Problem:** A search for a partial word does not behave like `LIKE '%term%'`.

**Solution:** Use trigram indexes or another suitable substring-search strategy when partial-word matching is required.

### 🖆 Ignoring Language Requirements

**Problem:** English stemming and stop-word rules are applied to text in another language.

**Solution:** Select an appropriate text-search configuration and verify its dictionaries and parser behavior.

### 🖆 Assuming GIN Returns Ranked Results

**Problem:** Developers expect a GIN index to return rows ordered by relevance.

**Solution:** Apply `ts_rank()` or `ts_rank_cd()` and explicitly order the results.

# 🗁 Best Practices

* Use GIN as the initial choice for most full-text search workloads.
* Specify the text-search configuration explicitly.
* Prefer `websearch_to_tsquery()` for user-friendly search input.
* Use `tsvector` to represent normalized searchable text.
* Use `tsquery` to represent search expressions.
* Consider stored generated columns for automatically maintained search vectors.
* Use triggers when search-vector construction requires a suitable custom workflow.
* Assign weights to important fields such as titles and descriptions.
* Use ranking functions to order search results.
* Use `ts_headline()` to generate search-result excerpts.
* Treat highlighted output as untrusted content when rendering HTML.
* Measure index size and write overhead.
* Inspect execution plans with `EXPLAIN (ANALYZE, BUFFERS)`.
* Select a language configuration that matches the actual content.
* Consider trigram indexes when substring or fuzzy matching is required.

# 🗁 Practical Exercises

### 🖆 Exercise: Article Search

Create an articles table containing:

* `id`
* `title`
* `content`
* `published_at`

Tasks:

* Insert at least 1,000 articles.
* Generate a `tsvector` from the title and content.
* Create a GIN index.
* Search for multiple terms using `plainto_tsquery()`.
* Search for phrases using `phraseto_tsquery()`.
* Search with web-style operators using `websearch_to_tsquery()`.
* Compare the returned results.
* Inspect the execution plan.

### 🖆 Exercise: Weighted Search

Create a stored search vector.

Requirements:

* Title should have weight A.
* Summary should have weight B.
* Content should have weight C.

Tasks:

* Generate the weighted vector.
* Create a GIN index.
* Search for relevant terms.
* Rank results using `ts_rank()`.
* Compare ranking results after changing the weights.

### 🖆 Exercise: Search API

Build an API endpoint:

```text
GET /api/articles/search?q=postgresql+indexing
```

Requirements:

* Accept a user-entered search phrase.
* Use a parameterized SQL query.
* Use `websearch_to_tsquery()`.
* Return the title, excerpt, and relevance score.
* Sort by relevance.
* Limit the results.
* Handle an empty search phrase.

### 🖆 Exercise: Language Configuration

Tasks:

* Inspect the available text-search configurations.
* Compare `english` and `simple`.
* Use `ts_debug()` to inspect tokenization.
* Observe stemming and stop-word behavior.
* Explain why language selection matters.

# 🗁 Knowledge Check

### 🖆 Questions

**What is the purpose of `tsvector`?**

* To represent normalized searchable text.
* To store SQL execution plans.
* To create database transactions.
* To represent foreign keys.

**What is the purpose of `tsquery`?**

* To represent a full-text search expression.
* To store an entire database table.
* To create an index automatically.
* To define a table constraint.

**Which index type is generally preferred for PostgreSQL full-text search?**

* B-tree
* GIN
* Hash
* BRIN

**What does `websearch_to_tsquery()` do?**

* Converts user-friendly search text into a text-search query.
* Creates a database table.
* Generates a search index.
* Returns highlighted HTML.

**Which operator checks whether a `tsvector` matches a `tsquery`?**

* `=`
* `LIKE`
* `@@`
* `->`

**What is the purpose of `ts_rank()`?**

* To calculate search-result relevance scores.
* To create a GIN index.
* To normalize table data.
* To remove duplicate records.

### 🖆 Answers

* To represent normalized searchable text.
* To represent a full-text search expression.
* GIN.
* Converts user-friendly search text into a text-search query.
* `@@`.
* To calculate search-result relevance scores.

# 🗁 Key Takeaways

* PostgreSQL provides built-in full-text search functionality.
* `tsvector` stores normalized searchable text.
* `tsquery` represents search expressions.
* The `@@` operator performs full-text matching.
* `to_tsvector()` converts text into normalized lexemes.
* `plainto_tsquery()`, `phraseto_tsquery()`, and `websearch_to_tsquery()` simplify query construction.
* GIN is generally the preferred index type for full-text search.
* Stored search vectors can simplify indexing and querying.
* Generated columns and triggers can keep search vectors synchronized.
* `ts_rank()` and `ts_rank_cd()` support relevance ranking.
* `ts_headline()` generates highlighted search excerpts.
* Language configurations control normalization, stemming, and stop-word handling.
* Full-text search is different from substring and fuzzy search.
* Query plans and real workload measurements determine whether an index is effective.

# 🗁 Further Reading

* PostgreSQL Documentation — Full Text Search: <https://www.postgresql.org/docs/current/textsearch.html>
* PostgreSQL Documentation — Tables for Full Text Search: <https://www.postgresql.org/docs/current/textsearch-tables.html>
* PostgreSQL Documentation — Controls for Text Search: <https://www.postgresql.org/docs/current/textsearch-controls.html>
* PostgreSQL Documentation — Dictionaries: <https://www.postgresql.org/docs/current/textsearch-dictionaries.html>
* PostgreSQL Documentation — GIN Indexes: <https://www.postgresql.org/docs/current/gin.html>
* PostgreSQL Documentation — GiST Indexes: <https://www.postgresql.org/docs/current/gist.html>

* PostgreSQL Documentation — Text Search Functions: <https://www.postgresql.org/docs/current/functions-textsearch.html#> 🗁 Full-Text Index

### 🖆 Learning Objectives

By the end of this document, you will understand:

* What full-text search is and how it differs from ordinary text matching.
* How PostgreSQL represents searchable text using `tsvector`.
* How search expressions work through `tsquery`.
* How to create GIN and GiST indexes for full-text search.
* How to use PostgreSQL's built-in text-search functions.
* How to configure language-specific stemming and stop words.
* How to rank and highlight search results.
* How to implement full-text search in application queries.
* How to inspect and optimize full-text search performance.

# 🗁 Introduction to Full-Text Search

### 🖆 What Is Full-Text Search?

Full-text search is a technique for searching natural-language text efficiently.

It allows applications to search documents, articles, product descriptions, comments, and other textual content based on words and their linguistic forms.

Traditional SQL pattern matching uses expressions such as:

```sql
SELECT *
FROM articles
WHERE title LIKE '%database%';
```

This searches for a character sequence. It does not understand linguistic variations, word relevance, or search operators.

PostgreSQL full-text search provides more advanced capabilities:

* Tokenization of text into searchable lexemes.
* Normalization of words.
* Language-specific stemming.
* Removal of configured stop words.
* Boolean search operators.
* Phrase and proximity searches.
* Search-result ranking.
* Highlighting matching terms.

Example:

A search for `running` may match documents containing `run`, depending on the selected language configuration and stemming rules.

### 🖆 Full-Text Search vs LIKE

| Feature | LIKE / ILIKE | Full-Text Search |
| --- | --- | --- |
| Substring matching | Yes | Not its primary purpose |
| Word-based searching | Limited | Yes |
| Stemming | No | Yes, when configured |
| Stop-word handling | No | Yes |
| Boolean search | Limited to SQL conditions | Built-in query operators |
| Relevance ranking | Not built in | Yes |
| Language configuration | No | Yes |
| Dedicated search indexes | B-tree or trigram for suitable patterns | GIN or GiST |

Use `LIKE` or `ILIKE` for simple pattern matching. Use full-text search when the application needs language-aware word searching and relevance ranking.

# 🗁 PostgreSQL Full-Text Search Architecture

### 🖆 Main Components

PostgreSQL full-text search primarily uses two data types:

* `tsvector`: A normalized representation of searchable text.
* `tsquery`: A representation of a search expression.

The general workflow is:

```text
             Original Text
                  |
                  v
             to_tsvector()
                  |
                  v
               tsvector
                  |
                  v
            GIN / GiST Index
                  |
                  v
             Indexed Search
                  |
                  v
              tsquery
                  |
                  v
                 @@
                  |
                  v
            Matching Documents
                  |
                  v
           Ranking / Highlighting
                  |
                  v
              Search Results
```

### 🖆 What Is a Lexeme?

A lexeme is a normalized representation of a word used by PostgreSQL's text-search system.

For example, depending on the language configuration:

```sql
SELECT to_tsvector(
    'english',
    'The developers are building applications'
);
```

A representative result is:

```text
'applic':5 'build':4 'develop':2
```

The exact positions and lexemes depend on the configured dictionaries.

Notice that:

* `the` is removed as a stop word.
* `developers` may be normalized to `develop`.
* `building` may be normalized to `build`.
* `applications` may be normalized to `applic`.

This normalization allows related word forms to match without requiring exact string equality.

### 🖆 What Is a tsvector?

`tsvector` is PostgreSQL's data type for storing normalized searchable text.

Example:

```sql
SELECT to_tsvector(
    'english',
    'PostgreSQL provides powerful database features'
);
```

The resulting vector contains normalized lexemes and their positions.

Positions are useful for phrase and proximity searches.

You can also combine vectors:

```sql
SELECT
    to_tsvector('english', 'Database systems')
    ||
    to_tsvector('english', 'provide reliable storage');
```

The concatenation operator combines the vectors and adjusts positional information.

### 🖆 What Is a tsquery?

`tsquery` represents a search expression.

Example:

```sql
SELECT to_tsquery(
    'english',
    'database & indexing'
);
```

The expression uses `&` to require both terms.

Other operators include:

| Operator | Meaning |
| --- | --- |
| `&` | AND |
| ` | ` | OR |
| `!` | NOT |
| `<->` | Followed by, at the next position |
| `<N>` | Followed by, with a distance of N positions |

Example:

```sql
SELECT to_tsquery(
    'english',
    'database & indexing'
);
```

This matches documents containing both normalized terms.

# 🗁 Preparing a Table for Full-Text Search

### 🖆 Create an Articles Table

```sql
CREATE TABLE articles (
    id BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    title VARCHAR(255) NOT NULL,
    content TEXT NOT NULL,
    published_at TIMESTAMPTZ DEFAULT CURRENT_TIMESTAMP
);
```

### 🖆 Insert Sample Data

```sql
INSERT INTO articles (title, content)
VALUES
(
    'Introduction to PostgreSQL',
    'PostgreSQL is a powerful relational database management system.'
),
(
    'Database Indexing',
    'Indexes improve database query performance and reduce unnecessary data access.'
),
(
    'Full-Text Search',
    'PostgreSQL supports full-text search using normalized text and searchable indexes.'
),
(
    'Backend Development',
    'Backend developers build applications using databases, APIs, and server-side technologies.'
),
(
    'Database Performance',
    'Query optimization and indexing are important for high-performance database applications.'
);
```

### 🖆 Convert Text into a Search Vector

```sql
SELECT
    title,
    to_tsvector('english', title || ' ' || content)
        AS search_document
FROM articles;
```

This converts the title and content into normalized search vectors.

The `english` configuration applies English-language text-search rules.

# 🗁 Searching with Full-Text Search

### 🖆 The Match Operator

PostgreSQL uses `@@` to test whether a `tsvector` matches a `tsquery`.

Example:

```sql
SELECT
    title,
    content
FROM articles
WHERE to_tsvector(
    'english',
    title || ' ' || content
)
@@ to_tsquery('english', 'database');
```

This returns articles containing the normalized search term.

### 🖆 Using AND

The `&` operator requires both terms.

```sql
SELECT title
FROM articles
WHERE to_tsvector(
    'english',
    title || ' ' || content
)
@@ to_tsquery('english', 'database & indexing');
```

### 🖆 Using OR

The `|` operator matches either term.

```sql
SELECT title
FROM articles
WHERE to_tsvector(
    'english',
    title || ' ' || content
)
@@ to_tsquery('english', 'database | backend');
```

### 🖆 Using NOT

The `!` operator excludes a term.

```sql
SELECT title
FROM articles
WHERE to_tsvector(
    'english',
    title || ' ' || content
)
@@ to_tsquery('english', 'database & !mysql');
```

This searches for documents containing `database` but not `mysql`.

### 🖆 Combining Search Conditions

Parentheses can group expressions:

```sql
SELECT title
FROM articles
WHERE to_tsvector(
    'english',
    title || ' ' || content
)
@@ to_tsquery(
    'english',
    '(database | backend) & indexing'
);
```

The query matches documents containing `indexing` and at least one of `database` or `backend`.

# 🗁 PostgreSQL Text-Search Functions

### 🖆 to_tsvector()

Converts text into a normalized search vector.

```sql
SELECT to_tsvector(
    'english',
    'PostgreSQL is a powerful database system'
);
```

General syntax:

```sql
to_tsvector([config,] document)
```

Specifying a configuration explicitly is recommended when consistent language behavior matters.

### 🖆 to_tsquery()

Creates a search query using PostgreSQL's text-search operators.

```sql
SELECT to_tsquery(
    'english',
    'database & indexing'
);
```

The input must follow `tsquery` syntax.

It is useful when the application intentionally exposes advanced search operators or constructs a valid search expression.

### 🖆 plainto_tsquery()

Converts ordinary text into a query where the normalized terms are combined using AND.

```sql
SELECT plainto_tsquery(
    'english',
    'database indexing performance'
);
```

The resulting query requires all normalized terms.

It does not interpret user input as a complete `tsquery` expression.

### 🖆 phraseto_tsquery()

Creates a phrase-oriented query from ordinary text.

```sql
SELECT phraseto_tsquery(
    'english',
    'database indexing performance'
);
```

It preserves word ordering and positional relationships.

Stop words may create positional gaps in the resulting phrase query.

### 🖆 websearch_to_tsquery()

Converts user-friendly search text into a query using web-search-like syntax.

```sql
SELECT websearch_to_tsquery(
    'english',
    '"database indexing" -mysql'
);
```

It supports:

* Quoted phrases.
* `OR`.
* A leading minus sign to exclude terms.

It is useful for search boxes because users do not need to understand PostgreSQL's native `tsquery` syntax.

### 🖆 Comparing Query Functions

| Function | Input Style | Main Purpose |
| --- | --- | --- |
| `to_tsquery()` | PostgreSQL query syntax | Advanced query construction |
| `plainto_tsquery()` | Plain text | AND between normalized terms |
| `phraseto_tsquery()` | Plain text | Ordered phrase searching |
| `websearch_to_tsquery()` | Web-search-like text | User-friendly search syntax |

For application search boxes, `websearch_to_tsquery()` is often a practical choice.

# 🗁 Creating a GIN Full-Text Index

### 🖆 What Is a GIN Index?

GIN stands for Generalized Inverted Index.

It is designed for indexing values that contain multiple searchable elements.

A `tsvector` contains multiple lexemes, so GIN is particularly suitable for PostgreSQL full-text search.

Conceptually, an inverted index maps terms to the documents containing them:

```text
database  -> Document 1, Document 2, Document 5
indexing  -> Document 2, Document 3
postgres -> Document 1, Document 3
backend   -> Document 4
```

This allows PostgreSQL to locate documents containing specific terms without scanning every document.

### 🖆 Create a GIN Expression Index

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

This creates a GIN index over the generated search expression.

### 🖆 Query Using the Expression Index

The query expression must match the indexed expression in a form PostgreSQL can recognize.

```sql
SELECT
    id,
    title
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

PostgreSQL can use the GIN index to find matching documents.

The planner may still choose another plan depending on table size, selectivity, and estimated costs.

### 🖆 Why GIN Is Commonly Preferred

GIN is generally the preferred index type for full-text search because it provides efficient lookup of lexemes.

Advantages:

* Efficient searches for individual terms.
* Good performance for combined search conditions.
* Well suited to large collections of text documents.
* Supports PostgreSQL's full-text search operators.

Trade-offs:

* Indexes can consume substantial storage.
* Insert and update operations require index maintenance.
* GIN indexes do not provide ordinary sorted output.
* Index creation and maintenance can be expensive for large datasets.

# 🗁 Using a Stored tsvector Column

### 🖆 Why Store a Search Vector?

An expression index works well when the indexed expression is manageable.

For more complex applications, storing the search vector in a dedicated column can make the design easier to maintain.

Example:

```sql
ALTER TABLE articles
ADD COLUMN search_vector tsvector;
```

### 🖆 Populate the Search Vector

```sql
UPDATE articles
SET search_vector =
    setweight(
        to_tsvector('english', COALESCE(title, '')),
        'A'
    )
    ||
    setweight(
        to_tsvector('english', COALESCE(content, '')),
        'B'
    );
```

The `COALESCE` function prevents `NULL` values from making the entire expression `NULL`.

The `setweight()` function assigns different importance levels to lexemes.

PostgreSQL supports four weights:

| Weight | Typical Meaning |
| --- | --- |
| A | Highest importance |
| B | High importance |
| C | Moderate importance |
| D | Lowest importance |

Here, title terms receive weight A and content terms receive weight B.

### 🖆 Create a GIN Index on the Column

```sql
CREATE INDEX idx_articles_search_vector
ON articles
USING GIN (search_vector);
```

### 🖆 Search the Stored Vector

```sql
SELECT
    id,
    title
FROM articles
WHERE search_vector
@@ websearch_to_tsquery(
    'english',
    'database indexing'
);
```

This query uses the stored vector directly.

### 🖆 Keeping the Vector Updated

A manually maintained search vector must be updated whenever the source text changes.

One option is a database trigger.

```sql
CREATE OR REPLACE FUNCTION update_article_search_vector()
RETURNS TRIGGER
LANGUAGE plpgsql
AS $$
BEGIN
    NEW.search_vector :=
        setweight(
            to_tsvector(
                'english',
                COALESCE(NEW.title, '')
            ),
            'A'
        )
        ||
        setweight(
            to_tsvector(
                'english',
                COALESCE(NEW.content, '')
            ),
            'B'
        );

    RETURN NEW;
END;
$$;
```

Create the trigger:

```sql
CREATE TRIGGER articles_search_vector_update
BEFORE INSERT OR UPDATE OF title, content
ON articles
FOR EACH ROW
EXECUTE FUNCTION update_article_search_vector();
```

Now PostgreSQL updates the search vector when either source column changes.

For an existing table, populate the vector before relying on it for search.

### 🖆 Using a Stored Generated Column

PostgreSQL also supports stored generated columns.

For example:

```sql
ALTER TABLE articles
ADD COLUMN search_vector tsvector
GENERATED ALWAYS AS (
    setweight(
        to_tsvector(
            'english',
            COALESCE(title, '')
        ),
        'A'
    )
    ||
    setweight(
        to_tsvector(
            'english',
            COALESCE(content, '')
        ),
        'B'
    )
) STORED;
```

Then create the index:

```sql
CREATE INDEX idx_articles_search_vector
ON articles
USING GIN (search_vector);
```

A generated column avoids manually maintaining the derived value.

The generation expression must satisfy PostgreSQL's generated-column restrictions, including immutability requirements. Do not use a generated column for an expression that depends on mutable external configuration or non-immutable functions.

# 🗁 Relevance Ranking

### 🖆 What Is Search Ranking?

Search ranking orders matching documents by relevance.

A full-text query may match many documents, but not all matches are equally useful.

For example, an article containing the search term in its title may be more relevant than an article containing it only once in a long body.

PostgreSQL provides ranking functions:

* `ts_rank()`
* `ts_rank_cd()`

### 🖆 Using ts_rank()

`ts_rank()` calculates a relevance score using the matching lexemes and their weights or frequency information.

Example:

```sql
SELECT
    id,
    title,
    ts_rank(
        search_vector,
        websearch_to_tsquery(
            'english',
            'database indexing'
        )
    ) AS rank
FROM articles
WHERE search_vector
@@ websearch_to_tsquery(
    'english',
    'database indexing'
)
ORDER BY rank DESC;
```

The results are ordered from higher to lower rank.

### 🖆 Using ts_rank_cd()

`ts_rank_cd()` calculates cover-density ranking.

It considers the proximity of matching lexemes within a document.

Example:

```sql
SELECT
    id,
    title,
    ts_rank_cd(
        search_vector,
        websearch_to_tsquery(
            'english',
            'database indexing'
        )
    ) AS rank
FROM articles
WHERE search_vector
@@ websearch_to_tsquery(
    'english',
    'database indexing'
)
ORDER BY rank DESC;
```

It can be useful when closely grouped search terms should contribute more strongly to relevance.

### 🖆 Ranking with Weighted Fields

Recall the weighted search vector:

* Title: weight A.
* Content: weight B.

The ranking functions can use these weights.

Example:

```sql
SELECT
    id,
    title,
    ts_rank(
        ARRAY[0.1, 0.2, 0.4, 1.0],
        search_vector,
        websearch_to_tsquery(
            'english',
            'database indexing'
        )
    ) AS rank
FROM articles
WHERE search_vector
@@ websearch_to_tsquery(
    'english',
    'database indexing'
)
ORDER BY rank DESC;
```

The weight array corresponds to D, C, B, and A respectively.

A larger weight gives matching lexemes more influence on the score.

Ranking is not automatically a measure of global document popularity or quality. Applications can combine text relevance with additional business signals.

# 🗁 Highlighting Search Results

### 🖆 What Is ts_headline()?

`ts_headline()` generates a highlighted excerpt from a text document.

It is useful for showing search-result previews.

Example:

```sql
SELECT
    title,
    ts_headline(
        'english',
        content,
        websearch_to_tsquery(
            'english',
            'database indexing'
        )
    ) AS excerpt
FROM articles
WHERE search_vector
@@ websearch_to_tsquery(
    'english',
    'database indexing'
);
```

The default highlighting markers are typically:

```text
<strong>database</strong> <strong>indexing</strong>
```

### 🖆 Custom Highlighting Options

You can configure the output markers and excerpt behavior:

```sql
SELECT ts_headline(
    'english',
    content,
    websearch_to_tsquery(
        'english',
        'database indexing'
    ),
    'StartSel=<mark>, StopSel=</mark>, MaxWords=30, MinWords=10'
)
FROM articles;
```

Common options include:

| Option | Purpose |
| --- | --- |
| `StartSel` | Opening highlight marker |
| `StopSel` | Closing highlight marker |
| `MaxWords` | Maximum excerpt word count |
| `MinWords` | Minimum excerpt word count |
| `ShortWord` | Controls short-word handling |
| `FragmentDelimiter` | Separates generated fragments |

The returned excerpt is text containing configured markers. Applications should treat it as untrusted content and escape or sanitize it appropriately before rendering HTML.

# 🗁 Language Configuration

### 🖆 What Is a Text-Search Configuration?

A text-search configuration controls how PostgreSQL transforms text into lexemes and how search queries are normalized.

It can define:

* Parser behavior.
* Token types.
* Dictionaries.
* Stop words.
* Stemming rules.
* Language-specific normalization.

PostgreSQL provides configurations for several languages.

Examples:

```sql
SELECT to_tsvector('english', 'The databases are running');
```

```sql
SELECT to_tsvector('simple', 'The databases are running');
```

The `simple` configuration does not apply English stemming rules in the same way as `english`.

### 🖆 Listing Available Configurations

```sql
SELECT
    cfgname,
    cfgnamespace::regnamespace AS schema_name
FROM pg_ts_config
ORDER BY cfgname;
```

### 🖆 Inspecting a Configuration

```sql
SELECT *
FROM ts_debug(
    'english',
    'PostgreSQL databases are powerful'
);
```

`ts_debug()` displays the tokens produced by the parser, their token types, selected dictionaries, and normalized lexemes.

This is useful for understanding why a particular word matches or does not match.

### 🖆 Stop Words

Stop words are common words that a text-search configuration may ignore.

Examples in English include:

* the
* is
* are
* a
* an

Their removal reduces unnecessary searchable terms.

However, stop-word removal affects phrase positions and search behavior. Test phrases carefully when exact word relationships matter.

### 🖆 Stemming

Stemming reduces related word forms to a common normalized representation.

Examples may include:

```text
running -> run
runs    -> run
```

Exact results depend on the configured language dictionaries.

Stemming is language-specific. A configuration suitable for English should not automatically be used for Bangla or another language.

# 🗁 GIN vs GiST for Full-Text Search

### 🖆 GIN Index

GIN is generally the preferred index type for PostgreSQL full-text search.

Example:

```sql
CREATE INDEX idx_articles_search_gin
ON articles
USING GIN (search_vector);
```

Characteristics:

* Stores searchable lexemes in an inverted structure.
* Efficient for matching terms.
* Often provides excellent search performance.
* Requires index maintenance when source text changes.
* Does not provide sorted output by relevance.

### 🖆 GiST Index

GiST stands for Generalized Search Tree.

It supports flexible indexing strategies through operator classes.

Example:

```sql
CREATE INDEX idx_articles_search_gist
ON articles
USING GIST (search_vector);
```

For PostgreSQL full-text search, the GiST `tsvector` operator class uses a lossy representation. Candidate matches may require rechecking against the original vector.

GiST can be useful in some workloads, but GIN is usually the preferred starting point for full-text search.

### 🖆 Comparison

| Feature | GIN | GiST |
| --- | --- | --- |
| Full-text support | Yes | Yes |
| Search behavior | Inverted index | Lossy signature-based representation |
| False-positive candidates | Not typical for lexeme matching | Possible; requires rechecking |
| Search performance | Often faster for text lookup | Workload-dependent |
| Index size | Often larger | Can be smaller |
| Maintenance characteristics | Pending-list and update considerations | Different tree-maintenance behavior |

Choose based on representative benchmarks rather than assuming one index type is always superior.

# 🗁 Full-Text Search and Application Development

### 🖆 Search API Example

A backend application may expose an endpoint:

```text
GET /api/articles/search?q=database+indexing
```

The application should pass the search phrase as a query parameter rather than concatenating user input into SQL.

Example SQL:

```sql
SELECT
    id,
    title,
    ts_headline(
        'english',
        content,
        websearch_to_tsquery(
            'english',
            $1
        )
    ) AS excerpt,
    ts_rank(
        search_vector,
        websearch_to_tsquery(
            'english',
            $1
        )
    ) AS rank
FROM articles
WHERE search_vector
@@ websearch_to_tsquery(
    'english',
    $1
)
ORDER BY rank DESC
LIMIT 20;
```

Here, `$1` is a bound parameter supplied by the database driver.

### 🖆 Node.js Example

Using the `pg` package:

```javascript
import pg from "pg";

const { Pool } = pg;

const pool = new Pool({
  connectionString: process.env.DATABASE_URL,
});

async function searchArticles(searchTerm) {
  const query = `
    SELECT
      id,
      title,
      ts_headline(
        'english',
        content,
        websearch_to_tsquery('english', $1)
      ) AS excerpt,
      ts_rank(
        search_vector,
        websearch_to_tsquery('english', $1)
      ) AS rank
    FROM articles
    WHERE search_vector
      @@ websearch_to_tsquery('english', $1)
    ORDER BY rank DESC
    LIMIT 20;
  `;

  const result = await pool.query(query, [searchTerm]);

  return result.rows;
}
```

The parameterized query separates SQL structure from user input.

### 🖆 Pagination

For a small result set, ordinary pagination may use:

```sql
SELECT
    id,
    title
FROM articles
WHERE search_vector
@@ websearch_to_tsquery(
    'english',
    'database'
)
ORDER BY id
LIMIT 20 OFFSET 40;
```

For large result sets, large offsets can become expensive.

Keyset pagination can be useful when the ordering is stable and the application has a suitable cursor.

For relevance-based search, pagination is more complicated because ranking can change when documents or their contents change. A stable secondary ordering key is important:

```sql
ORDER BY rank DESC, id DESC
```

The application should preserve the search expression and cursor values when implementing keyset pagination.

# 🗁 Full-Text Search Performance

### 🖆 Use GIN for Common Search Workloads

For most PostgreSQL full-text search applications, start with GIN:

```sql
CREATE INDEX idx_articles_search
ON articles
USING GIN (search_vector);
```

Measure actual query performance before considering alternative index types.

### 🖆 Keep Search Vectors Updated

If search vectors are stored manually, keep them synchronized with their source columns.

A stale vector can cause documents to become unsearchable or produce incorrect results.

Generated columns and triggers are two ways to maintain derived search data.

### 🖆 Avoid Unnecessary Text Processing

Avoid repeatedly calculating expensive search expressions in unrelated parts of an application query.

A stored `tsvector` column can simplify queries and index definitions.

### 🖆 Limit Search Results

Use an appropriate result limit:

```sql
SELECT
    id,
    title
FROM articles
WHERE search_vector
@@ websearch_to_tsquery(
    'english',
    'database indexing'
)
LIMIT 20;
```

For relevance ordering, use `ORDER BY` with a ranking function and an appropriate limit.

### 🖆 Monitor Index Size

```sql
SELECT
    indexrelname,
    pg_size_pretty(
        pg_relation_size(indexrelid)
    ) AS index_size
FROM pg_stat_user_indexes
WHERE relname = 'articles';
```

Full-text indexes can become large when documents contain many distinct lexemes.

### 🖆 Inspect Execution Plans

```sql
EXPLAIN (ANALYZE, BUFFERS)
SELECT
    id,
    title
FROM articles
WHERE search_vector
@@ websearch_to_tsquery(
    'english',
    'database indexing'
);
```

Inspect:

* Whether the GIN index is used.
* Estimated versus actual row counts.
* Buffer hits and reads.
* Bitmap index and heap scans.
* Rows removed by recheck conditions.
* Execution time.

A GIN index search commonly appears as a `Bitmap Index Scan` followed by a `Bitmap Heap Scan`.

This is normal: PostgreSQL identifies matching tuple locations through the index and then accesses heap pages to retrieve rows and perform necessary rechecks.

### 🖆 GIN Pending List

GIN indexes can use a pending list to improve write performance.

With `fastupdate` enabled, PostgreSQL can initially place index entries into a pending list rather than immediately updating the main GIN structure.

Pending entries are later merged into the main index through cleanup operations.

Relevant index options include:

```sql
CREATE INDEX idx_articles_search
ON articles
USING GIN (search_vector)
WITH (fastupdate = on);
```

The pending-list cleanup process can affect write latency and query performance.

PostgreSQL provides settings such as `gin_pending_list_limit` to control pending-list behavior.

Do not disable `fastupdate` or change pending-list settings without measuring the workload.

# 🗁 Common Mistakes

### 🖆 Using Different Configurations

**Problem:** The index is built using one text-search configuration, while the query uses another.

**Solution:** Use a consistent configuration for vector generation and query construction.

### 🖆 Incorrect Expression Matching

**Problem:** The query expression differs from the expression used in the expression index.

**Solution:** Keep the indexed expression and query expression consistent, or use a stored `tsvector` column.

### 🖆 Forgetting to Update Search Vectors

**Problem:** The original text changes but a manually maintained search vector remains stale.

**Solution:** Use a trigger or another reliable synchronization mechanism.

### 🖆 Using to_tsquery() Directly with Untrusted Input

**Problem:** User input contains invalid `tsquery` syntax.

**Solution:** Use `websearch_to_tsquery()` or `plainto_tsquery()` for ordinary user-entered text.

### 🖆 Expecting Substring Matching

**Problem:** A search for a partial word does not behave like `LIKE '%term%'`.

**Solution:** Use trigram indexes or another suitable substring-search strategy when partial-word matching is required.

### 🖆 Ignoring Language Requirements

**Problem:** English stemming and stop-word rules are applied to text in another language.

**Solution:** Select an appropriate text-search configuration and verify its dictionaries and parser behavior.

### 🖆 Assuming GIN Returns Ranked Results

**Problem:** Developers expect a GIN index to return rows ordered by relevance.

**Solution:** Apply `ts_rank()` or `ts_rank_cd()` and explicitly order the results.

# 🗁 Best Practices

* Use GIN as the initial choice for most full-text search workloads.
* Specify the text-search configuration explicitly.
* Prefer `websearch_to_tsquery()` for user-friendly search input.
* Use `tsvector` to represent normalized searchable text.
* Use `tsquery` to represent search expressions.
* Consider stored generated columns for automatically maintained search vectors.
* Use triggers when search-vector construction requires a suitable custom workflow.
* Assign weights to important fields such as titles and descriptions.
* Use ranking functions to order search results.
* Use `ts_headline()` to generate search-result excerpts.
* Treat highlighted output as untrusted content when rendering HTML.
* Measure index size and write overhead.
* Inspect execution plans with `EXPLAIN (ANALYZE, BUFFERS)`.
* Select a language configuration that matches the actual content.
* Consider trigram indexes when substring or fuzzy matching is required.

# 🗁 Practical Exercises

### 🖆 Exercise: Article Search

Create an articles table containing:

* `id`
* `title`
* `content`
* `published_at`

Tasks:

* Insert at least 1,000 articles.
* Generate a `tsvector` from the title and content.
* Create a GIN index.
* Search for multiple terms using `plainto_tsquery()`.
* Search for phrases using `phraseto_tsquery()`.
* Search with web-style operators using `websearch_to_tsquery()`.
* Compare the returned results.
* Inspect the execution plan.

### 🖆 Exercise: Weighted Search

Create a stored search vector.

Requirements:

* Title should have weight A.
* Summary should have weight B.
* Content should have weight C.

Tasks:

* Generate the weighted vector.
* Create a GIN index.
* Search for relevant terms.
* Rank results using `ts_rank()`.
* Compare ranking results after changing the weights.

### 🖆 Exercise: Search API

Build an API endpoint:

```text
GET /api/articles/search?q=postgresql+indexing
```

Requirements:

* Accept a user-entered search phrase.
* Use a parameterized SQL query.
* Use `websearch_to_tsquery()`.
* Return the title, excerpt, and relevance score.
* Sort by relevance.
* Limit the results.
* Handle an empty search phrase.

### 🖆 Exercise: Language Configuration

Tasks:

* Inspect the available text-search configurations.
* Compare `english` and `simple`.
* Use `ts_debug()` to inspect tokenization.
* Observe stemming and stop-word behavior.
* Explain why language selection matters.

# 🗁 Knowledge Check

### 🖆 Questions

**What is the purpose of `tsvector`?**

* To represent normalized searchable text.
* To store SQL execution plans.
* To create database transactions.
* To represent foreign keys.

**What is the purpose of `tsquery`?**

* To represent a full-text search expression.
* To store an entire database table.
* To create an index automatically.
* To define a table constraint.

**Which index type is generally preferred for PostgreSQL full-text search?**

* B-tree
* GIN
* Hash
* BRIN

**What does `websearch_to_tsquery()` do?**

* Converts user-friendly search text into a text-search query.
* Creates a database table.
* Generates a search index.
* Returns highlighted HTML.

**Which operator checks whether a `tsvector` matches a `tsquery`?**

* `=`
* `LIKE`
* `@@`
* `->`

**What is the purpose of `ts_rank()`?**

* To calculate search-result relevance scores.
* To create a GIN index.
* To normalize table data.
* To remove duplicate records.

### 🖆 Answers

* To represent normalized searchable text.
* To represent a full-text search expression.
* GIN.
* Converts user-friendly search text into a text-search query.
* `@@`.
* To calculate search-result relevance scores.

# 🗁 Key Takeaways

* PostgreSQL provides built-in full-text search functionality.
* `tsvector` stores normalized searchable text.
* `tsquery` represents search expressions.
* The `@@` operator performs full-text matching.
* `to_tsvector()` converts text into normalized lexemes.
* `plainto_tsquery()`, `phraseto_tsquery()`, and `websearch_to_tsquery()` simplify query construction.
* GIN is generally the preferred index type for full-text search.
* Stored search vectors can simplify indexing and querying.
* Generated columns and triggers can keep search vectors synchronized.
* `ts_rank()` and `ts_rank_cd()` support relevance ranking.
* `ts_headline()` generates highlighted search excerpts.
* Language configurations control normalization, stemming, and stop-word handling.
* Full-text search is different from substring and fuzzy search.
* Query plans and real workload measurements determine whether an index is effective.

# 🗁 Further Reading

* PostgreSQL Documentation — Full Text Search: <https://www.postgresql.org/docs/current/textsearch.html>
* PostgreSQL Documentation — Tables for Full Text Search: <https://www.postgresql.org/docs/current/textsearch-tables.html>
* PostgreSQL Documentation — Controls for Text Search: <https://www.postgresql.org/docs/current/textsearch-controls.html>
* PostgreSQL Documentation — Dictionaries: <https://www.postgresql.org/docs/current/textsearch-dictionaries.html>
* PostgreSQL Documentation — GIN Indexes: <https://www.postgresql.org/docs/current/gin.html>
* PostgreSQL Documentation — GiST Indexes: <https://www.postgresql.org/docs/current/gist.html>
* PostgreSQL Documentation — Text Search Functions: <https://www.postgresql.org/docs/current/functions-textsearch.html>
